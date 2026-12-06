---
name: architecture-index
scope: root
read_when: Starting work on CopilotRemoteAgent, orienting to system boundaries, or choosing which domain module to load.
depends_on: []
---

# CopilotRemoteAgent Architecture

This directory splits the system architecture into focused modules modeled after AI agent skill packs. Load this index first to understand system intent, constraints, and the decision log, then read only the module that matches your current task.

## Intent and Why

Run a personal AI chat and coding agent CLI on a laptop while delegating LLM access to a 24/7 Windows PC that holds an active GitHub Copilot subscription. The PC acts as the reasoning gateway ("brain"), and the laptop CLI acts as the local executor ("hands") that reads files, edits code, and runs shell commands inside the laptop's workspace.

## Goals, Non-Goals, and Anti-Goals

### Goals
- Keep GitHub Copilot authentication and CLI runtime exclusively on the Windows PC server.
- Execute every file operation and shell command locally on the device running the CLI.
- Build both server and CLI in .NET 10, sharing strongly typed contracts and applying the Repository Pattern for state persistence.
- Distribute the laptop CLI as a single self-contained executable with no .NET SDK prerequisite on the client machine.

### Non-Goals
- Multi-tenant SaaS, public API exposure, or sharing one GitHub Copilot seat across multiple users.
- Web UI, mobile app, or IDE extension clients in the initial phases.
- Executing agent tools on the PC server's own filesystem or shell.

### Anti-Goals
- Using unofficial OAuth token scrapers or reverse-engineered Copilot proxies instead of the official `GitHub.Copilot.SDK`.
- Letting the model bypass workspace boundaries on the laptop or touch files on the PC server.
- Shipping a flat, tightly coupled server where SignalR hubs directly read or write SQLite or JSON files.

## Constraints

- Server host: Windows PC with .NET 10 (`10.0.404`), running continuously as a Windows Service.
- LLM backend: Official `GitHub.Copilot.SDK` backed by the official GitHub Copilot CLI runtime (installed and logged in on the PC).
- Transport network: Private encrypted mesh (Tailscale WireGuard). No public port forwarding.
- Compliance: Strictly personal use by the subscription holder under GitHub Copilot Terms of Service.

## Module Map (Read on Demand)

| Module | File | Read When |
| :--- | :--- | :--- |
| System Topology | [01-system-topology.md](./01-system-topology.md) | Reviewing split-brain boundaries, communication alternatives, and .NET solution layout. |
| Repository Layer | [02-repository-layer.md](./02-repository-layer.md) | Designing or implementing domain entities, repository interfaces, SQLite/JSON storage, and DI wiring. |
| SignalR Protocol | [03-signalr-protocol.md](./03-signalr-protocol.md) | Implementing Hub methods, streaming deltas, server-to-client tool RPC, and reconnection handling. |
| Copilot SDK & Tools | [04-copilot-sdk-and-tools.md](./04-copilot-sdk-and-tools.md) | Configuring `GitHub.Copilot.SDK`, `AvailableTools` isolation, `AIFunctionFactory` proxies, and local laptop tools. |
| Security & Guardrails | [05-security-and-guardrails.md](./05-security-and-guardrails.md) | Implementing API key auth, Tailscale binding, `WorkspaceGuard`, permission tiers, and command denylists. |
| Operations & Roadmap | [06-operations-and-roadmap.md](./06-operations-and-roadmap.md) | Deploying the Windows Service, configuring health checks, packaging the CLI, or planning implementation phases. |

## Core Architectural Decisions

Every major choice below carries its single-line reason:

1. **Runtime (.NET 10 across server, CLI, and shared library):** One language lets server and client share exact SignalR DTOs and compile the CLI into a single self-contained binary.
2. **Transport (ASP.NET Core SignalR over WebSocket):** SignalR natively supports server-to-client RPC with return values (`InvokeAsync<T>`), which removes manual correlation plumbing for remote tool execution.
3. **LLM Integration (Official `GitHub.Copilot.SDK` + `Microsoft.Extensions.AI`):** Keeps the project aligned with GitHub Copilot Terms of Service and integrates directly with `AIFunctionFactory`.
4. **Persistence Abstraction (Repository Pattern):** Isolates SignalR hubs, Copilot session orchestration, and CLI handlers from storage engines so SQLite, JSON files, or in-memory test fakes swap without touching business logic.
5. **Network Boundary (Tailscale private IP binding):** Avoids exposing a personal Copilot gateway to the public internet while keeping WireGuard encryption automatic.
6. **Tool Isolation (`AvailableTools` allowlist on the PC):** Guarantees Copilot CLI on the PC never runs built-in file or shell tools against the host machine.

## Left to the Builder

The following implementation details are intentionally left open to decide during coding:
- Exact SQLite migration mechanism (EF Core migrations vs lightweight Dapper + startup DDL script).
- Terminal markdown theme palette in `Spectre.Console`.
- Exact CLI binary name and command alias (e.g., `cpa` or `myagent`).
