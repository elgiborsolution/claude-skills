# Package map (current main, 2026-12-26)

Source of truth is always `vendor/<composer-name>/AGENTS.md` (and `docs/openapi.json` for routes, where shipped)
of the installed version. This file is a
summary for picking a package and spotting gotchas.

Migrations column: **auto** = loaded by the provider (`php artisan migrate` is enough);
**publish** = you must `vendor:publish --tag=...` first; **none** = no tables.

## laravel-auth — `elgibor-solution/laravel-authentication` (tags `vX.Y.Z`)
- Namespace `ElgiborSolution\Authentication`. Migrations: auto (also publishable).
- Install: `composer require ...`, `php artisan elgibor-auth:install`, `php artisan migrate`,
  `php artisan authentication:sync-permissions`.
- User model needs `Laravel\Passport\HasApiTokens` + `ElgiborSolution\Authentication\Traits\HasCustomRole`
  (`role()`, `hasPermissionTo(string)`, `hasRole(string)`); users carry `roles_id`.
- Models `Models\Role` (`roles`), `Models\Permission` (`permissions`, `status` 1 = active), pivot `role_permissions`.
- `Gate::before` grants any valid 3-segment ability the user's active role has; returns null otherwise.
- Event `Events\UserAuthenticated($user, Request $request)`: a listener returning false/string/array cancels login (401).
- Permissions: `System.Users.ResetPassword`, `System.Users.View`, `System.Roles.Create`, `System.Roles.Edit`,
  `System.Roles.Delete`, `System.Permissions.Edit`.
- Gotchas: keep Passport password grant disabled; never `Cache::flush()`, use `Support\AuthCache::invalidate()`.

## laravel-2fa — `elgibor-solution/laravel-2fa`
- Namespace `ESolution\Laravel2FA`. Migrations: auto. Facade `TwoFA` → `Services\TwoFAService`.
- Senders are container bindings `2fa.sender.email|sms|whatsapp` (callable `(string $to, string $message, array $context)`).
- Permissions: none. Events: none (writes `two_fa_logs`).

## laravel-accounting — `elgibor-solution/laravel-accounting`
- Namespace `ESolution\LaravelAccounting`. Migrations: auto. Seed:
  `php artisan db:seed --class="ESolution\LaravelAccounting\Database\Seeders\AccountingSeeder"`.
- Facade `Facades\Accounting`: `journal()` (JournalService), `coa()`, `mapping()`, `closing()`, `report()`.
- `JournalService::journalByMapping(array)` (keys `service_code`, `items[] {mapping_key, amount, account_id?, description?}`,
  `trx_date?`, `source_type?`, `source_id?` (string ≤ 64), `reference_no?`, `description?`, `idempotency_key?`), `journalManual(array)`
  (`details[] {account_id|account_code, type D/K, amount}`; stores `source_type = 'MANUAL_JOURNAL'`), `reverse($id, string $reason)`.
- `journalByMapping()` dedupes only with `idempotency_key` (string|int ≤ 191, ≥ 3.2.0): a retry returns the first
  journal. Call it outside your own transaction; inside one a concurrent duplicate may throw
  `Exceptions\DuplicateJournalException` (409, retry later). Without a key it does not dedupe.
- Permissions (config `accounting.permissions`, nested): `Accounting.Categories|Accounts|Services.{View,Create,Edit,Delete}`,
  `Accounting.Journals.{View,Create,Reverse}`, `Accounting.Reports.View`, `Accounting.Periods.{CloseYear,ReopenYear}`.
- Events: none. Command: `accounting:close-year {year} [--reopen] [--user=] [--tenant=]`.
- Tenancy: define Gate `accounting-tenant-access` if requests carry `{tenantId}` / `X-Tenant`.

## laravel-inventory — `elgibor-solution/laravel-inventory`
- Namespace `ESolution\Inventory`. Migrations: auto. No routes, no permissions (apps guard their own endpoints
  with `Inventory.<Resource>.<Action>`).
- Facade `Facades\Inventory`: `post(DocumentData)`, `transfer(TransferData)`, `reverse(ReversalRequest)`,
  `resumeApproved(int)`, `syncAccounting(int)`, reservations, stock card, valuation.
