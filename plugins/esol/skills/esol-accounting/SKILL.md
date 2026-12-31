---
name: esol-accounting
description: Work with elgibor-solution/laravel-accounting ^5.4 in a Laravel app - install, doctor, account roles not codes, journalByMapping templates, Indonesian tax (PPN 12% DPP nilai lain 11/12, PPh, faktur/bupot), SAK statements, closing, opening balances, adopting an existing ledger or chart, 5.1 fixed assets, AR/AP aging, bank reconciliation, budgets, FX, Coretax/XLSX/PDF, 5.2 combined cross-tenant reports, closing runs, JournalGuard, 5.3 reconciliation reopen, 5.4 reconciliation edits, category tree, upgrades, fake tests. Use when code posts or reads journals or tax, maps accounts, or the request mentions jurnal, buku besar, neraca, neraca saldo, laba rugi, laporan keuangan, arus kas, PPN, PPh, faktur pajak, bukti potong, tutup buku, saldo awal, pemetaan akun, bagan akun, CoA, pindah dari sistem akuntansi lama, aset tetap, penyusutan, umur piutang, rekonsiliasi bank, buka kembali rekonsiliasi, saldo per kategori, anggaran, selisih kurs, e-Faktur, e-Bupot, Coretax, laporan gabungan, or tutup buku semua tenant.
---

# laravel-accounting 5.4

Source of truth: the installed `vendor/elgibor-solution/laravel-accounting/` (`AGENTS.md` = full API, `README.md`,
`UPGRADE.md`, `docs/coa.md` roles + service lines, `docs/tax.md`, `docs/adoption.md`, `docs/openapi.json`; 5.1:
`docs/fixed-assets.md`, `docs/subledger.md`, `docs/bank-reconciliation.md`, `docs/budgets.md`, `docs/fx.md`,
`docs/coretax.md`, `docs/exports.md`; 5.2: `docs/consolidated-reports.md`, `docs/closing-runs.md`, `docs/coa.md`
"Bring your own chart", `docs/adoption.md` §1a). Check
`composer show elgibor-solution/laravel-accounting`: on 4.x follow its own docs or upgrade (section 9); on 5.0 the 5.1 modules (section 12) do not exist; on 5.1 the 5.2 features (section 13) do not; on 5.2 the 5.3 features (section 14) do not; on 5.3 the 5.4 features (section 15) do not. Grep before
using any class, method, key or command here. Tax templates, report list, adoption detail, 5.1 module and 5.2-5.4 APIs: [reference.md](reference.md).

Requires PHP ^8.3 + `ext-bcmath`, Laravel 12/13, laravel-support ^1.1. A Laravel 11 app (Financia) upgrades Laravel
first.

## 1. Install and check

```bash
composer require elgibor-solution/laravel-accounting:^5.4
php artisan accounting:install --industry=dagang --entity=pt --tier=sak_ep --tenancy=connection --no-interaction
php artisan accounting:doctor            # exit 1 = errors; --json --tenant= --deep
```

- `accounting:install` is idempotent: config, migrate, seed the CoA template + roles + services + tax codes, sync
  permissions (laravel-authentication), backfill AR/AP open items (up to `accounting.subledger.install_backfill_limit`
  journals, default 5000; `--skip-backfill`; bigger ledgers: `accounting:open-items:backfill` off-hours), run the
  doctor; returns its exit code. No separate `db:seed`. Column tenancy
  seeds per `--tenant=`; stancl `--tenants`. App with its own chart and codes: `--chart=none` (section 8).
- Template: industry `dagang` | `jasa` | `manufaktur`, entity `pt` | `cv` | `ud` | `koperasi`, tier `sak_indonesia` |
  `sak_ep` | `sak_emkm`, `--locale=id|en`. Later: `accounting:coa:seed [--sync]`.
- Run `accounting:doctor` after any change to roles, services, config or migrations, and before saying an integration
  works. It checks schema, guards, permissions, tenancy, required roles, mapped accounts, `saldo_laba`, account
  attributes, periods, balances, tax codes/services, closed years, `subledger_control` (5.1, warning), `closing_runs` (5.2, warning).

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
- `source_type` must not be `YEAR_END_CLOSING`, `MANUAL_JOURNAL`, `OPENING_BALANCE`, `LEGACY_IMPORT`,
  `FX_REVALUATION`, `FX_REVALUATION_REVERSAL` (reserved).
