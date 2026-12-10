# Contributing to Umbraco.Cms.Integrations

This repository holds the official Umbraco CMS integration packages. Each package
is independent: it has its own version, ships its own NuGet package, and is
released on its own schedule. There is no shared runtime library between them.

> **Which branch?** This guide describes the **v19 line** (`main-v19` / `v19/dev`).
> The v18 and v17 lines use the same setup under their own branch names; the legacy `main` branch
> (Umbraco 10-13) still uses the older manual process.

---

## Branches

| Branch | Purpose |
|---|---|
| `v19/dev` | Working branch. All changes land here first. |
| `main-v19` | Reflects the **last released** state. Never commit working changes here. |
| `v19/feature/*` | Feature branches, cut from and merged back to `v19/dev`. |
| `v19/release/*` | Cut from `v19/dev` per release; builds the publishable artifacts. |
| `v19/hotfix/*` | Cut from `main-v19` for an urgent fix on the released state. |

The flow is: work on a feature branch → PR into `v19/dev` → cut a release branch
from `v19/dev` → publish from there → merge the release branch back into both
`main-v19` and `v19/dev`.

---

## Getting set up

```bash
```bash
git clone https://github.com/umbraco/Umbraco.Cms.Integrations.git
cd Umbraco.Cms.Integrations
git checkout v19/dev
npm ci                                  # installs every package's client, once
npm run build                           # builds them into each package's wwwroot
dotnet build Umbraco.Cms.Integrations.slnx
```

Requires the **.NET 11 SDK** (`11.0.100`, pinned in `global.json`) and **Node 24.13+ / npm 11+**.

**The npm steps are not optional on a fresh clone.** `wwwroot` holds compiled client
assets and is *not* committed, so until you have run `npm run build` the packages have
no backoffice assets. `dotnet build` does not run npm for you; `dotnet pack` will fail
with a clear error rather than produce a package with nothing in it.

Every package's `Client/` folder is a workspace of the root `package.json`, so there is
a single `package-lock.json` for the whole repo. To rebuild just one:

```bash
npm run build --workspace algolia
```

Workspace names are `algolia`, `hubspot`, `shopify`, `dynamics`, `semrush`, `zapier`,
`activecampaign` and `googlesearchconsole`. `npm run watch` works the same way.

Use `examples/Umbraco.Cms.Integrations.Testsite.V19` to run the packages in a real
Umbraco instance.

---

## Tests

```bash
dotnet test Umbraco.Cms.Integrations.slnx
```

Test projects live under `tests/`, one per package that has them, named
`<PackageName>.Tests`. Coverage is currently partial — only `Crm.Hubspot` and `Search.Algolia` have tests.

They use **xunit + Moq**, matching `Umbraco.Automate` and `Umbraco.AI` (the versions
are pinned in the root `Directory.Packages.props` to the same values those repos
use). Note this repo previously used NUnit; the HubSpot tests were rewritten when
the controllers they covered were restructured.

Writing tests for the management API controllers:

- Controllers take `IHttpClientFactory`, so fake HTTP responses by mocking
  `HttpMessageHandler` and handing back an `HttpClient` — see
  `TestHelpers.HttpClientFactory`.
- Controllers returning `IActionResult` need the result unwrapped
  (`Assert.IsType<OkObjectResult>(result)`); those returning a DTO can be asserted
  directly.
- `ILogger.LogInformation`/`LogError` are extension methods and cannot be verified
  directly. Use `TestHelpers.VerifyLogged`, which targets the underlying `Log` call.
- Shared fixtures and settings builders live in `TestHelpers`. `HubspotSettings`
  has `UseUmbracoAuthorization = true` by default, which matters when testing
  configuration validity — use `NoAuthorizationSettings()` for the "nothing
  configured" case.

CI runs the tests in their own stage, and **`Pack` depends on it** — a failing test
blocks packing, so nothing can be promoted to NuGet from a red build. Any project
added under `tests/` matching `*Tests.csproj` is picked up with no pipeline change.

---

## Dependency versions

Dependency versions are **centrally managed**. Do not put a `Version` attribute on
a `PackageReference` — it will fail the build with `NU1008`.

- Declare the version once in the root `Directory.Packages.props`.
- Reference it by name only in the `.csproj`:

```xml
<!-- Directory.Packages.props -->
<PackageVersion Include="Algolia.Search" Version="6.13.0" />

