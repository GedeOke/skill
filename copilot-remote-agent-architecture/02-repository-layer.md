---
name: repository-layer
scope: state-and-repositories
read_when: Designing domain entities, repository interfaces, In-Memory server stores, JSON CLI profile store, or unit-testing orchestration logic.
depends_on: [01-system-topology.md]
---

# 02. Repository Pattern & State Layer (Zero SQL)

## Why In-Memory + JSON Repository Pattern

This project is a personal remote bridge to VS Code Copilot, not a multi-user web app. There is no SQL database, no ORM, and no migration overhead.

- **On the PC Server:** Active sessions and in-flight conversation history live purely in RAM (`ConcurrentDictionary`) behind `ISessionRepository` and `IMessageRepository`. Tool execution events are logged directly to Serilog rolling log files.
- **On the Laptop CLI:** Connection profiles persist in `~/.config/copilot-remote-agent/profiles.json` behind `IClientProfileRepository`, and per-workspace chat sessions and message history persist in `~/.config/copilot-remote-agent/workspaces/<workspace-hash>/sessions/<session-id>.json` behind `ILocalSessionRepository` (stored outside the project directory so `git status` stays clean). Opening any project folder in the terminal automatically restores that project's chat sessions and history.

Placing state behind `Agent.Domain.Repositories` interfaces keeps `AgentHub`, `AgentOrchestrator`, and CLI handlers clean, decoupled, and trivial to unit-test, while leaving the door open to swap in any storage backend later via DI without changing business logic.

## Domain Entities (`Agent.Domain/Entities`)

```csharp
public enum SessionStatus
{
    Active,
    Disconnected,
    Closed
}

public sealed record AgentSession(
    Guid Id,
    string ConnectionId,
    string ClientMachineName,
    string WorkspaceRoot,
    string ClientOs,
    string ShellName,
    string Model,
    SessionStatus Status,
    DateTimeOffset CreatedAt,
    DateTimeOffset LastActiveAt,
    DateTimeOffset? DisconnectedAt = null);

// Persisted history stores completed "user" and "assistant" turns only.
// Intermediate tool call/result pairs stay ephemeral inside the active turn transcript
// (and are logged to Serilog) so history trimming and session resume never split tool pairs.
public sealed record ConversationMessage(
    Guid Id,
    Guid SessionId,
    string Role,              // "user" or "assistant"
    string Content,
    DateTimeOffset CreatedAt);

public sealed record ClientProfile(
    string ProfileName,
    string ServerUrl,
    string? ApiKey,                                // Bearer key when Server Auth:Enabled is true
    IReadOnlyList<string> PinnedCertThumbprints,   // SHA-256 thumbprints (supports zero-downtime cert rotation)
    string DefaultModel,
    string PermissionMode,                         // "safe", "strict", "yolo"
    int CommandTimeoutSeconds,
    int MaxToolOutputBytes);

public sealed record LocalSessionRecord(
    Guid SessionId,
    string WorkspacePath,
    string Title,
    string Model,
    DateTimeOffset CreatedAt,
    DateTimeOffset UpdatedAt,
    IReadOnlyList<ConversationMessage> Messages);

public sealed record LocalSessionSummary(
    Guid SessionId,
    string Title,
    string Model,
    DateTimeOffset CreatedAt,
    DateTimeOffset UpdatedAt,
    int MessageCount);
```

## Repository Interfaces (`Agent.Domain/Repositories`)

```csharp
public interface ISessionRepository
{
    Task<AgentSession?> GetByIdAsync(Guid sessionId, CancellationToken ct = default);
    Task<AgentSession?> GetByConnectionIdAsync(string connectionId, CancellationToken ct = default);

    // Returns only Disconnected sessions whose DisconnectedAt < cutoff (never evicts Active sessions).
    Task<IReadOnlyList<AgentSession>> GetExpiredDisconnectedSessionsBeforeAsync(DateTimeOffset cutoff, CancellationToken ct = default);

    Task<int> CountActiveAsync(CancellationToken ct = default);

    // Atomic capacity check + insert to prevent TOCTOU races against MaxConcurrentSessions.
    Task<bool> TryCreateAsync(AgentSession session, int maxActiveSessions, CancellationToken ct = default);

    // Atomic read-modify-write update to avoid lost updates across concurrent hub/worker calls.
    Task<AgentSession?> UpdateAsync(Guid sessionId, Func<AgentSession, AgentSession> updater, CancellationToken ct = default);

    Task RemoveAsync(Guid sessionId, CancellationToken ct = default);
}

public interface IMessageRepository
{
    Task AppendAsync(ConversationMessage message, CancellationToken ct = default);

    // Returns a thread-safe snapshot of the most recent `limit` messages in chronological (oldest-to-newest) order.
    Task<IReadOnlyList<ConversationMessage>> GetBySessionAsync(Guid sessionId, int limit = 100, CancellationToken ct = default);

    Task SeedIfEmptyAsync(Guid sessionId, IReadOnlyList<ConversationMessage> initialMessages, CancellationToken ct = default);
    Task ClearSessionAsync(Guid sessionId, CancellationToken ct = default);
}

public interface IClientProfileRepository
{
    Task<ClientProfile?> GetAsync(string profileName, CancellationToken ct = default);
    Task<ClientProfile?> GetDefaultAsync(CancellationToken ct = default);
    Task SetDefaultAsync(string profileName, CancellationToken ct = default);
    Task<IReadOnlyList<ClientProfile>> ListAsync(CancellationToken ct = default);
    Task SaveAsync(ClientProfile profile, CancellationToken ct = default);
    Task DeleteAsync(string profileName, CancellationToken ct = default);
}

public interface ILocalSessionRepository
{
    Task<LocalSessionRecord?> GetLatestForWorkspaceAsync(string workspacePath, CancellationToken ct = default);
    Task<LocalSessionRecord?> GetByIdAsync(string workspacePath, Guid sessionId, CancellationToken ct = default);
    Task<IReadOnlyList<LocalSessionSummary>> ListForWorkspaceAsync(string workspacePath, CancellationToken ct = default);
    Task SaveAsync(LocalSessionRecord session, CancellationToken ct = default);
    Task DeleteAsync(string workspacePath, Guid sessionId, CancellationToken ct = default);
}
```

