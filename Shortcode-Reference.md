# Shortcode Reference

Complete reference for all shortcodes provided by PTA Tools (Microsoft WP).

---

## Quick Reference

| Shortcode | Module | Description |
|-----------|--------|-------------|
| `[azure_sso_login]` | SSO | Microsoft login button |
| `[azure_sso_logout]` | SSO | Logout button |
| `[azure_user_info]` | SSO | Display user information |
| `[azure_calendar]` | Calendar Embed | Full calendar display |
| `[azure_calendar_events]` | Calendar Embed | Event list |
| `[up-next]` | Upcoming Events | Native `pta_event` upcoming list |
| `[class_schedule]` | Classes | Class schedule |
| `[class_pricing]` | Classes | Class pricing info |
| `[azure_email_form]` | Email | Contact form |
| `[pta-roles-directory]` | PTA | Roles directory |
| `[pta-department-roles]` | PTA | Department roles |
| `[pta-org-chart]` | PTA | Organization chart |
| `[pta-open-positions]` | PTA | Open positions |
| `[pta-department-vp]` | PTA | Department VP |
| `[pta_form id="X"]` | Forms | A form built under Communications → Forms |
| `[pta-donate]` | Donations | Standalone donation form |
| `[giving-levels]` (also `[WAG]`) | Donations | Suggested giving levels + optional thermometer |
| `[Donation-progress]` / `[donation-progress]` | Donations | Standalone campaign thermometer |
| `[donations-list]` | Donations | Public gift table (no names or emails) |
| `[class-competition]` | Donations | Class race scored from donation orders |
| `[volunteer_signup id="X"]` | Volunteer Sign Up | Event volunteer sign-up sheet |
| `[parent-directory]` | Membership | Parent directory; viewers need a current paid membership |
| `[pta_newsletter_signup]` | Newsletter | Public subscribe form |
| `[newsletter-archive]` | Newsletter | List of published newsletter pages |
| `[nl-now-next]` | Upcoming Events | Compact this-week / next-week block for emails |
| `[ptsa-meetings]` / `[PTSA-meetings]` | Calendar | Board meeting list with attachments |
| `[auction-display]` | Auction | Live auction item grid |
| `[pta_user_dropdown]` | User Management | Header account dropdown |
| `[user-account-dropdown]` / `[user-account-menu]` | User Management | Same family of header account UI |
| `[azure_contact_form]` | Email | Contact form (use this; not `azure_email_form`) |
| `[pta-role-card]` / `[role-description]` | PTA | Single role card / description |
| `[pta-user-roles]` | PTA | Roles held by a user |

**Product-based (few or no shortcodes):** Classes, Auction products, Product Fields, and Event Tickets *(WIP)* use WooCommerce product pages and cart/checkout. Newsletter campaigns are sent from admin; the signup and archive shortcodes are the public pieces.

---

## 🔐 SSO Module

### azure_sso_login

Displays a Microsoft sign-in button.

```
[azure_sso_login text="Sign in with Microsoft" redirect="/dashboard" class="my-class"]
```

| Attribute | Default | Description |
|-----------|---------|-------------|
| `text` | "Sign in with Microsoft" | Button text |
| `redirect` | Current page | URL after login |
| `class` | "" | CSS class(es) |

### azure_sso_logout

Displays a logout button.

```
[azure_sso_logout text="Sign out" redirect="/"]
```

| Attribute | Default | Description |
|-----------|---------|-------------|
| `text` | "Sign out" | Button text |
| `redirect` | Home page | URL after logout |

### azure_user_info

Displays information about logged-in user.

```
[azure_user_info field="display_name"]
[azure_user_info] <!-- All fields -->
```

| Attribute | Default | Description |
|-----------|---------|-------------|
| `field` | (all) | Specific field to show |
| `format` | "text" | Output format |

**Available fields:** `display_name`, `first_name`, `last_name`, `email`, `department`, `user_login`, `roles`

---

## 📅 Calendar Embed Module

### azure_calendar

Displays a full calendar.

```
[azure_calendar 
    email="calendar@org.net" 
    id="AAMkADQ2..." 
    view="month" 
    height="600px"
]
```

