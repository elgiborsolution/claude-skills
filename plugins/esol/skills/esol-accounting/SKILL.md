---
name: esol-accounting
description: Work with elgibor-solution/laravel-accounting ^5.0 in a Laravel app - install and accounting:doctor, chart of accounts template (SAK, dagang/jasa/manufaktur, PT/CV/UD/koperasi), account roles instead of account codes, posting business events with journalByMapping service templates, Indonesian tax (PPN 12% DPP nilai lain 11/12, PPnBM, PPh 21/22/23/4(2)/26, faktur and bupot data, PPN netting, masa reports), SAK statements, month and year closing per entity, opening balances, importing an existing ledger, dual-write and cut-over, upgrading 4.x to 5.0, Accounting::fake tests. Use when code posts or reads journals or tax, sets up or maps accounts, or the request mentions jurnal, buku besar, neraca, neraca saldo, laba rugi, arus kas, PPN, PPh, faktur pajak, bukti potong, tutup buku, saldo awal, pemetaan akun, bagan akun, or pindah dari sistem akuntansi lama.
---

# laravel-accounting 5.0

Source of truth: the installed `vendor/elgibor-solution/laravel-accounting/` (`AGENTS.md` = full API, `README.md`,
`UPGRADE.md`, `docs/coa.md` roles + service lines, `docs/tax.md`, `docs/adoption.md`, `docs/openapi.json`). Check
`composer show elgibor-solution/laravel-accounting`: on 4.x follow its own docs or upgrade (section 9). Grep before
using any class, method, key or command here. Tax templates, report list, adoption detail: [reference.md](reference.md).

Requires PHP ^8.3 + `ext-bcmath`, Laravel 12/13, laravel-support ^1.1. A Laravel 11 app (Financia) upgrades Laravel
first.

## 1. Install and check

```bash
composer require elgibor-solution/laravel-accounting:^5.0
php artisan accounting:install --industry=dagang --entity=pt --tier=sak_ep --tenancy=connection --no-interaction
php artisan accounting:doctor            # exit 1 = errors; --json --tenant= --deep
```

- `accounting:install` is idempotent: config, migrate, seed the CoA template + roles + services + tax codes, sync
  permissions (laravel-authentication), run the doctor; returns its exit code. No separate `db:seed`. Column tenancy
  seeds per `--tenant=`; stancl `--tenants`.
- Template: industry `dagang` | `jasa` | `manufaktur`, entity `pt` | `cv` | `ud` | `koperasi`, tier `sak_indonesia` |
  `sak_ep` | `sak_emkm`, `--locale=id|en`. Later: `accounting:coa:seed [--sync]`.
- Run `accounting:doctor` after any change to roles, services, config or migrations, and before saying an integration
  works. It checks schema, guards, permissions, tenancy, required roles, mapped accounts, `saldo_laba`, account
  attributes, periods, balances, tax codes/services, closed years.

## 2. Roles, not account codes

Never hard-code `110101` / `1001` or derive a class from a code's first digit (attributes such as `account_type`,
`normal_balance`, `cash_flow_tag` are explicit and validated on save). Service lines and app code use role keys.

```php
use ESolution\LaravelAccounting\Facades\Accounting;

$kas = Accounting::roles()->resolveOrFail('kas');                         // account id; unmapped = 500 ACCOUNTING_MISCONFIGURED
$rev = Accounting::roles()->resolve('pendapatan_penjualan', ['branch_id' => 'JKT']);   // product > counterparty > branch > entity > default
Accounting::roles()->assign('pendapatan_penjualan', $accountId, 'product', 'SKU-1');   // scoped override
Accounting::roles()->missingRequired();
```

- Required: `kas`, `bank`, `piutang_usaha`, `persediaan`, `ppn_masukan`, `utang_usaha`, `ppn_keluaran`, `saldo_laba`,
  `pendapatan_penjualan`, `beban_pokok_penjualan`. Full list: `docs/coa.md`.
- HTTP: `GET account-roles` (`missing_required`), `PUT account-roles/{role}` (`account_id`, `scope_type` + `scope_id`).
- App roles: `config/accounting.php` `'roles' => ['extra' => ['bank_bni' => ['type' => 'asset', 'required' => false,
  'label' => 'Bank BNI']]]`, then map them.

## 3. Post business events through templates

A seeded service (`Enums\AccountingServiceCode`) has mapping lines with roles; the app sends amounts per mapping key.

