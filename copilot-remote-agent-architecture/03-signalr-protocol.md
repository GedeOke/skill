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

    // Bi-directional RPC: PC Server awaits local execution result from Laptop CLI
    Task<ToolCallResult> ExecuteToolAsync(ToolCallRequest request, CancellationToken ct);
}
```

## Wire DTOs

```csharp
public sealed record ChatHistoryItemDto(string Role, string Content);

public sealed record SessionStartRequest(
    string ClientMachineName,
    string WorkspaceRoot,
    string ClientOs,
    string ShellName,
    string? PreferredModel,
    Guid? ResumeSessionId,
    IReadOnlyList<ChatHistoryItemDto>? InitialHistory = null);

public sealed record ToolCallRequest(
    Guid CallId,
    string ToolName,
    string ArgumentsJson);

public sealed record ToolCallResult(
    Guid CallId,
    bool Succeeded,
    string Decision,
    string Output,
    string? ErrorMessage,
    int DurationMs);
```

## Hub Configuration Requirements

Configure SignalR on `Agent.Server` (`Program.cs`) for long-running agent turns and large file payloads:

- `MaximumReceiveMessageSize`: raise from the default 32 KB to `2 * 1024 * 1024` (2 MB) so `read_file` and command outputs pass cleanly without dropping the connection.
- `ClientTimeoutInterval`: set to `TimeSpan.FromMinutes(3)` and `KeepAliveInterval` to `TimeSpan.FromSeconds(15)` so waiting for a human approval prompt `[Y/n]` on the laptop does not trigger a false disconnect.
- `MaximumParallelInvocationsPerClient`: set to `4` (must be `> 1`). Because `AgentHub` instances are transient per invocation, `AgentOrchestrator` injects `IHubContext<AgentHub, IAgentClient>` to call `Clients.Client(connectionId).ExecuteToolAsync(req, ct)` and relies on `MaximumParallelInvocationsPerClient > 1` so client results and `CancelTurnAsync` never deadlock while `SendPromptAsync` is in flight.

## Disconnect, Reconnect, and Cancellation

1. **Client-initiated cancellation (`Ctrl+C`):** `Agent.Cli` calls `CancelTurnAsync(sessionId)`. `AgentOrchestrator` cancels the per-turn `CancellationTokenSource`, aborts any pending `ExecuteToolAsync` invocation, and notifies Copilot SDK to stop generation.
2. **Transient network drop:** `HubConnectionBuilder.WithAutomaticReconnect()` reconnects automatically and calls `StartSessionAsync` with `ResumeSessionId`. `AgentOrchestrator` looks up the session via `ISessionRepository`, rebinds the new `ConnectionId`, and resumes the existing Copilot session if still within the grace period.
3. **Permanent disconnect:** `AgentHub.OnDisconnectedAsync` marks the session as `Disconnected` in `ISessionRepository` and starts a 5-minute grace window. If the laptop does not reconnect within 5 minutes, a background cleanup worker disposes the `CopilotSession` and marks it `Closed`.