- AR/AP (5.1): put the invoice number in `reference_no` and the customer/vendor in `counterparty_type` +
  `counterparty_id` on the receivable/payable line; a payment with the same reference and counterparty settles the
  open item automatically.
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
- Faktur (NSFP) and bupot numbers are issued by DJP/Coretax: store, never generate. Coretax XML export: 5.1 (section 12).
- `ppnNetting` / `currentIncomeTax` stale = 409 `TAX_NETTING_OUTDATED` (`posted`, `current`, `delta`): reverse, rerun.
- Reports: `Accounting::taxReports()` (`ppnMasa`, `pphMasa`, `bupotRegister`, `fiscalReconciliation`, `calendar`).

## 7. Statements and closing

- `Accounting::statements()`: `financialPosition`, `profitOrLoss`, `changesInEquity`, `cashFlow` (indirect | direct),
  `trialBalance`, `generalLedger`, `generalJournal`; filters `entity_id`, `branch_id`, `project_id`,
  `cost_center_id`; HTTP `GET statements/*` (`format=csv`). Do not use `ReportService` / `reports/*` (deprecated) or
  SQL over `acc_*` for figures. 5.4: `categoryTree($start, $end)` / `GET statements/category-tree` (Saldo per
  Kategori Akun, section 15).
- Month: `accounting:close-month {year} {month} [--soft] [--reopen [--reason=]]` (5.2: reopen history,
  `GET periods/reopen-history`); many tenants: `accounting:close-run` (section 13); year: `accounting:close-year {year} [--reopen]`
  (all months closed; one closing journal per entity into its `saldo_laba` account). Closed period =
  `PeriodLockedException`.

## 8. Existing ledger (adoption)

Follow `docs/adoption.md`: install next to the old ledger -> doctor clean -> map old codes (`legacy-map.csv`) and
roles -> `accounting:import-legacy` (history, resumable, verified) **or** `accounting:opening-balance` at the cut-over
day -> dual-write business events for a full month, compare `statements/trial-balance` daily -> cut over. A 4.x
package chart: `accounting:coa:migrate --map=... --dry-run`. Commands and flags: [reference.md](reference.md).

Keeping the app's own chart and codes (5.2, usual for Financia / toko-bengkel; per tenant `--tenant=`):

```bash
php artisan accounting:install --chart=none --no-interaction        # no template accounts; doctor roles_required = warning
php artisan accounting:coa:import bagan-akun.csv --dry-run --suggest-names   # fix the file until the report is clean
php artisan accounting:coa:import bagan-akun.csv                    # idempotent by code; --update for later changes
php artisan accounting:roles:template --output=peran.csv            # fill account_code per role
php artisan accounting:roles:map peran.csv --dry-run && php artisan accounting:roles:map peran.csv
php artisan accounting:doctor                                       # exit 0; then opening balance or import-legacy (identity map)
```

CSV `code,name,account_type,parent_code` (+ `normal_balance`, `cash_flow_tag`, `current_class`, ...): `account_type` is
always explicit (4xx can be equity). Legacy names (Hutang, Laba Ditahan, Aktiva, ...) are warnings; rename only with
`--rename-legacy-terms`. Never insert `acc_accounts` rows by hand.

## 9. Upgrading 4.x -> 5.0 -> 5.1 -> 5.2 -> 5.3 -> 5.4

5.3 -> 5.4 (no PHP API or route break, `UPGRADE.md` "From 5.3 to 5.4"): `composer require ...:^5.4`; `migrate` per
tenant (`acc_bank_statement_lines.original_hash`); a published `permissions` block needs `bank_reconciliations.update`,
then `accounting:install`.

5.2 -> 5.3 (no PHP API or route break, `UPGRADE.md` "From 5.2 to 5.3"): `composer require ...:^5.3`; `migrate` per
tenant (`acc_bank_reconciliation_reopen_histories`; until then reopen is 409 `ACCOUNTING_SUBLEDGER_STATE`); a published
`permissions` block needs `bank_reconciliations.reopen`, then `accounting:install`.

