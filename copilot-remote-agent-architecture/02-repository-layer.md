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
- **On the Laptop CLI:** Connection profiles (`serverUrl`, `pinnedCertThumbprint`, `defaultModel`, `permissionMode`) persist in one local JSON file (`~/.config/copilot-remote-agent/profiles.json`) behind `IClientProfileRepository`.

Placing state behind `Agent.Domain.Repositories` interfaces keeps `AgentHub`, `AgentOrchestrator`, and CLI handlers clean, decoupled, and trivial to unit-test, while leaving the door open to swap in any storage backend later via DI without changing business logic.

## Domain Entities (`Agent.Domain/Entities`)

```csharp
public sealed record AgentSession(
    Guid Id,
    string ConnectionId,
    string ClientMachineName,
    string WorkspaceRoot,
    string ClientOs,
    string Model,
    SessionStatus Status,
    DateTimeOffset CreatedAt,
    DateTimeOffset LastActiveAt);

public sealed record ConversationMessage(
    Guid Id,
    Guid SessionId,
    string Role,              // "user", "assistant", "tool"
    string Content,
    DateTimeOffset CreatedAt);

public sealed record ClientProfile(
    string ProfileName,
    string ServerUrl,
    string? ApiKey,                 // Optional Bearer key when Server Auth:Enabled is true
    string? PinnedCertThumbprint,   // Optional SHA-256 thumbprint for self-signed server TLS cert
    string DefaultModel,
    string PermissionMode,          // "safe", "strict", "yolo"
    int CommandTimeoutSeconds,
    int MaxToolOutputBytes);
```

## Repository Interfaces (`Agent.Domain/Repositories`)

```csharp
public interface ISessionRepository
{
    Task<AgentSession?> GetByIdAsync(Guid sessionId, CancellationToken ct = default);
    Task<AgentSession?> GetByConnectionIdAsync(string connectionId, CancellationToken ct = default);
    Task<IReadOnlyList<AgentSession>> GetIdleSessionsBeforeAsync(DateTimeOffset cutoff, CancellationToken ct = default);
    Task<int> CountActiveAsync(CancellationToken ct = default);
    Task UpsertAsync(AgentSession session, CancellationToken ct = default);
    Task RemoveAsync(Guid sessionId, CancellationToken ct = default);
}

public interface IMessageRepository
{
    Task AppendAsync(ConversationMessage message, CancellationToken ct = default);
    Task<IReadOnlyList<ConversationMessage>> GetBySessionAsync(Guid sessionId, int limit = 100, CancellationToken ct = default);
    Task ClearSessionAsync(Guid sessionId, CancellationToken ct = default);
}

public interface IClientProfileRepository
{
    Task<ClientProfile?> GetAsync(string profileName, CancellationToken ct = default);
    Task<IReadOnlyList<ClientProfile>> ListAsync(CancellationToken ct = default);
    Task SaveAsync(ClientProfile profile, CancellationToken ct = default);
    Task DeleteAsync(string profileName, CancellationToken ct = default);
}
```

## Concrete Implementations (`Agent.Infrastructure/Persistence`)

| Repository Interface | Concrete Implementation | Runs On | Backing Store | Reason |
| :--- | :--- | :--- | :--- | :--- |
| `ISessionRepository` | `InMemorySessionRepository` | PC Server | `ConcurrentDictionary<Guid, AgentSession>` | Tracks active connections and idle timeouts in RAM with zero disk or DB setup. |
| `IMessageRepository` | `InMemoryMessageRepository` | PC Server | `ConcurrentDictionary<Guid, List<ConversationMessage>>` (locked per session, bounded by `Server:MaxHistoryMessagesPerSession`) | Holds conversation context required by `vscode.lm` across turns; freed automatically when the session closes. |
| `IClientProfileRepository` | `JsonClientProfileRepository` | Laptop CLI | Local JSON (`~/.config/copilot-remote-agent/profiles.json`) | Human-editable config file so the laptop remembers server URL and TLS thumbprint across terminal restarts. |

## Dependency Injection Registration

`Agent.Infrastructure/DependencyInjection.cs` registers server repositories as singletons (since they back live in-memory state) and CLI profile storage separately:

```csharp
// Called in Agent.Server/Program.cs
services.AddServerRepositories();

// Called in Agent.Cli/Program.cs
services.AddCliRepositories(configDirectoryPath);
```

## Testing Strategy

- **Orchestrator & Hub unit tests (`Agent.Server.Tests`):** Inject fresh `InMemorySessionRepository` and `InMemoryMessageRepository` instances directly to verify session lifecycle, message capping, and idle cleanup.
- **CLI profile tests (`Agent.Infrastructure.Tests`):** Run `JsonClientProfileRepository` against a temp directory to verify profile save, load, list, and delete behavior.
