# StangaNetLib.Tenancy

[![.NET CI](https://github.com/StangaNet/StangaNetLib.Tenancy/actions/workflows/main.yml/badge.svg)](https://github.com/StangaNet/StangaNetLib.Tenancy/actions/workflows/main.yml)
![NuGet](https://img.shields.io/badge/nuget-2.0.0-blue)
![.NET](https://img.shields.io/badge/.NET-10.0%20%7C%2011.0-512BD4)

ASP.NET Core multi-tenancy: resolve the current tenant from HTTP header, host, path, query string, or claims; populate scoped context and ambient accessor; optional memory-cache store decorator. Uses `Result` / `Guard` from [`StangaNetLib.Core`](https://github.com/StangaNet/StangaNetLib.Core).

## Installation

The package is hosted on **GitHub Packages** (pulls Core from the same feed).

```xml
<!-- NuGet.config — source key must match your packageSourceCredentials -->
<configuration>
  <packageSources>
    <add key="StangaNet" value="https://nuget.pkg.github.com/StangaNet/index.json" />
  </packageSources>
</configuration>
```

```xml
<!-- .csproj -->
<PackageReference Include="StangaNetLib.Tenancy" Version="2.0.0" />
```

## Supported frameworks

| Package version | Target frameworks | Status |
|---|---|---|
| 2.x | `net10.0`, `net11.0` | Active |
| 1.x (last: 1.0.2) | `net8.0`, `net9.0`, `net10.0` | Deprecated — no further updates, including security fixes |

.NET 8 and .NET 9 reached end of support on November 10, 2026. Projects that still target them can keep using `StangaNetLib.Tenancy` 1.0.2; every new release targets .NET 10 and .NET 11 only.

See [CHANGELOG.md](./CHANGELOG.md) for release history.

## How it's built

The 1.x line of this library was written by hand. From 2.0.0, it is developed together with several AI models (cloud-hosted and locally-run), and every change is reviewed by the maintainer before a release.

The 2.x line is an experimental environment: Semantic Versioning is respected, but the library is not guaranteed for critical production use. See [AI in StangaNet development](https://github.com/StangaNet/.github/blob/main/AI.md).

## Quick Start

```csharp
builder.Services.AddStangaNetLibTenancy(builder.Configuration);
builder.Services.AddScoped<ITenantStore, MyEfCoreTenantStore>();
// or: builder.Services.AddStangaNetLibTenancyCache<MyEfCoreTenantStore>();

app.UseAuthentication(); // before tenancy if Claim resolver is used
app.UseStangaNetLibTenancy();
```

Optional `appsettings.json`:

```json
{
  "TenancySettings": {
    "ResolverOrder": ["Header"],
    "HeaderName": "X-Tenant-Id",
    "RequireTenant": false
  }
}
```

## Core Components

| Namespace | Components | Purpose |
|---|---|---|
| `StangaNetLib.Tenancy.Abstractions` | `ITenantContext`, `ITenantStore`, `ITenantResolver`, `ITenantAccessor` | Contracts |
| `StangaNetLib.Tenancy.Middleware` | `TenantResolutionMiddleware` | Pipeline |
| `StangaNetLib.Tenancy.Settings` | `TenancySettings` | Configuration |
| `StangaNetLib.Tenancy.Extensions` | `AddStangaNetLibTenancy`, `UseStangaNetLibTenancy` | DI / pipeline |

## Project Structure

```
StangaNetLib.Tenancy/
├── assets/
│   └── package-icon.png
├── build/
│   └── StangaNetLib.Tenancy.props
├── src/
│   └── StangaNetLib.Tenancy/
└── tests/
    └── StangaNetLib.Tenancy.Tests/
```

## License

Apache-2.0 — see [LICENSE](./LICENSE).