Forks / legacy installs (`UPGRADE.md` "From 5.2.x to 5.2.2", use ^5.2.2+): `posted_by` / `closed_by` holding user names
stay wide with a warning (to narrow: map to user keys, delete the `2026_12_25_000012_harden_acc_ledger_constraints`
migrations row, migrate again; non-strict MySQL on 5.2.0/5.2.1 truncated them to 36: restore from backup if needed);
a fork's own `acc_closing_runs*` table makes migration `2027_01_02_700001` throw: back up, rename or drop it, migrate.

5.1 -> 5.2 (no PHP API or route break, `UPGRADE.md` "From 5.1 to 5.2"): `composer require ...:^5.2` (5.2.1+);
`migrate` central (`acc_closing_runs*`) and per tenant (`acc_period_reopen_histories`; no stancl: set
`ACCOUNTING_CLOSING_RUNS_CONNECTION` first); a published `permissions` block needs `closing_runs` and
`consolidated_reports` (else deny), then `accounting:install`; set `consolidation.tenants` or bind
`ConsolidationScope` (default 403); closing runs need a queue worker unless `--sync`.

5.0 -> 5.1 (no PHP API break, `UPGRADE.md` "From 5.0 to 5.1", per tenant): `composer require ...:^5.1`; `migrate`;
`accounting:install` (accounts 7110/7111, new roles, permissions, open-item backfill up to the limit, else
`accounting:open-items:backfill`); a published `permissions` block needs the 5.1 keys (else those routes deny);
multi-tenant: per-tenant taxpayer (`exports.tenants` or a bound `TaxExportDataProvider`); rename app source types
`FX_REVALUATION*`. Optional `phpoffice/phpspreadsheet` + `dompdf/dompdf` for XLSX/PDF.

4.x -> 5.0:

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

## 12. 5.1 modules (details: [reference.md](reference.md))

- **Aset tetap:** `Accounting::fixedAssets()` (categories, assets, commercial + fiscal PMK 72/2023 schedules);
  monthly `php artisan accounting:depreciate --period=YYYY-MM [--dry-run]` (schedule it; idempotent per asset x
  period); `dispose()`; Daftar Aset Tetap `register()`, Kartu Aset `card()`. The purchase journal is the app's.
- **Umur piutang / utang:** `Accounting::subledger()->aging('receivable'|'payable', $asOf)`,
  `statementOfAccount()`; manual settlement `Accounting::openItems()->allocate()`.
- **Rekonsiliasi bank:** `Accounting::bankReconciliation()` `create` -> `importFile` (CSV profile) -> `autoMatch` /
  `match` -> `adjust` -> `report` -> `close` (5.3: `reopen($id, $reason)`, section 14; 5.4: corrections, section 15). Never add reconciliation
  columns to `acc_journal_entry_details`.
- **Anggaran:** `Accounting::budgets()` draft -> approved -> locked, new version after approval; `report($id, $period)`.
- **Kurs / selisih kurs:** `Accounting::exchangeRates()->rateFor()` / `taxBase()` (kurs pajak KMK for tax);
  month-end `php artisan accounting:fx-revalue --period=YYYY-MM`; realised via `Accounting::fx()->settlementLines()`.
- **Coretax / XLSX / PDF:** `php artisan accounting:coretax:export efaktur|bppu|bp21|bpmp --masa=YYYY-MM`
  (fail closed: one 422 listing every bad tax line); `?format=xlsx|pdf` on statements and tax reports. Taxpayer
  identity comes from `Contracts\TaxExportDataProvider`; multi-tenant apps must set `exports.tenants` or bind their
  own provider (the global `exports.taxpayer` is never used with tenancy on).

## 13. 5.2 multi-tenant and adoption (details: [reference.md](reference.md))

