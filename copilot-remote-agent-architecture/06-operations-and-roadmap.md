---
name: operations-and-roadmap
scope: deployment-and-delivery
read_when: Taking the project from 0 to live production (prerequisites, build, packaging, PC hosting, laptop setup, verification checklist, and day-2 operations).
depends_on: [ARCHITECTURE.md, 02-repository-layer.md, 05-security-and-guardrails.md, 07-configuration-schema.md]
---

# 06. End-to-End Runbook (0 to Live Production) & Roadmap

## Stage 0: Machine & Toolchain Prerequisites

Verify on the Windows PC before building:
1. **Runtimes:** .NET 10 SDK (`dotnet --version`) and Node.js (`node -v`, for building `Agent.VsCodeBridge`).
2. **NuGet Artifactory:** Confirm `dotnet restore` resolves packages via the PC's existing global NuGet Artifactory configuration (`%APPDATA%\NuGet\NuGet.Config` or credential provider). No extra Artifactory environment variables are needed.
3. **Copilot Backend (choose one via `appsettings.json`):**
   - **VS Code Bridge (`ActiveProvider = "VsCodeBridge"`, default):** VS Code installed and signed in to GitHub Copilot.
   - **Copilot SDK (`ActiveProvider = "CopilotSdk"`, optional):** GitHub Copilot CLI installed and signed in (`copilot` -> `/login`).

## Stage 1: Build & Package All Deliverables (on PC)

### 1.1 Build and Install `Agent.VsCodeBridge` Locally (No Marketplace Needed)

```powershell
Set-Location src/Agent.VsCodeBridge
npm install
npm run compile
npx @vscode/vsce package -o ../../dist/agent-vscode-bridge.vsix
code --install-extension ../../dist/agent-vscode-bridge.vsix
```

Reload VS Code once so the extension activates and listens on `http://127.0.0.1:5155`.

### 1.2 Publish `Agent.Server` (.NET 10)

```powershell
dotnet test
dotnet publish src/Agent.Server -c Release -o "$env:LOCALAPPDATA\CopilotRemoteAgent\server"
```

### 1.3 Publish `Agent.Cli` Single-File Binary for Laptop

Publish one self-contained executable per target laptop OS so the laptop needs no .NET SDK installed:

```powershell
# Windows x64 laptop
dotnet publish src/Agent.Cli -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -o dist/win-x64

# macOS Apple Silicon laptop
dotnet publish src/Agent.Cli -c Release -r osx-arm64 --self-contained true -p:PublishSingleFile=true -o dist/osx-arm64

# Linux x64 laptop
dotnet publish src/Agent.Cli -c Release -r linux-x64 --self-contained true -p:PublishSingleFile=true -o dist/linux-x64
```

## Stage 2: PC Server Provisioning (Go Live on PC)

1. **Generate Self-Signed TLS Certificate:** Run the PowerShell snippet in [07-configuration-schema.md](./07-configuration-schema.md) to create `C:\Certs\copilot-agent.pfx` and copy its `SHA-256 Thumbprint`.
2. **Write `appsettings.Local.json`:** Place `appsettings.Local.json` in `%LOCALAPPDATA%\CopilotRemoteAgent\server\` with your PC hostname (`Server:Host`), port (`5150`), certificate path/password, `Auth:Enabled` (`false` for single-user trusted LAN, or `true` with `Auth:ApiKey`), and `"ActiveProvider": "VsCodeBridge"`.
3. **Allow Inbound Port in Windows Firewall (Domain/Private Only):**
   ```powershell
   New-NetFirewallRule -DisplayName "CopilotRemoteAgent HTTPS" -Direction Inbound -Protocol TCP -LocalPort 5150 -Profile Domain,Private -Action Allow
   ```
4. **Configure Always-On Hosting:**
   - **Mode A: Task Scheduler (Required for `VsCodeBridge`, works without Local Admin):**
     Create a Task Scheduler entry under your user account triggered **At log on**, starting `%LOCALAPPDATA%\CopilotRemoteAgent\server\Agent.Server.exe`, with restart-on-failure enabled (1-minute interval) and "Stop the task if it runs longer than 3 days" unchecked. Keep VS Code open (minimized is fine; lock screen instead of signing out).
   - **Mode B: Headless Windows Service (Optional when `ActiveProvider = "CopilotSdk"` + Local Admin):**
     Register `builder.Services.AddWindowsService(o => o.ServiceName = "CopilotRemoteAgent")`, install via `sc.exe create` + `sc.exe failure`, and set the service **Log On** account to your Windows user account.
5. **PC Power Settings:** Set Windows Power Plan to **Never** sleep or hibernate when plugged in (display turn-off remains enabled).
6. **First-Run Approval:** In VS Code on the PC, press `Ctrl+Shift+P` and run **`Copilot Remote Bridge: Authorize Copilot Access`** once, then click **Allow** on the consent dialog. Verify `curl.exe -k https://localhost:5150/health` returns `200 OK`.