| Attribute | Default | Required | Description |
|-----------|---------|----------|-------------|
| `email` | - | ✅ | Shared mailbox email |
| `id` | - | ✅ | Calendar ID |
| `view` | "month" | | month, week, day, list |
| `height` | "600px" | | Calendar height |
| `width` | "100%" | | Calendar width |
| `timezone` | Settings | | Timezone |
| `max_events` | 100 | | Max events |
| `show_weekends` | "true" | | Show weekends |

### azure_calendar_events

Displays an event list.

```
[azure_calendar_events 
    email="calendar@org.net" 
    id="AAMkADQ2..." 
    limit="10"
]
```

| Attribute | Default | Required | Description |
|-----------|---------|----------|-------------|
| `email` | - | ✅ | Shared mailbox email |
| `id` | - | ✅ | Calendar ID |
| `limit` | 10 | | Number of events |
| `format` | "list" | | list, grid, compact |
| `upcoming_only` | "true" | | Future events only |
| `show_dates` | "true" | | Display dates |
| `show_times` | "true" | | Display times |
| `show_location` | "true" | | Display locations |
| `days_ahead` | 30 | | Days to look ahead |
| `include_signups` | "false" | | Show volunteer spots filled next to each event (red none, amber some, green full) |

---

## 🗓️ Upcoming Events Module

### up-next

Displays upcoming native `pta_event` posts.

```
[up-next 
    columns="2"
    current-week="true" 
    next-week="true"
    exclude-categories="Private"
]
```

| Attribute | Default | Description |
|-----------|---------|-------------|
| `current-week` | "true" | Show this week |
| `next-week` | "true" | Show next week |
| `columns` | "1" | Layout columns (1-3) |
| `exclude-categories` | "" | Categories to hide |
| `exclude-calendars` | "" | Calendar display name, PTA category, or mapping id |
| `week-start` | "sunday" | sunday or monday |
| `show-time` | "true" | Show event times |
| `link-titles` | "true" | Clickable titles |
| `show-empty` | "true" | Show empty weeks |
| `show-join-meeting` | "true" | Teams / join links when present |
| `show-location` | "false" | Top right: join link when online, otherwise the location |
| `include-volunteer-spaces` | "false" | Spots filled / needed when a volunteer sheet is attached |
| `show-coming-up` | "true" | Extra “Coming up” window after next week |
| `coming-up-days` | "30" | Days in that window |
| `coming-up-title` | "Coming up" | Heading for that window |
| `theme` | Admin default | Named theme from **Calendar → Upcoming** |
| `empty-message` | "No upcoming events." | Empty message |
| `this-week-title` | "This Week" | Current week heading |
| `next-week-title` | "Next Week" | Next week heading |

### nl-now-next

Compact this-week / next-week list for newsletter HTML (few events, optional links).

```
[nl-now-next limit="6" enable_links="false"]
```

| Attribute | Default | Description |
|-----------|---------|-------------|
| `week-start` | "sunday" | sunday or monday |
| `exclude-categories` | "" | Categories to hide |
| `exclude-calendars` | "" | Calendar display name, PTA category, or mapping id |
| `limit` | 6 | Max events per week (1–8) |
| `enable_links` | "false" | Link titles to the event |
| `send-date` | "" | Show the weeks as of this date, e.g. `10/4/26` or `2026-10-04`. Use it so a Saturday test matches the Sunday send. Ignored once the real date reaches it, so it is safe to leave in. Also a **Send date** setting on the Now and Next block. |

### ptsa-meetings

Lists events in the board-meetings category/taxonomy, with agenda packets when attached.

```
[ptsa-meetings upcoming="true" limit="6"]
```

| Attribute | Default | Description |
|-----------|---------|-------------|
| `upcoming` | "false" | Future meetings only |
| `limit` | "-1" | Max rows (`-1` = all) |
| `order` | "ASC" | ASC or DESC |
| `show_attachments` | "true" | Agenda / packet links |
| `show_location` | "true" | Venue |
| `show_join` | "true" | Join-meeting URL |
| `show_time` | "true" | Start time |
| `empty` | "" | Message when none match |

---

## 🛒 Classes Module

### class_schedule

Displays class schedule.

```
[class_schedule product_id="123" format="list"]
```

| Attribute | Default | Description |
|-----------|---------|-------------|
| `product_id` | - | Class product ID |
| `format` | "list" | list, table, calendar |

### class_pricing

Displays class pricing.

```
[class_pricing product_id="123"]
```

| Attribute | Default | Description |
|-----------|---------|-------------|
| `product_id` | - | Class product ID |

---

