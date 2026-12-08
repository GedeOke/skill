---
name: architecture-index
scope: root
read_when: Starting work on CopilotRemoteAgent, orienting to system boundaries, or choosing which domain module to load.
depends_on: []
---

# CopilotRemoteAgent Architecture

This directory splits the system architecture into focused modules modeled after AI agent skill packs. Load this index first to understand system intent, constraints, and the decision log, then read only the module that matches your current task.

## Intent and Why

Run a personal AI chat and coding agent CLI on a laptop while delegating LLM access to a continuously running Windows PC that already has an active GitHub Copilot login. The PC acts as the reasoning gateway ("brain"), and the laptop CLI acts as the local executor ("hands") that reads files, edits code, and runs shell commands inside the laptop's workspace.

## Goals, Non-Goals, and Anti-Goals

### Goals
- Keep GitHub Copilot authentication exclusively on the Windows PC server, supporting VS Code's existing Copilot login via `vscode.lm` as the primary backend (with optional `GitHub.Copilot.SDK` fallback).
- Execute every file operation and shell command locally on the device running the CLI.
- Build both server and CLI in .NET 10, sharing strongly typed contracts and applying the Repository Pattern for state persistence.
- Externalize every host, port, TLS, provider, timeout, and limit setting into `appsettings.json` (bound via `IOptions<T>`) with zero hardcoded hostnames or secrets.
- Distribute the laptop CLI as a single self-contained executable with no .NET SDK prerequisite on the client machine.

### Non-Goals
- Multi-tenant SaaS, public API exposure, or sharing one GitHub Copilot seat across multiple users.
- Web UI, mobile app, or IDE extension clients in the initial phases.
- Executing agent tools on the PC server's own filesystem or shell.

### Anti-Goals
- Hardcoding corporate hostnames, IP addresses, ports, or API keys in source code or committed configuration files.
- Scraping or decrypting VS Code or Visual Studio token storage instead of using official APIs (`vscode.lm` or `GitHub.Copilot.SDK`).
- Letting the model bypass workspace boundaries on the laptop or touch files on the PC server.
- Shipping a flat, tightly coupled server where SignalR hubs directly manage session dictionaries or CLI handlers directly read/write config files.

## Constraints

- Server host: Windows PC with .NET 10 (`10.0.404`), running continuously.
- LLM backend: Pluggable `ILlmProvider` supporting:
  - `VsCodeLmBridgeProvider` (default when Copilot is signed in only inside VS Code; uses official `vscode.lm` API through a thin localhost-only VS Code extension).
  - `CopilotSdkLlmProvider` (optional headless mode using official `GitHub.Copilot.SDK` when GitHub Copilot CLI login is active).
- Transport network: Private LAN, corporate VPN, or Tailscale mesh over HTTPS/TLS. No public port forwarding.
- Compliance: Strictly personal use by the subscription holder under GitHub Copilot Terms of Service and applicable IT policies.

## Module Map (Read on Demand)

| Module | File | Read When |
| :--- | :--- | :--- |
| System Topology | [01-system-topology.md](./01-system-topology.md) | Reviewing split-brain boundaries, communication alternatives, and .NET solution layout. |
| Repository Layer | [02-repository-layer.md](./02-repository-layer.md) | Designing or implementing domain entities, repository interfaces, in-memory server stores, JSON CLI profile store, and DI wiring. |
| SignalR Protocol | [03-signalr-protocol.md](./03-signalr-protocol.md) | Implementing Hub methods, streaming deltas, server-to-client tool RPC, and reconnection handling. |
| LLM Providers & Tools | [04-copilot-sdk-and-tools.md](./04-copilot-sdk-and-tools.md) | Implementing `ILlmProvider` (`VsCodeLmBridgeProvider` and `CopilotSdkLlmProvider`), tool proxying, and local laptop tools. |
| Security & Guardrails | [05-security-and-guardrails.md](./05-security-and-guardrails.md) | Implementing HTTPS/TLS, certificate pinning, API key auth, `WorkspaceGuard`, permission tiers, and command denylists. |
| Operations & Roadmap | [06-operations-and-roadmap.md](./06-operations-and-roadmap.md) | Hosting via Task Scheduler (with VS Code) or Windows Service, health checks, single-file CLI builds, and roadmap phases. |
| Configuration Schema | [07-configuration-schema.md](./07-configuration-schema.md) | Defining `appsettings.json`, `IOptions<T>` bindings, environment variable overrides, and `profiles.json`. |
| CLI UI/UX Spec | [08-cli-ui-ux.md](./08-cli-ui-ux.md) | Implementing terminal layout, streaming Markdown, slash commands, `@file` mentions, diff approval panels, and non-TTY modes. |

## Core Architectural Decisions

Every major choice below carries its single-line reason:

1. **Runtime (.NET 10 across server, CLI, and shared library):** One language lets server and client share exact SignalR DTOs and compile the CLI into a single self-contained binary.
2. **Transport (ASP.NET Core SignalR over WebSocket/HTTPS):** SignalR natively supports server-to-client RPC with return values (`InvokeAsync<T>`), removing manual correlation plumbing for remote tool execution.
3. **Pluggable LLM Abstraction (`ILlmProvider`):** Allows switching between `VsCodeLmBridgeProvider` (uses existing VS Code Copilot login via `vscode.lm`) and `CopilotSdkLlmProvider` (`GitHub.Copilot.SDK`) via `appsettings.json` without changing hubs, repositories, or the CLI.
4. **State Abstraction (In-Memory & JSON Repository Pattern):** Keeps SignalR hubs, orchestration, and CLI handlers decoupled from storage details with zero SQL/database overhead, splitting client JSON persistence (`Agent.Infrastructure.Client`) from server LLM/in-memory infrastructure (`Agent.Infrastructure.Server`) so the single-file CLI never bundles server SDKs.
5. **Externalized Configuration (`appsettings.json` + `IOptions<T>`):** Keeps hostnames, ports, TLS certificates, auth keys, provider selection, timeouts, and limits configurable per environment via `appsettings.Local.json` and `COPILOT_AGENT__*` overrides with recursive startup validation and zero hardcoded values.
6. **Tool Isolation (Explicit allowlist on the PC):** Guarantees the PC server never runs built-in file or shell tools against the host machine.

## Left to the Builder

The following implementation details are intentionally left open to decide during coding:
- Terminal markdown theme palette details in `Spectre.Console`.
- Exact CLI binary name and command alias (e.g., `cpa` or `myagent`).
