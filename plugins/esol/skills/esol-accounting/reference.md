# laravel-accounting 5.1 reference

Checked against laravel-accounting 5.1.0 (`AGENTS.md`, `docs/coa.md`, `docs/tax.md`, `docs/adoption.md`, 5.1 docs below). The
installed copy wins when it differs.

## Facade `ESolution\LaravelAccounting\Facades\Accounting`

`journal()` (`JournalService`), `roles()` (`AccountRoleService`), `statements()` (`StatementService`), `closing()`
(`ClosingService`), `tax()` (`TaxService`), `taxPosting()` (`TaxPostingService`), `taxReports()` (`TaxReportService`),
`coa()`, `mapping()`, `service($code)`, `catalog()` (`ServiceCatalog`), `report()` (4.x `ReportService`, deprecated),
`fake($template = [])`; 5.1: `fixedAssets()`, `openItems()`, `subledger()`, `bankReconciliation()`, `budgets()`,
`exchangeRates()`, `fx()`.

## Tax posting templates (`Accounting::taxPosting()`)

Common keys: `trx_date`, `idempotency_key`, `reference_no`, `description`, `source_type`, `source_id`, `entity_id`,
`branch_id`, `counterparty` {name, npwp, nik, nitku, country}, `document_number`, `document_date`, `facility_code`;
dynamic accounts `*_account_id`. All go through `journalByMapping()` on `TAX_*` services.

| Method | Journal (example from `docs/tax.md`) |
|---|---|
| `salesWithPpn(['price' => 1000000])` | Dr Piutang Usaha 1.110.000 / Cr Pendapatan 1.000.000 / Cr PPN Keluaran 110.000 (`tax_code` `PPN_PEMUNGUT_PEMERINTAH`, `PPN_DIBEBASKAN`, `PPN_MEWAH` + `ppnbm_rate`, ...; `cost` adds HPP) |
| `salesReturn(['price' => 200000, 'reference_document_number' => '<faktur>'])` | Dr Retur Penjualan / Dr PPN Keluaran / Cr Piutang (masa of the retur) |
| `purchaseWithPpn(['price' => 10000000, 'withholding' => ['tax_code' => 'PPH23_JASA_TEKNIK']])` | Dr Beban/Persediaan 10.000.000 / Dr PPN Masukan 1.100.000 / Cr Utang Usaha 10.900.000 / Cr Utang PPh 23 200.000 (`creditable: false` capitalises PPN) |
| `purchaseReturn([...])` | Dr Utang Usaha / Cr Persediaan / Cr PPN Masukan |
| `ppnNetting('2026-03', ['entity_id' => ...])` | PPN Keluaran vs Masukan into PPN Kurang / Lebih Bayar; idempotent per masa + entity; `branch_id` refused |
| `vendorPaymentWithholding(['amount' => ..., 'withholding' => ['tax_code' => 'PPH42_SEWA_TANAH_BANGUNAN', 'gross' => ...]])` | Dr Utang Usaha / Cr Bank (net) / Cr Utang PPh |
| `customerPaymentWithholding([... 'withholding' => ['tax_code' => 'PPH23_JASA_TEKNIK', 'gross' => ...]])` | Dr Bank / Dr PPh 23 Dibayar di Muka / Cr Piutang |
| `payroll(['employees' => [...]])` | Dr Beban Gaji / Cr Utang PPh 21 / Cr Utang BPJS / Cr Utang Gaji (TER monthly, `annual` for the last masa) |
| `pph25Installment(['amount' => ...])` | Dr PPh 25 Dibayar di Muka / Cr Bank |
| `currentIncomeTax(['year' => 2026, 'current_tax' => ...])` | Dr Beban Pajak Kini / Cr PPh 22/23/24/25 Dibayar di Muka / Cr Utang PPh 29 (or Dr PPh Lebih Bayar) |
| `deferredTax(['kind' => 'asset', 'temporary_difference' => ...])` | Aset/Liabilitas Pajak Tangguhan vs Beban Pajak Tangguhan (not SAK EMKM) |
| `attachDocument($taxLineId, $number, $date)` | Fill the DJP faktur / bupot number once after posting |

