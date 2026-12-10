# Changelog - Umbraco.Cms.Integrations.Automation.Zapier

All notable changes to Umbraco.Cms.Integrations.Automation.Zapier will be documented in this file.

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

* **zapier:** Signing in with a username and password no longer fails with a NullReferenceException when `UserGroupAlias` is set ([05976f9](https://github.com/umbraco/Umbraco.Cms.Integrations/commit/05976f9))
* **zapier:** More than one Zap can subscribe to the same content type or form. A migration replaces the unique index on `EntityId, Type` with a non-unique one; `HookUrl` stays unique ([9315afa](https://github.com/umbraco/Umbraco.Cms.Integrations/commit/9315afa))

### Internal

* Built against Umbraco CMS 19.0.0-rc2; depends on `Umbraco.Cms.*` `[19.0.0-rc2, 20.0.0)`.

## [7.0.0-rc1] - 2026-11-17

### Breaking

* Requires Umbraco CMS 19 (built against 19.0.0-rc1) and .NET 11. The package targets `net11.0` and depends on `Umbraco.Cms.*` `[19.0.0-rc1, 20.0.0)`. Use the 6.x line for Umbraco 18.

### fix

* Keep sending payloads for single media pickers and single dropdowns now that Umbraco 19 moves them to `Umbraco.MediaPicker.Single` and `Umbraco.DropDown.Single`. A multiple media picker still sends an empty value, as before.

### Internal

* The backoffice client now authenticates with the Umbraco 19 cookie (`authContext.configureClient`) instead of a bearer token, and is built against `@umbraco-cms/backoffice` 19.0.0-rc1.


## [6.0.0] - 2026-06-23

### Internal

* Baseline entry, recorded when this repo moved to per-package `version.json` versioning.
  Changes before this version are in the git history and the GitHub releases.
