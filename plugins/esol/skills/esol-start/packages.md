# Package map (coordinated majors released 2026-12-26, building blocks 2026-12-27, module generator 2026-12-28)

Source of truth is always `vendor/<composer-name>/AGENTS.md` (and `docs/openapi.json` for routes, where shipped)
of the installed version. This file is a
summary for picking a package and spotting gotchas.

Migrations: **auto** = loaded by the provider (`php artisan migrate` is enough);
**publish** = `<pkg>:install` (or `vendor:publish --tag=...`) first; **none** = no tables.

Every package below requires PHP ^8.3, Laravel 12 or 13 and `elgibor-solution/laravel-support` ^1.1, has a
`<pkg>:install` command and an `UPGRADE.md`. Packages with routes read `<key>.routes` =
`enabled`, `prefix`, `middleware` / `webhook_middleware` (defaults keep the previous URLs), answer the envelope
only when `ELGIBOR_RESPONSE_ENVELOPE=true`, and resolve tenants through `TenantResolver` (rules in SKILL.md).
Removed keys / env vars listed below throw `LegacyConfigException`.

## laravel-support — `elgibor-solution/laravel-support` ^1.3
- Namespace `ElgiborSolution\Support`. Config `config/elgibor.php` (`responses.envelope`, `tenancy.*`,
  `numbering.{migrations,require_tenant}`, `lifecycle.migrations`). No routes or permissions. Pulled in by every package; docs in its
  README (no AGENTS.md). 1.2 loads the `elgibor_sequences` migration, 1.3 `elgibor_lifecycle_history`: run `php artisan migrate`.
- `Numbering\Sequence` (facade; `Numbering\SequenceGenerator` singleton): `next($format, ?$tenant, ?$date, $tokens,
  ?$connection)` (inside a DB transaction, else `Exceptions\SequenceOutsideTransactionException`; gapless, rollback
  releases), `nextWithGaps()`, `peek()`, `prepare()` / `seed($format, $lastValue, ...)` (outside transactions). Tokens
  `{YEAR}` `{YY}` `{MONTH}` `{DAY}` `{SEQ}` / `{SEQ:n}` + custom (`[A-Za-z0-9._-]{1,32}`). Scope (tenant, key), tenant
  default `TenantResolver::current()` else `''`. `Sequence::fake()` → `Testing\SequenceFake` (`issued()`,
  `assertIssued()`). laravel-accounting keeps its own journal sequences.
- `Http\ApiResponse` (`enabled()`, `success`, `created`, `paginated`, `error`), `Http\PackageRoutes` (`api`,
  `webhooks`, `marker`), `Tenancy\TenantResolver` (`current`, `requested`, `named`, `forUser`, `allows`, `runAs`),
  `Payments\PaymentReceived` (+ `DerivesIdempotencyKey`, `Amount::normalize()`), `Config\LegacyConfig`,
  `Exceptions\LegacyConfigException`, `Console\InstallsPackage`, `bin/esol-lint readme|money`.
- 1.3 status lifecycle: `Lifecycle\HasLifecycle` on the model + `lifecycle(): Lifecycle`
  (`Lifecycle::make('status', permissions: 'DataSales.Salesmen', initial: 'active')->transition('Idle', from: ['active'],
  to: 'idle', reasonRequired: true)`, or `Lifecycle::fromArray($specBlock, 'Module.Resource')`).
  `$model->transition('Idle', reason: ..., actor: $user)` checks the 3-segment permission (`<prefix>.<Action>`) and the
  actor's tenant, the reason, then locks the row, re-checks the state, saves and writes `Lifecycle\LifecycleHistory`
  in one transaction; `startLifecycle()` enters `initial`; a null actor only inside `Lifecycle::asSystem(fn () => ...)`.
  `allowedTransitions($user)`, `canTransition($action, $user)`, `lifecycleHistory()`, scope `whereTransitionAllowed($action)`.
  Errors `Lifecycle\LifecycleException`: 403 `LIFECYCLE_FORBIDDEN`, 422 `LIFECYCLE_TRANSITION_NOT_ALLOWED` /
  `LIFECYCLE_REASON_REQUIRED`. Event `Lifecycle\LifecycleTransitioned` (`subject`, `field`, `action`, `from`, `to`,
  `reason`, `actor`, `tenant`, `historyId`), after commit.
- 1.3 `Validation\IndonesianRegionCode($level = 'subdistrict', ?$parent = null)`: dotted Kemendagri code format per
  level (`province` NN, `city` NN.NN, `district` NN.NN.NN, `subdistrict` NN.NN.NN.NNNN) and consistency with the
  `$parent` field. Format only: it does not check that the code exists.

**Test fakes** (app tests, see "Testing" lines below): bni ≥ 2.4.0, bri ≥ 3.4.0, bca ≥ 2.3.0, whatsapp ≥ 2.4.0,
gosend ≥ 2.2.0, email ≥ 2.4.0, loki ≥ 2.3.0 ship `<Namespace>\Testing\*Fake` (outbound, at the HTTP/transport
layer, so package signing, persistence and events really run) and builders for signed inbound requests
(`->send($this)` / `->toRequest()`). Every fake throws `LogicException` outside the `testing` environment and is
never active unless the test calls `fake()`. App tests call `Http::preventStrayRequests()` and never hit a real
provider host or hand-roll signatures where a fake exists.

## laravel-auth — `elgibor-solution/laravel-authentication` ^3.2 (tags `vX.Y.Z`)
- Namespace `ElgiborSolution\Authentication`. Migrations: auto (also publishable).
- Install: `composer require ...`, `php artisan authentication:install` (renamed from `elgibor-auth:install`; sets up
  Passport, the `api` guard and the `User` traits), `php artisan migrate`, `php artisan authentication:sync-permissions`.
