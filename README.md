# AuthTemplate

A .NET 10 starter for ASP.NET Core APIs that need accounts, sign-in and role-based access. The starter uses ASP.NET Core Identity and PostgreSQL, with separate endpoint groups for authentication, profiles and administration.

| Area | Start here |
| --- | --- |
| Sign-in | The [authentication endpoints](AuthTemplate/Endpoints/AuthenticationEndpoints.cs) handle registration, login, refresh and logout under `/api/auth`. Login sets the access and refresh tokens in secure HTTP-only cookies. |
| Accounts | The [profile endpoints](AuthTemplate/Endpoints/ProfileManagementEndpoints.cs) handle profile and credential changes, deactivation and reactivation. |
| Admin | The [administrator endpoints](AuthTemplate/Endpoints/AdministratorEndpoints.cs) handle user lookup, role changes and token revocation. |

## Run locally

Use the .NET 10 SDK and a local PostgreSQL database. From the repository root:

```bash
dotnet dev-certs https --trust
```

Use [appsettings.json](AuthTemplate/appsettings.json) as the configuration reference. Supply local values as environment variables in the shell that starts the API.

| Environment variable | Value |
| --- | --- |
| `ConnectionStrings__Default` | Connection string for your local PostgreSQL database |
| `JwtOptions__Secret` | A signing key for local development |
| `JwtOptions__Issuer` and `JwtOptions__Audience` | The issuer and audience for your app |
| `InitialAdminOptions__AddInitialAdmin` | `false` for a sign-in demo, or `true` with your own `InitialAdminOptions__Email` and `InitialAdminOptions__Password` |

```bash
dotnet run --project AuthTemplate/AuthTemplate.csproj --launch-profile https
```

The Development profile applies database migrations on startup. Open [Scalar](https://localhost:5001/scalar/v1) to try registration and login, then call `GET /api/profile` in the same browser session.

## Use it as a template

From the repository root, install the local [template](.template.config/template.json) and scaffold a sibling project.

```bash
dotnet new install .
dotnet new auth-api -n MyApi -o ../MyApi
```

[Program.cs](AuthTemplate/Program.cs) ties together the endpoint groups, FluentValidation, exception handling and Serilog. See [LICENSE.txt](LICENSE.txt) for the included license.
