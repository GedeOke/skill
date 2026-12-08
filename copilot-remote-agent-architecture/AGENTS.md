# AGENTS.md - CopilotRemoteAgent

Copy this file to the root of your `CopilotRemoteAgent` repository on the PC server (alongside `docs/architecture/`). AI coding agents read this file first to orient to project rules, architecture modules, build commands, and verification gates.

## Project Summary

`CopilotRemoteAgent` is a Split-Brain AI Chat and Coding Agent built on .NET 10:
- **PC Server (`Agent.Server` + `Agent.VsCodeBridge`):** ASP.NET Core SignalR host exposing a remote reasoning gateway backed by the PC's VS Code GitHub Copilot login (`vscode.lm`) or optional `GitHub.Copilot.SDK`.
- **Laptop Client (`Agent.Cli`):** Cross-compiled single-file .NET 10 CLI that streams answers and executes every file/shell tool locally on the laptop inside the user's workspace.

## Architecture Routing (Read Only What Your Task Needs)

Always read [ARCHITECTURE.md](./ARCHITECTURE.md) first on a cold start, then load only the module matching your current task:

| Task Area | Module to Read |
| :--- | :--- |
| Solution layout, project references, split-brain boundaries | [01-system-topology.md](./01-system-topology.md) |
| Domain entities, Repository Pattern interfaces, In-Memory server stores, JSON CLI profiles | [02-repository-layer.md](./02-repository-layer.md) |
| SignalR Hub (`IAgentServer`/`IAgentClient`), `IHubContext`, streaming, reconnect | [03-signalr-protocol.md](./03-signalr-protocol.md) |
| `ILlmProvider`, `Agent.VsCodeBridge` (`vscode.lm` tool calling), `CopilotSdkLlmProvider`, laptop tools | [04-copilot-sdk-and-tools.md](./04-copilot-sdk-and-tools.md) |
| HTTPS/TLS, certificate thumbprint pinning, `WorkspaceGuard`, `PermissionPolicy`, denylist | [05-security-and-guardrails.md](./05-security-and-guardrails.md) |
| 0-to-live production runbook, `.vsix` packaging, Task Scheduler, single-file CLI, phased roadmap | [06-operations-and-roadmap.md](./06-operations-and-roadmap.md) |
| `appsettings.json`, `appsettings.Local.json`, `IOptions<T>`, Kestrel DNS bind, self-signed `.pfx`, NuGet Artifactory | [07-configuration-schema.md](./07-configuration-schema.md) |
| Terminal UI/UX, `Spectre.Console` layout, slash commands, `@file` mentions, diff approval, `NO_COLOR`/`--plain` | [08-cli-ui-ux.md](./08-cli-ui-ux.md) |

## Non-Negotiable Engineering Rules

