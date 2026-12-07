---
name: repository-layer
scope: data-and-persistence
read_when: Designing domain entities, repository interfaces, SQLite/JSON implementations, or unit-testing orchestration logic with fakes.
depends_on: [01-system-topology.md]
---

# 02. Repository Pattern & Persistence Layer

## Why Repository Pattern Here

The server coordinates three stateful concerns: active Copilot sessions, conversation history across reconnects, and tool execution audit trails. The laptop CLI also persists server connection profiles and per-workspace approval settings. Placing every read and write behind `Agent.Domain.Repositories` interfaces keeps `AgentHub`, `AgentOrchestrator`, and CLI handlers free of SQL or file I/O code, and lets unit tests run against in-memory repositories without touching disk.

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

public sealed record ToolExecutionLog(
    Guid Id,
    Guid SessionId,
    string ToolName,
    string ArgumentsJson,
    string Decision,          // "auto_approved", "user_approved", "user_denied", "blocked"
    bool Succeeded,
    int DurationMs,
    DateTimeOffset ExecutedAt);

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

Interfaces live in `Agent.Domain` so application services never depend on SQLite, EF Core, or `System.Text.Json` file storage.

```csharp
public interface ISessionRepository
{
    Task<AgentSession?> GetByIdAsync(Guid sessionId, CancellationToken ct = default);
    Task<AgentSession?> GetByConnectionIdAsync(string connectionId, CancellationToken ct = default);
    Task<IReadOnlyList<AgentSession>> GetIdleSessionsBeforeAsync(DateTimeOffset cutoff, CancellationToken ct = default);
    Task UpsertAsync(AgentSession session, CancellationToken ct = default);
    Task UpdateStatusAsync(Guid sessionId, SessionStatus status, DateTimeOffset updatedAt, CancellationToken ct = default);
}

public interface IMessageRepository
{
    Task AppendAsync(ConversationMessage message, CancellationToken ct = default);
    Task<IReadOnlyList<ConversationMessage>> GetBySessionAsync(Guid sessionId, int limit = 100, CancellationToken ct = default);
}

public interface IToolAuditRepository
{
    Task RecordAsync(ToolExecutionLog entry, CancellationToken ct = default);
    Task<IReadOnlyList<ToolExecutionLog>> GetBySessionAsync(Guid sessionId, CancellationToken ct = default);
}

public interface IClientProfileRepository
{
    Task<ClientProfile?> GetAsync(string profileName, CancellationToken ct = default);
    Task<IReadOnlyList<ClientProfile>> ListAsync(CancellationToken ct = default);
    Task SaveAsync(ClientProfile profile, CancellationToken ct = default);
    Task DeleteAsync(string profileName, CancellationToken ct = default);
}
```

## Storage Implementations (`Agent.Infrastructure/Persistence`)

| Repository Interface | Concrete Implementation | Runs On | Backing Store | Reason |
| :--- | :--- | :--- | :--- | :--- |
| `ISessionRepository` | `SqliteSessionRepository` | PC Server | Local SQLite (`%ProgramData%\CopilotRemoteAgent\agent.db`) | Zero external DB server to maintain on a personal Windows PC; survives service restarts. |
| `IMessageRepository` | `SqliteMessageRepository` | PC Server | Local SQLite (`agent.db`) | Supports fast indexed lookup by `SessionId` for history inspection and session resume. |
| `IToolAuditRepository` | `SqliteToolAuditRepository` | PC Server | Local SQLite (`agent.db`) | Append-only audit trail of every tool the model requested and whether the laptop approved or denied it. |
| `IClientProfileRepository` | `JsonClientProfileRepository` | Laptop CLI | Local JSON (`~/.config/copilot-remote-agent/profiles.json`) | Human-editable config file with zero native SQLite binary dependency on the laptop CLI. |

## SQLite Schema Overview

`SqliteConnectionFactory` enables WAL mode (`PRAGMA journal_mode=WAL;`) so concurrent reads (health checks, history queries) do not block message writes during active streaming turns.

- `sessions`: primary key `id`, indexed on `connection_id` and `last_active_at`.
- `messages`: primary key `id`, foreign key `session_id`, indexed on `(session_id, created_at)`.
- `tool_audit_logs`: primary key `id`, foreign key `session_id`, indexed on `(session_id, executed_at)`.

## Dependency Injection Registration

`Agent.Infrastructure/DependencyInjection.cs` exposes two explicit extension methods so the server never loads CLI file repositories and the CLI never loads SQLite drivers:

```csharp
// Called in Agent.Server/Program.cs
services.AddServerPersistence(connectionString);

// Called in Agent.Cli/Program.cs
services.AddCliPersistence(configDirectoryPath);
```

## Testing Strategy for Repositories

- **Orchestrator & Hub unit tests (`Agent.Server.Tests`):** Use in-memory fake implementations of `ISessionRepository`, `IMessageRepository`, and `IToolAuditRepository` to verify session lifecycle, cleanup, and audit logging without disk I/O.
- **Infrastructure integration tests (`Agent.Infrastructure.Tests`):** Run SQLite repositories against `Data Source=:memory:` (shared connection) and `JsonClientProfileRepository` against a temp directory to verify schema, queries, and serialization.