- **Laporan gabungan:** `ConsolidatedStatementService` (`financialPosition`, `profitOrLoss`, `trialBalance`,
  `forEachTenant`) and `ProfitLossSummaryService` (KPI per tenant, margins, MoM/YoY); routes `consolidated/*`,
  `summary/*` (central). Title it **"Gabungan"**, never "Konsolidasian": plain sums, no eliminations, not PSAK 110.
  Services do no authorization; routes check `Accounting.ConsolidatedReports.*` + `ConsolidationScope` (fail closed).
- **Tutup buku semua tenant:** `php artisan accounting:close-run --period=YYYY-MM [--tenants=] [--close-year]
  [--retry-failed] [--sync]` / `ClosingRunService`; one job per tenant, failures isolated and retryable, already
  closed = skipped, one active run per period (409 `ACCOUNTING_CLOSING_RUN_CONFLICT`). No app-side tenant loop.
- **Kunci jurnal app:** implement `Contracts\JournalGuard::check($action, $journal, $context)` (`post`, `reverse`,
  `update_draft`, `delete_draft`), throw `JournalGuardException` (409 `ACCOUNTING_JOURNAL_GUARDED`), register with
  `$this->app->tag([MyGuard::class], JournalGuard::TAG)`. Runs inside the journal transaction, so service calls
  cannot bypass it (unlike controller / middleware checks).
- **Bagan akun sendiri:** section 8.

## 14. 5.3 (details: [reference.md](reference.md))

- **Buka kembali rekonsiliasi bank:** `Accounting::bankReconciliation()->reopen($id, $reason)` / `POST
  bank-reconciliations/{id}/reopen` (`reason` required, `Accounting.BankReconciliations.Reopen`): latest closed session
  of the account only, period end not in a closed month; history `reopenHistory($id)`, event
  `BankReconciliationReopened`. No app updates of `acc_bank_*` status.
- **Reconcilable accounts:** bind `Contracts\ReconcilableAccountPolicy` (`accountIds()`).
- **Acting user in jobs:** `Accounting::actingAs($userKey, fn () => ...)` stamps `posted_by`, `created_by` /
  `closed_by`, audit `user_id` and closing runs; never write `posted_by` by hand.

## 15. 5.4 (details: [reference.md](reference.md))

- **Koreksi rekonsiliasi bank** (open or reopened session): `Accounting::bankReconciliation()->updateLine($id, $lineId,
  [...])`, `deleteLine($id, $lineId)`, `updateStatementBalance($id, [...])`; HTTP `PUT|DELETE
  bank-reconciliations/{id}/statement-lines/{lineId}`, `PATCH bank-reconciliations/{id}`
  (`Accounting.BankReconciliations.Update`). Matched line = 409 `ACCOUNTING_BANK_STATEMENT_LINE_MATCHED` (unmatch first);
  live adjusting journal = `_ADJUSTED` (reverse it; `adjust()` then posts a fresh one); closed session =
  `ACCOUNTING_BANK_RECONCILIATION_CLOSED` (reopen). Never update `acc_bank_statement_lines` directly.
- **Saldo per Kategori Akun:** `Accounting::statements()->categoryTree($start, $end, $filters, $includeZero)`,
  `GET statements/category-tree` (`format=csv|xlsx|pdf`), `accounting:export category-tree`; totals equal the statements
  (subtotal `laba_periode_berjalan`).

## Done when

- [ ] No account codes / ids in app code; roles mapped; `accounting:doctor` exits 0.
- [ ] Business events via services or `taxPosting()`, keyed, outside transactions; corrections by `reverse()`.
- [ ] Tax via `tax()` / templates; faktur/bupot numbers stored, not generated.
- [ ] Labels in SAK terms; tests with `Accounting::fake()` or `InteractsWithLedger`.
- [ ] 5.1: open items backfilled (`subledger_control` clean); Coretax/XLSX/PDF exports have a per-tenant taxpayer.
- [ ] 5.2: cross-tenant figures labelled "Gabungan"; app locks as a `JournalGuard`; own chart via `coa:import` + `roles:map`.
- [ ] 5.3: reconciliation reopen via `reopen()` with a reason; jobs wrap posting in `Accounting::actingAs()`.
- [ ] 5.4: statement lines corrected via `updateLine()` / `deleteLine()`; category balances from `categoryTree()`.
