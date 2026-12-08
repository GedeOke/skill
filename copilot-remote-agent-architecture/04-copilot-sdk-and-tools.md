---
name: llm-providers-and-tools
scope: ai-runtime-and-tooling
read_when: Implementing ILlmProvider (VsCodeLmBridgeProvider or CopilotSdkLlmProvider), enforcing tool isolation, or building local laptop tools.
depends_on: [01-system-topology.md, 03-signalr-protocol.md, 07-configuration-schema.md]
---

# 04. LLM Providers (`ILlmProvider`) & Local Tool Execution

`AgentOrchestrator` never talks directly to a specific Copilot runtime. Instead, it depends on `ILlmProvider` in `Agent.Domain/Interfaces/ILlmProvider.cs`. The active provider is selected via `LlmProvider:ActiveProvider` in `appsettings.json` (`"VsCodeBridge"` or `"CopilotSdk"`).

## Provider Abstraction (`Agent.Domain/Interfaces/ILlmProvider.cs`)

`ILlmProvider` uses pure domain records defined inside `Agent.Domain` (`Agent.Domain/Tools/LlmToolDefinition.cs` and `Agent.Domain/Interfaces/ILlmProvider.cs`) so `Agent.Domain` and `Agent.Infrastructure.Server` have zero references to `Agent.Shared` or `Agent.Server`. `AgentOrchestrator` maps between these domain types and SignalR DTOs (`ToolCallRequest`, `ToolCallResult`).

```csharp
public sealed record LlmToolDefinition(string Name, string Description, string InputSchemaJson);
public sealed record LlmToolCall(string CallId, string ToolName, string ArgumentsJson);
public sealed record LlmToolResult(string CallId, bool Succeeded, string Output, string? ErrorMessage);

public sealed record LlmTurnRequest(
    Guid SessionId,
    string Model,
    string SystemPrompt,
    IReadOnlyList<ConversationMessage> History,
    IReadOnlyList<LlmToolDefinition> Tools);

public sealed record LlmStreamChunk(
    string? TextDelta,
    string? ErrorCode = null,
    string? ErrorMessage = null,
    bool IsComplete = false);

public interface ILlmProvider
{
    Task<IReadOnlyList<string>> ListModelsAsync(CancellationToken ct = default);

    IAsyncEnumerable<LlmStreamChunk> StreamTurnAsync(
        LlmTurnRequest request,
        Func<LlmToolCall, CancellationToken, Task<LlmToolResult>> executeToolAsync,
        CancellationToken ct = default);

    // Disposes provider-managed session resources (no-op for stateless VsCodeLmBridgeProvider;
    // disposes CopilotSession for CopilotSdkLlmProvider).
    Task EndSessionAsync(Guid sessionId, CancellationToken ct = default);

    Task<bool> IsHealthyAsync(CancellationToken ct = default);
}
```

## Provider A: `VsCodeLmBridgeProvider` (Default when using VS Code Copilot Login)

Use this provider when GitHub Copilot is signed in inside VS Code on the PC and GitHub Copilot CLI is not separately logged in.

### How It Works (Verified Against Official VS Code `vscode.lm` API)
1. `src/Agent.VsCodeBridge` is a custom, free, in-repo TypeScript VS Code extension (using Node's built-in `http` module and VS Code's `vscode.lm` API; packaged locally as a `.vsix` with no Marketplace publishing required).
2. **One-Time User Consent Command:** Official VS Code docs require first-time `selectChatModels` / `sendRequest` consent to be triggered by a user-initiated action. The extension contributes one Command Palette command (`agentBridge.authorize` — `Copilot Remote Bridge: Authorize Copilot Access`) and one setting (`agentBridge.port`, default `5155`, matching `LlmProvider:VsCodeBridge:BaseUrl`). Running `agentBridge.authorize` once opens VS Code's consent dialog; afterward, `context.languageModelAccessInformation.canSendRequest(model) === true` without showing UI. Listen to `vscode.lm.onDidChangeChatModels` to refresh the cached model list.
3. **Hardened Localhost-Only IPC (`127.0.0.1`):** On activation, the extension binds strictly to `127.0.0.1:<agentBridge.port>`, writes a random 256-bit bridge token to `%LOCALAPPDATA%\CopilotRemoteAgent\bridge.token` (user-ACL protected, configured via `LlmProvider:VsCodeBridge:TokenFilePath`), and rejects every request that:
   - does not match `Host: 127.0.0.1:<port>` (blocks browser DNS rebinding),
   - includes an `Origin` header (blocks browser cross-origin POSTs),
   - lacks a matching `X-Bridge-Token` header (compared in constant time), or
   - lacks `Content-Type: application/json` on `POST /chat/stream`.