- Events: `Events\DocumentPosted`, `Events\AccountingSyncFailed`, `Events\ReorderPointReached`.
- Commands: `inventory:validate-config`, `inventory:modules`, `inventory:accounting:validate`,
  `inventory:accounting:sync [--list]`, `inventory:approval:validate`, `inventory:reorder:check`.
- See the `esol-inventory-flow` skill.

## laravel-approval-flow — `e-solution/laravel-approval-flow` (not on Packagist)
- Namespace `ESolution\ApprovalFlow`. Migrations: auto. Needs `ext-bcmath`, an `api` guard,
  users with `tenant_id` (`tenant_attribute`), approvable models with `status_txt` (`default_status_field`)
  and registered in `approvable_types`.
- `Services\WorkflowEngine`: `checkApprovalRequired`, `submit`, `approve`, `reject`, `cancel`, `getStatus`, `getPendingTasks`.
- Events: **string** events from the outbox (`approval:process-outbox`): `approval.submitted`,
  `approval.step_advanced`, `approval.completed`, `approval.needs_attention`. At-least-once.
- Permissions: `Approval.Requests.Create`, `Approval.Requests.InstantApprove`, `Approval.Settings.{View,Edit}`,
  `Approval.Workflows.{View,Create,Publish}`, `Approval.Rules.{View,Create,Activate}`, `Approval.Metrics.View`,
  `Approval.AuditLogs.View`.
- Schedule `approval:process-outbox`, `approval:check-sla`, `approval:anchor-audit`, `approval:metrics-snapshot`,
  `approval:purge-retained`.

## laravel-form-builder — `elgibor-solution/laravel-form-builder`
- Namespace `ESolution\DataSources`. Migrations: auto. Config `config/datasources.php`.
- `php artisan datasources:install`. HTTP-first: data sources, API builder, forms, tables, pickers, imports, uploads.
- Permissions: `FormBuilder.DataSources.{View,Create,Edit,Delete,Run,Debug}`, `FormBuilder.Apis|Forms|Imports|Uploads|DataPickers.{View,Create,Edit,Delete}`,
  `FormBuilder.Tables.{View,Create,Edit,Delete,Run}`, `FormBuilder.Hooks.Create`.
- Set `LARAVEL_FORM_BUILDER_QUERY_CONNECTION` to a SELECT-only DB user in production.

## laravel-report-builder — `elgibor-solution/laravel-report-builder`
- Namespace `ElgiborSolution\AdvancedReports`, config key `advanced-reports`. Migrations: auto.
- `php artisan advanced-reports:install`, `php artisan make:report-source Name`,
  `AdvancedReports::registerSource(...)` in a service provider.
- Permissions: `Reports.Reports.{View,Create,Edit,Delete,Run,Export}`, `Reports.Sources.{View,Connect,Disconnect}`,
  `Reports.Schedules.{View,Create,Edit,Delete,Manage}`, `Reports.Tenants.ViewAll`.
- Events: `ReportRunning`, `ReportCompleted`, `ReportFailed`, `ReportExportStarted|Completed|Failed`.

## laravel-database-encryption — `elgibor-solution/laravel-database-encryption`
- Namespace `ESolution\DBEncryption`. No migrations. Config key `laravelDatabaseEncryption` (rename deferred to next major).
- Trait `Traits\EncryptedAttribute` + `protected $encryptable = [...]`; `whereEncrypted`, `orWhereEncrypted`;
  rules `unique_encrypted`, `exists_encrypted`. Use v2 (`DB_ENCRYPTION_VERSION=2`, `DB_ENCRYPTION_INDEX_KEY` ≠ APP_KEY).
- Commands `encryptable:encryptModel`, `encryptable:decryptModel`, `encryptable:migrateToV2`.

## laravel-payment-bni — `elgibor-solution/laravel-payment-bni`
- Namespace `ESolution\BNIPayment`. Migrations: **publish** (`bni-migrations`). Paid event `Events\BniBillingPaid`.
- Permissions: none (callbacks only). Command `bni:reconcile`.

