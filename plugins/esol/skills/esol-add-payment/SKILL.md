---
name: esol-add-payment
description: Wire bank payments into a Laravel app with elgibor-solution/laravel-payment-bni (BNI eCollection VA, BNI QRIS), laravel-payment-bri (BRIVA SNAP, BRI QRIS) or laravel-payment-bca (BCA SNAP VA). Use when creating virtual accounts or dynamic QRIS, configuring bank env/keys, publishing payment migrations, exposing bank callback/notify URLs, marking invoices paid from BniBillingPaid / BrivaPaymentNotified / QrisPaymentPaid, posting the payment journal to laravel-accounting, making callbacks idempotent on retries, or testing payments with BniFake/BniCallback, BriFake/BriCallback and BcaFake.
---

# Add a bank payment channel

Read `vendor/elgibor-solution/laravel-payment-<bank>/AGENTS.md` first, and `docs/openapi.json` (BNI, BRI)
for exact callback request/response shapes. Bank details:
[bni.md](bni.md), [bri.md](bri.md), [bca.md](bca.md).

**There is no payment → accounting bridge package.** The package marks its own bill paid and fires an
event; your app marks the invoice paid and writes the journal in a listener (step 5).

## 1. Pick the package

| Channel | Package | Create bill | Paid event |
|---|---|---|---|
| BNI VA | laravel-payment-bni | `BniVaClient::createVa()` | `ESolution\BNIPayment\Events\BniBillingPaid` |
| BNI QRIS | laravel-payment-bni | `BniQrisClient::generateQr()` | `BniBillingPaid` |
| BRIVA (SNAP) | laravel-payment-bri | `BrivaSnapClient::createVa()` | `ESolution\BriPayments\Events\BrivaPaymentNotified` (+ `...TenantNotified`) |
| BRI QRIS | laravel-payment-bri | `QrisMultiTenantClient::generateQr()` | `ESolution\BriPayments\Events\QrisPaymentPaid` (≥ 3.2.0; check `$event->billVerified`) |
| BCA VA | laravel-payment-bca | outbound client only | none: your own endpoint + your own event |

## 2. Install, config, migrations

```bash
composer require elgibor-solution/laravel-payment-bni      # or -bri / -bca
php artisan vendor:publish --tag=bni-config                # bri-config / bca-config
php artisan vendor:publish --tag=bni-migrations            # bri-migrations; BCA has none
php artisan migrate
```

BNI and BRI migrations are **publish-only**: `migrate` alone creates nothing. Re-publish after every
upgrade that adds a migration. Under stancl/tenancy: BNI initializes a tenant only on the QRIS routes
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

- Give the bank the package URL (BNI `/bni/va/callback`, `/bni/qris/callback`; BRI
  `bri/snap/v1.0/transfer-va/notify-payment-intrabank`, `bri/qris/notify`, plus the B2B token route).
- Do **not** add `auth:api` or `can:` to them; they authenticate by signature/encryption + timestamp
  before any side effect, and are idempotent on a unique external reference (repeat = 200 no-op).
- Keep mock/helper routes off in production (`BNI_MOCK_ROUTES`, `BRI_SIGNATURE_HELPER` unset).

## 5. Listener: journal + mark paid, exactly once

