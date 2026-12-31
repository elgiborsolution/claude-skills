---
name: esol-start
description: Orient in a Laravel app that uses elgiborsolution / elgibor-solution / e-solution packages (laravel-authentication, laravel-accounting, laravel-inventory, laravel-approval-flow, laravel-form-builder, laravel-report-builder, laravel-payment-bni/bri/bca, laravel-whatsapp-meta, laravel-email, laravel-chatwoot, laravel-botpress, laravel-delivery-gosend, laravel-2fa, laravel-database-encryption, laravel-loki-logging, laravel-attachments, laravel-documents, laravel-module-kit). Use at the start of any task in such an app, when choosing which package covers a need (journals, stock, approvals, VA/QRIS, WhatsApp, email, roles/permissions, menus, document numbers, file uploads, invoice/receipt PDFs, notifications, status lifecycles, user provisioning, generating a module from a spec), before writing code against a package API, or after installing a package (permission sync).
---

# Start here: apps on the elgiborsolution packages

## 1. Find what is installed

```bash
composer show | grep -E 'elgibor-solution/|e-solution/'
ls vendor/elgibor-solution vendor/e-solution 2>/dev/null
```

## 2. Read the package's own docs before coding

Every package ships `AGENTS.md` (install, public API, routes + abilities, config, permissions,
events, testing, invariants) and `llms.txt` (laravel-support, laravel-attachments, laravel-documents and
laravel-module-kit: read `README.md`, their installed copy has no AGENTS.md). Read the copy that matches the **installed** version:

```bash
cat vendor/<composer-name>/AGENTS.md      # e.g. vendor/elgibor-solution/laravel-accounting/AGENTS.md
```

For HTTP routes, read `vendor/<composer-name>/docs/openapi.json` (OpenAPI 3.1): exact request bodies,
responses (both shapes, see rule 8), auth and the required ability per operation in `x-permission`. Shipped by
every package with routes (approval-flow, auth, 2fa, accounting, form-builder, report-builder, payment-bni,
payment-bri, whatsapp, chatwoot, botpress, delivery-gosend, email, attachments, documents); inventory, bca, database-encryption and
loki-logging have no routes. Upgrading from an older major: `vendor/<composer-name>/UPGRADE.md`. Catalog and
version matrix: `https://github.com/elgiborsolution/.github` (`CATALOG.md`, `COMPATIBILITY.md`). Don't guess
payloads or abilities.

```bash
jq '.paths | to_entries[] | {path: .key, ops: (.value | map_values(.["x-permission"]?))}' vendor/<composer-name>/docs/openapi.json
```

Only use classes, methods, config keys, commands and events that appear there or in
`vendor/<composer-name>/src`. If something is not there, it does not exist: do not invent it.
Full package map with permissions and gotchas: [packages.md](packages.md).

## 3. Which package for which need

Current majors (2026-12-26): every package requires PHP ^8.3, Laravel 12 or 13 and
`elgibor-solution/laravel-support` ^1.1 (shared envelope, tenancy, payments and legacy-config contracts).
Building blocks of 2026-12-27: laravel-support 1.2 (`Sequence`), authentication 3.1 (menu), laravel-attachments
1.0, laravel-documents 1.0, whatsapp-meta / email 3.1 (notification channels), inventory 4.6 (accounting 5 bridge, auto-numbering).
Module generator of 2026-12-28: approval-flow 2.1 (checklist, return/resubmit, timeline), laravel-support 1.3
(`HasLifecycle`, `IndonesianRegionCode`), authentication 3.2 (`UserProvisioner`, activation codes), form-builder
3.0.1 (API Builder `permission` enforced) and laravel-module-kit 1.0 (`esol:make-module`, dev only). Report
generator of 2026-12-28: laravel-module-kit 1.2 (`kind: report`) and the `@elgiborsolution/ui` 0.7 schematic.

