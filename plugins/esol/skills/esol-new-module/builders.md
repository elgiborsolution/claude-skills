# When to use the builder packages

Check `vendor/elgibor-solution/laravel-form-builder/AGENTS.md` and
`vendor/elgibor-solution/laravel-report-builder/AGENTS.md` before relying on any route or class below.

## laravel-form-builder (`ESolution\DataSources`)

Good for: admin lists/detail screens over existing tables, pickers, generated CRUD APIs, Excel imports,
uploads, configured as rows through its management API (prefix `api/`, middleware `api`, `auth:api`).
Not for: documents with money math, posting, state machines (write a module).

- Install: `php artisan datasources:install`, `php artisan migrate`.
- Management abilities `FormBuilder.<Resource>.<Action>` (e.g. `FormBuilder.DataSources.Create`,
  `FormBuilder.Forms.Edit`, `FormBuilder.Tables.Run`); sync with `authentication:sync-permissions`.
- Runtime (generated) routes are behind `routes.dynamic.middleware` (auth) plus each config's own
  middlewares: add a `can:<Module.Resource.Action>` middleware on the API config for app data.
- Production: `LARAVEL_FORM_BUILDER_QUERY_CONNECTION` = SELECT-only DB user. Custom SQL must be a single
  `SELECT` with `?` bindings; identifiers only from allow-listed runtime variables.
- Hooks: implement `Contracts\BeforeExecuteHookInterface` (throw `Exceptions\ApiHookException` to deny),
  `DataSourceBeforeExecuteHookInterface` / `AfterExecuteHookInterface`. Keep `allow_hook_generation` false.
- Tenant selection only via `ForceDatabaseConnection` / `Support\DataSourceConnectionScope` and the
  optional `datasources.select-tenant` Gate.

## laravel-report-builder (`ElgiborSolution\AdvancedReports`, config `advanced-reports`)

Good for: module reports, exports (CSV/PDF/XLSX), scheduled email reports.

```bash
php artisan advanced-reports:install
php artisan make:report-source SalesOrderReportSource
```

```php
use ElgiborSolution\AdvancedReports\Security\TenantScope;
use ElgiborSolution\AdvancedReports\Sources\ReportSource;
use Illuminate\Contracts\Database\Query\Builder;

class SalesOrderReportSource extends ReportSource
{
    public function key(): string { return 'sales_orders'; }
    public function label(): string { return 'Sales Orders'; }

    protected function defineFields(): array
    {
        return [
            $this->field('number', 'Order No'),
            $this->field('total_amount', 'Amount', type: 'decimal', aggregatable: true),
        ];
    }

    public function query(array $parameters = []): Builder
    {
        // The package's TenantScope only covers its own models (Report, ReportRun, ReportExport, ...),
        // NOT rows your source returns: filter by tenant here and fail closed.
        $tenantId = app(TenantScope::class)->resolveTenantId();   // binding, security.tenant_resolver, or user tenant_id
        $query = \DB::table('sales_orders');

        return $tenantId === null
            ? $query->whereRaw('1 = 0')                            // no tenant: no rows
            : $query->where('tenant_id', $tenantId);
    }
}

// AppServiceProvider::boot()
use ElgiborSolution\AdvancedReports\Facades\AdvancedReports;

AdvancedReports::registerSource(\App\Reports\Sources\SalesOrderReportSource::class);
```

- Sources are the trust boundary: only declared fields can be filtered/sorted/grouped.
- Tenant isolation of report **data** is the source's job (above); `security.enforce_tenant_scope` scopes
  only the package's report/run/export/schedule/snapshot rows.
- `decimal` parameters are bound as exact strings. Column `format: 'decimal'` casts to float in JSON output
  (text exports CSV/HTML/PDF/XLSX keep the exact string when the float would round); leave `format` unset
  where JSON consumers need exact amounts.
- Abilities: `Reports.Reports.{View,Create,Edit,Delete,Run,Export}` plus per-report grants
  (`ReportPermission`); `Reports.Tenants.ViewAll` lets a tenant-less user see all tenants.
- PDF needs `barryvdh/laravel-dompdf`, XLSX needs `maatwebsite/excel`.
