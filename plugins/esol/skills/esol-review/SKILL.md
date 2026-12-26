---
name: esol-review
description: Review a diff, branch or PR in a Laravel app or package of the elgiborsolution ecosystem (laravel-accounting, laravel-inventory, laravel-approval-flow, laravel-payment-bni/bri/bca, laravel-authentication, builders, messaging). Use when asked to review code, check a PR before merge, or audit a change for money/float bugs, Module.Resource.Action permission gaps, tenant isolation, raw SQL from input, webhook signature and idempotency, migration safety (rerun-safe, never edit released migrations), CHANGELOG/semver, and missing tests. Produces a findings list with file:line.
argument-hint: "[base-ref or PR branch]"
---

# Review checklist (apps and packages)

## 1. Get the diff and context

Base ref: `$ARGUMENTS` if given, else `origin/main` (loki package: `origin/master`).

```bash
git fetch origin
git diff --stat <base>...HEAD
git diff <base>...HEAD
```

Read the touched files fully, not just hunks. For any package API the diff calls, confirm it exists in
`vendor/<package>/src` or the package `AGENTS.md`; for package HTTP calls, compare against
`vendor/<package>/docs/openapi.json` (invented methods, config keys, payload fields are a finding).

## 2. Checks

**Money and quantities**
- `float`, `(float)`, `floatval`, `round(`, `number_format` for math, `+ - * /` on amounts, `==` on amounts.
- Casts: `'decimal:2'` (string), never `'float'`/`'double'`. Columns `decimal`, not `float`/`double`.
- Comparisons `bccomp`, sums `bcadd` / `Money::sum` / `Decimal::sum`. Amounts to banks as strings.

**Permissions**
- Every write/admin route has `can:<Module.Resource.Action>` or `Gate::authorize`. Unguarded = finding.
- Exactly three PascalCase segments. Names read from the `permissions` config key, not hard-coded.
- New names → README/AGENTS list + `authentication:sync-permissions` note (packages) or config entry (apps).

**Tenancy**
- Tenant from the authenticated user / resolver, never `$request->header('X-Tenant')` or request body.
- Every query on tenant data scoped; route-model binding can't load another tenant's record.
- No `tenancy()->initialize()` from raw input in controllers.

**SQL from input**
- `whereRaw`, `selectRaw`, `orderByRaw`, `havingRaw`, `DB::raw`, `DB::statement` with request data.
- Sort/filter/column names only from an allow-list. Values always bound.

**Webhooks / callbacks / payments**
- Signature verified (timing-safe `hash_equals`, timestamp window) **before** any DB write or event.
- Idempotent: unique external reference; repeat = no-op success; event fired once, after commit.
- Amount checked against the stored bill with bcmath before marking paid.
- App journals: listener keyed on the payment reference with a unique row; no payment→accounting bridge
  assumed. BRI QRIS uses `QrisPaymentPaid` (and checks `billVerified`), not `QrisPaymentNotified`; BNI uses
  `BniBillingPaid`. Fulfilment listeners on paid events are queued (`ShouldQueue`): paid events fire once.
- Outbound HTTP has timeouts; non-idempotent calls (BCA `payment()`, bookings) never retried.
- Apps with laravel-whatsapp-meta schedule `whatsapp:broadcast-run` every minute (≥ 2.4.0 it also re-dispatches
  stuck `queued` broadcast messages after `broadcast.stuck_after_minutes`).
- Secrets/tokens never logged or returned.

**Ledger integrity**
- No update/delete of posted journals or inventory documents; corrections by `reverse()`.
- No query-builder mass writes to `acc_*` / `inv_*`.
- Journal writes from retryable sources (webhooks, queued listeners, jobs, commands) carry `idempotency_key`
  (stable per external event, e.g. `bni:<trx_id>`), and `journalByMapping()` is not wrapped in an outer
  `DB::transaction` unless `DuplicateJournalException` is handled.
- Multi-step writes in `DB::transaction` with `lockForUpdate` on the row being checked.

**Migrations**
- A migration file that exists on `origin/main` (or in a released tag) was modified: `git diff --name-status
  origin/main...HEAD -- database/migrations` showing `M` = finding (must be a new migration).
- New migrations rerun-safe (`Schema::hasTable` / `hasColumn` guards), no `Schema::hasForeignKey` (not in Laravel 12 / early 13),
  never delete user data, `down()` present.
- Packages with publish-only migrations (bni, bri, botpress, chatwoot): publish tag covers the new file.
- Apps: no re-published botpress migrations (duplicate timestamped copies break `migrate`).

**Package-only**
- `CHANGELOG.md` entry (Keep a Changelog, dated section). Breaking change (removed/renamed public method,
  config key, route, event payload, column) → next major, with README "Upgrading".
- README / `AGENTS.md` / `llms.txt` updated when behaviour, config, routes, permissions or events change.
- Routes/controllers/validation changed → `docs/openapi.json` regenerated (`composer openapi`, `composer openapi:check` green).
- Config keys: email is `esolution_email` (not `laravel_email`); encryption `laravelDatabaseEncryption`, loki `l3` unchanged.
- `composer validate --strict` and `composer audit` still pass.

**Tests**
- Each behaviour change has a test; security fixes have a test that fails on the old code.
- Risky paths covered: 403 without ability, other tenant, bad signature, replay, amount mismatch, decimals.
- No `->skip()`, `markTestSkipped`, `.only`, commented-out asserts, or tests that assert nothing.
- App tests should call `Http::preventStrayRequests()` (once in `TestCase::setUp()` is enough).
- Flag app tests that hit real provider hosts (bank, Graph API, SendGrid, GoSend, Loki URLs without a fake) or
  hand-roll signatures/encryption (`openssl_sign`, `hash_hmac`, `BniEnc::encrypt`, `SnapSignature`, custom
  `MailManager` doubles, `Http::fake` of a provider host) where a package fake/builder exists: `BniFake`/`BniCallback`
  (bni ≥ 2.4.0), `BriFake`/`BriCallback` (bri ≥ 3.4.0), `BcaFake` (bca ≥ 2.3.0), `WhatsAppFake`/`WhatsAppWebhook`
  (whatsapp ≥ 2.4.0), `GoSendFake`/`GoSendWebhook` (gosend ≥ 2.2.0), `SendGridFake`/`SendGridWebhook`
  (email ≥ 2.4.0), `LokiFake` (loki ≥ 2.3.0). Severity `minor`; `major` if the test can reach a real host.
- Fakes are test-only (they throw outside `APP_ENV=testing`): a `*Fake::fake()` or `*Callback`/`*Webhook` builder
  in `app/`, `routes/`, seeders or commands is a finding.

## 3. Output format

One line per finding, most severe first:

```
[severity] path/to/file.php:123 — problem. Fix: concrete change.
```

Severity: `blocker` (security, money, data loss, ledger integrity, broken migration), `major` (missing
permission/tenant scope/test on risky path, breaking change without major bump), `minor` (docs, CHANGELOG,
naming). Then a short "Verified OK" list of checks that passed, and "Not checked" for anything you could
not verify (e.g. tests not run). Do not pad with style nits.