| Need | Repo | Composer name |
|---|---|---|
| Login (Passport), roles, `Module.Resource.Action` permissions, menus (`/api/me/menu`) | laravel-auth | `elgibor-solution/laravel-authentication` |
| **A whole module from a YAML spec** (form, list, approval, lifecycle, account creation, tests) | laravel-module-kit | `elgibor-solution/laravel-module-kit` (dev, `esol:make-module`) |
| **A read-only report from a YAML spec** (monthly summary per record, aggregates, formulas, pivot, detail, CSV) | laravel-module-kit | `elgibor-solution/laravel-module-kit` ^1.2 (`kind: report`) |
| Document numbers (`INV/{YEAR}/{MONTH}/{SEQ:4}`, gapless, per tenant) | laravel-support | `elgibor-solution/laravel-support` (`Sequence`) |
| Status lifecycle (active / idle / resigned, permission + reason + history) | laravel-support | `elgibor-solution/laravel-support` (`HasLifecycle`, ^1.3) |
| Create a login for a domain record + activation code | laravel-auth | `elgibor-solution/laravel-authentication` (`UserProvisioner`, ^3.2) |
| File uploads / attachments (private, tenant-scoped, signed downloads, S3 presign) | laravel-attachments | `elgibor-solution/laravel-attachments` |
| Invoice / receipt / quotation / delivery note / PO print (PDF, thermal ESC/POS) | laravel-documents | `elgibor-solution/laravel-documents` |
| Second factor (TOTP, email/SMS/WA codes) | laravel-2fa | `elgibor-solution/laravel-2fa` |
| Chart of accounts (SAK template, account roles), journals, Indonesian tax (PPN/PPh, faktur/bupot data, Coretax XML), statements (XLSX/PDF), closing, saldo awal, legacy import, fixed assets, AR/AP aging, bank reconciliation, budgets, FX, combined (Gabungan) cross-tenant reports, multi-tenant closing runs, own chart import, reconciliation reopen / corrections, category-tree statement | laravel-accounting | `elgibor-solution/laravel-accounting` ^5.4 (skill `esol-accounting`) |
| Stock, costing, reservations, transfers, stock card | laravel-inventory | `elgibor-solution/laravel-inventory` |
| Multi-step approvals (rules, workflows, delegation, SLA) | laravel-approval-flow | `e-solution/laravel-approval-flow` |
| Config-driven data sources, generated CRUD APIs, forms, imports | laravel-form-builder | `elgibor-solution/laravel-form-builder` |
| Reports (HTML/JSON/CSV/PDF/XLSX), schedules | laravel-report-builder | `elgibor-solution/laravel-report-builder` |
| Encrypted model attributes + search | laravel-database-encryption | `elgibor-solution/laravel-database-encryption` |
| BNI VA (eCollection) + QRIS | laravel-payment-bni | `elgibor-solution/laravel-payment-bni` |
| BRI BRIVA + QRIS | laravel-payment-bri | `elgibor-solution/laravel-payment-bri` |
| BCA SNAP VA (outbound client only) | laravel-payment-bca | `elgibor-solution/laravel-payment-bca` |
| WhatsApp Cloud API, templates, broadcasts, OTP tokens, notification channel `whatsapp` | laravel-whatsapp | `elgibor-solution/laravel-whatsapp-meta` |
| Broadcast email over SendGrid, notification channel `esolution-email` | laravel-email | `elgibor-solution/laravel-email` |
| Chatwoot API bridge | laravel-chatwoot | `elgibor-solution/laravel-chatwoot` |
| Botpress v12 bridge | laravel-botpress | `elgibor-solution/laravel-botpress` |
| GoSend delivery booking + webhook | laravel-delivery-gosend | `elgibor-solution/laravel-delivery-gosend` |
| Ship logs to Grafana Loki | laravel-loki-logging | `elgibor-solution/laravel-loki-logging` |

Docs online: `https://github.com/elgiborsolution/<repo>/blob/main/AGENTS.md`
(laravel-loki-logging uses branch `master`).

There is **no** payment-to-accounting bridge package. Apps write their own journal in a listener on
the payment "paid" event (see the `esol-add-payment` skill). The only built-in bridges are
inventory → accounting and inventory → approval-flow (see `esol-inventory-flow`).

