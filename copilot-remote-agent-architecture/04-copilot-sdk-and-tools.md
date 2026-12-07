---
name: llm-providers-and-tools
scope: ai-runtime-and-tooling
read_when: Implementing ILlmProvider (VsCodeLmBridgeProvider or CopilotSdkLlmProvider), enforcing tool isolation, or building local laptop tools.
depends_on: [01-system-topology.md, 03-signalr-protocol.md, 07-configuration-schema.md]
---

# 04. LLM Providers (`ILlmProvider`) & Local Tool Execution

`AgentOrchestrator` never talks directly to a specific Copilot runtime. Instead, it depends on `ILlmProvider` in `Agent.Domain/Interfaces/ILlmProvider.cs`. The active provider is selected via `LlmProvider:ActiveProvider` in `appsettings.json` (`"VsCodeBridge"` or `"CopilotSdk"`).

## Provider Abstraction (`Agent.Domain/Interfaces/ILlmProvider.cs`)

`ILlmProvider` uses pure domain records (`LlmToolCall`, `LlmToolResult`, `LlmTurnRequest`, `LlmStreamChunk`) defined inside `Agent.Domain` so `Agent.Domain` keeps zero project references to `Agent.Shared`. `AgentOrchestrator` maps between these domain types and SignalR DTOs (`ToolCallRequest`, `ToolCallResult`).

```csharp
public sealed record LlmToolCall(string CallId, string ToolName, string ArgumentsJson);
public sealed record LlmToolResult(string CallId, bool Succeeded, string Output, string? ErrorMessage);

public interface ILlmProvider
{
    Task<IReadOnlyList<string>> ListModelsAsync(CancellationToken ct = default);

    IAsyncEnumerable<LlmStreamChunk> StreamTurnAsync(
        LlmTurnRequest request,
        Func<LlmToolCall, CancellationToken, Task<LlmToolResult>> executeToolAsync,
        CancellationToken ct = default);

    Task<bool> IsHealthyAsync(CancellationToken ct = default);
}
```

## Provider A: `VsCodeLmBridgeProvider` (Default when using VS Code Copilot Login)

Use this provider when GitHub Copilot is signed in inside VS Code on the PC and GitHub Copilot CLI is not separately logged in.

### How It Works (Verified Against Official VS Code `vscode.lm` API)
1. `src/Agent.VsCodeBridge` is a custom, free, in-repo TypeScript VS Code extension (around 100 to 150 lines using Node's built-in `http` module and VS Code's `vscode.lm` API; packaged locally as a `.vsix` with no Marketplace publishing required).
2. **One-Time User Consent Command:** Official VS Code docs require first-time `selectChatModels` / `sendRequest` consent to be triggered by a user-initiated action. The extension contributes one Command Palette command: `Copilot Remote Bridge: Authorize Copilot Access` (`agentBridge.authorize`). Running it once opens VS Code's consent dialog; afterward, `context.languageModelAccessInformation.canSendRequest(model)` returns `true` without showing UI. The extension also listens to `vscode.lm.onDidChangeChatModels` to refresh its cached model list.
3. On activation, the extension starts a localhost-only HTTP/SSE server bound strictly to `127.0.0.1:<port>` (configured in `appsettings.json` under `LlmProvider:VsCodeBridge:BaseUrl`). Because it binds only to loopback on the same PC, no extra bridge secret is required.
4. Localhost HTTP/SSE contract exposed by `Agent.VsCodeBridge`:
   - `GET /health`: checks `canSendRequest(model) === true` and returns `200 OK` with `{ "status": "ok", "copilotAuthorized": true }` (or `503` if consent has not been granted yet).
   - `GET /models`: returns JSON list of model families from `vscode.lm.selectChatModels({ vendor: 'copilot' })`.
   - `POST /chat/stream`: accepts `{ model, messages, tools }` and returns `text/event-stream` (`data: {"type":"token","delta":"..."}`, `data: {"type":"tool_call","callId":"...","name":"...","arguments":{...}}`, `data: {"type":"done"}`, or `data: {"type":"error","code":"NoPermissions|NotFound|Blocked","message":"..."}`).
