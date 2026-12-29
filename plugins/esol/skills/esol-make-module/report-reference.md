# Report spec cheat sheet (laravel-module-kit 1.2, `kind: report`)

Authoritative: `vendor/elgibor-solution/laravel-module-kit/resources/module-spec.schema.json` and the kit README
"Reports" (full key table); example `vendor/elgibor-solution/laravel-module-kit/tests/Fixtures/specs/summary-bk.yaml`
(and `sales-activity.yaml` for tenant, `date_range` and count pivots). When they disagree, the installed copy wins.

## Top level

| Key | Notes |
|---|---|
| `version` | `1.1` or `1.2` (1.2: typed detail columns, `filter[id]`, exists `all`). Use `1.2` |
| `kind` | `report` |
| `module`, `resource`, `label` | As in crud. `resource` names files, config and routes (`SummaryBkSalesmen` → `config/summary-bk-salesmen.php`) |
| `model` | Existing source model (`App\Models\<model>`, `id` key), never migrated or changed; one report row per source row |
| `tenant` | Default `true` (source table has `tenant_id`, `TenantResolver` scoping); `false` for central tables |
| `period` | `type: month` (`?period=YYYY-MM`) or `date_range` (`?from=&to=`, `max_days` default 366); `required` (default true); `default: current\|previous` |
| `scope.where[]` | `{column, op, value}`, `{relation, column, op, value}` (whereHas) or `{any: [...]}` (OR). `op`: `= != < <= > >= in not_in null not_null`. Values `period_start` / `period_end` with offsets (`period_end+15d`). All bound |
| `scope.self` | `{user_attribute, column, unless_permission}` (default `ViewAll`): without it, only rows where column = the user's attribute (list, detail, export) |
| `columns[]` | `name`, `label`, `type`, `search`, `sort`, `filter`, `list`, `total`; source: plain / `latest` / `aggregate` / `formula` / `lookup` |
| `filters[]` | `{name, label, type: exists, relation, period_column, where, default}` |
| `pivot[]` | `{key, group, from, where, label, lookup_key, order_by, tenant, sum_as, type, value: {fn: sum\|count, relation, column, match, period_column, where}}` |
| `detail` | `{relation, period_column, columns, order_by, children: {relation, columns, order_by}}` |
| `export` | `[csv]` |
| `menu` | As in crud |

## Example (abbreviated summary-bk.yaml)

```yaml
version: 1.2                 # report specs need 1.1 or 1.2; 1.2 = typed detail columns + filter[id] + exists 'all'
kind: report
module: Sales                # permission Module segment
resource: SummaryBkSalesmen  # names files/config/routes (the model often has its own CRUD module)
model: Sales                 # existing source model, one report row per source row
label: { singular: Summary BK Salesman, plural: Summary BK Salesman }
tenant: false                # central table here; omit (default true) for tenant tables, else rows of every tenant leak
period: { type: month, required: true, default: current }      # month: ?period=YYYY-MM; date_range: ?from=&to= (max_days 366)
scope:
  where:                     # every value bound; period_start / period_end with offsets (period_end+15d, period_start-1m)
    - { column: type, op: '=', value: 1 }
    - any:                   # OR group
        - { column: status_txt, op: '=', value: salesman_aktif }
        - { relation: exitClearance, column: resigned_at, op: '>=', value: period_end+15d }
  self: { user_attribute: sales_id, column: id, unless_permission: ViewAll }   # without ViewAll: own row only; no attribute = nothing
columns:
  - { name: name, label: Salesman, search: true, sort: true }                       # source column
  - { name: nip, label: NIP, latest: { relation: metas, column: nip }, search: true } # newest related row
  - { name: divisi_biaya_id, type: lookup, lookup: { model: DivisiPenjualan, label: name }, filter: true, list: false }
  - { name: spd_count, label: SPD, aggregate: { fn: count, relation: visitSchedules, period_column: period_start } }
  - { name: target_nominal, type: money, total: true,
      aggregate: { fn: sum, relation: omsetMonthly, column: total_target_nominal, period_column: period_start, where: { sales_visit_schedule_id: 0 } } }
  - { name: achievement_nominal, type: money, total: true,
      aggregate: { fn: sum, relation: omsetMonthly, column: total_achievement_nominal, period_column: period_start, where: { sales_visit_schedule_id: 0 } } }
  - { name: bk_akomodasi, type: money, total: true, aggregate: { fn: sum, relation: absenceBk, column: nominal_bk, period_column: tanggal } }
  - { name: achievement_nominal_pct, type: percent, formula: 'percent(achievement_nominal, target_nominal)' }
  - { name: total_bk, type: money, formula: 'sum(bk_type1, bk_akomodasi)' }   # bk_type1 = pivot sum_as below
filters:
  - { name: has_spd, label: Only salesmen with an SPD, type: exists, relation: visitSchedules, period_column: period_start, default: true }
pivot:                       # one column per row of the `from` lookup table, under row.pivot.<key>_<lookup id>
  - { key: bk_type1, group: BK per kelompok per toko, from: KetentuanBkName, where: { type: 1 }, label: name, sum_as: bk_type1, type: money,
      value: { fn: sum, relation: categoryBk, column: nominal_bk, match: ketentuan_name_id, period_column: tanggal } }
detail:                      # GET {id}/detail, paginated, same period
  relation: visitSchedules
  period_column: period_start
  columns: [ { name: period_start, label: Mulai, type: date }, { name: period_end, label: Selesai, type: date } ]
  order_by: period_start
  children:
    relation: categoryBk
    columns: [ { name: ketentuanName.name, label: Ketentuan BK }, { name: nominal_bk, label: Nominal BK, type: money } ]
export: [csv]
menu: { parent: Team, label: Summary BK Salesman }
```

