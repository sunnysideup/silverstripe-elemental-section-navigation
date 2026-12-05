# Upgrading to Silverstripe CMS 6

This release makes `dynamic/silverstripe-elemental-section-navigation` compatible with Silverstripe CMS 6. The only functional changes are in `composer.json`.

## New requirements

⚠️ **BREAKING CHANGE**: Dependency constraints have moved to the CMS 6 line. The module can no longer be installed on CMS 5.

| Package | Old | New |
| --- | --- | --- |
| `silverstripe/framework` | `^5` | `^6.0` |
| `dnadesign/silverstripe-elemental` | `^5.0` | `^6.2` |

Update your project:

1. Upgrade your project to `silverstripe/framework` `^6.0` and `dnadesign/silverstripe-elemental` `^6.2` (or the matching `silverstripe/recipe-cms` 6 release).
2. Run `composer update dynamic/silverstripe-elemental-section-navigation`.
3. Run `sake db:build --flush` (or `vendor/bin/sake dev/build flush=1`) and re-test any pages that use the Section Navigation block.

## Needs manual follow-up

**🚨 CRITICAL REVIEW REQUIRED: `silverstripe/recipe-testing` is still pinned to `^3` in `require-dev`. This is the CMS 5 testing recipe. Check the version that matches CMS 6 (expected `^4`) and update it, otherwise the module's tests will not install or run against CMS 6.**

**🚨 CRITICAL REVIEW REQUIRED: `extra.branch-alias.dev-master` is still `3.x-dev`. A major-version bump to a new CMS is normally paired with a new alias (e.g. `4.x-dev`). Confirm the intended version number before tagging a release, or Composer will resolve this branch as 3.x.**

**🚨 CRITICAL REVIEW REQUIRED: The diff contains no changes to PHP classes, templates, YAML config or tests. `docs/en/FINAL_REVIEW.md` states these were reviewed and are clean, but that has not been demonstrated by any change. Check yourself for removed or renamed CMS 6 APIs (e.g. `Dynamic\Elements\Section\` classes extending `BaseElement`, any `Page`/`SiteTree` usage, and `$db`/`$has_one` config) and run the test suite before releasing.**

**🚨 RISKY: `minimum-stability` remains `dev`. Projects that inherit this value may pull unstable dependencies. Consider tightening it once CMS 6 dependencies are stable.**

## Housekeeping (no action required)

- `composer.json` was reformatted from 4-space to 2-space indentation, with no functional effect.
- `.agents/` was added to `.gitignore`.
- `docs/en/FINAL_REVIEW.md` was added (internal review note).
