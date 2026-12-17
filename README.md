# config-platform-override (PHP 8.6.1 platform pin)

Trigger: Mend-SCA-relevant release PHP 8.6.1, category
`bundled_pm_change`.

## Feature exercised

`config.platform` pins `php` to `8.6.1` (plus `ext-*` and `lib-pcre`)
for resolution, while `require.php` is `^8.6` and `require` /
`require-dev` carry `ext-json`, `ext-mbstring`, `ext-ctype`. The
lockfile records these in `platform`, `platform-dev` and
`platform-overrides`.

## Expected dependency tree

Direct `require` (scope main):

- `monolog/monolog` 3.9.0 -> `psr/log`
- `psr/log` 3.0.2 (also direct, so it has two parents: root and
  monolog; it must appear exactly once)
- `symfony/polyfill-mbstring` v1.31.0 (provides `ext-mbstring`)

Direct `require-dev` (scope dev):

- `mockery/mockery` 1.6.12 -> `hamcrest/hamcrest-php` v2.1.1

All five packages: source registry (Packagist, git source +
api.github.com zipball dist). Platform packages (`php`, `ext-json`,
`ext-mbstring`, `ext-ctype`, `lib-pcre`) must NOT appear as nodes.
`php` is not an installable package, and `mockery/mockery` requires
`lib-pcre` and `php` as platform constraints.

Package keys are the full `vendor/package` name. Versions are as
written in the lockfile, so some keep the `v` prefix
(`v1.31.0`, `v2.1.1`).

## Mend config

Bucket B with no `.whitesource` (`composer.json` `platform.php`
covers it). Use `php.resolveDependencies=true` and
`php.includeDevDependencies=true` in the scan config if dev
packages are to be compared. The lockfile exists, so no pre-step is
needed (`php.runPreStep` stays false).

## Resolver notes (UA `php.md`)

- Resolver filters only the literal key `php` from direct deps and
  child maps. `ext-json`, `ext-mbstring` (root) and `lib-pcre`
  (child of mockery) are NOT filtered by the documented algorithm.
  They are the main leak candidates. `expected-tree.json` records
  the correct tree (platform omitted), not Mend's predicted output.
- Resolver reads `composer.lock` only. It never reads
  `config.platform` or `platform-overrides`. The fake PHP 8.6.1
  should therefore not change the result.
- Dev packages are excluded unless
  `php.includeDevDependencies=true`.
- The resolver does not cover PHP 8.6-specific behavior, so this
  probe is exploratory with respect to the PHP 8.6.1 release.

## Provenance caveats

- Handwritten lockfile. Packagist was not queried. Versions, git
  references and timestamps come from the author's recollection of
  real releases and are not verified. The names, versions and
  require edges are what the tree comparison depends on.
- `content-hash` was computed locally from the relevant
  `composer.json` keys (md5 of the sorted JSON).
- The root `version` of `1.0.0` in `expected-tree.json` is a
  convention. `composer.json` declares no version.
- PHP 8.6.1 is a pin only. No package requires PHP 8.6.
