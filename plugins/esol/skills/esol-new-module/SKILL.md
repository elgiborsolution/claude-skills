---
name: esol-new-module
description: Add a CRUD or business module (e.g. Sales Orders, Purchase Requests, Customers) to a Laravel app built on the elgiborsolution packages. Use when creating models/migrations/controllers/routes for a new resource, defining Module.Resource.Action permissions and syncing them, guarding routes with can: abilities, document numbers (Sequence, never max()+1), file uploads (laravel-attachments, never the public disk), invoice/receipt PDFs (laravel-documents), menu items (authentication:sync-menu), WhatsApp/email notifications (Laravel Notification channels), adding multi-step approval through e-solution/laravel-approval-flow, deciding between hand-written CRUD and laravel-form-builder / laravel-report-builder, or writing feature tests for permission-guarded endpoints.
---

# New module checklist

Read `vendor/<package>/AGENTS.md` for every package you touch (start with
`vendor/elgibor-solution/laravel-authentication/AGENTS.md`) and its `docs/openapi.json` before calling or
mirroring a package route (request/response shapes, `x-permission`). Approval details: [approval.md](approval.md).
Builders: [builders.md](builders.md). Numbers, files, print, menu, notifications:
[building-blocks.md](building-blocks.md).

## 0. Decide the shape

- Admin screen over a table, list/filter/export, imports: consider **laravel-form-builder** (config rows,
  no controller) before writing CRUD. Reports/exports/schedules: **laravel-report-builder**.
- Business rules, money, state machine, posting to accounting/inventory: write the module (below).
- Module name = PascalCase domain (`Sales`), resources = plural nouns (`Orders`), actions =
  `View` / `Create` / `Edit` / `Delete` or a domain verb (`Approve`, `Post`, `Cancel`, `Export`).

## 1. Permissions in config (single source of truth)

`config/sales.php`:

```php
return [
    'permissions' => [
        'orders' => [
            'view'   => 'Sales.Orders.View',
            'create' => 'Sales.Orders.Create',
            'edit'   => 'Sales.Orders.Edit',
            'delete' => 'Sales.Orders.Delete',
            'post'   => 'Sales.Orders.Post',
        ],
    ],
    // Navigation for this module (laravel-authentication ^3.1); `authentication:sync-menu` discovers it.
    'menu' => [
        ['key' => 'sales', 'label' => 'Sales', 'icon' => 'cart', 'order' => 200],
        ['key' => 'sales.orders', 'label' => 'Orders', 'parent' => 'sales', 'route' => 'sales.orders.index',
         'permission' => 'Sales.Orders.View'],
    ],
];
```

```bash
php artisan authentication:sync-permissions --dry-run   # expect "Would create: Sales.Orders.View" ...
php artisan authentication:sync-permissions
php artisan authentication:sync-menu --dry-run && php artisan authentication:sync-menu
```

Discovery reads the `permissions` key of every top-level config (nested maps flattened). Exactly three
PascalCase segments: a bad name in another config is skipped with a warning (one in
`authentication.permissions` or on the CLI fails the command). Sync only creates rows; assigning them to roles
is done through `role_permissions` (laravel-authentication `/api/roles` admin API or a seeder).

## 2. Migration (rerun-safe, money as decimal)

```php
return new class extends Migration {
    public function up(): void
    {
        if (Schema::hasTable('sales_orders')) {
            return;
        }
        Schema::create('sales_orders', function (Blueprint $table) {
            $table->id();
            $table->string('tenant_id', 64);                    // multi-tenant: NOT NULL (NULLs defeat the unique below)
            $table->string('number', 64);                       // from Sequence::next(), see step 5b
            $table->unique(['tenant_id', 'number']);            // single-tenant: drop tenant_id, ->unique() on number
            $table->decimal('total_amount', 18, 2);
            $table->string('status')->default('draft');
            $table->string('status_txt')->nullable();           // approval-flow default_status_field (approval_status if inventory approval is used)
            $table->timestamps();
        });
    }
    public function down(): void { Schema::dropIfExists('sales_orders'); }
};
```

Once released (merged/deployed), never edit it: add a new migration with `Schema::hasColumn` guards.

## 3. Model

```php
protected $casts = ['total_amount' => 'decimal:2'];   // string in PHP, never float
```

Math on amounts: `ESolution\LaravelAccounting\Support\Money::add($a, $b)` / `bcadd($a, $b, 2)`. Never `+`, `*`, `round()`.

## 4. Routes with abilities

