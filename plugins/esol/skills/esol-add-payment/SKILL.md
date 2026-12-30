---
name: esol-add-payment
description: Wire bank payments into a Laravel app with elgibor-solution/laravel-payment-bni (BNI eCollection VA, BNI QRIS), laravel-payment-bri (BRIVA SNAP, BRI QRIS) or laravel-payment-bca (BCA SNAP VA). Use when creating virtual accounts or dynamic QRIS, configuring bank env/keys, publishing payment migrations, exposing bank callback/notify URLs, marking invoices paid from the PaymentReceived contract (BniBillingPaid / BrivaPaymentPaid / QrisPaymentPaid), posting the payment journal to laravel-accounting with idempotencyKey(), making callbacks idempotent on retries, or testing payments with BniFake/BniCallback, BriFake/BriCallback and BcaFake.
---

# Add a bank payment channel

Read `vendor/elgibor-solution/laravel-payment-<bank>/AGENTS.md` first, and `docs/openapi.json` (BNI, BRI)
for exact callback request/response shapes. Bank details:
[bni.md](bni.md), [bri.md](bri.md), [bca.md](bca.md).

Versions: laravel-payment-bni ^3.0, laravel-payment-bri ^4.0, laravel-payment-bca ^2.4 (all on
`elgibor-solution/laravel-support` ^1.1, PHP ^8.3). Coming from bni 2.x / bri 3.x: read the package `UPGRADE.md`
(renamed/removed events, `routes` config).

**There is no payment → accounting bridge package.** The package marks its own bill paid and fires an
event implementing `ElgiborSolution\Support\Payments\PaymentReceived`; your app marks the invoice paid and
writes the journal in ONE listener on that interface (step 5).

## 1. Pick the package

| Channel | Package | Create bill | Paid event (implements `PaymentReceived`) |
|---|---|---|---|
| BNI VA | laravel-payment-bni | `BniVaClient::createVa()` | `ESolution\BNIPayment\Events\BniBillingPaid` (`channel()` `va`) |
| BNI QRIS | laravel-payment-bni | `BniQrisClient::generateQr()` | `BniBillingPaid` (`channel()` `qris`) |
| BRIVA (SNAP) | laravel-payment-bri | `BrivaSnapClient::createVa()` | `ESolution\BriPayments\Events\BrivaPaymentPaid` (single-tenant and tenant routes) |
| BRI QRIS | laravel-payment-bri | `QrisMultiTenantClient::generateQr()` | `ESolution\BriPayments\Events\QrisPaymentPaid` |
| BCA VA | laravel-payment-bca | outbound client only | none in this release: your own endpoint + your own event |

## 2. Install, config, migrations

```bash
composer require elgibor-solution/laravel-payment-bni      # or -bri / -bca
php artisan bni:install                                    # bri:install / bca:install
php artisan migrate
```

`<bank>:install` publishes the config (`bni-config` / `bri-config` / `bca-config`) and the publish-only migrations
(`bni-migrations` / `bri-migrations`; BCA has none), keeps files that already exist (`--force` overwrites), never
migrates and prints the remaining steps (env keys, `bri_clients` row, listener). BNI and BRI migrations are
**publish-only**: `migrate` alone creates nothing. Re-run the install command (or `vendor:publish --tag=<bank>-migrations`)
after every upgrade that adds a migration. Under stancl/tenancy: BNI initializes a tenant only on the QRIS routes
`/api/bni/{tenantId}/snap/...`; `/bni/va/callback`, `/bni/va/payment-notification`, `/bni/qris/callback` and
`bni:reconcile` use the central/default connection, so VA bills must live there (migrate tenant DBs too only
for tenant QRIS). BRI tables live on the central DB (`migrate --database=<central>`, `BRI_DB_CONNECTION`).

Put secrets only in `.env` (names in each bank file). Never log them, never put them in responses.

## 3. Create the bill (store your reference first)

1. Create your invoice/payment-request row with a unique reference (e.g. `INV-2026-0001`) and the
   amount as a decimal string.
2. Call the bank client with that reference (BNI `trx_id` / `partnerReferenceNo`, BRI `trxId` /
   `partnerReferenceNo`). The package mirrors the bill in its own table, which its callback uses for the
   amount check.
3. Return VA number / QR content to the payer. Amounts are strings (`'150000'`, `'15000.00'`).

## 4. Callback routes (already registered by the package)

Route config (BNI, BRI; BCA has no routes) is `<bank>.routes` = `enabled`, `prefix` (default `''`), `webhook_middleware` (default `['api']`);
BRI adds `routes.endpoints.<name>.{enabled,uri}`. An override of `routes` must keep `prefix`, or the app throws
`LegacyConfigException`. The envelope (`ELGIBOR_RESPONSE_ENVELOPE`) never changes callback replies (bank formats).

- Give the bank the package URL (BNI `/bni/va/callback`, `/bni/qris/callback`; BRI
  `bri/snap/v1.0/transfer-va/notify-payment-intrabank`, `bri/qris/notify`, plus the B2B token route).
