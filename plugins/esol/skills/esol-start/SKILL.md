---
name: esol-start
description: Orient in a Laravel app that uses elgiborsolution / elgibor-solution / e-solution packages (laravel-authentication, laravel-accounting, laravel-inventory, laravel-approval-flow, laravel-form-builder, laravel-report-builder, laravel-payment-bni/bri/bca, laravel-whatsapp-meta, laravel-email, laravel-chatwoot, laravel-botpress, laravel-delivery-gosend, laravel-2fa, laravel-database-encryption, laravel-loki-logging). Use at the start of any task in such an app, when choosing which package covers a need (journals, stock, approvals, VA/QRIS, WhatsApp, email, roles/permissions), before writing code against a package API, or after installing a package (permission sync).
---

# Start here: apps on the elgiborsolution packages

## 1. Find what is installed

```bash
composer show | grep -E 'elgibor-solution/|e-solution/'
ls vendor/elgibor-solution vendor/e-solution 2>/dev/null
```

## 2. Read the package's own docs before coding

Every package ships `AGENTS.md` (install, public API, routes + abilities, config, permissions,
events, testing, invariants) and `llms.txt`. Read the copy that matches the **installed** version:

```bash
cat vendor/<composer-name>/AGENTS.md      # e.g. vendor/elgibor-solution/laravel-accounting/AGENTS.md
```

For HTTP routes, read `vendor/<composer-name>/docs/openapi.json` (OpenAPI 3.1): exact request bodies,
responses, auth and the required ability per operation in `x-permission`. Shipped by laravel-approval-flow, laravel-auth, laravel-2fa, laravel-form-builder, laravel-report-builder, laravel-payment-bni, laravel-payment-bri, laravel-whatsapp, laravel-chatwoot, laravel-botpress, laravel-delivery-gosend, laravel-email;
not (yet) by accounting, inventory, bca, database-encryption, loki-logging. Don't guess payloads or abilities.

```bash
jq '.paths | to_entries[] | {path: .key, ops: (.value | map_values(.["x-permission"]?))}' vendor/<composer-name>/docs/openapi.json
```

Only use classes, methods, config keys, commands and events that appear there or in
`vendor/<composer-name>/src`. If something is not there, it does not exist: do not invent it.
Full package map with permissions and gotchas: [packages.md](packages.md).

## 3. Which package for which need

| Need | Repo | Composer name |
|---|---|---|
| Login (Passport), roles, `Module.Resource.Action` permissions | laravel-auth | `elgibor-solution/laravel-authentication` |
| Second factor (TOTP, email/SMS/WA codes) | laravel-2fa | `elgibor-solution/laravel-2fa` |
| Chart of accounts, journals, closing, financial reports | laravel-accounting | `elgibor-solution/laravel-accounting` |
| Stock, costing, reservations, transfers, stock card | laravel-inventory | `elgibor-solution/laravel-inventory` |
| Multi-step approvals (rules, workflows, delegation, SLA) | laravel-approval-flow | `e-solution/laravel-approval-flow` |
| Config-driven data sources, generated CRUD APIs, forms, imports | laravel-form-builder | `elgibor-solution/laravel-form-builder` |
| Reports (HTML/JSON/CSV/PDF/XLSX), schedules | laravel-report-builder | `elgibor-solution/laravel-report-builder` |
| Encrypted model attributes + search | laravel-database-encryption | `elgibor-solution/laravel-database-encryption` |
| BNI VA (eCollection) + QRIS | laravel-payment-bni | `elgibor-solution/laravel-payment-bni` |
| BRI BRIVA + QRIS | laravel-payment-bri | `elgibor-solution/laravel-payment-bri` |
| BCA SNAP VA (outbound client only) | laravel-payment-bca | `elgibor-solution/laravel-payment-bca` |
| WhatsApp Cloud API, templates, broadcasts, OTP tokens | laravel-whatsapp | `elgibor-solution/laravel-whatsapp-meta` |
| Broadcast email over SendGrid | laravel-email | `elgibor-solution/laravel-email` |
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
php artisan migrate
php artisan authentication:sync-permissions --dry-run   # see what would be created
php artisan authentication:sync-permissions             # create missing permission rows
```

`sync-permissions` (laravel-authentication) collects `authentication.permissions`, any names you
pass on the CLI, and the `permissions` key of **every** top-level config (nested arrays flattened),
unless `authentication.permission_discovery` is `false`. It only adds rows; it never edits or deletes.
Discovered names that are not `Module.Resource.Action` are skipped with a warning; an invalid name in
`authentication.permissions` or on the CLI makes the whole command fail and create nothing.

Publish-only migrations (`migrate` alone does nothing): laravel-payment-bni (`--tag=bni-migrations`),
laravel-payment-bri (`--tag=bri-migrations`), laravel-chatwoot (`--tag=chatwoot-migrations`, only for `config_source=database`),
laravel-botpress (`--tag=botpress-migrations`). Re-publish bni/bri/chatwoot after every upgrade that adds a
migration. **Botpress: publish once, never re-publish** (each publish writes new timestamped copies without
`hasTable` guards, so `migrate` then fails on existing tables).

## 5. Rules (apply to all app code)

1. **Money and quantities are bcmath numeric strings, never float.** DB columns `decimal`.
   Use `ESolution\LaravelAccounting\Support\Money` (`of`, `add`, `sub`, `cmp`, `isZero`, `sum`,
   scale 2) or `ESolution\Inventory\Support\Decimal` (scale 6). Never `(float)`, `round()`,
   `floatval`, `+`/`*` on amounts. Send amounts to bank APIs as strings (`'150000.00'`).
2. **Permissions are exactly three PascalCase segments** `Module.Resource.Action`
   (`Sales.Orders.Create`, `Accounting.Journals.Reverse`). Put them in your config under a
   `permissions` key, guard routes with `->middleware('can:...')` or `Gate::authorize(...)`.
   laravel-authentication's `Gate::before` grants any such ability the user's active role has.
3. **Tenant comes from a resolver / the authenticated user, never a raw `X-Tenant` header.**
   approval-flow: `IdentityResolver`; accounting: `accounting-tenant-access` Gate;
   form-builder: `datasources.select-tenant` Gate; report-builder: `security.tenant_resolver`.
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

## 6. Next skill

- New CRUD/business module → `esol-new-module`
- Bank VA / QRIS → `esol-add-payment`
- Stock documents → `esol-inventory-flow`
- Reviewing a diff → `esol-review`
- Releasing a package → `esol-release`
