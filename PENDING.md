# PENDING

Unreleased package changes that the skills must not describe yet. Add an item when a package branch changes
an API, config key, event or command the skills mention; after the release is tagged, verify against the tagged
source, update the skills, bump `plugins/esol/.claude-plugin/plugin.json` `version`, and remove the item.

Nothing pending. Skills match each package's default branch as of 2026-12-26 (Phase C released:
accounting 3.2.0, payment-bri 3.3.0, payment-bca 2.2.2, email 2.3.0, whatsapp 2.3.0, delivery-gosend 2.1.0,
OpenAPI releases).

Known future work (next majors, not started): config key renames `laravelDatabaseEncryption`
(laravel-database-encryption) and `l3` (laravel-loki-logging); removal of the deprecated `laravel_email`
fallback (laravel-email 3.0); `docs/openapi.json` for laravel-accounting.
