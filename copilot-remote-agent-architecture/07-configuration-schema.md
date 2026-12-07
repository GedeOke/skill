---
name: configuration-schema
scope: configuration-and-options
read_when: Defining appsettings.json, strongly typed IOptions<T> classes, environment overrides, or laptop CLI profile settings.
depends_on: [ARCHITECTURE.md, 01-system-topology.md, 05-security-and-guardrails.md]
---

# 07. Configuration Schema (`appsettings.json` & `profiles.json`)

Every operational parameter (hostname, port, TLS certificate, active LLM provider, SignalR limits, timeouts, and database paths) is externalized into `appsettings.json` and bound via .NET `IOptions<T>` with startup validation (`ValidateDataAnnotations().ValidateOnStart()`). No hostname, IP address, or secret is hardcoded in source code.

## Configuration Precedence (Lowest to Highest)

1. `appsettings.json` (committed template with safe defaults and placeholders).
2. `appsettings.{Environment}.json` (e.g., `appsettings.Production.json`).
3. `appsettings.Local.json` (**gitignored**; holds machine-specific hostname, port, cert path, and local overrides).
4. Environment variables prefixed with `COPILOT_AGENT__` (double underscore maps nested sections, e.g., `COPILOT_AGENT__Server__Host`).

Secrets (API keys, bridge shared secrets, certificate passwords) are referenced by environment variable name in `appsettings.json` and never stored as plaintext values in committed files.

## Server Configuration (`Agent.Server/appsettings.json`)

```json
{
  "Server": {
    "Host": "127.0.0.1",
    "Port": 5150,
    "HubPath": "/agent-hub",
    "UseHttps": true,
    "Tls": {
      "CertificatePath": "",
      "CertificatePassword": ""
    },
    "MaxConcurrentSessions": 3,
    "SessionIdleTimeoutMinutes": 5,
    "CleanupIntervalSeconds": 60
  },
  "SignalR": {
    "MaximumReceiveMessageSizeBytes": 2097152,
    "ClientTimeoutSeconds": 180,
    "KeepAliveIntervalSeconds": 15,
    "MaximumParallelInvocationsPerClient": 4
  },
  "Auth": {
    "Enabled": false,
    "HeaderName": "Authorization",
    "Scheme": "Bearer",
    "ApiKey": ""
  },
  "Persistence": {
    "SqlitePath": "%ProgramData%\\CopilotRemoteAgent\\agent.db",
    "EnableWal": true,
    "MaxHistoryMessagesPerSession": 100
  },
  "LlmProvider": {
    "ActiveProvider": "VsCodeBridge",
    "DefaultModel": "gpt-4.1",
    "VsCodeBridge": {
      "BaseUrl": "http://127.0.0.1:5155",
      "RequestTimeoutSeconds": 120,
      "Vendor": "copilot"
    },
    "CopilotSdk": {
      "CliPath": "",
      "StartupTimeoutSeconds": 30
    }
  },
  "Logging": {
    "MinimumLevel": "Information",
    "LogDirectory": "%ProgramData%\\CopilotRemoteAgent\\logs",
    "RetentionDays": 14
  }
}
```

### Example Machine Override (`Agent.Server/appsettings.Local.json` - Gitignored)

```json
{
  "Server": {
    "Host": "<your-pc-hostname-or-ip>",
    "Port": 5150,
    "UseHttps": true,
    "Tls": {
      "CertificatePath": "C:\\Certs\\copilot-agent.pfx"
    }
  },
  "LlmProvider": {
    "ActiveProvider": "VsCodeBridge"
  }
}
```

## Strongly Typed Options Binding (`Agent.Server/Program.cs`)

