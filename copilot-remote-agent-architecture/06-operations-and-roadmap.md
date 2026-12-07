---
name: operations-and-roadmap
scope: deployment-and-delivery
read_when: Hosting Agent.Server on Windows (Task Scheduler or Windows Service), publishing the laptop CLI binary, or planning implementation phases.
depends_on: [ARCHITECTURE.md, 02-repository-layer.md, 05-security-and-guardrails.md, 07-configuration-schema.md]
---

# 06. Operations (Windows Server Hosting) & Implementation Roadmap

## Prerequisites Before First Run

1. **Copilot Backend on PC (choose one via `appsettings.json`):**
   - **VS Code Bridge (`ActiveProvider = "VsCodeBridge"`):** VS Code installed and signed in to GitHub Copilot, plus `Agent.VsCodeBridge` extension installed.
   - **Copilot SDK (`ActiveProvider = "CopilotSdk"`):** GitHub Copilot CLI installed and signed in (`copilot` -> `/login`).
2. **Self-Signed TLS Certificate & Firewall on PC:** Generate a self-signed `.pfx` certificate with PowerShell (see [07-configuration-schema.md](./07-configuration-schema.md)), set `Server:Tls:CertificatePath` in `appsettings.Local.json`, and allow inbound traffic on `Server:Port` for Domain/Private firewall profiles.
3. **Optional API Key:** For single-user internal LAN use, set `Auth:Enabled` to `false` in `appsettings.Local.json` (or set `Auth:Enabled` to `true` with a simple `Auth:ApiKey` value in `appsettings.Local.json` and `profiles.json`). No separate environment variables are required.
4. **NuGet Artifactory Feed:** Reuse the PC's existing global NuGet Artifactory configuration (`%APPDATA%\NuGet\NuGet.Config` or corporate credential provider) so `dotnet restore` works out of the box with no extra Artifactory environment variables. A repo-root `nuget.config` is optional and only needed on machines without global Artifactory setup.

## Hosting Modes on Windows PC

### Mode A: User-Session Hosting via Task Scheduler (Required for `VsCodeBridge`, Works Without Local Admin)

Because `vscode.lm` runs inside VS Code's Extension Host, `Agent.Server` and VS Code must run inside your Windows user session:
1. Publish `Agent.Server` to a user-writable folder (e.g., `%LOCALAPPDATA%\CopilotRemoteAgent\server`).
2. Create a Windows Task Scheduler task under your own user account:
   - Trigger: **At log on**
   - Action: start `Agent.Server.exe`
   - Settings: **Restart on failure** (every 1 minute, up to 3 attempts), uncheck "Stop the task if it runs longer than 3 days".
3. Keep VS Code open on the PC (can stay minimized; lock the Windows screen rather than signing out).

### Mode B: Headless Windows Service (Optional, Requires `ActiveProvider = "CopilotSdk"` + Local Admin)

When using `CopilotSdkLlmProvider`, register `builder.Services.AddWindowsService(o => o.ServiceName = "CopilotRemoteAgent")`:

```powershell
dotnet publish src/Agent.Server -c Release -o C:\Services\CopilotRemoteAgent
sc.exe create CopilotRemoteAgent binPath="C:\Services\CopilotRemoteAgent\Agent.Server.exe" start=auto
sc.exe failure CopilotRemoteAgent reset=86400 actions=restart/5000/restart/10000/restart/30000
sc.exe start CopilotRemoteAgent
```

Configure the Windows Service **Log On** account to your Windows user account (not `LocalSystem`) so Copilot CLI can read its stored authentication state.

### PC Power & Reliability Checklist

- Set Windows Power Plan to **Never** sleep or hibernate when plugged in (display turn-off remains enabled).
- Run `SessionCleanupWorker` (`BackgroundService`) on the interval from `Server:CleanupIntervalSeconds` to query `ISessionRepository.GetIdleSessionsBeforeAsync(...)` and dispose expired sessions.
- Expose `GET /health` using `LlmProviderHealthCheck` (verifies active `ILlmProvider` reachability and SQLite connectivity).
- Write rolling daily logs via Serilog to `Logging:LogDirectory` with retention from `Logging:RetentionDays`.

## Packaging `Agent.Cli` for the Laptop

Publish a single self-contained binary per target OS so the laptop needs no .NET SDK installed:

```powershell
# Windows x64 laptop
dotnet publish src/Agent.Cli -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -o dist/win-x64

# macOS Apple Silicon laptop
dotnet publish src/Agent.Cli -c Release -r osx-arm64 --self-contained true -p:PublishSingleFile=true -o dist/osx-arm64

# Linux x64 laptop
dotnet publish src/Agent.Cli -c Release -r linux-x64 --self-contained true -p:PublishSingleFile=true -o dist/linux-x64
```

Place the binary in a folder on the laptop's `PATH` and run `agent init` once to create the profile via `JsonClientProfileRepository`.

## Phased Implementation Roadmap

### Phase 1: Configuration, Persistence & MVP Chat Streaming
- Create `CopilotRemoteAgent.slnx` with `Agent.Domain`, `Agent.Shared`, `Agent.Infrastructure`, `Agent.Server`, `Agent.Cli`, and `Agent.VsCodeBridge`.
- Implement `IOptions<T>` configuration bindings and startup validation (`appsettings.json` + `appsettings.Local.json`).
- Implement `ISessionRepository` and `IMessageRepository` (SQLite) plus `IClientProfileRepository` (JSON).
- Build `Agent.VsCodeBridge` (`vscode.lm` localhost bridge) and `VsCodeLmBridgeProvider`.
- Wire `ApiKeyMiddleware`, HTTPS Kestrel binding, `AgentHub` streaming, and `Agent.Cli` REPL + one-shot mode.

### Phase 2: Read-Only Agent & Workspace Guard
- Wire tool call forwarding over SignalR (`ExecuteToolAsync`) and `IToolAuditRepository`.
- Implement `WorkspaceGuard`, `ToolDispatcher`, `list_directory`, `read_file`, and `search_files` in `Agent.Cli`.
- Add unit tests for `WorkspaceGuard` path traversal blocking, options validation, and orchestrator dispatch.

### Phase 3: Write/Shell Agent & Interactive Permission UI
- Add `write_file`, `edit_file` (with diff preview), and `run_command` (with timeout + denylist).
- Build `Spectre.Console` approval prompts (`safe`, `strict`, `yolo` modes) and `Ctrl+C` turn cancellation.

### Phase 4: Optional Copilot SDK Provider, Hardening & Distribution
- Add `CopilotSdkLlmProvider` (`GitHub.Copilot.SDK` + `AvailableTools` allowlist) selectable via `appsettings.json`.
- Configure Task Scheduler / Windows Service hosting, `SessionCleanupWorker`, `LlmProviderHealthCheck`, and single-file CLI packaging.