<!-- the package's .csproj -->
<PackageReference Include="Algolia.Search" />
```

Bumping the Umbraco CMS version is therefore a one-line change that applies to
every package.

> `examples/Umbraco.Cms.Integrations.Testsite.V19/` has its own scoped
> `Directory.Packages.props` and is deliberately outside the root one. `tests/` has none:
> the test projects use the root file.

---

## Versioning

Each package folder has a `version.json` ([Nerdbank.GitVersioning][nbgv]) holding
the full `major.minor.patch`. **That file is the only place a version is written by
hand.**

```jsonc
// src/Umbraco.Cms.Integrations.Search.Algolia/version.json
{
    "version": "8.0.1",
    "publicReleaseRefSpec": ["^refs/heads/main-v19$"]
    // ...
}
```

Alongside it, `Directory.Build.props` pins `GitVersionBaseDirectory` to that
folder, so each package's version is computed from its own commits only — activity
in one package never moves another package's version.

### Which number to bump

Based on the commits affecting that package, using [Conventional Commits][cc]:

| Commits since the last release | Bump | Example |
|---|---|---|
| A breaking change (`feat!:`, or `BREAKING CHANGE:` in the body) | **Major** | `7.0.1` → `8.0.0` |
| `feat:` | **Minor** | `7.0.1` → `7.1.0` |
| `fix:` or `perf:` | **Patch** | `7.0.1` → `7.0.2` |
| Only `docs:` / `chore:` / `refactor:` | Usually none | — |

Each package keeps **one major per Umbraco major** (e.g. Search.Algolia `6.x` = v17,
`7.x` = v18, `8.x` = v19). A new Umbraco major means a new major for every package.

### Public API checks

`dotnet pack` compares each package's public API with the first release of its major
on nuget.org (`X.0.0`), using the .NET SDK's [package validation][pkgval]
(`PackageValidation.props`, imported by each package's `Directory.Build.props`). A
removed or changed public type or member fails the pack with a `CP`-coded error.

- Keep the old API working instead, and mark it `[Obsolete]` with the version that
  removes it. A real break waits for the next major.
- If the error is a false positive or an accepted break, pack with
  `-p:ApiCompatGenerateSuppressionFile=true`, commit the `CompatibilitySuppressions.xml`
  it writes next to the `.csproj`, and say why in the PR.

Validation is off while a package is at `X.0.0` (there is nothing on nuget.org to
compare with yet) and turns on with the first `X.0.1`.

### The other version-carrying files

- **`<Version>` in the `.csproj`** — removed. The version comes from `version.json`.
  Do not add it back.
- **`wwwroot/umbraco-package.json`** — not in git at all. The Vite build copies it out
  of `Client/public`, and CI then stamps the computed version into it
  (`ContinuousIntegrationBuild=true`). Nothing to hand-edit.
- **`Client/public/umbraco-package.json`** — the *source* manifest, and now the only
  one in git. CI does **not** stamp it. It carries a real version number in every
  package, so **keep it in step with `version.json`** when you bump. Its value does not
  reach the published package (the `wwwroot` copy is stamped afterwards), but letting
  it drift is confusing — `Search.Algolia` sat at `7.0.0` while the package shipped as
  `7.0.1` for exactly this reason.

On `main-v19` a build produces a clean version (`8.0.2`). On any other branch NBGV
appends a preview suffix (`8.0.2--preview.4.gabc1234`), so dev builds always sort
below the release.

---

## Changelogs

Every package has a `CHANGELOG.md` in the [Keep a Changelog][kac] format. **If you
bump a `version.json`, add a matching entry** headed with the new version:

```markdown
## [7.1.0] - 2026-08-12

### feat

* **algolia:** Add support for filtered replica indices
```

CI fails the build if a `version.json` changed without a matching
`## [<version>]` entry. Only bumped packages are checked.

---

## CI

One pipeline, `azure-pipelines.yml`, covers the whole repo:

1. **Detect changed packages** — `.azure-pipelines/scripts/detect-changes.ps1`
   discovers packages (any `src/` folder with both a `.csproj` and a
   `version.json`) and diffs against the right base for the build context.
2. **Validate changelogs** — `.azure-pipelines/scripts/validate-changelogs.ps1`.
3. **Generate SBOMs** — release and hotfix branches only. Scans the packages being
   released with `umbraco-sbom`, fails on a license policy violation, and uploads to
   Dependency-Track. Tick **Generate SBOMs and check licenses** when queueing a run to
   check every package on any other branch, without uploading.
4. **Build & pack** — fans out over only the changed packages.

The pipeline builds and packs artifacts. It does **not** push to NuGet or create
tags; those are separate steps (see below).

