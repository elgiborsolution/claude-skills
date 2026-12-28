# PENDING

Unreleased package changes that the skills must not describe yet. Add an item when a package branch changes
an API, config key, event or command the skills mention; after the release is tagged, verify against the tagged
source, update the skills, bump `plugins/esol/.claude-plugin/plugin.json` `version`, and remove the item.

Skills match the coordinated majors released 2026-12-26 (versions in CHANGELOG.md 0.5.0), the building blocks
released 2026-12-27 (CHANGELOG.md 0.6.0) and the module generator released 2026-12-28 (laravel-module-kit 1.0.0,
approval-flow 2.1.0, laravel-support 1.3.0, authentication v3.2.0, form-builder 3.0.1; CHANGELOG.md 0.7.0).
Checked against the tagged sources.

Pending:
- `@elgiborsolution/ui` 0.5.0 (`ng generate @elgiborsolution/ui:module`, GitLab MR !4) is not on npm yet. The
  skills call it "publishing" and tell the agent to skip the frontend step until it is. After it is published:
  verify the schematic options against the published package and drop the caveat.
- laravel-module-kit is not on Packagist yet (VCS repository). After it is submitted: drop the VCS instructions in
  esol-make-module and packages.md.

Known future work (not started): unify PHP namespaces and composer vendors (`ESolution\` vs `ElgiborSolution\`,
`e-solution/` vs `elgibor-solution/`) in one coordinated rename major; a BCA `PaymentReceived` event (minor);
PHPStan level 6.
