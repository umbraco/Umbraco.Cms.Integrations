# Changelog - Umbraco.Cms.Integrations.Analytics.Cookiebot

All notable changes to Umbraco.Cms.Integrations.Analytics.Cookiebot will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [5.0.1] - Unreleased

### Internal

* Development version bump after the 5.0.0 release.

## [5.0.0] - 2026-12-09

### Breaking

* Requires Umbraco CMS 19 (19.0.0 or later) and .NET 11. Use the 4.x line for Umbraco 18. The breaking changes since 4.x are listed under 5.0.0-rc1 and 5.0.0-rc2 below.

### Internal

* The NuGet package now declares its MIT license.
* Built against Umbraco CMS 19.0.0; depends on `Umbraco.Cms.*` `[19.0.0, 20.0.0)`.

## [5.0.0-rc2] - 2026-11-27

### Internal

* Built against Umbraco CMS 19.0.0-rc2; depends on `Umbraco.Cms.*` `[19.0.0-rc2, 20.0.0)`.

## [5.0.0-rc1] - 2026-11-17

### Breaking

* Requires Umbraco CMS 19 (built against 19.0.0-rc1) and .NET 11. The package targets `net11.0` and depends on `Umbraco.Cms.*` `[19.0.0-rc1, 20.0.0)`. Use the 4.x line for Umbraco 18.

## [4.0.0] - 2026-08-11

### Breaking

* Requires Umbraco CMS 18. The package targets `net10.0` and depends on
  `Umbraco.Cms.Web.Website [18.0.0, 19.0.0)`. Use the 2.x line for Umbraco 15-16.
* The major version now tracks the Umbraco major, matching the other packages in
  this repository, so this release jumps from 2.x to 4.x on the v18 line (3.x is
  the v17 line).

### Internal

* Brought forward from the `main-v15` branch, where the package was last
  maintained at 2.0.1. The Cookiebot banner and declaration partial views are
  unchanged; they only use `IConfiguration`, so no CMS API updates were needed.

## [2.0.0] - 2024-12-02

### Internal

* Last released version of the 2.x line, supporting Umbraco 15-16. Recorded here
  as the baseline for this changelog; earlier history is in the git history and
  the GitHub releases.
