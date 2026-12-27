---
name: esol-review
description: Review a diff, branch or PR in a Laravel app or package of the elgiborsolution ecosystem (laravel-accounting, laravel-inventory, laravel-approval-flow, laravel-payment-bni/bri/bca, laravel-authentication, builders, messaging). Use when asked to review code, check a PR before merge, or audit a change for money/float bugs, Module.Resource.Action permission gaps, tenant isolation, hand-rolled document numbering / public-disk uploads / invoice PDFs / WhatsApp-email glue that a package already covers, raw SQL from input, webhook signature and idempotency, migration safety (rerun-safe, never edit released migrations), CHANGELOG/semver, and missing tests. Produces a findings list with file:line.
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
- Tenant from `ElgiborSolution\Support\Tenancy\TenantResolver` (`current()`, `forUser()`), never
  `$request->header('X-Tenant')` or the request body read directly. A tenant id from input passes `allows()`.
- Cross-tenant access goes through ONE Gate `elgibor.tenant-access` (`fn ($user, string $tenantId)`, key string).
  Defining it replaces the own-tenant rule (`TenantResolver::allows()` then asks only the Gate): a Gate that does not
  also return true for the user's own tenant locks users out of their own tenant: finding (major).
  Leftover Gates `accounting-tenant-access` / `datasources.select-tenant`, or config `tenant_attribute` /
  `user_tenant_attribute` / `security.tenant_resolver`, are dead code after the majors: finding.
