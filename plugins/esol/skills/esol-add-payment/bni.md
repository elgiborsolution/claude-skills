# BNI — elgibor-solution/laravel-payment-bni (`ESolution\BNIPayment`)

## Env

- VA (eCollection): `BNI_CLIENT_ID`, `BNI_VA_SECRET` (without it every VA notification is rejected),
  `BNI_VA_PREFIX`. Optional `BNI_HOSTNAME`, `BNI_TIMEOUT`, `BNI_ROUTE_PREFIX`.
- QRIS (SNAP): `BNI_SNAP_CLIENT_ID`, `BNI_SNAP_CLIENT_SECRET`, `BNI_SNAP_PARTNER_ID`,
  `BNI_SNAP_PRIVATE_KEY_PATH`, `BNI_QRIS_MERCHANT_ID`, `BNI_QRIS_TERMINAL_ID`; inbound SNAP clients in
  `config('bni.callback')` keyed by `X-CLIENT-KEY`.
- `config('bni.va_callback')` = `client_id => secret` used to decrypt VA notifications (defaults to
  `BNI_CLIENT_ID => BNI_VA_SECRET`). Unknown clients are rejected.

## Create a VA

```php
use ESolution\BNIPayment\Clients\BniVaClient;

$res = app(BniVaClient::class)->createVa([
    'type'             => 'createbilling',
    'client_id'        => config('bni.client_id'),   // required key in the payload
    'trx_id'           => $invoice->number,          // unique per invoice = payment request id
    'trx_amount'       => '150000',                  // string, no decimals
    'billing_type'     => 'c',                       // c fixed, o open, i installment, m/n min, x max
    'customer_name'    => $invoice->customer_name,
    'datetime_expired' => now()->addDay()->format('Y-m-d H:i:s'),
    'description'      => "Invoice {$invoice->number}",
], config('bni.client_id'), config('bni.prefix'), config('bni.secret'));
// upserts ESolution\BNIPayment\Models\BniBilling by trx_id
```

Also `updateVa(array $payload, ...)`, `inquiryVa(string $trxId, ...)`.

## Create a dynamic QRIS

```php
use ESolution\BNIPayment\Clients\BniQrisClient;

$res = (new BniQrisClient())->generateQr([
    'partnerReferenceNo' => $invoice->number,
    'amount'     => ['value' => '15000.00', 'currency' => 'IDR'],
    'merchantId' => config('bni.qris.merchant_id'),
    'terminalId' => config('bni.qris.terminal_id'),
]);
$qrContent = $res['qrContent'] ?? null;
// status pull (settles via BniBillingSettler): (new BniQrisClient())->queryPayment($invoice->number);
```

## Callback routes (public, `bni.routes.middleware` = `['api']`)

Exact bodies, headers and replies: `vendor/elgibor-solution/laravel-payment-bni/docs/openapi.json` (≥ 2.3.0;
the Postman collection was removed).

| Path | Auth |
|---|---|
| POST `{prefix}/bni/va/callback`, `{prefix}/bni/va/payment-notification` | BniEnc decrypt with `bni.va_callback` secret |
| POST `{prefix}/bni/qris/callback` | Bearer (issued by token route) + `X-SIGNATURE` + `X-TIMESTAMP` |
| POST `/api/bni/{tenantId}/snap/v1.0/access-token/b2b` | RSA `X-SIGNATURE` + `X-TIMESTAMP` |
| POST `/api/bni/{tenantId}/snap/v1.0/qr/qr-mpm-notify` | as QRIS callback, initializes stancl tenancy |

Only the two `{tenantId}` routes initialize tenancy. VA callbacks, `/bni/qris/callback` and `bni:reconcile`
run on the central/default connection.

Idempotency key `bni_callback_logs.external_id` (`va:{trx_id}:{payment_ntb}` /
`qris:{originalReferenceNo}:{latestTransactionStatus}`). Bills become paid only through
`Services\BniBillingSettler` (row lock + amount rule per `billing_type`).

## Events (`ESolution\BNIPayment\Events\`)

- `BniBillingPaid(BniBilling $billing, $tenantId = null)` — **the paid event**, once, after commit
  (callback, `bni:reconcile` or `queryPayment`).
- `BniPaymentMismatch($billing, string $paidAmount, array $payload, $tenantId)` — amount rule failed, bill unpaid.
- `BniPaymentReceived(array $payload, int $apiCallId)` — raw verified VA notification (not "paid").
- `BniBillingExpired($billing)` — from `bni:reconcile`.

Schedule: `bni:reconcile {--limit=100}` is auto-scheduled on `bni.schedule.cron` when `bni.schedule.enabled`.

## Testing

```php
use ESolution\BNIPayment\Events\BniBillingPaid;
use ESolution\BNIPayment\Models\BniBilling;
use ESolution\BNIPayment\Services\BniEnc;

config(['bni.va_callback' => ['320' => 'secret']]);
BniBilling::create(['trx_id' => 'INV-1', 'trx_amount' => '150000', 'billing_type' => 'c']);
Event::fake([BniBillingPaid::class]);

$this->postJson('/bni/va/callback', ['client_id' => '320', 'data' => BniEnc::encrypt(
    ['trx_id' => 'INV-1', 'payment_amount' => '150000', 'payment_ntb' => 'NTB-1'], '320', 'secret')])
    ->assertJson(['status' => '000']);

Event::assertDispatchedTimes(BniBillingPaid::class, 1);
```

Outbound fakes: `https://api.bni-ecollection.com/*` (staging `apibeta.bni-ecollection.com`) and
`https://merchant-api.qris-bni.com/apisnap/*`. QRIS signing helpers: package `tests/CallbackSecurityTest.php`.