1. **Strict Layer Dependencies:** `Agent.Domain` must reference zero project or external NuGet packages outside the .NET 10 BCL and owns canonical tool names/schemas (`ToolNames`, `LlmToolDefinition`) plus pure domain contracts (`LlmToolCall`, `LlmToolResult`, `LlmTurnRequest`, `LlmStreamChunk`, `SessionStatus`). Split `Agent.Infrastructure.Server` (in-memory stores + `ILlmProvider` implementations) from `Agent.Infrastructure.Client` (JSON CLI stores) so `Agent.Cli` never pulls server LLM SDKs and `Agent.Infrastructure.Server` never references `Agent.Server`. `AgentOrchestrator` maps between `Agent.Domain` and `Agent.Shared` DTOs (`ToolCallRequest`, `ToolCallResult` with `string CallId`).
2. **Repository Pattern Everywhere (Zero SQL/DB):** Never access `ConcurrentDictionary` state directly from `AgentHub` or raw JSON files from CLI command handlers. Always go through `ISessionRepository`, `IMessageRepository`, `IClientProfileRepository`, and `ILocalSessionRepository` (per-workspace local sessions on the laptop). Do not add SQL, SQLite, or EF Core dependencies; server state is strictly in-memory for active/grace-period sessions.
3. **SignalR Server-to-Client RPC Safety & Lifetimes:** `AgentHub` is transient per invocation; register `AgentOrchestrator` and `ILlmProvider` as **Singletons** (using `IHttpClientFactory` in `VsCodeLmBridgeProvider`). `AgentHub` must verify `session.ConnectionId == Context.ConnectionId` on session-scoped calls, `AgentOrchestrator` must enforce a single active turn per session, and `SignalR:MaximumParallelInvocationsPerClient` must remain `> 1`. Because SignalR does not propagate `ExecuteToolAsync`'s server `CancellationToken` to the client, emit `IAgentClient.OnToolCancelledAsync(callId)` and cancel the CLI's local per-turn CTS on `Ctrl+C`.
4. **Zero Hardcoded Hostnames or Secrets:** Read host/bind addresses, port, TLS cert config, `AuthOptions` (default `Enabled: true` on LAN), active provider, `FileLoggingOptions` (`%LOCALAPPDATA%` default with env-var expansion), timeouts, and limits from `appsettings.json` + gitignored `appsettings.Local.json` + `COPILOT_AGENT__*` env vars via `IOptions<T>` with recursive validation (`[OptionsValidator]` / `[ValidateObjectMembers]` / `IValidateOptions<T>` + `.ValidateOnStart()`). Pin `ContentRootPath = AppContext.BaseDirectory` in `Agent.Server/Program.cs`. Never commit `appsettings.Local.json`, `.pfx` files, or real corporate hostnames.
5. **Strict Tool Isolation & Guardrails:** PC server must never execute file or shell tools on the PC host. Every file tool, `@file` mention, and `run_command.workingDir` on the laptop must pass through `WorkspaceGuard.ResolveSafePath(...)` (resolving intermediate directory symlinks/junctions even for new files, rejecting UNC/device/NTFS ADS paths, and blocking sensitive filenames case-insensitively). `ShellCommandTool` must enforce denylist checks, async stdout/stderr reading with byte cap, clamped `[1, 120]`s timeout, env scrubbing (`COPILOT_AGENT__*`), and process-tree kill.
6. **VS Code LM API & Bridge Rules (Verified):** In `Agent.VsCodeBridge`, there is no `System` role in `vscode.lm` (send system instructions as the first `LanguageModelChatMessage.User` message). First-time consent must be triggered by `agentBridge.authorize` and checked via `context.languageModelAccessInformation.canSendRequest(model) === true`. Protect `127.0.0.1` against browser DNS rebinding (`Host` check, reject `Origin`, require `Content-Type: application/json`, plus auto-managed `X-Bridge-Token`). Wire `req.on('close')` to `vscode.CancellationTokenSource.cancel()`. For multi-step turns (capped by `MaxToolStepsPerTurn`), group all tool calls from one model step into a single `LanguageModelChatMessage.Assistant([text?, ...toolCallParts])` followed by a single `LanguageModelChatMessage.User([...toolResultParts])` with matching `callId`.
7. **Terminal UI Hygiene & Concurrency Safety:** Follow `08-cli-ui-ux.md` dials (`ENERGY 1 / RHYTHM 1 / MOTION 1`). No giant ASCII banners, no decorative emojis in tool status lines, no hardcoded hex colors, escape all raw LLM text with `Markup.Escape(...)`, serialize terminal output/prompts with `SemaphoreSlim(1, 1)`, use cancellable key input (`Console.KeyAvailable` + `Task.Delay`), route UI chrome/prompts to `stderr` when stdout is redirected, and support `--plain` and `NO_COLOR`.

## Build & Verification Commands (PC Server)

- **Restore & Test (.NET 10, uses workstation global Artifactory NuGet config):**
  ```powershell
  dotnet restore
  dotnet build --no-restore
  dotnet test --no-build
  ```
- **Build `Agent.VsCodeBridge` (TypeScript):**
  ```powershell
  Set-Location src/Agent.VsCodeBridge
  npm install
  npm run compile
  ```

## Git & Delivery Workflow

- Create a feature branch from `main` named `feature/<feature-name>` before writing code.
- Use commit prefix format: `[Add]::`, `[Update]::`, `[Hotfix]::`, or `[Delete]::`.
- Implement and verify with `dotnet test` on the feature branch before merging into `main`.
- Never run `git push` or publish binaries without explicit user confirmation.
- Follow the 4 phases in [06-operations-and-roadmap.md](./06-operations-and-roadmap.md) in order; do not skip tests or guardrails to rush ahead.
