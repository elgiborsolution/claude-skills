# <App name>

<One line: what the app does, who uses it.>

Laravel app built on the elgiborsolution packages (majors of 2026-12-26: PHP ^8.3, Laravel 12/13,
`elgibor-solution/laravel-support` ^1.1). Skills: plugin `esol@elgiborsolution` (`/esol:esol-start` first in a new
session). Package catalog and version matrix: https://github.com/elgiborsolution/.github (`CATALOG.md`,
`COMPATIBILITY.md`).

## Modules → packages

Keep only the rows this app uses; add the app's own modules.

| App module | Package (composer name) | Docs (installed version) |
|---|---|---|
| Shared contracts (envelope, tenancy, payments) | `elgibor-solution/laravel-support` | `vendor/elgibor-solution/laravel-support/README.md` |
| Auth, roles, permissions | `elgibor-solution/laravel-authentication` | `vendor/elgibor-solution/laravel-authentication/AGENTS.md` |
| Accounting / GL | `elgibor-solution/laravel-accounting` | `vendor/elgibor-solution/laravel-accounting/AGENTS.md` |
| Inventory | `elgibor-solution/laravel-inventory` | `vendor/elgibor-solution/laravel-inventory/AGENTS.md` |
| Approvals | `e-solution/laravel-approval-flow` | `vendor/e-solution/laravel-approval-flow/AGENTS.md` |
| Payments BNI / BRI / BCA | `elgibor-solution/laravel-payment-bni` / `-bri` / `-bca` | `vendor/elgibor-solution/laravel-payment-*/AGENTS.md` |
| Reports | `elgibor-solution/laravel-report-builder` | `vendor/elgibor-solution/laravel-report-builder/AGENTS.md` |
| Data sources / generated CRUD | `elgibor-solution/laravel-form-builder` | `vendor/elgibor-solution/laravel-form-builder/AGENTS.md` |
| WhatsApp | `elgibor-solution/laravel-whatsapp-meta` | `vendor/elgibor-solution/laravel-whatsapp-meta/AGENTS.md` |
| Email | `elgibor-solution/laravel-email` | `vendor/elgibor-solution/laravel-email/AGENTS.md` |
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
  `elgibor.tenant-access` (`fn ($user, string $tenantId) => ...`); without it a named tenant must equal the user's
  `ELGIBOR_TENANT_USER_ATTRIBUTE` (default `tenant_id`). Jobs, queued listeners and commands:
  `runAs($tenantId, fn () => ...)`.
- Responses: `ELGIBOR_RESPONSE_ENVELOPE` = <true|false> for this app (default false). On, package API routes answer
  `{status, message, data, errors}` (+ `meta`); app routes use `ApiResponse` the same way. Clients and tests follow it.
- Config: override package config with small files (keep `routes.prefix` if you override `routes`). A removed or
  renamed key / env var throws `LegacyConfigException`: fix it as the message says, never silence it.
- Webhooks: verify signature first, unique external reference, repeat = no-op; listeners idempotent.
- WhatsApp: schedule `whatsapp:broadcast-run` every minute (also re-dispatches broadcast messages stuck in
  `queued` after `whatsapp.broadcast.stuck_after_minutes`, default 30).
- Payments: the app writes its own journal in ONE queued listener on `ElgiborSolution\Support\Payments\PaymentReceived`
  (BNI `BniBillingPaid`, BRI `BrivaPaymentPaid` / `QrisPaymentPaid`; no bridge package): `journalByMapping()` with
  `idempotency_key` = `$payment->idempotencyKey()`, outside any outer `DB::transaction`; use the getters
  (`amount()`, `verified()`, `tenant()`). Events are classes: string listeners never fire.
- Posted journals / inventory documents are immutable: correct with `reverse()`.
- Released migrations are never edited: new migration with `Schema::hasTable` / `hasColumn` guards.
- Install / re-install a package with `php artisan <pkg>:install` (idempotent; publishes config and publish-only
  migrations, prints next steps). Publish-only migrations (bni, bri, chatwoot, botpress): re-run it after every
  upgrade (existing files are kept), then `php artisan migrate`.

## Commands

```bash
composer install
php artisan migrate
php artisan authentication:sync-permissions
php artisan test            # or: composer test
```

## Before opening a PR

1. Run the full test suite; it must pass. New behaviour has feature tests (403 without ability, other
   tenant, validation, idempotent retry, exact decimals).
   Tests never reach a real provider: `Http::preventStrayRequests()` in `TestCase::setUp()`, and the package fakes
   and builders instead of hand-rolled stubs or signatures (`BniFake`/`BniCallback`, `BriFake`/`BriCallback`,
   `BcaFake`, `WhatsAppFake`/`WhatsAppWebhook`, `GoSendFake`/`GoSendWebhook`, `SendGridFake`/`SendGridWebhook`,
   `LokiFake`; each package's README "Testing"). Fakes throw outside the `testing` environment.
2. Self-review with `/esol:esol-review`.
3. No edited released migrations, no float money, no unguarded routes.
