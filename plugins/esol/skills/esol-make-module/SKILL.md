---
name: esol-make-module
description: Generate a whole module (registration form, list with filters and export, multi-stage approval with checklist and return-for-revision, status lifecycle, user account creation with activation, document numbers, attachments, notifications, menu, permissions, feature tests) from one YAML module spec with laravel-module-kit's `php artisan esol:make-module` and the Angular schematic `ng generate @elgiborsolution/ui:module`. Use first whenever a client asks for a new CRUD / registration / approval module in an app on the elgiborsolution packages, including requests written in Indonesian ("pendaftaran", "form", "validasi HRD", "approval bertingkat", "dikembalikan untuk revisi", "status aktif / idle / resign", "buat akun user", "nomor otomatis", "foto KTP", "provinsi / kota / kecamatan / kelurahan"), for a read-only report over existing tables (`kind: report`: "laporan", "rekap", "summary per salesman per bulan", target vs pencapaian), or when writing, validating or changing a module spec (modules/*.yaml).
argument-hint: "[client request or path to modules/<name>.yaml]"
---

# Generate a module from a spec

One spec (`modules/<name>.yaml`) gives you the backend (laravel-module-kit, `esol:make-module`) and the frontend
(`@elgiborsolution/ui` schematic). The generated code is plain Laravel / Angular on the package primitives,
committed and reviewed like hand-written code. Write code by hand only for what the spec cannot express
(section 6), and only outside the generated files. A read-only report over tables the app already has (one row per
record per month, sums and counts, formulas, pivot columns, a detail per row, CSV) is a `kind: report` spec: section 8.

Sources of truth (read the installed copies, not memory):

- Spec format: `vendor/elgibor-solution/laravel-module-kit/resources/module-spec.schema.json` (JSON Schema; crud specs `version: 1`, `1.1` or `1.2`, same output; report specs `1.1` or `1.2`).
- Generated files, HTTP contract, security, tests: `vendor/elgibor-solution/laravel-module-kit/README.md`.
- Full example: `modules/salesman.yaml` in laravel-starter (the module-kit fixture `tests/Fixtures/specs/salesman.yaml`).
- Field types and request mapping: [spec-reference.md](spec-reference.md). Reports: [report-reference.md](report-reference.md)
  and the kit fixture `tests/Fixtures/specs/summary-bk.yaml`.

## 1. Check the app

```bash
composer show | grep -E 'laravel-module-kit|laravel-support|laravel-authentication|laravel-approval-flow|laravel-attachments'
grep -n default_status_field config/approval-flow.php    # must be 'approval_status' for a workflow
```

Needed: `elgibor-solution/laravel-module-kit` ^1.2 (require-dev), laravel-support ^1.3, laravel-authentication ^3.2,
plus e-solution/laravel-approval-flow ^2.1 (workflow), laravel-attachments ^1.0 (attachments), whatsapp-meta /
email ^3.1 (those channels). laravel-starter has all of them. Install module-kit with
`composer require --dev elgibor-solution/laravel-module-kit:^1.2`. The command itself refuses a spec whose packages
are missing and names them.

## 2. Interview for the gaps

Read the request, draft the spec, then ask only what the request leaves open, in one batch, in the client's
language. Typical gaps:

1. **Fields**: label, type, required, max length, unique per tenant (NIK, phone, email), shown in the list,
   searchable, filterable, sortable. Enum options (stored key + label).
2. **Lookups**: which master tables already exist (model class), the label column, the cascade
   (company → branch → division: `depends_on`) and the parent column on the child table. Missing masters are
   generated first as their own small specs (no workflow), or written by hand with a factory.
3. **Regions**: which levels (province, city, district = kecamatan, subdistrict = kelurahan/desa) and whether a
   lower level must lie inside a higher one (`within`).