- Routes `authentication.routes` = `enabled`, `prefix` `api`, `middleware` `['api']` (`auth:api` added in code);
  paths relative: `two_factor.uri` `login/two-factor`, `two_step_login.tenant_login_uri` `tenant-login`. Removed:
  `prefix`, `middleware`, `two_factor.path`, `two_step_login.tenant_login_path`. Run `config:clear` before
  `config:cache` when deploying the upgrade.
- User model needs `Laravel\Passport\HasApiTokens` + `ElgiborSolution\Authentication\Traits\HasCustomRole`
  (`role()`, `hasPermissionTo(string)`, `hasRole(string)`); users carry `roles_id`.
- Models `Models\Role` (`roles`), `Models\Permission` (`permissions`, `status` 1 = active), pivot `role_permissions`.
- `Gate::before` grants any valid 3-segment ability the user's active role has; returns null otherwise.
- Event `Events\UserAuthenticated($user, Request $request)`: a listener returning false/string/array cancels login (401).
- Permissions: `System.Users.ResetPassword`, `System.Users.View`, `System.Roles.Create`, `System.Roles.Edit`,
  `System.Roles.Delete`, `System.Permissions.Edit`, `System.Menus.View`, `System.Menus.Edit`, `System.Menus.Manage`,
  `System.Users.ResendActivation` (3.2).
- User provisioning (3.2, tables `user_provisions`, `user_activations`): `ElgiborSolution\Authentication\Facades\UserProvisioner`
  `provision($attributes, roles: [one role name], tenant:, subject:, channels:, match:, forceLink:)` creates an inactive
  user linked to a domain record inside the caller's transaction (idempotent per subject), sends an activation code
  after commit; `provisionFor($subject, $specBlock)` (module spec `provision_user`), `isPending($user)`,
  `userFor($subject)`. Existing user: 409 `USER_ALREADY_EXISTS` (`Provisioning\UserProvisioningException`); `match`
  links a pending user, others need `forceLink` (409 `USER_LINK_REFUSED`). Privileged attributes are refused.
- Activation: `POST {prefix}/activate` (identifier per `login_fields`, `code`, `password`, `password_confirmation`),
  `POST {prefix}/activate/resend` (throttled, uniform answers), `POST {prefix}/user/{uuid}/activation/resend`
  (`System.Users.ResendActivation`). Config `activation.{code_length,ttl,max_attempts,channels,notification,whatsapp_template}`;
  channels `mail`, `database` (no code), `whatsapp`, `esolution-email`. Login refuses a pending user (401). Events
  `Events\UserProvisioned`, `Events\UserActivated` (after commit). `Testing\UserProvisionerFake::fake()`.
- Menu (3.1): items in `authentication.menu` and every config's `menu` key (`key`, `label`, `icon`, `route` | `url`,
  `parent`, `order`, `permission` string or any-of list, `context` global|tenant|all, `badge` = `Contracts\MenuBadge`
  class). `authentication:sync-menu {--dry-run}` stores them in `menu_items` (never touches tenant rows or `hidden`).
  `GET api/me/menu` (ETag / 304) = tree filtered by role permissions; admin `api/menus` (tenant overrides can't change
  `permission`/`route`/`url`). `Contracts\MenuResolver`, `Models\MenuItem`, `Testing\MenuFake::fake($tree)`
  (`assertResolvedFor`, `assertNotResolved`). Hidden ≠ authorized.
- Gotchas: keep Passport password grant disabled; never `Cache::flush()`, use `Support\AuthCache::invalidate()`.

## laravel-2fa — `elgibor-solution/laravel-2fa` ^2.3
- Namespace `ESolution\Laravel2FA`. Migrations: auto. Facade `TwoFA` → `Services\TwoFAService`. `2fa:install`.
- Routes `2fa.routes` = `enabled`, `prefix` `2fa`, `middleware` `['web', 'auth']` (throttle appended in code; minor,
  nothing removed). laravel-auth uses it as the default second factor when installed.
- Senders are container bindings `2fa.sender.email|sms|whatsapp` (callable `(string $to, string $message, array $context)`).
- Permissions: none. Events: none (writes `two_fa_logs`).

## laravel-accounting — `elgibor-solution/laravel-accounting` ^5.4 (major; skill `esol-accounting`)
- Namespace `ESolution\LaravelAccounting`. Migrations: auto. `accounting:install [--industry= --entity= --tier=
  --chart=template|none --tenancy=connection|column --locale= --tenant= --tenants --skip-backfill]` migrates, seeds the SAK CoA template + roles +
  services + tax codes, syncs permissions, backfills AR/AP open items (up to `subledger.install_backfill_limit`, 5000)
  and runs `accounting:doctor` (no separate `db:seed`). PHP ^8.3 + `ext-bcmath`.
- Facade `Facades\Accounting`: `journal()`, `roles()`, `statements()`, `closing()`, `tax()`, `taxPosting()`,
  `taxReports()`, `coa()`, `mapping()`, `service($code)`, `catalog()`, `report()` (4.x, deprecated), `fake()`; 5.1:
  `fixedAssets()`, `openItems()`, `subledger()`, `bankReconciliation()`, `budgets()`, `exchangeRates()`, `fx()`; 5.3:
  `actingAs($userKey, fn)` (acting user for jobs: `posted_by`, audit).
