# Development Setup — clone to running app

Setup guide for [Programming/Projects/Budget Web App](https://github.com/MichaelC21/Budget). Stack decisions live in [Programming/Projects/Budget Web App#Stack](https://github.com/MichaelC21/Budget/wiki/Stack); this note is only "how do I get it running."

> **A fresh clone reaches a working app in one command after prerequisites.** If a new contributor — or you, on a new laptop, in six months — needs tribal knowledge to get past step 3, this document has a bug. Fix the document, or better, fix the repo so the step disappears.

---

## Prerequisites

Install once per machine. Verify each before moving on — a wrong major version fails much later and much more confusingly.

| Tool         | Version                           | Verify                     | Notes                                      |
| ------------ | --------------------------------- | -------------------------- | ------------------------------------------ |
| .NET SDK     | **10.x**                          | `dotnet --version`         | Must be the SDK, not just the runtime      |
| Node.js      | **LTS (22.x+)**                   | `node -v` / `npm -v`       | Only used to build client assets           |
| SQL Server   | 2022+ or LocalDB                  | see below                  | Two options, pick one                      |
| `dotnet-ef`  | matches the EF Core major version | `dotnet ef --version`      | `dotnet tool install --global dotnet-ef`   |
| Git          | any recent                        | `git --version`            |                                            |
| HTTPS dev cert | n/a                             | `dotnet dev-certs https --check --trust` | `dotnet dev-certs https --trust` |

### The HTTPS development certificate

The app listens on `https://localhost:7xxx`. Without a trusted development certificate the browser refuses the connection and `HttpClient` calls between the app and itself fail with a TLS error — the single most common fresh-machine blocker.

```bash
dotnet dev-certs https --trust
```

Windows and macOS prompt once and install into the OS trust store. **Linux has no cross-distro trust store**, so `--trust` is a no-op on most distros: trust the exported certificate manually for your browser, or develop over HTTP by removing the HTTPS profile from `launchSettings.json`.

### SQL Server — pick one

**Option A: LocalDB (Windows, simplest).** Ships with the SQL Server Express installer and with the Visual Studio "Data storage and processing" workload. Zero configuration, starts on demand, nothing running when you aren't using it.

```powershell
sqllocaldb info                 # lists instances; MSSQLLocalDB should exist
sqllocaldb start MSSQLLocalDB
```

Connection string:

```
Server=(localdb)\MSSQLLocalDB;Database=BudgetApp;Trusted_Connection=True;TrustServerCertificate=True
```

**Option B: Docker (macOS/Linux, closer to prod).**

```bash
docker run -d --name budgetapp-sql \
  -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=<strong-password>" \
  -p 1433:1433 \
  mcr.microsoft.com/mssql/server:2022-latest
```

Connection string:

```
Server=localhost,1433;Database=BudgetApp;User Id=sa;Password=<strong-password>;TrustServerCertificate=True
```

> [!warning] Apple Silicon needs Rosetta
> Microsoft publishes **no arm64 image** for SQL Server. On an M-series Mac the container above only runs under emulation: Docker Desktop → Settings → General → *Use Rosetta for x86/amd64 emulation*, then recreate the container. Without it the container starts and immediately exits. Expect it to be noticeably slower than LocalDB on Windows — tolerable for development, painful if you run the full integration suite in a loop. Azure SQL Edge is **not** a substitute; it lacks features this project depends on.

> [!warning] `TrustServerCertificate=True` is a *local development* setting
> It disables TLS certificate validation. It belongs in user-secrets, never in `appsettings.json`, and never in the production connection string. Azure SQL presents a real certificate — production uses `Encrypt=True` with no trust override.

---

## Repository layout

```
BudgetApp.sln
├── src/
│   ├── BudgetApp.Web/              # ASP.NET Core MVC — controllers, Razor views, wwwroot
│   │   ├── ClientApp/              # TypeScript source (compiled into wwwroot/js)
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   └── BudgetApp.Web.csproj
│   ├── BudgetApp.Core/             # Domain: entities, validation, period/timezone math
│   └── BudgetApp.Infrastructure/   # EF Core DbContext, migrations, IReceiptImageStore, Anthropic client
├── tests/
│   ├── BudgetApp.UnitTests/        # Date math, arithmetic validation — no DB
│   └── BudgetApp.IntegrationTests/ # WebApplicationFactory + real SQL Server
├── scripts/
│   ├── setup.sh                    # one-command bootstrap (macOS/Linux)
│   └── setup.ps1                   # one-command bootstrap (Windows)
├── eval/                           # v4: labeled receipts + harness (not needed to run the app)
└── README.md
```

Rationale: `Core` takes no EF Core dependency, so the money and timezone logic — the parts that must be right — is unit-testable with no database in the loop.

---

## First run

```powershell
git clone <repo-url>
cd BudgetApp
.\scripts\setup.ps1          # Windows, LocalDB
```

```bash
git clone <repo-url>
cd BudgetApp
./scripts/setup.sh           # macOS/Linux, Docker
```

That is the whole thing. The script restores both dependency trees, trusts the dev certificate, starts the database, writes the connection string to user-secrets, applies migrations, and runs the app. Pass `--no-run` to stop after setup.

The app comes up on `https://localhost:7xxx` — the exact port is in `launchSettings.json`. Seed data creates a demo user in Development; its credentials are written to the console on first run.

<details>
<summary>What the script does, if you'd rather run it by hand</summary>

```bash
# 1. Restore .NET dependencies (npm is handled by the build — see below)
dotnet restore

# 2. Point at a database (LocalDB shown; use the Docker string if you chose B)
dotnet user-secrets --project src/BudgetApp.Web set "ConnectionStrings:Default" "Server=(localdb)\MSSQLLocalDB;Database=BudgetApp;Trusted_Connection=True;TrustServerCertificate=True"

# 3. Create the schema
dotnet ef database update --project src/BudgetApp.Infrastructure --startup-project src/BudgetApp.Web

# 4. Run
dotnet run --project src/BudgetApp.Web
```

</details>

For iterative work, two watchers:

```bash
dotnet watch --project src/BudgetApp.Web run     # rebuilds C# and Razor on save
npm run watch --prefix src/BudgetApp.Web         # rebuilds TypeScript on save
```

The npm watcher is a convenience, not a requirement — the MSBuild target below already rebuilds client assets on every `dotnet build`. Running both just avoids a full C# rebuild when only TypeScript changed.

---

## Configuration & secrets

Nothing secret goes in `appsettings.json` — it is committed. Precedence at runtime: `appsettings.json` → `appsettings.Development.json` → **user-secrets** (dev) → **environment variables** (prod).

| Key | Dev source | Prod source |
| --- | --- | --- |
| `ConnectionStrings:Default` | user-secrets | env var / App Service connection strings |
| `Anthropic:ApiKey` | user-secrets | env var `ANTHROPIC_API_KEY` |
| `Storage:ReceiptPath` | `appsettings.Development.json`, pointing at a gitignored local folder | env var |

```bash
dotnet user-secrets --project src/BudgetApp.Web init
dotnet user-secrets --project src/BudgetApp.Web set "Anthropic:ApiKey" "sk-ant-..."
dotnet user-secrets --project src/BudgetApp.Web list
```

Secrets live outside the repo at `%APPDATA%\Microsoft\UserSecrets\<id>\secrets.json` (`~/.microsoft/usersecrets/<id>/secrets.json` on macOS/Linux). They survive `git clean` and cannot be committed by accident.

> [!tip] The app must start without an API key
> Only the parse worker needs Claude. Bind the key at startup, log a warning when it's missing, and let every v0–v2 feature run without it. Anyone should be able to clone the repo and click around without an Anthropic account.

---

## The npm build, wired into the .NET build

The biggest "works on my machine" risk in this stack is client assets that are stale or missing because someone ran `dotnet build` without `npm install`. Make MSBuild own it — and make it incremental, or every no-op build pays for a full TypeScript compile:

```xml
<!-- BudgetApp.Web.csproj -->
<ItemGroup>
  <ClientAppInput Include="ClientApp/**/*.ts;ClientApp/**/*.tsx;tsconfig.json" />
</ItemGroup>

<Target Name="NpmInstall"
        Inputs="package.json;package-lock.json" Outputs="node_modules/.install-stamp">
  <Exec Command="npm ci" />
  <Touch Files="node_modules/.install-stamp" AlwaysCreate="true" />
</Target>

<Target Name="NpmBuild" DependsOnTargets="NpmInstall" BeforeTargets="Build"
        Inputs="@(ClientAppInput);node_modules/.install-stamp"
        Outputs="wwwroot/js/.build-stamp">
  <Exec Command="npm run build" />
  <Touch Files="wwwroot/js/.build-stamp" AlwaysCreate="true" />
</Target>
```

- `npm ci`, not `npm install` — it respects the lockfile exactly and fails loudly on drift
- **Only `NpmBuild` hooks `BeforeTargets="Build"`.** `NpmInstall` runs because `NpmBuild` depends on it. Two independent entry points into the same ordering is how build graphs become unpredictable — one edge, one owner
- Both targets are incremental. Without `Inputs`/`Outputs` on `NpmBuild`, `dotnet watch` reruns the bundler on every C# save and the loop feels broken
- `wwwroot/js/*.js` and both stamp files are **build output — gitignore them.** Committed bundles guarantee merge conflicts and stale assets
- Nobody runs `npm install` by hand. If a setup step for it exists anywhere, the target above isn't doing its job
- CI runs the same `dotnet build` and therefore gets identical client assets with no extra workflow step

---

## Migrations

```bash
# Add a migration after changing entities
dotnet ef migrations add AddReceiptExtractions \
  --project src/BudgetApp.Infrastructure --startup-project src/BudgetApp.Web

# Apply it
dotnet ef database update \
  --project src/BudgetApp.Infrastructure --startup-project src/BudgetApp.Web

# Start over (dev only — destroys data)
dotnet ef database drop -f \
  --project src/BudgetApp.Infrastructure --startup-project src/BudgetApp.Web
```

Rules worth holding to from day one:

- **Read the generated migration before committing it.** EF occasionally decides to drop and recreate a column; catching that in review is far cheaper than catching it in prod.
- **Never edit an applied migration** — add a new one.
- **Migrations run at deploy, not at app startup.** `Database.Migrate()` in `Program.cs` is convenient and becomes a hazard the moment there is more than one instance. Acceptable in v0; replace it with a deploy step before there are real users. Note that `scripts/setup.*` calls `dotnet ef database update` explicitly, so this stays out of the app either way.
- `READ_COMMITTED_SNAPSHOT` (see [[Programming/Projects/Budget Web App#What SQL Server changes — read before writing code]]) is a database-level option, so set it in the **initial migration** — that way a fresh clone gets it for free:

```csharp
migrationBuilder.Sql(
    "ALTER DATABASE CURRENT SET READ_COMMITTED_SNAPSHOT ON WITH ROLLBACK IMMEDIATE;",
    suppressTransaction: true);
```

---

## Running the tests

```bash
dotnet test                            # everything
dotnet test tests/BudgetApp.UnitTests  # fast, no database
```

- **Unit tests** cover period boundaries, timezone conversion, and the arithmetic invariant. No I/O, milliseconds to run — these are the ones that must never be skipped.
- **Integration tests** use `WebApplicationFactory` against a real SQL Server: LocalDB locally, a service container in CI. Each test class gets its own database name and drops it on dispose.

> [!danger] Don't swap SQLite in for tests
> It's the standard .NET shortcut and it silently changes behaviour: different collation, different date handling, no `READPAST`. The job-claiming query — one of the hard parts of this project — **cannot be tested at all** on SQLite. Test on the engine you ship.

---

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `ERR_CONNECTION_REFUSED` or a certificate warning on first load | Development certificate missing or untrusted | `dotnet dev-certs https --trust`, then restart the browser. If it was already trusted and broke: `dotnet dev-certs https --clean` first |
| Container starts then exits immediately (Apple Silicon) | No arm64 SQL Server image; Rosetta emulation is off | Enable Rosetta in Docker Desktop settings, recreate the container |
| `A network-related or instance-specific error...` | LocalDB instance not started, or the container isn't running | `sqllocaldb start MSSQLLocalDB` / `docker start budgetapp-sql` |
| `The certificate chain was issued by an authority that is not trusted` | TLS validation against a local **SQL Server** (not the web app) | Add `TrustServerCertificate=True` to the connection string (dev only) |
| `dotnet ef` — command not found | Global tool missing, or PATH not refreshed | `dotnet tool install --global dotnet-ef`, then open a new terminal |
| `Unable to create a 'DbContext'` | Wrong `--startup-project`, or DI can't resolve the connection string | Pass both `--project` and `--startup-project`; confirm user-secrets are set on the **web** project |
| Site loads but JavaScript is missing or stale | Stamp file survived a manual `wwwroot/js` delete, so MSBuild thinks the bundle is current | Delete `wwwroot/js/.build-stamp` and rebuild; confirm the MSBuild targets above exist |
| `Login failed for user 'sa'` | Password didn't meet SQL Server complexity rules, so container init failed | `docker logs budgetapp-sql`; recreate with a stronger password |
| Migration hangs on `ALTER DATABASE` | Another connection holds the database | Close SSMS / Azure Data Studio; `WITH ROLLBACK IMMEDIATE` handles the rest |
| Port 1433 already in use | An existing SQL Server service is bound to it | Map the container to `-p 14330:1433` and update the connection string |

---

## Definition of done for this document

- [ ] A fresh clone on a clean machine reaches a running app following only these steps
- [ ] `scripts/setup.sh` and `scripts/setup.ps1` take a fresh clone to a running app in one command
- [ ] No step requires opening Visual Studio — CLI-complete, which is what makes CI possible
- [ ] `dotnet build` alone produces correct client assets, and a no-op build does no npm work
- [ ] The app starts without an Anthropic API key
- [ ] Every command is copy-pasteable, with no `<placeholders>` except secrets
- [ ] Condensed into the README's "Getting Started" section — [[Programming/Projects/Budget Web App#README Requirements]]

> [!tip] Verify it for real
> The only honest test is a clean machine or a fresh VM. Do it once at the end of v0, while the setup is still small enough to fix cheaply.
