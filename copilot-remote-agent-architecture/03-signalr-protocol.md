---
name: signalr-protocol
scope: transport-and-contracts
read_when: Implementing AgentHub, SignalR client wiring, streaming events, Server-to-Client tool RPC, or disconnect/reconnect lifecycle.
depends_on: [01-system-topology.md, 02-repository-layer.md]
---

# 03. SignalR Protocol & Bi-Directional RPC

## End-to-End Turn Sequence

```mermaid
sequenceDiagram
    actor User
    participant CLI as Agent.Cli (Laptop)
    participant Hub as AgentHub / IHubContext (PC)
    participant Orch as AgentOrchestrator (PC)
    participant Repo as Server Repositories (In-Memory)
    participant LLM as ILlmProvider (VsCodeBridge / CopilotSdk)

    User->>CLI: Enter prompt
    CLI->>Hub: SendPromptAsync(sessionId, prompt)
    Hub->>Orch: HandlePromptAsync(sessionId, prompt)
    Orch->>Repo: AppendAsync(userMessage)
    Orch->>LLM: StreamTurnAsync(turnRequest, executeToolCallback)

    loop Agentic Turn
        LLM-->>Orch: LlmStreamChunk(delta)
        Orch-->>Hub: IHubContext.Clients.Client(connId).OnTokenAsync(delta)
        Hub-->>CLI: OnTokenAsync(delta)
        CLI-->>User: Stream text to terminal

        opt Model calls a registered tool
            LLM->>Orch: executeToolCallback(LlmToolCall)
            Orch->>Hub: IHubContext.Clients.Client(connId).ExecuteToolAsync(req, ct)
            Hub->>CLI: ExecuteToolAsync(req)
            CLI->>CLI: WorkspaceGuard + PermissionPolicy + Local Execution
            CLI-->>Hub: Return ToolCallResult
            Hub-->>Orch: ToolCallResult
            Orch->>Orch: Log tool call via Serilog
            Orch-->>LLM: Return LlmToolResult
        end
    end

    LLM-->>Orch: Turn complete
    Orch->>Repo: AppendAsync(assistantMessage)
    Orch-->>Hub: IHubContext.Clients.Client(connId).OnTurnCompleteAsync(summary)
    Hub-->>CLI: OnTurnCompleteAsync(summary)
    CLI-->>User: Prompt ready
```

## Strongly Typed Hub Contracts (`Agent.Shared/Contracts`)

### Client-to-Server (`IAgentServer`)

```csharp
public interface IAgentServer
{
    Task<SessionStartedDto> StartSessionAsync(SessionStartRequest request);
    Task SendPromptAsync(Guid sessionId, string prompt);
    Task CancelTurnAsync(Guid sessionId);
    Task SetModelAsync(Guid sessionId, string model);
    Task<IReadOnlyList<string>> ListModelsAsync();
    Task EndSessionAsync(Guid sessionId);
}
```

### Server-to-Client (`IAgentClient`)

```csharp
public interface IAgentClient
{
    Task OnTokenAsync(string delta);
    Task OnToolNoticeAsync(string toolName, string summary);
    Task OnTurnCompleteAsync(TurnSummaryDto summary);
    Task OnErrorAsync(string code, string message);

    // Explicit wire notification because SignalR does not propagate ExecuteToolAsync's CancellationToken to the client.
    Task OnToolCancelledAsync(string callId);

    // Bi-directional RPC: PC Server awaits local execution result from Laptop CLI.
    // Note: The CancellationToken cancels the server's await only; on Agent.Cli, register
    // HubConnection.On<ToolCallRequest, Task<ToolCallResult>>("ExecuteToolAsync", ...) and offload async work.
    Task<ToolCallResult> ExecuteToolAsync(ToolCallRequest request, CancellationToken ct);
}
```

## Wire DTOs

```csharp
public sealed record ChatHistoryItemDto(string Role, string Content); // "user" or "assistant"

public sealed record SessionStartRequest(
    string ClientMachineName,
    string WorkspaceRoot,
    string ClientOs,
    string ShellName,
    string? PreferredModel,
    Guid? ResumeSessionId,
    IReadOnlyList<ChatHistoryItemDto>? InitialHistory = null);

public sealed record SessionStartedDto(
    Guid SessionId,
    string Model,
    bool ResumedFromServerMemory,
    int RestoredMessageCount);

public sealed record TurnSummaryDto(
    Guid SessionId,
    Guid TurnId,
    int ToolCallCount,
    long DurationMs,
    bool WasCancelled);

public sealed record ToolCallRequest(
    string CallId,          // Opaque LLM provider call ID (e.g., "call_abc123"), NOT Guid
    string ToolName,
    string ArgumentsJson);

public sealed record ToolCallResult(
    string CallId,
    bool Succeeded,
    string Decision,        // "approved", "auto_approved", "denied", "denied_non_interactive", "blocked", "cancelled"
    string Output,
    string? ErrorMessage,
    int DurationMs);
```

