# BCA — elgibor-solution/laravel-payment-bca ^2.4 (`ESolution\BCAPayment`)

Outbound client for the BCA SNAP VA API only: **no migrations, routes, events or callbacks** (no `PaymentReceived`
event in this release). Install: `php artisan bca:install` (publishes `config/bca.php`, prints the env keys).

## Env

Required: `BCA_CLIENT_ID`, `BCA_CLIENT_SECRET`, `BCA_PRIVATE_KEY` (PEM), `BCA_CHANNEL_ID`, `BCA_PARTNER_ID`.
Optional: `BCA_ORIGIN`, `BCA_DEBUG` (staging base URL), `BCA_STATUS_PATH`, timeouts/retries.
Use a shared cache store (redis/database/memcached): tokens and the same-day `X-EXTERNAL-ID` check live in cache.

## Calls

```php
use ESolution\BCAPayment\Facades\Bca;
use ESolution\BCAPayment\Exceptions\BcaRequestException;
use Illuminate\Support\Str;

$res = Bca::inquiry([
    'partnerServiceId' => config('payments.bca.partner_service_id'),
    'customerNo'       => '1234567890',              // <= 18 chars
    'virtualAccountNo' => '   123451234567890',
    'channelCode'      => '6011',
    'amount'           => ['value' => '150000.00'],  // string
    'inquiryRequestId' => (string) Str::uuid(),
]);

try {
    $res = Bca::payment([...]);   // partnerServiceId, customerNo, virtualAccountNo, virtualAccountName, paymentRequestId,
                                  // channelCode, flagAdvise N/Y, paidAmount.value, totalAmount.value
} catch (BcaRequestException $e) {
    if ($e->outcomeUnknown) {
        $status = Bca::paymentStatus([...]);   // never resend payment() blindly
    }
    throw $e;
}
```

Missing required fields throw `BcaException` before any HTTP call; since 2.2.2 that includes a missing,
empty or whitespace-only `partnerServiceId` in all three payloads (non-blank values are cut to the last 8
chars and left-padded with spaces). `payment()` is sent exactly once and
never retried; token/inquiry/status retry only on connection errors / 5xx (`retry_times`).
Per-call config: `Bca::withConfig([...])` / `Bca::withBaseUrl($url)`.

## Inbound endpoints are the app's job

If BCA calls your app (bill presentment / payment flag), your controller must:

1. Verify the SNAP signature with `hash_equals` and enforce an `X-TIMESTAMP` window **before** any side effect
   (transaction signature: HMAC-SHA512 over `METHOD:RelativeUrl:AccessToken:lower(sha256(minified_body)):Timestamp`).
2. Store `paymentRequestId` with a unique index; a repeat returns the original result, no new effect.
3. Compare the paid amount with the stored bill using `bccomp(..., 2)` before marking paid.
4. Fire your own `App\Events\BcaPaymentPaid` once, after commit (`DB::afterCommit` / `ShouldDispatchAfterCommit`),
   then journal in a queued listener exactly like SKILL.md step 5 with `'idempotency_key' => "bca:{$paymentRequestId}"`.
5. Route: public (no `auth:api`), throttled, signature-verified; add a test for bad signature, stale
   timestamp, replay, and amount mismatch.

## Testing

≥ 2.3.0: `ESolution\BCAPayment\Testing\BcaFake` stubs the configured BCA base URL with `Http::fake`, fills
missing `bca.*` credentials with generated test secrets (RSA key, client secret, ids) and verifies the token RSA
and transaction HMAC signatures like BCA (401 otherwise). Throws outside the `testing` environment.

```php
use ESolution\BCAPayment\Facades\Bca;
use ESolution\BCAPayment\Testing\BcaFake;
use Illuminate\Http\Client\ConnectionException;

$bca = BcaFake::fake();                       // once per test, before any catch-all Http::fake of your own
$this->postJson('/checkout/42/pay')->assertOk();   // your code calls Bca::payment([...])
$bca->assertPaymentSent(fn (array $body) => $body['paidAmount']['value'] === '10000.00');
$bca->assertPaymentSentTimes(1);

$bca->failNext('payment', 504);               // or new ConnectionException('timeout')
// Bca::payment() now throws BcaRequestException with outcomeUnknown = true: check paymentStatus(), never retry
```

Other helpers: `assertInquirySent()`, `assertStatusChecked()`, `assertNothingSent()`;
`BcaFake::fake(['payment' => ['virtualAccountData' => ['paymentFlagStatus' => '01']]])` overrides a response.
Only the configured base URL is stubbed (not `withBaseUrl()` hosts): add `Http::preventStrayRequests()`.
Use the `array` cache store. Your own inbound endpoint (above) has no package builder: its tests sign requests
with your app's verifier code (bad signature, stale timestamp, replay, amount mismatch).
