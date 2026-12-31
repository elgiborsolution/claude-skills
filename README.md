# elgiborsolution Claude Code skills

A Claude Code plugin marketplace for Laravel apps built on the elgiborsolution packages
(laravel-authentication, laravel-accounting, laravel-inventory, laravel-approval-flow, laravel-payment-bni/bri/bca,
laravel-form-builder, laravel-report-builder, laravel-whatsapp-meta, laravel-email, laravel-attachments,
laravel-documents, and the others). It helps developers and AI agents work faster and ship fewer bugs. Version 0.13.0
targets the package majors released 2026-12-26 (PHP ^8.3, Laravel 12/13) plus the building blocks of 2026-12-27:
laravel-support 1.2 `Sequence`, authentication 3.1 menus, laravel-attachments 1.0, laravel-documents 1.0, and the
whatsapp-meta / email 3.1 notification channels, and the module generator of 2026-12-28: laravel-module-kit 1.0
(`esol:make-module`), approval-flow 2.1, laravel-support 1.3, authentication 3.2, form-builder 3.0.1 and the
`@elgiborsolution/ui` schematic; 0.8.0 adds report specs (laravel-module-kit 1.2 `kind: report`,
`@elgiborsolution/ui` 0.7); 0.9.0 describes laravel-accounting 5.0 (roles, posting templates, Indonesian tax,
statements, closing, adoption of an existing ledger) in the new `esol-accounting` skill; 0.9.1 follows laravel-inventory 4.6 (accounting 5 support) and accounting 5.0.1; 0.10.0 adds laravel-accounting 5.1 (fixed assets, AR/AP aging, bank reconciliation, budgets, FX, Coretax XML and XLSX/PDF exports); 0.11.0 adds laravel-accounting 5.2 (combined cross-tenant reports, closing runs, JournalGuard, adopting an existing chart); 0.12.0 adds laravel-accounting 5.3 (bank reconciliation reopen, acting user for jobs) and the 5.2.2 fork upgrade notes; 0.13.0 adds laravel-accounting 5.4 (bank reconciliation corrections, Saldo per Kategori Akun). See [CHANGELOG.md](CHANGELOG.md).

Marketplace `elgiborsolution`, one plugin `esol`:

| Skill | Use it to |
|---|---|
| `/esol:esol-start` | Find your way around an app: which package covers what, read the package's `AGENTS.md` first, sync permissions, core rules |
| `/esol:esol-make-module` | Turn a client request (often Indonesian) into a module spec, validate it with `esol:make-module --dry-run`, generate backend + frontend, migrate, sync permissions/menu, seed the workflow, run the tests, report |
| `/esol:esol-new-module` | Add a CRUD/business module: permissions + menu in config + sync, `can:` routes, `Sequence` numbers, attachments, document print, notifications, approval-flow, builders, feature tests |
| `/esol:esol-add-payment` | Wire BNI/BRI/BCA VA or QRIS: `<bank>:install`, env, callbacks, one `PaymentReceived` listener, the app's own journal keyed on `idempotencyKey()`, tests |
| `/esol:esol-accounting` | laravel-accounting 5: install + `accounting:doctor`, account roles, posting templates incl. PPN/PPh, statements, tutup buku, saldo awal, moving an existing ledger, 5.1 aset tetap / umur piutang / rekonsiliasi bank / anggaran / selisih kurs / Coretax, 5.2 laporan gabungan / closing runs / JournalGuard / own chart import, 5.3 buka kembali rekonsiliasi, 5.4 koreksi rekonsiliasi / saldo per kategori, 4.x → 5.0 → … → 5.4 |
| `/esol:esol-inventory-flow` | Inventory documents: create → approve → post, accounting bridge, reversal, `inventory:accounting:sync` |
| `/esol:esol-review` | Review a diff and list findings with `file:line` (money, permissions, tenancy, SQL, webhooks, migrations, tests, hand-rolled numbering / public uploads / PDF / WhatsApp-email glue) |
| `/esol:esol-release` | Package maintainers: CHANGELOG, semver, tag prefix, CI, GitHub release, Packagist, inventory distribution (runs only when you call it) |

Claude also loads these skills by itself when a task matches, except `esol-release`, which only runs when called.

## Install

In Claude Code:

```
/plugin marketplace add elgiborsolution/claude-skills
/plugin install esol@elgiborsolution
```

Or from a shell:

```bash
claude plugin marketplace add elgiborsolution/claude-skills
claude plugin install esol@elgiborsolution
```

## Turn it on for everyone in an app repo

Commit this to the app's `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "elgiborsolution": {
      "source": {
        "source": "github",
        "repo": "elgiborsolution/claude-skills"
      }
    }
  },
  "enabledPlugins": {
    "esol@elgiborsolution": true
  }
}
```

Teammates get the marketplace once they accept the workspace trust dialog for the folder. Claude Code
ignores `extraKnownMarketplaces` in folders that are not trusted, including `-p` runs. `enabledPlugins` in
project settings turns the plugin on but does not download it: each person runs, once per clone,

```bash
claude plugin install esol@elgiborsolution --scope project
```

To opt out on one machine, set `"esol@elgiborsolution": false` in `.claude/settings.local.json`.

## Update

```
/plugin marketplace update elgiborsolution      # refresh the listing (shell: claude plugin marketplace update elgiborsolution)
```

Then update the plugin from the **Installed** tab in `/plugin`, or `claude plugin update esol@elgiborsolution`.
Choosing **Update marketplace** in the `/plugin` **Marketplaces** tab does both. Third-party marketplaces do not
auto-update unless you set `"autoUpdate": true` next to `source` in `extraKnownMarketplaces`.

Also copy [`templates/app-CLAUDE.md`](templates/app-CLAUDE.md) to the app root as `CLAUDE.md` and fill it in.

## Develop and validate

```bash
claude plugin validate .                 # marketplace + plugin manifest + skills
claude plugin validate ./plugins/esol
claude --plugin-dir ./plugins/esol       # try the skills locally without installing
```

After you edit a skill, run `/reload-plugins` in a session or start a new one.

Rules for skill content:
- Every class, method, config key, artisan command, permission and event must exist in the package
  source (`https://github.com/elgiborsolution/<repo>`, default branch). Check before you add it.
- Keep each `SKILL.md` under about 250 lines. Move detail to a reference file next to it.
- Put unreleased package changes in [PENDING.md](PENDING.md), not in skills, until they are tagged.
- Bump `version` in `plugins/esol/.claude-plugin/plugin.json` when you publish changes, with a
  [CHANGELOG.md](CHANGELOG.md) entry. Installed users stay on the old version until it changes.

## Layout

```
.claude-plugin/marketplace.json
plugins/esol/.claude-plugin/plugin.json
plugins/esol/skills/<skill>/SKILL.md (+ reference files)
templates/app-CLAUDE.md
CHANGELOG.md
PENDING.md
LICENSE                                  # Apache-2.0
```

## License

Apache-2.0, see [LICENSE](LICENSE).
