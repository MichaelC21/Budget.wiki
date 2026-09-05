## Stack

> **Decided — 2026-08-31**
>
> **Full ASP.NET Core MVC app on .NET 10.** C# server, Razor views, TypeScript built with npm, Bootstrap for UI, **Microsoft SQL Server** for storage. One deployable web app plus a real database server — the standard Microsoft-shop stack, end to end.

| Layer | Pick | Why |
| --- | --- | --- |
| Framework | **ASP.NET Core MVC (.NET 10)** | Server-rendered Razor views + controllers. One deployable, no API/SPA split to maintain |
| Server language | **C#** | Don't split the stack |
| Client | **TypeScript**, bundled via **npm** (esbuild or Vite) into `wwwroot/js` | Typed client code without an SPA framework. Progressive enhancement over Razor |
| UI | **Bootstrap 5** | Fast, responsive, boring — correct choice for a data app |
| DB | **SQL Server** (Developer/Express locally, Azure SQL in prod) + EF Core | Real aggregates, real concurrency, `AT TIME ZONE`, indexed views. The Microsoft-stack default |
| Migrations | EF Core migrations (`dotnet ef`) | Built in |
| Auth | ASP.NET Core Identity | Cookie auth, built in, single-user or multi-tenant |
| Queue | Job rows in SQL Server + `BackgroundService` worker, claimed with `UPDATE ... WITH (ROWLOCK, READPAST) OUTPUT` | Durable and safely concurrent without adding Redis |
| Storage | Local filesystem behind an `IReceiptImageStore` interface | Never store images in the DB; the interface keeps S3 a one-class swap |
| AI | Official **`Anthropic`** NuGet package — Claude vision + structured outputs | See below |
| Tests | xUnit + `WebApplicationFactory`, LocalDB or a `mcr.microsoft.com/mssql/server` container per test run | Test against the same engine as prod — SQLite-in-tests would hide provider differences |
| Deploy | App on a VM (Kestrel behind Nginx, reuses [Nginx](Dev%20Ops%20Course/Nginx.md)) or Azure App Service; DB as Azure SQL or SQL Express on the same box | Two moving parts now — the DB is no longer part of the app deploy |
