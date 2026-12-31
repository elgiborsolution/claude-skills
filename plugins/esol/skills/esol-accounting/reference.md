# laravel-accounting 5.4 reference

Checked against laravel-accounting 5.4.0 (5.1 modules: 5.1.0, 5.2: 5.2.1, 5.3: 5.3.0) (`AGENTS.md`, `docs/coa.md`, `docs/tax.md`, `docs/adoption.md`, 5.1 docs below). The
installed copy wins when it differs.

## Facade `ESolution\LaravelAccounting\Facades\Accounting`

`journal()` (`JournalService`), `roles()` (`AccountRoleService`), `statements()` (`StatementService`), `closing()`
(`ClosingService`), `tax()` (`TaxService`), `taxPosting()` (`TaxPostingService`), `taxReports()` (`TaxReportService`),
`coa()`, `mapping()`, `service($code)`, `catalog()` (`ServiceCatalog`), `report()` (4.x `ReportService`, deprecated),
`fake($template = [])`; 5.1: `fixedAssets()`, `openItems()`, `subledger()`, `bankReconciliation()`, `budgets()`,
`exchangeRates()`, `fx()`; 5.3: `actingAs($userKey, Closure)`.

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
php artisan accounting:coa:import <file.csv|LegacyChartSource class> [--update --dry-run --suggest-names --rename-legacy-terms]   # 5.2 own chart
php artisan accounting:roles:template [--output=peran.csv]; php artisan accounting:roles:map peran.csv [--dry-run]       # 5.2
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
`Accounting.ExchangeRates.{View,Create,Edit,Delete}`, `Accounting.Fx.Revalue`; 5.2: `Accounting.ClosingRuns.{View,Create,Retry}`,
`Accounting.ConsolidatedReports.{View,Export}`; 5.3: `Accounting.BankReconciliations.Reopen`; 5.4: `Accounting.BankReconciliations.Update`. Synced by `accounting:install`; a published `permissions` block must
carry the 5.1-5.4 keys (`closing_runs`, `consolidated_reports`, `bank_reconciliations.reopen`, `bank_reconciliations.update`), else those routes deny.

## Events