```php
$journal = Accounting::journal()->journalByMapping([
    'service_code' => 'PURCHASE_CREDIT',
    'trx_date' => $po->date->toDateString(),
    'reference_no' => $po->number,
    'source_type' => 'purchase_order', 'source_id' => (string) $po->id,
    'branch_id' => $po->branch_id,                                   // optional dimensions: entity_id, branch_id
    'idempotency_key' => "purchase:{$po->id}:receive",               // stable per business event
    'items' => [
        ['mapping_key' => 'purchase_credit_inventory_d', 'amount' => $po->total],   // D persediaan
        ['mapping_key' => 'purchase_credit_ap_k', 'amount' => $po->total],          // K utang_usaha
    ],
]);
```

- Every `is_required` key must be present (`'0'` when unused; zero lines are skipped). Amounts >= 0, decimal strings
  via `Support\Money`, balanced. Lines per service: `docs/coa.md` or `GET services`.
- Dynamic lines (`is_dynamic`) take the item's `account_id`; other lines use the role (with scoped overrides).
- No fitting service: add one (`POST services` with role-based mappings) instead of `journalManual()` lines in app code.
  `journalManual()` is for adjustments / admin screens (`details[] {account_id|account_code, type D/K, amount}`,
  `post: false` = draft).
- Line dimensions: `project_id`, `cost_center_id`, `counterparty_type` + `counterparty_id`, `currency_code`,
  `exchange_rate`, `amount_foreign`.
- `source_type` must not be `YEAR_END_CLOSING`, `MANUAL_JOURNAL`, `OPENING_BALANCE`, `LEGACY_IMPORT` (reserved).
- HTTP equivalent: `POST journals/mapped` (`Idempotency-Key` header; 201 created, 200 repeat).

## 4. Idempotency and transactions

- Same `idempotency_key` + same payload = the first journal (even reversed, even after close), nothing written.
  Same key + different payload = 409 `IDEMPOTENCY_KEY_REUSED`. Keep keyed payloads deterministic (no `now()` in
  descriptions); a real correction is a reversal plus a new key.
- Call `journalByMapping()` / `taxPosting()` **outside** your own `DB::transaction` (inside one a concurrent duplicate
  throws `DuplicateJournalException`, 409). Pattern: save your row in a short transaction, post the journal after it,
  then store `journal_id` under `lockForUpdate`.
- Retryable sources (webhooks, queued listeners, approval events, jobs) always pass a key.

## 5. Corrections and lifecycle

- `draft -> posted -> reversed`. Never update/delete posted journals or write `acc_*` with the query builder (MySQL /
  PostgreSQL triggers refuse it; raw writes also break `acc_daily_balances`).
- `Accounting::journal()->reverse($id, 'Alasan', $date = null, ['tax_document' => [...]])`: `$date` `today` |
  `original` | `next_open_period` | `Y-m-d`; journals with tax lines default to `original` (period open) else
  `next_open_period`. Once per journal. Year-end closing journals: `reopenYear()` only (409 `JOURNAL_NOT_REVERSIBLE`).
- Approval before posting: bind `Contracts\JournalApprovalGate` (`allows(JournalEntry): bool`; false keeps drafts).
  No approval-flow bridge: with laravel-approval-flow, post the journal in your `ApprovalCompleted` listener.

## 6. Indonesian tax

```php
Accounting::tax()->ppn('1000000', 'PPN_UMUM', '2026-03-10');   // dpp_nilai_lain 916667.00, ppn 110000.00, kode_transaksi 04

Accounting::taxPosting()->salesWithPpn([
    'price' => '1000000', 'trx_date' => '2026-03-10', 'idempotency_key' => "faktur:{$invoice->id}",
    'reference_no' => $invoice->number, 'counterparty' => ['name' => 'PT Pembeli Jaya', 'npwp' => '0123456789012345'],
]);   // Dr Piutang Usaha 1.110.000 / Cr Pendapatan 1.000.000 / Cr PPN Keluaran 110.000 + tax line

Accounting::taxPosting()->attachDocument($taxLineId, $nomorFaktur, '2026-03-10');   // NSFP from Coretax, filled once
```

- Never hand-compute PPN/PPh: `Accounting::tax()` (bcmath, whole rupiah, date-effective `acc_tax_codes`). PPN umum =
  12% x DPP Nilai Lain 11/12 since 2025.
