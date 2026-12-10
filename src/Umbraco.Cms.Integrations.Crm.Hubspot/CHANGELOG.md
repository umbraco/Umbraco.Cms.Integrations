# Changelog - Umbraco.Cms.Integrations.Crm.Hubspot

All notable changes to Umbraco.Cms.Integrations.Crm.Hubspot will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [10.0.1] - Unreleased

### Internal

* Development version bump after the 10.0.0 release.

## [10.0.0] - 2026-12-09

### Breaking

* Requires Umbraco CMS 19 (19.0.0 or later) and .NET 11. Use the 9.x line for Umbraco 18. The breaking changes since 9.x are listed under 10.0.0-rc1 and 10.0.0-rc2 below.

### Internal

* The NuGet package now declares its MIT license.
* Built against Umbraco CMS 19.0.0; depends on `Umbraco.Cms.*` `[19.0.0, 20.0.0)`.

## [10.0.0-rc2] - 2026-11-27

### fix

* **hubspot:** The form picker refreshes an expired OAuth access token and retries, instead of showing "Unable to connect to HubSpot" until the data type settings are opened ([376b7b5](https://github.com/umbraco/Umbraco.Cms.Integrations/commit/376b7b5))
* **hubspot:** Connecting with OAuth exchanges the authorization code once, so clicking Connect more than once no longer fails with "missing or unknown auth code" ([f1496dd](https://github.com/umbraco/Umbraco.Cms.Integrations/commit/f1496dd))

### Internal

* Built against Umbraco CMS 19.0.0-rc2; depends on `Umbraco.Cms.*` `[19.0.0-rc2, 20.0.0)`.

## [10.0.0-rc1] - 2026-11-17

### Breaking

* Requires Umbraco CMS 19 (built against 19.0.0-rc1) and .NET 11. The package targets `net11.0` and depends on `Umbraco.Cms.*` `[19.0.0-rc1, 20.0.0)`. Use the 9.x line for Umbraco 18.

### Internal

* The backoffice client now authenticates with the Umbraco 19 cookie (`authContext.configureClient`) instead of a bearer token, and is built against `@umbraco-cms/backoffice` 19.0.0-rc1.
* Form picker value converters use `PropertyCacheLevel.Element` instead of the obsolete `Snapshot`; the converted value depends only on the stored value, so behaviour is unchanged.

## [9.0.2] - 2026-08-11

### fix

* Show the correct configuration description in the form picker's authorization panel, which reported "No API or OAuth configuration could be found" even on a correctly configured site ([0f031e3](https://github.com/umbraco/Umbraco.Cms.Integrations/commit/0f031e3))

## [9.0.1] - 2026-07-16

### Internal

* Baseline entry, recorded when this repo moved to per-package `version.json` versioning.
  Changes before this version are in the git history and the GitHub releases.