Calculator `Accounting::tax()`: `ppn($price, $code, $date, $options)`, `withholding($code, $gross, $hasNpwp, $date,
$options)`, `pph21Monthly($gross, $ptkpStatus)`, `pph21Daily`, `pph21Annual(array)`, `corporateIncomeTax($pkp,
$turnover)`, `pph25Installment`, `deferredTax`, `round`, `floorThousand`. Codes: `TaxCode::effective($code, $date)`;
new rates are new versions (`POST tax-codes`, later `effective_from`), never edits of a used code.

Raw tax line on a mapped item (`items[].tax_lines[]`, `Support\Tax\TaxLineData`): `tax_code`, `direction`
(`output`|`input`), `dpp`, `dpp_nilai_lain`, `rate`, `amount`, `ppn_creditable`, `counterparty_name`,
`counterparty_npwp` (16 digits; 15-digit NPWP gets a leading `0`), `counterparty_nik`, `counterparty_nitku`,
`counterparty_country`, `document_number`, `document_date`, `reference_document_number`, `masa` (`YYYY-MM`),
`credit_masa`, `facility_code`, `kode_transaksi`, `coretax_object_code` (`NN-NNN-NN`).

Reports (`Accounting::taxReports()` / `GET tax/reports/*`, `format=csv` needs `Accounting.TaxReports.Export`):
`ppnMasa($masa)` / `ppnSummary` (`ppn-masa`), `pphMasa($masa, 'output'|'input')` (`pph-masa`),
`bupotRegister($masa, $taxType)` (`bupot`), `fiscalReconciliation($year)`, `calendar($year)` (weekends shifted,
national holidays not applied).

## Opening balance and legacy import

```bash
php artisan accounting:opening-balance saldo-awal.csv --date=2026-01-01 [--entity= --branch= --tenant= --dry-run --replace]
php artisan accounting:import-legacy financia --map=legacy-map.csv --from=2025-01-01 --to=2025-12-31 --dry-run [--json]
php artisan accounting:import-legacy export-2025.csv --source-name=kasir-lama --map=legacy-map.csv --dry-run
php artisan accounting:coa:migrate --map=<file.csv> [--industry= --entity= --tier= --dry-run]   # 4.x package chart
```

- Opening CSV `account_code,debit,credit,description`, plain digits with a dot (`1500000.50`, never `1.500.000`),
  comma-separated. One active opening journal per date + entity + branch; a different file = 409
  `ACCOUNTING_OPENING_BALANCE_CONFLICT` unless `--replace`. Date it on the cut-over day (statements show it as saldo
  awal). `opening_balance.difference_role` can absorb a difference. HTTP `POST opening-balances`.
- `legacy-map.csv` = `legacy_code,account_code`. Sources: a CSV (`legacy_id,date,account_code,debit,credit` + optional
  dimensions; needs a stable `--source-name`), a DB source in `config('accounting.legacy_sources')`, or a class
  implementing `Contracts\LegacyJournalSource`. Key `legacy:{source}:{legacy id}`: resumable; balanced journals
  only; per-month verification; exit 1 on any mismatch. Import into open months, then close them.
- Dual-write: after the old transaction commits, an after-commit job posts the same business event with
  `journalByMapping()` / `taxPosting()` and key `<app>:{old id}`; compare `GET statements/trial-balance` daily; fix roles
  with `PUT account-roles/{role}`, wrong package journals by reversal. Cut-over checklist: `docs/adoption.md` §7.

## Tenancy and dimensions

- `accounting.tenancy.mode` (`ACCOUNTING_TENANCY_MODE`): `connection` (default, DB per tenant or single DB) or
  `column` (`tenant_id` on every row from `TenantResolver`; no tenant = 403 `ACCOUNTING_TENANT_REQUIRED`). Jobs:
  `TenantResolver::runAs()`; commands `--tenant=`; raw reads in column mode: `AccountingTenancy::scope()`.
- `acc_daily_balances` is updated while posting; after raw SQL writes: `accounting:rebuild-balances [--from= --to=]`.

