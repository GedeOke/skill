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

Pin `@vscode/vsce` in `src/Agent.VsCodeBridge/package.json` `devDependencies` (with `"package": "vsce package -o ../../dist/agent-vscode-bridge.vsix"`) so packaging works reliably behind corporate Artifactory without dynamic `npx` downloads:

```powershell
New-Item -ItemType Directory -Force -Path dist | Out-Null
Set-Location src/Agent.VsCodeBridge
npm install
npm run compile
npm run package
code --install-extension ../../dist/agent-vscode-bridge.vsix
```

Reload VS Code once so the extension activates, listens on `http://127.0.0.1:5155` (configurable via VS Code setting `agentBridge.port`), and writes its user-ACL bridge token to `%LOCALAPPDATA%\CopilotRemoteAgent\bridge.token`.

### 1.2 Publish `Agent.Server` (.NET 10)

```powershell
dotnet test
dotnet publish src/Agent.Server -c Release -o "$env:LOCALAPPDATA\CopilotRemoteAgent\server"
```

### 1.3 Publish `Agent.Cli` Single-File Binary for Laptop

Publish one self-contained single-file executable per target laptop OS (including native libraries inside the bundle so copying only the binary works cleanly without any .NET SDK installed):

```powershell
# Windows x64 laptop
dotnet publish src/Agent.Cli -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:EnableCompressionInSingleFile=true -o dist/win-x64

# macOS Apple Silicon laptop
dotnet publish src/Agent.Cli -c Release -r osx-arm64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:EnableCompressionInSingleFile=true -o dist/osx-arm64

# Linux x64 laptop
dotnet publish src/Agent.Cli -c Release -r linux-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:EnableCompressionInSingleFile=true -o dist/linux-x64
```

## Stage 2: PC Server Provisioning (Go Live on PC)

1. **Generate Self-Signed TLS Certificate & API Key:** Run the PowerShell snippet in [07-configuration-schema.md](./07-configuration-schema.md) to create `%LOCALAPPDATA%\CopilotRemoteAgent\certs\copilot-agent.pfx` (or load directly from `Cert:\CurrentUser\My`), generate a 256-bit random `Auth:ApiKey`, and copy the certificate's **SHA-256 Thumbprint**.
2. **Write `appsettings.Local.json`:** Place `appsettings.Local.json` in `%LOCALAPPDATA%\CopilotRemoteAgent\server\` with your PC hostname/IP (`Server:Host` or `Server:BindAddresses`), port (`5150`), certificate path/password (or store thumbprint), `Auth:Enabled: true` + generated `Auth:ApiKey`, and `"ActiveProvider": "VsCodeBridge"`.
3. **Allow Inbound Port in Windows Firewall (Domain/Private Only):**
   > **Admin / IT Note:** Creating a Windows Defender Firewall rule via `New-NetFirewallRule` requires **Local Administrator** elevation (or an IT firewall exception). If you do not have Local Admin rights on the PC, use a non-admin private mesh/tunnel (e.g., Tailscale or SSH reverse tunnel) instead of opening a LAN firewall port.
   ```powershell
   New-NetFirewallRule -DisplayName "CopilotRemoteAgent HTTPS" -Direction Inbound -Protocol TCP -LocalPort 5150 -Program "$env:LOCALAPPDATA\CopilotRemoteAgent\server\Agent.Server.exe" -Profile Domain,Private -Action Allow
   ```
4. **Configure Always-On Hosting:**
   - **Mode A: Task Scheduler (Required for `VsCodeBridge`, runs under your standard user account):**
     Create a Task Scheduler entry under your user account triggered **At log on** (with a 30-second logon delay or *"Start only if the following network connection is available"* checked so Wi-Fi/VPN initializes first), starting `%LOCALAPPDATA%\CopilotRemoteAgent\server\Agent.Server.exe` with **"Start in"** set to `%LOCALAPPDATA%\CopilotRemoteAgent\server`, restart-on-failure enabled (1-minute interval), and *"Stop the task if it runs longer than 3 days"* unchecked. Keep VS Code open (minimized is fine; lock screen instead of signing out).
   - **Mode B: Headless Windows Service (Optional when `ActiveProvider = "CopilotSdk"` + Local Admin):**
     Register `builder.Services.AddWindowsService(o => o.ServiceName = "CopilotRemoteAgent")`, install via `sc.exe create` + `sc.exe failure`, and set the service **Log On** account to your Windows user account.
5. **PC Power Settings:** Set Windows Power Plan to **Never** sleep or hibernate when plugged in (display turn-off remains enabled).
6. **First-Run Approval & Health Verification:** In VS Code on the PC, press `Ctrl+Shift+P` and run **`Copilot Remote Bridge: Authorize Copilot Access`** once, then click **Allow** on the consent dialog. Verify `curl.exe -k https://<your-pc-hostname>:5150/health` (and `https://localhost:5150/health` when `Server:BindLoopbackForHealth` is `true`) returns `200 OK`.

