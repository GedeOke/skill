---
name: security-and-guardrails
scope: security-and-compliance
read_when: Implementing HTTPS/TLS, certificate pinning, API key auth, localhost bridge hardening, WorkspaceGuard, or reviewing ToS boundaries.
depends_on: [01-system-topology.md, 04-copilot-sdk-and-tools.md, 07-configuration-schema.md]
---

# 05. Security, Guardrails & ToS Compliance

Because the agent can modify files and execute shell commands on the laptop, defenses operate across four independent layers: transport encryption, server authentication, localhost bridge isolation, and local client execution guardrails.

## Layer 1: Private Network & Mandatory TLS (`Agent.Server` + `Agent.Cli`)

- Bind Kestrel using `Server:Host` and `Server:Port` from `appsettings.Local.json` (never bind to `0.0.0.0` and never configure public router port forwarding).
- Keep `Server:UseHttps` set to `true` whenever traffic crosses a corporate LAN or VPN rather than a WireGuard tunnel.
- Configure TLS using either an internal domain certificate or a self-signed certificate referenced by `Server:Tls:CertificatePath` (with password read from the environment variable named in `CertificatePasswordEnvVar`).
- When using a self-signed certificate, configure `pinnedCertThumbprint` in the laptop's `profiles.json` so `Agent.Cli` validates the exact SHA-256 certificate thumbprint in `HttpClientHandler.ServerCertificateCustomValidationCallback`. Never disable SSL validation globally.
- Restrict Windows Firewall inbound rules for the configured port to **Domain** and **Private** profiles only (never **Public**).

## Layer 2: Server Authentication & Abuse Controls (`Agent.Server`)

- **Optional Bearer API Key (`ApiKeyMiddleware`):** Controlled by `Auth:Enabled` in `appsettings.json` (can be set to `false` for single-user trusted internal use, or `true` with a simple `Auth:ApiKey` string in gitignored `appsettings.Local.json` on shared LANs). When enabled, compare keys with `CryptographicOperations.FixedTimeEquals`.
- **Session Cap:** Reject new connections when active sessions reach `Server:MaxConcurrentSessions` (default `3`) to prevent runaway loops or unintended concurrent usage.
- **Health Endpoint Separation:** `/health` returns only `200 OK` or `503 Service Unavailable` with no sensitive host metadata.

## Layer 3: Localhost Bridge Isolation (`Agent.VsCodeBridge`)

When `LlmProvider:ActiveProvider` is `"VsCodeBridge"`:
- `Agent.VsCodeBridge` binds exclusively to `127.0.0.1` on the configured bridge port so it is reachable only from `Agent.Server` on the same PC (never exposed to the LAN). No extra bridge secret is required for single-user local IPC.

## Layer 4: Local Execution Guardrails (`Agent.Cli`)

### Workspace Jail (`WorkspaceGuard`)

Every file tool (`list_directory`, `read_file`, `search_files`, `write_file`, `edit_file`) must pass through `WorkspaceGuard.ResolveSafePath(workspaceRoot, requestedPath)`:

1. Canonicalize both `workspaceRoot` and the combined target path with `Path.GetFullPath`.
2. Resolve symbolic links and reparse points (`FileInfo.ResolveLinkTarget`) where present.
3. Reject the call with `Decision = "blocked"` if the resolved path does not start with `workspaceRoot + Path.DirectorySeparatorChar` (or equal `workspaceRoot`).
4. Block reads or writes to sensitive filenames by default (`.env`, `*.pem`, `*.key`, `id_rsa`, `appsettings.Local.json`, `appsettings.Production.json`) unless explicitly overridden by a CLI flag.

### Permission Policy (`PermissionPolicy`)

`Agent.Cli` supports three permission modes selectable via `profiles.json` or CLI flag (`--mode`):

| Mode | Read Tools | Write Tools (`write_file`, `edit_file`) | Shell (`run_command`) | Destructive Denylist |
| :--- | :--- | :--- | :--- | :--- |
| `safe` (default) | Auto-approve | Prompt `[Y/n/a]` with diff preview | Prompt `[Y/n]` with full command | Blocked |
| `strict` | Prompt `[Y/n]` | Prompt `[Y/n]` with diff preview | Prompt `[Y/n]` with full command | Blocked |
| `yolo` | Auto-approve | Auto-approve inside workspace | Auto-approve inside workspace | Still blocked |

### Command Denylist & Output Limits

`ShellCommandTool` checks commands against a denylist before prompting or executing:
- Recursive root/drive deletion (`rm -rf /`, `rd /s /q C:\`, `Format-Volume`).
- Disk and registry destructive commands (`diskpart`, `bcdedit`, `reg delete HKLM`).
- Credential exfiltration patterns piping local secrets to external URLs.

Every shell invocation enforces a hard timeout (configured in `profiles.json`, default 60 seconds, max 120 seconds) and kills the full process tree (`Process.Kill(entireProcessTree: true)`) on timeout or `Ctrl+C`.

## Terms of Service & Corporate Policy Boundaries

- Use only official APIs (`vscode.lm` inside VS Code or `GitHub.Copilot.SDK` with official Copilot CLI).
- Restrict access strictly to the license holder's own devices. Do not share the API key or expose the server to other users.
- On domain-joined corporate PCs, verify that running a local listening server and connecting from your second device complies with your organization's IT security policy.
