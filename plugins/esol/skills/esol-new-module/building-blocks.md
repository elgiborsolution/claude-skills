# Building blocks: numbers, files, print, menu, notifications

Released 2026-12-27: laravel-support 1.2.0, laravel-authentication v3.1.0, laravel-attachments 1.0.0,
laravel-documents 1.0.0, laravel-whatsapp-meta 3.1.0, laravel-email 3.1.0, laravel-inventory 4.5.0 (4.6.0 adds accounting 5 support, 2026-12-30).
Use these packages and do not hand-roll the same thing in app code. Read the installed docs first:
`vendor/elgibor-solution/laravel-attachments/README.md` and `vendor/elgibor-solution/laravel-documents/README.md`
(their dist ships no AGENTS.md), and the laravel-support README "Document numbering".

## 1. Document numbers: `Sequence` (laravel-support ^1.2)

```php
use ElgiborSolution\Support\Numbering\Sequence;

$order = DB::transaction(function () use ($data) {
    $data['number'] = Sequence::next('SO/{YEAR}/{MONTH}/{SEQ:4}', date: Carbon::parse($data['date'])); // SO/2026/12/0001
    return SalesOrder::create($data);
}, 3);   // retries: the counter row is locked until commit

// After commit, outside the transaction: render/store the PDF and notify (slow work must not hold the counter lock).
Documents::make('invoice', [...])->store($order, 'invoices');
$order->customer->notify(new OrderConfirmed($order));   // inside a transaction instead: ->afterCommit()
```

- Gapless: `next()` must run inside a transaction on the connection it uses, otherwise it throws
  `ElgiborSolution\Support\Exceptions\SequenceOutsideTransactionException`. A rollback, including a savepoint
  rollback, releases the number.
- Tokens: `{YEAR}` `{YY}` `{MONTH}` `{DAY}` come from `date:` (default now). `{SEQ}` is 4 digits; `{SEQ:n}` sets the
  width. Custom tokens go through `tokens: ['BRANCH' => $code]`, and each value must match `[A-Za-z0-9._-]{1,32}`.
  A monthly format restarts every month.
- Tenant: the default is `TenantResolver::current()`, or the shared `''` series when there is none. Jobs and commands
  pass `tenant:` or run inside `runAs()`. Multi-tenant apps set `elgibor.numbering.require_tenant` to `true`.
- Other methods:
  - `Sequence::peek($format)`: UI preview; it takes no number.
  - `Sequence::nextWithGaps($format)`: when gaps are acceptable (tickets).
  - `Sequence::seed($format, $lastValue, ...)`: continue numbers issued before. Call it outside any transaction.
- Keep the transaction short: number + save only. Render, store and notify after commit.
- Column `$table->string('number', 64)`:
  - multi-tenant: `tenant_id` NOT NULL plus `unique(['tenant_id', 'number'])`. Each tenant has its own series, so
    numbers repeat across tenants. A nullable `tenant_id` gives no uniqueness, because NULLs are distinct in a unique
    index.
  - single-tenant: `unique('number')`.
- Run `php artisan migrate`: it creates `elgibor_sequences`.
- Inventory documents: set `inventory.numbering.enabled` to `true` (laravel-inventory ^4.5) instead of numbering them
  yourself. laravel-accounting keeps its own journal numbers.
- Never use `max('number') + 1`, `count() + 1`, a hand-made counter table, `Cache::increment`, or a random suffix
  for document numbers.

## 2. File uploads: laravel-attachments ^1.0

```bash
composer require elgibor-solution/laravel-attachments
php artisan attachments:install && php artisan migrate
```

```php
use ElgiborSolution\Attachments\Concerns\HasAttachments;
use ElgiborSolution\Attachments\AttachmentManager;

class SalesOrder extends Model { use HasAttachments; }

Gate::authorize('update', $order);                                      // authorize the record first
$attachment = $order->attach($request->file('file'), 'contracts');      // validated by content, private disk
$order->attachments('contracts')->get();                                // one indexed query; with('attachments') works
$url = app(AttachmentManager::class)->temporaryUrl($attachment);        // signed, expires (attachments.url_ttl)
```

- Disk: `attachments.disk` must be private. The package refuses `public` and any disk with
  `'visibility' => 'public'`.
- Per-collection rules live in `attachments.collections.<name>`: `mimes`, `max_size`, `max_files`, `max_pixels`.
  Rejections throw `Exceptions\AttachmentRejected` (422).
