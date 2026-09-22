# Upcoming Events Module

Display upcoming events from PTA Tools’ native **`pta_event`** posts with the `[up-next]` shortcode. No Azure credentials and no The Events Calendar required.

---

## Overview

| Feature | Description |
|---------|-------------|
| Native events | Reads `pta_event` posts |
| Shortcode | `[up-next]` with layout / filter options |
| Categories | Uses `pta_event_category` and calendar display names for excludes |
| Week | Sunday–Saturday by default |
| Cache aware | Purges page cache when events change (recent builds) |
| De-duplication | By Outlook event ID / post identity |

---

## Requirements

- Upcoming Events / Calendar stack enabled as in your admin UI
- **`pta_event` posts** (from Calendar Sync, Classes, or manual entry)
- **Not required:** The Events Calendar, Azure credentials

---

## Configuration

**Location:** PTA Tools → Calendar → Upcoming Events

Provides shortcode docs, live preview, and category reference for `pta_event_category`.

---

## Shortcode

### Basic

```
[up-next]
```

This week is Sunday–Saturday. Hide one mapped calendar with its display name:

```
[up-next exclude-calendars="Staff"]
[nl-now-next exclude-calendars="Math Adventures" enable_links="false"]
```

`exclude-calendars` matches the mapping’s calendar name, the PTA category, or the mapping id. The shared Outlook title "Calendar" is ignored when more than one mapping has that title. `week-start="monday"` keeps a Monday week.

### Common attributes

| Attribute | Example | Description |
|-----------|---------|-------------|
| `columns` | `2` | Layout columns |
| `current-week` | `true` | Include current week |
| `next-week` | `true` | Include next week |
| `coming-up-days` | `30` | Horizon in days |
| `exclude-categories` | `Art` | Comma-separated `pta_event_category` names |
| `exclude-calendars` | `Staff` | Calendar display name, category, or mapping id |
| `week-start` | `sunday` | `sunday` or `monday` |
| `show-time` | `true` | Show times |
| `link-titles` | `true` | Link to single event |
| `show-join-meeting` | `true` | Show online meeting join when present |
| `show-location` | `false` | Top right: join link when online, otherwise the location |
| `include-volunteer-spaces` | `false` | Spots filled out of spots needed, such as 1/2 |

Example:

```
[up-next exclude-categories="Art" columns="2" coming-up-days="45"]
```

Newsletter editors using AcyMailing can insert the same output via the `{upcoming-events}` dynamic tag (when AcyMailing is installed). Named visual themes live on this same admin tab.

### `[nl-now-next]`

Compact this-week / next-week block for newsletter HTML. See [Shortcode Reference](Shortcode-Reference).

### `[ptsa-meetings]`

Board meeting list (attachments, location, join link). Filter with `upcoming="true"` on a public meetings page.

---

## Troubleshooting

| Symptom | Check |
|---------|--------|
| No events | Publish future `pta_event` posts; check exclude-categories; run Calendar Sync |
| Stale homepage | Purge page cache / redeploy plugin (cache purge hooks on event change) |
| Duplicates | Upgrade to recent 3.10x builds with de-dupe; clean leftover mirrors after TEC retirement |
| Expecting TEC | TEC is retired — migrate with [TEC Migrator](TEC-Migrator) |

---

## Related

- [Calendar Sync](Calendar-Sync-Module)
- [TEC Migrator](TEC-Migrator)
- [Shortcode Reference](Shortcode-Reference)