- Do **not** add `auth:api` or `can:` to them; they authenticate by signature/encryption + timestamp
  before any side effect, and are idempotent on a unique external reference (repeat = 200 no-op).
- Keep mock/helper routes off in production (`BNI_MOCK_ROUTES`, `BRI_SIGNATURE_HELPER` unset).

## 5. Listener: journal + mark paid, exactly once

Paid events fire **once** per signature-verified, first-time settlement, after the package committed its
idempotency row. A sync listener that throws is not called again (the bank's retry is a duplicate), so use a queued
listener (`ShouldQueue`) with retries on `PaymentReceived`, and make every step idempotent:

1. Journal with `idempotency_key` = `$payment->idempotencyKey()` (`{provider}:{channel}:{tenant}:{reference}`,
   parts rawurlencoded, sha256 form above 191 chars; laravel-accounting dedupes on it). A retry returns the
   original journal and writes nothing, even after the period closed. accounting ^5 also hashes the payload: the
   same key with a different payload is 409 `IDEMPOTENCY_KEY_REUSED`, so build the payload only from the event
   getters (no `now()`).
2. **Do not wrap `journalByMapping()` in your own `DB::transaction`.** Outside a caller transaction a concurrent
   duplicate resolves to the winner; inside one it may throw
   `ESolution\LaravelAccounting\Exceptions\DuplicateJournalException` (409, retry after the transaction ends).
3. Then mark the invoice paid in a short transaction with a row lock; already paid = no-op.

Use only the getters: they are plain values captured at settle time, so a queued run never re-reads package
models. `amount()` is a 2-decimal string, `verified()` is false only when the package accepted an unbilled payment
(BRI `require_stored_bill=false`), `tenant()` is never `''`/`'default'`, `paidAt()` is a `DateTimeImmutable`.

```php
namespace App\Listeners;

use App\Models\Invoice;
use ElgiborSolution\Support\Payments\PaymentReceived;
use ESolution\LaravelAccounting\Facades\Accounting;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Support\Facades\DB;

// AppServiceProvider::boot(): Event::listen(PaymentReceived::class, RecordPayment::class);
class RecordPayment implements ShouldQueue
{
    public int $tries = 5;
    public array $backoff = [10, 60, 300];

    public function handle(PaymentReceived $payment): void
    {
        $invoice = Invoice::where('payment_reference', $payment->reference())->first(); // map bank reference -> invoice
        if (! $invoice || (! $payment->verified() && bccomp($payment->amount(), (string) $invoice->total, 2) !== 0)) {
            return; // unknown or unverified mismatch: route to manual review
        }

        // 1. idempotent journal, no outer transaction
        $journal = Accounting::journal()->journalByMapping([
            'idempotency_key' => $payment->idempotencyKey(),
            'service_code'    => 'CUSTOMER_RECEIVABLE_PAYMENT',
            'trx_date'        => $payment->paidAt()->format('Y-m-d'),
            'source_type'     => 'invoice',
            'source_id'       => (string) $invoice->id,
            'reference_no'    => $payment->reference(),
            'items' => [
                ['mapping_key' => 'receivable_payment_cash_d', 'amount' => $payment->amount(),     // role bank, dynamic
                 'account_id' => Accounting::roles()->resolve("bank_{$payment->provider()}")],    // app role; null = default bank
                ['mapping_key' => 'receivable_payment_ar_k', 'amount' => $payment->amount()],
            ],
        ]);

        // 2. idempotent status change
        DB::transaction(function () use ($invoice, $journal) {
            $locked = Invoice::whereKey($invoice->id)->lockForUpdate()->first();
            if ($locked->status === 'paid') {
                return;
            }
            $locked->update(['status' => 'paid', 'journal_id' => $journal->id]);
        });
    }
}
```

- `reference()` per bank: BNI `trx_id` (your invoice reference); BRIVA `"{virtualAccountNo without spaces}:{paymentRequestId or X-EXTERNAL-ID}"`
  (find the invoice through the paid `BriVaPaymentLog`, [bri.md](bri.md)); BRI QRIS `originalReferenceNo`. BCA has
  no event: build your own stable key, e.g. `bca:{paymentRequestId}`.
- The mapping keys above are from the seeded `CUSTOMER_RECEIVABLE_PAYMENT` service (laravel-accounting ^5: D role
  `bank`, K role `piutang_usaha`); check them with `GET services` before use. One GL account per bank: declare app
  roles (`bank_bni`, `bank_bri`) in `config/accounting.php` `roles.extra`, map them with `PUT account-roles/{role}`;
  never put account ids or codes in config. Customer withheld PPh 23 on payment: use
  `Accounting::taxPosting()->customerPaymentWithholding([...])` instead (skill `esol-accounting`).
- If you must journal inside your own transaction, catch `DuplicateJournalException` and let the queued job
  retry (`$this->release(30)` or rethrow); the retry then returns the existing journal.
- Compare amounts with `bccomp($paid, $invoice->total, 2)`, never `==` on floats. BNI/BRI already
  reject amount mismatches (BNI fires `BniPaymentMismatch` instead of paid; amounts with a non-zero third decimal
  are a mismatch / rejected).
- Installment bills (BNI `billing_type` `i`): partial payments fire nothing; `BniBillingPaid` fires once when the
  cumulative total reaches `trx_amount` (`amount()` = cumulative total). Open (`o`) and min/max bills fire on the
  first accepted payment only; reconcile later payments from BNI reports. `BniVaNotificationReceived` (renamed from
  `BniPaymentReceived`) fires for every verified VA notification **before** settlement: never treat it as paid.
- Tenancy: `tenant()` is the tenant route value (BNI tenant QRIS route, BRI `{tenant}` routes), null on central
  routes. A queued listener has no request user: wrap tenant-aware calls in
  `app(\ElgiborSolution\Support\Tenancy\TenantResolver::class)->runAs($payment->tenant(), fn () => ...)`, and
  initialize stancl yourself if the journal lives in a tenant DB.
- Laravel matches listeners by class or interface: listening to `PaymentReceived` covers every bank; listeners on
  the removed BRI classes (`BrivaPaymentNotified`, `BrivaPaymentTenantNotified`, `QrisPaymentTenantNotified`) or
  `BniPaymentReceived` never fire.

## 6. Tests

Use the package fakes (bni ≥ 2.4.0, bri ≥ 3.4.0, bca ≥ 2.3.0), never the real bank host or hand-rolled
signatures/encryption. The `fake()` calls throw `LogicException` outside the `testing` environment. Call
`Http::preventStrayRequests()` (e.g. in `TestCase::setUp()`).

- Outbound: `BniFake::fake()` / `BriFake::fake()` / `BcaFake::fake()` stub only the bank host, verify the
  package's signatures like the bank, and expose assertions (`assertVaCreated`, `assertQrGenerated`,
  `assertPaymentSent`, ...) and `failNext(...)` for errors/timeouts. Details in each bank file.
