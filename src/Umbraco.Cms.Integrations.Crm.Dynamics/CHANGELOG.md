# Changelog - Umbraco.Cms.Integrations.Crm.Dynamics

All notable changes to Umbraco.Cms.Integrations.Crm.Dynamics will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [7.0.1] - Unreleased

### Internal

* Development version bump after the 7.0.0 release.

## [7.0.0] - 2026-12-09

### Breaking

* Requires Umbraco CMS 19 (19.0.0 or later) and .NET 11. Use the 6.x line for Umbraco 18. The breaking changes since 6.x are listed under 7.0.0-rc1 and 7.0.0-rc2 below.

### Internal

* The NuGet package now declares its MIT license.
* Built against Umbraco CMS 19.0.0; depends on `Umbraco.Cms.*` `[19.0.0, 20.0.0)`.

## [7.0.0-rc2] - 2026-11-27

### fix

* **dynamics:** When the Dynamics access token has expired or Dynamics can't be reached, real-time forms render the last version fetched since the application started, instead of disappearing. The fallback is in memory only, so reconnecting Dynamics is still needed; a warning is logged ([bd6d8ce](https://github.com/umbraco/Umbraco.Cms.Integrations/commit/bd6d8ce))

### Internal

* Built against Umbraco CMS 19.0.0-rc2; depends on `Umbraco.Cms.*` `[19.0.0-rc2, 20.0.0)`.

## [7.0.0-rc1] - 2026-11-17

### Breaking

* Requires Umbraco CMS 19 (built against 19.0.0-rc1) and .NET 11. The package targets `net11.0` and depends on `Umbraco.Cms.*` `[19.0.0-rc1, 20.0.0)`. Use the 6.x line for Umbraco 18.

### Internal

* The backoffice client now authenticates with the Umbraco 19 cookie (`authContext.configureClient`) instead of a bearer token, and is built against `@umbraco-cms/backoffice` 19.0.0-rc1.
* Form picker value converters use `PropertyCacheLevel.None` instead of the obsolete `Snapshot`; the real-time form is fetched from Dynamics, so it is not cached, as before.
* Stop relying on `Json.More` from the CMS; the Dynamics form picker value converter now uses `System.Text.Json`.

## [6.0.3] - 2026-08-12

### fix

* Render a real-time form in the iframe when Dynamics returns no `data-cached-form-url`. The standalone URL was empty in that case, so the iframe loaded nothing; the form HTML is now embedded via `srcdoc` and falls back to the raw form HTML when no standalone HTML is returned. Reported in [#257](https://github.com/umbraco/Umbraco.Cms.Integrations/pull/257)

## [6.0.2] - 2026-08-11

### fix

* Skip the access token column resize on SQLite. The migration threw `NotSupportedException` on every startup against SQLite and left the migration plan permanently unfinished ([8cdaf6d](https://github.com/umbraco/Umbraco.Cms.Integrations/commit/8cdaf6d))
* Select a form when clicking anywhere on its row in the form picker. Only a click on the form name registered before, so most of the row highlighted without recording a choice ([b87acf2](https://github.com/umbraco/Umbraco.Cms.Integrations/commit/b87acf2))

## [6.0.1] - 2026-07-16

### Internal

* Baseline entry, recorded when this repo moved to per-package `version.json` versioning.
  Changes before this version are in the git history and the GitHub releases.
