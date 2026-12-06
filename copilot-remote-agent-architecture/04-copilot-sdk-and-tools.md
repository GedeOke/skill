---
name: copilot-sdk-and-tools
scope: ai-runtime-and-tooling
read_when: Integrating GitHub.Copilot.SDK, enforcing AvailableTools allowlists, building AIFunctionFactory proxies, or implementing local laptop tools.
depends_on: [01-system-topology.md, 03-signalr-protocol.md]
---

# 04. Copilot SDK Integration & Local Tool Execution

## CopilotClient Lifecycle on the PC (`CopilotHostService`)

`CopilotHostService` is a singleton `IHostedService` in `Agent.Server` that owns one long-lived `CopilotClient` instance:

- On startup (`StartAsync`), it initializes `CopilotClient` and verifies that the local GitHub Copilot CLI runtime responds.
- On shutdown (`StopAsync`), it disposes active `CopilotSession` objects cleanly before terminating the client process.
- Each connected laptop CLI receives its own `CopilotSession` created from this shared `CopilotClient`, tracked by `AgentOrchestrator` and persisted via `ISessionRepository`.

## Strict PC Isolation via `AvailableTools`

When `AgentOrchestrator` creates a `CopilotSession`, it passes an explicit `AvailableTools` allowlist containing **only** the six client-proxied tool names from `Agent.Shared.Constants.ToolNames`. Built-in Copilot CLI tools that access the PC's own filesystem, git repository, or shell are excluded by omission.

```csharp
var proxyTools = _remoteToolFactory.CreateForConnection(connectionId, sessionId);

var session = await _copilotHost.Client.CreateSessionAsync(new SessionConfig
{
    Model = model,
    Tools = proxyTools,
    AvailableTools = ToolNames.All,
    OnPermissionRequest = async (req, _) =>
    {
        // Only approve tool calls belonging to our registered proxy allowlist.
        // Actual human approval happens on the laptop CLI before local execution.
        var allowed = ToolNames.All.Contains(req.ToolName);
        return new PermissionRequestResult { Kind = allowed ? "approved" : "denied" };
    }
});
```

## Proxy Tool Construction (`RemoteToolFactory`)

`RemoteToolFactory` uses `Microsoft.Extensions.AI.AIFunctionFactory.Create(...)` to wrap each tool signature in a C# delegate. When the model invokes a tool, the delegate serializes the arguments, calls `ExecuteToolAsync` on the target laptop via SignalR, records a `ToolExecutionLog` through `IToolAuditRepository`, and returns the string output to the Copilot session.

```csharp
AIFunctionFactory.Create(
    async (
        [Description("Relative path inside the laptop workspace")] string path,
        [Description("1-based start line, optional")] int? startLine,
        [Description("1-based end line, optional")] int? endLine,
        CancellationToken ct) =>
    {
        var argsJson = JsonSerializer.Serialize(new { path, startLine, endLine });
        return await DispatchToLaptopAsync(connectionId, sessionId, ToolNames.ReadFile, argsJson, ct);
    },
    ToolNames.ReadFile,
    "Reads lines from a file inside the user's laptop workspace.");
```

## Local Tool Catalog (Implemented in `Agent.Cli/Execution/Tools`)

Every tool runs strictly on the laptop inside the directory where the user launched `Agent.Cli`:

| Tool Name | Arguments | Local Behavior on Laptop | Output Cap | Default Approval |
| :--- | :--- | :--- | :--- | :--- |
| `list_directory` | `path?`, `maxDepth?` (default 2) | Lists files and folders while skipping `.git`, `node_modules`, `bin`, and `obj`. | 500 entries | Auto-approve |
| `read_file` | `path`, `startLine?`, `endLine?` | Reads UTF-8 text lines with line numbers. Rejects binary files. | 400 lines / 32 KB | Auto-approve |
| `search_files` | `pattern`, `path?`, `fileGlob?` | Runs case-insensitive or regex search across workspace files. | 100 matches | Auto-approve |
| `write_file` | `path`, `content` | Creates parent directories if needed and writes the full file content. | Status + byte count | User prompt |
| `edit_file` | `path`, `target`, `replacement` | Exact-match replacement; fails safely if `target` is missing or ambiguous. Shows unified diff before confirmation. | Status + diff summary | User prompt |
| `run_command` | `command`, `workingDir?`, `timeoutSeconds?` (max 120) | Runs command in the laptop's native shell (`pwsh`/`cmd` on Windows, `bash`/`zsh` on Unix) and captures stdout/stderr + exit code. | 32 KB combined | User prompt |

## System Prompt Context Injection

At session start, `AgentOrchestrator` builds the system prompt using metadata sent by `Agent.Cli`:
- Target OS (`Windows`, `macOS`, `Linux`) and active shell (`pwsh`, `cmd`, `bash`).
- Workspace root folder name (relative paths preferred in all tool calls).
- Instruction to inspect files with `read_file` or `search_files` before editing, and to keep shell commands concise and non-interactive.
