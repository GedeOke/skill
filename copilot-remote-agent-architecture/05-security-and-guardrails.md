---
name: security-and-guardrails
scope: security-and-compliance
read_when: Implementing authentication, network binding, laptop workspace sandboxing, tool approval prompts, or reviewing GitHub Copilot ToS boundaries.
depends_on: [01-system-topology.md, 04-copilot-sdk-and-tools.md]
---

# 05. Security, Guardrails & ToS Compliance

Because the agent can modify files and execute shell commands on the laptop, defenses operate at three independent layers: network, server authentication, and local client execution.

## Layer 1: Private Network Only (Tailscale)

- Install Tailscale on both the Windows PC and the laptop under the same Tailscale account.
- Configure Kestrel in `Agent.Server/appsettings.json` to bind **only** to the PC's Tailscale IPv4 address (for example, `http://100.x.y.z:5150`) and `http://127.0.0.1:5150`.
- Do not bind to `0.0.0.0` and do not open router port forwarding.
- WireGuard inside Tailscale encrypts all traffic between laptop and PC without manual certificate renewal.

## Layer 2: Server Authentication & Abuse Controls (`Agent.Server`)

- **Bearer API Key (`ApiKeyMiddleware`):** Every request to `/agent-hub` must present `Authorization: Bearer <API_KEY>`. Compare keys using `CryptographicOperations.FixedTimeEquals` against a 256-bit random key stored in Windows environment variables or DPAPI-protected config, never committed to git.
- **Session Cap:** Reject new connections if active sessions exceed a configurable ceiling (default `3`) to prevent runaway loops or unintended concurrent usage.
- **Health Endpoint Separation:** `/health` returns only `200 OK` / `503 Service Unavailable` with no sensitive host details, and remains reachable only on the Tailscale/localhost bind.

## Layer 3: Local Execution Guardrails (`Agent.Cli`)

### Workspace Jail (`WorkspaceGuard`)

Every file tool (`list_directory`, `read_file`, `search_files`, `write_file`, `edit_file`) must pass through `WorkspaceGuard.ResolveSafePath(workspaceRoot, requestedPath)`:

1. Canonicalize both `workspaceRoot` and the combined target path with `Path.GetFullPath`.
2. Resolve symbolic links / reparse points (`FileInfo.ResolveLinkTarget`) where present.
3. Reject the call with `Decision = "blocked"` if the resolved path does not start with `workspaceRoot + Path.DirectorySeparatorChar` (or equal `workspaceRoot`).
4. Block reads or writes to sensitive filenames by default (`.env`, `*.pem`, `*.key`, `id_rsa`, `appsettings.Production.json`) unless the user explicitly overrides with a CLI flag.

### Permission Policy (`PermissionPolicy`)

`Agent.Cli` supports three permission modes selectable via profile or CLI flag (`--mode`):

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

Every shell invocation enforces a hard timeout (default 60 seconds, max 120 seconds) and kills the process tree (`Process.Kill(entireProcessTree: true)`) on timeout or `Ctrl+C`.

## GitHub Copilot Terms of Service Boundaries

- Use only the official `GitHub.Copilot.SDK` and official GitHub Copilot CLI installation on the PC.
- Restrict access strictly to the subscription holder's own devices. Do not share the API key, resell access, or expose the server as a multi-user API.
- Keep `IToolAuditRepository` logging enabled so you have a clear record of personal usage and session activity.
