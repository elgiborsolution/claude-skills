# BCA — elgibor-solution/laravel-payment-bca (`ESolution\BCAPayment`)

Outbound client for the BCA SNAP VA API only: **no migrations, routes, events or callbacks.**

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

```php
Http::fake([
    'https://api.klikbca.com/openapi/v1.0/access-token/b2b' => Http::response(['accessToken' => 'T', 'expiresIn' => 900]),
    'https://api.klikbca.com/openapi/v1.0/transfer-va/payment' => Http::response(['responseCode' => '2002500', 'responseMessage' => 'Success']),
]);
```

Use the `array` cache store and `Cache::flush()` between tests. Full config fixture with a test RSA key:
package `tests/TestCase.php`. Staging host `https://devapi.klikbca.com` when `debug` is on.
