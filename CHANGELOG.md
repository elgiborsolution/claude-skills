# Changelog

All notable changes to the `esol` plugin. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versions follow `plugins/esol/.claude-plugin/plugin.json`.

## [0.6.1] - 2026-12-27

### Fixed
- `Sequence` examples pass a Carbon instance to `date:` (the parameter is `?CarbonInterface`):
  `date: Carbon::parse($date)` in esol-new-module, esol-review and templates/app-CLAUDE.md.
- esol-new-module route example names its routes (`->name('sales.')` on the group, `->name('orders.index')`), so the
  menu item's `route` `sales.orders.index` exists.
- esol-add-payment/bri.md: exact notify rejection codes `4043412` (BRIVA) / `4045212` (QRIS) "Invalid Bill/Virtual
  Account" instead of `404xx12`.
- `elgibor.tenant-access`: defining the Gate replaces the own-tenant rule, so it must also allow the user's own
  tenant (esol-start, esol-review, templates/app-CLAUDE.md).

## [0.6.0] - 2026-12-27

Skills use the building blocks released 2026-12-27: laravel-support 1.2.0, laravel-authentication v3.1.0,
laravel-attachments 1.0.0, laravel-documents 1.0.0, laravel-whatsapp-meta 3.1.0, laravel-email 3.1.0 and
laravel-inventory 4.5.0. Every class, method, config key and command named below was checked against the tagged
source.

### Added
- esol-new-module: `building-blocks.md` covers document numbers with `Sequence::next()` inside the saving
  transaction, file uploads with laravel-attachments (`HasAttachments`, private disk, Gates `attachments.view` /
  `attachments.create`, the presigned S3 POST flow), invoice and receipt print with `Documents::make()`, menu items
  in the module config plus `authentication:sync-menu`, and queued Notifications on the `whatsapp` /
  `esolution-email` channels. It also lists the fakes for each (`AttachmentsFake`, `DocumentsFake`,
  `Sequence::fake()`, `MenuFake`, `assertNotificationSent()`). SKILL.md gains step 5b, a `menu` key in the config
  example, a `(tenant_id, number)` unique index, and new pitfalls.
- esol-review: a "Hand-rolling what a package does" section. It flags `max()+1` / counter-table numbering,
  public-disk uploads and unauthorized download controllers, a missing or permissive `attachments.view` Gate,
  hand-built dompdf invoices, WhatsApp/SendGrid calls used as notifications, queued multi-tenant WhatsApp
  notifications without `->tenant()`, and menu items treated as authorization. The new fakes are added to the test
  checks.
- esol-start: need → package rows for numbering, attachments, documents, menus and notification channels;
  `attachments:install`, `documents:install` and `authentication:sync-menu`; rule 11 (never hand-roll a building
  block); packages.md entries for laravel-attachments and laravel-documents, plus the new APIs in support, auth,
  inventory, whatsapp and email.
- esol-inventory-flow: opt-in `inventory.numbering` (4.5) and the `documentNo` DTO argument.
- templates/app-CLAUDE.md: rules and module rows for the building blocks, and `authentication:sync-menu`.

### Changed (review)
- The `attachments.view` Gate is a tenant check plus `can('view', $attachable)` only, with no uploader fallback.
  esol-review flags uploader-only Gates and uploader fallbacks.
- Numbering columns: multi-tenant → `tenant_id` NOT NULL + `unique(tenant_id, number)` (nullable tenant ids give no
  uniqueness); single-tenant → `unique(number)`. Keep the numbering transaction to number + save; render, store and
  notify after commit (`->afterCommit()`).
- Testing note: `RefreshDatabase` hides a missing `DB::transaction` around `Sequence::next()`. Add one test without
  the wrapping transaction that asserts `SequenceOutsideTransactionException`.
- WhatsApp notification failure codes can also be Meta's own `error_code`. "Authorize the record first" before
  `attach()`.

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