```php
$p = config('sales.permissions.orders');

Route::middleware(['api', 'auth:api'])->prefix('api/sales')->name('sales.')->group(function () use ($p) {
    Route::get('orders', [OrderController::class, 'index'])->name('orders.index')->middleware("can:{$p['view']}"); // menu route
    Route::get('orders/{order}', [OrderController::class, 'show'])->middleware("can:{$p['view']}");
    Route::post('orders', [OrderController::class, 'store'])->middleware("can:{$p['create']}");
    Route::put('orders/{order}', [OrderController::class, 'update'])->middleware("can:{$p['edit']}");
    Route::delete('orders/{order}', [OrderController::class, 'destroy'])->middleware("can:{$p['delete']}");
    Route::post('orders/{order}/post', [OrderController::class, 'post'])->middleware("can:{$p['post']}");
});
```

laravel-authentication's `Gate::before` resolves every `Module.Resource.Action` ability through the user's
active role. Inside services, use `Gate::authorize(config('sales.permissions.orders.post'))`.

## 5. Controller / FormRequest

- Validate at the boundary: `'total_amount' => ['required', 'decimal:0,2', 'gt:0']`, ids with `exists:`
  scoped to the tenant, enums with `Rule::in`.
- Tenant from `app(ElgiborSolution\Support\Tenancy\TenantResolver::class)->current($request)` (or
  `forUser($request->user())`), never from `X-Tenant` or the body yourself. A tenant id that arrives in the body
  (e.g. an admin choosing a tenant) must pass `->allows($user, $tenantId)` (the `elgibor.tenant-access` Gate, or
  equality with the user's `ELGIBOR_TENANT_USER_ATTRIBUTE`), else 403. Scope every query
  (`where('tenant_id', ...)`) and route-model lookups. Jobs/commands: `->runAs($tenantId, fn () => ...)`.
- Responses: follow the app's choice of `ELGIBOR_RESPONSE_ENVELOPE` so app and package routes look alike. With the
  envelope on, return `ElgiborSolution\Support\Http\ApiResponse::success($data)` / `created()` / `paginated($query->paginate())`
  / `error($message, $status, $errors, $code)`, and wrap the routes in `Route::group(PackageRoutes::marker('app'), ...)`
  so exceptions render as the envelope too; off, plain `response()->json(...)`.
- Sort/filter columns only from an allow-list; never `orderByRaw` / `whereRaw` / `DB::raw` with input.
- Multi-step writes in `DB::transaction`; lock the row you check (`lockForUpdate`) before changing state.
- Posted/finalized records: block update and delete; correct by a reversing record.

## 5b. Numbers, files, print, notifications (use the package, never hand-roll)

Details and examples: [building-blocks.md](building-blocks.md).

- **Document number:** `ElgiborSolution\Support\Numbering\Sequence::next('SO/{YEAR}/{MONTH}/{SEQ:4}', date: Carbon::parse($date))`
  (`date:` is a `?CarbonInterface`)
  inside the `DB::transaction` that saves the row (gapless and per tenant; outside a transaction it throws
  `SequenceOutsideTransactionException`). Never `max()+1` or `count()+1`. Inventory documents: `inventory.numbering.enabled`.
  Keep the transaction to number + save (`DB::transaction($fn, 3)`); render/store PDFs and notify after commit.
  `RefreshDatabase` hides a missing transaction: see the test note in building-blocks.md.
- **Uploads:** `HasAttachments` on the model, `$model->attach($file, 'collection')` or `POST api/attachments`
  (`attachments.attachables` + Gate `attachments.create`). Downloads only through
  `AttachmentManager::temporaryUrl()`, with the app Gate `attachments.view` (same tenant AND `can('view', $attachable)`;
  no uploader shortcut).
  Direct S3: `presign` (presigned POST form) then `complete`. Never the `public` disk or `Storage::url()`.
- **Print:** `ElgiborSolution\Documents\Facades\Documents::make('invoice'|'receipt'|..., $data)` → `download()` /
  `store($model, 'invoices')` / `escpos()`. Totals are verified and the package never computes tax.
- **Notify people:** a queued `Notification` with `via()` `['whatsapp', 'esolution-email']`, `toWhatsApp()` →
  `ESolution\WhatsApp\Notifications\WhatsAppMessage` (`->tenant($row->tenant_id)`), `toEsolutionEmail()` →
  `ESolution\LaravelEmail\Notifications\EmailMessage`. No direct `WhatsApp::sendText()` / SendGrid calls.

## 6. Approval (optional)

Use when a document needs sign-off before it takes effect. Summary (full steps in [approval.md](approval.md)):

1. Register the model in `config/approval-flow.php` `approvable_types`; add `status_txt` column.
2. `use ESolution\ApprovalFlow\Traits\HasApprovalFlow;` on the model; optionally implement
   `ESolution\ApprovalFlow\Contracts\ProvidesApprovalData` to choose rule fields.
3. On submit: `WorkflowEngine::checkApprovalRequired(...)` then `submit(...)` when `required`.
4. React to `ESolution\ApprovalFlow\Events\ApprovalCompleted` (class event from `approval:process-outbox`;
   string listeners like `'approval.completed'` never fire in 2.x), idempotently on `$event->instanceId`.
5. Set the approval mode: `default_mode` is `none`, so nothing requires approval until a setting
   (`PUT /api/approval-admin/settings` `{"key":"approval_flow","value":"regular"}`) or `default_mode` says `regular`.

## 7. Posting to accounting (optional)

Use `Accounting::journal()->journalByMapping([...])` with an existing `service_code` + `mapping_key`s
(seeded catalog: `ESolution\LaravelAccounting\Enums\AccountingServiceCode`). Pass a stable
`idempotency_key` (e.g. `"sales-order:{$order->id}:post"`) so a retry returns the same journal; call it
outside your own `DB::transaction`, then store the journal id on your row under `lockForUpdate`
(pattern in the `esol-add-payment` skill, step 5). Without a key it does not dedupe.

## 8. Feature tests (required before PR)

The app `User` model must use `ElgiborSolution\Authentication\Traits\HasCustomRole` (and Passport's
`HasApiTokens`); `php artisan authentication:install` adds both (renamed from `elgibor-auth:install` in 3.0).

```php
use ElgiborSolution\Authentication\Models\{Permission, Role};

protected function userWith(string ...$abilities): User
{
    $role = Role::create(['role_name' => 'tester', 'is_active' => true]);
    foreach ($abilities as $name) {
        $role->permissions()->attach(Permission::create(['name' => $name, 'status' => 1])->id);
    }
    $user = User::factory()->create();
    $user->forceFill(['roles_id' => $role->id])->save();   // roles_id is usually not fillable
    return $user;
}

public function test_create_requires_permission(): void
{
    $this->actingAs($this->userWith(), 'api')
        ->postJson('/api/sales/orders', ['total_amount' => '100.00'])->assertForbidden();
}

public function test_create_stores_exact_decimal(): void
{
    $this->actingAs($this->userWith('Sales.Orders.Create'), 'api')
        ->postJson('/api/sales/orders', ['total_amount' => '100.10'])->assertCreated();
    $this->assertSame('100.10', SalesOrder::first()->total_amount);
}
```

Cover: 401 unauthenticated, 403 without ability, other tenant's record not visible (404), a foreign
`X-Tenant` on a package route (403), the response shape the app uses (envelope on or off),
validation (amount ≤ 0, non-numeric), state guard (edit after post rejected), idempotent retries.
Run the whole suite (`php artisan test` / `composer test`) before opening the PR.

If the module calls a provider, test it through the package fake, never the real host: call
`Http::preventStrayRequests()` (in `TestCase::setUp()`), then `BniFake` / `BriFake` / `BcaFake::fake()` (payments,
see `esol-add-payment`), `WhatsAppFake::fake()` + `WhatsAppWebhook::delivered($message)`, `SendGridFake::fake()` +
`SendGridWebhook::bounce($recipient)`, `GoSendFake::fake()` + `GoSendWebhook::delivered($delivery)`,
`LokiFake::fake()->assertLogged('error', fn ($message, $context) => ...)`, `AttachmentsFake::fake()` (`assertStored`,
`assertDownloaded`), `DocumentsFake::fake()` (`assertRendered('invoice', fn ($data) => ...)`), `Sequence::fake()`
(`assertIssued`), and notifications through `WhatsAppFake` / `SendGridFake` `assertNotificationSent(Notif::class, $to)`
(table in [building-blocks.md](building-blocks.md)). They live in each package's
`<Namespace>\Testing` namespace; every `fake()` throws outside the `testing` environment. Build inbound webhooks with the
builders (`->send($this)`), not hand-computed signatures. laravel-starter `tests/Feature/Examples/` has one test per
integration.

## Pitfalls

- Hard-coding ability strings in routes instead of reading the config map.
- Two-segment (`Sales.Create`) or lowercase (`sales.orders.create`) abilities: never granted.
- `float` casts or `'decimal'` columns compared with `==` in PHP.
- Forgetting `authentication:sync-permissions` after adding names (the route then always 403s).
- Trusting `tenant_id` from the request body or `X-Tenant` without `TenantResolver::allows()`.
- Hand-rolled envelope arrays (`['success' => true, ...]`): use `ApiResponse`, its shape is pinned by tests.
- `max('number') + 1` / `count() + 1` numbering (duplicates under concurrency): `Sequence::next()` in the transaction.
- Uploads on the `public` disk, `Storage::url()` links, or client filenames in paths: laravel-attachments.
- Hand-built invoice HTML + dompdf, hand-written terbilang: laravel-documents.
- WhatsApp/email "notifications" through the facade or SendGrid SDK in controllers: Notification channels.
- A menu item without its route also guarded by `can:` (a hidden item is not authorization).