```csharp
builder.Configuration
    .AddJsonFile("appsettings.json", optional: false, reloadOnChange: true)
    .AddJsonFile($"appsettings.{builder.Environment.EnvironmentName}.json", optional: true, reloadOnChange: true)
    .AddJsonFile("appsettings.Local.json", optional: true, reloadOnChange: true)
    .AddEnvironmentVariables(prefix: "COPILOT_AGENT__");

builder.Services.AddOptions<ServerOptions>()
    .BindConfiguration("Server")
    .ValidateDataAnnotations()
    .ValidateOnStart();

builder.Services.AddOptions<SignalROptions>()
    .BindConfiguration("SignalR")
    .ValidateDataAnnotations()
    .ValidateOnStart();

builder.Services.AddOptions<LlmProviderOptions>()
    .BindConfiguration("LlmProvider")
    .ValidateDataAnnotations()
    .ValidateOnStart();

builder.Services.AddOptions<PersistenceOptions>()
    .BindConfiguration("Persistence")
    .ValidateDataAnnotations()
    .ValidateOnStart();
```

### Kestrel Hostname & TLS Binding (`Agent.Server/Program.cs`)

Because `KestrelServerOptions.Listen(IPAddress, int)` expects an `IPAddress` rather than a DNS hostname, resolve `Server:Host` at startup (`IPAddress.TryParse` with fallback to `Dns.GetHostAddresses` preferring IPv4) and attach the configured `.pfx` certificate:

```csharp
var serverOpts = builder.Configuration.GetSection("Server").Get<ServerOptions>()!;
var bindAddress = IPAddress.TryParse(serverOpts.Host, out var parsedIp)
    ? parsedIp
    : Dns.GetHostAddresses(serverOpts.Host)
        .First(ip => ip.AddressFamily == AddressFamily.InterNetwork);

builder.WebHost.ConfigureKestrel(kestrel =>
{
    kestrel.Listen(bindAddress, serverOpts.Port, listen =>
    {
        if (serverOpts.UseHttps)
        {
            listen.UseHttps(serverOpts.Tls.CertificatePath, serverOpts.Tls.CertificatePassword);
        }
    });
});
```

## Laptop CLI Profile Configuration (`~/.config/copilot-remote-agent/profiles.json`)

Managed by `IClientProfileRepository` (`JsonClientProfileRepository`). Switching between hosts or permission presets requires only switching `--profile <name>`.

```json
{
  "defaultProfile": "work-pc",
  "profiles": [
    {
      "profileName": "work-pc",
      "serverUrl": "https://<server-host>:5150/agent-hub",
      "apiKey": "",
      "pinnedCertThumbprint": "<sha256-thumbprint-from-pc>",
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

## Quick Setup: Self-Signed TLS Certificate & `appsettings.Local.json`

Generate a self-signed `.pfx` certificate once in PowerShell on the PC (no Admin rights required):

```powershell
New-Item -ItemType Directory -Force -Path "C:\Certs" | Out-Null
$cert = New-SelfSignedCertificate `
    -DnsName "<your-pc-hostname>" `
    -CertStoreLocation "Cert:\CurrentUser\My" `
    -NotAfter (Get-Date).AddYears(2)

$pw = ConvertTo-SecureString -String "<your-pfx-password>" -Force -AsPlainText
Export-PfxCertificate -Cert $cert -FilePath "C:\Certs\copilot-agent.pfx" -Password $pw

# Copy this SHA-256 thumbprint into profiles.json on the laptop
Write-Output "SHA-256 Thumbprint: $($cert.GetCertHashString('SHA256'))"
```

Create `src/Agent.Server/appsettings.Local.json` (gitignored) on the PC:

```json
{
  "Server": {
    "Host": "<your-pc-hostname>",
    "Port": 5150,
    "UseHttps": true,
    "Tls": {
      "CertificatePath": "C:\\Certs\\copilot-agent.pfx",
      "CertificatePassword": "<your-pfx-password>"
    }
  },
  "Auth": {
    "Enabled": false,
    "ApiKey": ""
  },
  "LlmProvider": {
    "ActiveProvider": "VsCodeBridge",
    "DefaultModel": "gpt-4.1"
  }
}
```

If you later want Bearer authentication on a shared LAN, set `"Enabled": true` and fill `"ApiKey"` in both `appsettings.Local.json` (PC) and `profiles.json` (laptop).
