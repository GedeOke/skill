---
name: security-and-guardrails
scope: security-and-compliance
read_when: Implementing HTTPS/TLS, certificate pinning, API key auth, localhost bridge hardening, WorkspaceGuard, or reviewing ToS boundaries.
depends_on: [01-system-topology.md, 04-copilot-sdk-and-tools.md, 07-configuration-schema.md]
---

# 05. Security, Guardrails & ToS Compliance

Because the agent can modify files and execute shell commands on the laptop, defenses operate across four independent layers: transport encryption, server authentication, localhost bridge isolation, and local client execution guardrails.

## Layer 1: Private Network & Mandatory TLS (`Agent.Server` + `Agent.Cli`)

- Bind Kestrel using explicit `Server:BindAddresses` or resolved `Server:Host` and `Server:Port` from `appsettings.Local.json` (never bind to `0.0.0.0` and never configure public router port forwarding).
- Keep `Server:UseHttps` set to `true` whenever traffic crosses a corporate LAN or VPN rather than a WireGuard tunnel.
- Configure TLS using either a `.pfx` certificate at `Server:Tls:CertificatePath` (with `Server:Tls:CertificatePassword` provided in gitignored `appsettings.Local.json` or via `COPILOT_AGENT__Server__Tls__CertificatePassword`) or directly from the Windows CurrentUser store (`Server:Tls:CertificateThumbprint` in `Cert:\CurrentUser\My`).
- **Complete SignalR SHA-256 Certificate Pinning (`Agent.Cli`):** Configure a shared custom validator on **both** `HttpConnectionOptions.HttpMessageHandlerFactory` (HTTP negotiate) and `HttpConnectionOptions.WebSocketConfiguration` (`ClientWebSocketOptions.RemoteCertificateValidationCallback` for WSS upgrade). Never disable SSL validation globally.
  - Validate `cert is not null`, check certificate validity window (`NotBefore` <= `DateTime.UtcNow` <= `NotAfter`), compute SHA-256 via `Convert.ToHexString(cert2.GetCertHash(HashAlgorithmName.SHA256))` (do **not** use `cert2.Thumbprint`, which is SHA-1), and compare against normalized (uppercase, stripped colons/spaces) entries in `pinnedCertThumbprints` (supports multiple pins for zero-downtime certificate renewal).
- Restrict Windows Firewall inbound rules for the configured port to **Domain** and **Private** profiles only (never **Public**), scoped to `Agent.Server.exe`.

## Layer 2: Server Authentication & Abuse Controls (`Agent.Server`)

- **Default-On Bearer API Key (`ApiKeyMiddleware` + `AuthOptions`):** Controlled by `Auth:Enabled` (default `true`). Startup validation (`IValidateOptions<AuthOptions>`) rejects `Auth:Enabled = false` whenever Kestrel binds to a non-loopback address (unless explicit `Auth:AllowUnauthenticatedLan: true` is set for a strictly isolated private lab), and requires a non-empty `Auth:ApiKey` of at least 32 characters whenever `Auth:Enabled = true`.
  - Explicitly exempt `GET /health` from API key checks.
  - Parse `Authorization: Bearer <token>` strictly (ignore query-string tokens), hash both expected and supplied UTF-8 keys with `SHA256.HashData`, and compare via `CryptographicOperations.FixedTimeEquals` to eliminate length-mismatch timing leaks.
- **Session Cap:** Reject new connections atomically (`ISessionRepository.TryCreateAsync`) when active sessions reach `Server:MaxConcurrentSessions` (default `3`) to prevent runaway loops or unintended concurrent usage.
- **Health Endpoint Separation:** `/health` returns only `200 OK` or `503 Service Unavailable` with no sensitive host metadata.

## Layer 3: Hardened Localhost Bridge Isolation (`Agent.VsCodeBridge`)

When `LlmProvider:ActiveProvider` is `"VsCodeBridge"`:
- `Agent.VsCodeBridge` binds exclusively to `127.0.0.1:<agentBridge.port>` (never exposed to the LAN).
- **DNS Rebinding & Local-Process Defense:** On activation, `Agent.VsCodeBridge` writes a random 256-bit token to `%LOCALAPPDATA%\CopilotRemoteAgent\bridge.token` (user-ACL protected), and `VsCodeLmBridgeProvider` reads and sends it in the `X-Bridge-Token` header. Every bridge request must pass:
  1. Exact `Host` header check (`127.0.0.1:<port>`),
  2. Absence of any browser `Origin` header,
  3. Constant-time `X-Bridge-Token` verification, and
  4. `Content-Type: application/json` on `POST /chat/stream`.

## Layer 4: Local Execution Guardrails (`Agent.Cli`)