## Stage 3: Laptop Client Provisioning

1. Copy the single-file binary to a directory on the laptop's `PATH`:
   - **Windows (`win-x64`):** Copy `dist/win-x64/Agent.Cli.exe` (optionally renamed to `cpa.exe`).
   - **macOS (`osx-arm64`):** Copy `dist/osx-arm64/Agent.Cli` (e.g. `cpa`), then run `chmod +x cpa`, `xattr -d com.apple.quarantine cpa` (if quarantined), and `codesign -s - cpa` (ad-hoc signature required on Apple Silicon).
   - **Linux (`linux-x64`):** Copy `dist/linux-x64/Agent.Cli` (e.g. `cpa`) and run `chmod +x cpa`.
2. Run `cpa init` once to create `<config-root>/profiles.json` via `JsonClientProfileRepository`:
   - `serverUrl`: `https://<your-pc-hostname>:5150/agent-hub`
   - `pinnedCertThumbprints`: `["<sha256-thumbprint-from-pc>"]`
   - `apiKey`: matching 256-bit key configured in `appsettings.Local.json`
   - `permissionMode`: `safe`

## Stage 4: Live Production Verification Checklist

Run every check from the laptop terminal before relying on the agent in real repositories:

1. **Health Check:** `curl.exe -k https://<your-pc-hostname>:5150/health` returns `200 OK` (confirms Kestrel and `ILlmProvider` are healthy).
2. **Chat Streaming:** Run `cpa "reply with OK"` and verify streamed text arrives cleanly (and does not pollute saved workspace REPL sessions).
3. **Read-Only Tool Execution:** Inside a test folder on the laptop, ask `"list files in this directory"` and confirm `list_directory` returns the laptop's files, not the PC's.
4. **Write & Diff Approval:** Ask `"create a hello.txt file"` and verify `safe` mode prompts `[y/N/a]` before writing locally.
5. **Workspace Jail Guardrail:** Ask `"read C:\Windows\win.ini"` (or `../../secret.txt`) and confirm `WorkspaceGuard` blocks the call and logs `Decision = "blocked"` in Serilog.
6. **Cancellation & Reconnect:** Start a long response and press `Ctrl+C` to verify clean turn/tool cancellation; briefly disconnect network and verify automatic SignalR reconnect without duplicating history.

## Stage 5: Day-2 Operations & Maintenance

- **Logs:** Rolling daily Serilog logs at `FileLogging:LogDirectory` (`%LOCALAPPDATA%\CopilotRemoteAgent\logs`, expanded via `Environment.ExpandEnvironmentVariables`), 14-day retention.
- **Session Cleanup:** `SessionCleanupWorker` runs every `Server:CleanupIntervalSeconds` (60s), removes only `Disconnected` sessions whose `DisconnectedAt` is older than `Server:SessionIdleTimeoutMinutes` (5m), calls `ILlmProvider.EndSessionAsync(sessionId)`, and clears `InMemoryMessageRepository`.
- **Zero-Downtime Certificate Renewal:** Before the 2-year expiry, add the new cert's SHA-256 thumbprint alongside the old one in `profiles.json` (`pinnedCertThumbprints`), deploy the new cert on the PC, then remove the old pin.
- **Switching Provider Later:** To move from VS Code Bridge to headless Copilot CLI, complete `copilot` `/login` on the PC and change `LlmProvider:ActiveProvider` in `appsettings.Local.json` from `"VsCodeBridge"` to `"CopilotSdk"`.

