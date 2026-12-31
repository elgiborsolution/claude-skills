# <App name>

<One line: what the app does, who uses it.>

Laravel app built on the elgiborsolution packages (majors of 2026-12-26: PHP ^8.3, Laravel 12/13,
`elgibor-solution/laravel-support` ^1.1; building blocks of 2026-12-27: support ^1.2, authentication ^3.1,
attachments ^1.0, documents ^1.0, whatsapp-meta / email ^3.1, inventory ^4.6; module generator of 2026-12-28:
approval-flow ^2.1, support ^1.3, authentication ^3.2, form-builder ^3.0.1, laravel-module-kit ^1.2 dev;
accounting ^5.4 of 2026-12-31). Skills: plugin `esol@elgiborsolution` (`/esol:esol-start` first in a new
session). Package catalog and version matrix: https://github.com/elgiborsolution/.github (`CATALOG.md`,
`COMPATIBILITY.md`).

## Modules → packages

Keep only the rows this app uses; add the app's own modules.

| App module | Package (composer name) | Docs (installed version) |
|---|---|---|
| Shared contracts (envelope, tenancy, payments, `Sequence` numbers) | `elgibor-solution/laravel-support` | `vendor/elgibor-solution/laravel-support/README.md` |
| Auth, roles, permissions, menu | `elgibor-solution/laravel-authentication` | `vendor/elgibor-solution/laravel-authentication/AGENTS.md` |
| File uploads / attachments | `elgibor-solution/laravel-attachments` | `vendor/elgibor-solution/laravel-attachments/README.md` |
| Invoice / receipt print | `elgibor-solution/laravel-documents` | `vendor/elgibor-solution/laravel-documents/README.md` |
| Accounting / GL, tax, statements | `elgibor-solution/laravel-accounting` ^5.4 | `vendor/elgibor-solution/laravel-accounting/AGENTS.md`, `docs/coa.md`, `docs/tax.md` (5.1: `docs/fixed-assets.md`, `docs/subledger.md`, `docs/bank-reconciliation.md`, `docs/budgets.md`, `docs/fx.md`, `docs/coretax.md`; 5.2: `docs/consolidated-reports.md`, `docs/closing-runs.md`) |
| Inventory | `elgibor-solution/laravel-inventory` | `vendor/elgibor-solution/laravel-inventory/AGENTS.md` |
| Approvals | `e-solution/laravel-approval-flow` | `vendor/e-solution/laravel-approval-flow/AGENTS.md` |
| Payments BNI / BRI / BCA | `elgibor-solution/laravel-payment-bni` / `-bri` / `-bca` | `vendor/elgibor-solution/laravel-payment-*/AGENTS.md` |
| Reports | `elgibor-solution/laravel-report-builder` | `vendor/elgibor-solution/laravel-report-builder/AGENTS.md` |
| Data sources / generated CRUD | `elgibor-solution/laravel-form-builder` | `vendor/elgibor-solution/laravel-form-builder/AGENTS.md` |
| WhatsApp | `elgibor-solution/laravel-whatsapp-meta` | `vendor/elgibor-solution/laravel-whatsapp-meta/AGENTS.md` |
| Email | `elgibor-solution/laravel-email` | `vendor/elgibor-solution/laravel-email/AGENTS.md` |
| Generated modules (`modules/*.yaml` → `php artisan esol:make-module`, dev) | `elgibor-solution/laravel-module-kit` | `vendor/elgibor-solution/laravel-module-kit/README.md` |
| <App module> | app code (`app/<Module>`) | — |

Read the package `AGENTS.md` before using its API, and `vendor/<package>/docs/openapi.json` for package routes
(request/response shapes, required ability in `x-permission`) instead of guessing. Use only classes, methods, config keys, commands and
events that exist there or in `vendor/<package>/src`. Upgrading a package across a major: its `UPGRADE.md`.

## Rules

- Money and quantities: DB `decimal`, PHP bcmath numeric strings (`Money` / `Decimal` helpers,
  `bcadd`, `bccomp`). Never float, `round()`, or `==` on amounts.
- Permissions: `Module.Resource.Action` (three PascalCase segments) in a config `permissions` key;
  routes guarded with `can:`; run `php artisan authentication:sync-permissions` after adding names.