Paid events fire **once**, after the package committed its idempotency row. A sync listener that throws
is not called again (the bank's retry is a duplicate), so use a queued listener (`ShouldQueue`) with retries,
and make every step idempotent:

1. Journal with `idempotency_key` derived from the bank transaction id (laravel-accounting ≥ 3.2.0). A retry
   returns the original journal and writes nothing, even after the period closed. Requires the 3.2.0 migration
   (`acc_journal_entries.idempotency_key`): `php artisan migrate`, plus `tenants:migrate` where accounting
   lives in tenant DBs (re-publish first if you published accounting migrations).
2. **Do not wrap `journalByMapping()` in your own `DB::transaction`.** Outside a caller transaction a concurrent
   duplicate resolves to the winner; inside one it may throw
   `ESolution\LaravelAccounting\Exceptions\DuplicateJournalException` (409, retry after the transaction ends).
3. Then mark the invoice paid in a short transaction with a row lock; already paid = no-op.

```php
namespace App\Listeners;

use App\Models\Invoice;
use ESolution\BNIPayment\Events\BniBillingPaid;
use ESolution\LaravelAccounting\Facades\Accounting;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Support\Facades\DB;

class RecordBniPayment implements ShouldQueue
{
    public int $tries = 5;
    public array $backoff = [10, 60, 300];

    public function handle(BniBillingPaid $event): void
    {
        $billing = $event->billing;                       // BniBilling, paid, after commit
        $amount  = (string) $billing->payment_amount;     // decimal string; cumulative for billing_type 'i'
        $invoice = Invoice::where('number', $billing->trx_id)->firstOrFail();

        // 1. idempotent journal, no outer transaction
        $journal = Accounting::journal()->journalByMapping([
            'idempotency_key' => "bni:{$billing->trx_id}",   // stable per bank transaction, max 191 chars
            'service_code'    => 'CUSTOMER_RECEIVABLE_PAYMENT',
            'trx_date'        => ($billing->paid_at ?? now())->toDateString(),
            'source_type'     => 'invoice',
            'source_id'       => (string) $invoice->id,
            'reference_no'    => $billing->trx_id,
            'items' => [
                ['mapping_key' => 'receivable_payment_cash_d', 'amount' => $amount,
                 'account_id' => config('payments.bni.bank_account_id')],   // dynamic key: your bank account
                ['mapping_key' => 'receivable_payment_ar_k', 'amount' => $amount],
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

- The mapping keys above are from the seeded `CUSTOMER_RECEIVABLE_PAYMENT` service; check they exist in
  the app's accounting catalog (`acc_service_accounts`) before use.
- If you must journal inside your own transaction, catch `DuplicateJournalException` and let the queued job
  retry (`$this->release(30)` or rethrow); the retry then returns the existing journal.
- Compare amounts with `bccomp($paid, $invoice->total, 2)`, never `==` on floats. BNI/BRI already
  reject amount mismatches (BNI fires `BniPaymentMismatch` instead of paid).
- Installment bills (BNI `billing_type` `i`): partial payments update `payment_amount` but fire no event;
  `BniBillingPaid` fires once when fully paid, with the cumulative total in `payment_amount`. To journal each
  instalment as it arrives you'd need `BniPaymentReceived` (key `bni:{trx_id}:{payment_ntb}`), but it fires for
  every verified VA notification **before** settlement: even when no bill matches, the bill is already paid, or
  the amount is wrong. Match the `BniBilling` and check the amount yourself; prefer `BniBillingPaid`.
- `idempotency_key` per bank: BNI `bni:{$billing->trx_id}`; BRIVA
  `briva:` . `str_replace(' ', '', $p['virtualAccountNo']).':'.$p['paymentRequestId']` (fallback
  `$event->headers['X-EXTERNAL-ID']`); BRI QRIS `bri-qris:{$p['originalReferenceNo']}`; BCA `bca:{paymentRequestId}`.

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
  (`Event::fake([BniBillingPaid::class])`, `Event::assertDispatchedTimes(..., 1)`) or, end to end, that your
  queued listener ran once (sync queue in tests).
- Listener: call it twice for the same event (`(new RecordBniPayment)->handle(new BniBillingPaid($billing))`)
  and assert one `JournalEntry` (same `idempotency_key`), invoice paid. Also test unknown invoice.
- laravel-starter has the full pattern in `tests/Feature/Examples/PaymentPaidListenerTest.php`.

## Pitfalls

- Listening to `BniPaymentReceived` instead of `BniBillingPaid` (received ≠ settled).
- Listening to BRI `QrisPaymentNotified` for fulfilment: it also fires for non-`00` statuses. Use
  `QrisPaymentPaid` (or at least `$event->isPaid()`).
- Using BRI `QrisClient` / Non-SNAP `BrivaClient` and expecting notify to find the bill: only
  `QrisMultiTenantClient` and `BrivaSnapClient` write the bill logs the notify routes match.
- Retrying BCA `payment()` on timeout: check `paymentStatus()` first.
- BRI < 3.2.0: the `bri_clients` create migration dropped the table first; upgrade before re-running migrations.
- Journal calls without `idempotency_key`, or wrapped in an outer `DB::transaction`.
- Float amounts anywhere (`(float)`, `round()`, JSON numbers you then do math on).
- Multi-tenant BNI: only the tenant QRIS notify route sets `$event->tenantId` (bill in the tenant DB); a
  `ShouldQueue` listener then needs tenancy initialized in the job (stancl queue bootstrapper) or must run sync.
  VA callbacks and `bni:reconcile` are central-only (`tenantId` null).