## Rules

Column types: `string text integer decimal money percent boolean date datetime email phone lookup`. A column's source
is one of: a source column (default), `latest`, `aggregate` (`fn: sum|count|avg|max|min`, bound to the period),
`formula`, or `lookup` (name ends in `_id`). `total: true` only on sum/count aggregates and formulas over totalled
columns. `list: false` = filter or formula input only. Formula grammar (parsed at generation, compiled to PHP, never
`eval`'d): `ratio(a,b)`, `percent(a,b)` (0-100), `diff(a,b)`, `sum(...)`, `mean_nonzero(...)`, `min(...)`, `max(...)`,
numbers, and numeric columns declared **above**; divide by 0 or null gives 0. Check the semantics against the app
being replaced: e.g. simamat averages the combined achievement differently from `mean_nonzero`. Detail columns are
strings (raw DB value) or, in 1.2, `{name, label, type}` with `type` `string|number|money|percent|date|datetime`
(bad or impossible dates come back `null`); `relation.column` reads a belongsTo/hasOne and outputs `relation_column`.
Exists filter values: `1` / `0` / `all` (1.2; skips the filter and its default); absent = `default`.
Generation fails when: `search` is not on a source or `latest` string-like column; `filter` is not on a source column;
`sort` is on a formula, text or lookup column; an aggregate has a non-numeric `type` or a `count` has a `column`; a
`sum_as` name clashes with a column (it adds a listed row column); a formula with `total` reads a `sum_as` column;
`scope.self.unless_permission` is `View` or `Export`; a column name is reserved
A relation's own `where` applies to every aggregate, pivot, `latest`, detail and filter. The kit and the Angular schematic
refuse column/filter names `id pivot children period from to range page per_page search sort filter format`.
Not covered: reference/side panels, "last recalculated" timestamps, fallback tables, row-number or month columns,
values the source tables don't hold (compute them in the app first, then report on them), xlsx/PDF.

## Generated files and HTTP contract

Generated for `resource: SummaryBkSalesmen`: `app/Http/Requests/SummaryBkSalesmen/{Index,Detail}SummaryBkSalesmenRequest.php`
(query allow-list: any other key is a 422), controller, `app/Policies/SummaryBkSalesmenPolicy.php` (Gate abilities
`summary-bk-salesmen.{viewAny,viewAll,export}`, not the model's policy), provider, `routes/summary-bk-salesmen.php`,
`config/summary-bk-salesmen.php`, `tests/Feature/Modules/SummaryBkSalesmenTest.php`, `docs/openapi/summary-bk-salesmen.json`.

HTTP (prefix `api/summary-bk-salesmen`):

| Route | Ability |
|---|---|
| `GET /?period=YYYY-MM` (or `from`,`to`) `&page&per_page(<=100)&search&sort=col\|-col&filter[name]=v&filter[id]=<id>` | View |
| `GET /{id}/detail?period&page&per_page` (out of scope or bad id = 404) | View |
| `GET /export?format=csv&<same filters>` (streamed, formula-injection guarded) | Export |
| `GET /lookups/{field}?search=` -> `[{value,label}]`, max 50 | View |

List body: `data[]` rows = `id`, listed columns in spec order (a listed lookup adds `<name without _id>_label`), `pivot`
object; numbers are JSON numbers rounded to 2 places; empty aggregate/pivot cells are `0`. `meta`: pagination,
`period {start,end}`, `pivot[] {group,key,label,type}`, `totals` (all filtered rows, only when a column has `total`).
Same shape with the envelope on or off. `filter[id]` (1.2) locks list, totals and export to one row and is ANDed
with tenant, `scope.where` and `scope.self`: out of scope = empty list, not 403/404. It also stacks with exists
filters' defaults, so an embedding page sends `filter[has_spd]=all` to show a row that has no SPD. 422 also for: a
missing required `period`, any unknown query key, any extra parameter on `/lookups/{field}`, a non-digit `filter[id]`
on an integer key. Performance: a fixed query count for any page size (asserted in the generated test); index the related tables on `(foreign key, period column)`.

## Frontend embedding

Embedding, e.g. one salesman's row inside the salesman detail page (1.2 spec):

```html
<app-summary-bk-salesmen-report [fixedFilters]="{ id: salesman.id }" />
```

Fixed filters always go to the server and hide their controls; an embedded report ignores the URL. When `id` is
fixed, each exists filter not set in `fixedFilters` is sent as `all` and its toggle hides; fix it too
(`{ id: salesman.id, has_spd: true }`) to keep it. Without `id`, toggles work as usual (`1`/`0`).
Do not fix `id` with a 1.1 spec: the schematic does not stop you, but the 1.1 backend answers 422.