## 📧 Email Module

### azure_contact_form

Displays a contact form. The recipient is bound into the form nonce so a visitor cannot rewrite the To address.

```
[azure_contact_form to="info@org.net" subject="Website Inquiry"]
```

| Attribute | Default | Description |
|-----------|---------|-------------|
| `to` | Admin email | Recipient |
| `subject` | "Contact Form Submission" | Subject line |
| `success_message` | Thank-you text | Success message |
| `error_message` | Error text | Failure message |
| `show_name` / `show_email` / `show_phone` / `show_subject` | name & email on | Field toggles |
| `required_fields` | `name,email,message` | Comma-separated |
| `button_text` | "Send Message" | Submit label |

`[azure_email_status]` and `[azure_email_queue]` are admin-oriented status/queue snippets, not typical page content.

---

## Forms Module

### pta_form

Shows a form built under **Communications → Forms**. See [Forms](Forms-Module).

```
[pta_form id="3"]
[pta_form slug="register-parent"]
[pta_form id="3" theme="compact"]
```

| Attribute | Default | Description |
|-----------|---------|-------------|
| `id` | - | Form ID (use `id` or `slug`) |
| `slug` | - | Form slug from the form's Settings tab |
| `theme` | The form's theme | A form theme slug from Forms → Themes |

Draft forms render only for editors. A closed form shows its closed message, or nothing. Old `[forminator_form id="…"]` shortcodes show the form whose *Replaces old form* matches that ID.

---

## 👥 PTA Module

### pta-roles-directory

Displays roles directory.

```
[pta-roles-directory department="all" columns="3"]
```

| Attribute | Default | Description |
|-----------|---------|-------------|
| `department` | "all" | Filter by department |
| `columns` | "3" | Layout columns |
| `show_empty` | "true" | Show unfilled roles |

### pta-department-roles

Shows roles in a department.

```
[pta-department-roles department="communications" show_vp="true"]
```

| Attribute | Default | Description |
|-----------|---------|-------------|
| `department` | - | Department slug |
| `show_vp` | "true" | Show VP info |

### pta-org-chart

Displays organization chart.

```
[pta-org-chart department="all" interactive="true"]
```

| Attribute | Default | Description |
|-----------|---------|-------------|
| `department` | "all" | Filter by department |
| `interactive` | "true" | Clickable nodes |

### pta-open-positions

Lists unfilled positions.

```
[pta-open-positions limit="10" show_department="true"]
```

| Attribute | Default | Description |
|-----------|---------|-------------|
| `limit` | "10" | Max positions |
| `department` | "all" | Filter by department |
| `show_department` | "true" | Show department name |

### pta-department-vp

Shows department VP.

```
[pta-department-vp department="fundraising"]
```

| Attribute | Default | Description |
|-----------|---------|-------------|
| `department` | - | Department slug |

---

## 🎨 Styling

### Common CSS Classes

All shortcodes output with namespaced classes:

```css
/* SSO */
.azure-sso-login-button { }
.azure-sso-logout-button { }
.azure-user-info { }

/* Calendar */
.azure-calendar-container { }
.azure-calendar-event { }
.azure-events-list { }

/* Upcoming */
.upcoming-events { }
.upcoming-week { }
.upcoming-event { }

/* Classes */
.class-schedule { }
.class-pricing { }

/* PTA */
.pta-directory { }
.pta-org-chart { }
```

### Custom Styling Example

```css
/* Custom button styling */
.azure-sso-login-button {
    background: #0078d4;
    color: white;
    padding: 12px 24px;
    border-radius: 4px;
}

/* Custom calendar styling */
.azure-calendar-container {
    border: 2px solid #ddd;
    border-radius: 8px;
}
```

---

## Donations Module

See [Donations](Donations-Module) for campaigns, checkout round-up, gift products, and giving-level admin settings.

### `[pta-donate]`

Standalone donation form (quick amounts, optional custom, optional gift-product buttons).