## Phased Implementation Roadmap

### Phase 1: Configuration, Split Persistence, Hardened Bridge & MVP Chat Streaming
- Create `CopilotRemoteAgent.slnx` (`Agent.Domain`, `Agent.Shared`, `Agent.Infrastructure.Server`, `Agent.Infrastructure.Client`, `Agent.Server`, `Agent.Cli`) and `src/Agent.VsCodeBridge`.
- Implement `IOptions<T>` bindings (`ServerOptions`, `AuthOptions`, `SignalROptions`, `LlmProviderOptions`, `FileLoggingOptions`) with recursive/cross-field startup validation and `ContentRootPath = AppContext.BaseDirectory`.
- Implement `InMemorySessionRepository` (atomic `TryCreateAsync`/`UpdateAsync`) and `InMemoryMessageRepository` in `Agent.Infrastructure.Server`, plus `JsonClientProfileRepository` (`profiles.json`) and `JsonLocalSessionRepository` (atomic per-workspace sessions) in `Agent.Infrastructure.Client`.
- Build & dev-install `Agent.VsCodeBridge` (`vscode.lm` localhost bridge with `X-Bridge-Token`, DNS-rebinding checks, `agentBridge.authorize`, `req.on('close')`) and `VsCodeLmBridgeProvider` (`IHttpClientFactory`, streaming SSE).
- Wire HTTPS Kestrel binding, `ApiKeyMiddleware` (exempting `/health`), `LlmProviderHealthCheck`, `SessionCleanupWorker`, `AgentHub` streaming + ownership checks, `Agent.Cli` TLS SHA-256 cert pinning (`HttpMessageHandlerFactory` + `WebSocketConfiguration`), line-buffered Markdown renderer (`Markup.Escape`), `--plain`/`NO_COLOR`, `cpa init`, core slash commands (`/help`, `/status`, `/model`, `/sessions`, `/new`, `/clear`, `/history`, `/profile`, `/exit`), and REPL + ephemeral one-shot mode.

### Phase 2: Read-Only Agent, Multi-Step Loop & Hardened Workspace Guard
- Wire tool call forwarding over SignalR (`ExecuteToolAsync` with `string CallId`, `OnToolCancelledAsync`), multi-step parallel tool grouping (`MaxToolStepsPerTurn`), and Serilog tool execution logging.
- Implement hardened `WorkspaceGuard` (ancestor symlink resolution, UNC/ADS/sensitive-file blocking), `ToolDispatcher`, `list_directory`, `read_file`, `search_files`, and `@file` mentions in `Agent.Cli`.
- Add unit tests for `WorkspaceGuard`, `OptionsValidators`, atomic repositories, `JsonLocalSessionRepository`, and orchestrator dispatch.

### Phase 3: Write/Shell Agent & Interactive Permission UI
- Add `write_file`, `edit_file` (with CRLF/LF normalization and unified diff preview), and `run_command` (with `WorkspaceGuard` on `workingDir`, denylist, async stdout/stderr draining, clamped timeout, env scrubbing, process-tree kill).
- Build serialized (`SemaphoreSlim`), cancellable `Spectre.Console` `[y/N]` / `[y/N/a]` approval prompts (`safe`, `strict`, `yolo` modes, fail-closed non-TTY, `stderr` chrome routing on redirected stdout), `/mode`, and `Ctrl+C` turn/tool cancellation.

### Phase 4: Optional Copilot SDK Provider, Packaging & Production Rollout
- Add `CopilotSdkLlmProvider` (`GitHub.Copilot.SDK` + `AvailableTools` allowlist + callback-decoupled `AIFunction` wrapping + `EndSessionAsync` disposal) selectable via `appsettings.json`.
- Execute Stages 1 to 4 above (Task Scheduler / Windows Service, firewall/tunnel, `.vsix` package, single-file self-extracting CLI binaries, live verification checklist).
