---
name: esol-make-module
description: Generate a whole module (registration form, list with filters and export, multi-stage approval with checklist and return-for-revision, status lifecycle, user account creation with activation, document numbers, attachments, notifications, menu, permissions, feature tests) from one YAML module spec with laravel-module-kit's `php artisan esol:make-module` and the Angular schematic `ng generate @elgiborsolution/ui:module`. Use first whenever a client asks for a new CRUD / registration / approval module in an app on the elgiborsolution packages, including requests written in Indonesian ("pendaftaran", "form", "validasi HRD", "approval bertingkat", "dikembalikan untuk revisi", "status aktif / idle / resign", "buat akun user", "nomor otomatis", "foto KTP", "provinsi / kota / kecamatan / kelurahan"), or when writing, validating or changing a module spec (modules/*.yaml).
argument-hint: "[client request or path to modules/<name>.yaml]"
---

# Generate a module from a spec

One spec (`modules/<name>.yaml`) gives you the backend (laravel-module-kit, `esol:make-module`) and the frontend
(`@elgiborsolution/ui` schematic). The generated code is plain Laravel / Angular on the package primitives,
committed and reviewed like hand-written code. Write code by hand only for what the spec cannot express
(section 6), and only outside the generated files.

Sources of truth (read the installed copies, not memory):

- Spec format: `vendor/elgibor-solution/laravel-module-kit/resources/module-spec.schema.json` (JSON Schema, version 1).
- Generated files, HTTP contract, security, tests: `vendor/elgibor-solution/laravel-module-kit/README.md`.
- Full example: `modules/salesman.yaml` in laravel-starter (the module-kit fixture `tests/Fixtures/specs/salesman.yaml`).
- Field types and request mapping: [spec-reference.md](spec-reference.md).

## 1. Check the app

```bash
composer show | grep -E 'laravel-module-kit|laravel-support|laravel-authentication|laravel-approval-flow|laravel-attachments'
grep -n default_status_field config/approval-flow.php    # must be 'approval_status' for a workflow
```

Needed: `elgibor-solution/laravel-module-kit` ^1.0 (require-dev), laravel-support ^1.3, laravel-authentication ^3.2,
plus e-solution/laravel-approval-flow ^2.1 (workflow), laravel-attachments ^1.0 (attachments), whatsapp-meta /
email ^3.1 (those channels). laravel-starter has all of them. module-kit is not on Packagist yet: install it with a
VCS repository entry (copy `repositories.module-kit` from laravel-starter's `composer.json`), then
`composer require --dev elgibor-solution/laravel-module-kit:^1.0`. The command itself refuses a spec whose packages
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

`@elgiborsolution/ui` ^0.5.0 ships the schematic. In the Angular workspace, with the same spec copied there (`--spec` is relative to the workspace folder):

```bash
npm i @elgiborsolution/ui@^0.5.0
ng generate @elgiborsolution/ui:module --spec modules/<name>.yaml --path src/app/<table-kebab>
npx ng build                                        # then the workspace's test command for the generated specs
```

Options: `--prefix` (selector prefix, default `app`), `--sharedPath` (shared `module-kit.ts` helpers), `--force`.
It writes the list (tab per status), form, detail (attachments, approval panel, lifecycle actions), API service,
routes with permission guards and specs.

## 6. What the generator does not cover, and where it goes

Not in spec version 1: detail lines / child tables / repeaters, more than one file per attachment type, computed
or cross-record fields, conditional stages (amount rules, skip a stage), approvers by role or named user (only
`permission` and `requester_superior`), more than one role per provisioned user, notifications on lifecycle
transitions, xlsx/PDF export or print layouts (use laravel-documents / report-builder), soft deletes, field-level
permissions, dashboards and reports, schema changes after release.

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

## 7. Report

Tell the user: spec path; files generated (count, from the command's table); generation time; migrations run;
permissions created (names); test result (passed / failed counts) and on which database; frontend generated or
skipped (and why, e.g. no Angular workspace); hooks still to write (superior resolver, custom rules from section 6); anything not verified.
Then run `/esol:esol-review` on the diff.
