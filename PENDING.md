# PENDING

Unreleased package changes that the skills must not describe yet. Add an item when a package branch changes
an API, config key, event or command the skills mention; after the release is tagged, verify against the tagged
source, update the skills, bump `plugins/esol/.claude-plugin/plugin.json` `version`, and remove the item.

Nothing pending. Skills match the coordinated majors released 2026-12-26 (versions in CHANGELOG.md 0.5.0) and
the building blocks released 2026-12-27 (laravel-support 1.2.0, authentication v3.1.0, attachments 1.0.0,
documents 1.0.0, whatsapp-meta 3.1.0, email 3.1.0, inventory 4.5.0; CHANGELOG.md 0.6.0). Checked against the
tagged sources installed in laravel-starter.

Known future work (not started): unify PHP namespaces and composer vendors (`ESolution\` vs `ElgiborSolution\`,
`e-solution/` vs `elgibor-solution/`) in one coordinated rename major; a BCA `PaymentReceived` event (minor);
PHPStan level 6.