`Events\JournalPosted`, `JournalReversed`, `PeriodClosed`, `PeriodReopened`, `YearClosed`, `YearReopened`
(after commit, each with `tenantId`); 5.2: `ClosingRunStarted`, `ClosingRunCompleted`, `ClosingRunItemFailed`.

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
| 409 `ACCOUNTING_SUBLEDGER_STATE` | Closed bank reconciliation session changed (5.3: `reopen()` first); reopen before the 5.3 migration |
| 409 `ACCOUNTING_BANK_RECONCILIATION_CLOSED` / `ACCOUNTING_BANK_STATEMENT_LINE_MATCHED` / `_ADJUSTED` (5.4) | Correcting a line of a closed session (reopen), a matched line (unmatch), a line with a live adjusting journal (reverse it) |
| 409 `ACCOUNTING_BANK_RECONCILIATION_NOT_CLOSED` / `_NOT_LATEST` / `_PERIOD_CLOSED` / `_EARLIER_REOPENED` | Reopen refused (not closed, not the latest, period month closed); later session while an earlier reopened one is open |
| 409 `BUDGET_STATUS_INVALID`, `BUDGET_VERSION_CONFLICT` | Approved/locked budget edited (copy a new version); concurrent duplicate version (retry) |
| 409 `FX_REVALUATION_OUTDATED` | Month revalued with other figures. `--redo` |
| 422 `EXCHANGE_RATE_NOT_FOUND` | No rate of that source within `fx.max_rate_age_days`. `POST exchange-rates` |
| 422 `taxpayer.npwp` / `lines.<id>` (Coretax) | No per-tenant taxpayer (`exports.tenants` / provider); invalid tax lines, all listed |
| 501 `EXPORT_LIBRARY_MISSING` | XLSX/PDF without `phpoffice/phpspreadsheet` / `dompdf/dompdf` |
| 409 `ACCOUNTING_JOURNAL_GUARDED` | An app `JournalGuard` refused post / reverse / draft change; resolve the app condition |
| 409 `ACCOUNTING_CLOSING_RUN_CONFLICT` | A pending/running closing run exists for the period; wait, cancel or `--retry-failed` |
| doctor `roles_required` warning (`empty_chart`) | `--chart=none` install, chart not imported yet: `accounting:coa:import`, `accounting:roles:map` |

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
`ACCOUNTING_SUBLEDGER_STATE`; 5.3: `reopen($id, $reason)`; 5.4: `updateLine`, `deleteLine`, `updateStatementBalance`). CSV profiles `accounting.bank_reconciliation.profiles` (`default`,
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

## 5.2: combined reports, closing runs, JournalGuard, own chart

Checked against tag `5.2.1` (`53874be`).

### Combined cross-tenant reports (`docs/consolidated-reports.md`)

```php
$combined = app(\ESolution\LaravelAccounting\Services\ConsolidatedStatementService::class);
$combined->financialPosition(['toko-a', 'toko-b'], '2026-01-31', null, [], ['group_by' => 'code']);   // or 'role'
$combined->profitOrLoss($tenants, '2026-01-01', '2026-01-31');
$combined->trialBalance($tenants, '2026-01-01', '2026-01-31');
$combined->forEachTenant($tenants, fn () => Accounting::statements()->cashFlow('2026-01-01', '2026-01-31'));

$summary = app(\ESolution\LaravelAccounting\Services\ProfitLossSummaryService::class);
$summary->summary($tenants, '2026-01-01', '2026-01-31');        // KPI per tenant + total, margins, MoM/YoY
$summary->detail('toko-a', '2026-01-01', '2026-01-31');
$summary->accountBreakdown($tenants, '4101', '2026-01-01', '2026-01-31');
```

- "Gabungan": `basis: aggregation`, `eliminations: false`; no intra-group eliminations or NCI (not PSAK 110). Rows keyed
  by `account_type` + code (or role), `name_conflict` / `type_conflict` flags; a failing tenant is `status: failed`,
  `complete: false`, never dropped.
- Services take an explicit tenant list, no authorization. Central routes `consolidated/{tenants,financial-position,
  profit-or-loss,trial-balance}`, `summary/{profit-or-loss,profit-or-loss/{tenant},account-breakdown}` (JSON, CSV, XLSX,
  PDF). `Contracts\ConsolidationScope` default: `accounting.consolidation.tenants` (list or `'*'`) + Gate
  `elgibor.tenant-access`; empty = 403. `Contracts\TenantRunner`: stancl (`connection`) / `TenantResolver::runAs`
  (`column`). Cache `consolidation.cache_ttl` (flushed on post / reverse / account changes).

### Closing runs (`docs/closing-runs.md`)

- `accounting:close-run --period=YYYY-MM [--tenants=a,b] [--retry-failed] [--close-year] [--cutoff=] [--user=] [--sync]`;
  `ClosingRunService` `create($period, $tenants = null, ['close_year', 'requested_by'])`, `start($run, $sync = false)`,
  `retryFailed`, `cancel`, `latest($period)`, `counts($run)`; API `closing-runs` (+ `{id}/retry`, `{id}/cancel`).
- `acc_closing_runs` / `acc_closing_run_items` on the central connection (`closing_runs.connection` /
  `ACCOUNTING_CLOSING_RUNS_CONNECTION`, else stancl's central connection). Items pending/running/succeeded/failed/
  skipped with `attempts`, `last_error`. Queue `ACCOUNTING_CLOSING_RUNS_QUEUE_CONNECTION` / `_QUEUE`; jobs never
  auto-retry. Doctor `closing_runs` warns on failed tenants or ones stuck past `closing_runs.stale_after_minutes`.
- Reopen history: `ClosingService::reopenMonthWithReason($year, $month, $userId, $reason)`, `reopenHistory()`,
  `accounting:close-month --reopen --reason=`, `GET periods/reopen-history` (table `acc_period_reopen_histories`).

### JournalGuard

```php
use ESolution\LaravelAccounting\Contracts\JournalGuard;
use ESolution\LaravelAccounting\Exceptions\JournalGuardException;
use ESolution\LaravelAccounting\Models\JournalEntry;

class ReconciliationLockGuard implements JournalGuard
{
    public function check(string $action, JournalEntry $journal, array $context = []): void
    {
        if ($action === self::REVERSE && $this->locked($journal)) {   // your query
            throw new JournalGuardException(__('Jurnal terkunci oleh rekonsiliasi bank yang sudah selesai.'));
        }
    }
}
$this->app->tag([ReconciliationLockGuard::class], JournalGuard::TAG);   // AppServiceProvider::register()
```

Actions `post` (every posting incl. a reversal's mirror), `reverse` (context `reason`, `date`), `update_draft` (`data`),
`delete_draft`. Inside the transaction after the row lock; throw to refuse (rolls back). Year-end closing journals are
not guarded; `JournalApprovalGate` runs first.

### Own chart (`docs/coa.md` "Bring your own chart", `docs/adoption.md` §1a)

- `accounting:install --chart=none`: config, migrations, tax codes, template services with role-keyed lines (no
  accounts), permissions, doctor; no template accounts/categories.
- `accounting:coa:import`: CSV (`,` or `;`) `code, name, account_type` (explicit: `aset`, `liabilitas`, `ekuitas`,
  `pendapatan`, `beban_pokok`, `beban_usaha`, ... or English), optional `parent_code`, `normal_balance` (opposite =
  contra), `cash_flow_tag`, `is_monetary`, `active`, `category_code`, `current_class`, ...; or a
  `Contracts\LegacyChartSource` class name. Fail-closed (all problems listed, one transaction); upsert by code
  (`--update` to change existing); accounts with postings keep structural fields (`locked`); legacy names warned
  (`Support\Coa\LegacyTerms`), renamed only with `--rename-legacy-terms`.
- `accounting:roles:template` CSV: `role_key, account_code, entity, branch, expected_type, required, description_id,
  description_en`. `accounting:roles:map`: `role_key, account_code[, entity|branch]`, all validated then all or nothing;
  prints required roles still unmapped. 5.2.1 strips the `'` formula guard the template adds.

## 5.3: bank reconciliation reopen, acting user

Checked against tag `5.3.0` (`2df0c55`).

- `bankReconciliation()->reopen($id, ?string $reason, $userId = null)` / `POST bank-reconciliations/{id}/reopen`
  (`reason` required, max 1000; `Accounting.BankReconciliations.Reopen`). Only the latest closed session of its account,
  period end not in a closed fiscal month; refusals `BankReconciliationReopenException` (409 `..._NOT_CLOSED`,
  `..._NOT_LATEST`, `..._PERIOD_CLOSED`). Matches kept; frozen report, `closed_at` / `closed_by`, who/when/why go to
  append-only `acc_bank_reconciliation_reopen_histories` (`reopenHistory($id)`); event `BankReconciliationReopened`.
  `create()` of a later session while an earlier reopened one is open = 409 `ACCOUNTING_BANK_RECONCILIATION_EARLIER_REOPENED`.
- `Contracts\ReconcilableAccountPolicy::accountIds()`; default `Support\Subledger\DefaultReconcilableAccountPolicy`
  (roles or `cash` tag, as 5.1).
- `Accounting::actingAs($userKey, fn () => ...)` (max 36 chars, nested restores outer): `posted_by`, subledger
  `created_by` / `closed_by`, audit `user_id`, closing-run `requested_by` and period close/reopen without a user;
  `reopenYear($year, $userId)` stamps `posted_by`; `BudgetService::approve($id)` without user records the acting user.
- Migration also indexes `acc_bank_match_lines.journal_entry_detail_id` unless an index on it exists.
- 5.2.2: closing runs record unreachable tenants as `closing_runs.errors.tenant_unavailable`; fork upgrade notes in
  SKILL.md section 9.

## 5.4: reconciliation corrections, category tree

Checked against tag `5.4.0` (`91859d2`).

- `bankReconciliation()->updateLine($id, $lineId, array)` (any of `date` inside the period, `description`, `amount`
  signed non-zero, `reference`, `balance`; dedupe hash recomputed, first import hash kept in `original_hash` so
  re-importing the original row stays skipped), `deleteLine($id, $lineId)` (audited, no tombstone),
  `updateStatementBalance($id, ['statement_closing_balance', 'statement_opening_balance'])`. HTTP `PUT|DELETE
  bank-reconciliations/{id}/statement-lines/{lineId}`, `PATCH bank-reconciliations/{id}`; permission
  `Accounting.BankReconciliations.Update` (`permissions.bank_reconciliations.update`). Refusals
  `BankStatementLineException` (409 `ACCOUNTING_BANK_RECONCILIATION_CLOSED`, `ACCOUNTING_BANK_STATEMENT_LINE_MATCHED`,
  `ACCOUNTING_BANK_STATEMENT_LINE_ADJUSTED`); zero amount 422.
- `adjust()` after the line's adjusting journal was reversed posts a fresh journal (key `bank-reconciliation:<line id>:<n>`).
- `statements()->categoryTree($start, $end, $filters = [], $includeZero = false)` / `GET statements/category-tree`
  (`end_date`, `start_date` default fiscal-year start, `include_zero`, dimension filters, `format=csv|xlsx|pdf`;
  `Accounting.Reports.View`, + `Export` for files), `accounting:export category-tree`: sections aset / liabilitas /
  ekuitas / pendapatan / beban -> categories -> subcategories -> accounts, totals equal the statements (subtotal
  `laba_periode_berjalan`).
