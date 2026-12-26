# Approval-flow integration (e-solution/laravel-approval-flow)

Verify against `vendor/e-solution/laravel-approval-flow/AGENTS.md` and README for the installed version.

## Prerequisites in the app

- `api` auth guard (routes default to `['api', 'auth:api']`).
- Users have the tenant column `tenant_attribute` (default `tenant_id`). Default identity/tenant driver is
  `SharedDbTenantResolver` (reads the authenticated user). `X-Tenant` is only honoured when there is no user
  and `trust_tenant_header_without_user` is true (default false).
- Approvable model has the status column `default_status_field` (default `status_txt`). The default
  `EloquentStateDriver` writes `pending_approval`, then the final state, only for models registered in
  `approvable_types`.
- **If laravel-inventory's approval bridge is also used**, `default_status_field` must be `approval_status`
  (`inventory:approval:validate` fails otherwise). The field is global, so give every approvable model of the
  app an `approval_status` column instead of `status_txt`.
- Scheduler (`routes/console.php`):

```php
Schedule::command('approval:process-outbox --batch=50 --recover')->everyMinute();
Schedule::command('approval:check-sla')->everyFiveMinutes();
Schedule::command('approval:metrics-snapshot')->hourly();
Schedule::command('approval:anchor-audit')->daily();
Schedule::command('approval:purge-retained')->daily();
```

## 1. Register the model

`config/approval-flow.php`:

```php
'approvable_types' => [
    'sales-order' => App\Models\SalesOrder::class,               // tenant column tenant_id
    // 'x' => ['model' => X::class, 'tenant_column' => 'organization_id'],
    // 'y' => ['model' => Y::class, 'tenant_scoped' => false],
],
```

A tenant-scoped type whose model lacks the tenant column is rejected (422).

## 2. Model

```php
use ESolution\ApprovalFlow\Contracts\ProvidesApprovalData;
use ESolution\ApprovalFlow\Traits\HasApprovalFlow;

class SalesOrder extends Model implements ProvidesApprovalData
{
    use HasApprovalFlow;   // approvalInstances(), pendingApproval(), hasPendingApproval(), latestApproval()

    public function approvalData(): array
    {
        return ['total_amount' => $this->total_amount, 'customer_id' => $this->customer_id];
    }

    public function approvalDetailData(): array
    {
        return $this->lines->map(fn ($l) => ['item_id' => $l->item_id, 'qty' => $l->qty])->all();
    }
}
```

Rule numeric comparisons use bcmath, so pass amounts as strings.

## 3. Mode, workflow and rule (admin API, needs the `Approval.*` abilities)

- `default_mode` is `none` → `checkApprovalRequired()` returns `required: false` until the mode is
  `regular` (or `instant`) via `PUT /api/approval-admin/settings` with body
  `{"key": "approval_flow", "value": "regular"}` (optional `"module": "sales-order"`), or `default_mode`.
- `POST /api/approval-admin/workflows` (draft) → `POST /api/approval-admin/workflows/{id}/publish`.
- `POST /api/approval-admin/rules` (draft; required `module`, `slug`, `name`, `condition_type`
  `action|field|field_detail`, `conditions`, `workflow_id` uuid; optional `priority`) →
  `POST /api/approval-admin/rules/{id}/activate`.

## 4. Submit from your service

```php
use ESolution\ApprovalFlow\Services\WorkflowEngine;

$engine = app(WorkflowEngine::class);
$tenantId = (string) $request->user()->tenant_id;

$check = $engine->checkApprovalRequired(
    module: 'sales-order',
    action: 'create',
    data: $order->approvalData(),
    detailData: $order->approvalDetailData(),
    tenantId: $tenantId,
);

if ($check['required']) {
    $engine->submit(
        module: 'sales-order',
        approvableType: SalesOrder::class,
        approvableId: (string) $order->getKey(),
        workflowId: $check['workflow_id'],
        ruleId: $check['rule_id'],
        metadata: ['note' => 'optional'],
        tenantId: $tenantId,
    );
} else {
    // no approval needed: apply the effect now
}
```

Over HTTP the equivalent is `POST /api/approval/submit` (`module`, `approvable_type`, `approvable_id`,
`action?`, `metadata?`), guarded by `Approval.Requests.Create`; routing data is loaded server-side.

## 5. React to the result

The outbox dispatches **string events** with an array payload. Laravel spreads the payload values as
positional arguments: `instance_id`, `approvable_type`, `approvable_id`, `state`, `current_step_id`.

```php
// AppServiceProvider::boot()
Event::listen('approval.completed', function (string $instanceId, string $approvableType, string $approvableId) {
    if ($approvableType !== SalesOrder::class) {
        return;
    }
    DB::transaction(function () use ($approvableId) {
        $order = SalesOrder::whereKey($approvableId)->lockForUpdate()->first();
        if (! $order || $order->status === 'posted') {
            return;                                   // at-least-once delivery: repeat = no-op
        }
        // apply the approved effect, e.g. post stock / journal
        $order->update(['status' => 'posted']);
    });
});
```

Alternative without the outbox delay: the state driver writes `approved` / `cancelled` (and `rejected`, only
when the workflow's `rejection_target` is `draft`, the default) to `status_txt` synchronously inside the approval transaction, so a model observer on that column change
works too (laravel-inventory's `DocumentApprovalObserver` does this). Keep it idempotent the same way.

Other events: `approval.submitted`, `approval.step_advanced`, `approval.needs_attention` (no eligible
approver; set `fallback_approver`). Rejection is visible in `status_txt` (written by the state driver);
there is no `approval.rejected` outbox event on current main.

## Testing

- Real migrations (SQLite works); `config(['approval-flow.enforce_service_auth' => false])` or act as a
  tenant user; grant abilities with Role/Permission rows or `Gate::before`.
- Assert `ApprovalInstance` / `ApprovalTask` rows and `ApprovalOutbox` entries; or run
  `$this->artisan('approval:process-outbox')` under `Event::fake(['approval.completed'])`.

## Pitfalls

- No self-approval unless `allow_self_approval`; a requester who is the only approver gets
  `approval.needs_attention`.
- Never set your model to "approved" from request input to skip the workflow.
- Listeners must be idempotent (outbox retries up to `outbox.max_attempts`).
