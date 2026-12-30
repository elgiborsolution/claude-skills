---
name: esol-inventory-flow
description: Implement stock movements with elgibor-solution/laravel-inventory in a Laravel app - goods receipts, deliveries/issues, adjustments, stock opname, warehouse transfers and reversals via Inventory::post / transfer / reverse with DocumentData, LineData, TransferData, ReversalRequest. Use for the create → approve → post lifecycle with laravel-approval-flow, the accounting bridge to laravel-accounting (service_code_map, additionalJournalLines, document_mapping_keys), fixing stuck or failed journals with inventory:accounting:sync, AccountingSyncFailed / DocumentPosted listeners, and decimal (bcmath string) quantity/cost rules.
---

# Inventory documents: create → approve → post → (reverse)

Read `vendor/elgibor-solution/laravel-inventory/AGENTS.md` and its `docs/` (`ACCOUNTING_BRIDGE.md`,
`APPROVAL_BRIDGE.md`, `TRANSFER_REVERSAL.md`, `SALES_PURCHASING_INTEGRATION.md`). Details and config:
[reference.md](reference.md).

The package has **no HTTP routes and no permissions**: your app owns the endpoints and guards them with
its own abilities (e.g. `Inventory.Receipts.Create`, `Inventory.Receipts.Post`, `Inventory.Documents.Reverse`).

## 1. Setup

Versions: laravel-inventory ^4.6 (PHP ^8.3). The bridge is tested with laravel-accounting ^4 and ^5 and
e-solution/laravel-approval-flow ^2 (optional packages, no composer constraint between them). With accounting ^5
column tenancy (`ACCOUNTING_TENANCY_MODE=column`): lookups are scoped to the current tenant (fail closed without
one), each document records its accounting tenant, `inventory:accounting:sync` posts per recorded tenant and
cross-tenant post/reversal is refused; documents created before 4.6 are skipped by sync (with an `accounting_error`)
until posted under the right tenant. Account roles resolve and `inventory:accounting:validate` warns about lines
with no account. `inventory.accounting.role_context.branch` / `.product` (`INVENTORY_ACCOUNTING_SEND_BRANCH` /
`INVENTORY_ACCOUNTING_SEND_PRODUCT`) are opt-in, off by default: enable only when accounting branch / product ids are
the inventory ids. Accounting side (roles, doctor): skill `esol-accounting`.

```bash
composer require elgibor-solution/laravel-inventory
php artisan inventory:install              # publishes inventory-config (kept unless --force), prints next steps
php artisan migrate                       # core migrations are auto-loaded; do not also publish+rename them
php artisan inventory:validate-config
php artisan inventory:accounting:validate # when inventory.accounting.enabled = true
php artisan inventory:approval:validate   # when e-solution/laravel-approval-flow is installed
```

Document numbers (4.5, opt-in): set `inventory.numbering.enabled` to `true` (per-type formats such as
`'purchase_receipt' => 'GR/{YEAR}/{MONTH}/{SEQ:4}'`, run `migrate` for `elgibor_sequences`). `post()`, `transfer()`
and `reverse()` without a `documentNo` then get a gapless number from laravel-support's `Sequence` inside the posting
transaction, one series per organization. Don't number inventory documents yourself (`max()+1`); a `documentNo`
you pass is kept unchanged. Retry with the same `DocumentData`, not with the generated number.

## 2. Create (your app's draft)

Keep the business document (purchase receipt, delivery note, opname sheet) in your own tables while it
is a draft. Inventory has no draft API: calling `post()` is the commit point.

## 3. Post

```php
use ESolution\Inventory\DTO\DocumentData;
use ESolution\Inventory\DTO\LineData;
use ESolution\Inventory\Facades\Inventory;

$document = Inventory::post(new DocumentData(
    type: 'purchase_receipt',
    organizationId: $receipt->organization_id,
    trxDate: $receipt->date->toDateString(),
    externalId: "purchase-receipt:{$receipt->id}",     // stable: retries return the same document
    lines: $receipt->lines->map(fn ($l) => new LineData(
        itemId: $l->item_id,
        uomId: $l->uom_id,
        warehouseId: $receipt->warehouse_id,
        qty: (string) $l->qty,                           // numeric strings, never float
        unitCost: (string) $l->unit_cost,
    ))->all(),
    sourceType: $receipt::class,
    sourceId: (string) $receipt->id,
    additionalJournalLines: [                            // inbound docs: caller supplies the credit side
        ['mapping_key' => 'purchase_credit_ap_k', 'amount' => $receipt->total],
    ],
));

$receipt->update(['inventory_document_id' => $document->id, 'status' => $document->status->value]);
```

- Idempotent per `(organization_id, source_type, external_id)`; same key with a different payload is rejected.
- Registered types: in `purchase_receipt`, `customer_return`, `positive_adjustment`, `production_receipt`,
  `recipe_receipt`, `purchase`, `sales_return`; out `goods_issue`, `sales_delivery`, `supplier_return`,
  `negative_adjustment`, `scrap`, `production_consumption`, `recipe_consumption`, `work_order_parts_issue`,
  `sale`, `purchase_return`; count `stock_count`, `stock_opname` (qty = physical count, not the difference).
