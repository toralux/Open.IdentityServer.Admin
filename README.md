![Toralux Open IdentityServer Admin](docs/Images/logo.png)

# Toralux Open.IdentityServer Admin

### Modern administration UI for Open IdentityServer and ASP.NET Core Identity

Manage IdentityServer clients and resources, ASP.NET Core Identity users and roles,
configuration health, auditing, and security from one modern interface.

[![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue?style=for-the-badge)](LICENSE)
[![Discord](https://img.shields.io/badge/Discord-Upstream-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/qTqQCSKWkX)

[**Installation**](#-installation-via-dotnet-new-template) ·
[**Local Development**](#-quick-start--local-development) ·
[**Docker**](#-running-via-docker-optional) ·
[**Roadmap**](#-roadmap--changelog) ·
[**Upstream Discord**](https://discord.gg/qTqQCSKWkX)

![Toralux Open IdentityServer Admin dashboard](https://raw.githubusercontent.com/toralux/Open.IdentityServer.Admin/main/docs/Images/light.png)

> [!IMPORTANT]
>
> ## Toralux fork — v0.1.0
>
> **Toralux Open IdentityServer Admin** is a fork of
> [skoruba/Duende.IdentityServer.Admin](https://github.com/skoruba/Duende.IdentityServer.Admin)
> at **v3.0.0** (commit `45da4dc4`), retargeted from Duende IdentityServer to
> **Open IdentityServer**. Packages ship as `Toralux.Open.IdentityServer.Admin.*`
> starting at **0.1.0**; upstream lineage is documented in
> [CHANGELOG.md](CHANGELOG.md) and [NOTICE](NOTICE).
>
> **Not affiliated with or endorsed by Rock Solid Knowledge / IdentityServer.com.**
> "Duende IdentityServer" is a trademark of Duende Software; "IdentityServer" is a
> trademark of Rock Solid Knowledge Ltd. This project is an independent
> administration UI for the open-source Open IdentityServer.

> ## What's in this UI
>
> A completely redesigned administration experience built with
> **React, TypeScript, Tailwind CSS, shadcn/ui, and .NET 10**.
>
> See the [roadmap and changelog](#-roadmap--changelog) for release history and upcoming features.

---

## Highlights

|     | Area                  | Highlights                                                                  |
| --- | --------------------- | --------------------------------------------------------------------------- |
| 🧭  | **New Admin UI**      | React, TypeScript, Tailwind CSS, and shadcn/ui                              |
| ⚙️  | **Modern backend**    | .NET 10 and Open IdentityServer 7.4.7                                     |
| 📊  | **Monitoring**        | Dashboards, configuration rules, and issue tracking                         |
| 🧙  | **Client management** | Improved workflows and guided client creation wizard                        |
| 🔐  | **Authentication**    | Passkey support in STS Identity                                             |
| 🧩  | **Mapping**           | Mapperly-based mapping pipeline and customization points                    |
| 🛡️  | **Security**          | Hardened audit logging and stronger validation                              |
| 🧪  | **Quality**           | Expanded Playwright UI, Admin API, STS, repository, and audit test coverage |

---

## Contents

- [Administration UI Preview](#administration-ui-preview)
- [Prerequisites](#-prerequisites)
- [Installation via `dotnet new` Template](#-installation-via-dotnet-new-template)
- [Quick Start – Local Development](#-quick-start--local-development)
- [Running via Docker](#-running-via-docker-optional)
- [EF Core & Data Access](#️-ef-core--data-access)
- [Authentication & Authorization](#-authentication--authorization)
- [Azure Key Vault Integration](#-azure-key-vault-integration)
- [Logging](#-logging)
- [Audit Logging](#-audit-logging)
- [External Authentication Providers](#-external-authentication-providers)
- [Email Service](#-email-service)
- [Health Checks](#-health-checks)
- [Localization](#-localization)
- [API & Swagger](#-api--swagger)
- [Admin UI Configuration](#-admin-ui-configuration)
- [STS Configuration](#️-sts-configuration)
- [Custom Configuration Rules](#-custom-configuration-rules)
- [Identity Mapping Customization](#-identity-mapping-customization)
- [Solution Overview](#-solution-overview)
- [Roadmap & Changelog](#-roadmap--changelog)
- [License](#-license)
- [Acknowledgements](#-acknowledgements)
- [Contact & Support](#-contact--support)

---

## Administration UI Preview

Explore the redesigned administration experience, built with **Tailwind CSS** and **shadcn/ui** components.

### 🌙 Dashboard (Dark)

![Admin-preview](docs/Images/dark.png)

### 🧙‍♂️ Client Creation – Wizard Flow

![Admin-Client-Wizard](docs/Images/client-wizard.png)

### 💼 Client Management

![Admin-Client-Edit](docs/Images/client-edit.png)

### 📡 Monitoring

Define and track configuration rules for clients, API resources, and identity resources:

- Flag deprecated OAuth 2.1 flows
- Enforce required scopes
- Validate naming conventions
- Warn about expired client secrets

#### 🧱 Configuration Rules

![Configuration-Rules](docs/Images/configuration-rules-v2.png)

#### 🧩 Configuration Issues

![Configuration-Issues](docs/Images/configuration-issues.png)

Custom rules of your own deployment: see [Custom Configuration Rules](#-custom-configuration-rules).

### Solution Structure

![Project structure](docs/Images/project-structure.png)

---

## ✅ Prerequisites

- .NET 10 SDK
- Node.js 18+ and npm (required for the React client)
- SQL Server (default LocalDB) or PostgreSQL
- Open IdentityServer 7.4.7

> **Note:** Using older .NET versions may cause 502.5 errors on IIS or application startup failures.

---

## 📦 Installation via dotnet new Template

> 🔒 **Database note:**  
> This template includes default EF migrations. Review them and back up your database before applying.

> ℹ️ **Migration note from IdentityServer4.Admin:**  
> The `UserSecretsId` for Admin, Admin API, and STS projects remains the same as in the older `Skoruba.IdentityServer4.Admin` solution to ease config migration. If you still have secrets from the old project on your machine, they will be reused (e.g., `ApplySeed` could point at your old DB). Change or clear user secrets if you need isolation.

### 1. Install the template

```sh
dotnet new install Toralux.Open.IdentityServer.Admin.Templates::0.1.0
```

### 2. Create a new project

```sh
dotnet new toralux.open-isadmin \
  --name MyProject \
  --title MyProject \
  --adminemail "admin@example.com" \
  --adminpassword "Passw0rd-123" \
  --adminrole MyRole \
  --adminclientid MyClientId \
  --adminclientsecret MyClientSecret \
  --dockersupport true \
  --requirepushedauthorization true
```

### Template Options

| Option                         | Description                                                                                                                                                                                                       |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--name`                       | Project name                                                                                                                                                                                                      |
| `--title`                      | Admin UI title and footer text                                                                                                                                                                                    |
| `--adminemail`                 | Initial admin email                                                                                                                                                                                               |
| `--adminpassword`              | Initial admin password                                                                                                                                                                                            |
| `--adminrole`                  | Role name used for admin authorization                                                                                                                                                                            |
| `--adminclientid`              | Client ID for the Admin UI OIDC client                                                                                                                                                                            |
| `--adminclientsecret`          | Client secret for the Admin UI OIDC client                                                                                                                                                                        |
| `--dockersupport`              | Include Docker support (`true` / `false`)                                                                                                                                                                         |
| `--requirepushedauthorization` | Require PAR for admin client (`true` / `false`, default `false`). **Note:** Pushed Authorization Requests require Duende IdentityServer Business Edition upstream and are not used by Open IdentityServer. [More info](https://docs.duendesoftware.com/identityserver/tokens/par/) |

---

## 🚀 Quick Start – Local Development

> **Note:** This section is for developers who want to clone and contribute to the repository. If you want to use the template, see the section above.

The solution contains **three runnable services**:

| Service       | Project                                      | Purpose                         |
| ------------- | -------------------------------------------- | ------------------------------- |
| **STS**       | `Toralux.Open.IdentityServer.STS.Identity` | IdentityServer + authentication |
| **Admin API** | `Toralux.Open.IdentityServer.Admin.Api`    | REST API backend                |
| **Admin UI**  | `Toralux.Open.IdentityServer.Admin`        | SPA host                        |

### 1. Clone the repository

```sh
git clone https://github.com/skoruba/Duende.IdentityServer.Admin
cd Open.IdentityServer.Admin
```

### 2. Install React dependencies (first run only)

```sh
cd src/Toralux.Open.IdentityServer.Admin.UI.Client
npm install
cd ../..
```

### 3. Run the services

Open three terminals and run:

```sh
# Terminal 1: STS (IdentityServer)
cd src/Toralux.Open.IdentityServer.STS.Identity
dotnet run

# Terminal 2: Admin API
cd src/Toralux.Open.IdentityServer.Admin.Api
dotnet run

# Terminal 3: Admin UI Host
cd src/Toralux.Open.IdentityServer.Admin
dotnet run
```

### 4. Default local URLs

| Service       | URL                                                   |
| ------------- | ----------------------------------------------------- |
| **STS**       | https://localhost:44310                               |
| **Admin API** | https://localhost:44302                               |
| **Admin UI**  | Check console output (usually https://localhost:7127) |

> By default, database migrations and seed data are enabled in Admin API (`ApplyDatabaseMigrations`, `ApplySeed`).

---

## 🐳 Running via Docker (Optional)

> **Tip:** For the fastest onboarding, use the `dotnet run` approach above. Docker requires custom domain and certificates.

### DNS Configuration

Update your hosts file to resolve `toralux.local`:

**Windows:** `C:\Windows\System32\drivers\etc\hosts`  
**Linux / macOS:** `/etc/hosts`

```text
127.0.0.1 toralux.local sts.toralux.local admin.toralux.local admin-api.toralux.local
```

### Certificates Setup

Use [mkcert](https://github.com/FiloSottile/mkcert) to generate self-signed local certificates.

#### Windows

```powershell
cd shared/nginx/certs
mkcert --install
copy $env:LOCALAPPDATA\mkcert\rootCA-key.pem ./cacerts.pem
copy $env:LOCALAPPDATA\mkcert\rootCA.pem ./cacerts.crt

# Generate toralux.local certificates
mkcert -cert-file toralux.local.crt -key-file toralux.local.key toralux.local *.toralux.local
mkcert -pkcs12 toralux.local.pfx toralux.local *.toralux.local
```

#### macOS / Linux

```bash
cd shared/nginx/certs
mkcert -install

# Copy root certificates (adjust paths for your system)
# macOS: ~/Library/Application\ Support/mkcert/
# Linux: ~/.local/share/mkcert/
cp "$(mkcert -CAROOT)/rootCA-key.pem" ./cacerts.pem
cp "$(mkcert -CAROOT)/rootCA.pem" ./cacerts.crt

# Generate toralux.local certificates
mkcert -cert-file toralux.local.crt -key-file toralux.local.key toralux.local *.toralux.local
mkcert -pkcs12 toralux.local.pfx toralux.local *.toralux.local
```

### Run Docker Compose

```sh
docker-compose build
docker-compose up -d
```

> Docker setup is based on [bravecobra's repository](https://github.com/bravecobra/identityserver-ui) – thanks! 😊

### Docker Images

Docker images are available on [Docker Hub](https://hub.docker.com/u/skoruba).

To publish images, check `build/publish-docker-images.ps1` and update the profile name.

#### Admin UI and Admin API in one container

For hosting platforms that charge per container (for example DigitalOcean App Platform), the image
`skoruba/duende-identityserver-admin-with-api` runs the Admin UI and the Admin API together: the Admin UI listens on
port `8080` and proxies the API calls to the Admin API, which listens only inside the container.
It is built from `deploy/admin-with-api/Dockerfile` and takes the same environment variables as the two separate images.
Give it 1 GB of memory; it runs on 512 MB, but close to the limit.

---

## 🗄️ EF Core & Data Access

### DbContexts

The solution uses the following `DbContext` classes:

- `AdminIdentityDbContext` – ASP.NET Core Identity data
- `AdminLogDbContext` – Logging data
- `IdentityServerConfigurationDbContext` – IdentityServer configuration store
- `IdentityServerPersistedGrantDbContext` – IdentityServer operational store
- `AuditLoggingDbContext` – Audit logging
- `IdentityServerDataProtectionDbContext` – Data protection keys
- `AdminConfigurationDbContext` – Admin configuration and monitoring (added in v3.0.0)

### Database Providers

- **SQL Server** (default)
- **PostgreSQL**

Switch providers in `appsettings.json`:

```json
"DatabaseProviderConfiguration": {
  "ProviderType": "SqlServer"
}
```

### Connection String Examples

> [!WARNING]
>
> **Seven connection strings** are used. Beyond the six obvious ones
> (`ConfigurationDbConnection`, `PersistedGrantDbConnection`, `IdentityDbConnection`,
> `AdminLogDbConnection`, `AdminAuditLogDbConnection`, `DataProtectionDbConnection`),
> hosts also read **`AdminConfigurationDbConnection`** (Admin UI configuration storage).
> When overriding per environment (env vars like
> `ConnectionStrings__AdminConfigurationDbConnection`, Key Vault, etc.),
> override **all seven** — missing the seventh causes hard-to-diagnose startup failures.

**SQL Server (LocalDB):**

```
Data Source=(LocalDb)\\MSSQLLocalDB;database=DuendeIdentityServerAdmin;trusted_connection=yes;
```

**PostgreSQL:**

```
Server=localhost;Port=5432;Database=DuendeIdentityServerAdmin;User Id=sa;Password=#;
```

### Running Entity Framework Migrations

> **Note:** Initial migrations are included in the repository.

Use the PowerShell script in `build/add-migrations.ps1`:

```powershell
.\add-migrations.ps1 -migration DbInit -migrationProviderName SqlServer
```

**Arguments:**

- `--migration` – Migration name
- `--migrationProviderName` – Provider type (choices: `All`, `SqlServer`, `PostgreSQL`)

### Seed Data

> [!NOTE]
>
> **Migrating from Skoruba/Duende Admin?** Open.IdentityServer seed secrets hash as
> **BASE64** (`Duende.IdentityModel` `ToSha256`), **not** the IS4-style lowercase **hex**
> SHA-256. Client secrets seeded or imported with hex hashes will not authenticate —
> re-hash (BASE64) or re-seed them when moving data from a Skoruba/Duende database.

Seed data is configured in:

- `identityserverdata.json` – IdentityServer clients and resources
- `identitydata.json` – ASP.NET Core Identity users and roles

Enable seeding via:

**Option 1:** Command line

```sh
dotnet run /seed
```

**Option 2:** Configuration (`appsettings.json`)

```json
"SeedConfiguration": {
  "ApplySeed": true
},
"DatabaseMigrationsConfiguration": {
  "ApplyDatabaseMigrations": true
}
```

---

## 🔐 Authentication & Authorization

- Admin policy: `AuthorizationConsts.AdministrationPolicy`
- Required role configured in `AdministrationRole` (appsettings.json)
- Admin UI authenticates via OIDC against STS
- Admin UI calls Admin API using client credentials

**Configuration in `appsettings.json`:**

```json
"AdministrationRole": "ToraluxIdentityAdminAdministrator"
```

---

## 🔑 Azure Key Vault Integration

Azure Key Vault supports:

- Configuration secrets
- Data Protection keys
- IdentityServer signing certificates

### Configuration

```json
"AzureKeyVaultConfiguration": {
  "AzureKeyVaultEndpoint": "https://your-vault.vault.azure.net/",
  "ReadConfigurationFromKeyVault": true,
  "ClientId": "",
  "ClientSecret": "",
  "UseClientCredentials": true
}
```

**For Azure App Service:** Only specify `AzureKeyVaultEndpoint`.  
**Outside Azure:** Use client credentials (register app in Azure Portal).

### Data Protection

```json
"DataProtectionConfiguration": {
  "ProtectKeysWithAzureKeyVault": true
},
"AzureKeyVaultConfiguration": {
  "DataProtectionKeyIdentifier": "https://your-vault.vault.azure.net/keys/dataprotection"
}
```

### IdentityServer Signing Certificate

```json
"AzureKeyVaultConfiguration": {
  "IdentityServerCertificateName": "IdentityServerSigningCert"
}
```

---

## 📝 Logging

Uses **Serilog**, configured in `serilog.json` of each host: Console and File out of the box, Seq can be added there as well.

### Error Logs in the Admin UI

The STS writes its warnings and errors into the `Log` table of `AdminLogDbConnection` (SQL Server and PostgreSQL), and the Admin UI shows them under **Monitoring → Error Logs** with the exception and the properties of each event. It is meant for a quick look at what went wrong in a smaller deployment; for production, send the logs to a log platform (Seq, OpenTelemetry, Elastic, Application Insights) through `serilog.json` and switch the database off.

STS (`appsettings.json`):

```json
{
  "ConnectionStrings": {
    "AdminLogDbConnection": "..."
  },
  "DatabaseLogConfiguration": {
    "Enabled": true,
    "MinimumLevel": "Warning"
  }
}
```

- Without `AdminLogDbConnection`, or with `Enabled: false`, nothing is written into the database
- The shipped `appsettings.json` has `AdminLogDbConnection` with the same LocalDB value as the other connection strings. In Docker, pass `ConnectionStrings__AdminLogDbConnection` to the STS container together with them
- A write that fails (an unreachable database, a missing `Log` table) does not stop the STS. The events are missing on the page and the STS reports the failure on its standard error output
- `MinimumLevel` applies on top of the Serilog minimum level of `serilog.json`, so the console can log more than the database
- The STS `serilog.json` logs from `Error` (the `Skoruba` namespace from `Information`). The cause of a failed request (e.g. `Unknown client or not enabled`) is logged at `Information`, together with every request - switch it on for a while (`Serilog:MinimumLevel:Default=Information`) or send it to a file or Seq rather than to the database

Admin API (`appsettings.json`) deletes the old events on startup and then once a day:

```json
{
  "DatabaseLogConfiguration": {
    "RetentionDays": 30
  }
}
```

`0`, the default, keeps them all. They can also be deleted from the page (**Delete older than…**); the picked day starts at midnight in the time zone of the browser.

Admin UI (`appsettings.json`) hides the page with `AdminConfiguration:BasicConfiguration:ErrorLogsEnabled: false`.

---

## 📊 Audit Logging

Integrated via [skoruba/AuditLogging](https://github.com/skoruba/AuditLogging).

**Configuration in `appsettings.json`:**

```json
"AuditLoggingConfiguration": {
  "Source": "IdentityServer.Admin.Web",
  "SubjectIdentifierClaim": "sub",
  "SubjectNameClaim": "name",
  "IncludeFormVariables": false
}
```

Audit logs are stored in the `AuditLog` table.

**Usage example:**

```csharp
await AuditEventLogger.LogEventAsync(new ClientDeletedEvent(client));
```

---

## 🔌 External Authentication Providers

Configure external providers in STS (`appsettings.json`):

```json
"ExternalProvidersConfiguration": {
  "UseGitHubProvider": false,
  "GitHubClientId": "",
  "GitHubClientSecret": "",
  "UseAzureAdProvider": false,
  "AzureAdClientId": "",
  "AzureAdTenantId": "",
  "AzureInstance": "https://login.microsoftonline.com/",
  "AzureAdSecret": "",
  "AzureAdCallbackPath": "/signin-oidc",
  "AzureDomain": ""
}
```

**Supported providers:**

- GitHub
- Azure AD
- Any provider via [aspnet-contrib/AspNet.Security.OAuth.Providers](https://github.com/aspnet-contrib/AspNet.Security.OAuth.Providers)

**Azure AD setup guide:**  
[Quickstart: Sign in users in ASP.NET Core web apps](https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-v2-aspnet-core-webapp)

---

## 📧 Email Service

### SendGrid

```json
"SendgridConfiguration": {
  "ApiKey": "",
  "SourceEmail": "",
  "SourceName": ""
}
```

### SMTP

```json
"SmtpConfiguration": {
  "From": "",
  "Host": "",
  "Login": "",
  "Password": ""
}
```

---

## 🏥 Health Checks

The STS (`https://localhost:44310`) and the Admin API (`https://localhost:44302`) expose three endpoints:

| Endpoint | Checks | Use |
|---|---|---|
| `/health/live` | none - the process responds | liveness probe |
| `/health/ready` | the databases; the STS also its signing keys, the Admin API also IdentityServer availability | readiness probe |
| `/health` | the same checks as `/health/ready` | monitoring, the Admin UI dashboard |

Keep the dependencies out of the liveness probe: a short database outage then takes the instances out of the load balancer instead of restarting all of them. The signing key check of the STS loads and unprotects the keys, so a new instance does that before it receives the first sign-in.

Kubernetes example for the STS:

```yaml
startupProbe:
  httpGet: { path: /health/live, port: 8080 }
  periodSeconds: 5
  failureThreshold: 30
readinessProbe:
  httpGet: { path: /health/ready, port: 8080 }
  periodSeconds: 10
  timeoutSeconds: 5
livenessProbe:
  httpGet: { path: /health/live, port: 8080 }
  periodSeconds: 10
```

---

## 🌍 Localization

Translations are stored in `/i18n`.

**Currently supported:**

- English

**Contributing translations:**  
Feel free to submit a PR with your translation! 😊

---

## 🧪 API & Swagger

Swagger UI is available at:

```
https://localhost:44302/swagger
```

**Configuration (`appsettings.json`):**

```json
"AdminApiConfiguration": {
  "IdentityServerBaseUrl": "https://localhost:44310",
  "OidcSwaggerUIClientId": "toralux_identity_admin_api_swaggerui",
  "OidcApiName": "toralux_identity_admin_api"
}
```

---

## 🧭 Admin UI Configuration

The Admin UI host (`Toralux.Open.IdentityServer.Admin`) reads its settings from the `AdminConfiguration` section of `appsettings.json`.

### Identity Management

`IdentityManagementEnabled` shows or hides the user and role management (ASP.NET Core Identity) in the Admin UI. Switch it off when the users live elsewhere and the Admin UI should manage the IdentityServer configuration only:

```json
"AdminConfiguration": {
  "BasicConfiguration": {
    "Title": "Toralux Open IdentityServer Admin UI",
    "BasePath": "/",
    "IdentityManagementEnabled": false
  }
}
```

With `false`, the _Identity Management_ menu, the dashboard card with the user and role counts, the _New user_ and _New role_ quick actions and the user search of the command palette are gone, and the user and role pages lead to the dashboard. The host serves the flag at `GET /configuration`, which the SPA reads at startup. The flag affects the UI only - the Admin API keeps serving its identity endpoints.

---

## ⚙️ STS Configuration

### Login Method

Choose between `Username` or `Email` login:

```json
"LoginConfiguration": {
  "ResolutionPolicy": "Username"
}
```

### User Registration

Enable or disable user registration:

```json
"RegisterConfiguration": {
  "Enabled": true
}
```

---

## 🔌 Custom Configuration Rules

A deployment adds its own rules next to the built-in ones. A rule is one class - its key, the texts the Admin UI shows, its parameters and the check over the pre-loaded configuration:

```csharp
public class ClientSecretMustExpireWithinOneYearRule
    : ConfigurationRuleBase<ClientSecretMustExpireWithinOneYearRule.Configuration>
{
    public override string Key => "Skoruba.ClientSecretMustExpireWithinOneYear";
    public override ConfigurationResourceType ResourceType => ConfigurationResourceType.Client;
    public override string DisplayName => "Client Secret Must Expire Within One Year";
    public override string Description => "Detects client secrets without an expiration or with one further away than the limit.";
    public override IReadOnlyList<ConfigurationRuleParameter> Parameters { get; } =
    [
        ConfigurationRuleParameter.Number("maxDays", "Maximum Days", "Days a secret may stay valid", defaultValue: 365, minValue: 1)
    ];
    public override string DefaultConfiguration => "{\"maxDays\": 365}";
    public override string DefaultMessageTemplate => "Client '{clientName}' has a secret that expires {expiration}, the limit is {maxDays} days";
    public override string DefaultFixDescription => "Set the expiration of the secret to at most {maxDays} days from now.";

    protected override IEnumerable<ConfigurationIssueView> Validate(ValidationContext context, Configuration configuration)
    {
        var maxDays = configuration.MaxDays ?? 365;
        var limit = DateTime.UtcNow.AddDays(maxDays);

        foreach (var client in context.Clients)
        foreach (var secret in client.ClientSecrets.Where(s => s.Expiration == null || s.Expiration > limit))
        {
            yield return Issue(client, new Dictionary<string, string>
            {
                ["clientName"] = GetDisplayName(client.ClientName, client.ClientId),
                ["expiration"] = secret.Expiration?.ToString("yyyy-MM-dd") ?? "never",
                ["maxDays"] = maxDays.ToString()
            });
        }
    }

    public class Configuration { public int? MaxDays { get; set; } }
}
```

Register the rules in `Startup` of the Admin API host, before or after `AddIdentityServerAdminApi`:

```csharp
services.AddConfigurationRulesFromAssemblyContaining<Startup>();
```

It registers every rule of the Admin API project, so another rule is just another class, e.g. in a `ConfigurationRules` folder. Use `AddConfigurationRule<TRule>()` to register a single rule instead.

After the next start of the Admin API the rule is in the **Configuration Rules** list, switched off, with its default settings: `SeedConfiguration:ApplyConfigurationRulesSeed` (on by default) adds a disabled row for every registered rule that has none and never changes an existing one. Configure and enable it there like a built-in one. With the seed turned off, create it under **Configuration Rules → Add New Rule**. No migration is needed - a rule is a row, not schema. Keys of custom rules are namespaced (`Vendor.RuleName`) so they never collide with rules added to this project later. A rule must not query the database itself: everything it needs is in the pre-loaded context, and it runs on every dashboard load.

---

## 🧩 Identity Mapping Customization

Identity DTO/entity mapping in `Toralux.Open.IdentityServer.Admin.BusinessLogic.Identity` is handled by `IdentityDataMapper`.

By default:

- Standard ASP.NET Core Identity fields are mapped explicitly.
- Additional custom fields are mapped automatically when DTO and entity use the same property name and compatible type.
- Internal Identity fields (`PasswordHash`, `SecurityStamp`, `ConcurrencyStamp`, `NormalizedUserName`, `NormalizedEmail`) are protected during DTO -> entity updates.

### 1. Same-name custom properties

If your custom `UserDto` / `RoleDto` and `IdentityUser` / `IdentityRole` share the same custom property name, no extra configuration is needed.

### 2. Different property names (customizers)

When names differ, implement customizers and register them in DI:

```csharp
services
    .AddAdminAspNetIdentityServices<...>()
    .AddIdentityUserMappingCustomizer<ApplicationUserDto, ApplicationUser, ApplicationUserMappingCustomizer>()
    .AddIdentityRoleMappingCustomizer<ApplicationRoleDto, ApplicationRole, ApplicationRoleMappingCustomizer>();
```

Customizers implement:

- `IIdentityUserMappingCustomizer<TUserDto, TUser>`
- `IIdentityRoleMappingCustomizer<TRoleDto, TRole>`

If your custom user DTO exposes additional audit-sensitive fields, also implement
`IIdentityUserAuditSanitizer<TUserDto>` on the user mapping customizer. The built-in
audit sanitizer always redacts `PasswordHash`, `SecurityStamp`, and
`ConcurrencyStamp` by property name.

### 3. Full mapper override

If you need full control, replace the default `IIdentityDataMapper<...>` registration in DI with your own implementation after calling `AddAdminAspNetIdentityServices`.
Custom mapper implementations do not need to implement audit sanitization for
backward compatibility, but they can implement
`IIdentityAuditDataMapper<TUserDto, TUsersDto>` when they need custom audit
redaction. Without it, audit logging falls back to the built-in redaction for
`PasswordHash`, `SecurityStamp`, and `ConcurrencyStamp`.

---

## 📚 Solution Overview

The solution contains **unit and integration tests** for all major components.

### STS

`Toralux.Open.IdentityServer.STS.Identity` – IdentityServer with ASP.NET Core Identity

### Admin API

`Toralux.Open.IdentityServer.Admin.Api` – REST API with Swagger

### Admin UI

- `Toralux.Open.IdentityServer.Admin` – .NET host
- `Toralux.Open.IdentityServer.Admin.UI` – UI services
- `Toralux.Open.IdentityServer.Admin.UI.Spa` – Precompiled React assets
- `Toralux.Open.IdentityServer.Admin.UI.Client` – React source code

### Business Logic

- `Toralux.Open.IdentityServer.Admin.BusinessLogic` – IdentityServer DTOs, services, repositories
- `Toralux.Open.IdentityServer.Admin.BusinessLogic.Identity` – Identity DTOs, services, repositories
- `Toralux.Open.IdentityServer.Admin.BusinessLogic.Shared` – Shared logic

### Entity Framework

- `Toralux.Open.IdentityServer.Admin.EntityFramework` – Core EF entities
- `Toralux.Open.IdentityServer.Admin.EntityFramework.Configuration` – Entity configurations
- `Toralux.Open.IdentityServer.Admin.EntityFramework.Extensions` – EF extensions
- `Toralux.Open.IdentityServer.Admin.EntityFramework.Identity` – Identity repositories
- `Toralux.Open.IdentityServer.Admin.EntityFramework.Shared` – DbContexts
- `Toralux.Open.IdentityServer.Admin.EntityFramework.SqlServer` – SQL Server migrations
- `Toralux.Open.IdentityServer.Admin.EntityFramework.PostgreSQL` – PostgreSQL migrations

### Shared

- `Toralux.Open.IdentityServer.Shared` – Shared DTOs
- `Toralux.Open.IdentityServer.Shared.Configuration` – Shared configuration

### Tests

- `Toralux.Open.IdentityServer.Admin.UnitTests` – Unit tests
- `Toralux.Open.IdentityServer.Admin.Api.IntegrationTests` – API integration tests
- `Toralux.Open.IdentityServer.STS.IntegrationTests` – STS integration tests
- `Toralux.Open.IdentityServer.Admin.UI.Client.IntegrationTests` – Playwright UI integration tests (OIDC login flow + Admin UI assertions)

### UI Integration Tests (Playwright)

The UI E2E test project is located in:

- `tests/Toralux.Open.IdentityServer.Admin.UI.Client.IntegrationTests`

To run it:

```sh
cd tests/Toralux.Open.IdentityServer.Admin.UI.Client.IntegrationTests
npm install
npx playwright install chromium
npm test
```

Default expected runtime services:

- STS: `https://localhost:44310`
- Admin API: `https://localhost:44302`
- Admin UI host:
  - Kestrel-hosted app: `https://localhost:7127`
  - Vite dev server / default `E2E_ADMIN_URL` for Playwright: `https://localhost:50445`

> **Important:** The seeded OIDC client redirect URIs and CORS origins in
> `src/Toralux.Open.IdentityServer.Admin.Api/identityserverdata.json` use
> `https://localhost:50445` by default. If you run the Admin UI on
> `https://localhost:7127` instead, update the client configuration (or the
> Playwright `E2E_ADMIN_URL`) so redirects and CORS validation continue to
> work.

The tests load credentials and expected client data from seed files:

- `src/Toralux.Open.IdentityServer.Admin.Api/identitydata.json`
- `src/Toralux.Open.IdentityServer.Admin.Api/identityserverdata.json`

---

## 🚦 Roadmap & Changelog

For detailed release history and upcoming features, see [CHANGELOG.md](CHANGELOG.md).

**Fork roadmap:**

- Playwright E2E spec-sync (specs drifted from the SPA during the retarget)
- Single-glyph package icon variant for better 32px legibility
- Track upstream [skoruba releases](https://github.com/skoruba/Duende.IdentityServer.Admin/releases) — absorbed via the documented replay workflow in [CONTRIBUTING.md](CONTRIBUTING.md)
- Track [Open.IdentityServer releases](https://github.com/RockSolidKnowledge/Open.IdentityServer/releases) (server-side sessions and PAR are on their roadmap)

<<<<<<< HEAD
- Add support for importing/exporting IdentityServer data in JSON format ([20](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/20))
- Sorting in the lists of the Admin UI ([#331](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/331))

### 4.0.0

- DTO refactoring
- Removal of FluentAssertions
- Additional translations for the Admin UI

### 5.0.0

- Claims management UI ([#22](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/22))
- Identity management improvements – added options for loading a custom Identity schema

### 6.0.0

- Minimal API rewrite (Vertical Slice Architecture)
=======
For the upstream project's own roadmap (3.x–6.x plans: DTO refactoring, claims management UI, Minimal API rewrite), see their [README](https://github.com/skoruba/Duende.IdentityServer.Admin#-roadmap--changelog).
>>>>>>> 0845a994 (docs: truthful license section, full attribution chain (skoruba, RSK, IS4 creators), fork contact/support, fork roadmap; add new logo + package icon)

---

## Releasing

Publishing is fully tag-driven via the [`publish`](.github/workflows/publish.yml) workflow:

- **Prerelease (beta):** push a tag like `v0.2.0-beta.1` — packages publish as prerelease versions (`0.2.0-beta.1`), visible on NuGet only with `--prerelease`.
- **Stable:** push `v0.2.0` — same pipeline, standard visibility.
- The tag is the single source of truth for the version — no manual version bumps.
- Convention: beta tags for upstream-sync releases and anything not yet proven in the wild; stable tags after a beta has cooked (or for trivially safe fixes).

Auth is **keyless** via nuget.org [trusted publishing](https://learn.microsoft.com/en-us/nuget/nuget-org/trusted-publishing): the workflow exchanges a GitHub OIDC token for a 1-hour API key — no `NUGET_API_KEY` secret to store or rotate. Requires a one-time policy on nuget.org (username → Trusted Publishing → this repo + `publish.yml`).

## 📜 License

This repository is licensed under [Apache License 2.0](LICENSE).

**Open.IdentityServer** — the framework this admin UI targets — is likewise licensed under Apache 2.0. There is no commercial license, no RPL, and no production licensing requirement for either project.

This project includes code with deep lineage, originally derived from [DuendeSoftware/IdentityServer.Quickstart.UI](https://github.com/DuendeSoftware/IdentityServer.Quickstart.UI) (Apache 2.0) via the upstream admin project.

---

## 🙏 Acknowledgements

This project is a community fork and would not exist without:

- **[Jan Škoruba](https://github.com/skoruba)** — author of [skoruba/Duende.IdentityServer.Admin](https://github.com/skoruba/Duende.IdentityServer.Admin) (v3.0.0), the direct upstream of this fork: its architecture, the React 18 + .NET 10 admin UI, and the vast majority of the code
- **[Rock Solid Knowledge](https://github.com/RockSolidKnowledge)** — maintainers of [Open.IdentityServer](https://github.com/RockSolidKnowledge/Open.IdentityServer), the free Apache-2.0 continuation of the IdentityServer4 framework this fork targets
- **[Dominick Baier](https://github.com/leastprivilege)** and **[Brock Allen](https://github.com/brockallen)** — creators of IdentityServer4 and Duende IdentityServer, the foundation beneath all of it
- [Tomáš Hübelbauer](https://github.com/TomasHubelbauer) — initial code review (upstream)
- All [upstream contributors](https://github.com/skoruba/Duende.IdentityServer.Admin/graphs/contributors) 👍

---

## 📧 Contact & Support

**Maintainer:** Tor Anders Johansen ([@toralux](https://github.com/toralux))

Feedback is welcome — please [open an issue](https://github.com/toralux/Open.IdentityServer.Admin/issues) on this repository.

### Supporting the upstream

The original admin project is maintained by [Jan Škoruba](https://github.com/skoruba). If this fork saved you time, consider supporting him directly:

- **GitHub Sponsors:** https://github.com/sponsors/skoruba
- **PayPal:** https://www.paypal.me/skoruba
- **Patreon:** https://www.patreon.com/skoruba