## Permissions

`Accounting.Categories|Accounts|Services.{View,Create,Edit,Delete}`, `Accounting.Journals.{View,Create,Edit,Delete,Post,Reverse}`,
`Accounting.OpeningBalances.Create`, `Accounting.Reports.{View,Export}`, `Accounting.Roles.{View,Edit}`,
`Accounting.Periods.{View,Close,Reopen,PostSoftClosed,CloseYear,ReopenYear}`, `Accounting.AuditLogs.View`,
`Accounting.TaxCodes.{View,Create,Edit}`, `Accounting.TaxReports.{View,Export}`; 5.1: `Accounting.Receivables.View`,
`Accounting.Payables.View`, `Accounting.OpenItems.Allocate`, `Accounting.BankReconciliations.{View,Create,Match,Close}`,
`Accounting.FixedAssets.{View,Create,Edit,Delete,Depreciate,Dispose}`, `Accounting.Budgets.{View,Create,Edit,Approve,Delete}`,
`Accounting.ExchangeRates.{View,Create,Edit,Delete}`, `Accounting.Fx.Revalue`. Synced by `accounting:install`; a
published `permissions` block must carry the 5.1 keys (else those routes deny).

## Events

`Events\JournalPosted`, `JournalReversed`, `PeriodClosed`, `PeriodReopened`, `YearClosed`, `YearReopened`
(after commit, each with `tenantId`).

## Errors

| Code | Meaning / fix |
|---|---|
| 409 `IDEMPOTENCY_KEY_REUSED` | Same key, different payload. Deterministic payloads; correction = reverse + new key |
| 409 `JOURNAL_DUPLICATE_IDEMPOTENCY_KEY` (`DuplicateJournalException`) | Concurrent duplicate inside a caller transaction. Post outside it / retry |
| 500 `ACCOUNTING_MISCONFIGURED` (message `roles.unmapped`) | Role without account (`resolveOrFail`, year-end `saldo_laba`). `PUT account-roles/{role}` |
| 422 `JOURNAL_INVALID_LINE` "Kunci pemetaan dinamis ... memerlukan account_id" | Also raised when a non-dynamic line's role is unmapped. Map the role |
| 409 `TAX_NETTING_OUTDATED` | Settlement stale (`posted`, `current`, `delta`). Reverse it, rerun (`:v2`) |
| 409 `JOURNAL_NOT_REVERSIBLE` | Year-end closing journal. `reopenYear()` |
| 409 `JOURNAL_ALREADY_REVERSED`, `JOURNAL_IMMUTABLE` | One reversal per journal; posted rows are never edited |
| 409 `ACCOUNTING_PERIOD_LOCKED` / `ACCOUNTING_PERIOD_STATE` | Closed period / invalid close-reopen transition |
| 409 `ACCOUNTING_STRUCTURE_LOCKED` | Account with postings reclassified. `accounting:coa:migrate` |
| 409 `TAX_LINES_REQUIRED`, `TAX_CODE_IN_USE` | Resend `tax_lines` on `updateDraft()`; version a used tax code |
| 409 `ACCOUNTING_JOURNAL_APPROVAL_PENDING` | `JournalApprovalGate` refused posting |
| 422 `JOURNAL_UNBALANCED`, `TAX_CODE_NOT_EFFECTIVE` | Debit != kredit; no tax code version for the date |
| 409 `ACCOUNTING_SUBLEDGER_STATE` | Closed bank reconciliation session changed; no reopen in 5.1 |
| 409 `BUDGET_STATUS_INVALID`, `BUDGET_VERSION_CONFLICT` | Approved/locked budget edited (copy a new version); concurrent duplicate version (retry) |
| 409 `FX_REVALUATION_OUTDATED` | Month revalued with other figures. `--redo` |
| 422 `EXCHANGE_RATE_NOT_FOUND` | No rate of that source within `fx.max_rate_age_days`. `POST exchange-rates` |
| 422 `taxpayer.npwp` / `lines.<id>` (Coretax) | No per-tenant taxpayer (`exports.tenants` / provider); invalid tax lines, all listed |
| 501 `EXPORT_LIBRARY_MISSING` | XLSX/PDF without `phpoffice/phpspreadsheet` / `dompdf/dompdf` |

