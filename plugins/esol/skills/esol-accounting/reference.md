# laravel-accounting 5.0 reference

Checked against laravel-accounting 5.0.0 (`AGENTS.md`, `docs/coa.md`, `docs/tax.md`, `docs/adoption.md`). The
installed copy wins when it differs.

## Facade `ESolution\LaravelAccounting\Facades\Accounting`

`journal()` (`JournalService`), `roles()` (`AccountRoleService`), `statements()` (`StatementService`), `closing()`
(`ClosingService`), `tax()` (`TaxService`), `taxPosting()` (`TaxPostingService`), `taxReports()` (`TaxReportService`),
`coa()`, `mapping()`, `service($code)`, `catalog()` (`ServiceCatalog`), `report()` (4.x `ReportService`, deprecated),
`fake($template = [])`.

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
`Accounting.TaxCodes.{View,Create,Edit}`, `Accounting.TaxReports.{View,Export}`. Synced by `accounting:install`.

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
