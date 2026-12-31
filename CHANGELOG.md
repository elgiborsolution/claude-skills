# Changelog

All notable changes to the `esol` plugin. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versions follow `plugins/esol/.claude-plugin/plugin.json`.

## [0.13.0] - 2026-12-31

Skills describe laravel-accounting 5.4.0 (tag `5.4.0` = `91859d2`).

### Added
- esol-accounting: section 15 and reference.md "5.4": bank reconciliation corrections in open / reopened sessions
  (`updateLine`, `deleteLine`, `updateStatementBalance`, routes, `Accounting.BankReconciliations.Update`, 409 codes,
  `original_hash` dedupe, fresh adjustment after reversal) and the category-tree statement (`categoryTree()`,
  `GET statements/category-tree`, `accounting:export category-tree`); 5.3 -> 5.4 upgrade; trigger "saldo per kategori".
- esol-review: 5.4 checks.

### Changed
- esol-accounting description trimmed to stay at or under 1024 characters with every trigger word.
- esol-start (SKILL.md, packages.md), templates/app-CLAUDE.md, README.md: laravel-accounting ^5.4.

## [0.12.0] - 2026-12-31

Skills describe laravel-accounting 5.3.0 (tag `5.3.0` = `2df0c55`) and 5.2.2 (`ef7d6e8`).

### Added
- esol-accounting: section 14 and reference.md "5.3": bank reconciliation reopen (`reopen()`, `POST
  bank-reconciliations/{id}/reopen`, `Accounting.BankReconciliations.Reopen`, history, `BankReconciliationReopened`,
  409 codes), `Contracts\ReconcilableAccountPolicy`, `Accounting::actingAs()`; 5.2 -> 5.3 upgrade and 5.2.2
  fork / legacy notes (wide `posted_by`, foreign `acc_closing_runs` table); trigger "buka kembali rekonsiliasi".
- esol-review: 5.3 checks (reopen via the package, `actingAs()` in jobs, reopen permission key).

### Changed
- esol-start (SKILL.md, packages.md), templates/app-CLAUDE.md, README.md: laravel-accounting ^5.3.

## [0.11.0] - 2026-12-31

Skills describe laravel-accounting 5.2.1 (tag `5.2.1` = `53874be`).

### Added
- esol-accounting: section 13 and reference.md "5.2": combined cross-tenant ("Gabungan", not PSAK 110) reports
  (`ConsolidatedStatementService`, `ProfitLossSummaryService`, `TenantRunner`, `ConsolidationScope`), closing runs
  (`accounting:close-run`, `ClosingRunService`), reopen history, `Contracts\JournalGuard`; section 8 own-chart adoption
  (`install --chart=none`, `accounting:coa:import`, `accounting:roles:template`, `accounting:roles:map`); 5.1 -> 5.2
  upgrade; new permissions, events and error codes; trigger words.
- esol-review: 5.2 checks ("Gabungan" label, package services instead of app tenant loops, `JournalGuard` for app
  locks, chart import instead of hand-inserted accounts, 5.2 permission keys).

### Changed
- esol-start (SKILL.md, packages.md), templates/app-CLAUDE.md, README.md: laravel-accounting ^5.2.

## [0.10.0] - 2026-12-30

Skills describe laravel-accounting 5.1.0 (tag `5.1.0` = `a8be551`).

### Added
- esol-accounting: section 12 and reference.md "5.1 modules": fixed assets (`fixedAssets()`, `accounting:depreciate`,
  PMK 72/2023 fiscal groups, disposal, register/card), AR/AP open items + aging (`openItems()`, `subledger()`,
  `accounting:open-items:backfill`), bank reconciliation (`bankReconciliation()`), budgets (`budgets()`), exchange
  rates + FX revaluation (`exchangeRates()`, `fx()`, `accounting:fx-revalue`), Coretax XML
  (`accounting:coretax:export`, `TaxExportDataProvider`, fail-closed per-tenant taxpayer) and XLSX/PDF exports;
  5.0 -> 5.1 upgrade; new permissions, reserved source types and error codes; trigger words (aset tetap,
  penyusutan, umur piutang, rekonsiliasi bank, anggaran, selisih kurs, e-Faktur, e-Bupot, Coretax).
- esol-review: 5.1 checks (package modules instead of app code, per-tenant taxpayer for exports, open-item
  backfill, 5.1 keys in a published `permissions` block, reserved `FX_REVALUATION*`, kurs pajak via `taxBase()`).

### Changed
- esol-start (SKILL.md, packages.md), templates/app-CLAUDE.md: laravel-accounting ^5.1, 5.1 facade methods,
  commands, routes, permissions, `--skip-backfill`.
- PENDING.md: removed the 5.0.0 drift item (`git diff 1a4f17e 5.0.0 -- src config routes` is empty).

## [0.9.1] - 2026-12-30

Docs follow laravel-inventory 4.6.0 and laravel-accounting 5.0.1.

### Changed
- esol-inventory-flow, esol-start (SKILL.md, packages.md), esol-new-module/building-blocks.md,
  templates/app-CLAUDE.md: inventory ^4.6, tested with accounting ^4 and ^5; column-tenancy behaviour, opt-in
  `role_context` branch/product.
- esol-accounting: `accounting:coa:migrate --map=` takes the package-relative path from 5.0.1 (no `vendor/...`);
  `mapping_role_unmapped`.
- PENDING.md: removed the resolved inventory accounting-5 item.

## [0.9.0] - 2026-12-30