4. **Localhost HTTP/SSE Contract:**
   - `GET /health`: returns `503` if `selectChatModels({ vendor: 'copilot' })` is empty or `canSendRequest(model) !== true`; returns `200 OK` with `{ "status": "ok", "copilotAuthorized": true, "modelCount": N }` when ready.
   - `GET /models`: returns JSON array `[{ "id": "...", "family": "...", "name": "...", "maxInputTokens": 128000 }]` from `vscode.lm.selectChatModels({ vendor: 'copilot' })`.
   - `POST /chat/stream`: accepts `{ "model": "<id-or-family>", "messages": [...], "tools": [{ "name", "description", "inputSchema" }] }` and returns `text/event-stream` with structured events:
     - `data: {"type":"token","delta":"..."}`
     - `data: {"type":"tool_call","callId":"...","name":"...","arguments":{...}}`
     - `data: {"type":"done"}`
     - `data: {"type":"error","code":"NoPermissions|NotFound|Blocked|Cancelled","message":"..."}`
   - **Cancellation propagation:** Wire `req.on('close', () => cts.cancel())` in `Agent.VsCodeBridge` so aborting the HTTP stream from `Agent.Server` immediately cancels `model.sendRequest`'s `vscode.CancellationToken`.
5. **Private Tools & Stateless Multi-Step Turn Loop (`VsCodeLmBridgeProvider`):**
   - `options.tools` accepts private `LanguageModelChatTool[]` definitions directly (no need to register them in global `vscode.lm.tools`).
   - Register `VsCodeLmBridgeProvider` as a **Singleton** using `IHttpClientFactory` with `HttpClient.Timeout = Timeout.InfiniteTimeSpan`, `HttpCompletionOption.ResponseHeadersRead`, and a per-read idle timeout via a linked `CancellationTokenSource` (`LlmProvider:VsCodeBridge:RequestTimeoutSeconds`).
   - **No `System` Role in `vscode.lm`:** Map `request.SystemPrompt` to the first `LanguageModelChatMessage.User(...)` message.
   - **Token/Character Budget Trimming:** Before building the request, trim oldest persisted `user`/`assistant` turns if needed to stay within the model's `maxInputTokens` budget (always keeping the initial system instruction and never splitting an in-turn tool call/result pair).
   - **Multi-Step Agentic Loop (capped by `LlmProvider:MaxToolStepsPerTurn`, default `25`):**
     1. Build a turn-scoped message list starting from `[systemPrompt, ...trimmedHistory]`.
     2. Call `POST /chat/stream`, yielding `LlmStreamChunk(delta)` tokens to `AgentOrchestrator` while collecting all `tool_call` SSE events (and assistant text emitted in that step) until `done`.
     3. If no `tool_call` events were emitted, exit the loop and yield `LlmStreamChunk(null, IsComplete: true)`.
     4. Execute collected tool calls via `executeToolAsync` (sequentially, so laptop interactive approval prompts never collide). Never throw on denied/blocked/failed tools; convert them into textual tool-result payloads so the model can react cleanly.
     5. Append **one** grouped `Assistant` message containing any step text plus **all** `LanguageModelToolCallPart(callId, name, inputObj)` items from that step, followed by **one** grouped `User` message containing **all** matching `LanguageModelToolResultPart(callId, [LanguageModelTextPart(output)])` items.
     6. Repeat from step 2 until no tool calls remain or `MaxToolStepsPerTurn` is reached (emitting a clear notice/error if the cap is exceeded).
6. **Error Handling:** Map `vscode.LanguageModelError` codes (`NoPermissions`, `NotFound`, `Blocked` for quota limits) into structured SSE error events so `Agent.Cli` shows an actionable 2-line message.

### Operational Constraint
- VS Code must remain open in the Windows user session on the PC. Run `Copilot Remote Bridge: Authorize Copilot Access` once from the VS Code Command Palette (`Ctrl+Shift+P`) to persist consent.

## Provider B: `CopilotSdkLlmProvider` (Optional Headless Mode)

Use this provider when GitHub Copilot CLI is installed and logged in on the PC (`copilot` -> `/login`) and you want a headless Windows Service with no VS Code window open.