## Hub & Client Configuration Requirements

Configure SignalR on both `Agent.Server` (`Program.cs`) and `Agent.Cli` (`AgentHubClient.cs`) for long-running agent turns and large file payloads:

- `MaximumReceiveMessageSize`: raise from the default 32 KB to `2 * 1024 * 1024` (2 MB) so `read_file` and command outputs pass cleanly without dropping the connection.
- `ClientTimeoutInterval` (server) & `HubConnection.ServerTimeout` (client): set both to `TimeSpan.FromMinutes(3)` and `KeepAliveInterval` to `TimeSpan.FromSeconds(15)` so waiting for a human approval prompt `[y/N]` on the laptop does not trigger a false disconnect.
- `MaximumParallelInvocationsPerClient`: set to `4` (must be `> 1`). Because `AgentHub` instances are transient per invocation, `AgentOrchestrator` (Singleton) injects `IHubContext<AgentHub, IAgentClient>` to call `Clients.Client(connectionId).ExecuteToolAsync(req, ct)` and relies on `MaximumParallelInvocationsPerClient > 1` so client results and `CancelTurnAsync` never deadlock while `SendPromptAsync` is in flight.
- **Non-blocking client handler:** On `Agent.Cli`, `HubConnection.On<ToolCallRequest, Task<ToolCallResult>>("ExecuteToolAsync", ...)` must never block synchronously on the SignalR receive loop (e.g., never call blocking `Console.ReadKey()` inline); offload prompt/process work asynchronously so keep-alive frames and `OnToolCancelledAsync` continue arriving.

## Session Ownership, Turn Concurrency & Local Sync

1. **Ownership check:** Every session-scoped `AgentHub` method (`SendPromptAsync`, `CancelTurnAsync`, `SetModelAsync`, `EndSessionAsync`) must verify `session.ConnectionId == Context.ConnectionId` before delegating to `AgentOrchestrator`.
2. **Single active turn per session:** `AgentOrchestrator` guards each `sessionId` with a per-session lock (`SemaphoreSlim(1, 1)` or active-turn flag). Concurrent `SendPromptAsync` calls on the same session are rejected immediately with `OnErrorAsync("TurnInProgress", ...)`.
3. **Fault semantics:** `SendPromptAsync` awaits turn completion and reports domain/provider errors via `OnErrorAsync(code, message)` without throwing unhandled `HubException`s.
4. **Local session persistence (`Agent.Cli`):** In REPL mode, `Agent.Cli` persists the user prompt to `ILocalSessionRepository` upon submission and saves the completed assistant reply upon `OnTurnCompleteAsync` (or marks partial/cancelled turns cleanly). One-shot mode (`cpa "..."`) runs ephemerally by default without mutating saved workspace REPL sessions.

## Disconnect, Reconnect, and Cancellation

1. **Client-initiated cancellation (`Ctrl+C`):** `Agent.Cli` immediately cancels its local per-turn `CancellationTokenSource` (killing any running child process and aborting any pending `[y/N]` approval prompt) and invokes `CancelTurnAsync(sessionId)`. `AgentOrchestrator` cancels the server's per-turn `CancellationTokenSource`, emits `OnToolCancelledAsync(callId)` for any in-flight tool call, and aborts `ILlmProvider.StreamTurnAsync`.
2. **Transient network drop & cold restore (`InitialHistory`):** `HubConnectionBuilder.WithAutomaticReconnect()` reconnects and calls `StartSessionAsync` with `ResumeSessionId` and tail-truncated `InitialHistory` (capped at `MaxHistoryMessagesPerSession` and `<= 512 KB` JSON to stay safely under the 2 MB SignalR limit):
   - **Warm reconnect (session still in server RAM, not `Closed`):** `AgentOrchestrator` atomically rebinds `ConnectionId`, sets `Status = Active`, clears `DisconnectedAt`, and **ignores** `InitialHistory` (avoiding duplicate messages).
   - **Cold restore (server restarted, grace period expired, or older session chosen via `/sessions`):** `AgentOrchestrator` creates a new in-memory session preserving `ResumeSessionId ?? Guid.NewGuid()`, seeds `IMessageRepository` via `SeedIfEmptyAsync`, and lets `ILlmProvider` re-hydrate context on the next turn.
3. **Permanent disconnect & grace window:** `AgentHub.OnDisconnectedAsync` immediately cancels any in-flight turn for that connection (without persisting an incomplete assistant reply), updates `Status = SessionStatus.Disconnected`, and sets `DisconnectedAt = DateTimeOffset.UtcNow`. `SessionCleanupWorker` only removes `Disconnected` sessions whose `DisconnectedAt` is older than `Server:SessionIdleTimeoutMinutes` (5m) — live `Active` sessions are never evicted during user think-time — calling `ILlmProvider.EndSessionAsync(sessionId)` and clearing `IMessageRepository`.
