---
name: system-topology
scope: architecture-overview
read_when: Understanding how PC server and laptop CLI split responsibilities, comparing transport approaches, or scaffolding the .NET 10 solution.
depends_on: [ARCHITECTURE.md]
---

# 01. System Topology & Solution Layout

## Split-Brain Topology

The system divides responsibility along a strict physical boundary: reasoning and model credentials stay on the PC; workspace access and side effects stay on the laptop. Hostname, port, and active LLM provider are read from `appsettings.json`.

```mermaid
flowchart LR
    subgraph Laptop["Laptop Client (Hands)"]
        User["User in Terminal"]
        CLI["Agent.Cli (.NET 10 Console)"]
        Guard["WorkspaceGuard & PermissionPolicy"]
        Tools["Local Tool Executors"]
        CliRepo["Client Repositories (profiles & local sessions)"]
        FS["Laptop Workspace & Shell"]

        User <--> CLI
        CLI <--> Guard
        Guard <--> Tools
        Tools <--> FS
        CLI <--> CliRepo
    end

    subgraph Net["Private LAN / Corporate VPN / Tailscale"]
        Link["https://<server-host>:<port>/agent-hub"]
    end

    subgraph PC["Windows PC Server (Brain)"]
        Hub["Agent.Server (ASP.NET Core SignalR)"]
        App["AgentOrchestrator + ILlmProvider"]
        SrvRepo["Server Repositories (In-Memory)"]
        VsBridge["Agent.VsCodeBridge (localhost:127.0.0.1)<br/>VS Code Extension (vscode.lm API)"]
        CopilotSDK["Optional: GitHub.Copilot.SDK<br/>(Copilot CLI Runtime)"]
        Cloud["GitHub Copilot Cloud"]

        Hub <--> App
        App <--> SrvRepo
        App <--> VsBridge
        App -.->|"if ActiveProvider=CopilotSdk"| CopilotSDK
        VsBridge <--> Cloud
        CopilotSDK <--> Cloud
    end

    CLI <==>|"WSS (SignalR RPC + Streaming)"| Link
    Link <==>|"TLS + Bearer API Key"| Hub
```

## Communication Approaches Considered

Three transport designs were evaluated before selecting SignalR:

| Approach | Mechanism | Trade-Offs | Verdict |
| :--- | :--- | :--- | :--- |
| **ASP.NET Core SignalR** | Persistent WebSocket (WSS) with native bi-directional RPC (`InvokeAsync<T>` from server to client). | Native .NET typing, automatic reconnect hooks, and direct return values for proxied tool calls. Requires a SignalR client rather than plain `curl`. | **Selected** |
| **REST + SSE + Tool Callback** | Client posts prompt, reads SSE stream, and posts tool results to a second HTTP endpoint. | Easy to inspect with standard HTTP tools, but requires manual `TaskCompletionSource` correlation per tool call and fragile disconnect recovery. | Rejected |
| **gRPC Bi-Directional Stream** | Protobuf duplex streaming over HTTP/2. | Low serialization overhead and strict schemas, but adds `.proto` codegen boilerplate and stricter HTTP/2 proxy constraints on corporate VPNs. | Rejected |

SignalR was selected because a single persistent WSS connection carries both token streaming (`SendAsync`) and remote tool execution (`InvokeAsync<ToolCallResult>`) without custom correlation queues.

## Layered Solution Layout (.NET 10 + VS Code Bridge)

The solution separates domain contracts, wire DTOs, server infrastructure, lightweight client infrastructure, and delivery surfaces (SignalR Hub, single-file CLI, and the thin VS Code Bridge extension) so `Agent.Cli` never pulls server-only LLM SDK packages.