- **Roles, not codes:** `Accounting::roles()->resolveOrFail('kas')`; service lines carry `role_key`; app roles in
  `accounting.roles.extra`; `GET/PUT account-roles/{role}`. Never hard-code account codes.
- `JournalService::journalByMapping(array)` (keys `service_code`, `items[] {mapping_key, amount, account_id?, description?,
  tax_lines?}`, `trx_date?`, `source_type?`, `source_id?` (string ≤ 64), `reference_no?`, `description?`, `idempotency_key?`,
  `entity_id?`, `branch_id?`, line dimensions), `journalManual(array)` (`details[]`, `post`, `idempotency_key`),
  `reverse($id, string $reason, $date = null, array $options = [])`. Reserved `source_type`: `YEAR_END_CLOSING`,
  `MANUAL_JOURNAL`, `OPENING_BALANCE`, `LEGACY_IMPORT`, `FX_REVALUATION`, `FX_REVALUATION_REVERSAL`.
- Idempotency key + payload hash: same key and payload = first journal; same key, other payload = 409
  `IDEMPOTENCY_KEY_REUSED`. Call outside your own transaction (else `Exceptions\DuplicateJournalException`, 409).
- Tax: `tax()` calculator (PPN 12% x DPP Nilai Lain 11/12, PPh), `taxPosting()` templates (`salesWithPpn`,
  `purchaseWithPpn`, `ppnNetting`, `payroll`, ...), `taxReports()`; faktur/bupot numbers stored, never generated. 5.1: Coretax XML (`accounting:coretax:export
  efaktur|bppu|bp21|bpmp --masa=`, fail closed), `format=xlsx|pdf` (optional phpoffice/phpspreadsheet, dompdf/dompdf);
  taxpayer from `Contracts\TaxExportDataProvider` / `accounting.exports` (multi-tenant: `exports.tenants` only).
- Permissions: `Accounting.Categories|Accounts|Services.{View,Create,Edit,Delete}`,
  `Accounting.Journals.{View,Create,Edit,Delete,Post,Reverse}`, `Accounting.OpeningBalances.Create`,
  `Accounting.Reports.{View,Export}`, `Accounting.Roles.{View,Edit}`,
  `Accounting.Periods.{View,Close,Reopen,PostSoftClosed,CloseYear,ReopenYear}`, `Accounting.AuditLogs.View`,
  `Accounting.TaxCodes.{View,Create,Edit}`, `Accounting.TaxReports.{View,Export}`; 5.1: `Accounting.Receivables.View`,
  `Accounting.Payables.View`, `Accounting.OpenItems.Allocate`, `Accounting.BankReconciliations.{View,Create,Match,Close}`,
  `Accounting.FixedAssets.{View,Create,Edit,Delete,Depreciate,Dispose}`, `Accounting.Budgets.{View,Create,Edit,Approve,Delete}`,
  `Accounting.ExchangeRates.{View,Create,Edit,Delete}`, `Accounting.Fx.Revalue`; 5.2: `Accounting.ClosingRuns.{View,Create,Retry}`,
  `Accounting.ConsolidatedReports.{View,Export}`; 5.3: `Accounting.BankReconciliations.Reopen`; 5.4:
  `Accounting.BankReconciliations.Update`.
- Events (after commit): `JournalPosted`, `JournalReversed`, `PeriodClosed`, `PeriodReopened`, `YearClosed`, `YearReopened`;
  5.2: `ClosingRunStarted`, `ClosingRunCompleted`, `ClosingRunItemFailed`; 5.3: `BankReconciliationReopened`.
- Commands (all `--tenant=`): `accounting:install`, `accounting:doctor`, `accounting:opening-balance`,
  `accounting:import-legacy`, `accounting:coa:seed`, `accounting:coa:migrate`, `accounting:close-month`,
  `accounting:close-year`, `accounting:rebuild-balances`; 5.1: `accounting:open-items:backfill`, `accounting:depreciate`,
  `accounting:fx-revalue`, `accounting:coretax:export`, `accounting:export`; 5.2: `accounting:close-run`,
  `accounting:coa:import`, `accounting:roles:template`, `accounting:roles:map`.
- Routes `accounting.routes` = `enabled` (`ACCOUNTING_ROUTES_ENABLED`), `prefix` `api/accounting`, `middleware`,
  `authorize` (`ACCOUNTING_ROUTES_AUTHORIZE`); every route also under `{tenantId}/`; `statements/*`, `tax/reports/*`,
  `journals/mapped`, `opening-balances`, `account-roles` are new in 5.0; 5.1 adds `fixed-asset-categories`, `fixed-assets`,
  `receivables/*`, `payables/*`, `open-items/*`, `bank-reconciliations`, `budgets`, `exchange-rates`, `fx/revaluations`,
  `tax/exports/coretax/{form}`; 5.2: `periods/reopen-history` (per tenant); central
  only: `closing-runs`, `consolidated/*`, `summary/*`.
- 5.2: `Services\ConsolidatedStatementService` / `ProfitLossSummaryService` (combined "Gabungan" reports, not PSAK
  110 consolidation; `Contracts\TenantRunner`, `Contracts\ConsolidationScope`), `Services\ClosingRunService`,
  `Contracts\JournalGuard` (tag `JournalGuard::TAG`, 409 `ACCOUNTING_JOURNAL_GUARDED`), `Services\ChartImportService`.
- Tenancy: `accounting.tenancy.mode` `connection` (default, as 4.x) or `column` (`tenant_id` on every row, fail
  closed). HTTP `{tenantId}` / `X-Tenant` → `elgibor.tenant-access` Gate. Removed in 4.0: `route`, `tenancy` Gate
  `accounting-tenant-access`, env `ACCOUNTING_TENANCY_REQUIRE_GATE`. Removed in 5.0: config `cash_flow`.
