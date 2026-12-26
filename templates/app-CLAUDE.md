# <App name>

<One line: what the app does, who uses it.>

Laravel app built on the elgiborsolution packages. Skills: plugin `esol@elgiborsolution`
(`/esol:esol-start` first in a new session).

## Modules → packages

Keep only the rows this app uses; add the app's own modules.

| App module | Package (composer name) | Docs (installed version) |
|---|---|---|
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
events that exist there or in `vendor/<package>/src`.

## Rules

- Money and quantities: DB `decimal`, PHP bcmath numeric strings (`Money` / `Decimal` helpers,
  `bcadd`, `bccomp`). Never float, `round()`, or `==` on amounts.
- Permissions: `Module.Resource.Action` (three PascalCase segments) in a config `permissions` key;
  routes guarded with `can:`; run `php artisan authentication:sync-permissions` after adding names.
- Tenant from the authenticated user / package resolver, never from the `X-Tenant` header or request body.
- Webhooks: verify signature first, unique external reference, repeat = no-op; listeners idempotent.
- WhatsApp: schedule `whatsapp:broadcast-run` every minute (also re-dispatches broadcast messages stuck in
  `queued` after `whatsapp.broadcast.stuck_after_minutes`, default 30).
- Payments: the app writes its own journal in a queued listener on the paid event (no bridge package):
  `journalByMapping()` with a stable `idempotency_key` from the bank transaction id, outside any outer
  `DB::transaction`. BRI QRIS: `QrisPaymentPaid`; BNI: `BniBillingPaid`.
- Posted journals / inventory documents are immutable: correct with `reverse()`.
- Released migrations are never edited: new migration with `Schema::hasTable` / `hasColumn` guards.
- Publish-only package migrations (bni, bri, chatwoot): `vendor:publish --tag=<pkg>-migrations`
  after every upgrade.
- laravel-botpress: publish `botpress-migrations` once; never re-publish (duplicates break `migrate`).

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
