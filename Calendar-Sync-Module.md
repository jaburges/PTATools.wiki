# Calendar Sync Module

Synchronize Outlook calendars into PTA Tools’ native **`pta_event`** custom post type. Outlook is the source of truth; each sync creates/updates local event posts and category terms.

> **TEC retired (v3.97+).** This module no longer writes to The Events Calendar. If your site still has `tribe_events` posts, use the [TEC Migrator](TEC-Migrator) once, then keep syncing with this page.

---

## Overview

| Feature | Description |
|---------|-------------|
| One-way Sync | Outlook → `pta_event` |
| Category Mapping | Map each Outlook calendar to a `pta_event_category` |
| Scheduled Sync | Per-mapping and global cron via PTA Tools |
| Repair Metadata | Fix Outlook IDs / mirror bookkeeping on existing posts |
| Sync History | Recent activity from the plugin activity log |

---

## Requirements

- Calendar module auth on **PTA Tools → Calendar → Config** (M365 user + shared mailbox)
- Azure App Registration with `Calendars.Read` (add `Calendars.ReadWrite` only if you enable two-way flows later)
- **No The Events Calendar plugin**

---

## Configuration

### Location
**PTA Tools → Calendar → Calendar Sync**

Related tabs:
- **Config** — M365 authenticate / revoke, Azure credentials, global sync defaults (frequency, lookback, lookahead)
- **Calendar Embed** — shortcode embedding (separate from sync)
- **Upcoming Events** — `[up-next]` display

### Authentication

1. Open **Calendar → Config**
2. Enter **Microsoft 365 email** and **Shared Mailbox email**
3. Save, then **Authenticate Calendar** and grant permissions
4. Return to **Calendar Sync** — the mapping UI unlocks when auth is present

### Calendar Mapping

1. Click **Fetch Available Calendars** (or add mapping after calendars load)
2. For each Outlook calendar:
   - Select the Outlook calendar
   - Set **Calendar name**. Outlook often titles every mailbox calendar "Calendar", so this label is what Now and Next and `exclude-calendars` should use
   - Pick an existing **`pta_event_category`** or type a new category name
   - Enable **Sync** for that row if it should run on Sync Now / cron
3. Save the mapping

| Setting | Description |
|---------|-------------|
| **Outlook Calendar** | Source calendar from M365 |
| **Calendar name** | Label you choose. Falls back to the PTA category, then the mailbox, then Outlook’s title |
| **Category** | Target `pta_event_category` term |
| **Sync enabled** | Included in Sync Now / scheduled runs |

### Global Sync Defaults (Config tab)

| Setting | Description |
|---------|-------------|
| **Lookback Days** | How far back to pull (default ~30) |
| **Lookahead Days** | How far forward to pull (default ~365) |
| **Sync Frequency** | Cadence for the global `azure_calendar_sync_events` hook when mappings are enabled |

Per-mapping schedules can override the global cadence.

---

## Synchronization

### Manual Sync

1. **PTA Tools → Calendar → Calendar Sync**
2. Click **Sync Now**
3. Review counts / Recent Sync History

### Repair Metadata

Use **Repair Metadata** when posts exist but Outlook IDs or category tags are inconsistent after a migration or partial sync.

### What gets written

Each synced event becomes a `pta_event` post with TEC-compatible meta keys (kept on purpose for migration compatibility), including:

- `_EventStartDate` / `_EventEndDate` (and UTC variants)
- `_outlook_event_id`, `_outlook_calendar_id`, sync timestamps
- Category term on `pta_event_category`

---

## Displaying synced events

- **`[up-next]`** — see [Upcoming Events](Upcoming-Events-Module)
- Single event URLs use the `pta_event` rewrite (`/event/<slug>/`)
- Volunteer sheets and Classes link to `pta_event` posts, not TEC

---

## Troubleshooting

| Symptom | Check |
|---------|--------|
| Sync Now disabled / warning banner | Authenticate on **Calendar → Config** |
| No calendars listed | Shared mailbox permissions; re-auth; Graph `Calendars.Read` |
| Events missing on homepage | Purge page cache; confirm `[up-next]` categories; see Upcoming Events docs |
| Still seeing `tribe_events` in DB | Run [TEC Migrator](TEC-Migrator) dry-run, then commit |

---

## Related

- **[TEC Migrator](TEC-Migrator)** — Leave The Events Calendar
- **[Upcoming Events](Upcoming-Events-Module)** — Frontend shortcode
- **[Calendar Embed](Calendar-Embed-Module)** — Embed Outlook UI (not the same as sync)
- **[Classes Module](Classes-Module)** — Class products create `pta_event` sessions
