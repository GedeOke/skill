---
name: configuration-schema
scope: configuration-and-options
read_when: Defining appsettings.json, strongly typed IOptions<T> classes, environment overrides, or laptop CLI profile settings.
depends_on: [ARCHITECTURE.md, 01-system-topology.md, 05-security-and-guardrails.md]
---

# 07. Configuration Schema (`appsettings.json` & `profiles.json`)

Every operational parameter (hostname, port, TLS certificate, active LLM provider, SignalR limits, and timeouts) is externalized into `appsettings.json` and bound via .NET `IOptions<T>` with startup validation (`ValidateDataAnnotations().ValidateOnStart()`). No hostname, IP address, or secret is hardcoded in source code.

## Configuration Precedence (Lowest to Highest)

1. `appsettings.json` (committed template with safe defaults and empty secret placeholders).
2. `appsettings.{Environment}.json` (e.g., `appsettings.Production.json`).
3. `appsettings.Local.json` (**gitignored**; holds machine-specific bind address/hostname, port, cert path, and local overrides).
4. Environment variables prefixed with `COPILOT_AGENT__` (double underscore maps nested sections, e.g., `COPILOT_AGENT__Auth__ApiKey`, `COPILOT_AGENT__Server__Tls__CertificatePassword`) and `ASPNETCORE_*` / command-line arguments.

**Secret Rule:** Committed `appsettings.json` always keeps secret fields (`CertificatePassword`, `ApiKey`) empty `""`. Provide actual values either via `COPILOT_AGENT__*` environment variables (preferred) or gitignored `appsettings.Local.json`. For TLS on Windows, you may also omit `.pfx` passwords altogether by setting `Server:Tls:CertificateThumbprint` to load directly from `Cert:\CurrentUser\My`.

## Server Configuration (`Agent.Server/appsettings.json`)

```json
{
  "Server": {
    "Host": "127.0.0.1",
    "BindAddresses": [],
    "BindLoopbackForHealth": true,
    "Port": 5150,
    "HubPath": "/agent-hub",
    "UseHttps": true,
    "Tls": {
      "CertificatePath": "",
      "CertificatePassword": "",
      "CertificateThumbprint": ""
    },
    "MaxConcurrentSessions": 3,
    "SessionIdleTimeoutMinutes": 5,
    "CleanupIntervalSeconds": 60,
    "MaxHistoryMessagesPerSession": 100
  },
  "SignalR": {
    "MaximumReceiveMessageSizeBytes": 2097152,
    "ClientTimeoutSeconds": 180,
    "KeepAliveIntervalSeconds": 15,
    "MaximumParallelInvocationsPerClient": 4
  },
  "Auth": {
    "Enabled": true,
    "AllowUnauthenticatedLan": false,
    "HeaderName": "Authorization",
    "Scheme": "Bearer",
    "ApiKey": ""
  },
  "LlmProvider": {
    "ActiveProvider": "VsCodeBridge",
    "DefaultModel": "gpt-4.1",
    "MaxToolStepsPerTurn": 25,
    "VsCodeBridge": {
      "BaseUrl": "http://127.0.0.1:5155",
      "TokenFilePath": "%LOCALAPPDATA%\\CopilotRemoteAgent\\bridge.token",
      "RequestTimeoutSeconds": 120,
      "Vendor": "copilot"
    },
    "CopilotSdk": {
      "CliPath": "",
      "StartupTimeoutSeconds": 30
    }
  },
  "FileLogging": {
    "MinimumLevel": "Information",
    "LogDirectory": "%LOCALAPPDATA%\\CopilotRemoteAgent\\logs",
    "RetentionDays": 14
  }
}
```

> **Note:** File logging uses `"FileLogging"` (not top-level `"Logging"`) so it never collides with ASP.NET Core's built-in `Microsoft.Extensions.Logging` section. Every `%ENVVAR%` path (`CertificatePath`, `TokenFilePath`, `LogDirectory`) must be expanded via `Environment.ExpandEnvironmentVariables(...)` at startup.

### Example Machine Override (`Agent.Server/appsettings.Local.json` - Gitignored)

```json
{
  "Server": {
    "Host": "<your-pc-hostname-or-lan-ip>",
    "BindAddresses": ["<your-pc-lan-ip>"],
    "BindLoopbackForHealth": true,
    "Port": 5150,
    "UseHttps": true,
    "Tls": {
      "CertificatePath": "%LOCALAPPDATA%\\CopilotRemoteAgent\\certs\\copilot-agent.pfx",
      "CertificatePassword": "<or-override-via-COPILOT_AGENT__Server__Tls__CertificatePassword>"
    }
  },
  "Auth": {
    "Enabled": true,
    "ApiKey": "<generated-256-bit-key-or-COPILOT_AGENT__Auth__ApiKey>"
  },
  "LlmProvider": {
    "ActiveProvider": "VsCodeBridge",
    "DefaultModel": "gpt-4.1"
  }
}
```

