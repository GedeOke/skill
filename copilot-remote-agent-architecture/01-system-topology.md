---
name: system-topology
scope: architecture-overview
read_when: Understanding how PC server and laptop CLI split responsibilities, comparing transport approaches, or scaffolding the .NET 10 solution.
depends_on: [ARCHITECTURE.md]
---

# 01. System Topology & Solution Layout

## Split-Brain Topology

The system divides responsibility along a strict physical boundary: reasoning and model credentials stay on the PC; workspace access and side effects stay on the laptop.

```mermaid
flowchart LR
    subgraph Laptop["Laptop Client (Hands)"]
        User["User in Terminal"]
        CLI["Agent.Cli (.NET 10 Console)"]
        Guard["WorkspaceGuard & PermissionPolicy"]
        Tools["Local Tool Executors"]
        CliRepo["Client Repositories (Config & Audit)"]
        FS["Laptop Workspace & Shell"]

        User <--> CLI
        CLI <--> Guard
        Guard <--> Tools
        Tools <--> FS
        CLI <--> CliRepo
    end

    subgraph Mesh["Private Mesh (Tailscale WireGuard)"]
        Link["http://100.x.y.z:5150/agent-hub"]
    end

    subgraph PC["Windows PC Server 24/7 (Brain)"]
        Hub["Agent.Server (ASP.NET Core SignalR)"]
        App["Application Services (Orchestration)"]
        SrvRepo["Server Repositories (SQLite)"]
        SDK["GitHub.Copilot.SDK"]
        CopilotRuntime["GitHub Copilot CLI Runtime"]
        Cloud["GitHub Copilot Cloud"]

        Hub <--> App
        App <--> SrvRepo
        App <--> SDK
        SDK <--> CopilotRuntime
        CopilotRuntime <--> Cloud
    end

    CLI <==>|"WebSocket (SignalR RPC + Streaming)"| Link
    Link <==>|"Bearer API Key"| Hub
```

## Communication Approaches Considered

Three transport designs were evaluated before selecting SignalR:

| Approach | Mechanism | Trade-Offs | Verdict |
| :--- | :--- | :--- | :--- |
| **ASP.NET Core SignalR** | Persistent WebSocket with native bi-directional RPC (`InvokeAsync<T>` from server to client). | Native .NET typing, automatic reconnect hooks, and direct return values for proxied tool calls. Requires a SignalR client rather than plain `curl`. | **Selected** |
| **REST + SSE + Tool Callback** | Client posts prompt, reads SSE stream, and posts tool results to a second HTTP endpoint. | Easy to inspect with standard HTTP tools, but requires manual `TaskCompletionSource` correlation per tool call and fragile disconnect recovery. | Rejected |
| **gRPC Bi-Directional Stream** | Protobuf duplex streaming over HTTP/2. | Low serialization overhead and strict schemas, but adds `.proto` codegen boilerplate and stricter TLS/HTTP2 configuration on local mesh networks. | Rejected |

SignalR was selected because a single persistent connection carries both token streaming (`SendAsync`) and synchronous-looking remote tool execution (`InvokeAsync<ToolCallResult>`) without custom correlation queues.

## Layered Solution Layout (.NET 10)

The solution separates domain contracts, application orchestration, infrastructure repositories, and delivery surfaces (SignalR Hub and CLI).

```text
CopilotRemoteAgent/
├── CopilotRemoteAgent.slnx
├── docs/
│   └── architecture/
├── src/
│   ├── Agent.Domain/                   # Entities, value objects, repository interfaces (zero external deps)
│   │   ├── Entities/
│   │   │   ├── AgentSession.cs
│   │   │   ├── ConversationMessage.cs
│   │   │   ├── ToolExecutionLog.cs
│   │   │   └── ClientProfile.cs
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
│   ├── Agent.Infrastructure/           # Concrete Repository implementations (SQLite for Server, JSON for CLI)
│   │   ├── Persistence/
│   │   │   ├── SqliteConnectionFactory.cs
│   │   │   ├── SqliteSessionRepository.cs
│   │   │   ├── SqliteMessageRepository.cs
│   │   │   ├── SqliteToolAuditRepository.cs
│   │   │   └── JsonClientProfileRepository.cs
│   │   └── DependencyInjection.cs
│   ├── Agent.Server/                   # ASP.NET Core SignalR Host + Copilot SDK orchestration (PC)
│   │   ├── Program.cs
│   │   ├── Auth/
│   │   │   └── ApiKeyMiddleware.cs
│   │   ├── Hubs/
│   │   │   └── AgentHub.cs
│   │   ├── Application/
│   │   │   ├── AgentOrchestrator.cs
│   │   │   ├── CopilotHostService.cs
│   │   │   └── RemoteToolFactory.cs
│   │   └── Health/
│   │       └── CopilotHealthCheck.cs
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
│           └── TerminalRenderer.cs
└── tests/
    ├── Agent.Domain.Tests/
    ├── Agent.Infrastructure.Tests/
    ├── Agent.Server.Tests/
    └── Agent.Cli.Tests/
```

## Dependency Direction Rules

- `Agent.Domain` references nothing outside the .NET 10 BCL.
- `Agent.Shared` holds only wire contracts and DTOs; it has no database or Copilot SDK dependencies.
- `Agent.Infrastructure` implements `Agent.Domain.Repositories` interfaces.
- `Agent.Server` depends on `Agent.Domain`, `Agent.Shared`, and registers `Agent.Infrastructure` at the composition root (`Program.cs`). Hubs and orchestrators only inject repository interfaces, never concrete SQLite types.
- `Agent.Cli` depends on `Agent.Domain`, `Agent.Shared`, and `JsonClientProfileRepository` from `Agent.Infrastructure` for local profile persistence.