- Templates: `salesWithPpn`, `salesReturn`, `purchaseWithPpn` (+ `withholding`), `purchaseReturn`, `ppnNetting($masa)`,
  `vendorPaymentWithholding`, `customerPaymentWithholding`, `payroll`, `pph25Installment`, `currentIncomeTax`,
  `deferredTax`. Raw tax lines: `items[].tax_lines[]` on `journalByMapping()`.
- Faktur (NSFP) and bupot numbers are issued by DJP/Coretax: store, never generate. No Coretax XML export in 5.0.
- `ppnNetting` / `currentIncomeTax` stale = 409 `TAX_NETTING_OUTDATED` (`posted`, `current`, `delta`): reverse, rerun.
- Reports: `Accounting::taxReports()` (`ppnMasa`, `pphMasa`, `bupotRegister`, `fiscalReconciliation`, `calendar`).

## 7. Statements and closing

- `Accounting::statements()`: `financialPosition`, `profitOrLoss`, `changesInEquity`, `cashFlow` (indirect | direct),
  `trialBalance`, `generalLedger`, `generalJournal`; filters `entity_id`, `branch_id`, `project_id`,
  `cost_center_id`; HTTP `GET statements/*` (`format=csv`). Do not use `ReportService` / `reports/*` (deprecated) or
  SQL over `acc_*` for figures.
- Month: `accounting:close-month {year} {month} [--soft] [--reopen]`; year: `accounting:close-year {year} [--reopen]`
  (all months closed; one closing journal per entity into its `saldo_laba` account). Closed period =
  `PeriodLockedException`.

## 8. Existing ledger (adoption)

Follow `docs/adoption.md`: install next to the old ledger -> doctor clean -> map old codes (`legacy-map.csv`) and
roles -> `accounting:import-legacy` (history, resumable, verified) **or** `accounting:opening-balance` at the cut-over
day -> dual-write business events for a full month, compare `statements/trial-balance` daily -> cut over. A 4.x
package chart: `accounting:coa:migrate --map=... --dry-run`. Commands and flags: [reference.md](reference.md).

## 9. Upgrading 4.x -> 5.0

`vendor/elgibor-solution/laravel-accounting/UPGRADE.md`: back up; MySQL guard privileges (or
`ACCOUNTING_DATABASE_GUARDS=false`); `composer require ...:^5.0`; `migrate` (backfills `acc_daily_balances`);
`accounting:coa:migrate --map=database/seeders/data/coa/legacy-4x-map.csv` (5.0.1+ resolves it from the package dir; no `vendor/...` path; an unmapped role fails with `mapping_role_unmapped`)
(`--dry-run` first); `accounting:install --no-interaction`; doctor until 0. Code: match exception classes / `error_code`
not message text (messages are Indonesian by default), reversed journals have status `reversed`, key reuse with a new
payload is 409, reserved source types refused, `reverse()` signature grew.

## 10. Indonesian names

User-visible text uses SAK / KBBI terms: Liabilitas, Utang, Saldo Laba, Beban Pokok Penjualan, Aset, Dibayar di Muka,
Laporan Posisi Keuangan, Laba Rugi, Arus Kas, Neraca Saldo, Buku Besar, Jurnal Umum. Never Hutang, Kewajiban, Laba
Ditahan, Harga Pokok Penjualan, Aktiva, "PPN 11%". Prefer the package labels (`lang/id`).

## 11. Tests

```php
Accounting::fake();                                   // in-memory; same posting rules; accounts from the template
$this->postJson('/api/purchase-orders/1/receive')->assertOk();
Accounting::assertJournalPosted('PURCHASE_CREDIT', fn ($j) => $j->amount('purchase_credit_ap_k') === '2500000.00');
Accounting::assertBalanced();
Accounting::assertTaxLine(['tax_code' => 'PPN_UMUM', 'amount' => '110000.00'], 'TAX_SALES_PPN');
```

Real DB: `use ESolution\LaravelAccounting\Testing\InteractsWithLedger;` (`installLedger()`, `assertLedgerBalanced()`,
`assertAccountBalance('persediaan', '2500000.00')`). Test the retry (same key twice = one journal) and a changed
payload (409).

## Done when

- [ ] No account codes / ids in app code; roles mapped; `accounting:doctor` exits 0.
- [ ] Business events via services or `taxPosting()`, keyed, outside transactions; corrections by `reverse()`.
- [ ] Tax via `tax()` / templates; faktur/bupot numbers stored, not generated.
- [ ] Labels in SAK terms; tests with `Accounting::fake()` or `InteractsWithLedger`.
