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
        CliRepo["Client Repositories (profiles.json)"]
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
        SrvRepo["Server Repositories (SQLite)"]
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

## Layered Solution Layout (.NET 10 + Optional VS Code Bridge)

The solution separates domain contracts, application orchestration, infrastructure repositories, LLM providers, and delivery surfaces (SignalR Hub, CLI, and the thin VS Code Bridge extension).

```text
CopilotRemoteAgent/
├── CopilotRemoteAgent.slnx
├── nuget.config                        # Artifactory NuGet v3 feed configuration (no embedded secrets)
├── docs/
│   └── architecture/
├── src/
│   ├── Agent.Domain/                   # Entities, value objects, repository & LLM provider interfaces
│   │   ├── Entities/
│   │   │   ├── AgentSession.cs
│   │   │   ├── ConversationMessage.cs
│   │   │   ├── ToolExecutionLog.cs
│   │   │   └── ClientProfile.cs
│   │   ├── Interfaces/
│   │   │   └── ILlmProvider.cs
│   │   └── Repositories/
│   │       ├── ISessionRepository.cs
│   │       ├── IMessageRepository.cs
│   │       ├── IToolAuditRepository.cs
│   │       └── IClientProfileRepository.cs
│   ├── Agent.Shared/                   # SignalR contracts and wire DTOs shared by Server and CLI
│   │   ├── Contracts/
│   │   │   ├── IAgentClient.cs
│   │   │   ├── IAgentServer.cs
│   │   │   ├── ToolCallRequest.cs
│   │   │   ├── ToolCallResult.cs
│   │   │   └── SessionStartRequest.cs
│   │   └── Constants/
│   │       └── ToolNames.cs
│   ├── Agent.Infrastructure/           # Concrete Repositories (SQLite, JSON) + LLM Provider adapters
│   │   ├── Configuration/
│   │   │   ├── ServerOptions.cs
│   │   │   ├── LlmProviderOptions.cs
│   │   │   ├── SignalROptions.cs
│   │   │   └── PersistenceOptions.cs
│   │   ├── Llm/
│   │   │   ├── VsCodeLmBridgeProvider.cs
│   │   │   └── CopilotSdkLlmProvider.cs
│   │   ├── Persistence/
│   │   │   ├── SqliteConnectionFactory.cs
│   │   │   ├── SqliteSessionRepository.cs
│   │   │   ├── SqliteMessageRepository.cs
│   │   │   ├── SqliteToolAuditRepository.cs
│   │   │   └── JsonClientProfileRepository.cs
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
│   │   │   └── RemoteToolFactory.cs
│   │   └── Health/
│   │       └── LlmProviderHealthCheck.cs
│   ├── Agent.VsCodeBridge/             # Thin TypeScript VS Code extension (localhost-only bridge)
│   │   ├── package.json
│   │   └── src/
│   │       └── extension.ts            # Exposes localhost HTTP/SSE wrapper over vscode.lm
│   └── Agent.Cli/                      # .NET 10 Console App (Laptop)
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
    ├── Agent.Infrastructure.Tests/
    ├── Agent.Server.Tests/
    └── Agent.Cli.Tests/
```

## Dependency Direction Rules

- `Agent.Domain` references nothing outside the .NET 10 BCL.
- `Agent.Shared` holds only wire contracts and DTOs; it has no database or LLM SDK dependencies.
- `Agent.Infrastructure` implements `Agent.Domain` repository and `ILlmProvider` interfaces.
- `Agent.Server` depends on `Agent.Domain`, `Agent.Shared`, and wires `Agent.Infrastructure` at `Program.cs` using `appsettings.json` options.
- `Agent.Cli` depends on `Agent.Domain`, `Agent.Shared`, and `JsonClientProfileRepository` from `Agent.Infrastructure`.