```text
CopilotRemoteAgent/
├── CopilotRemoteAgent.slnx
├── nuget.config                        # Optional Artifactory NuGet v3 feed config (only if global NuGet.Config is absent)
├── docs/
│   └── architecture/
├── src/
│   ├── Agent.Domain/                   # Zero external deps: entities, enums, tool definitions, repo & ILlmProvider interfaces
│   │   ├── Entities/
│   │   │   ├── AgentSession.cs
│   │   │   ├── SessionStatus.cs
│   │   │   ├── ConversationMessage.cs
│   │   │   ├── ClientProfile.cs
│   │   │   ├── LocalSessionRecord.cs
│   │   │   └── LocalSessionSummary.cs
│   │   ├── Tools/
│   │   │   ├── ToolNames.cs
│   │   │   └── LlmToolDefinition.cs
│   │   ├── Interfaces/
│   │   │   └── ILlmProvider.cs         # Also holds LlmToolCall, LlmToolResult, LlmTurnRequest, LlmStreamChunk
│   │   └── Repositories/
│   │       ├── ISessionRepository.cs
│   │       ├── IMessageRepository.cs
│   │       ├── IClientProfileRepository.cs
│   │       └── ILocalSessionRepository.cs
│   ├── Agent.Shared/                   # SignalR hub contracts and wire DTOs shared by Server and CLI
│   │   └── Contracts/
│   │       ├── IAgentClient.cs
│   │       ├── IAgentServer.cs
│   │       ├── ChatHistoryItemDto.cs
│   │       ├── SessionStartRequest.cs
│   │       ├── SessionStartedDto.cs
│   │       ├── TurnSummaryDto.cs
│   │       ├── ToolCallRequest.cs
│   │       └── ToolCallResult.cs
│   ├── Agent.Infrastructure.Server/    # Server-only: IOptions<T>, In-Memory stores, ILlmProvider implementations
│   │   ├── Configuration/
│   │   │   ├── ServerOptions.cs
│   │   │   ├── AuthOptions.cs
│   │   │   ├── SignalROptions.cs
│   │   │   ├── LlmProviderOptions.cs
│   │   │   ├── FileLoggingOptions.cs
│   │   │   └── OptionsValidators.cs    # Recursive & cross-field IValidateOptions<T> validators
│   │   ├── Llm/
│   │   │   ├── VsCodeLmBridgeProvider.cs
│   │   │   └── CopilotSdkLlmProvider.cs
│   │   ├── Persistence/
│   │   │   ├── InMemorySessionRepository.cs
│   │   │   └── InMemoryMessageRepository.cs
│   │   └── DependencyInjection.cs
│   ├── Agent.Infrastructure.Client/    # Lightweight CLI-only JSON persistence (no LLM SDK or ASP.NET refs)
│   │   ├── Persistence/
│   │   │   ├── JsonClientProfileRepository.cs
│   │   │   └── JsonLocalSessionRepository.cs
│   │   └── DependencyInjection.cs
│   ├── Agent.Server/                   # ASP.NET Core SignalR Host + Orchestration (PC)
│   │   ├── Program.cs
│   │   ├── appsettings.json            # Default configurable template (no real hostnames/secrets)
│   │   ├── appsettings.Local.json      # Gitignored machine-specific overrides
│   │   ├── Auth/
│   │   │   └── ApiKeyMiddleware.cs
│   │   ├── Hubs/
│   │   │   └── AgentHub.cs
│   │   ├── Application/
│   │   │   ├── AgentOrchestrator.cs
│   │   │   └── SessionCleanupWorker.cs
│   │   └── Health/
│   │       └── LlmProviderHealthCheck.cs
│   ├── Agent.VsCodeBridge/             # Thin TypeScript VS Code extension (localhost-only bridge)
│   │   ├── package.json                # Contributes agentBridge.authorize command & agentBridge.port setting
│   │   └── src/
│   │       └── extension.ts            # Exposes 127.0.0.1 HTTP/SSE wrapper over vscode.lm
│   └── Agent.Cli/                      # .NET 10 Console App (Laptop, single-file self-contained)
│       ├── Program.cs
│       ├── Connection/
│       │   └── AgentHubClient.cs
│       ├── Execution/
│       │   ├── ToolDispatcher.cs
│       │   ├── WorkspaceGuard.cs
│       │   ├── PermissionPolicy.cs
│       │   └── Tools/
│       └── UI/
│           ├── TerminalRenderer.cs
│           ├── PromptInputHandler.cs
│           ├── DiffPreviewRenderer.cs
│           ├── SlashCommandRouter.cs
│           └── ThemePalette.cs
└── tests/
    ├── Agent.Domain.Tests/
    ├── Agent.Infrastructure.Server.Tests/
    ├── Agent.Infrastructure.Client.Tests/
    ├── Agent.Server.Tests/
    └── Agent.Cli.Tests/
```

## Dependency Direction Rules

- `Agent.Domain` references nothing outside the .NET 10 BCL.
- `Agent.Shared` holds only wire contracts and DTOs; it has no storage, ASP.NET, or LLM SDK dependencies.
- `Agent.Infrastructure.Server` references `Agent.Domain` only (never `Agent.Server` or `Agent.Shared`) and implements `ISessionRepository`, `IMessageRepository`, and `ILlmProvider`.
- `Agent.Infrastructure.Client` references `Agent.Domain` only (zero LLM SDK or ASP.NET packages) and implements `IClientProfileRepository` and `ILocalSessionRepository`.
- `Agent.Server` depends on `Agent.Domain`, `Agent.Shared`, and wires `Agent.Infrastructure.Server` in `Program.cs`.
- `Agent.Cli` depends on `Agent.Domain`, `Agent.Shared`, and `Agent.Infrastructure.Client` (`JsonClientProfileRepository` and `JsonLocalSessionRepository`) — keeping single-file cross-platform binaries small and free of server SDKs.
