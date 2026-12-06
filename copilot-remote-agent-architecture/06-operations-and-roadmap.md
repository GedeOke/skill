---
name: operations-and-roadmap
scope: deployment-and-delivery
read_when: Hosting Agent.Server 24/7 on Windows, publishing the laptop CLI binary, verifying prerequisites, or planning implementation phases.
depends_on: [ARCHITECTURE.md, 02-repository-layer.md, 05-security-and-guardrails.md]
---

# 06. Operations (24/7 Windows Server) & Implementation Roadmap

## Prerequisites Before First Run

1. **GitHub Copilot CLI on PC:** Run `copilot` in a Windows terminal to complete installation and OAuth login with your GitHub Copilot account.
2. **Tailscale on PC and Laptop:** Install Tailscale on both devices, sign in to the same tailnet, and enable **Unattended Mode** on the PC so the tunnel starts at boot before Windows GUI login.
3. **API Key Generation:** Generate a 32-byte random key and store it as a Machine-level environment variable `COPILOT_AGENT_API_KEY` on the PC and User-level environment variable on the laptop.

## Running `Agent.Server` 24/7 on Windows

### Windows Service Hosting

Register `builder.Services.AddWindowsService(o => o.ServiceName = "CopilotRemoteAgent")` in `Agent.Server/Program.cs`. Publish and install the service:

```powershell
dotnet publish src/Agent.Server -c Release -o C:\Services\CopilotRemoteAgent
sc.exe create CopilotRemoteAgent binPath="C:\Services\CopilotRemoteAgent\Agent.Server.exe" start=auto
sc.exe failure CopilotRemoteAgent reset=86400 actions=restart/5000/restart/10000/restart/30000
sc.exe start CopilotRemoteAgent
```

Because `GitHub.Copilot.SDK` relies on your logged-in Copilot CLI credentials in the Windows user profile, configure the Windows Service **Log On** account to your Windows user account (not `LocalSystem`), so Copilot CLI can read its stored authentication state.

### PC Power & Reliability Checklist

- Set Windows Power Plan to **Never** sleep or hibernate when plugged in (display turn-off remains enabled).
- Run a background `SessionCleanupWorker` (`BackgroundService`) every 60 seconds that queries `ISessionRepository.GetIdleSessionsBeforeAsync(...)` and disposes expired `CopilotSession` handles.
- Expose `GET /health` using `CopilotHealthCheck` (verifies `CopilotClient` state and SQLite connectivity).
- Write rolling daily logs via Serilog to `%ProgramData%\CopilotRemoteAgent\logs\` with 14-day retention.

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

### Phase 1: MVP Chat Streaming & Persistence
- Create `CopilotRemoteAgent.slnx` with `Agent.Domain`, `Agent.Shared`, `Agent.Infrastructure`, `Agent.Server`, and `Agent.Cli`.
- Implement `ISessionRepository` and `IMessageRepository` (SQLite) plus `IClientProfileRepository` (JSON).
- Wire `CopilotHostService`, `ApiKeyMiddleware`, and `AgentHub` streaming (`OnTokenAsync`, `OnTurnCompleteAsync`).
- Deliver working chat REPL and one-shot mode in `Agent.Cli`.

### Phase 2: Read-Only Agent & Workspace Guard
- Implement `RemoteToolFactory` with `AvailableTools` allowlist on the server and `IToolAuditRepository`.
- Implement `WorkspaceGuard`, `ToolDispatcher`, `list_directory`, `read_file`, and `search_files` in `Agent.Cli`.
- Add unit tests for `WorkspaceGuard` path traversal blocking and orchestrator tool dispatch.

### Phase 3: Write/Shell Agent & Interactive Permission UI
- Add `write_file`, `edit_file` (with diff preview), and `run_command` (with timeout + denylist).
- Build `Spectre.Console` approval prompts (`safe`, `strict`, `yolo` modes) and `Ctrl+C` turn cancellation.

### Phase 4: 24/7 Service Hardening & Distribution
- Add `WindowsService` hosting, `SessionCleanupWorker`, `CopilotHealthCheck`, and Serilog rolling logs.
- Verify Tailscale binding, unattended boot restart, and single-file CLI builds for the laptop.
