# BRI — elgibor-solution/laravel-payment-bri ^4.0 (`ESolution\BriPayments`)

Install: `php artisan bri:install` (config + migrations, idempotent), then `php artisan migrate`
(`--database=<central>` under tenancy).

## Env and keys

- `BRI_BASE_URL` (required, no default: `https://partner.api.bri.co.id` or
  `https://sandbox.partner.api.bri.co.id`), `BRI_CLIENT_ID`, `BRI_CLIENT_SECRET`.
- QRIS: `BRI_SNAP_PARTNER_ID`, `BRI_SNAP_MERCHANT_ID`, `BRI_SNAP_TERMINAL_ID`,
  `BRI_SNAP_PUBLIC_KEY_PATH` (verifies BRI's token-request signature, relative to `base_path()`).
- BRIVA: `BRI_BRIVA_SNAP_PUBLIC_KEY_PATH`; Non-SNAP `BRI_BRIVA_INSTITUTION_CODE`, `BRI_BRIVA_NUMBER`.
- **Outbound SNAP private key**: set `bri.common.private_key` (PEM) or `bri.common.private_key_path` in your
  published `config/bri.php`, or a `bri_clients.private_key` row. No env var maps to it;
  `BRI_SNAP_PRIVATE_KEY_PATH` (and `bri.qris.private_key_path`) were never read and throw `LegacyConfigException`
  since 4.0: remove them.
- **BRIVA SNAP** needs a `bri_clients` row (tenant or `default`) with `briva_partner_service_id`,
  `briva_partner_id`, `briva_channel_id`; there is no env fallback.
- BRIVA SNAP customer numbers use `Cache::increment`: use redis/memcached/database cache with several workers.
- Tables (central DB under tenancy, `bri.connection` / `BRI_DB_CONNECTION`): `bri_clients`,
  `bri_access_tokens`, `bri_va_payment_logs`, `bri_qris_payment_logs`, `bri_payment_notifications`.

## Create a BRIVA (SNAP) — the client the notify route matches

```php
use ESolution\BriPayments\Briva\BrivaSnapClient;

$res = (new BrivaSnapClient('default'))->createVa(
    ['virtualAccountName' => $invoice->customer_name, 'trxId' => $invoice->number, 'description' => "Invoice {$invoice->number}"],
    '150000.00',     // string amount
);
// writes bri_va_payment_logs (reff_id = trxId, status WAITING_PAYMENT on success)
```

## Create a dynamic QRIS — the client the notify route matches

```php
use ESolution\BriPayments\Qris\QrisMultiTenantClient;

$res = (new QrisMultiTenantClient('default'))->generateQr($invoice->number, '15000.00');
// writes bri_qris_payment_logs (reff_id = partnerReferenceNo)
```

`QrisClient` (singleton) and Non-SNAP `BrivaClient` do not write these logs; with
`bri.require_stored_bill = true` (default) their payments are rejected by the notify route with `4043412` (BRIVA) / `4045212` (QRIS) "Invalid Bill/Virtual Account".

## Notify routes (`bri.routes.endpoints.<name>.{enabled,uri}`, prefix `bri.routes.prefix`, `webhook_middleware` `['api']`; `auth.b2b` is added in code)

Exact bodies, headers and SNAP replies: `vendor/elgibor-solution/laravel-payment-bri/docs/openapi.json` (≥ 3.3.0).

| Default path | Auth |
|---|---|
| POST `bri/snap/v1.0/access-token/b2b`, `bri/{tenant}/snap/v1.0/access-token/b2b` | RSA `X-SIGNATURE` over `X-CLIENT-KEY\|X-TIMESTAMP` |
| POST `bri/qris/notify`, `bri/{tenant}/snap/v1.1/qr/qr-mpm-notify` | `auth.b2b` token + SNAP HMAC |
| POST `bri/snap/v1.0/transfer-va/notify-payment-intrabank`, `bri/{tenant}/snap/v1.0/transfer-va/notify-payment-intrabank` | same |

Idempotency: unique (`channel`, `tenant_id`, `reference`) in `bri_payment_notifications`; BRIVA reference
`{virtualAccountNo without spaces}:{paymentRequestId}` (header `X-EXTERNAL-ID` when the body has none),
QRIS `originalReferenceNo`. Amount must equal the stored bill (bcmath, 2 dp) or the notify is rejected and
rolled back so BRI may retry.

## Events (`ESolution\BriPayments\Events\`)

- `BrivaPaymentPaid($payload, $headers, string $reference, ?string $tenant = null, bool $billVerified = true)`:
  **the BRIVA paid event** on the single-tenant and `{tenant}` routes (replaces `BrivaPaymentNotified` +
  `BrivaPaymentTenantNotified`). Fires only for a verified, first-time payment, once, after commit.
- `QrisPaymentPaid($payload, $headers, ?string $tenant = null, bool $billVerified = true)`: **the QRIS paid
  event**. Verified `latestTransactionStatus` `00`, first-time, once, before `QrisPaymentNotified`.
- Both implement `ElgiborSolution\Support\Payments\PaymentReceived`: `provider()` `bri`, `channel()` `va`/`qris`,
  `reference()` BRIVA `"{virtualAccountNo without spaces}:{paymentRequestId or X-EXTERNAL-ID}"` / QRIS
  `originalReferenceNo`, `amount()` (`additionalInfo.paymentAmount` / `amount.value`, 2 decimals), `currency()`,
  `paidAt()`, `tenant()` (null on single-tenant routes and for `''`/`'default'`; `$tenant` keeps the raw route
  value), `verified()` = `$billVerified` (true = stored bill found, amount matched, now `PAID`; false = no stored
  bill, only with `require_stored_bill=false`, **no amount check**), `idempotencyKey()`.
- `QrisPaymentNotified($payload, $headers, ?string $tenant)`: notification event for every verified QRIS
  notification, also non-`00` statuses; `$event->isPaid()` is true only for `00`. Don't use it for fulfilment.
  (`QrisPaymentTenantNotified` is removed; `$validSignature` is gone from every event; `payload` no longer contains
  `additionalInfo.passApp`.)

Paid events are never fired again for the same payment: if a sync listener throws, the event is lost. Use
queued listeners (`ShouldQueue`) on `PaymentReceived` (SKILL.md step 5). To find your invoice from a BRI payment:

```php
use ElgiborSolution\Support\Payments\PaymentReceived;
use ESolution\BriPayments\Models\{BriQrisPaymentLog, BriVaPaymentLog};
use ESolution\BriPayments\Support\SnapNotification;   // scopeTenant(): null = rows with tenant_id null/''/'default'

public function handle(PaymentReceived $payment): void           // in a ShouldQueue listener
{
    if ($payment->provider() !== 'bri') { /* other banks */ }
    if ($payment->channel() === 'qris') {
        $reference = (string) $payment->raw()['originalPartnerReferenceNo'];   // = your partnerReferenceNo
        // stored bill: BriQrisPaymentLog::where('reff_id', $reference)->where('status', 'PAID')->latest('id')->first()
    } else {
        $va = explode(':', $payment->reference())[0];   // virtualAccountNo without spaces
        $query = BriVaPaymentLog::where('bri_va_number_clean', $va)->where('status', 'PAID');
        SnapNotification::scopeTenant($query, $payment->tenant());
        $log = $query->latest('id')->first();             // $log->reff_id = your trxId, $log->amount
    }
    if (! $payment->verified()) {
        // no stored bill: compare $payment->amount() with your invoice (bccomp) before fulfilling
    }
    // journal as in SKILL.md step 5 with 'idempotency_key' => $payment->idempotencyKey()
}
```

`$event->headers` is a flat array with keys `X-SIGNATURE`, `X-TIMESTAMP`, `X-PARTNER-ID`, `X-EXTERNAL-ID`
(no `Authorization`).

## Testing

≥ 3.4.0: `ESolution\BriPayments\Testing\BriFake` fakes `bri.base_url` with `Http::fake` (other hosts untouched),
writes generated keys/secret into `config('bri')` and verifies the package's outbound signatures (401 on mismatch);
`BriCallback` builds BRI's inbound requests signed as the package verifies them. Both refuse to run unless
`APP_ENV=testing`.

```php
use ESolution\BriPayments\Briva\BrivaSnapClient;
use ESolution\BriPayments\Models\BriVaPaymentLog;
use ESolution\BriPayments\Testing\{BriFake, BriCallback};

$bri = BriFake::fake();
BriFake::client('t1');                       // bri_clients row with the fake keys (null = single-tenant)
(new BrivaSnapClient('t1'))->createVa(['virtualAccountName' => 'Budi', 'trxId' => 'INV-1'], '50000.00');
$bri->assertVaCreated(fn (array $body) => $body['trxId'] === 'INV-1');

$bill = BriVaPaymentLog::where('reff_id', 'INV-1')->first();
$paid = BriCallback::brivaPaid($bill);
$paid->send($this)->assertOk();              // gets a B2B token from the real token route, then posts the notify
$paid->send($this)->assertOk();              // redelivery: no second event
$this->assertSame('PAID', $bill->fresh()->status);
```

- QRIS: `BriCallback::qrisPaid($qrisLog)`; `->with(['amount' => ['value' => '1.00']])` (mismatch),
  `->with(['latestTransactionStatus' => '06'])` (not paid); `$bri->markQrisPaid($ref)` makes `qris.query` report paid.
- `failNext()` / `assertSent()` endpoint names: `token`, `qris.generate`, `qris.query`, `va.create`, `va.update`,
  `va.update-status`, `va.inquiry`, `va.delete`, `va.status`, `va.report`, `briva.token`, `briva`.
- `toRequest()` returns `[method, uri, rawBody, headers]` (token inserted into `bri_access_tokens`): replace
  `X-SIGNATURE` for a bad-signature test.