## 5.1 modules

Checked against tag `5.1.0` (`a8be551`). All tables carry `tenant_id`; money is bcmath strings; commands take `--tenant=`.

### Fixed assets (`docs/fixed-assets.md`, `Accounting::fixedAssets()` = `FixedAssetService`)

- `saveCategory(array, ?FixedAssetCategory)`, `deleteCategory()`, `saveAsset(array, ?FixedAsset)`, `deleteAsset()`,
  `commercialSchedule()`, `fiscalSchedule()` (`Enums\FiscalGroup`: `bukan_bangunan_1..4`, `bangunan_permanen`,
  `bangunan_tidak_permanen`, `tanah`, `takberwujud_1..4`), `card($asset)` (Kartu Aset), `register($asOf, $filters)`
  (Daftar Aset Tetap, `temporary_difference` for PSAK 212), `annualDifferences($year)` (beda waktu; in
  `tax/reports/fiscal-reconciliation` as `beda_waktu_aset_tetap`).
- Methods `straight_line`, `declining_balance`, `none`; `accounting.fixed_assets.commercial_convention`
  (`full_month` default, `next_month`, `mid_month`); fiscal always from the acquisition month.
- Accounts from the category else roles `aset_tetap`, `akumulasi_penyusutan`, `beban_penyusutan` (intangibles
  `aset_takberwujud`, `akumulasi_amortisasi`, `beban_amortisasi`), `laba_pelepasan_aset_tetap` /
  `rugi_pelepasan_aset_tetap`; stored per asset at the first posting.
- `php artisan accounting:depreciate --period=YYYY-MM [--entity= --branch= --dry-run]` (default last month) /
  `depreciate($period, ['entity_id', 'branch_id', 'dry_run'])` / `POST fixed-assets/depreciate`: one journal per
  entity x branch, idempotent per asset x period, closed period 409 `ACCOUNTING_PERIOD_LOCKED`; reversing it frees
  the period. `dispose($asset, ['disposed_at', 'type' => 'sale'|'write_off', 'proceeds', 'proceeds_account_id'])` /
  `POST fixed-assets/{id}/dispose`. Mid-life adoption: `opening_period`. Financial fields locked after posting (409
  `ACCOUNTING_STRUCTURE_LOCKED`).

### AR/AP subledger (`docs/subledger.md`)

- `accounting.subledger.roles` (default `piutang_usaha => receivable`, `utang_usaha => payable`), `default_due_days`
  30, `aging_buckets` `[30, 60, 90]`, `auto_allocate` true, `install_backfill_limit` 5000.
- `Accounting::openItems()`: `describe($journalId, ['due_date', 'document_ref'])`, `update($itemId, ...)`,
  `allocate($debitItemId, $creditItemId, $amount = null)`, `release($allocationId, $date = null)`; HTTP
  `PATCH open-items/{id}`, `POST open-items/allocations`, `POST open-items/allocations/{id}/release`.
- `Accounting::subledger()`: `aging('receivable'|'payable', $asOf, $filters, $buckets = null, $detail = false)`,
  `statementOfAccount($kind, $counterpartyId, $from, $to, $filters)`, `items($kind, $filters)`; HTTP
  `GET receivables/{aging,statement,open-items}`, `GET payables/...` (`format=csv` + `Accounting.Reports.Export`).
- `php artisan accounting:open-items:backfill [--from= --to= --dry-run --json --summary]`: resumable, a month at a
  time. Doctor `subledger_control` (warning) compares items with the GL control balance.

### Bank reconciliation (`docs/bank-reconciliation.md`, `Accounting::bankReconciliation()`)