## Strongly Typed Options Binding & Recursive Validation (`Agent.Server/Program.cs`)

Pin `ContentRootPath = AppContext.BaseDirectory` so Task Scheduler (which defaults to `C:\Windows\System32`) always finds `appsettings.json` and `appsettings.Local.json`. Rebuild configuration sources in strict precedence order so `appsettings.Local.json` never overrides environment variables or CLI flags, and register recursive + cross-field validators (`[OptionsValidator]` / `[ValidateObjectMembers]` + `IValidateOptions<T>`):

```csharp
var builder = WebApplication.CreateBuilder(new WebApplicationOptions
{
    Args = args,
    ContentRootPath = AppContext.BaseDirectory
});

builder.Configuration.Sources.Clear();
builder.Configuration
    .SetBasePath(AppContext.BaseDirectory)
    .AddJsonFile("appsettings.json", optional: false, reloadOnChange: true)
    .AddJsonFile($"appsettings.{builder.Environment.EnvironmentName}.json", optional: true, reloadOnChange: true)
    .AddJsonFile("appsettings.Local.json", optional: true, reloadOnChange: true)
    .AddEnvironmentVariables(prefix: "ASPNETCORE_")
    .AddEnvironmentVariables(prefix: "COPILOT_AGENT__")
    .AddCommandLine(args);

builder.Services.AddOptionsWithValidateOnStart<ServerOptions, ServerOptionsValidator>()
    .BindConfiguration("Server");
builder.Services.AddOptionsWithValidateOnStart<AuthOptions, AuthOptionsValidator>()
    .BindConfiguration("Auth");
builder.Services.AddOptionsWithValidateOnStart<SignalROptions, SignalROptionsValidator>()
    .BindConfiguration("SignalR");
builder.Services.AddOptionsWithValidateOnStart<LlmProviderOptions, LlmProviderOptionsValidator>()
    .BindConfiguration("LlmProvider");
builder.Services.AddOptionsWithValidateOnStart<FileLoggingOptions, FileLoggingOptionsValidator>()
    .BindConfiguration("FileLogging");
```

Startup validators enforce critical cross-field invariants:
- `SignalR:MaximumParallelInvocationsPerClient >= 2`
- `Server:UseHttps == true` => valid existing `CertificatePath` (expanded) OR valid `CertificateThumbprint` in `Cert:\CurrentUser\My`
- `Auth:Enabled == true` => `ApiKey.Length >= 32`; `Auth:Enabled == false` on non-loopback host => rejected unless `Auth:AllowUnauthenticatedLan == true`
- `LlmProvider:ActiveProvider` in `{ "VsCodeBridge", "CopilotSdk" }` and `MaxToolStepsPerTurn` in `[1, 100]`

### Kestrel Explicit Bind & TLS Configuration (`Agent.Server/Program.cs`)

Prefer explicit IPv4/IPv6 addresses in `Server:BindAddresses` (avoiding multi-NIC ambiguity on PCs with WSL/Docker/VPN adapters), falling back to `IPAddress.TryParse(Host)` or validated DNS resolution. Optionally bind `IPAddress.Loopback` when `BindLoopbackForHealth` is `true` so local `https://localhost:5150/health` works alongside LAN access, and log every bound `IPAddress:Port` on startup:

```csharp
var serverOpts = builder.Configuration.GetSection("Server").Get<ServerOptions>()
    ?? throw new InvalidOperationException("Missing 'Server' configuration section.");

var addresses = ResolveBindAddresses(serverOpts); // Uses BindAddresses if non-empty, else parses Host + optional IPAddress.Loopback
var certPath = Environment.ExpandEnvironmentVariables(serverOpts.Tls.CertificatePath);

builder.WebHost.ConfigureKestrel(kestrel =>
{
    foreach (var addr in addresses.Distinct())
    {
        kestrel.Listen(addr, serverOpts.Port, listen =>
        {
            if (serverOpts.UseHttps)
            {
                if (!string.IsNullOrWhiteSpace(serverOpts.Tls.CertificateThumbprint))
                    listen.UseHttps(LoadCertFromCurrentUserStore(serverOpts.Tls.CertificateThumbprint));
                else
                    listen.UseHttps(certPath, serverOpts.Tls.CertificatePassword);
            }
        });
    }
});
```