## 4. After installing or upgrading any package

```bash
php artisan <pkg>:install                               # publish config/migrations, prints next steps (idempotent)
php artisan migrate
php artisan authentication:sync-permissions --dry-run   # see what would be created
php artisan authentication:sync-permissions             # create missing permission rows
php artisan authentication:sync-menu                    # store config `menu` items (auth ^3.1; --dry-run first)
```

`sync-permissions` (laravel-authentication) collects `authentication.permissions`, any names you
pass on the CLI, and the `permissions` key of **every** top-level config (nested arrays flattened),
unless `authentication.permission_discovery` is `false`. It only adds rows; it never edits or deletes.
Discovered names that are not `Module.Resource.Action` are skipped with a warning; an invalid name in
`authentication.permissions` or on the CLI makes the whole command fail and create nothing.

Install commands: `authentication:install`, `2fa:install`, `accounting:install`, `inventory:install`,
`approval:install`, `datasources:install`, `advanced-reports:install`, `database-encryption:install`,
`bni:install`, `bri:install`, `bca:install`, `whatsapp:install`, `chatwoot:install`, `botpress:install`,
`gosend:install`, `laravel-email:install`, `loki:install`, `attachments:install`, `documents:install`. Each publishes the package config (plus publish-only
migrations / views), keeps existing files unless `--force`, never edits `.env` and, except `accounting:install` (^5:
also migrates, seeds the chart/roles/tax codes, syncs permissions and runs `accounting:doctor`), never migrates; it only warns about
stale config of its own package (stale config of another package still throws), so it is also the way to
republish after an upgrade.

Publish-only migrations (`migrate` alone does nothing): laravel-payment-bni, laravel-payment-bri, laravel-chatwoot
(only for `config_source=database`; `chatwoot:install --database-config`), laravel-botpress. Re-run the install
command (or `vendor:publish --tag=<pkg>-migrations`) after every upgrade; existing files are kept (botpress ≥ 2.1.1
uses fixed filenames, so re-publishing is safe).

**Stale config fails loudly.** A removed or renamed config key or env var of an older major (e.g. `config/l3.php`,
`config/laravelDatabaseEncryption.php`, `config/laravel_email.php`, a published `routes` array without `prefix`,
`ACCOUNTING_TENANCY_REQUIRE_GATE`) throws `ElgiborSolution\Support\Exceptions\LegacyConfigException` on HTTP, in
workers, scheduled commands, `route:cache`/`config:cache` and `migrate`. Only maintenance commands (`about`,
`list`, `config:clear`, `vendor:publish`, ...) and the package's own `<pkg>:install` warn. Fix what the message
lists (it links the package `UPGRADE.md`); never catch or silence it.

## 5. Rules (apply to all app code)

1. **Money and quantities are bcmath numeric strings, never float.** DB columns `decimal`.
   Use `ESolution\LaravelAccounting\Support\Money` (`of`, `add`, `sub`, `cmp`, `isZero`, `sum`,
   scale 2) or `ESolution\Inventory\Support\Decimal` (scale 6). Never `(float)`, `round()`,
   `floatval`, `+`/`*` on amounts. Send amounts to bank APIs as strings (`'150000.00'`).
2. **Permissions are exactly three PascalCase segments** `Module.Resource.Action`
   (`Sales.Orders.Create`, `Accounting.Journals.Reverse`). Put them in your config under a
   `permissions` key, guard routes with `->middleware('can:...')` or `Gate::authorize(...)`.
   laravel-authentication's `Gate::before` grants any such ability the user's active role has.