```
[pta-donate]
[pta-donate campaign_id="1" amounts="5,10,25,50" button_text="Support Us"]
[pta-donate show_custom="no" amounts="5,10,20"]
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `campaign_id` | Default campaign | Specific campaign ID |
| `amounts` | Site Quick Amounts | Comma-separated dollar amounts |
| `show_custom` | `yes` | Custom amount input (`yes`/`no`) |
| `button_text` | `Donate Now` | Submit button text |

Checkout round-up is configured under **Selling → Donations** and has no shortcode.

### `[giving-levels]`

Suggested giving levels (usually three mapped WooCommerce variations) plus the campaign thermometer when **Display progress bar** is on. Hidden entirely when Donation Items is disabled. Copy, colors, and mappings come from admin — the shortcode has no attributes. `[WAG]` and `[wag]` are older names for the same block.

```
[giving-levels]
```

### `[Donation-progress]` / `[donation-progress]`

Standalone thermometer for a campaign. Use when the bar should live on a different page than `[giving-levels]`.

```
[Donation-progress campaign="giving-levels"]
[donation-progress campaign="3"]
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `campaign` | `giving-levels` | Campaign name, or numeric ID. `giving-levels` (or the older `WAG`) follows the Donation Items campaign dropdown. |

### `[class-competition]`

Class race. Lanes are classes. Scores come from donation order lines and Child Info.

```
[class-competition]
[class-competition id="12" enable_link="https://example.org/giving/"]
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `id` | first competition | Competition id |
| `enable_link` | "" | http(s) URL wrapping the board |

### `[donations-list]`

Public table of recent gifts: date, role (Parent / Staff / Guest), product or amount. Never includes names or emails.

```
[donations-list limit="25"]
```

---

## 🙋 Volunteer Sign Up Module

### `[volunteer_signup]` - Event Sign-Up Sheet

Displays a volunteer sign-up sheet on the frontend.

```
[volunteer_signup id="1"]
```

| Parameter | Default | Required | Description |
|-----------|---------|----------|-------------|
| `id` | - | Yes | Sign-up sheet ID (from admin table) |

**Frontend display:**
- Sheet title, description, event date and location
- Activity cards with available/filled spots
- Logged-in users check activities and click Save to sign up
- Withdraw button for activities already signed up for
- Login/register prompt for guests

---

## Membership

### `[parent-directory]` / `[Parent-directory]`

Paid-family directory. Guests see a login shell; only members/staff can view rows.

```
[parent-directory]
[parent-directory show_email="true" show_cell="false"]
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `show_email` | `false` | Include email column |
| `show_cell` | `false` | Include cell column |

---

## Newsletter

### `[pta_newsletter_signup]`

Public subscribe form (REST). Optional terms checkbox.

```
[pta_newsletter_signup heading="Get the newsletter" compact="no"]
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `heading` | Subscribe to the Newsletter | Form heading |
| `button_text` | Subscribe | Submit label |
| `show_terms` | `yes` | Terms / privacy checkbox |
| `terms_url` | "" | Terms page |
| `privacy_url` | Site privacy policy | Privacy page |
| `redirect_after` | "" | URL after success |
| `compact` | `no` | Tighter layout |

### `[newsletter-archive]` / `[newsletter_archive]`

Lists child pages of the Newsletters parent (published campaigns).

```
[newsletter-archive order="DESC" limit="12"]
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `parent` | Auto-detect | Parent page ID or slug |
| `order` | `DESC` | `ASC` or `DESC` |
| `limit` | `0` (all) | Max items |
| `empty` | No newsletters… | Empty message |

---

## Auction

### `[auction-display]`

Grid of active auction products. Visitors see a coming-soon message until **Selling → Auction** turns display live (admins always see the grid).

```
[auction-display]
```

No attributes — layout (columns, etc.) is set on the Auction admin tab.

---

## User Management

### `[pta_user_dropdown]`

Compact header account menu.

```
[pta_user_dropdown]
```

### `[user-account-dropdown]` / `[user-account-menu]`

Same family of header UI. Cached pages hydrate the signed-in menu via AJAX so a guest cache never shows someone else’s name. Configure the menu under **PTA Tools → User Management → Account Menu**.

---

## Related

- **[Admin screens](Admin-Screens)** — where each shortcode is configured
- **[SSO Module](SSO-Module)**
- **[Calendar Embed Module](Calendar-Embed-Module)**
- **[Upcoming Events Module](Upcoming-Events-Module)**
- **[Classes Module](Classes-Module)**
- **[PTA Roles Module](PTA-Roles-Module)**
- **[Donations Module](Donations-Module)**
- **[Membership Module](Membership-Module)**
- **[Newsletter](Newsletter-Module)**
- **[User Management](User-Management-Module)**
- **[Volunteer Sign Up Module](Volunteer-Signup-Module)**