- Transfers use `Inventory::transfer(new TransferData(...))`, not `post()`.

## 4. Approve (when approval-flow is installed)

- The bridge calls `checkApprovalRequired(module: <document type>, action: 'create', ...)`. No matching
  rule → posts immediately. Matching rule → document `status = waiting_approval`, **no stock effect yet**.
- Approvers act through approval-flow (`POST /api/approval/{instanceId}/approve`). approval-flow writes
  `inv_documents.approval_status`; the package observer then resumes posting exactly once
  (approved → `posted`; rejected → `inventory.approval.rejection_status_map`, default `draft`).
- Required: `approval-flow.default_status_field = 'approval_status'`, a resolvable
  `approval-flow.identity_resolver` (2.x default `Drivers\AuthIdentityResolver`; a published 1.x config naming
  `SharedDbTenantResolver` fails with "Target class ... does not exist"), active workflows + rules whose `module`
  is the document type.
- Approval tenancy comes from laravel-support's `TenantResolver`: approving from a job or command needs
  `app(TenantResolver::class)->runAs($tenantId, fn () => ...)`.
- Never set `approved` from user input to skip approval. `Inventory::resumeApproved($id)` only works on a
  document approval-flow already approved.

## 5. Posted → accounting

- With `inventory.accounting.enabled = true` the journal is posted **after the inventory transaction
  commits** via laravel-accounting `journalByMapping()` (`source_type` = Document morph class,
  `source_id` = document id). Idempotent per source; do not post a second journal yourself.
- `service_code_map[<type>]`: missing key fails closed, `null` skips accounting, an array means you must
  pick one with `DocumentData::$accountingServiceCode`.
- Caller-owned lines (AP, cash, revenue, VAT) go in `additionalJournalLines`; each `mapping_key` must start
  with the lowercase service code + `_` (e.g. `purchase_credit_`). Core adds only inventory cost lines.
- Adjustments, counts and supplier returns need `document_mapping_keys.<type>` roles (see reference.md).
- laravel-accounting 5 resolves non-dynamic lines through account roles (`persediaan`, `utang_usaha`,
  `penyesuaian_persediaan`, ...): map them (`PUT account-roles/{role}`) and keep `php artisan accounting:doctor` at
  exit 0. VAT purchases: `PURCHASE_CREDIT_VAT` / `PURCHASE_CASH_VAT` (`*_vat_d` on role `ppn_masukan`).

## 6. Stuck / failed journals

Mapping errors (missing `service_code_map` entry, wrong key prefix, inbound document without a credit
line, missing `document_mapping_keys` role) are checked inside the posting transaction and roll the whole
posting back. A failure of the journal call itself (after commit) does not: the document stays `posted`,
`accounting_error` is stored and `Events\AccountingSyncFailed($document, $exception)` fires.

```bash
php artisan inventory:accounting:sync --list   # id, type, error of posted docs without a synced journal
php artisan inventory:accounting:sync          # re-send (idempotent); or Inventory::syncAccounting($id)
```

Fix the cause first (closed period, missing mapping key, inactive account), then sync. Run sync outside a
DB transaction. Alert on `AccountingSyncFailed` (listener → log/notify).

## 7. Reverse

```php
use ESolution\Inventory\DTO\ReversalRequest;

$reversal = Inventory::reverse(new ReversalRequest(
    documentId: $document->id,
    reason: 'Wrong supplier',
    externalId: "purchase-receipt:{$receipt->id}:reverse",   // default "reversal:{documentId}"
));
```

- Once per document (one pending or posted reversal). Restores exact original cost layers.
- Moving/weighted average: only while the document is still the last movement in its cost pool; otherwise
  post a new adjustment instead.
- If the original journal is pending/failed, sync it first; the reversal then calls
  `JournalService::reverse()` (journals are never edited).
- May itself need approval (module `reversal`); a rejected reversal is always `cancelled`.

## 8. Decimals

- Quantities and costs: bcmath numeric strings via `ESolution\Inventory\Support\Decimal` (scale 6,
  `decimal(24,6)`, half away from zero). `Decimal::of()` rejects NaN, INF and scientific notation.
- Accounting rounds each journal line to 2 dp (`accounting.money.scale`): reconcile on the journal, not on
  6-dp inventory values.
- `int|float|string` is accepted by DTOs for compatibility: pass strings.

## 9. Events

- `Events\DocumentPosted($document)`: once per document reaching `posted`, after commit; never for
  approval-paused or rolled-back documents. In-process, not retried: queue irreversible side effects.
- `Events\ReorderPointReached($notification)`: after commit, once per newly opened reorder notification.

## Testing

Real migrations on SQLite; call the facade. Leave accounting/approval packages absent (Null bridges) or
bind doubles for `Contracts\AccountingJournalGateway` / `Contracts\ApprovalWorkflowGateway` (shape:
package `tests/Fakes/FakeAccountingJournalGateway.php`, `FakeApprovalWorkflowGateway.php`). Assert: retry
with same `externalId` returns the same document; reversal twice is rejected; `Event::fake([DocumentPosted::class])`
not dispatched while `waiting_approval`.
