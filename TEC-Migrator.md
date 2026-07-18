# TEC Migrator

One-shot tooling to retire **The Events Calendar (TEC)** on a site that already uses PTA Tools’ native `pta_event` model.

> This is **not** an ongoing integration. Calendar Sync writes only to `pta_event` (v3.97+). Use this migrator when leftover `tribe_events` / TEC tables / settings remain after the retirement.

---

## Status

| Item | Status |
|------|--------|
| Runtime TEC integration | **Retired** — plugin no longer depends on TEC |
| Data migrator | **Available** — ops script `infra/ops/retire-tec.php` |
| Admin UI | None — run as a temporary MU-plugin / ops endpoint |
| Diagnostics | REST diagnostics endpoints can report tribe vs `pta_event` counts |

Repo references:
- Script: [`infra/ops/retire-tec.php`](https://github.com/jaburges/PTATools/blob/main/infra/ops/retire-tec.php)
- Audit: [`docs/tec-retirement-audit-2026-05-22.md`](https://github.com/jaburges/PTATools/blob/main/docs/tec-retirement-audit-2026-05-22.md)
- Runbook: [`docs/runbooks/tec-retirement-migration.md`](https://github.com/jaburges/PTATools/blob/main/docs/runbooks/tec-retirement-migration.md)

---

## What the migrator does

Token-gated. Modes:

| Mode | Query | Behavior |
|------|-------|----------|
| Dry-run | `?retire_tec=<TOKEN>` | Reports what would change |
| Commit | `?retire_tec=<TOKEN>&commit=1` | Applies changes |
| Undo | `?retire_tec=<TOKEN>&undo=1` | Reverts **post_type renames only** (settings/tables not restored) |

### Commit steps

1. Rename post types in place (meta keys unchanged):
   - `tribe_events` → `pta_event`
   - `tribe_venue` → `pta_venue`
   - `tribe_organizer` → `pta_organizer`
2. `wp_azure_volunteer_sheets.tec_event_id` → `pta_event_id`
3. Rename `wp_azure_tec_calendar_mappings` → `wp_azure_calendar_mappings` and `tec_category_*` → `category_*`
4. Drop legacy TEC sync tables (`wp_azure_tec_sync_history`, `_conflicts`, `_queue`)
5. Clean settings: remove `enable_tec_integration` / `tec_*` keys; set calendar owner to `pta`
6. Unschedule `azure_tec_*` cron hooks

Idempotent: safe to re-run; each step checks state first. After a successful commit the MU-plugin can self-remove.

---

## How to run (operators)

1. Take a DB backup (PTA Tools Backup module or mysqldump).
2. Copy `infra/ops/retire-tec.php` into `wp-content/mu-plugins/` on the target site (or load equivalently).
3. Hit the site with the dry-run URL (token is embedded in the script — rotate/change for your environment before use).
4. Review JSON report (counts of posts to rename, tables, settings).
5. Re-hit with `&commit=1`.
6. Deactivate/delete The Events Calendar plugin if still installed.
7. Confirm **Calendar → Calendar Sync** and `[up-next]` show expected events.
8. Remove the MU-plugin if it did not self-delete.

### Undo caveats

`&undo=1` only renames post types back. Dropped tables and cleaned settings are **not** restored. Prefer restoring from backup if you need a full rollback.

---

## Why meta keys still look like TEC

`pta_event` intentionally keeps `_EventStartDate`, `_EventEndDate`, venue IDs, etc. That lets the migrator rename `post_type` without rewriting postmeta, and keeps Classes / Volunteer / Tickets / Upcoming Events on one schema.

---

## After migration

- Use [Calendar Sync](Calendar-Sync-Module) for Outlook → `pta_event`
- Use [Upcoming Events](Upcoming-Events-Module) for `[up-next]`
- Do **not** reinstall TEC unless you have a separate non–PTA Tools reason
- Volunteer Sign Up and Classes already target `pta_event`

---

## Related

- [Calendar Sync](Calendar-Sync-Module)
- [Upcoming Events](Upcoming-Events-Module)
- [Volunteer Sign Up](Volunteer-Signup-Module)
- [Classes](Classes-Module)