## Stage 3: Laptop Client Provisioning

1. Copy `dist/win-x64/Agent.Cli.exe` (optionally renamed to `cpa.exe`) to a directory on the laptop's `PATH`.
2. Run `cpa init` once to create `~/.config/copilot-remote-agent/profiles.json` via `JsonClientProfileRepository`:
   - `serverUrl`: `https://<your-pc-hostname>:5150/agent-hub`
   - `pinnedCertThumbprint`: SHA-256 thumbprint printed in Stage 2
   - `apiKey`: empty if `Auth:Enabled` is `false`, or matching key if enabled
   - `permissionMode`: `safe`

## Stage 4: Live Production Verification Checklist

Run every check from the laptop terminal before relying on the agent in real repositories:

1. **Health Check:** `curl.exe -k https://<your-pc-hostname>:5150/health` returns `200 OK` (confirms Kestrel and `ILlmProvider` are healthy).
2. **Chat Streaming:** Run `cpa "reply with OK"` and verify streamed text arrives cleanly.
3. **Read-Only Tool Execution:** Inside a test folder on the laptop, ask `"list files in this directory"` and confirm `list_directory` returns the laptop's files, not the PC's.
4. **Write & Diff Approval:** Ask `"create a hello.txt file"` and verify `safe` mode prompts `[Y/n/a]` before writing locally.
5. **Workspace Jail Guardrail:** Ask `"read C:\Windows\win.ini"` (or `../../secret.txt`) and confirm `WorkspaceGuard` blocks the call and logs `Decision = "blocked"` in Serilog.
6. **Cancellation & Reconnect:** Start a long response and press `Ctrl+C` to verify clean turn cancellation; briefly disconnect network and verify automatic SignalR reconnect.

## Stage 5: Day-2 Operations & Maintenance

- **Logs:** Rolling daily Serilog logs at `Logging:LogDirectory` (`%ProgramData%\CopilotRemoteAgent\logs`), 14-day retention.
- **Session Cleanup:** `SessionCleanupWorker` runs every `Server:CleanupIntervalSeconds` (60s), removes sessions idle past `Server:SessionIdleTimeoutMinutes` (5m) from `InMemorySessionRepository`, and clears their messages from `InMemoryMessageRepository`.
- **Certificate Renewal:** Renew `copilot-agent.pfx` before the 2-year expiry and update `pinnedCertThumbprint` in `profiles.json`.
- **Switching Provider Later:** To move from VS Code Bridge to headless Copilot CLI, complete `copilot` `/login` on the PC and change `LlmProvider:ActiveProvider` in `appsettings.Local.json` from `"VsCodeBridge"` to `"CopilotSdk"`.

## Phased Implementation Roadmap

### Phase 1: Configuration, Persistence & MVP Chat Streaming
- Create `CopilotRemoteAgent.slnx` (`Agent.Domain`, `Agent.Shared`, `Agent.Infrastructure`, `Agent.Server`, `Agent.Cli`) and `src/Agent.VsCodeBridge`.
- Implement `IOptions<T>` bindings (`appsettings.json` + `appsettings.Local.json`) with startup validation.
- Implement `InMemorySessionRepository` and `InMemoryMessageRepository` on the server plus `JsonClientProfileRepository` (`profiles.json`) and `JsonLocalSessionRepository` (per-workspace sessions) on the CLI.
- Build `Agent.VsCodeBridge` (`vscode.lm` localhost bridge) and `VsCodeLmBridgeProvider`.
- Wire HTTPS Kestrel binding, optional `ApiKeyMiddleware`, `AgentHub` streaming, and `Agent.Cli` REPL + one-shot mode.

### Phase 2: Read-Only Agent & Workspace Guard
- Wire tool call forwarding over SignalR (`ExecuteToolAsync`) and Serilog tool execution logging.
- Implement `WorkspaceGuard`, `ToolDispatcher`, `list_directory`, `read_file`, and `search_files` in `Agent.Cli`.
- Add unit tests for `WorkspaceGuard` path traversal blocking, options validation, and orchestrator dispatch.

### Phase 3: Write/Shell Agent & Interactive Permission UI
- Add `write_file`, `edit_file` (with unified diff preview), and `run_command` (with timeout + denylist).
- Build `Spectre.Console` approval prompts (`safe`, `strict`, `yolo` modes) and `Ctrl+C` turn cancellation.

### Phase 4: Optional Copilot SDK Provider, Hardening & Production Rollout
- Add `CopilotSdkLlmProvider` (`GitHub.Copilot.SDK` + `AvailableTools` allowlist) selectable via `appsettings.json`.
- Execute Stages 1 to 4 above (Task Scheduler / Windows Service, firewall, `.vsix`, single-file CLI, live verification checklist).