- Upgrade 4 → 5: `UPGRADE.md` (migrate, `accounting:coa:migrate --map=`, `accounting:install`, doctor). 5.0 → 5.1:
  `migrate`, `accounting:install` (new roles/accounts 7110/7111, permissions, open-item backfill), 5.1 keys in a
  published `permissions` block. 5.1 → 5.2: `migrate` (central closing runs, per-tenant reopen history), `closing_runs` /
  `consolidated_reports` in a published `permissions` block, `consolidation.tenants`, `accounting:install`. 5.2 → 5.3:
  per-tenant `migrate` (reconciliation reopen history), `bank_reconciliations.reopen` in a published `permissions`
  block, `accounting:install`; 5.3 adds `POST bank-reconciliations/{id}/reopen`, `Contracts\ReconcilableAccountPolicy`.
  Forks: 5.2.2 keeps long `posted_by` columns wide and refuses a foreign `acc_closing_runs` table (UPGRADE.md).
  5.3 → 5.4: per-tenant `migrate` (`original_hash`), `bank_reconciliations.update` in a published `permissions` block;
  5.4 adds `updateLine` / `deleteLine` / `updateStatementBalance` (`PUT|DELETE bank-reconciliations/{id}/statement-lines/{lineId}`,
  `PATCH bank-reconciliations/{id}`) and `statements()->categoryTree()` (`GET statements/category-tree`).

## laravel-inventory — `elgibor-solution/laravel-inventory` ^4.6 (minor)
- Namespace `ESolution\Inventory`. Migrations: auto. `inventory:install`. No routes, no permissions (apps guard their
  own endpoints with `Inventory.<Resource>.<Action>`). Bridge tested with accounting ^4 and ^5 and approval-flow ^2
  (optional packages, no composer constraint); 4.6: column-tenancy lookups and per-tenant sync, role resolution,
  opt-in `role_context` branch/product (off by default).
- Facade `Facades\Inventory`: `post(DocumentData)`, `transfer(TransferData)`, `reverse(ReversalRequest)`,
  `resumeApproved(int)`, `syncAccounting(int)`, reservations, stock card, valuation.
- Events: `Events\DocumentPosted`, `Events\AccountingSyncFailed`, `Events\ReorderPointReached`.
- Commands: `inventory:validate-config`, `inventory:modules`, `inventory:accounting:validate`,
  `inventory:accounting:sync [--list]`, `inventory:approval:validate`, `inventory:reorder:check`.
- 4.5: opt-in document numbering `inventory.numbering` (`enabled` false; `default` / per-type formats such as
  `purchase_receipt` `GR/{YEAR}/{MONTH}/{SEQ:4}`) via `Sequence::next()` inside the posting transaction, per
  organization; `post()`, `transfer()`, `reverse()` without a `documentNo` get one. Run `migrate` first.
- See the `esol-inventory-flow` skill.

## laravel-approval-flow — `e-solution/laravel-approval-flow` ^2.1 (on Packagist, `e-solution` vendor)
- Namespace `ESolution\ApprovalFlow`. Migrations: auto. `approval:install`. Needs `ext-bcmath`, an `api` guard,
  users with the tenant attribute (`ELGIBOR_TENANT_USER_ATTRIBUTE`, default `tenant_id`), approvable models with
  `status_txt` (`default_status_field`) and registered in `approvable_types`.
- Routes `approval-flow.routes` = `prefix` `api/approval`, `middleware`, `admin_prefix` `api/approval-admin`,
  `admin_middleware`, `require_identity`, `api_require_tenant`, `admin_require_tenant`. Removed:
  `routes.api_middleware`, `tenant_attribute`, `trust_tenant_header_without_user`, `tenant_resolver`;
  `Drivers\SharedDbTenantResolver` renamed `Drivers\AuthIdentityResolver`. Foreign `X-Tenant` = 403.
- `Services\WorkflowEngine`: `checkApprovalRequired`, `submit`, `approve`, `reject`, `returnForRevision`, `resubmit`,
  `cancel`, `getStatus`, `getPendingTasks`.
- 2.1 (migration `000017`): workflow/step `options` `key`, `label`, `permission` (3-segment, on top of the task),
  `checklist` (`[{key, label, required}]`; payload `checklist: {key: {valid, note?}}`, approve needs every required
  item valid), `allow_return`, `reason_required_on_reject`, `reason_required_on_return`, `resubmit_to`, `max_resubmits`.
  Routes `POST api/approval/{instanceId}/{approve,reject,return,resubmit}` (`task_id`, `reason`, `checklist`), timeline
  `GET api/approval/subjects/{type}/{id}` (`type` = `approvable_types` key; requester, approvers or
  `Approval.Requests.View`; `allowed_actions`, `task_id`). Config `returned_status` (`returned`),
  `resubmit.{max,restart_at}`, `events.sync` (false). Resolvers `permission` and `requester_superior`
  (`ApprovalFlow::resolveSuperiorUsing(fn (string $requesterId, ?Model $subject, ApprovalContext $ctx) => ...)`);
  `ApprovalFlow::resolvePermissionHoldersUsing()`, `resolveActorNamesUsing()`; `Contracts\ContextAwareApproverResolver`.
  Approvers of another tenant get no task. `Testing\ApprovalFake::fake()`.
