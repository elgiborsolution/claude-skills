# PENDING

Unreleased package changes that the skills must not describe yet. Add an item when a package branch changes
an API, config key, event or command the skills mention; after the release is tagged, verify against the tagged
source, update the skills, bump `plugins/esol/.claude-plugin/plugin.json` `version`, and remove the item.

Skills match the coordinated majors released 2026-12-26 (versions in CHANGELOG.md 0.5.0), the
building blocks released 2026-12-27 (CHANGELOG.md 0.6.0) and the module generator released 2026-12-28
(laravel-module-kit 1.0.0 on Packagist, approval-flow 2.1.0, laravel-support 1.3.0, authentication v3.2.0,
form-builder 3.0.1; CHANGELOG.md 0.7.0 / 0.7.1) and the report generator (laravel-module-kit 1.2.0,
`@elgiborsolution/ui` 0.7.0; CHANGELOG.md 0.8.0). Checked against the tagged sources. Pending:

- laravel-accounting 5.0.0: skills (0.9.0) were written from `main` at `1a4f17e` before the `5.0.0` tag existed.
  After tagging, diff the tag against `1a4f17e` (`git diff 1a4f17e 5.0.0 -- src config routes`) and fix any drift.
- laravel-inventory: accounting 5.x support (branch_id / product_id for role overrides, 5.x alongside 4.x) is on
  branch `feat/accounting-5`, unreleased. esol-inventory-flow still says the released bridge is tested with
  accounting ^4; update it when that ships.

Known future work (not started): unify PHP namespaces and composer vendors (`ESolution\` vs `ElgiborSolution\`,
`e-solution/` vs `elgibor-solution/`) in one coordinated rename major; a BCA `PaymentReceived` event (minor);
PHPStan level 6.
