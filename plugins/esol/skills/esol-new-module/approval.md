# Approval-flow integration (e-solution/laravel-approval-flow ^2.1)

Verify against `vendor/e-solution/laravel-approval-flow/AGENTS.md` and README for the installed version.

## Prerequisites in the app

- Install: `php artisan approval:install` (publishes `config/approval-flow.php`, prints the schedule), then migrate.
- `api` auth guard. Routes: `approval-flow.routes` = `enabled`, `prefix` (`api/approval`), `middleware`
  (`['api', 'auth:api']`), `admin_prefix` (`api/approval-admin`), `admin_middleware`, `require_identity`,
  `api_require_tenant`, `admin_require_tenant`. An override of `routes` must keep `prefix`.
- Tenancy goes through laravel-support's `TenantResolver` (identity driver `Drivers\AuthIdentityResolver`, renamed
  from `SharedDbTenantResolver`): the user's tenant comes from `ELGIBOR_TENANT_USER_ATTRIBUTE` (default
  `tenant_id`; replaces `tenant_attribute`). An `X-Tenant` naming another tenant is **403** unless the
  `elgibor.tenant-access` Gate allows it. Service calls without a user name their tenant via the request attribute
  `elgibor.trusted_tenant`, set only by the app's own service-auth middleware (replaces
  `trust_tenant_header_without_user`). Your jobs/commands that call the services wrap the work in
  `app(TenantResolver::class)->runAs($tenantId, fn () => ...)`.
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

The outbox dispatches **class events** (`ESolution\ApprovalFlow\Events\`), each with readonly `instanceId`,
`approvableType`, `approvableId`, `state`, `currentStepId`, `tenantId` (null = system level). Listeners run inside
that tenant; a queued listener wraps its work in `runAs($event->tenantId, ...)`.

```php
use ESolution\ApprovalFlow\Events\ApprovalCompleted;

// AppServiceProvider::boot()
Event::listen(ApprovalCompleted::class, function (ApprovalCompleted $event) {
    if ($event->approvableType !== SalesOrder::class) {
        return;
    }
    DB::transaction(function () use ($event) {
        $order = SalesOrder::whereKey($event->approvableId)->lockForUpdate()->first();
        if (! $order || $order->status === 'posted') {
            return;                                   // at-least-once delivery: repeat = no-op
        }
        // apply the approved effect, e.g. post stock
        $order->update(['status' => 'posted']);
    });
    // journal AFTER the transaction, keyed (laravel-accounting: never inside a caller transaction):
    // Accounting::journal()->journalByMapping([... 'idempotency_key' => "sales-order:{$event->approvableId}:post"]);
});
```

laravel-accounting has no approval-flow bridge: post the journal from this listener as above. Its own
`Contracts\JournalApprovalGate` only keeps package journals as drafts; do not combine both for the same document.

String listeners (`'approval.completed'`, `'approval.*'`) never fire in 2.x, and neither does a listener on the
abstract `ApprovalEvent`; to catch the 2.0 four pass `array_values(ApprovalEvent::TYPES)`, for all of them
`ApprovalEvent::allTypes()` (2.1). Set `approval-flow.events.sync` to true to dispatch them in-process right after
the commit instead of waiting for `approval:process-outbox` (the outbox row stays as the retry path).

Alternative without the outbox delay: the state driver writes `approved` / `cancelled` (and `rejected`, only
when the workflow's `rejection_target` is `draft`, the default) to `status_txt` synchronously inside the approval transaction, so a model observer on that column change
works too (laravel-inventory's `DocumentApprovalObserver` does this). Keep it idempotent the same way.

Other events: `ApprovalSubmitted`, `ApprovalStepAdvanced`, `ApprovalNeedsAttention` (no eligible
approver; set `fallback_approver`), and in 2.1 `ApprovalRejected`, `ApprovalReturned`, `ApprovalResubmitted`
(also `stepId`, `stepKey`, `actorType`, `actorId`, `reason`, `checklist`, `requesterType`, `requesterId`;
`$event->instance()`, `$event->subject()`).

## Registration-style workflows (2.1)

Generated modules (`esol-make-module`) set all of this up; by hand:

- Step `options` (admin `POST /workflows` validates them): `key`, `label`, `permission` (3-segment, needed on top of
  the task assignment), `checklist` (`[{key, label, required}]`), `allow_return`, `reason_required_on_reject`,
  `reason_required_on_return`, `resubmit_to` (`returned_step` | `first_step`), `max_resubmits`.
- Actions: `POST api/approval/{instanceId}/approve|reject|return` with `task_id`, `reason` (alias of `comment`; 422
  when the step requires it) and `checklist: {key: {valid: bool, note?: string}}` (approve needs every required item
  valid); the requester calls `POST api/approval/{instanceId}/resubmit`. Engine: `returnForRevision($taskId, $reason,
  $checklist)`, `resubmit($instanceId)`. A returned request writes `returned_status` (`returned`) to the status column.
  Limit `resubmit.max` (5). Codes `APPROVAL_RETURN_NOT_ALLOWED`, `APPROVAL_RESUBMIT_LIMIT`, `APPROVAL_NOT_RETURNED`.
- Approvers: resolvers `permission` (holders of the step permission in the request's tenant) and
  `requester_superior` (`ESolution\ApprovalFlow\ApprovalFlow::resolveSuperiorUsing(fn (string $requesterId, ?Model
  $subject, ApprovalContext $ctx) => $userIdOrUsers)` in a service provider). Approvers of another tenant get no task.
- Timeline: `GET api/approval/subjects/{type}/{id}` (`type` = `approvable_types` key): steps, approvers, actions with
  checklist, `allowed_actions` and the caller's `task_id`; requester, approvers or `Approval.Requests.View`; another
  tenant 404.

## Testing

- Real migrations (SQLite works); `config(['approval-flow.enforce_service_auth' => false])` or act as a
  tenant user; grant abilities with Role/Permission rows or `Gate::before`.
- Assert `ApprovalInstance` / `ApprovalTask` rows and `ApprovalOutbox` entries; or run
  `$this->artisan('approval:process-outbox')` under `Event::fake([ApprovalCompleted::class])`.
- 2.1: `ESolution\ApprovalFlow\Testing\ApprovalFake::fake()` → `assertSubmitted($subject)`, `assertCompleted()`,
  `assertRejected()`, `assertReturned()`, `assertResubmitted()`, `taskFor($subject, $userId)`.
- Response shape: with `ELGIBOR_RESPONSE_ENVELOPE=true` the approval routes answer `{status, message, data, errors}`;
  assert the shape the app uses.

## Pitfalls

- No self-approval unless `allow_self_approval`; a requester who is the only approver gets
  `ApprovalNeedsAttention`.
- Rule operators `>`, `>=`, `<`, `<=` compare plain decimal strings with bcmath only (no float casts): null never
  matches, exponent-notation floats never match. Pass amounts as decimal strings.
- Never set your model to "approved" from request input to skip the workflow.
- Listeners must be idempotent (outbox retries up to `outbox.max_attempts`).