- Events: **class** events from the outbox (`approval:process-outbox`), `Events\ApprovalSubmitted`,
  `ApprovalStepAdvanced`, `ApprovalCompleted`, `ApprovalNeedsAttention` (props `instanceId`, `approvableType`,
  `approvableId`, `state`, `currentStepId`, `tenantId`); 2.1 `ApprovalRejected`, `ApprovalReturned`,
  `ApprovalResubmitted` (also `stepKey`, `actorId`, `reason`, `checklist`, `requesterId`, ...). At-least-once; string
  listeners never fire. `events.sync` true dispatches them in-process after commit (outbox kept as the retry path).
- Rule operators `>`/`>=`/`<`/`<=` compare plain decimals with bcmath (no float casts; null never matches).
- Permissions: `Approval.Requests.Create`, `Approval.Requests.InstantApprove`, `Approval.Settings.{View,Edit}`,
  `Approval.Workflows.{View,Create,Publish}`, `Approval.Rules.{View,Create,Activate}`, `Approval.Metrics.View`,
  `Approval.AuditLogs.View`, `Approval.Requests.View` (2.1, any timeline).
- Schedule `approval:process-outbox`, `approval:check-sla`, `approval:anchor-audit`, `approval:metrics-snapshot`,
  `approval:purge-retained`.

## laravel-form-builder — `elgibor-solution/laravel-form-builder` ^3.0.1
- Namespace `ESolution\DataSources`. Migrations: auto. Config `config/datasources.php` (aliases `laravel-form-builder`
  / `data-sources` removed). Routes `datasources.routes.{enabled,prefix,middleware,...}`; removed
  `routes.management.middleware`, `tenancy.user_tenant_attribute`. Tenant selection authorized by
  `TenantResolver::allows()` (Gate `datasources.select-tenant` no longer consulted).
- `php artisan datasources:install`. HTTP-first: data sources, API builder, forms, tables, pickers, imports, uploads.
- Permissions: `FormBuilder.DataSources.{View,Create,Edit,Delete,Run,Debug}`, `FormBuilder.Apis|Forms|Imports|Uploads|DataPickers.{View,Create,Edit,Delete}`,
  `FormBuilder.Tables.{View,Create,Edit,Delete,Run}`, `FormBuilder.Hooks.Create`.
- Set `LARAVEL_FORM_BUILDER_QUERY_CONNECTION` to a SELECT-only DB user in production.
- 3.0.1 (security): a generated API Builder endpoint whose config has a `permission` (`api_permissions`) requires that
  ability (403, 401 without a user), checked before any hook or query, on every path that reaches the config. Use
  3-segment names. Run `migrate` (index on `api_permissions.api_config_id`).

## laravel-module-kit — `elgibor-solution/laravel-module-kit` ^1.2 (require-dev)
- `php artisan esol:make-module {spec} {--dry-run} {--force}`: a YAML module spec
  (`resources/module-spec.schema.json`, version 1/1.1/1.2) → migration, model, factory, FormRequests, controller, resource,
  policy, routes, config (permissions + menu), lifecycle, notifications, approval listener, workflow seeder, feature
  tests, OpenAPI fragment. Config `module-kit.{namespace,paths.*,user_model,test_case}`. Needs support ^1.3, auth ^3.2,
  approval-flow ^2.1 (workflow, `default_status_field` = `approval_status`). See the `esol-make-module` skill.
- `kind: report` (1.1/1.2): read-only report over an existing model (period, `scope.where`/`scope.self`, latest /
  aggregate / formula / lookup columns, exists filters, pivot, detail, CSV): requests, controller, Gate-ability policy,
  routes, config, test, OpenAPI; no migration. Frontend: `@elgiborsolution/ui` ^0.7 schematic, same command.

## laravel-report-builder — `elgibor-solution/laravel-report-builder` ^3.0
- Namespace `ElgiborSolution\AdvancedReports`, config key `advanced-reports`. Migrations: auto. Routes
  `advanced-reports.routes` = `enabled`, `prefix` `api/advanced-reports`, `middleware`, `web.*`; removed `routes.api`,
  env `ADVANCED_REPORTS_API_ROUTES`, `security.tenant_resolver` (tenant: binding `advanced-reports.tenant`, then
  `TenantResolver::current()`; `security.tenant_column` is only the table column).
- `php artisan advanced-reports:install`, `php artisan make:report-source Name`,
  `AdvancedReports::registerSource(...)` in a service provider.
- Permissions: `Reports.Reports.{View,Create,Edit,Delete,Run,Export}`, `Reports.Sources.{View,Connect,Disconnect}`,
  `Reports.Schedules.{View,Create,Edit,Delete,Manage}`, `Reports.Tenants.ViewAll`.
- Events: `ReportRunning`, `ReportCompleted`, `ReportFailed`, `ReportExportStarted|Completed|Failed`.

## laravel-database-encryption — `elgibor-solution/laravel-database-encryption` ^3.0
- Namespace `ESolution\DBEncryption`. No migrations. `database-encryption:install`. Config key
  `database-encryption` (`config/database-encryption.php`; the old `config/laravelDatabaseEncryption.php` throws,
  rename it; publish tag `database-encryption-config`, alias `config` removed). Env names unchanged.
- Trait `Traits\EncryptedAttribute` + `protected $encryptable = [...]`; `whereEncrypted`, `orWhereEncrypted`;
  rules `unique_encrypted`, `exists_encrypted`. Use v2 (`DB_ENCRYPTION_VERSION=2`, `DB_ENCRYPTION_INDEX_KEY` ≠ APP_KEY).
- Commands `encryptable:encryptModel`, `encryptable:decryptModel`, `encryptable:migrateToV2`.

