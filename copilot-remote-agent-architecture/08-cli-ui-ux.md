---
name: cli-ui-ux
scope: terminal-interface
read_when: Implementing Agent.Cli terminal rendering, interactive input, slash commands, @file mentions, diff approval panels, or non-TTY output modes.
depends_on: [01-system-topology.md, 04-copilot-sdk-and-tools.md, 05-security-and-guardrails.md]
---

# 08. CLI UI/UX Specification (`Agent.Cli`)

This module defines the terminal interface and interaction design for `Agent.Cli` using `Spectre.Console` and `System.CommandLine`. It draws workflow inspiration from GitHub Copilot CLI (slash commands, `@file` mentions, compact tool lines, unified diff approval) adapted to a Split-Brain Remote Agent where the brain runs on the PC and every tool executes locally on the laptop.

## Design Direction & Dials

- **ENERGY 1 (Calm):** Developer terminal tool. Scannable text and fast keyboard response matter more than decorative chrome.
- **RHYTHM 1 (Uniform):** Every turn follows one repeatable visual cadence (prompt -> compact tool log -> streamed answer -> subtle turn footer) so the eye always knows where the next output starts.
- **MOTION 1 (Minimal):** A single ASCII/Braille spinner runs only during active wait states (connecting, model thinking, running shell command). Motion turns off automatically when `NO_COLOR` is set, `--plain` is passed, or stdout is piped.

### Core Visual Decisions (One-Line Reasons)

1. **Single-line session header instead of an ASCII banner:** Saves vertical space on 24 to 30 row laptop terminals while keeping host, model, workspace, and permission mode visible at startup.
2. **Semantic ANSI 16-color palette instead of hardcoded hex/RGB:** Adapts automatically to both light and dark terminal themes (macOS Terminal, iTerm2, Windows Terminal) without unreadable contrast.
3. **Plain text status prefixes (`[read]`, `[edit]`, `[run]`, `[blocked]`) instead of decorative emojis:** Renders identically across every terminal font and SSH/tmux session without column-width misalignment.
4. **Unified diff preview before every file write/edit:** Gives the user exact line-level evidence before approving local filesystem changes.
5. **Strict width wrapping at `Console.WindowWidth` (min 80 cols):** Prevents broken borders and horizontal overflow on narrow split-pane terminals.

## Terminal Layout Wireframes

### Interactive Session (REPL)

```text
cpa  work-pc (connected) | model: gpt-4.1 | dir: my-api | mode: safe
Type a prompt, /help for commands, @ to reference local files, Ctrl+C to cancel.

> fix the null check in @src/Auth/TokenService.cs and run tests

  [read]   src/Auth/TokenService.cs (L1-L95) ........................ 14ms
  [search] "ValidateToken" (3 matches) .............................. 28ms

Found the issue: ValidateToken dereferences `claims.Subject` before checking
whether `claims` is null.

┌─ Approve edit_file: src/Auth/TokenService.cs ─────────────────────────┐
│  41   public bool ValidateToken(ClaimsPrincipal? claims)              │
│  42   {                                                               │
│ -43       var sub = claims.Subject;                                   │
│ +43       if (claims is null) return false;                           │
│ +44       var sub = claims.Subject;                                   │
│  45       return !string.IsNullOrEmpty(sub);                          │
└───────────────────────────────────────────────────────────────────────┘
Action: [Y] Approve  [n] Deny  [a] Always allow edit_file (session) : y

  [edit]   src/Auth/TokenService.cs (+2 / -1) ....................... 9ms

┌─ Approve run_command (dir: my-api) ───────────────────────────────────┐
│  dotnet test --filter TokenServiceTests                               │
└───────────────────────────────────────────────────────────────────────┘
Action: [Y] Approve  [n] Deny  [a] Always allow run_command (session) : y

  [run]    dotnet test --filter TokenServiceTests (exit 0) .......... 2.1s

All 4 TokenServiceTests pass after adding the null guard.
(2.8s | 3 tools | Esc/Ctrl+C idle)

> _
```

### Approval Prompt Rules
- Single-keystroke input (no need to type full words; pressing `Enter` defaults to `n` for destructive `run_command` and `Y` only if the user presses `y`).
- Selecting `a` grants session-scoped approval for that tool category only (never persists across restarts, and never bypasses `WorkspaceGuard` or the destructive command denylist).
- Pressing `Esc` or `Ctrl+C` denies the tool call and returns control to the prompt immediately.