- Downloads are denied until the app defines the Gate `attachments.view`
  (`fn (User $user, Attachment $a): bool`). Define it in `AppServiceProvider`: same tenant (`TenantResolver::allows()`;
  a no-tenant file only for users without a tenant) AND `$a->attachable !== null && $user->can('view', $a->attachable)`.
  Do not add an uploader shortcut: users who lose access to the record would keep getting its files. Add a `view`
  policy per attachable model; without one, nobody can download. A `Gate::before` alone does not open downloads.
- Upload API (`POST api/attachments`, `Attachments.Files.Create`): add the model to `attachments.attachables`
  (`'order' => SalesOrder::class`) and define the Gate `attachments.create` (`fn ($user, Model $target, string $collection)`).
- Direct-to-S3 upload:
  1. `POST api/attachments/presign` returns `{id, upload: {method, url, headers, fields}}`. On S3, `method` is
     `POST`, a presigned form: send every entry of `fields`, then the `file` part.
  2. `POST api/attachments/{id}/complete` (uploader only) verifies size, type and sha256.
- Optional malware scan: `ATTACHMENTS_SCANNER=clamav`. Downloads wait for `clean` (423 `AttachmentNotAvailable`).
  Prune: `attachments:prune`.
- Never use the `public` disk, `Storage::url()`, `$file->store('...', 'public')`, a client filename in a path, or
  a controller that streams `Storage::get()` without the tenant and Gate checks.

## 3. Invoice / receipt print: laravel-documents ^1.0

```php
use ElgiborSolution\Documents\Facades\Documents;

$doc = Documents::make('invoice', [
    'number' => $invoice->number,                  // from Sequence
    'date' => $invoice->date->toDateString(),
    'customer' => ['name' => $invoice->customer_name],
    'lines' => [['description' => 'Jasa', 'quantity' => '1', 'unit_price' => '100000', 'amount' => '100000.00']],
    'totals' => ['subtotal' => '100000.00', 'tax_total' => '0.00', 'total' => '100000.00'],
], ['paper' => 'a4']);

return $doc->download();                // or ->stream(), ->pdf() bytes, ->html()
$doc->store($invoice, 'invoices');      // into laravel-attachments (private), returns the Attachment
$doc->queue($invoice, 'invoices');      // render + store on the queue (use when $doc->shouldQueue())
Documents::make('receipt', $data, ['paper' => 'thermal-80'])->escpos();   // raw ESC/POS bytes
```

- Types: `invoice`, `receipt`, `receipt-thermal`, `quotation`, `delivery-note`, `purchase-order`. Papers: `a4`,
  `a5`, `thermal-58`, `thermal-80`.
- Money is decimal strings. The package checks lines → subtotal → tax → total and throws
  `Exceptions\InconsistentTotalsException` (422). It never computes tax: your module computes the amounts with bcmath.
- Branding: `documents.branding.default`, or per tenant with `DOCUMENTS_BRANDING_DRIVER=database` (API
  `api/documents/branding`, `Documents.Brandings.View` / `.Edit`).
- Layout changes: `php artisan vendor:publish --tag=documents-views` (developer Blade). Tenant-edited templates are a
  sandboxed language behind `documents.templates.enabled`. Never let a tenant edit Blade.
- Never build invoice HTML for dompdf by hand in app code, and never hand-write terbilang or IDR formatting
  (`Support\Terbilang::make()`, `Support\Money::format()`).

## 4. Menu: laravel-authentication ^3.1

Declare the module's items in its own config, next to `permissions`. `sync-menu` discovers every config's `menu` key:

```php
// config/sales.php
'menu' => [
    ['key' => 'sales', 'label' => 'Sales', 'icon' => 'cart', 'order' => 200],
    ['key' => 'sales.orders', 'label' => 'Orders', 'parent' => 'sales', 'route' => 'sales.orders.index',
     'permission' => 'Sales.Orders.View'],
],
```

```bash
php artisan authentication:sync-menu --dry-run && php artisan authentication:sync-menu
```

- Frontends read `GET api/me/menu`, a tree filtered by the role's permissions, with ETag / 304 support.
- `key` is lowercase dotted. `url` is `/relative` or `https://...`. `permission` is one ability or a list (any of).
- Tenant admins rename, reorder and hide items through `api/menus` (`System.Menus.Edit`). They cannot change
  permissions.
- A hidden item is not authorization: every route keeps its `can:`.

## 5. WhatsApp / email notifications: whatsapp-meta ^3.1, email ^3.1

