---
name: esol-release
description: Release a new version of an elgiborsolution Laravel package (laravel-auth, laravel-accounting, laravel-inventory, laravel-approval-flow, laravel-payment-*, laravel-whatsapp, etc.). Use for package maintainers when bumping versions, writing the CHANGELOG (Keep a Changelog), choosing semver (breaking → major), picking the tag prefix (laravel-auth uses v, others none), checking CI before tagging, creating the GitHub release, UPGRADE.md and LegacyConfig for breaking changes, Packagist updates, coordinated releases with laravel-support, and the laravel-inventory Composer catalog distribute workflow.
disable-model-invocation: true
argument-hint: "<repo> <version>"
---

# Release a package

Run only when a maintainer asks. Arguments (`$ARGUMENTS`): repo and target version, e.g. `laravel-accounting 3.3.0`. Never push to `main` directly, never force-push, never retag.

## 1. Decide the version (SemVer)

| Change | Bump |
|---|---|
| Removed/renamed public class, method, config key, route, event or payload field; changed default behaviour apps rely on; new required env/config | **major** |
| New config key, command, option, event, route, publish tag; deprecation (old name still works) | minor |
| Bug fix with no API change, docs only | patch |

Breaking → major, stated in the PR, with an entry in `UPGRADE.md` (`## From X.x to Y.0`: required versions,
config diff, removed keys, event/method changes) and a README `## Upgrading` summary linking it. Deprecations keep
the old name working until the next major (CHANGELOG `### Deprecated`). Removed config keys / env vars fail loudly:
add them to `LegacyConfig::assertAbsent()` (with the old default, so an untouched published file stays inert) and
`removed_env` in the config file; never ship a silent shim.

## 2. CHANGELOG (Keep a Changelog)

```markdown
## [3.2.0] - 2026-12-26

### Added
- ...
### Changed
### Deprecated
### Fixed
### Security
### Upgrading        # when apps must do something (publish migrations, rename config)
```

Newest section on top, date `YYYY-MM-DD`, one bullet per user-visible change, written for app developers. Rename an
`## [Unreleased] - X.Y.Z` heading to `## [X.Y.Z] - YYYY-MM-DD` in the release PR, before tagging.
Update README / `AGENTS.md` / `llms.txt` (and `docs/openapi.json`) for anything the release changes.
laravel-accounting also keeps `docs/coa.md`, `docs/tax.md`, `docs/adoption.md`, `docs/services.md` and the
`accounting:doctor` check table in README in step with `src/` (doctor checks: `DoctorService`).

## 3. CI green first

```bash
composer validate --strict && composer audit && composer test
```

Every package CI (PHP 8.3/8.4 × Laravel 12/13, four cells) also runs, in the 8.4/13 cell: `composer analyse`
(PHPStan level 5 + baseline; fix new findings instead of baselining them), `vendor/bin/esol-lint readme README.md`
(required H2s `Installation`, `Configuration`, `Permissions`, `Events`, `Testing`, `Upgrading`, in order) and
`vendor/bin/esol-lint money <paths>` (from `elgibor-solution/laravel-support`).

laravel-inventory additionally: `composer check` (docs:check, analyse, format:check, tests). After changing public
`src/` signatures or migrations: `php tools/reference.php > docs/SOURCE_REFERENCE.md`.

Packages with `docs/openapi.json` (every package with routes: approval-flow, auth, 2fa, accounting, form-builder,
report-builder, payment-bni, payment-bri, whatsapp, chatwoot, botpress, delivery-gosend, email): after changing
routes, controllers, validation rules or models run `composer openapi` (regenerates via dedoc/scramble,
`tools/openapi.php`, which boots `SupportServiceProvider` first) and commit the result; `composer openapi:check`
fails on drift and runs in CI. Keep `ApiResponse::...` calls inline in controllers so both response shapes stay
documented.

The PR must be merged and the `main` CI run green on the merge commit before tagging
(`gh run list --branch main --limit 5`).

## 4. Tag + GitHub release

Tag prefix: **laravel-auth uses `v`** (`v3.0.0`); every other package, including laravel-support, has **no
prefix** (`3.1.1`).
Check with `git tag --sort=-v:refname | head -3`.

Let the GitHub release create the tag on the merge commit (current tags are lightweight; inventory `2.0.2` is the one annotated exception):

```bash
git fetch origin && sha=$(git rev-parse origin/main)          # loki: origin/master
awk '/^## \[3.2.0\]/{f=1;next} /^## \[/{f=0} f' CHANGELOG.md > /tmp/notes.md
gh release create 3.2.0 --target "$sha" --title "3.2.0" --notes-file /tmp/notes.md   # laravel-auth: v2.2.0
```

## 5. Packagist

Packages on Packagist update from the GitHub hook after the tag push; confirm the version appears:

```bash
curl -s https://repo.packagist.org/p2/<vendor>/<name>.json | jq -r '.packages[][0].version'
```

All 18 packages are on Packagist (checked 2026-12-26 after the coordinated majors), including
`elgibor-solution/laravel-support` and `e-solution/laravel-approval-flow` (2.0.0; note the `e-solution` vendor).
Apps no longer need a VCS repository for approval-flow; remove it when upgrading.

Coordinated releases (a change in laravel-support that packages need): release laravel-support first, wait until
Packagist shows it, then bump `elgibor-solution/laravel-support` in each package (`^1.x`, no VCS repository in a
released `composer.json`).

## 6. laravel-inventory distribute workflow

`.github/workflows/distribute.yml` ("Distribute Composer packages") runs on `release: published`:

1. Polls every 30 s for a successful push CI run (`ci.yml`) on the tagged commit: up to 30 min while a run is
   still in progress, but it fails after about a minute if no run is pending and none succeeded.
2. Distribution tooling tests (`tools/tests/test_distribution.py`).
3. `python tools/distribute.py build` then `publish`: one Core ZIP with all nine modules, release assets
   uploaded, cumulative catalog `inventory-packages.json` rebuilt; deployed to GitHub Pages when enabled.

If CI was still running or failed, fix it, then rerun manually with the same tag:
`gh workflow run distribute.yml -f tag=4.3.3`. Never delete or replace old release assets (lock files
reference them); use a new tag instead. Packagist/VCS installs work without Pages.

## 7. After release

- Apps: bump the constraint, follow `UPGRADE.md`, run `php artisan <pkg>:install` (publishes new publish-only
  migrations and keeps existing files; bni, bri, chatwoot, botpress), fix any `LegacyConfigException` it reports,
  run `php artisan authentication:sync-permissions` if permissions changed. laravel-accounting: `php artisan
  accounting:install --no-interaction` (idempotent: migrates, seeds missing rows, syncs permissions) and
  `php artisan accounting:doctor` until it exits 0.
- Update `elgiborsolution/.github` `CATALOG.md` (version) and `COMPATIBILITY.md` (constraints, upgrade path), and the
  `esol` skills (`claude-skills`, bump the plugin version) when public API, config or events changed, plus the
  cross-agent guide `knowledge-base/server/specs/elgiborsolution-packages-llm-guide.md`.
