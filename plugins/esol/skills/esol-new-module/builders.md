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
        return \DB::table('sales_orders');   // tenant scoping: security.enforce_tenant_scope + tenant_column
    }
}

// AppServiceProvider::boot()
AdvancedReports::registerSource(\App\Reports\Sources\SalesOrderReportSource::class);
```

- Sources are the trust boundary: only declared fields can be filtered/sorted/grouped.
- `decimal` fields/parameters stay exact strings.
- Abilities: `Reports.Reports.{View,Create,Edit,Delete,Run,Export}` plus per-report grants
  (`ReportPermission`); `Reports.Tenants.ViewAll` lets a tenant-less user see all tenants.
- PDF needs `barryvdh/laravel-dompdf`, XLSX needs `maatwebsite/excel`.
