# Volunteer Sign Up Module

A SignUpGenius-style volunteer coordination system. Create sign-up sheets for events, define activities with volunteer spots, and let users sign up from the frontend. Optionally link sheets to native **`pta_event`** posts.

---

## Overview

| Feature | Description |
|---------|-------------|
| **Sign-Up Sheets** | Title, description, date, location |
| **Event link** | Optional link to a `pta_event` to auto-populate date/venue |
| **Activities / Roles** | Names, descriptions, spot counts |
| **Frontend Sign-Up** | Login required; guests see login prompt |
| **Confirmation Email** | Sent after sign-up |
| **Reminder Email** | ~1 day before event via daily cron |
| **Shortcode** | `[volunteer_signup id="X"]` |
| **Withdraw** | Users can remove themselves |

---

## Prerequisites

- **Volunteer Sign Up** enabled under Calendar on Main Settings
- Events for the picker come from **`pta_event`** (The Events Calendar is **not** required)

---

## Enable the Module

1. **PTA Tools → Main Settings**
2. Under **Calendar**, enable **Volunteer Sign Up**
3. Open **PTA Tools → Calendar → Volunteer Sign Up**

---

## Configuration

### Creating a Sign-Up Sheet

1. **New Sign-Up Sheet**
2. Fill in:
   - **Title**
   - **Description** (optional)
   - **Link to event** — pick a published upcoming `pta_event` (auto-fills date/location)
   - **Event Date** / **Location** (manual if not linking)
   - **Status** — Open or Closed
3. Add **Activities / Roles**
4. **Save Sheet**

### Embedding

```
[volunteer_signup id="1"]
```

---

## Frontend Experience

- Logged-in users see activities, spots, save/withdraw
- Guests see login/register prompt
- Closed sheets show a closed message only

---

## Emails

- **Confirmation** — immediately on save
- **Reminder** — daily job `azure_volunteer_send_reminders` for events in the next ~24 hours

---

## Database Tables

| Table | Purpose |
|-------|---------|
| `wp_azure_volunteer_sheets` | Sheets (`pta_event_id`, date, location, status) |
| `wp_azure_volunteer_activities` | Activities / spots |
| `wp_azure_volunteer_signups` | User sign-ups + reminder flag |

Created via `dbDelta()` on activate/upgrade. Unique key prevents duplicate activity/user pairs.

---

## Troubleshooting

### Sheet Not Displaying

- Module enabled; valid sheet ID; sheet Open if you expect the form

### Events Not in Dropdown

- Publish upcoming **`pta_event`** posts (Calendar Sync or manually)
- TEC is not required; if you still only have `tribe_events`, run [TEC Migrator](TEC-Migrator)

### Reminder Emails Not Sending

- Check **PTA Tools → System → Schedules** for `azure_volunteer_send_reminders`
- Confirm event dates on sheets

---

## Related

- [Calendar Sync](Calendar-Sync-Module)
- [Upcoming Events](Upcoming-Events-Module)
- [TEC Migrator](TEC-Migrator)
- [Shortcode Reference](Shortcode-Reference)