- Tenant: `app(ElgiborSolution\Support\Tenancy\TenantResolver::class)` (`current()`, `forUser()`, `allows()`), never
  the `X-Tenant` header or request body read directly. Cross-tenant access only through the Gate
  `elgibor.tenant-access` (`fn ($user, string $tenantId) => ...`; defining it replaces the own-tenant rule, so it must
  also return true for the user's own tenant); without it a named tenant must equal the user's
  `ELGIBOR_TENANT_USER_ATTRIBUTE` (default `tenant_id`). Jobs, queued listeners and commands:
  `runAs($tenantId, fn () => ...)`.
- Responses: `ELGIBOR_RESPONSE_ENVELOPE` = <true|false> for this app (default false). On, package API routes answer
  `{status, message, data, errors}` (+ `meta`); app routes use `ApiResponse` the same way. Clients and tests follow it.
- Config: override package config with small files (keep `routes.prefix` if you override `routes`). A removed or
  renamed key / env var throws `LegacyConfigException`: fix it as the message says, never silence it.
- Document numbers: `ElgiborSolution\Support\Numbering\Sequence::next($format, date: Carbon::parse($date))` inside the saving
  `DB::transaction` (gapless, per tenant), number + save only; render/notify after commit. Multi-tenant:
  `tenant_id` NOT NULL + `unique(['tenant_id', 'number'])`; single-tenant `unique('number')`. Never `max()+1`.
  `RefreshDatabase` hides a missing transaction (tests pass, production throws).
- Files: laravel-attachments (`HasAttachments`, private disk, signed downloads, app Gate `attachments.view` checking
  tenant + `can('view', $attachable)`, no uploader shortcut). Never the `public` disk or `Storage::url()`.
- Invoice / receipt print: `Documents::make($type, $data)` (laravel-documents). Menu: `menu` config + `php artisan
  authentication:sync-menu`; a hidden item is not authorization.
- WhatsApp / email to people: queued Laravel Notifications on channels `whatsapp` (`->tenant($key)`) and
  `esolution-email`, not direct facade / SDK calls.
- Webhooks: verify signature first, unique external reference, repeat = no-op; listeners idempotent.
- WhatsApp: schedule `whatsapp:broadcast-run` every minute (also re-dispatches broadcast messages stuck in
  `queued` after `whatsapp.broadcast.stuck_after_minutes`, default 30).
- Payments: the app writes its own journal in ONE queued listener on `ElgiborSolution\Support\Payments\PaymentReceived`
  (BNI `BniBillingPaid`, BRI `BrivaPaymentPaid` / `QrisPaymentPaid`; no bridge package): `journalByMapping()` with
  `idempotency_key` = `$payment->idempotencyKey()`, outside any outer `DB::transaction`; use the getters
  (`amount()`, `verified()`, `tenant()`). Events are classes: string listeners never fire.
- Posted journals / inventory documents are immutable: correct with `reverse()`.
- Accounting: CoA template <industry/entity/tier>, tenancy mode <connection|column>. Business events through services
  (`journalByMapping()`) or `Accounting::taxPosting()`, accounts by role (`Accounting::roles()`), never account codes;
  PPN/PPh via `Accounting::tax()`; faktur/bupot numbers stored, never generated; figures from `statements()`. Run
  `php artisan accounting:doctor` (exit 0) after accounting setup changes. Labels in SAK terms (Utang, Liabilitas,
  Saldo Laba, Beban Pokok Penjualan; never Hutang, Kewajiban, Laba Ditahan). Depreciation, aging, bank reconciliation,
  budgets, FX revaluation and Coretax XML come from the package (`accounting:depreciate` / `accounting:fx-revalue`
  scheduled monthly when used). Taxpayer for Coretax / XLSX / PDF: <exports.tenants | own TaxExportDataProvider>.
  Cross-tenant reports are "Gabungan" (package services), month-end for all tenants via `accounting:close-run`, app
  journal locks as a `JournalGuard`; queued jobs post inside `Accounting::actingAs()`.
- Released migrations are never edited: new migration with `Schema::hasTable` / `hasColumn` guards.
- Install / re-install a package with `php artisan <pkg>:install` (idempotent; publishes config and publish-only
  migrations, prints next steps). Publish-only migrations (bni, bri, chatwoot, botpress): re-run it after every
  upgrade (existing files are kept), then `php artisan migrate`.

## Commands

```bash
composer install
php artisan migrate
php artisan authentication:sync-permissions
php artisan authentication:sync-menu
php artisan test            # or: composer test
```

## Before opening a PR

1. Run the full test suite; it must pass. New behaviour has feature tests (403 without ability, other
   tenant, validation, idempotent retry, exact decimals).
   Tests never reach a real provider: `Http::preventStrayRequests()` in `TestCase::setUp()`, and the package fakes
   and builders instead of hand-rolled stubs or signatures (`BniFake`/`BniCallback`, `BriFake`/`BriCallback`,
   `BcaFake`, `WhatsAppFake`/`WhatsAppWebhook`, `GoSendFake`/`GoSendWebhook`, `SendGridFake`/`SendGridWebhook`,
   `LokiFake`, `AttachmentsFake`, `DocumentsFake`, `Sequence::fake()`, `MenuFake`; notification channels via
   `WhatsAppFake` / `SendGridFake` `assertNotificationSent()`; `Accounting::fake()` + `assertJournalPosted()` for
   journals; each package's README "Testing"). Fakes throw outside the `testing` environment (`Accounting::fake()`
   does not check: keep it in tests).
2. Self-review with `/esol:esol-review`.
3. No edited released migrations, no float money, no unguarded routes.
