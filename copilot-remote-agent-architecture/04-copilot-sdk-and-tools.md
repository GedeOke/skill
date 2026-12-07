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

### How It Works
1. `src/Agent.VsCodeBridge` is a custom, free, in-repo TypeScript VS Code extension (around 100 to 150 lines using Node's built-in `http` module and VS Code's `vscode.lm` API; packaged locally as a `.vsix` with no Marketplace publishing required).
2. On activation, the extension starts a localhost-only HTTP/SSE server bound strictly to `127.0.0.1:<port>` (configured in `appsettings.json` under `LlmProvider:VsCodeBridge:BaseUrl`). Because it binds only to loopback on the same PC, no extra bridge secret is required.
3. Localhost HTTP/SSE contract exposed by `Agent.VsCodeBridge`:
   - `GET /health`: returns `200 OK` with `{ "status": "ok", "copilotAvailable": true }` when at least one `copilot` model is available.
   - `GET /models`: returns JSON list of model families from `vscode.lm.selectChatModels({ vendor: 'copilot' })`.
   - `POST /chat/stream`: accepts `{ model, messages, tools }` and returns `text/event-stream` (`data: {"type":"token","delta":"..."}`, `data: {"type":"tool_call","id":"...","name":"...","arguments":{...}}`, `data: {"type":"done"}`).
4. When `VsCodeLmBridgeProvider` receives a `tool_call` event (`callId`, `name`, `arguments`), `Agent.Server` invokes `executeToolAsync` (proxying to the laptop via SignalR) and sends the updated conversation history on the next `POST /chat/stream` call.
5. **Required `vscode.lm` Tool History Pair:** Inside `Agent.VsCodeBridge`, every completed tool call must be reconstructed into two consecutive VS Code chat messages with the exact same `callId`:
   - `vscode.LanguageModelChatMessage.Assistant([new vscode.LanguageModelToolCallPart(callId, name, input)])`
   - `vscode.LanguageModelChatMessage.User([new vscode.LanguageModelToolResultPart(callId, [new vscode.LanguageModelTextPart(output)])])`

### Operational Constraint
- VS Code must remain open in the Windows user session on the PC. On the first model call, VS Code prompts once to grant the bridge extension access to Copilot.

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

`RemoteToolFactory` wraps each tool using `Microsoft.Extensions.AI.AIFunctionFactory.Create(...)` so every invocation dispatches to `IAgentClient.ExecuteToolAsync(...)` over SignalR and logs to `IToolAuditRepository`.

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
