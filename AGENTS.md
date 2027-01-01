# Arma3TacMap (GameTacMap) — Agent Instructions

## Quick Commands
- Build: `dotnet build Arma3TacMap.sln --no-incremental`
- Test: `dotnet test Arma3TacMap.sln --no-build`

## Solution Layout
| Project | Role |
| :--- | :--- |
| `Arma3TacMapLibrary` | Shared tactical map library (published as NuGet `Arma3TacMapLibrary` on NuGet.org) |
| `Arma3TacMapLibraryTest` | MSTest unit tests for `Arma3TacMapLibrary` |
| `Arma3TacMapWebApp` | ASP.NET Core web application (tactical map editor & screenshot service) |

Currently targets `net8.0` (scheduled for `.NET 10` LTS migration).

## Key Constraints
- **Iframe embedding:** Do **not** introduce global `X-Frame-Options: DENY`/`SAMEORIGIN` or restrictive CSP `frame-ancestors`. Preserve `SameSite=None; Secure` for cross-site iframe auth cookies.
- **Data Protection:** Standardize on configurable `DataProtection:KeysDirectory` (with `UnixKeysDirectory` fallback) and `.SetApplicationName(...)`.
- **Browser Screenshots:** `PuppeteerSharp 20.0.5` is scheduled to be replaced by `Microsoft.Playwright` with origin allowlisting (`AllowedOrigins`), concurrency gating, and isolated `IBrowserContext` per screenshot.
- **NuGet Consumers:** Keep `Arma3TacMapLibrary` compatible with downstream consumers (such as `cTabWebApp`) without requiring `SixLaborsLicenseKey`.
- **Secrets:** Never commit API keys or secrets into `appsettings.json`.
- **CI Versioning:** Use plain `v*` git-tag versioning in GitHub Actions (no `nbgv` / `version.json`).
