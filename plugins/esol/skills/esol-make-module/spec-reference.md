# Module spec cheat sheet (laravel-module-kit 1.2, `kind: crud`)

Authoritative: `vendor/elgibor-solution/laravel-module-kit/resources/module-spec.schema.json` and the kit README
"Spec format". This page summarises it; when they disagree, the installed schema wins.

## Top level

| Key | Required | Notes |
|---|---|---|
| `version` | yes | `1`, `1.1` or `1.2` (same crud output). Reports (`kind: report`): [report-reference.md](report-reference.md) |
| `module`, `resource`, `model` | yes | StudlyCase. `resource` plural. Permissions `Module.Resource.Action` |
| `table` | yes | snake_case. Framework/package tables (`users`, `roles`, `approval_*`, ...) are refused |
| `label` | yes | `{ singular, plural }` |
| `tenant` | no | default `true`: `tenant_id string(64)`, rows scoped by `TenantResolver`, `unique(tenant_id, x)`. `false` = shared by all tenants |
| `number` | no | `{ field, format, on: create\|approved }`; exactly one `{SEQ}`/`{SEQ:n}`, plus `{YEAR} {YY} {MONTH} {DAY}`; `approved` needs a workflow |
| `fields[]` | yes | 1-200, see below |
| `attachments[]` | no | `{ name, label, required, mimes: [jpg jpeg png webp pdf], max_kb }` (default mimes jpg/png/pdf, 4096 KB); one file per type |
| `workflow` | no | `{ type, submit_on_create (default true), max_resubmits, stages[] }` |
| `lifecycle` | no | `{ field, initial, transitions[]: { action, from[], to, reason_required } }`; starts on approval (workflow) or on create |
| `on_approved.provision_user` | no | `<users column>: <field>` pairs + `roles: [one]`, `activation_channels` (`mail whatsapp esolution-email`), `match`, `force_link`; needs a workflow |
| `notifications` | no | `submitted\|approved\|rejected\|returned: { to: approvers (submitted only)\|requester, channels: [database whatsapp esolution-email], template }`; needs a workflow |
| `export` | no | `[csv]` (streamed, formula-escaped) |
| `menu` | no | `{ parent, label, icon, order }`; `parent` is a menu key (`Team` → `team`) |

Stage: `{ key, label, permission (Action segment), approvers: { type: permission | requester_superior },
checklist: [field or attachment names], reason_required_on_reject, reason_required_on_return, allow_return }`.

## Field types

Common keys: `name` (snake_case), `type`, `label`, `rules` (extra Laravel rules, no pipes; `required` makes the
column NOT NULL), `unique` (per tenant), `list`, `search`, `sort`, `filter`.

| `type` | Column | Validation the kit adds | Extra keys / notes |
|---|---|---|---|
| `string` | `string(length)` (255) | `string`, `max:length` | `length` (1-1000). `digits:16` etc. via `rules` |
| `text` | `text` | `string` | not filterable or sortable |
| `integer` | `integer` | `integer`, 32-bit range | `min:`/`max:` via `rules` |
| `decimal` | `decimal(precision, scale)` (18, 2) | `numeric` + decimal places | string in PHP, never float |
| `boolean` | `boolean` default false | `sometimes`, `boolean` | |
| `date` | `date` | `date_format:Y-m-d` | |
| `datetime` | `dateTime` | `date` | |
| `email` | `string(255)` | `email:rfc` | |
| `phone` | `string(20)` | normalised (`0812...`/`62812...` → `+62812...`), then E.164 regex | CSV export shows `'+62...` |
| `enum` | `string` | `in:` the option keys | `options: { KEY: Label }` required |
| `lookup` | FK (`unsignedBigInteger` or `string(64)`), `restrictOnDelete` | tenant-scoped exists; child belongs to parent | `lookup: { model, label, key, depends_on, parent_column, tenant }`; the model must exist with a factory |
| `region` | `string(13)` | `IndonesianRegionCode` (support ^1.3), format only | `level: province\|city\|district\|subdistrict` (`village` = subdistrict), `within: <higher region field>` |

Refused: names the kit owns (`id`, `tenant_id`, `created_by`, `approval_status`, `approved_at`, `attachments`,
`search`, `sort`, `filter`, `page`, `per_page`, ...), `unique`/`exists`/`nullable` rules (use `unique: true` /
`type: lookup`), `search` outside `string text email phone region`, `filter` on `text decimal datetime`,
`sort` on `text lookup`, `unique` outside `string email phone integer region date`, `depends_on` that is not another lookup, checklist items that are not
fields or attachments, permission names that clash, unreachable lifecycle states.

## Mapping a typical request

| Client says (Indonesian / English) | Spec |
|---|---|
| Pendaftaran / registration form with N fields | `fields[]`; `list: true` on the columns of the list page, `search` on name/NIK/phone |
| NIK 16 digit, unik | `{ name: nik, type: string, length: 16, rules: [required, 'digits:16'], unique: true }` |
| No. HP / WhatsApp, unik | `{ type: phone, rules: [required], unique: true }` |
| Jenis kelamin, agama, status nikah | `type: enum` with `options` |
| Perusahaan → cabang → divisi | `type: lookup`, `depends_on` on each child (`parent_column` when the column name differs) |
| Alamat KTP provinsi / kota / kecamatan / kelurahan | `type: region` per level, `within:` the next higher level |
| Foto KTP, selfie, KK, NPWP, buku tabungan | `attachments[]` (one per photo type), `required`, `mimes`, `max_kb` |
| Nomor otomatis SLS/2026/00001 | `number: { field: code, format: 'SLS/{YEAR}/{SEQ:5}' }` (`on: approved` to number only approved rows) |
| Validasi HRD dengan checklist valid / tidak valid per dokumen | stage `{ key: hrd, permission: ApproveHrd, approvers: { type: permission }, checklist: [ktp, selfie, nik] }` |
| Ditolak wajib alasan | `reason_required_on_reject: true` |
| Dikembalikan untuk revisi, lalu diajukan ulang | `allow_return: true` (+ `reason_required_on_return`), `workflow.max_resubmits` |
| Disetujui atasan langsung | stage `approvers: { type: requester_superior }` + `ApprovalFlow::resolveSuperiorUsing()` in the app |
| Approval bertingkat (HRD → Admin → Direktur) | one `stages[]` item per level, in order |
| Simpan draft dulu, ajukan nanti | `submit_on_create: false` (then `POST /{id}/submit`) |
| Status aktif / idle / resign setelah disetujui | `lifecycle: { field: status, initial: active, transitions: [Idle, Activate, Resign] }`, `reason_required` where asked |
| Buat akun login setelah disetujui, aktivasi lewat WA / email | `on_approved.provision_user: { phone_number: phone, name: name, email: email, roles: [Salesman], activation_channels: [whatsapp, esolution-email] }` |
| Notifikasi ke approver / pemohon | `notifications.submitted: { to: approvers, ... }`, `approved/rejected/returned: { to: requester, ... }` |
| Tab per status, filter, pagination | list page of the Angular schematic; `filter: true` on the filter fields |
| Export Excel | `export: [csv]` (opens in Excel); real xlsx is not generated (report-builder) |
| Menu di bawah "Team" | `menu: { parent: Team, label: ..., icon: ... }` |

The salesman example (`modules/salesman.yaml`) covers every row above except `within`, `submit_on_create: false`
and `number.on: approved`.