## Laptop CLI Profile Configuration (`<config-root>/profiles.json`)

Managed by `IClientProfileRepository` (`JsonClientProfileRepository` in `Agent.Infrastructure.Client`). Switching between hosts or permission presets requires only switching `--profile <name>`. `pinnedCertThumbprints` supports multiple SHA-256 pins for zero-downtime certificate renewal (and accepts legacy single `pinnedCertThumbprint` on read):

```json
{
  "defaultProfile": "work-pc",
  "profiles": [
    {
      "profileName": "work-pc",
      "serverUrl": "https://<server-host>:5150/agent-hub",
      "apiKey": "<matching-256-bit-api-key>",
      "pinnedCertThumbprints": ["<sha256-thumbprint-from-pc>"],
      "defaultModel": "gpt-4.1",
      "permissionMode": "safe",
      "commandTimeoutSeconds": 60,
      "maxToolOutputBytes": 32768
    }
  ]
}
```

## NuGet Package Source Configuration (Artifactory)

If the PC already resolves packages through JFrog Artifactory in the terminal via global user config (`%APPDATA%\NuGet\NuGet.Config`) or a corporate NuGet credential provider, **no Artifactory environment variables or repo-level credentials are needed**. Run `dotnet restore` directly.

Only add a repo-root `nuget.config` (without embedded secrets) if building on a fresh machine that lacks global Artifactory config:

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <clear />
    <add key="ArtifactoryNuGet" value="https://<artifactory-host>/artifactory/api/nuget/v3/<nuget-repo-key>/index.json" />
  </packageSources>
</configuration>
```

If `src/Agent.VsCodeBridge` (TypeScript) also restores npm dependencies behind the same network, reuse your global `~/.npmrc` or add a project `.npmrc` pointing to the Artifactory npm virtual repository.

## Quick Setup: Self-Signed TLS Certificate, API Key & `appsettings.Local.json`

Generate a multi-SAN self-signed `.pfx` certificate (in user-writable `%LOCALAPPDATA%`, without storing passwords in PowerShell history) and a random 256-bit API key once on the PC (no Admin rights required):

```powershell
$certDir = Join-Path $env:LOCALAPPDATA "CopilotRemoteAgent\certs"
New-Item -ItemType Directory -Force -Path $certDir | Out-Null

$cert = New-SelfSignedCertificate `
    -DnsName "<your-pc-hostname>", "<your-pc-fqdn>", "localhost" `
    -KeyAlgorithm RSA -KeyLength 2048 `
    -CertStoreLocation "Cert:\CurrentUser\My" `
    -NotAfter (Get-Date).AddYears(2)

# Prompts securely without saving plaintext password in PSReadLine history
$pw = Read-Host -Prompt "Enter PFX export password" -AsSecureString
Export-PfxCertificate -Cert $cert -FilePath (Join-Path $certDir "copilot-agent.pfx") -Password $pw | Out-Null

# Generate a 256-bit Bearer API key
$keyBytes = [byte[]]::new(32)
[System.Security.Cryptography.RandomNumberGenerator]::Fill($keyBytes)
$apiKey = [Convert]::ToBase64String($keyBytes)

Write-Output "SHA-256 Thumbprint (for profiles.json): $($cert.GetCertHashString('SHA256'))"
Write-Output "Generated Auth:ApiKey: $apiKey"
```

Create `%LOCALAPPDATA%\CopilotRemoteAgent\server\appsettings.Local.json` (gitignored if kept in `src/Agent.Server/` during development):

```json
{
  "Server": {
    "Host": "<your-pc-hostname>",
    "BindAddresses": ["<your-pc-lan-ip>"],
    "BindLoopbackForHealth": true,
    "Port": 5150,
    "UseHttps": true,
    "Tls": {
      "CertificatePath": "%LOCALAPPDATA%\\CopilotRemoteAgent\\certs\\copilot-agent.pfx",
      "CertificatePassword": "<pfx-password-or-set-via-COPILOT_AGENT__Server__Tls__CertificatePassword>"
    }
  },
  "Auth": {
    "Enabled": true,
    "ApiKey": "<generated-api-key-or-set-via-COPILOT_AGENT__Auth__ApiKey>"
  },
  "LlmProvider": {
    "ActiveProvider": "VsCodeBridge",
    "DefaultModel": "gpt-4.1"
  }
}
```