Skills describe laravel-accounting 5.0.0 (main `1a4f17e`).

### Added
- esol-accounting skill + `reference.md`: `accounting:install` / `accounting:doctor`, CoA templates, account roles
  instead of account codes, posting through services and `Accounting::taxPosting()` (PPN 12% DPP Nilai Lain 11/12,
  PPh, faktur/bupot data stored not generated, PPN netting), idempotency key + payload hash, reversal dates,
  statements, month/year closing per entity, opening balances, `accounting:import-legacy`, dual-write cut-over, 4.x to
  5.0 upgrade, SAK naming, `Accounting::fake()`; Indonesian trigger words.

### Changed
- esol-start: catalog row and packages.md entry for accounting ^5.0 (facade, roles, tax, permissions, events,
  commands); `accounting:install` now migrates and seeds; rule on roles + SAK labels; next-skill pointer.
- esol-add-payment: payment journal resolves the bank account by role (`accounting.roles.extra`), not a config
  account id; payload-hash note (409 `IDEMPOTENCY_KEY_REUSED`); `Accounting::fake()` test option.
- esol-new-module: posting section uses services / tax templates and roles; approval.md posts the journal after the
  approval transaction (no approval-flow bridge in accounting).
- esol-inventory-flow / packages.md: released inventory bridge tested with accounting ^4; accounting 5 keeps the
  contract (validate on staging); roles to map.
- esol-review: accounting 5 checks (templates over manual lines, no account codes, deterministic keyed payloads,
  reserved source types, tax via calculator, statements, column-tenancy scope, SAK labels, doctor).
- esol-release: `[Unreleased] - X.Y.Z` heading renamed before tagging; accounting docs and doctor table kept in step;
  apps run `accounting:install` + `accounting:doctor`; update the cross-agent LLM guide.
- templates/app-CLAUDE.md: accounting ^5.0 row and rules, `Accounting::fake()`.

## [0.8.0] - 2026-12-29

Skills use laravel-module-kit 1.2.0 and `@elgiborsolution/ui` 0.7.0.

### Added
- esol-make-module section 8 and `report-reference.md`: read-only report modules from a `kind: report` spec
  (period, `scope.where` / `scope.self` + `ViewAll`, plain / latest / aggregate / formula / lookup columns, formula
  grammar, exists filters with `all`, pivot with `type`, detail with typed columns and children, CSV, `filter[id]`),
  the generation errors, the HTTP contract, the generated report page and embedding with `fixedFilters`.
- esol-start: a catalog row for report specs; packages.md: the `kind: report` entry.

### Changed
- Install lines: laravel-module-kit ^1.2, `@elgiborsolution/ui` ^0.7.0; crud specs accept `version` 1, 1.1 or 1.2.
- esol-make-module: the generated Angular specs need Jest (setup steps inline; source: `docs/modules.md` of the ui repo).
- esol-new-module: screen reports over existing tables go to `kind: report`; laravel-report-builder stays for
  scheduled / emailed / user-configured reports and xlsx/PDF.

## [0.7.1] - 2026-12-28

### Changed
- laravel-module-kit 1.0.0 is on Packagist: esol-make-module and packages.md install it with a plain
  `composer require --dev elgibor-solution/laravel-module-kit:^1.0` (no VCS repository entry).

## [0.7.0] - 2026-12-28

Skills use the module generator released 2026-12-28: laravel-module-kit 1.0.0 (dev dependency, not on Packagist
yet: VCS repository), e-solution/laravel-approval-flow 2.1.0, laravel-support 1.3.0, authentication v3.2.0 and
form-builder 3.0.1, and the frontend schematic of `@elgiborsolution/ui` 0.5.0.

### Added
- esol-make-module: client request (often Indonesian) → interview for gaps → `modules/<name>.yaml` against
  `module-spec.schema.json` v1 → `esol:make-module --dry-run` → generate → migrate, `sync-permissions`,
  `sync-menu`, workflow seeder → tests → `ng generate @elgiborsolution/ui:module` → report. `spec-reference.md`:
  field-type cheat sheet, refused keys, request-to-spec mapping (registration, multi-stage approval with checklist,
  return/resubmit, lifecycle, account creation), what the generator does not cover and where custom logic goes
  (own listeners/observers, never inside generated files; schema changes after release as new migrations).
- packages.md: laravel-module-kit entry; support 1.3 (`HasLifecycle`, `Lifecycle`, `LifecycleTransitioned`,
  `IndonesianRegionCode`), auth 3.2 (`UserProvisioner`, activation routes and config, `System.Users.ResendActivation`,
  events, `UserProvisionerFake`), approval-flow 2.1 (step options, return/resubmit, timeline, `events.sync`,
  resolvers, new events, `ApprovalFake`), form-builder 3.0.1 (API Builder `permission` enforced).
- esol-new-module/approval.md: registration-style workflows (2.1) and `ApprovalFake`.

### Changed
- esol-start: versions, need → package rows for module generation, lifecycle and user provisioning; new modules go
  to esol-make-module first.
- esol-new-module: generate first; hand-written code only for what the spec cannot express, outside generated files.
- esol-review: generated modules: no hand edits in files marked `Generated by esol:make-module` (regenerate from the
  spec; `--dry-run` must show every file unchanged), no regenerated shipped migrations, post-generation steps.
- approval.md: approval-flow 2.1 has a rejected event (`ApprovalRejected`); `ApprovalEvent::allTypes()`.
- templates/app-CLAUDE.md, README: versions and the module-kit row.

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
