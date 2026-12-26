---
name: esol-release
description: Release a new version of an elgiborsolution Laravel package (laravel-auth, laravel-accounting, laravel-inventory, laravel-approval-flow, laravel-payment-*, laravel-whatsapp, etc.). Use for package maintainers when bumping versions, writing the CHANGELOG (Keep a Changelog), choosing semver (breaking → major), picking the tag prefix (laravel-auth uses v, others none), checking CI before tagging, creating the GitHub release, Packagist updates, installing packages not on Packagist via composer repositories, and the laravel-inventory Composer catalog distribute workflow.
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

Breaking → major, stated in the PR, with a README "Upgrading" section. Deprecations keep the old name
working until the next major (CHANGELOG `### Deprecated`).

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

Newest section on top, date `YYYY-MM-DD`, one bullet per user-visible change, written for app developers.
Update README / `AGENTS.md` / `llms.txt` (and `docs/openapi.json`) for anything the release changes.

## 3. CI green first

```bash
composer validate --strict && composer audit && composer test
```

laravel-inventory additionally: `composer check` (docs:check, analyse, format:check, tests) and
`composer release:preflight` (fails on unchecked P0/AC/GATE/BLOCK items in `IMPLEMENTATION_TODO.md`).
After changing public `src/` signatures or migrations: `php tools/reference.php > docs/SOURCE_REFERENCE.md`.

Packages with `docs/openapi.json` (approval-flow, auth, 2fa, form-builder, report-builder, payment-bni,
payment-bri, whatsapp, chatwoot, botpress, delivery-gosend, email): after changing routes, controllers,
validation rules or models run `composer openapi` (regenerates via dedoc/scramble, `tools/openapi.php`) and
commit the result; `composer openapi:check` fails on drift and runs in CI.

The PR must be merged and the `main` CI run green on the merge commit before tagging
(`gh run list --branch main --limit 5`).

## 4. Tag + GitHub release

Tag prefix: **laravel-auth uses `v`** (`v2.1.0`); every other package has **no prefix** (`3.1.1`).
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

Verified 2026-12-26 against repo.packagist.org: 16 of the 17 packages are on Packagist at their latest tag,
including `elgibor-solution/laravel-authentication` (v2.2.0) and `elgibor-solution/laravel-whatsapp-meta` (2.3.0).
Only `e-solution/laravel-approval-flow` is **not** on Packagist (latest tag 1.2.0). Its README
documents a `path` repository (`packages/e-solution/laravel-approval-flow`); from GitHub apps use a VCS repository:

```json
"repositories": [
    { "type": "vcs", "url": "https://github.com/elgiborsolution/laravel-approval-flow" }
]
```

then `composer require e-solution/laravel-approval-flow:^1.2`.

## 6. laravel-inventory distribute workflow

`.github/workflows/distribute.yml` ("Distribute Composer packages") runs on `release: published`:

1. Polls every 30 s for a successful push CI run (`ci.yml`) on the tagged commit: up to 30 min while a run is
   still in progress, but it fails after about a minute if no run is pending and none succeeded.
2. `php tools/release-preflight.php`, distribution tooling tests.
3. `python tools/distribute.py build` then `publish`: one Core ZIP with all nine modules, release assets
   uploaded, cumulative catalog `inventory-packages.json` rebuilt; deployed to GitHub Pages when enabled.

If CI was still running or failed, fix it, then rerun manually with the same tag:
`gh workflow run distribute.yml -f tag=4.3.3`. Never delete or replace old release assets (lock files
reference them); use a new tag instead. Packagist/VCS installs work without Pages.

## 7. After release

- Apps: bump the constraint, follow the CHANGELOG "Upgrading" notes, re-publish migrations for publish-only
  packages (bni, bri, chatwoot; botpress: publish once, never re-publish), run `php artisan authentication:sync-permissions` if permissions changed.
