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
5. **Adaptive width wrapping (`Console.WindowWidth > 0 ? Math.Max(40, Console.WindowWidth) : 80`):** Adapts cleanly to narrow split-pane terminals without forcing 80-column overflow, falling back to 80 columns only when stdout is redirected.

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
Action: [y] Approve  [N] Deny  [a] Always allow edit_file (session) : y

  [edit]   src/Auth/TokenService.cs (+2 / -1) ....................... 9ms

┌─ Approve run_command (dir: my-api) ───────────────────────────────────┐
│  dotnet test --filter TokenServiceTests                               │
└───────────────────────────────────────────────────────────────────────┘
Action: [y] Approve  [N] Deny : y

  [run]    dotnet test --filter TokenServiceTests (exit 0) .......... 2.1s

All 4 TokenServiceTests pass after adding the null guard.
(2.8s | 3 tools | Ctrl+C clear / Ctrl+D exit)

> _
```

### Approval Prompt & Concurrency Rules
- **Safe default (`[y/N]` / `[y/N/a]`):** Single-keystroke input where `Enter` defaults to **Deny (`N`)**; explicit `y` approves. In `safe` mode, `[a]` is offered only for `write_file` / `edit_file` (never for `run_command`), lasts for the current session only, and never bypasses `WorkspaceGuard` or the denylist.
- **Serialized & cancellable input:** Guard all terminal output and approval prompts behind a `SemaphoreSlim(1, 1)` so parallel tool calls never interleave panels. Never call blocking `Console.ReadKey()` directly inside SignalR callbacks — poll `Console.KeyAvailable` with `Task.Delay(25, ct)` (honoring `CancellationToken` from `Ctrl+C`, `OnToolCancelledAsync`, or disconnect). Pressing `Esc` or `Ctrl+C` denies/cancels immediately.
- **Non-interactive stdin (`Console.IsInputRedirected`):** Fail closed with `Decision = "denied_non_interactive"` whenever approval is needed, unless `--mode yolo` or `--yes` was explicitly passed.

## CLI Commands & Flags (`System.CommandLine`)

| Command / Option | Purpose |
| :--- | :--- |
| `cpa` | Launches interactive REPL in the current directory, restoring the workspace's latest saved session (`ILocalSessionRepository`). |
| `cpa "<prompt>"` | Runs one-shot mode **ephemerally** (does not mutate saved workspace REPL sessions), prints the assistant answer to `stdout`, and exits with a deterministic exit code. Also supports reading prompt text from piped `stdin`. |
| `cpa init` | Interactive wizard to create/update a profile in `<config-root>/profiles.json` (`serverUrl`, `pinnedCertThumbprints`, `apiKey`, `permissionMode`). |
| `--profile <name>` | Selects a profile from `IClientProfileRepository` (defaults to `GetDefaultAsync()`). |
| `--mode <safe\|strict\|yolo>` | Overrides the profile's `permissionMode` for this run. |
| `--model <name>` | Overrides the profile's `defaultModel` for this run. |
| `--plain` | Disables ANSI escape codes, box borders, and spinners (also auto-enabled when `Console.IsOutputRedirected`). |
| `--verbose` | Prints full diagnostic exception traces and SignalR lifecycle details to `stderr`. |
| `--allow-sensitive` | Explicit opt-in override permitting `WorkspaceGuard` access to sensitive filenames (e.g., `.env`). |
| `--yes` | Auto-approves non-denylisted prompts during non-interactive one-shot runs. |

## Interactive Input & Slash Commands

### Input Capabilities (`PromptInputHandler.cs`)
- **Command history:** `Up` / `Down` arrows cycle previous prompts (persisted locally in `<config-root>/history.txt`, capped at 500 entries, storing only raw unexpanded user prompts). Prefer adopting a lightweight .NET line-editor library (such as `PrettyPrompt` or `RadLine`) behind `PromptInputHandler.cs` rather than hand-rolling raw `Console.ReadKey` multi-line editing.
- **Multi-line input & idle shortcuts:** End a line with `\` (or paste multi-line text) to submit multi-line prompts cleanly. At an idle prompt, `Ctrl+C` clears the current input buffer; double `Ctrl+C` or `Ctrl+D` exits cleanly via `EndSessionAsync`.
- **`@file` mentions:** Match `@<path>` (or `@"<path with spaces>"`) only at start-of-line or after whitespace so emails (`dev@corp.com`), npm scopes (`@vscode/vsce`), and C# verbatim strings (`@"..."`) are ignored. Validate each resolved file through `WorkspaceGuard`, reject binary files, enforce per-file (32 KB) and total (128 KB) attachment caps, and keep raw prompt text separate from attached file content when saving `history.txt`.

### Built-In Slash Commands (`SlashCommandRouter.cs`)

| Command | Action |
| :--- | :--- |
| `/help` | Lists all slash commands, keyboard shortcuts, and current profile info. |
| `/model [name]` | Shows available models from the PC server (`ListModelsAsync`) or switches active model via `IAgentServer.SetModelAsync(sessionId, model)`. |
| `/mode [safe\|strict\|yolo]` | Switches local permission mode for the current session. |
| `/status` | Displays server URL, SignalR connection state, active session ID, workspace root, and tool count. |
| `/sessions` | Lists saved local sessions for the current workspace folder (`ILocalSessionRepository.ListForWorkspaceAsync`) and resumes the selected session. |
| `/new` | Calls `EndSessionAsync` on the current server session and starts a fresh local session for the current workspace folder while keeping previous sessions saved on disk. |
| `/clear` | Clears the terminal screen (keeps saved session history intact). |
| `/history [n]` | Shows the last `n` turns from the active local session. |
| `/profile [name]` | Lists profiles from `IClientProfileRepository` or calls `EndSessionAsync` and reconnects using another profile. |
| `/exit` | Closes the SignalR session cleanly via `EndSessionAsync` and exits `Agent.Cli`. |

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

## Non-Interactive, Piping, Accessibility & Exit Codes

- **Stream separation on redirected stdout (`cpa "summarize diff" > summary.md`):** When `Console.IsOutputRedirected` is `true`, route all UI chrome (header, spinners, tool status lines, approval prompts, turn footer, errors) to `stderr` so `stdout` contains strictly the assistant's clean text response.
- **Plain mode (`--plain` or `Console.IsOutputRedirected`):** Automatically strips ANSI escape codes, borders, and spinners.
- **`NO_COLOR` support:** Honors the standard `NO_COLOR` environment variable by disabling all foreground/background color codes while keeping structure and indentation intact.
- **Keyboard-only operation:** Every feature (history, slash commands, approval choices, cancellation) works 100% via keyboard with zero mouse dependency.
- **Deterministic Exit Codes (one-shot & fatal errors):**
  - `0`: Success
  - `1`: Runtime, network, auth, or provider error
  - `2`: Invalid CLI arguments or missing/invalid profile configuration
  - `3`: Tool call denied or blocked when required to complete the turn
  - `130`: Cancelled by user (`Ctrl+C`)

## `Agent.Cli/UI` Module Breakdown

| File | Responsibility |
| :--- | :--- |
| `TerminalRenderer.cs` | Line-buffered incremental Markdown renderer that escapes all raw LLM deltas via `Markup.Escape(...)` before applying styles, tears down active `Spectre.Console` spinners before writing tokens or approval panels, serializes rendering via `SemaphoreSlim(1, 1)`, and routes chrome to `stderr` when stdout is redirected. |
| `PromptInputHandler.cs` | Handles REPL input line (backed by `PrettyPrompt`/`RadLine`), history navigation, multi-line input, idle `Ctrl+C`/`Ctrl+D`, and boundary-aware `@file` path expansion through `WorkspaceGuard`. |
| `DiffPreviewRenderer.cs` | Generates and formats unified line-numbered diffs for `edit_file` and new-file previews for `write_file`. |
| `SlashCommandRouter.cs` | Parses and executes `/sessions`, `/new`, `/model`, `/mode`, `/status`, `/clear`, `/history`, `/profile`, `/help`, and `/exit`. |
| `ThemePalette.cs` | Maps semantic UI roles (accent, added line, removed line, muted metadata, warning, error) to ANSI 16-color styles safe on light and dark terminals. |