- Jobs, queued listeners, schedules and commands name their tenant with `runAs($tenantId, ...)` (there is no request
  user; the auth guard's user is never used). `TenantResolver` injected into a singleton = finding (it is scoped).
- `elgibor.trusted_tenant` request attribute set only by the app's own service-auth middleware, never from input.
- Every query on tenant data scoped; route-model binding can't load another tenant's record.
- No `tenancy()->initialize()` from raw input in controllers.

**SQL from input**
- `whereRaw`, `selectRaw`, `orderByRaw`, `havingRaw`, `DB::raw`, `DB::statement` with request data.
- Sort/filter/column names only from an allow-list. Values always bound.

**Webhooks / callbacks / payments**
- Signature verified (timing-safe `hash_equals`, timestamp window) **before** any DB write or event.
- Idempotent: unique external reference; repeat = no-op success; event fired once, after commit.
- Amount checked against the stored bill with bcmath before marking paid.
- App journals: one queued listener on `ElgiborSolution\Support\Payments\PaymentReceived` keyed on
  `idempotencyKey()`; no payment→accounting bridge assumed. It uses the getters (`amount()`, `verified()`,
  `tenant()`), not `$event->billing` / raw payload math, and handles `verified() === false`. Not
  `QrisPaymentNotified` or `BniVaNotificationReceived` (notifications, not settlements). Listeners on removed
  classes (`BrivaPaymentNotified`, `BrivaPaymentTenantNotified`, `QrisPaymentTenantNotified`, `BniPaymentReceived`)
  or string events (`'approval.completed'`, `'whatsapp.token.verified'`) never fire: finding (major).
  Fulfilment listeners on paid events are queued (`ShouldQueue`): paid events fire once.
- Outbound HTTP has timeouts; non-idempotent calls (BCA `payment()`, bookings) never retried.
- Apps with laravel-whatsapp-meta schedule `whatsapp:broadcast-run` every minute (≥ 2.4.0 it also re-dispatches
  stuck `queued` broadcast messages after `broadcast.stuck_after_minutes`).
- Secrets/tokens never logged or returned.

**Hand-rolling what a package does (apps)**
- Document numbers built with `max(...) + 1`, `count() + 1`, `->latest()->value('number')`, `orderByDesc('id')->first()`
  + increment, a hand-made counter table, `Cache::increment`, or `lockForUpdate` on a "last number" row: finding (major,
  duplicates under concurrency). Fix: `ElgiborSolution\Support\Numbering\Sequence::next($format, date: Carbon::parse($date))` inside the
  saving `DB::transaction` (laravel-support ^1.2). `Sequence::next()` outside a transaction, or in a job without
  `tenant:` / `runAs()` in a multi-tenant app (shared `''` series): finding. Tests pass either way under
  `RefreshDatabase`, so check the call site. Slow work (PDF render, HTTP, notifications) inside the numbering
  transaction holds the counter lock: minor, move it after commit. A `unique(['tenant_id', 'number'])` with a nullable
  `tenant_id` (NULLs are distinct) or a global `unique('number')` in a multi-tenant app: finding. Inventory documents:
  `inventory.numbering.enabled`.
- Uploads stored on the `public` disk (`->store(..., 'public')`, `Storage::disk('public')`, `storePublicly`,
  `Storage::url()` links), a disk with `'visibility' => 'public'`, a client filename in a storage path, or a download
  controller that streams `Storage::get()` / `response()->download()` without tenant + authorization checks: finding
  (blocker when it is tenant data). Fix: `HasAttachments` + `attach()`, downloads via `AttachmentManager::temporaryUrl()`.
  With laravel-attachments: the Gate `attachments.view` must exist and check tenant + `can('view', $a->attachable)`.
  A Gate returning `true` for everyone, an uploader-only Gate, or an `uploaded_by === $user` fallback (users who lost
  access to the record keep its files) = major. `attachments.attachables` entries need an `attachments.create` Gate
  that checks the record.
- Invoice / receipt / quotation / delivery note / PO PDFs from hand-built Blade + `Dompdf` / `Pdf::loadView`, or a
  hand-written terbilang / IDR formatter: finding (minor; major if dompdf runs with remote or PHP enabled, or renders
  tenant-supplied Blade). Fix: `ElgiborSolution\Documents\Facades\Documents::make($type, $data)`.
- Notifying people through `WhatsApp::sendText()` / `sendTemplate()`, `WhatsAppService`, the SendGrid SDK, `Mail::raw()`
  or a custom notification channel for these providers: finding (minor). Fix: a queued `Notification` with
  channels `whatsapp` / `esolution-email`. A queued WhatsApp notification in a multi-tenant app without
  `->tenant(...)` on the `WhatsAppMessage`, or a notification that is not `ShouldQueue`: finding (major / minor).
- Menu config items without a `can:` guard on the target route, or menu visibility treated as authorization: finding.
  New `menu` config keys need `authentication:sync-menu` in the deploy / seeder.

**Ledger integrity**
- No update/delete of posted journals or inventory documents; corrections by `reverse()`.
- No query-builder mass writes to `acc_*` / `inv_*`.
- Journal writes from retryable sources (webhooks, queued listeners, jobs, commands) carry `idempotency_key`
  (stable per external event, e.g. `$payment->idempotencyKey()`), and `journalByMapping()` is not wrapped in an outer
  `DB::transaction` unless `DuplicateJournalException` is handled.
- Multi-step writes in `DB::transaction` with `lockForUpdate` on the row being checked.

**Migrations**
- A migration file that exists on `origin/main` (or in a released tag) was modified: `git diff --name-status
  origin/main...HEAD -- database/migrations` showing `M` = finding (must be a new migration).
- New migrations rerun-safe (`Schema::hasTable` / `hasColumn` guards), no `Schema::hasForeignKey` (not in Laravel 12 / early 13),
  never delete user data, `down()` present.
- Packages with publish-only migrations (bni, bri, botpress, chatwoot): publish tag covers the new file.

**Config, routes, responses (apps)**
- Published package configs: removed/renamed keys (`config/l3.php`, `config/laravelDatabaseEncryption.php`,
  `config/laravel_email.php`, a `routes` array without `prefix`, `route`/`tenancy` in accounting, `routes.api` in
  report-builder) throw `LegacyConfigException`; removed env vars (`ACCOUNTING_TENANCY_REQUIRE_GATE`,
  `ADVANCED_REPORTS_API_ROUTES`, `BRI_SNAP_PRIVATE_KEY_PATH`, `WHATSAPP_TENANT_ATTRIBUTE`) too. Finding (blocker if
  it ships). Prefer small override files over full published copies.
- Package routes changed through `<key>.routes.{enabled,prefix,middleware}`, not by re-registering package routes;
  security middleware (signatures, `can:`) is never removed via config.
- `ELGIBOR_RESPONSE_ENVELOPE` is one app-wide switch: a diff flipping it must update clients and tests. App code
  that builds envelope arrays by hand instead of `ApiResponse::*` = minor.
- Install steps use `<pkg>:install` (or the documented publish tags), and `authentication:install`, not the removed
  `elgibor-auth:install`.

**Package-only**
- `CHANGELOG.md` entry (Keep a Changelog, dated section). Breaking change (removed/renamed public method,
  config key, route, event payload, column) → next major, with README "Upgrading".
- README / `AGENTS.md` / `llms.txt` updated when behaviour, config, routes, permissions or events change.
- Routes/controllers/validation changed → `docs/openapi.json` regenerated (`composer openapi`, `composer openapi:check` green).
- Config keys: email `esolution_email`, encryption `database-encryption`, loki `loki` (the old `laravel_email`,
  `laravelDatabaseEncryption`, `l3` are removed and asserted absent with `LegacyConfig::assertAbsent()`).
- Phase B invariants for package changes: dual-shape responses (`ApiResponse::enabled() ? ApiResponse::x() : legacy`,
  off mode byte-identical, both modes tested); routes via `PackageRoutes::api()` / `webhooks()` from
  `<key>.routes`; tenancy via `TenantResolver` only; removed keys in `assertAbsent()` with old defaults; the
  package's `<pkg>:install` declared with `LegacyConfig::installCommand()` when it has removed keys; class events only; bank paid events
  implement `PaymentReceived`; PHP ^8.3, illuminate ^12|^13; UPGRADE.md for every breaking change.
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
  (email ≥ 2.4.0), `LokiFake` (loki ≥ 2.3.0), `AttachmentsFake` (attachments 1.0), `DocumentsFake` (documents 1.0),
  `Sequence::fake()` (support ≥ 1.2), `MenuFake` (auth ≥ 3.1); notification channels via `WhatsAppFake` / `SendGridFake`
  `assertNotificationSent()` (whatsapp / email ≥ 3.1). Severity `minor`; `major` if the test can reach a real host.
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
