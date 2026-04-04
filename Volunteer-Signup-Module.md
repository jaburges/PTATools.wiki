# Volunteer Sign Up Module

A SignUpGenius-style volunteer coordination system. Create sign-up sheets for events, define activities with volunteer spots, and let users sign up from the frontend. Optionally link sheets to The Events Calendar events.

---

## Overview

| Feature | Description |
|---------|-------------|
| **Sign-Up Sheets** | Create sheets for events with title, description, date, and location |
| **TEC Integration** | Link to The Events Calendar events to auto-populate date and venue |
| **Activities / Roles** | Define activities with names, descriptions, and spot counts |
| **Frontend Sign-Up** | Users select activities and save; login required |
| **Confirmation Email** | Sent immediately after sign-up with event details |
| **Reminder Email** | Sent 1 day before the event via daily cron job |
| **Shortcode** | `[volunteer_signup id="X"]` to embed on any page |
| **Withdraw** | Users can remove themselves from activities |

---

## Prerequisites

- **Volunteer Sign Up** module enabled under Calendar on Main Settings
- **The Events Calendar** (optional) — required for TEC event linking

---

## Enable the Module

1. Go to **PTA Tools > Main Settings**
2. Under the **Calendar** module card, check **Volunteer Sign Up**
3. Navigate to **PTA Tools > Calendar > Volunteer Sign Up** tab

---

## Configuration

### Creating a Sign-Up Sheet

1. Click **New Sign-Up Sheet**
2. Fill in:
   - **Title** — e.g. "Art Night Volunteers"
   - **Description** — optional details for volunteers
   - **Link to TEC Event** — selecting an event auto-populates date and location
   - **Event Date** — date and time of the event
   - **Event Location** — venue name or address
   - **Status** — Open (accepting sign-ups) or Closed
3. Add **Activities / Roles** — each with a name, optional description, and number of spots needed
4. Click **Save Sheet**

### Managing Sheets

The admin table shows all sheets with:
- Title, event date, location
- Activity count and spots filled
- Status badge (Open / Closed)
- Copyable shortcode
- Edit and Delete buttons

### Embedding on a Page

Copy the shortcode from the admin table and place it on any page or post:

```
[volunteer_signup id="1"]
```

---

## Frontend Experience

### For Logged-In Users

- Sheet header with title, description, event date, and location
- Activity cards showing:
  - Activity name and description
  - Spots remaining (e.g. "2 of 3 filled")
  - Names of current volunteers
  - Checkbox to sign up (or "Full" badge if all spots taken)
  - Withdraw button for activities already signed up for
- **Save** button to commit selections
- Success/error messages after saving

### For Guests

- A login/register prompt is shown instead of the sign-up form
- After logging in, the user is returned to the sign-up sheet

### Closed Sheets

- A "This sign-up sheet is closed" message is displayed
- No sign-up actions are available

---

## Emails

### Confirmation Email

Sent immediately when a user saves their sign-up. Includes:
- Event name (sheet title)
- Activities they signed up for
- Event date and location

### Reminder Email

A daily scheduled job (`azure_volunteer_send_reminders`) checks for events happening within the next 24 hours and sends reminders to all signed-up volunteers. Each user receives at most one reminder per sign-up.

---

## Database Tables

| Table | Purpose |
|-------|---------|
| `wp_azure_volunteer_sheets` | Sheet definitions: title, description, TEC event link, date, location, status |
| `wp_azure_volunteer_activities` | Activities within a sheet: name, description, spots needed, sort order |
| `wp_azure_volunteer_signups` | User sign-ups: activity ID, user ID, timestamp, reminder sent flag |

Tables are created automatically via `dbDelta()` on plugin activation or upgrade. The `activity_user` unique key prevents duplicate sign-ups.

---

## Shortcode Reference

### `[volunteer_signup]`

```
[volunteer_signup id="1"]
```

| Parameter | Default | Required | Description |
|-----------|---------|----------|-------------|
| `id` | - | Yes | Sign-up sheet ID |

---

## Troubleshooting

### Sheet Not Displaying

- Ensure Volunteer Sign Up module is enabled
- Verify the sheet ID in the shortcode matches an existing sheet
- Check the sheet status is "Open" (closed sheets show a message, not the form)

### TEC Events Not in Dropdown

- Install and activate The Events Calendar plugin
- Events must be published with a future start date

### Reminder Emails Not Sending

- Ensure WordPress cron is running (check PTA Tools > System > Schedules)
- The `azure_volunteer_send_reminders` job should appear in scheduled jobs
- Check that event dates are set correctly on the sheets

---

## Related

- **[Calendar Sync Module](Calendar-Sync-Module)** — Sync Outlook calendars to TEC
- **[Upcoming Events Module](Upcoming-Events-Module)** — Display upcoming TEC events
- **[Shortcode Reference](Shortcode-Reference)** — All shortcodes
- **[Donations Module](Donations-Module)** — Checkout donations
