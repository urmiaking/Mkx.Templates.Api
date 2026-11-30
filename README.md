# Mkx.Templates.Api

A backend-only ASP.NET Core 11 solution template with SQL Server, EF Core and ASP.NET Core Identity. The generated solution uses the Domain, Infrastructure, Shared, Application and Server layers from the Blazor template.

The source package is version `0.9.0` and requires .NET SDK 11.0.100 or a later .NET 11 feature band. Published versions are listed on [NuGet.org](https://www.nuget.org/packages/Mkx.Templates.Api).

## Create and run a project

From this repository, pack and install the .NET 11 template:

```powershell
dotnet pack Mkx.Templates.Api.csproj -c Release
dotnet new install ./bin/Release/Mkx.Templates.Api.0.9.0.nupkg
dotnet new mkx-api -n MyProduct -o MyProduct
cd MyProduct
dotnet tool restore
dotnet build MyProduct.slnx
```

For an editable local install, use `dotnet new install ./template-content`. Configure a dedicated SQL Server database and an independent random JWT signing key of at least 32 UTF-8 bytes. For local development, store both through user-secrets:

```powershell
$server = 'src/Server/MyProduct.Server'
dotnet user-secrets init --project $server
dotnet user-secrets set 'Jwt:SigningKey' '<random-signing-key>' --project $server
dotnet user-secrets set 'ConnectionStrings:DefaultConnection' '<local-SQL-Server-connection>' --project $server
dotnet ef database update --project src/Core/MyProduct.Infrastructure --startup-project $server
dotnet test --project Tests/MyProduct.Tests/MyProduct.Tests.csproj
dotnet run --project $server
```

If you need a first administrator, set the `BootstrapAdmin` values before starting the host, then disable bootstrap and remove its password after the account is created. The generated [operations guide](template-content/docs/ai/OPERATIONS.md) covers settings and migration defaults.

In Development, open `/swagger` at the URL printed by the host. Use `/health/live` for process liveness and `/health/ready` for database connectivity.

## Authentication and clients

- Local Identity uses confirmed accounts, username/password login, short-lived access JWTs and rotating refresh tokens. TOTP MFA and one-time recovery codes are supported. [Authenticator MFA](template-content/docs/ai/AUTHENTICATOR_MFA.md)
- Username registration, email confirmation and password recovery are opt-in and require a persistent Data Protection key ring and STARTTLS SMTP. Native Identity passkeys are also opt-in and require a trusted origin and relying-party ID. MFA-enabled accounts still need their second factor after a passkey assertion. [Account lifecycle](template-content/docs/ai/ACCOUNT_LIFECYCLE.md) · [Passkeys](template-content/docs/ai/PASSKEYS.md)
- The API validates optional external JWTs or opaque access tokens and supports explicit external account linking. Native clients obtain external credentials from their identity provider using authorization code with PKCE. [External OIDC](template-content/docs/ai/EXTERNAL_OIDC.md) · [Opaque introspection](template-content/docs/ai/OPAQUE_INTROSPECTION.md) · [Account linking](template-content/docs/ai/ACCOUNT_LINKING.md) · [Local BirSign runbook](docs/LOCAL_BIRSIGN_INTEGRATION.md)
- Administrators can provision expiring, scoped API keys for service integrations. Admin routes require a local JWT with the `Administrator` role. [API keys](template-content/docs/ai/API_KEYS.md)
- The solution includes local-path TypeScript and Dart SDKs, plus React Native/Expo and Flutter examples. Generate the clients from the live Development Swagger snapshot. [OpenAPI](template-content/docs/ai/OPENAPI.md) · [SDK generation](template-content/docs/ai/SDK_GENERATION.md)

## Verify and package

From `template-content`, build `Mkx.Templates.slnx`, run `dotnet test --project Tests/Mkx.Templates.Tests/Mkx.Templates.Tests.csproj`, then run the OpenAPI and SDK checks in the [SDK guide](template-content/docs/ai/SDK_GENERATION.md). To verify packaging, install the `.nupkg` into an isolated template hive and repeat the checks in the generated solution. The optional `scripts/smoke-sql.ps1` script runs against a disposable local SQL Server database after running `dotnet tool restore` and building Debug from `template-content`.

See the [architecture](docs/ARCHITECTURE.md), [roadmap](docs/ROADMAP.md) and [phase log](docs/PHASE_LOG.md) for integration coverage and remaining provider/device acceptance checks.

## NuGet.org publishing

The manual `deploy.yaml` workflow downloads the requested package from an existing GitHub Release and verifies its identity before publishing. NuGet Trusted Publishing uses GitHub OIDC for repository `urmiaking/Mkx.Templates.Api`, workflow `deploy.yaml`, environment `production` and owner `mskhodadadi`. [Publishing workflow](.github/workflows/deploy.yaml)