## laravel-payment-bni — `elgibor-solution/laravel-payment-bni` ^3.0
- Namespace `ESolution\BNIPayment`. Migrations: **publish** (`bni:install`). Paid event `Events\BniBillingPaid`
  implements `PaymentReceived`; `BniPaymentReceived` renamed `BniVaNotificationReceived` (not "paid").
- Routes `bni.routes` = `enabled`, `prefix` (`BNI_ROUTE_PREFIX`, ''), `webhook_middleware`, `mock`; removed
  `routes.middleware`, `qris.path_generate_qr`, `qris.path_query_payment`, `BniQrisClient::createDynamic()` /
  `inquiryStatus()`.
- Permissions: none (callbacks only). Command `bni:reconcile` (per tenant: uses `TenantResolver::current()`).
- Testing (≥ 2.4.0): `Testing\BniFake::fake()` (test credentials in `config('bni.*')`, VA + QRIS hosts;
  `failNext($op)`, `markVaPaid($trxId)`, `markQrisPaid($ref)`, `assertVaCreated/Updated/Inquired`, `assertQrGenerated`,
  `assertQrQueried`, `assertNothingSent`); `Testing\BniCallback::vaPaid($billing)`, `qrisPaid($billing)`,
  `qrisFailed($billing, '06')`, `accessToken()`, `->forTenant($id)`, `->legacy()`. No factories.

## laravel-payment-bri — `elgibor-solution/laravel-payment-bri` ^4.0
- Namespace `ESolution\BriPayments`. Migrations: **publish** (`bri:install`; tag aliases `bri-payments-*` removed).
- Paid events `BrivaPaymentPaid` (replaces `BrivaPaymentNotified` + `BrivaPaymentTenantNotified`) and
  `QrisPaymentPaid`, both implementing `PaymentReceived` (`verified()` = `billVerified`). `QrisPaymentNotified`
  (now with `?string $tenant`; `QrisPaymentTenantNotified` removed) also fires for non-`00` statuses (`isPaid()`).
  Paid events fire once: use queued listeners.
- Routes `bri.routes` = `enabled`, `prefix`, `webhook_middleware`, `endpoints.<name>.{enabled,uri}` (replaces the 7
  per-endpoint keys); removed env `BRI_SNAP_PRIVATE_KEY_PATH` and `qris.private_key_path`.
- Testing (≥ 3.4.0): `Testing\BriFake::fake()` (keys/secret into `config('bri')`, stubs `bri.base_url`;
  `failNext($endpoint)`, `markQrisPaid($ref)`, `assertSent($endpoint)`, `assertVaCreated`, `assertQrGenerated`,
  `assertNothingSent`), `BriFake::client($tenant)` (`bri_clients` row with the fake keys);
  `Testing\BriCallback::brivaPaid($vaLog)`, `qrisPaid($qrisLog)`, `token()`, `->with([...])`, `->tenant($t)`.

## laravel-payment-bca — `elgibor-solution/laravel-payment-bca` ^2.4 (minor)
- Namespace `ESolution\BCAPayment`. No migrations, routes or events. `bca:install`. Outbound client only
  (`Facades\Bca`: `token`, `inquiry`, `payment`, `paymentStatus`). `payment()` is never retried.
  `partnerServiceId` is required in all three payloads (≥ 2.2.2; blank → `BcaException`).
- Testing (≥ 2.3.0): `Testing\BcaFake::fake($overrides)` (fills test credentials, verifies signatures;
  `failNext('token'|'inquiry'|'payment'|'status', 504 | ConnectionException)`, `assertInquirySent`,
  `assertPaymentSent`, `assertStatusChecked`, `assertPaymentSentTimes($n)`, `assertNothingSent`). No inbound builder
  (no inbound routes).

## laravel-whatsapp — `elgibor-solution/laravel-whatsapp-meta` ^3.1
- Namespace `ESolution\WhatsApp`. Migrations: auto. `whatsapp:install`. Routes `whatsapp.routes` = `enabled`, `prefix`
  `whatsapp`, `middleware`, `webhook_middleware` (removed top-level `routes_prefix`, `routes_middleware`,
  `webhook_middleware`; `tenant_attribute` / `WHATSAPP_TENANT_ATTRIBUTE`; `WhatsappAccount::tenantOf()` →
  `TenantResolver::forUser()`). Facade `WhatsApp` (`sendText`, `sendTemplate`, ...,
  `createToken`, `consumeToken`). Needs a queue worker and `whatsapp:broadcast-run` every minute: ≥ 2.4.0 it also
  re-dispatches broadcast messages still `queued` after `broadcast.stuck_after_minutes` (30,
  `WHATSAPP_BROADCAST_STUCK_AFTER_MINUTES`, 0 = off; lost jobs). `sending` messages are never re-sent.
- Queues: `queue_connection` (`WHATSAPP_QUEUE_CONNECTION`, null = app default) and `queue` (queue name only,
  `WHATSAPP_QUEUE`; a value naming a queue connection throws `LegacyConfigException` while the connection is unset). Broadcast chunks retry
  `broadcast.max_retries` (3) times, `broadcast.retry_delay_seconds` (30) apart.
- Class events `Events\TokenVerified` (`$event->token`, filter on `->type`) and `Events\CallPermissionUpdated`
  (`from`, `status`, `expiresAt`, ..., `tenantId`). The old string events are gone.
