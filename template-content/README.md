# Mkx API-only application

Use .NET SDK 11.0.100 or a later .NET 11 feature band and a dedicated SQL Server database. Run from the generated solution directory:

```powershell
dotnet tool restore
dotnet build Mkx.Templates.slnx
dotnet test --project Tests/Mkx.Templates.Tests/Mkx.Templates.Tests.csproj
```

Configure a unique JWT signing key and `ConnectionStrings:DefaultConnection` through environment variables or Development user-secrets. To use user-secrets, initialize them once with `dotnet user-secrets init --project src/Server/Mkx.Templates.Server`. Apply the included EF migrations before using database-backed endpoints.

```powershell
dotnet ef database update --project src/Core/Mkx.Templates.Infrastructure --startup-project src/Server/Mkx.Templates.Server
dotnet run --project src/Server/Mkx.Templates.Server
```

Open `/swagger` in Development and use `/health/live` and `/health/ready` for health probes. Configuration, optional sign-in methods and bootstrap steps are in [Operations](docs/ai/OPERATIONS.md). Start code changes at [AGENTS.md](AGENTS.md) and see [SDK generation](docs/ai/SDK_GENERATION.md) for the OpenAPI and client checks.