4. **Attachments**: each document type, required on create, allowed types (`jpg jpeg png webp pdf`), max size.
5. **Number**: format (`SLS/{YEAR}/{SEQ:5}`) and when it is assigned: on create or on final approval.
6. **Approval stages**: order, who approves (`permission` holders or the requester's superior), per-item checklist
   (which fields / attachments the approver marks valid or invalid), reason required on reject / return, may the
   approver send it back for revision, resubmit limit, submit immediately on create or save as draft first.
7. **Lifecycle after approval**: states, actions (Idle, Activate, Resign), which need a reason.
8. **Account creation**: create a login on approval? Which fields go to which `users` columns, the role (exactly
   one, it must exist or is created by the workflow seeder), the activation channels.
9. **Notifications**: who hears about submitted / approved / rejected / returned, on which channels.
10. **Menu**: parent item key, label, icon. Tenant: per tenant (default) or shared master data (`tenant: false`).

Anything outside the spec (section 6): say so now, with where it will live.

## 3. Write and validate the spec

Write `modules/<name>.yaml`. Keep `module`/`resource` StudlyCase (`resource` plural): permissions become
`<module>.<resource>.{View,Create,Edit,Delete,Export}`, one per stage `permission`, one per lifecycle `action`.

`provision_user` is checked against the real `users` table, so migrate first. Then validate:

```bash
php artisan migrate
php artisan esol:make-module modules/<name>.yaml --dry-run
```

`--dry-run` validates the whole spec (JSON Schema plus cross-field rules), checks the installed packages and the
users table, prints the plan (every file with `create` / `unchanged` / `overwrite`), and writes nothing. Each error
names its path (`fields[7].lookup.depends_on: 'division_id' is not a lookup field of this spec`). Fix and repeat
until the plan prints and the command exits 0. When an existing generated file differs (`overwrite` rows: a hand
edit or a changed spec), the plan is still printed but the command exits non-zero; `--force --dry-run` only turns
that into a success, it shows nothing more. A file with the same path that the kit did not generate fails even with
`--force` (rename the model/table).

## 4. Generate, migrate, test (backend)

```bash
php artisan esol:make-module modules/<name>.yaml        # writes files, registers the provider in bootstrap/providers.php
php artisan migrate
php artisan authentication:sync-permissions
php artisan authentication:sync-menu
php artisan db:seed --class=<Model>WorkflowSeeder       # workflow only; creates the provision_user role too
php artisan test --filter=<Model>Test                   # then the whole suite: php artisan test
```

The command prints the exact next steps; follow them. Also:

- A `requester_superior` stage needs `ESolution\ApprovalFlow\ApprovalFlow::resolveSuperiorUsing(fn (string
  $requesterId, ?Model $subject, \ESolution\ApprovalFlow\ApprovalContext $ctx) => ...)` in `AppServiceProvider::boot()`
  (return a user id, a user, a list of them, or null; without it the stage gets no approver and the request raises
  `approval.needs_attention`). Ask how the app knows a user's superior; do not invent a column.
- Approval events reach the generated listener (lifecycle start, user provisioning, notifications) through the
  outbox: `approval:process-outbox` must be scheduled (laravel-starter: `routes/console.php`). Or set
  `approval-flow.events.sync` to true (in-process after commit; the outbox stays as the retry path).
- `sync-menu` warns when `menu.parent` is not an existing menu key; fix the spec or add the parent item.
- Grant the new permissions to roles (seeder or the auth roles API). `Administrator` gets all on `db:seed`.

## 5. Frontend

`@elgiborsolution/ui` ^0.7.0 ships the schematic. In the Angular workspace, with the same spec copied there (`--spec` is relative to the workspace folder):

```bash
npm i @elgiborsolution/ui@^0.7.0
ng generate @elgiborsolution/ui:module --spec modules/<name>.yaml --path src/app/<table-kebab>
npx ng build                                        # then the workspace's test command for the generated specs
```

Options: `--prefix` (selector prefix, default `app`), `--sharedPath` (shared `module-kit.ts` helpers), `--force`.
It writes the list (tab per status), form, detail (attachments, approval panel, lifecycle actions), API service,
routes with permission guards and Jest specs (with `jest-axe`). `ng new` gives Karma (Angular 18) or Vitest (21+):
set up Jest first (steps: "Set up Jest" in `docs/modules.md` of the ui source repo, gitlab
e-solution/packages/ui-component; not shipped in the npm package): Angular 18 `jest@29.7.0 jest-preset-angular@14.6.2
jest-environment-jsdom@29.7.0 jest-axe@9.0.0`, Angular 22 `jest@30.4.2 jest-preset-angular@18.0.0
jest-environment-jsdom@30.4.1 jest-axe@11.0.0` (+ `@types/jest`, `@types/jest-axe`); `jest.config.js` with preset
`jest-preset-angular` and `transformIgnorePatterns: ['node_modules/(?!.*\\.mjs$)']`; `setup-jest.ts` calling
`setupZoneTestEnv()` (18) or `setupZonelessTestEnv()` (22) and `expect.extend(toHaveNoViolations)`;
`tsconfig.spec.json` `types: ["jest"]`, `esModuleInterop: true`; `"test": "jest"`, remove the `test` target.

## 6. What the generator does not cover, and where it goes

Not in spec version 1: detail lines / child tables / repeaters, more than one file per attachment type, computed
or cross-record fields, conditional stages (amount rules, skip a stage), approvers by role or named user (only
`permission` and `requester_superior`), more than one role per provisioned user, notifications on lifecycle
transitions, xlsx/PDF export or print layouts (use laravel-documents / report-builder), soft deletes, field-level
permissions, dashboards, schema changes after release. Read-only reports: section 8.

Customise outside the generated files. Every generated file carries `Generated by esol:make-module`; the kit
regenerates whole files (no protected regions), refuses to overwrite an edited file without `--force`, and
`--force` discards your edits. So:

- Change behaviour the spec covers: edit the spec and regenerate (review `git diff`).
- Extra rules: your own listeners on package events (`ESolution\ApprovalFlow\Events\ApprovalCompleted` /
  `ApprovalRejected` / `ApprovalReturned` / `ApprovalSubmitted`, `ElgiborSolution\Support\Lifecycle\LifecycleTransitioned`,
  `ElgiborSolution\Authentication\Events\UserProvisioned` / `UserActivated`), model observers, your own service
  provider, routes file, controller and tests for extra endpoints. Listeners filter on the subject type and are
  idempotent (approval events are at least once).
- After a migration has shipped, change the schema with a new hand-written migration, never by regenerating with
  `--force`.
- Editing a generated file is a last resort: it is then yours, every later regeneration needs `--force` and a manual
  re-apply. Note it in the PR.

## 7. Report back

Tell the user: spec path; files generated (count, from the command's table); generation time; migrations run;
permissions created (names); test result (passed / failed counts) and on which database; frontend generated or
skipped (and why, e.g. no Angular workspace); hooks still to write (superior resolver, custom rules from section 6); anything not verified.
Then run `/esol:esol-review` on the diff.

## 8. Reports (`kind: report`)

A report spec generates a read-only report over a model the app already has (simamat "Summary BK Salesman": one
row per salesman per month, period-bound counts and sums, target vs achievement %, one money column per BK rule,
totals, the trips under each row, CSV, salesmen see only their own row). No migration; the source model and its
policy are not touched. Key reference, rules and HTTP contract: [report-reference.md](report-reference.md).

1. **Check the app**: module-kit ^1.2, laravel-support, authentication. The source model `App\Models\<model>` exists
   with an `id` key; every relation the spec names is a method on it (`latest`, `pivot`, `detail`: hasMany/hasOne);
   source and related models have factories (the generated test needs them).
2. **Interview for the gaps**: the source table (one row per what?), the period (month or date range), which rows
   count (`scope.where`, OR groups, resigned-after-period rules), who sees all rows vs only their own (`scope.self` +
   `ViewAll`), tenancy (source table has `tenant_id`? keep the default `tenant: true`; `false`
   only for central/shared tables, else every tenant's rows leak to anyone with `View`), each column's source table and period column, formulas (check how the old screen averages or rounds:
   `mean_nonzero` may not match), pivot groups (lookup table + where), the detail drill-down, export, menu.
   Say up front what is not covered (reference panels, "last recalculated" times, row-number/month columns, values
   the tables don't hold).
3. **Write, validate, generate** (`version: 1.2`, `kind: report`):

   ```bash
   php artisan esol:make-module modules/<name>.yaml --dry-run   # also checks models, relations and columns against the DB
   php artisan esol:make-module modules/<name>.yaml             # 9 files, no migration
   php artisan authentication:sync-permissions                  # <Module>.<Resource>.View, ViewAll (scope.self), Export (export)
   php artisan authentication:sync-menu
   php artisan test --filter=<Resource>Test
   ```

4. **Frontend**: same `ng generate @elgiborsolution/ui:module --spec ... --path src/app/reports/<name>` (files named
   after `resource`). The page has the period picker, filters, pivot columns from `meta.pivot`, totals, a detail
   panel per row, export, Indonesian formatting, state in the URL, and its own "Tidak ada akses" state (route has no
   guard). Embed one row elsewhere with `[fixedFilters]="{ id: record.id }"` (1.2 specs only).
5. **Report back** as in section 7, plus the old screen's features not covered and any formula differences.
