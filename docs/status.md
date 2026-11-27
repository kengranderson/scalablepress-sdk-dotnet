# Project Status — scalablepress-sdk-dotnet

> Living status document for `kengranderson/scalablepress-sdk-dotnet`. Describe reality, not intentions. Part of the Mansa Musa commerce subsystem (BlackFacts); the commerce API in `blackfacts/commerce` uses this SDK for the Scalable Press integration.

### 2026-11-27T10:20:00Z — Claude Code (MUSA)

- **Repository:** GitHub `https://github.com/kengranderson/scalablepress-sdk-dotnet` (`origin`). Local folder on MUSA: `C:\Users\Ken\source\repos\scalablepress-sdk-dotnet`.
- **Branches:** `develop` is daily work (`8798ca7`, 2026-11-16, "commit allpackages Mon 11/16/2026"); `master` is the default branch and moves on release (`f78167b`, 2026-09-11). The fully merged `net6.0` branch was deleted 2026-11-27 (tip `dcc7f46`).
- **Projects:** `ScalablePressAPIClient/ScalablePressAPI.csproj` (net8.0, the SDK) and `APIClientTest/APIClientTest.csproj` (net8.0, SpecFlow tests).
- **Verified 2026-11-27:** `dotnet build` of `ScalablePressAPI.csproj` on MUSA succeeded, 0 warnings, 0 errors.
- **Not verified:** the SpecFlow tests in `APIClientTest`. They depend on products in the BlackFacts Catalog database, private NuGet packages and live Scalable Press credentials (see README).
- **Framework state:** `.blackfacts/CURRENT.md` was last updated 2026-09-10 and is older than this file.
- **Next:** none open for this repo. The commerce rollout (Worker install, production cutover) is tracked in `blackfacts/commerce` `docs/status.md`.
