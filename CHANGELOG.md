# Changelog

All notable changes to the `esol` plugin. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versions follow `plugins/esol/.claude-plugin/plugin.json`.

## [0.5.0] - 2026-12-26

Skills follow the coordinated package majors released 2026-12-26 (laravel-support 1.1.0, authentication v3.0.0,
2fa 2.3.0, database-encryption 3.0.0, accounting 4.0.0, inventory 4.4.0, approval-flow 2.0.0, form-builder 3.0.0,
report-builder 3.0.0, payment-bni 3.0.0, payment-bri 4.0.0, payment-bca 2.4.0, whatsapp-meta 3.0.0, chatwoot 3.0.0,
botpress 3.0.0, delivery-gosend 3.0.0, email 3.0.0, loki-logging 3.0.0).

### Added
- Rules for the response envelope: one opt-in switch per app (`ELGIBOR_RESPONSE_ENVELOPE`, default off), shapes,
  `ApiResponse` + `PackageRoutes::marker('app')` for app routes.
- Tenancy through `TenantResolver` and the single `elgibor.tenant-access` Gate (`ELGIBOR_TENANT_USER_ATTRIBUTE`,
  `runAs()` for jobs/commands, `elgibor.trusted_tenant` for service calls).
- `<pkg>:install` commands for every package (esol-start, esol-add-payment, esol-inventory-flow, templates).
- `LegacyConfigException` behaviour: removed/renamed config keys and env vars fail loudly; only maintenance
  commands and the package's own install command warn.
- Routes config (`<key>.routes.{enabled,prefix,middleware,webhook_middleware}`) per package.
- esol-review: checks for leftover Gates/keys, removed events, stale published configs, envelope consistency and
  the Phase B invariants for package changes.
- esol-release: UPGRADE.md + `LegacyConfig::assertAbsent()` for breaking changes, PHPStan / README / money lints,
  coordinated releases with laravel-support; laravel-support package entry in the package map.
- `CHANGELOG.md`.

### Changed
- esol-add-payment: one queued listener on `ElgiborSolution\Support\Payments\PaymentReceived` keyed on
  `idempotencyKey()` replaces per-bank listeners and hand-built keys; BRI `BrivaPaymentPaid` replaces
  `BrivaPaymentNotified` / `BrivaPaymentTenantNotified`; BNI `BniPaymentReceived` is `BniVaNotificationReceived`.
- approval-flow: class events (`ApprovalCompleted`, ...) instead of string events; `AuthIdentityResolver`; foreign
  `X-Tenant` is 403. WhatsApp: `TokenVerified` / `CallPermissionUpdated` class events.
- Config keys: `database-encryption` (was `laravelDatabaseEncryption`), `loki` (was `l3`); the `laravel_email`
  shim is gone. `authentication:install` (was `elgibor-auth:install`).
- Every package with routes ships `docs/openapi.json` (accounting added); approval-flow is on Packagist (no VCS
  repository).
- botpress: re-publishing migrations is safe (fixed filenames since 2.1.1); the old "publish once" warning is removed.
- `templates/app-CLAUDE.md` updated to the new invariants.

## [0.4.0] - 2026-12-26

### Changed
- Testing guidance uses the package fakes (BniFake/BniCallback, BriFake/BriCallback, BcaFake, WhatsAppFake,
  GoSendFake, SendGridFake, LokiFake).