`create(['account_id', 'period_start', 'period_end', 'statement_closing_balance'])`, `importFile($id, $path,
$profile)` / `importLines($id, array)`, `autoMatch($id)`, `match($id, $statementLineIds, $detailIds)`,
`unmatch($id, $matchId)`, `adjust($id, $lineId, $type)` (`bank_charge`, `interest_income`, `interest_tax`; config
`accounting.bank_reconciliation.adjustments`), `report($id)`, `close($id)` (difference 0; then 409
`ACCOUNTING_SUBLEDGER_STATE`, no reopen). CSV profiles `accounting.bank_reconciliation.profiles` (`default`,
`signed`); reconcilable = roles `bank`, `kas`, `kas_kecil` or `cash_flow_tag = cash`. HTTP `bank-reconciliations*`.

### Budgets (`docs/budgets.md`, `Accounting::budgets()` = `BudgetService`)

`create(array)` (`fiscal_year`, `name`, `entity_id?`, `branch_id?`, `lines` with `account_id|account_code`,
`project_id?`, `cost_center_id?`, `amounts` [12] or `annual` + `spread` even|pattern + `pattern`), `update()`,
`replaceLines()`, `approve($id, $userId)`, `lock()`, `delete()` (drafts only, 409 `BUDGET_STATUS_INVALID`),
`copyFromBudget($id, array)`, `copyFromActuals($year, array)` (`adjust_percent`), `importCsv()`, `exportRows()`,
`report($id, $period = 12, $includeBalanceSheet = false)` (Laporan Anggaran vs Realisasi). HTTP `budgets*`,
`POST budgets/copy`. Concurrent duplicate version 409 `BUDGET_VERSION_CONFLICT`.

### Exchange rates and FX (`docs/fx.md`)

- `Accounting::exchangeRates()`: `rateFor($currency, $date, $source)` (sources `bi_kurs_transaksi`, `bi_jisdor`,
  `kmk_pajak`, `bank`, `manual`; nearest earlier of the same source within `accounting.fx.max_rate_age_days`, else
  422 `EXCHANGE_RATE_NOT_FOUND`), `convert()`, `taxBase($foreign, $currency, $date)` (KMK, whole rupiah). HTTP
  `exchange-rates*`.
- `php artisan accounting:fx-revalue --period=YYYY-MM [--entity= --branch= --source= --dry-run --redo]` /
  `Accounting::fx()->revalue()` / `POST fx/revaluations`: role `laba_rugi_selisih_kurs_belum_direalisasi`,
  auto-reversed next month, 409 `FX_REVALUATION_OUTDATED` without `--redo`. Monetary = `acc_accounts.is_monetary`
  else `cash_flow_tag`. Realised: `fx()->settlementLines([...])` -> `journalManual()` lines, role
  `laba_rugi_selisih_kurs_direalisasi`.

### Coretax XML and XLSX/PDF (`docs/coretax.md`, `docs/exports.md`)

- `php artisan accounting:coretax:export {efaktur|bppu|bp21|bpmp} --masa=YYYY-MM [--entity= --branch=
  --include-numbered --part= --output=]`; `GET tax/exports/coretax/{form}?masa=` (`Accounting.TaxReports.Export`);
  `app(Services\CoretaxExportService::class)->export($form, $masa, $options)`. Numbered and cancelled lines skipped;
  any invalid line = one 422 keyed `lines.<tax line id>`, no file; e-Faktur 1,000 per file (`part`). BPNR / BPA1
  deferred.
- `Contracts\TaxExportDataProvider`: `taxpayer(?string $entityId)`, `lineDetails(JournalTaxLine $line, string
  $form)`. Default `Support\Exports\ConfigTaxExportDataProvider` reads `accounting.exports` (`taxpayer`
  {name, npwp, nitku, entities}, `tenants`, `coretax.defaults.<form>`). Fail closed: with tenancy on only
  `exports.tenants.<tenant>`; with `entities` set `entity_id` is required; none = 422 `taxpayer.npwp`. Bind your own
  provider reading the company master in production.
- `?format=xlsx|pdf` on `statements/*` and `tax/reports/*`; `php artisan accounting:export {report} --format=
  --param=key=value`. Optional `phpoffice/phpspreadsheet`, `dompdf/dompdf` (else 501 `EXPORT_LIBRARY_MISSING`);
  `exports.xlsx_max_rows` 20000 / `exports.pdf_max_rows` 3000 (422 above).
