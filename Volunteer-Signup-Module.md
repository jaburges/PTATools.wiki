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
| **Recurring series** | One template copied onto every date in an Outlook series |
| **My Account** | **Signups**, under Orders. One row per opening, with a checkbox for signing up to several at once |
| **Confirmation Email** | HTML card with the event, shift time, a link to the event, and a Subscribe button for that person's calendar feed |
| **Reminder Email** | About two hours before the shift, from one hourly sweep |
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
3. Open **PTA Tools → Scheduling & Events → Volunteer Sign up**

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

### Recurring series

1. **Recurring Sign-Up Sheet**
2. Pick any event in the Outlook series. The sheet is copied onto every matching date, including dates synced later.
3. Each date keeps its own signups. Edit that date’s sheet to change one occurrence. Edit the template to change the series.
4. On **Volunteer Sign up**, a series is one collapsed row. Edit and Delete on that row apply to every date (calendar events are never changed); expand it to change a single date. One-off sheets stay as their own rows.
5. If the row warns that its Outlook series has no upcoming dates, or some dates have no sheet, use **Reconnect** to pick the right series. It shows how many sheets will be added, kept and deleted, and how many signups would be lost, before applying.
6. Trashing or cancelling the Outlook event, or deleting the event in WordPress, removes that date’s sheet, roles and signups. Moved or renamed events keep their sheets.

Azure AD users who can open PTA Tools can create, edit, and delete sheets. The Azure AD User role includes `manage_options`.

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

- **Confirmation** — sent on sign-up. It names the event, the shift date, and the activity’s Pacific start and end time, and includes **Access Event Page** so the volunteer can open the event and withdraw. A calendar invite is attached.
- **Reminder** — a list at the top of the volunteer page, such as 2 days and then 2 hours before the shift. Subject defaults to `{site_name} volunteering reminder`. One hourly job, `azure_volunteer_send_reminders`, sends each reminder once, when the shift enters that window. There is not a separate cron event per volunteer. Edit the confirmation and reminder wording under **Emails → Messages**.

---

## Database Tables

| Table | Purpose |
|-------|---------|
| `wp_azure_volunteer_sheets` | Sheets (`pta_event_id`, date, location, status) |
| `wp_azure_volunteer_activities` | Activities / spots |
| `wp_azure_volunteer_signups` | User sign-ups, plus which reminder leads have already been sent |

Created via `dbDelta()` on activate/upgrade. Unique key prevents duplicate activity/user pairs.

---

## Troubleshooting

### Sheet Not Displaying

- Module enabled; valid sheet ID; sheet Open if you expect the form

### Events Not in Dropdown

- Publish upcoming **`pta_event`** posts (Calendar Sync or manually)
- TEC is not required; if you still only have `tribe_events`, run [TEC Migrator](TEC-Migrator)

### Reminder Emails Not Sending

- Check **PTA Tools → System → Schedules** for `azure_volunteer_send_reminders` (hourly)
- Confirm the activity has a start time on that event’s date
- A shift farther out than the longest reminder waits for a later run

---

## Related

- [Calendar Sync](Calendar-Sync-Module)
- [Upcoming Events](Upcoming-Events-Module)
- [TEC Migrator](TEC-Migrator)
- [Shortcode Reference](Shortcode-Reference)