5. **Private Tools & Stateless History:** `options.tools` accepts private `LanguageModelChatTool[]` definitions directly (no need to register them in global `vscode.lm.tools`). Because `model.sendRequest` is stateless, `Agent.Server` sends the full active turn history on each request.
6. **No `System` Role in `vscode.lm`:** VS Code's Language Model API supports only `LanguageModelChatMessage.User` and `LanguageModelChatMessage.Assistant` (no `System` role). `Agent.VsCodeBridge` maps the initial system instructions (laptop OS, shell, tool rules) to the first `LanguageModelChatMessage.User(...)` message.
7. **Required `vscode.lm` Tool History Pair:** Inside `Agent.VsCodeBridge`, every completed tool call must be reconstructed into two consecutive VS Code chat messages with the exact same `callId`:
   - `vscode.LanguageModelChatMessage.Assistant([new vscode.LanguageModelToolCallPart(callId, name, input)])`
   - `vscode.LanguageModelChatMessage.User([new vscode.LanguageModelToolResultPart(callId, [new vscode.LanguageModelTextPart(output)])])`
8. **Error Handling:** Map `vscode.LanguageModelError` codes (`NoPermissions`, `NotFound`, `Blocked` for quota limits) into structured SSE error events so `Agent.Cli` shows an actionable message.

### Operational Constraint
- VS Code must remain open in the Windows user session on the PC. Run `Copilot Remote Bridge: Authorize Copilot Access` once from the VS Code Command Palette (`Ctrl+Shift+P`) to persist consent.

## Provider B: `CopilotSdkLlmProvider` (Optional Headless Mode)

Use this provider when GitHub Copilot CLI is installed and logged in on the PC (`copilot` -> `/login`) and you want a headless Windows Service with no VS Code window open.

### Strict PC Isolation via `AvailableTools`
When creating a `CopilotSession` with `GitHub.Copilot.SDK`, pass an explicit `AvailableTools` allowlist containing **only** the six client-proxied tool names from `Agent.Shared.Constants.ToolNames`. Built-in Copilot CLI tools that touch the PC's own filesystem or shell are excluded by omission:

```csharp
var proxyTools = _remoteToolFactory.CreateForConnection(connectionId, sessionId);

var session = await _copilotClient.CreateSessionAsync(new SessionConfig
{
    Model = model,
    Tools = proxyTools,
    AvailableTools = ToolNames.All,
    OnPermissionRequest = async (req, _) =>
    {
        var allowed = ToolNames.All.Contains(req.ToolName);
        return new PermissionRequestResult { Kind = allowed ? "approved" : "denied" };
    }
});
```

`RemoteToolFactory` wraps each tool using `Microsoft.Extensions.AI.AIFunctionFactory.Create(...)` so every invocation dispatches to `IAgentClient.ExecuteToolAsync(...)` over SignalR and logs the result via Serilog.

## Local Tool Catalog (Implemented in `Agent.Cli/Execution/Tools`)

Regardless of which `ILlmProvider` is active on the PC, every tool runs strictly on the laptop inside the directory where `Agent.Cli` was launched:

| Tool Name | Arguments | Local Behavior on Laptop | Output Cap | Default Approval |
| :--- | :--- | :--- | :--- | :--- |
| `list_directory` | `path?`, `maxDepth?` (default 2) | Lists files and folders while skipping `.git`, `node_modules`, `bin`, and `obj`. | 500 entries | Auto-approve |
| `read_file` | `path`, `startLine?`, `endLine?` | Reads UTF-8 text lines with line numbers. Rejects binary files. | 400 lines / 32 KB | Auto-approve |
| `search_files` | `pattern`, `path?`, `fileGlob?` | Runs case-insensitive or regex search across workspace files. | 100 matches | Auto-approve |
| `write_file` | `path`, `content` | Creates parent directories if needed and writes the full file content. | Status + byte count | User prompt |
| `edit_file` | `path`, `target`, `replacement` | Exact-match replacement; fails safely if `target` is missing or ambiguous. Shows unified diff before confirmation. | Status + diff summary | User prompt |
| `run_command` | `command`, `workingDir?`, `timeoutSeconds?` (max 120) | Runs command in the laptop's native shell (`pwsh`/`cmd` on Windows, `bash`/`zsh` on Unix) and captures stdout/stderr + exit code. | 32 KB combined | User prompt |

## System Prompt Context Injection

At session start, `AgentOrchestrator` builds the system prompt from metadata sent by `Agent.Cli`:
- Target OS (`Windows`, `macOS`, `Linux`) and active shell (`pwsh`, `cmd`, `bash`).
- Workspace root folder name (relative paths preferred in all tool calls).
- Instruction to inspect files with `read_file` or `search_files` before editing, and to keep shell commands concise and non-interactive.