- Permissions: 25 `WhatsApp.*` abilities from `config('whatsapp.permissions')` (see its AGENTS.md).
- Testing (≥ 2.4.0): `Testing\WhatsAppFake::fake()` (Graph API at `whatsapp.base_url`, random `app_secret` /
  `webhook_verify_token`; `failNext('send', 401)`, `assertMessageSent($to, fn)`, `assertMessageNotSent`,
  `assertSentCount`, `assertNothingSent`, `assertMarkedRead`, `assertTemplateCreated`, `sent()`);
  `Testing\WhatsAppWebhook::sent|delivered|read|failed($message)`, `inboundText($from, $text, $account)`,
  `inbound(...)`, `->withSecret('wrong')`, `->unsigned()`. Factories `WhatsappAccount::factory()` (`default()`),
  `WhatsappMessage::factory()`. Sends run in `SendMessageJob`: sync queue in tests.
- Notifications (3.1): channel `whatsapp` (`Notifications\WhatsAppChannel`), `toWhatsApp($notifiable)` returns
  `Notifications\WhatsAppMessage::text($body)` / `::template($name, $lang, $components)`, `->tenant($key)`,
  `->account($id)`; number from `routeNotificationForWhatsApp()`, normalized to E.164
  (`whatsapp.notifications.default_country_code` 62). Same sender as the API (message rows, status webhooks).
  Failures: `NotificationFailed` with `data['code']` (`WHATSAPP_INVALID_NUMBER`, `WHATSAPP_NO_ACCOUNT`, ...); transient
  ones rethrown. No opt-out list. Fake: `assertNotificationSent($class, ?$to, ?fn)`, `assertNotificationNotSent`,
  `assertNotificationFailed($class, ?$code)`, `notificationsSent()`.

## laravel-email — `elgibor-solution/laravel-email` ^3.1
- Namespace `ESolution\LaravelEmail`. Migrations: auto. `laravel-email:install`. Config key `esolution_email`
  (`config/esolution_email.php`); the `laravel_email` merge shim is removed (a leftover `config/laravel_email.php`
  throws: move its values). Routes `esolution_email.routes` (`enabled`, `prefix` `laravel-email`, `middleware`,
  `send_throttle`, `webhook_middleware`, `public_middleware`). Route names stay `laravel_email.*`. Needs a queue worker.
- Permissions: `Email.Templates.{View,Create}`, `Email.Broadcasts.{Create,Edit,Send}`, `Email.Suppressions.{View,Create,Delete}`.
- No Laravel events. Command `laravel-email:requeue-stuck`.
- Testing (≥ 2.4.0): `Testing\SendGridFake::fake($overrides)` replaces only the SendGrid call (the SDK uses curl,
  `Http::fake` cannot catch it) and sets a generated webhook key; `failNext(503 | Throwable)`, `assertSent($to, fn)`,
  `assertNotSent`, `assertSentCount`, `assertNothingSent`, `sent()`. `Testing\SendGridWebhook::<event>($recipient)`
  (`delivered`, `bounce`, `open`, `click`, `dropped`, `spamreport`, ...), `->add(...)`, `->signedAt($ts)`,
  `->withInvalidSignature()`, `->unsigned()`. Factories `EmailTemplate`, `Broadcast`, `BroadcastRecipient`.
- Notifications (3.1): channel `esolution-email` (`Notifications\EmailChannel`), `toEsolutionEmail($notifiable)`
  returns `Notifications\EmailMessage` (`subject`, `html`, `text`, `from`, `header`, `customArgs`, `provider`);
  address from `routeNotificationForEsolutionEmail()` else the `mail` route. Suppressed addresses skipped.
  Failures: `NotificationFailed` (`EMAIL_INVALID_ADDRESS`, `EMAIL_SEND_FAILED` transient, ...). Fake:
  `SendGridFake` `assertNotificationSent($class, ?$to)`, `assertNotificationNotSent`, `notificationSends()`.

## laravel-attachments — `elgibor-solution/laravel-attachments` ^1.0
- Namespace `ElgiborSolution\Attachments`. Migrations: auto (`attachments`, ULID ids). `attachments:install`. Docs:
  README (no AGENTS.md in the dist). Config `attachments`: `disk` (private only: `public` / public-visibility disks
  refused at boot), `routes.{enabled,prefix,middleware,download_middleware,upload,presign}`, `attachables`,
  `url_ttl`, `delivery`, `dedupe`, `scanner` (`clamav`), `denied_mimes`, `defaults`, `collections.<name>`.
- `Concerns\HasAttachments`: `attach($file, $collection, ?$name, ?$tenant)`, `attachments(?$collection)`,
  `firstAttachment()`, `detach()`, `purge()`. `AttachmentManager`: `temporaryUrl($a, $inline, $ttl)`, `presign()`,
  `complete()`, `response()`. `Models\Attachment` (`isDownloadable()`, `readStream()` without tenant/Gate checks).
- Routes `api/attachments`: `POST /` (`Attachments.Files.Create` + Gate `attachments.create`), `POST presign` (S3:
  presigned POST form `upload.fields` + `file`), `POST {id}/complete` (uploader), `GET {id}`, `GET {id}/download`
  (signed + tenant 404 + Gate `attachments.view` 403 + `clean` 423).
- App Gates `attachments.view` ($user, Attachment) and `attachments.create` ($user, Model, collection) deny until
  defined (`Gate::before` alone does not allow). Exceptions `AttachmentRejected` (422), `AttachmentNotAvailable`
  (423), `TenantMismatch` (403). Events `AttachmentStored|Scanned|Infected|Deleted`. Commands `attachments:prune`,
  `attachments:rescan`.
- Testing: `Testing\AttachmentsFake::fake()` (`assertStored`, `assertNothingStored`, `assertDownloaded`,
  `assertNothingDownloaded`); upload real bytes (`createWithContent`), sniffing rejects empty files.