## laravel-payment-bri — `elgibor-solution/laravel-payment-bri`
- Namespace `ESolution\BriPayments`. Migrations: **publish** (`bri-migrations`).
- Paid events: `BrivaPaymentNotified` / `BrivaPaymentTenantNotified` and `QrisPaymentPaid` (≥ 3.2.0, check
  `billVerified`). `QrisPaymentNotified` / `...TenantNotified` also fire for non-`00` statuses (`isPaid()`).
  Paid events fire once: use queued listeners.
- Create migrations are rerun-safe since 3.2.0 (before that `bri_clients` was dropped on re-run).

## laravel-payment-bca — `elgibor-solution/laravel-payment-bca`
- Namespace `ESolution\BCAPayment`. No migrations, routes or events. Outbound client only
  (`Facades\Bca`: `token`, `inquiry`, `payment`, `paymentStatus`). `payment()` is never retried.
  `partnerServiceId` is required in all three payloads (≥ 2.2.2; blank → `BcaException`).

## laravel-whatsapp — `elgibor-solution/laravel-whatsapp-meta`
- Namespace `ESolution\WhatsApp`. Migrations: auto. Facade `WhatsApp` (`sendText`, `sendTemplate`, ...,
  `createToken`, `consumeToken`). Needs a queue worker and `whatsapp:broadcast-run` every minute.
- Queues (≥ 2.2.0): `queue_connection` (`WHATSAPP_QUEUE_CONNECTION`, null = app default) and `queue` (queue name,
  `WHATSAPP_QUEUE`; using it as a connection name is deprecated). Broadcast chunks retry
  `broadcast.max_retries` (3) times, `broadcast.retry_delay_seconds` (30) apart.
- String events `whatsapp.token.verified`, `whatsapp.token.verified.{type}`, `whatsapp.call_permission.updated`.
- Permissions: 25 `WhatsApp.*` abilities from `config('whatsapp.permissions')` (see its AGENTS.md).

## laravel-email — `elgibor-solution/laravel-email`
- Namespace `ESolution\LaravelEmail`. Migrations: auto. Config key `esolution_email` (`config/esolution_email.php`, ≥ 2.2.0;
  a published old `config/laravel_email.php` is merged **on top**, so its values win; deprecated until 3.0). Route names stay `laravel_email.*`. Needs a queue worker.
- Permissions: `Email.Templates.{View,Create}`, `Email.Broadcasts.{Create,Edit,Send}`, `Email.Suppressions.{View,Create,Delete}`.
- No Laravel events. Command `laravel-email:requeue-stuck`.

## laravel-chatwoot — `elgibor-solution/laravel-chatwoot`
- Namespace `ESolution\Chatwoot`. Migrations: publish (`chatwoot-migrations`), only for `CHATWOOT_CONFIG_SOURCE=database`.
- Permissions: `Chatwoot.Resources.View`, `Chatwoot.Messages.Send`, `Chatwoot.Resources.Edit`. No events.

## laravel-botpress — `elgibor-solution/laravel-botpress`
- Namespace `ESolution\Botpress`. Migrations: **publish once** (`botpress-migrations`, conversations table required);
  never re-publish: copies get new timestamps and have no `hasTable` guard.
- Permissions: `Botpress.Conversations.View`, `Botpress.Conversations.Send`. No events.

## laravel-delivery-gosend — `elgibor-solution/laravel-delivery-gosend`
- Namespace `ESolution\GoSend`. Migrations: auto; **don't publish** `gosend-migrations` (not recommended; ≥ 2.0.3 the
  migration is anonymous and skips an existing table). Facade `GoSend` (`estimatePrice`, `createBooking`,
  `getStatusByOrderNo`, `getStatusByStoreOrderId`, `cancelBooking`, `withConfig`).
- Event `Events\GoSendStatusUpdated($delivery, $payload)`. Permissions: none (guard your own
  booking endpoints). Webhook rejects everything while `GOSEND_WEBHOOK_TOKEN` is empty.

## laravel-loki-logging — `elgibor-solution/laravel-loki-logging` (default branch `master`)
- Namespace `ESolution\LaravelLokiLogging`. No migrations. Config key `l3` (rename deferred to next major).
- Channel `'loki' => ['driver' => 'monolog', 'handler' => \ESolution\LaravelLokiLogging\L3Logger::class]`;
  schedule `loki:persist` every minute. Empty `LOG_SERVER` = handler disabled.