## Interactive Input & Slash Commands

### Input Capabilities (`PromptInputHandler.cs`)
- **Command history:** `Up` / `Down` arrows cycle previous prompts (persisted locally in `~/.config/copilot-remote-agent/history.txt`, capped at 500 entries).
- **Multi-line input:** End a line with `\` (or paste multi-line text) to submit multi-line prompts cleanly.
- **`@file` mentions:** Typing `@` followed by a relative path resolves and validates the file via `WorkspaceGuard`, attaching its content as explicit context in the prompt payload.

### Built-In Slash Commands (`SlashCommandRouter.cs`)

| Command | Action |
| :--- | :--- |
| `/help` | Lists all slash commands, keyboard shortcuts, and current profile info. |
| `/model [name]` | Shows available models from the PC server (`ListModelsAsync`) or switches active model for the session. |
| `/mode [safe\|strict\|yolo]` | Switches local permission mode for the current session. |
| `/status` | Displays server URL, SignalR connection state, active session ID, workspace root, and tool count. |
| `/sessions` | Lists saved local sessions for the current workspace folder (`ILocalSessionRepository`) and lets the user resume one. |
| `/new` | Starts a fresh local session for the current workspace folder while keeping previous sessions saved on disk. |
| `/clear` | Clears the terminal screen (keeps saved session history intact). |
| `/history [n]` | Shows the last `n` turns from the active local session. |
| `/profile [name]` | Lists profiles from `IClientProfileRepository` or reconnects using another profile. |
| `/exit` | Closes the SignalR session cleanly and exits `Agent.Cli`. |

## Required UI States

Every non-happy-path state must render clearly without raw .NET exception stack traces (full stack traces appear only when `--verbose` is passed):

### 1. Empty State (First Launch / No Profile)
```text
No profile configured yet.
Run `cpa init` to set your PC server URL, certificate thumbprint, and default mode.
```

### 2. Loading & Reconnecting State
- **Model thinking:** `| Thinking... 1.2s (Ctrl+C to cancel)`
- **Running local shell tool:** `| [run] dotnet test ... 3.4s (Ctrl+C to kill)`
- **SignalR auto-reconnect:** `! Connection lost to work-pc. Reconnecting (attempt 2/5)...`

### 3. Error State (Actionable 2-Line Format)
```text
Error: Cannot reach https://<server-host>:5150/agent-hub (connection refused).
Next: Verify Agent.Server is running on the PC and port 5150 is open on Domain/Private firewall.
```

## Non-Interactive & Accessibility Modes

- **One-shot mode:** `cpa "explain Program.cs"` runs one turn, prints the response, and exits with code `0` (or non-zero on error/denied required tool).
- **Plain / Piped mode (`--plain` or `Console.IsOutputRedirected`):** Automatically strips ANSI escape codes, borders, and spinners so output can be piped (`cpa "summarize diff" > summary.md`).
- **`NO_COLOR` support:** Honors the standard `NO_COLOR` environment variable by disabling all foreground/background color codes while keeping structure and indentation intact.
- **Keyboard-only operation:** Every feature (history, slash commands, approval choices, cancellation) works 100% via keyboard with zero mouse dependency.

## `Agent.Cli/UI` Module Breakdown

| File | Responsibility |
| :--- | :--- |
| `TerminalRenderer.cs` | Coordinates session header, streaming Markdown output, tool status lines, spinners, and `--plain` / `NO_COLOR` fallback. |
| `PromptInputHandler.cs` | Handles REPL input line, history navigation, multi-line input, and `@file` path expansion through `WorkspaceGuard`. |
| `DiffPreviewRenderer.cs` | Generates and formats unified line-numbered diffs for `edit_file` and new-file previews for `write_file`. |
| `SlashCommandRouter.cs` | Parses and executes `/sessions`, `/new`, `/model`, `/mode`, `/status`, `/clear`, `/history`, `/profile`, `/help`, and `/exit`. |
| `ThemePalette.cs` | Maps semantic UI roles (accent, added line, removed line, muted metadata, warning, error) to ANSI 16-color styles safe on light and dark terminals. |