## laravel-documents — `elgibor-solution/laravel-documents` ^1.0
- Namespace `ElgiborSolution\Documents`. Migrations: auto (`document_brandings`, `document_templates`).
  `documents:install`. Docs: README (no AGENTS.md in the dist). Optional: laravel-attachments (`store()`, `queue()`),
  `spatie/browsershot` (`DOCUMENTS_PDF_DRIVER=browsershot`).
- Facade `Facades\Documents::make($type, DocumentData|array $data, ['paper' => a4|a5|thermal-58|thermal-80,
  'locale' => id|en])` → `RenderedDocument` (`html()`, `pdf()`, `stream()`, `download()`, `escpos()`,
  `store($model, $collection)`, `queue()`, `shouldQueue()`, `filename()`). Types `invoice`, `receipt`,
  `receipt-thermal`, `quotation`, `delivery-note`, `purchase-order` (DTOs `Data\InvoiceData`, ...).
- Totals verified at `documents.money.scale` → `Exceptions\InconsistentTotalsException` (422); floats rejected; never
  computes tax. Helpers `Support\Terbilang`, `Support\Money`, `Support\Dates`, `Support\Qr`, `Support\SampleData`.
- Branding `Contracts\BrandingResolver` (config default; `DOCUMENTS_BRANDING_DRIVER=database` per tenant). Templates:
  `vendor:publish --tag=documents-views`; tenant templates (sandboxed, never Blade) behind `documents.templates.enabled`.
- Routes `api/documents`: `branding` (`Documents.Brandings.View|Edit`), `templates` (`Documents.Templates.View|Edit|Preview`);
  `Documents.Central` for shared rows. Events `DocumentStored`, `DocumentFailed` (queued renders).
- Testing: `Testing\DocumentsFake::fake()` (`assertRendered($type, ?fn)`, `assertNotRendered`, `assertRenderedCount`,
  `rendered()`; validation + totals still run, `pdf()` returns `DocumentsFake::PDF`).

## laravel-chatwoot — `elgibor-solution/laravel-chatwoot` ^3.0
- Namespace `ESolution\Chatwoot`. Migrations: publish (`chatwoot:install --database-config`), only for
  `CHATWOOT_CONFIG_SOURCE=database`. Routes `chatwoot.routes` (`prefix` = `CHATWOOT_PREFIX`); removed top-level
  `prefix`, `middleware`.
- Permissions: `Chatwoot.Resources.View`, `Chatwoot.Messages.Send`, `Chatwoot.Resources.Edit`. No events.

## laravel-botpress — `elgibor-solution/laravel-botpress` ^3.0
- Namespace `ESolution\Botpress`. Migrations: **publish** (`botpress:install`, conversations table required); fixed
  filenames since 2.1.1, so re-publishing keeps existing files. Routes `botpress.routes` (`prefix` =
  `BOTPRESS_ROUTE_PREFIX`); removed `route_prefix`, `route_middleware`.
- Permissions: `Botpress.Conversations.View`, `Botpress.Conversations.Send`. No events.

## laravel-delivery-gosend — `elgibor-solution/laravel-delivery-gosend` ^3.0
- `gosend:install`. Routes `gosend.routes` = `enabled`, `prefix` `gosend`, `webhook_middleware` (removed
  `routes.middleware`).
- Namespace `ESolution\GoSend`. Migrations: auto; **don't publish** `gosend-migrations` (not recommended; ≥ 2.0.3 the
  migration is anonymous and skips an existing table). Facade `GoSend` (`estimatePrice`, `createBooking`,
  `getStatusByOrderNo`, `getStatusByStoreOrderId`, `cancelBooking`, `withConfig`).
- Event `Events\GoSendStatusUpdated($delivery, $payload)`. Permissions: none (guard your own
  booking endpoints). Webhook rejects everything while `GOSEND_WEBHOOK_TOKEN` is empty.
- Testing (≥ 2.2.0): `Testing\GoSendFake::fake($overrides)` (hosts in `gosend.base_urls`, random webhook token;
  `failNext('price'|'booking'|'status'|'cancel', ...)`, `assertBookingCreated(fn)`, `assertPriceEstimated`,
  `assertStatusChecked($ref)`, `assertBookingCancelled($orderNo)`, `assertSentCount($n, $op)`, `assertNothingSent`);
  `Testing\GoSendWebhook::confirmed|driverFound|pickedUp|delivered|cancelled|noDriver($delivery)`, `->at($time)`,
  `->withToken('wrong')`, `->withoutToken()`. Factory `GoSendDelivery::factory()`. Webhook queues `ProcessWebhook`.

## laravel-loki-logging — `elgibor-solution/laravel-loki-logging` ^3.0 (default branch `master`)
- Namespace `ESolution\LaravelLokiLogging`. No migrations. `loki:install`. Config key `loki` (`config/loki.php`; an
  old `config/l3.php` throws, rename it; tag alias `laravel-loki-logging` removed). Class names `L3Logger`,
  `L3ServiceProvider`, `L3Persister` unchanged.
- Channel `'loki' => ['driver' => 'monolog', 'handler' => \ESolution\LaravelLokiLogging\L3Logger::class]`;
  schedule `loki:persist` every minute. Empty `LOG_SERVER` = handler disabled.
- Testing (≥ 2.3.0): `Testing\LokiFake::fake($overrides)` (stubs `<loki.loki.server>/loki/api/v1/push`, batch size 1;
  `assertLogged($level, fn ($message, $context) => ...)`, `assertNotLogged`, `assertNothingPushed`, `logged()`,
  `failNext()`). The app must still route records to an `L3Logger` channel.
