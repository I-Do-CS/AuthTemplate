# AuthTemplate

**A reusable authentication and account-management foundation for ASP.NET Core APIs.**

`C#` · `.NET 10` · `ASP.NET Core` · `JWT` · `EF Core` · `PostgreSQL`

AuthTemplate brings common authentication, authorization, profile-management and administrative operations into a configurable minimal API starter. It is an independently developed project intended to reduce repetitive infrastructure work when starting a backend application.

## What it provides

| Area | Capabilities |
| --- | --- |
| Authentication | Registration, login, refresh and logout |
| Profile management | Profile retrieval and updates, email/password changes, deactivation, reactivation and soft deletion |
| Administration | User and role queries, promotion/demotion, refresh-token revocation, password reset and deletion management |
| API infrastructure | FluentValidation, centralized exception handling, configurable CORS, OpenAPI and Scalar |
| Developer experience | Serilog structured logging, centralized package versions, strict compiler/analyzer settings |

## Design

```mermaid
flowchart TD
    Client[API client] --> Pipeline[ASP.NET Core pipeline]
    Pipeline --> Endpoints[Minimal API endpoints]
    Endpoints --> Services[Application services]
    Services --> Persistence[Identity and EF Core persistence]
    Persistence --> Database[(PostgreSQL)]
```

The endpoint groups separate authentication, profile and administration concerns. Startup wires validation, logging, persistence, authentication and authorization before mapping endpoints.

- [Application composition](AuthTemplate/Program.cs)
- [API endpoint definitions](AuthTemplate/Endpoints/)
- [Build policy](Directory.Build.props) and [dependency management](Directory.Packages.props)

## Getting started

Requirements: .NET 10 SDK, PostgreSQL and a development HTTPS certificate if needed.

```bash
git clone https://github.com/I-Do-CS/AuthTemplate.git
cd AuthTemplate
dotnet restore AuthTemplate.slnx
dotnet build AuthTemplate.slnx
```

Review [appsettings.json](AuthTemplate/appsettings.json) for the configuration schema. Use environment variables or .NET user secrets to supply local values for `ConnectionStrings:Default`, `JwtOptions`, `CorsOptions` and `InitialAdminOptions`.

```bash
dotnet run --project AuthTemplate/AuthTemplate.csproj
```

In Development, startup applies database migrations and exposes OpenAPI and Scalar. Use the API reference to inspect the routes and payloads. Review configuration and security requirements before deploying this starter.

## Author and license

Independent project by [Ali Ghelichkhani](https://github.com/I-Do-CS). See [LICENSE.txt](LICENSE.txt) for the included MIT license text.