```php
use ESolution\LaravelEmail\Notifications\EmailMessage;
use ESolution\WhatsApp\Notifications\WhatsAppMessage;

class OrderConfirmed extends Notification implements ShouldQueue   // queued: no provider HTTP in the request
{
    use Queueable;

    public function __construct(public SalesOrder $order) {}

    public function via(object $notifiable): array { return ['whatsapp', 'esolution-email']; }

    public function toWhatsApp(object $notifiable): WhatsAppMessage
    {
        return WhatsAppMessage::template('order_confirmed', 'id', [
            ['type' => 'body', 'parameters' => [['type' => 'text', 'text' => $this->order->number]]],
        ])->tenant($this->order->tenant_id);          // queued + multi-tenant: name the tenant
    }

    public function toEsolutionEmail(object $notifiable): EmailMessage
    {
        return (new EmailMessage)->subject("Order {$this->order->number}")
            ->html('<p>'.e($this->order->number).'</p>')->text($this->order->number);
    }
}

$customer->notify(new OrderConfirmed($order));   // routeNotificationForWhatsApp() / routeNotificationForEsolutionEmail()
Notification::route('whatsapp', '0812-3456-7890')->route('esolution-email', 'ana@example.com')->notify(...);
```

- Channel classes: `ESolution\WhatsApp\Notifications\WhatsAppChannel` and
  `ESolution\LaravelEmail\Notifications\EmailChannel`. Both send through the packages' own senders, so message
  rows, delivery webhooks and email suppressions keep working.
- WhatsApp numbers are normalized to E.164 (a leading `0` becomes `+62`). Use `WhatsAppMessage::text()` only
  inside the 24-hour customer window. Otherwise use an approved template.
- Failures dispatch `NotificationFailed` with `data['code']` and `transient`. WhatsApp codes are `WHATSAPP_*` or
  Meta's own error code (the message row's `error_code`, e.g. `131026`). Email codes are `EMAIL_*`.
  Transient failures are rethrown so the queue retries.
- The WhatsApp package keeps no opt-out list: honour the app's own opt-outs in `via()`.
- Never call `WhatsApp::sendText()` / `sendTemplate()`, the SendGrid SDK, or `Mail::raw()` from module code to
  notify people, and never write a custom channel for these providers.

## 6. Tests (fakes; every `fake()` throws outside `APP_ENV=testing`)

| Block | Fake / helper |
|---|---|
| Sequence | Real table (works on SQLite/MySQL/PG inside `RefreshDatabase`), or `Sequence::fake()` → `assertIssued('SO/2026/12/0001')`, `issued()` |
| Attachments | `ElgiborSolution\Attachments\Testing\AttachmentsFake::fake()` → `assertStored('contracts')`, `assertDownloaded($a)`, `assertNothingDownloaded()`; upload real bytes with `UploadedFile::fake()->createWithContent('a.pdf', "%PDF-1.4 ...")` |
| Documents | `ElgiborSolution\Documents\Testing\DocumentsFake::fake()` → `assertRendered('invoice', fn (InvoiceData $d) => $d->number === '...')`, `assertRenderedCount(1)`; data from `Support\SampleData::for('invoice')` |
| Menu | `authentication:sync-menu` + `GET api/me/menu`, or `ElgiborSolution\Authentication\Testing\MenuFake::fake($tree)` |
| WhatsApp channel | `ESolution\WhatsApp\Testing\WhatsAppFake::fake()` → `assertNotificationSent(OrderConfirmed::class, '0812...')`, `assertNotificationFailed(Class, 'WHATSAPP_INVALID_NUMBER')` (needs a `WhatsappAccount` of the tenant, sync queue) |
| Email channel | `ESolution\LaravelEmail\Testing\SendGridFake::fake()` → `assertNotificationSent(OrderConfirmed::class, 'ana@example.com')`, `notificationSends(...)` |

**RefreshDatabase hides a missing transaction.** It wraps every test in a transaction, so `Sequence::next()` with no
`DB::transaction` around it passes in tests and throws `SequenceOutsideTransactionException` in production. Read each
call site. Add one test that runs without the wrapping transaction: extend the framework `TestCase` (not the
app's RefreshDatabase one), run `migrate:fresh` in `setUp()` and reset
`RefreshDatabaseState::$migrated = false` in `tearDown()` so later RefreshDatabase tests rebuild the schema (without
it, MySQL/PG CI fails on dropped tables while SQLite passes) (or use `DatabaseMigrations` if every package `down()`
works on your DB), and assert that the exception is thrown outside `DB::transaction`. Example:
laravel-starter `tests/Feature/SequenceOutsideTransactionTest.php`.

Download tests:
- a user who may view the record: 200;
- the uploader without `view` access: 403;
- a same-tenant user without access: 403;
- another tenant: 404;
- a tampered signature: 403.
laravel-starter `tests/Feature/Examples/InvoiceIssueTest.php` runs the whole chain: number → PDF → attachment →
notification.