### Strict Layer Decoupling & PC Isolation (`AvailableTools`)
`CopilotSdkLlmProvider` lives in `Agent.Infrastructure.Server` and has **zero** dependency on `Agent.Server`, SignalR, or `ConnectionId`. Instead, it stores a per-session `CopilotSession` and a mutable per-turn tool callback slot (`Func<LlmToolCall, CancellationToken, Task<LlmToolResult>>`) refreshed at the start of every `StreamTurnAsync` call — so SignalR reconnects (which change `ConnectionId` inside `AgentOrchestrator`) continue working seamlessly without recreating `CopilotSession`:

```csharp
// Inside CopilotSdkLlmProvider (Agent.Infrastructure.Server)
// Wrap request.Tools via Microsoft.Extensions.AI.AIFunctionFactory.Create so every invocation
// delegates to the active turn's executeToolAsync callback (mapped by AgentOrchestrator to SignalR).
var proxyTools = BuildProxyFunctions(request.SessionId, request.Tools);

var session = await _copilotClient.CreateSessionAsync(new SessionConfig
{
    Model = request.Model,
    SystemMessage = request.SystemPrompt, // Include summarized InitialHistory on cold restore if present
    Tools = proxyTools,
    AvailableTools = ToolNames.All,       // From Agent.Domain.Tools.ToolNames
    OnPermissionRequest = async (req, _) =>
    {
        var allowed = ToolNames.All.Contains(req.ToolName);
        return new PermissionRequestResult { Kind = allowed ? "approved" : "denied" };
    }
});
```

- When `SetModelAsync` changes a session's model or `EndSessionAsync(sessionId)` runs (on `/exit`, `/new`, or `SessionCleanupWorker` cleanup), `CopilotSdkLlmProvider` disposes the cached `CopilotSession` cleanly.
- On cold restore (`InitialHistory` non-empty when creating a new `CopilotSession`), `CopilotSdkLlmProvider` injects a concise conversation recap into the session's initial context so history survives server restarts.

## Local Tool Catalog (Implemented in `Agent.Cli/Execution/Tools`)

Regardless of which `ILlmProvider` is active on the PC, every tool runs strictly on the laptop inside the directory where `Agent.Cli` was launched. Output truncation respects `ClientProfile.MaxToolOutputBytes` (default `32768` bytes / 32 KB):

| Tool Name | Arguments | Local Behavior on Laptop | Output Cap | Default Approval (`safe`) |
| :--- | :--- | :--- | :--- | :--- |
| `list_directory` | `path?`, `maxDepth?` (default 2) | Lists files and folders via `WorkspaceGuard`, skipping `.git`, `node_modules`, `bin`, `obj`, and blocked sensitive files. | 500 entries | Auto-approve |
| `read_file` | `path`, `startLine?`, `endLine?` | Reads UTF-8 text lines with line numbers via `WorkspaceGuard`. Rejects binary files. Includes total line count and explicit truncation marker when capped. | 400 lines / `MaxToolOutputBytes` | Auto-approve |
| `search_files` | `pattern`, `path?`, `fileGlob?` | Runs case-insensitive or regex search across workspace files via `WorkspaceGuard`, automatically skipping sensitive/binary files. | 100 matches | Auto-approve |
| `write_file` | `path`, `content` | Validates target and ancestor symlinks via `WorkspaceGuard`, creates parent directories if needed, and writes content. | Status + byte count | User prompt `[y/N/a]` |
| `edit_file` | `path`, `target`, `replacement` | Exact-match replacement via `WorkspaceGuard` with CRLF/LF normalization during matching (preserving original file line endings on write); fails safely if `target` is missing or ambiguous. Shows unified diff before confirmation. | Status + diff summary | User prompt `[y/N/a]` |
| `run_command` | `command`, `workingDir?`, `timeoutSeconds?` (clamped `[1, 120]`) | Validates `workingDir` via `WorkspaceGuard`, checks denylist, strips `COPILOT_AGENT__*` env vars, runs in native shell (`pwsh`/`cmd` or `bash`/`zsh`), drains stdout/stderr asynchronously with streaming byte cap + exit code. | `MaxToolOutputBytes` combined | User prompt `[y/N]` |

## System Prompt Context Injection

At session start, `AgentOrchestrator` builds the system prompt from metadata stored in `AgentSession`:
- Target OS (`Windows`, `macOS`, `Linux`) and active shell (`ShellName`: `pwsh`, `cmd`, `bash`, `zsh`).
- Workspace root folder name (relative paths preferred in all tool calls).
- Instruction to inspect files with `read_file` or `search_files` before editing, and to keep shell commands concise and non-interactive.