- Inbound: `BniCallback::vaPaid($billing)` / `qrisPaid($billing)`, `BriCallback::brivaPaid($log)` /
  `qrisPaid($log)` build the bank's signed request; `->send($this)` posts it. Send the same builder twice for a
  redelivery; tamper the `toRequest()` body/headers for the bad-signature case. Assert the paid event fired once
  (`Event::fake([BniBillingPaid::class])`, `Event::assertDispatchedTimes(..., 1)`, and the contract:
  `Event::assertDispatched(BniBillingPaid::class, fn (PaymentReceived $p) => $p->amount() === '15000.00')`) or,
  end to end, that your queued listener on `PaymentReceived` ran once (sync queue in tests).
- Listener: call it twice for the same event (`(new RecordPayment)->handle(new BniBillingPaid($billing, null, 'va'))`)
  and assert one `JournalEntry` (same `idempotency_key`), invoice paid; or without a ledger DB,
  `Accounting::fake()` + `Accounting::assertJournalPosted('CUSTOMER_RECEIVABLE_PAYMENT')`. Also test unknown invoice and, for BRI,
  `verified() === false`.
- laravel-starter has the full pattern in `tests/Feature/Examples/PaymentPaidListenerTest.php`.

## Pitfalls

- Listening to `BniVaNotificationReceived` (ex `BniPaymentReceived`) instead of `PaymentReceived` /
  `BniBillingPaid` (received ≠ settled).
- Listening to BRI `QrisPaymentNotified` for fulfilment: it also fires for non-`00` statuses. Use
  `PaymentReceived` / `QrisPaymentPaid` (or at least `$event->isPaid()`).
- Reading `$event->billing` / `$event->payload` in a queued listener instead of the getters (snapshot values).
- Listeners still on removed classes (`BrivaPaymentNotified`, `BrivaPaymentTenantNotified`,
  `QrisPaymentTenantNotified`, `BniPaymentReceived`): they silently never fire after the upgrade.
- Using BRI `QrisClient` / Non-SNAP `BrivaClient` and expecting notify to find the bill: only
  `QrisMultiTenantClient` and `BrivaSnapClient` write the bill logs the notify routes match.
- Retrying BCA `payment()` on timeout: check `paymentStatus()` first.
- Journal calls without `idempotency_key`, or wrapped in an outer `DB::transaction`.
- Float amounts anywhere (`(float)`, `round()`, JSON numbers you then do math on).
- Multi-tenant BNI: the tenant QRIS notify route sets `tenant()` (bill in the tenant DB); `queryPayment()` and
  `bni:reconcile` take the tenant from `TenantResolver::current()` (initialized stancl tenant or `runAs()`), so run
  them per tenant. A `ShouldQueue` listener needs tenancy initialized in the job (stancl queue bootstrapper) or must
  run sync. VA callbacks are central-only (`tenant()` null).
- A published 2.x/3.x bank config whose `routes` array lacks `prefix`, or `BRI_SNAP_PRIVATE_KEY_PATH` still set:
  `LegacyConfigException` at boot. Fix as the message says (`<bank>:install` only warns, so it can republish).