### Workspace Jail (`WorkspaceGuard`)

Every file tool (`list_directory`, `read_file`, `search_files`, `write_file`, `edit_file`), every `@file` mention, and `run_command`'s `workingDir` must pass through `WorkspaceGuard.ResolveSafePath(workspaceRoot, requestedPath)`:

1. **Pre-flight path hygiene:** Reject null bytes, UNC paths (`\\server\share` — prevents outbound NTLM leaks), Windows device paths (`\\?\`, `\\.\`), and NTFS Alternate Data Streams (`:` after drive prefix index `1` on Windows).
2. **Canonical root & ancestor symlink resolution:** Canonicalize `workspaceRoot` (resolving symlinks/junctions via `ResolveLinkTarget(returnFinalTarget: true)` and normalizing trailing separators via `Path.TrimEndingDirectorySeparator`). For `requestedPath`, combine with `workspaceRoot`, walk up to the nearest existing ancestor directory, resolve all symlinks/reparse points along every existing segment (so creating a new file via `write_file` under a symlinked parent cannot escape the workspace), then re-append any non-existent tail segments.
3. **OS-aware boundary comparison:** Compare using `StringComparison.OrdinalIgnoreCase` on Windows/macOS and `StringComparison.Ordinal` on Linux; reject with `Decision = "blocked"` if the resolved path does not equal `workspaceRoot` or start with `workspaceRoot + Path.DirectorySeparatorChar` (handling filesystem roots safely).
4. **Sensitive filename blocklist (case-insensitive, trailing dots/spaces stripped on Windows):** Block reads, writes, `search_files` matches, `list_directory` entries, and `@file` mentions matching `.env`, `.env.*`, `*.pem`, `*.key`, `*.pfx`, `*.p12`, `id_rsa*`, `id_ed25519*`, `id_ecdsa*`, `.npmrc`, `NuGet.Config`, `.git/config`, `appsettings.*.json` (e.g., `appsettings.Local.json`, `appsettings.Production.json`) unless explicitly overridden via `--allow-sensitive`.

### Permission Policy (`PermissionPolicy`)

`Agent.Cli` supports three permission modes selectable via `profiles.json` or CLI flag (`--mode`):

| Mode | Read Tools | Write Tools (`write_file`, `edit_file`) | Shell (`run_command`) | Destructive Denylist |
| :--- | :--- | :--- | :--- | :--- |
| `safe` (default) | Auto-approve | Prompt `[y/N/a]` with diff preview | Prompt `[y/N]` with full command (no session-wide `[a]`) | Blocked |
| `strict` | Prompt `[y/N]` | Prompt `[y/N]` with diff preview | Prompt `[y/N]` with full command | Blocked |
| `yolo` | Auto-approve | Auto-approve inside workspace | Auto-approve (not OS-sandboxed to workspace) | Best-effort blocked |

### Command Denylist, Process Isolation & Output Limits

`ShellCommandTool` treats the denylist as **accident prevention / defense-in-depth** (not a hard OS sandbox; use `safe`/`strict` mode whenever running untrusted prompts) and checks commands before prompting or executing:
- Recursive root/drive deletion (`rm -rf /`, `rd /s /q C:\`, `Remove-Item -Recurse -Force` on drive/root paths, `Format-Volume`, `Clear-Disk`).
- Disk, boot, power, and registry destructive commands (`diskpart`, `bcdedit`, `reg delete HKLM`, `Stop-Computer`, `git clean -fdx`).
- Encoded/obfuscated shell bypass attempts (`powershell -EncodedCommand` / `-enc`) and obvious credential exfiltration patterns piping local secrets to external URLs.

Every shell invocation:
- Validates `workingDir` through `WorkspaceGuard.ResolveSafePath`.
- Clamps effective timeout at runtime via `Math.Clamp(requested ?? profile.CommandTimeoutSeconds, 1, 120)`.
- Strips `COPILOT_AGENT__*` environment variables from child `ProcessStartInfo.Environment`.
- Drains `stdout` and `stderr` asynchronously (preventing pipe-buffer deadlocks) with a streaming cap of `ClientProfile.MaxToolOutputBytes`.
- Kills the full process tree (`Process.Kill(entireProcessTree: true)`) on timeout, `Ctrl+C`, or `OnToolCancelledAsync`.

## Terms of Service & Corporate Policy Boundaries

- Use only official APIs (`vscode.lm` inside VS Code or `GitHub.Copilot.SDK` with official Copilot CLI).
- Restrict access strictly to the license holder's own devices (keep `Auth:Enabled = true` on shared/corporate LANs and never share the API key).
- On domain-joined corporate PCs, verify that running a local listening server and connecting from your second device complies with your organization's IT security policy.