3. **Tenant comes from `ElgiborSolution\Support\Tenancy\TenantResolver`, never a raw `X-Tenant` header.**
   One block for every package: `config('elgibor.tenancy')`, user attribute `ELGIBOR_TENANT_USER_ATTRIBUTE`
   (default `tenant_id`). A tenant named by `X-Tenant` / `{tenantId}` on a package route is accepted only when the
   Gate `elgibor.tenant-access` (`fn ($user, string $tenantId): bool`, receives the key string) allows it, or,
   without the Gate, when it equals the user's own tenant; else 403. Defining the Gate replaces the own-tenant rule,
   so it must allow the own tenant too: `fn ($user, string $t) => $t === (string) $user->tenant_id || <your
   membership check>`. Jobs, queued listeners, schedules and commands
   have no request user: `app(TenantResolver::class)->runAs($tenantId, fn () => ...)`. Service calls without a
   user: your own service-auth middleware sets the request attribute `elgibor.trusted_tenant`.
4. **Webhooks/callbacks are idempotent and verified.** Signature first (timing-safe), then a
   unique external reference; a repeat is a no-op success. Listeners on package events must be
   idempotent too (approval-flow outbox is at-least-once). Journals written from a retryable source
   (webhook, queued listener, job) pass a stable `idempotency_key` to `journalByMapping()`.
5. **Released migrations are immutable.** Schema change = new migration with rerun-safe guards
   (`Schema::hasTable` / `hasColumn`). No `Schema::hasForeignKey` (not in Laravel 12 / early 13).
6. **Posted ledger rows are immutable.** Accounting journals and inventory documents are corrected
   by `reverse()`, never update/delete. Never mass-write `acc_*` / `inv_*` tables with the query builder.
7. Multi-step writes in `DB::transaction` with `lockForUpdate` on the row you dedupe on. Exception:
   call `journalByMapping()` with its `idempotency_key` outside your transaction (inside one a concurrent
   duplicate throws `DuplicateJournalException`).
   Accounting ^5: post business events through services / `taxPosting()` and resolve accounts by role
   (`Accounting::roles()`), never by account code; user-visible labels use SAK terms (Utang, Liabilitas, Saldo Laba).
8. **Response envelope is opt-in, one switch per app.** `ELGIBOR_RESPONSE_ENVELOPE` (default `false`): off, every
   package answers exactly as its previous major; on, package API routes answer
   `{status, message, data, errors}` (+ `meta` for paginated lists, `code` for domain errors) and render their
   exceptions the same way. Webhooks, HTML routes and host routes never change. Write clients and tests for the
   shape the app chose; app routes can match with `ApiResponse` + `PackageRoutes::marker('app')`.
9. **Package routes are configured, not re-registered.** `config('<key>.routes')` = `enabled`, `prefix`,
   `middleware` (`webhook_middleware` for callbacks); signature checks and `can:` abilities stay in package code.
   Override with a small config file that keeps `prefix`.
10. **Events are classes.** Bank paid events implement `ElgiborSolution\Support\Payments\PaymentReceived`
   (listen once to the interface, journal with `idempotencyKey()`); approval-flow and WhatsApp dispatch class
   events. String and wildcard listeners, and listeners on an abstract base class, never fire.
11. **Never hand-roll a building block.** Document numbers: `Sequence::next()` in the saving transaction (never
   `max()+1`). Uploads: laravel-attachments (never the `public` disk; app Gate `attachments.view`). Invoice/receipt
   print: laravel-documents. Menu: auth `menu` config + `sync-menu`. WhatsApp/email to people: queued Laravel
   Notifications on `whatsapp` / `esolution-email`. Status lifecycle: `HasLifecycle` (support ^1.3), never a
   hand-written status switch. A login for a domain record: `UserProvisioner` (auth ^3.2). Details: `esol-new-module`
   → building-blocks.md.

## 6. Next skill

- New CRUD / registration / approval module → `esol-make-module` first (spec → `esol:make-module`); hand-written
  modules and what the generator does not cover → `esol-new-module`
- Bank VA / QRIS → `esol-add-payment`
- Journals, accounts/roles, tax, statements, closing, saldo awal, moving an old ledger, aset tetap, umur piutang,
  rekonsiliasi bank, anggaran, selisih kurs, Coretax, laporan gabungan, tutup buku semua tenant, impor bagan akun →
  `esol-accounting`
- Stock documents → `esol-inventory-flow`
- Reviewing a diff → `esol-review`
- Releasing a package → `esol-release`
