# BNI — elgibor-solution/laravel-payment-bni ^3.0 (`ESolution\BNIPayment`)

Install: `php artisan bni:install` (config + migrations, idempotent), then `php artisan migrate`.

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

## Callback routes (public, `bni.routes.webhook_middleware` = `['api']`, prefix `bni.routes.prefix` = `BNI_ROUTE_PREFIX`)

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

- `BniBillingPaid(BniBilling $billing, $tenantId = null, ?string $channel = null, array $payload = [])` — **the
  paid event**, implements `ElgiborSolution\Support\Payments\PaymentReceived`; once, after commit (callback,
  `bni:reconcile` or `queryPayment`). Getters (snapshot at settle time): `provider()` `bni`, `channel()` `va`/`qris`,
  `reference()` = `trx_id`, `amount()` = `payment_amount` (cumulative for `i` bills), `verified()` always true,
  `tenant()`, `idempotencyKey()` e.g. `bni:va::INV-1`. `$event->billing` is the row as it was at settlement (not
  re-fetched in queued listeners).
- `BniPaymentMismatch($billing, string $paidAmount, array $payload, $tenantId)` — amount rule failed, bill unpaid.
- `BniVaNotificationReceived(array $payload, int $apiCallId)` (renamed from `BniPaymentReceived` in 3.0) — raw verified VA notification (not "paid").
- `BniBillingExpired($billing)` — from `bni:reconcile`.

Schedule: `bni:reconcile {--limit=100}` is auto-scheduled on `bni.schedule.cron` when `bni.schedule.enabled`.

## Testing

≥ 2.4.0: `ESolution\BNIPayment\Testing\BniFake` (outbound, `Http::fake` for the BNI hosts only) and `BniCallback`
(inbound, encrypted/signed exactly as the package verifies). Real encryption, signatures, `bni_billings` upserts,
settlement and events run. `BniFake::fake()` and `BniCallback`'s token issuing throw `LogicException` outside the
`testing` environment.

```php
use ESolution\BNIPayment\Clients\BniVaClient;
use ESolution\BNIPayment\Events\BniBillingPaid;
use ESolution\BNIPayment\Models\BniBilling;
use ESolution\BNIPayment\Testing\{BniFake, BniCallback};
use ElgiborSolution\Support\Payments\PaymentReceived;

$bni = BniFake::fake();                       // test credentials in config('bni.*'), call before your own Http::fake
Event::fake([BniBillingPaid::class]);
app(BniVaClient::class)->createVa(            // normally via your endpoint; use the fake's client id/secret
    ['type' => 'createbilling', 'client_id' => config('bni.client_id'), 'trx_id' => 'INV-1', 'trx_amount' => '150000', 'billing_type' => 'c'],
    config('bni.client_id'), '', config('bni.secret'));
$bni->assertVaCreated(fn (array $p) => $p['trx_amount'] === '150000');

$paid = BniCallback::vaPaid(BniBilling::where('trx_id', 'INV-1')->first());
$paid->send($this)->assertJson(['status' => '000']);
$paid->send($this)->assertJson(['status' => '000']);   // redelivery: no-op
Event::assertDispatchedTimes(BniBillingPaid::class, 1);
Event::assertDispatched(BniBillingPaid::class, fn (PaymentReceived $p) => $p->idempotencyKey() === 'bni:va::INV-1');
```

- QRIS: `BniCallback::qrisPaid($billing)` / `qrisFailed($billing, '06')` (bill needs `qris_reference_no`, e.g. from
  `generateQr()` through the fake); `->forTenant('t1')` targets `/api/bni/{tenantId}/snap/...` (`send()` gets the
  Bearer token from the real B2B token route). Amount mismatch: `qrisPaid($billing, ['amount' => ['value' => '1.00']])`.
- `BniFake`: `failNext('create'|'update'|'inquiry'|'token'|'generate'|'query', 500 | '101' | ConnectionException)`,
  `markVaPaid($trxId)` / `markQrisPaid($ref)` (drive `bni:reconcile` / `queryPayment`), `assertVaUpdated`,
  `assertVaInquired`, `assertQrGenerated`, `assertQrQueried`, `assertNothingSent`.
- `toRequest()` returns `[method, uri, rawBody, headers]`: change the body and keep the headers for a bad-signature test.
- No factories: create bills through the faked clients or `BniBilling::create([...])`.
