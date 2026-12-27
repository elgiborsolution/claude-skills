# Inventory reference (laravel-inventory, current main)

## DTO constructors (`ESolution\Inventory\DTO\`, use named arguments)

- `DocumentData(string $type, int $organizationId, string $trxDate, array $lines, ?string $externalId = null,
  string $sourceType = 'inventory', ?string $sourceId = null, ?string $partyType = null, ?string $partyId = null,
  array $meta = [], array $additionalJournalLines = [], ?string $accountingServiceCode = null,
  mixed $tenantIdentity = null, string $approvalAction = 'create', array $approvalData = [],
  array $approvalMetadata = [], array $reservationConsumptions = [], ?string $documentNo = null)`; `documentNo`
  is stored unchanged; null + `inventory.numbering.enabled` = auto number (4.5)
- `LineData(int $itemId, int $uomId, int $warehouseId, int|float|string $qty, ?int $storageLocationId = null,
  int|float|string $qtyBonus = 0.0, int|float|string|null $unitCost = null, ?int $batchId = null,
  ?int $serialId = null, array $meta = [], int|float|string|null $transactionPrice = null,
  int|float|string $discountPerUnit = 0.0, int|float|string|null $totalCost = null)`
- `TransferData(int $organizationId, int $targetWarehouseId, string $trxDate, string $externalId, array $lines,
  string $sourceType = 'inventory', ?string $sourceId = null)`; target rack per line in meta
  `target_storage_location_id`.
- `ReversalRequest(int $documentId, string $reason, ?string $externalId = null)`

## Facade `ESolution\Inventory\Facades\Inventory`

`post`, `transfer`, `reverse`, `resumeApproved(int)`, `syncAccounting(int): ?string`,
`reserve(int $itemId, $qty, int $warehouseId, string $sourceType, string $sourceId)`,
`release(int $id, $qty = null)`, `consume(int $id, $qty, string $key, ?int $lineId = null)`,
`availability(int $itemId, int $warehouseId)`, `stockCard(int $itemId, int $warehouseId, ?int $storageLocationId = null)`,
`movements(...)`, `valuation(string $scopeType, int $scopeId, ?int $itemId = null)`, `lock`, `freeze`, `unlock`,
`defineKit`, `reserveKit`, `kitAvailability`.

Not idempotent: `reserve()`, `lock()`, `freeze()`, partial `release()`. Guard them with your own unique key.

## Document status (`ESolution\Inventory\Enums\DocumentStatus`)

`draft`, `submitted`, `waiting_approval`, `approved`, `posted`, `completed`, `cancelled`, `reversed`.
Core owns `status`; approval-flow owns `approval_status` (`pending_approval`, `approved`, `rejected`, `cancelled`).

## Accounting config (`config/inventory.php` → `accounting`)

```php
'accounting' => [
    'enabled' => true,
    'service_code_map' => [
        'purchase_receipt' => 'PURCHASE_CREDIT',
        'goods_issue' => ['SALES_CASH', 'SALES_CASH_VAT', 'SALES_CREDIT', 'SALES_CREDIT_VAT'], // pick via accountingServiceCode
        'sales_delivery' => ['SALES_CASH', 'SALES_CASH_VAT', 'SALES_CREDIT', 'SALES_CREDIT_VAT'],
        'customer_return' => 'SALES_RETURN',
        'supplier_return' => 'PURCHASE_RETURN',
        'positive_adjustment' => 'STOCK_ADJUSTMENT_PLUS',
        'negative_adjustment' => 'STOCK_ADJUSTMENT_MINUS',
        'warehouse_transfer.intra_company' => null,          // default: no journal
        'warehouse_transfer.cross_company' => 'STOCK_TRANSFER',
        'warehouse_transfer' => 'STOCK_TRANSFER',             // inter-account transfers (TransferReversalService)
        // stock_count / stock_opname: set explicitly when accounting is enabled
    ],
    'document_mapping_keys' => [
        // roles → full laravel-accounting mapping_key, prefixed with the lowercase service code
        'supplier_return' => [
            'payable_debit' => 'purchase_return_..._d', 'inventory_credit' => 'purchase_return_..._k',
            'gain_credit' => '...', 'loss_debit' => '...',
        ],
        'warehouse_transfer' => ['inventory_debit' => '...', 'inventory_credit' => '...'], // must be is_dynamic
    ],
    'warehouse_inventory_accounts' => [/* warehouse id => account id, 'default' => id */],
    'tenant_payload_key' => null,   // set + DocumentData::$tenantIdentity if the journal payload needs a tenant
],
```

Roles per operation (only when amount > 0):

| Operation | Roles |
|---|---|
| Positive adjustment / count gain | `inventory_debit`, `gain_credit` |
| Negative adjustment / count loss | `loss_debit`, `inventory_credit` |
| Supplier return | `payable_debit`, `inventory_credit`; `gain_credit` or `loss_debit` for the refund vs book-cost difference |
| Warehouse transfer (different accounts) | `inventory_debit`, `inventory_credit` (dynamic keys) |

Core never guesses mapping keys: every key must exist in the app's laravel-accounting catalog
(`acc_service_accounts`). Run `php artisan inventory:accounting:validate` after changes.

Inbound documents (`purchase_receipt`, `customer_return`, ...) carry only the inventory debit; without a
credit line in `additionalJournalLines` the posting is rejected before stock moves.

## Approval prerequisites

- `approval-flow.default_status_field = 'approval_status'` (global: every app approvable then uses that column).
- `inventory.approval.register_approvable_types = true` (default) adds the Document morph class to
  `approval-flow.approvable_types` with `tenant_column = organization_id`.
- Rules' `module` = document type (`purchase_receipt`, ...), `warehouse_transfer` or `reversal`; action `create`.
- `inventory.approval.rejection_status_map`: per type `draft` (default) or `cancelled` only.

## Config keys that do nothing (do not rely on them)

`costing.negative_stock_cost` and `events.after_commit` are present but not read.

## Bundled vertical modules

`asset`, `automotive`, `food`, `healthcare`, `library`, `manufacturing`, `project`, `retail`, `wms`: activate
with `php artisan config:clear && php artisan vendor:publish --tag=inventory-<module>-config && php artisan migrate`,
check with `php artisan inventory:modules`.
