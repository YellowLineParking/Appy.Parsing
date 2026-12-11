# net10.0 Only

- **Status:** Complete
- **Branch:** `chore/net10-only`

## Summary

Ship Appy.Parsing for `net10.0` only and release it as 3.0.0. The library and tests drop `net8.0`;
CI stops installing the .NET 8 runtime. No public API or behaviour change. Projects on `net8.0` stay
on [2.0.0](https://www.nuget.org/packages/Appy.Parsing/2.0.0), the last version that targets it.

## Decisions

| Decision | Context | Alternatives Considered |
|----------|---------|------------------------|
| Library and tests `net10.0` only | One supported LTS target keeps the build and CI simple. | Keep `net8.0`: its support ended in November 2026. |
| Release 3.0.0 | Dropping a TFM breaks `net8.0` users: a SemVer major. MinVer minimum major.minor goes to `3.0`, so the preview on merge reads `3.0.0-preview.0.N`. | 2.1.0: undersells the break. |
| Package validation stays on baseline 2.0.0, PKV006 suppressed for `net8.0` only | 2.0.0 ships `lib/net10.0`, so ApiCompat still compares the net10.0 API against it. | Drop the baseline: a public API removal could ship silently. |
| CI installs the SDK from `global.json` only | 8.0.x only served the net8.0 test run. | None. |
| Breaking change noted in the README only (decided 2026-12-11) | The README states the supported frameworks; the release notes go on the GitHub release. | Add a CHANGELOG: new convention for one entry. |
| A maintainer tags `3.0.0` after merge (decided 2026-12-11) | Publishing runs from the tag; the PR lists it as a post-merge step. | Tag from the branch: would release unreviewed code. |

## Tasks

Each task is one commit. The `!` marks the breaking change.

- [x] 1. `feat!: target net10.0 only`: `src/Appy.Parsing/Appy.Parsing.csproj` and
  `src/Appy.Parsing.Tests/Appy.Parsing.Tests.csproj` `<TargetFrameworks>net10.0;net8.0</TargetFrameworks>`
  to `<TargetFramework>net10.0</TargetFramework>`; `PackageTags` drops `NET8`; MinVer minimum `3.0` in
  `src/Directory.Build.targets` and `build.cake`; add `src/Appy.Parsing/CompatibilitySuppressions.xml`
  with only PKV006 for `net8.0`; footer `BREAKING CHANGE: net8.0 is no longer supported; stay on 2.0.0`.
  Generate the file with `dotnet pack -p:ApiCompatGenerateSuppressionFile=true` and check it holds nothing else.
  Test: pack fails with PKV006 for `net8.0` before the suppression file (red), passes with it (green);
  the API guard still bites: a temporarily removed public member fails pack with CP0002 (not committed);
  `dotnet build -c Release -warnaserror` 0 warnings; 14 tests pass on net10.0; the `.nupkg` holds
  `lib/net10.0` only and is named `3.0.0-preview.0.N`.
- [x] 2. `ci: install the .NET 10 SDK only`: remove `dotnet-version: 8.0.x` from the three
  `setup-dotnet` steps (`ci.yaml` x2, `publish.yaml`) and drop "+ .NET 8 for tests" from their names.
  Test: no `8.0` left in `.github/`; PR checks green on Linux, Windows and macOS.
- [x] 3. `docs: document net10.0 only`: README "Supported frameworks" (net10.0 only; net8.0 stays on
  2.0.0, .NET Framework/net6.0 on 1.1.0); AGENTS.md structure table TFMs and MinVer minimum `3.0`;
  this plan's status. The README badge moves to 3.0.0 after the release, as a `docs(readme)` commit.

## Verification

- [ ] `dotnet build src/Appy.Parsing.slnx -c Release -warnaserror`: 0 warnings, 0 errors.
- [ ] `dotnet test src/Appy.Parsing.Tests/Appy.Parsing.Tests.csproj`: 14 passed on net10.0 (baseline: 14 on net10.0, 14 on net8.0).
- [ ] `dotnet cake` is green; the `.nupkg` holds `lib/net10.0` only.
- [ ] The suppression file lists only PKV006 for `net8.0`.
- [ ] No `net8.0`/`8.0.x` left outside the suppression file and the docs that explain the change.
- [ ] No `.cs` change under `src/Appy.Parsing/`.
- [ ] Nothing is published or tagged from a local machine.
- [ ] Done when: merged, a maintainer tags `3.0.0`, publish is green, nuget.org lists 3.0.0 for
  net10.0. After the release, move the baseline to 3.0.0 and delete the suppression file.
- [x] Release follow-up: README badge reads the latest version from nuget.org, baseline 3.0.0, suppression file deleted.

## Key Files

```
src/Appy.Parsing/Appy.Parsing.csproj              # TFM
src/Appy.Parsing/CompatibilitySuppressions.xml    # (new) PKV006 for net8.0
src/Appy.Parsing.Tests/Appy.Parsing.Tests.csproj  # TFM
src/Directory.Build.props                         # PackageTags
src/Directory.Build.targets, build.cake           # MinVer minimum 3.0
.github/workflows/ci.yaml, publish.yaml           # SDK setup
README.md, AGENTS.md                              # supported frameworks
```