## Concrete Implementations & Storage Rules

| Repository Interface | Concrete Implementation | Project / Host | Backing Store | Behavior & Concurrency Rules |
| :--- | :--- | :--- | :--- | :--- |
| `ISessionRepository` | `InMemorySessionRepository` | `Agent.Infrastructure.Server` (PC) | `ConcurrentDictionary<Guid, AgentSession>` + internal lock for atomic capacity check | `TryCreateAsync` enforces `MaxConcurrentSessions` atomically; `UpdateAsync` prevents lost updates on reconnect/disconnect. |
| `IMessageRepository` | `InMemoryMessageRepository` | `Agent.Infrastructure.Server` (PC) | `ConcurrentDictionary<Guid, List<ConversationMessage>>` (locked per session, bounded by `Server:MaxHistoryMessagesPerSession`) | Returns copied chronological snapshots of the newest `limit` messages; `RemoveAsync` + `ClearSessionAsync` are coordinated in `AgentOrchestrator` so closed sessions cannot accumulate orphaned messages. |
| `IClientProfileRepository` | `JsonClientProfileRepository` | `Agent.Infrastructure.Client` (Laptop) | Local JSON (`<config-root>/profiles.json`) | Accepts both `pinnedCertThumbprints` (array) and legacy single `pinnedCertThumbprint` (string) on read. |
| `ILocalSessionRepository` | `JsonLocalSessionRepository` | `Agent.Infrastructure.Client` (Laptop) | Per-workspace JSON (`<config-root>/workspaces/<sha256-workspace>/sessions/<id>.json`) | Preserves per-project chat sessions without polluting git repos. `ListForWorkspaceAsync` returns lightweight `LocalSessionSummary` metadata. |

### Cross-Platform CLI Storage Guarantees (`Agent.Infrastructure.Client`)
- **Config root resolution:** Never pass literal `~` to `System.IO`. Resolve via `Environment.GetEnvironmentVariable("XDG_CONFIG_HOME")` on Linux/macOS (falling back to `Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.UserProfile), ".config")`), and `Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.UserProfile), ".config", "copilot-remote-agent")` on Windows.
- **Workspace path canonicalization before hashing:** Normalize with `Path.GetFullPath`, resolve link targets if present, trim trailing directory separators (`Path.TrimEndingDirectorySeparator`), and lowercase on case-insensitive OSes (`Windows`/`macOS`) before computing the SHA-256 hex digest.
- **Atomic writes:** Write JSON to `<target>.<guid>.tmp` in the same directory, flush, then atomically replace via `File.Move(tmp, target, overwrite: true)` (with brief retry on Windows sharing violation) so concurrent terminals or crashes never corrupt JSON files.
- **File permissions (Unix/macOS):** Enforce `0700` on `<config-root>` directories and `0600` on `profiles.json` (contains API keys) and session JSON files (contain code snippets).

## Dependency Injection Registration & Lifetimes

Split server and client DI modules so `Agent.Cli` never references server SDK packages:

```csharp
// Called in Agent.Server/Program.cs (Agent.Infrastructure.Server)
// Registers ISessionRepository, IMessageRepository, ILlmProvider (Singleton; VsCodeLmBridgeProvider uses IHttpClientFactory)
services.AddServerInfrastructure(configuration);
services.AddSingleton<AgentOrchestrator>();
services.AddHostedService<SessionCleanupWorker>();

// Called in Agent.Cli/Program.cs (Agent.Infrastructure.Client)
// Registers IClientProfileRepository and ILocalSessionRepository
services.AddClientInfrastructure(configDirectoryPath);
```

> **Lifetime Rule:** `AgentHub` is transient per SignalR invocation, so `AgentOrchestrator`, `ISessionRepository`, `IMessageRepository`, and `ILlmProvider` **must** all be registered as **Singletons** to preserve in-flight turn `CancellationTokenSource` maps and active provider sessions across `SendPromptAsync` and `CancelTurnAsync`.

## Testing Strategy

- **Orchestrator, Hub & In-Memory Repo tests (`Agent.Server.Tests` / `Agent.Infrastructure.Server.Tests`):** Inject fresh `InMemorySessionRepository` and `InMemoryMessageRepository` instances to verify atomic session caps, `UpdateAsync` concurrency, chronological snapshot ordering, `DisconnectedAt` cleanup without evicting `Active` sessions, and ownership checks.
- **CLI JSON Repo tests (`Agent.Infrastructure.Client.Tests`):** Run `JsonClientProfileRepository` (including `GetDefaultAsync`/`SetDefaultAsync` and single/array thumbprint deserialization) and `JsonLocalSessionRepository` (path canonicalization, atomic writes, workspace isolation, summary listing, and session CRUD) against temp directories.