### Adding a new package

No pipeline change is needed. Create `src/Umbraco.Cms.Integrations.<Area>.<Name>/`
containing:

- `<name>.csproj` (no `<Version>`, no `PackageReference` versions)
- `version.json` — this is what marks the folder as a package to build
- `Directory.Build.props` with `GitVersionBaseDirectory`
- `CHANGELOG.md`
- `readme.md`, `docs/readme.md`, `umbraco-marketplace-readme.md`

Then add it to `Umbraco.Cms.Integrations.slnx`. If it has a `Client/` folder, also add
that folder to the `workspaces` array in the root `package.json` — using the casing
**git** tracks, not the casing on your disk.

### Gotchas

- **Never commit `wwwroot`.** It is gitignored build output. Rebuild it with
  `npm run build` whenever you change `Client/src`; there is nothing to commit.
- **A license policy violation blocks a release.** The SBOM stage fails and `Pack`
  waits for it. If a dependency is genuinely allowed, add a per-package exception to
  `.sbom-policy.json` at the repo root (see the
  [Umbraco.Internal.Sbom](https://github.com/umbraco/Umbraco.Internal.Sbom) readme).
- **Every CI job that builds a package needs `fetchDepth: 0`.** NBGV cannot compute a
  version from a shallow clone.

---

## Releasing

**A release is built from a release branch.** `version.json` lists `main-v19`,
`v19/release/*` and `v19/hotfix/*` as public release refs, and NBGV only drops the
preview suffix on a branch matching one of them:

| Branch built | Version produced |
|---|---|
| `v19/release/2026.09.1` | `8.1.0` ← publishable |
| `main-v19` | `8.1.0` |
| `v19/dev`, feature branches | `8.1.0--preview.4.gabc1234` |

So the release branch is what produces the artifact you publish, and `main-v19` /
`v19/dev` stay untouched until the release is proven. This matches how
`Umbraco.Automate` and `Umbraco.AI` work.

Release branches are named `v<N>/release/YYYY.MM.N` (calendar-based, e.g.
`v19/release/2026.09.1`). That is independent of the package versions — one branch
can carry several packages at different versions. Urgent fixes on top of an
already-released state use `v<N>/hotfix/YYYY.MM.N`, cut from `main-v<N>`.

> **`release-manifest.json` declares what ships.** On a release branch, CI diffs each
> package against `main-v19` to propose what changed, and the manifest's `include`/`exclude`
> lists decide what is built; a changed package missing from both fails the build.
> `/release-management` writes it with `scripts/generate-release-manifest.ps1` and
> `/post-release-cleanup` deletes it before the merge back. See `CLAUDE.md` section 3.

Two Claude Code skills guide the process:

- **`/release-management`** — detects changed packages, recommends the bump per the
  table above, cuts the release branch, updates `version.json`, writes the changelog
  entry, and pushes.
- **`/post-release-cleanup`** — merges the release branch into `main-v19` and back
  into `v19/dev`, bumps the patch on dev so the next dev build sorts above the
  release, and offers to delete the branch.

Full sequence:

1. `/release-management` on `v19/dev` — cuts `v19/release/YYYY.MM.N`, bumps,
   writes changelogs, pushes the branch.
2. CI builds the release branch. **Check the artifact is clean-versioned**
   (`7.1.0`, not `7.1.0--preview.N`) before continuing.
3. Promote the artifact to NuGet.
4. Create an annotated tag: `release/<slug>-<version>`
   (e.g. `release/search-algolia-7.1.0`).
5. Create a GitHub release titled with the tag, linking the relevant PRs.
6. `/post-release-cleanup` — merges back and bumps the dev versions.

> Tagging is easy to forget and has been missed before. Do steps 4 and 5 every time.
>
> The branch is `v19/release/<date>` while tags are `release/<slug>-<version>`. They
> live in different ref namespaces and do not collide.

---

## Reporting security issues

**Do not open a public GitHub issue for a security vulnerability.** Report it
privately via
[How to report a vulnerability in Umbraco](https://umbraco.com/trust-center/security-and-umbraco/how-to-report-a-vulnerability-in-umbraco/),
and do not disclose it publicly until a fix has shipped.

[nbgv]: https://github.com/dotnet/Nerdbank.GitVersioning
[cc]: https://www.conventionalcommits.org/
[pkgval]: https://learn.microsoft.com/en-us/dotnet/fundamentals/apicompat/package-validation/overview
[kac]: https://keepachangelog.com/en/1.0.0/
