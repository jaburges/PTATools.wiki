# Admin screens

Every PTA Tools screen lives under **WP Admin → PTA Tools**. Capability-aware users see only the items they can use. This page is the map; each module page explains the settings.

---

## Menu

The menu is grouped under headings. Only the group you are in is expanded; click a heading to open another.

| Group | Menu item | Who sees it | What it is |
|-------|-----------|-------------|------------|
| — | **Dashboard** | Administrators | Module toggles, setup status, dashboard widgets |
| Roles & Access | **PTA Roles** | PTA Tools cap | Departments, roles, assignments, org chart |
| | **SSO** | Administrators | Entra ID login, claims mapping, user sync |
| | **Membership** | Finance / shop manager / admin | Paid members this year, CSV and GiveBacks export |
| | **User Management** | Administrators | Family hierarchy, role editor, header account menu |
| Scheduling & Events | **Calendar** | PTA Tools cap | Embed, Outlook → `pta_event` sync, `[up-next]` |
| | **Volunteer Sign up** | PTA Tools cap | Sign-up sheets linked to `pta_event` posts |
| | **Tickets** | PTA Tools cap | Seating / QR / Wallet *(WIP)* |
| Communications | **Newsletter** | PTA Tools cap | Campaigns, editor, lists, templates, stats, queue |
| | **Emails** | PTA Tools cap | Logs, sending routes, credentials, editable messages |
| | **Forms** | PTA Tools cap | Form builder, entries, themes, registration. See [Forms](Forms-Module) |
| | **Notifications** | PTA Tools cap | Scheduled home-screen push notifications |
| Selling | **Auction**, **Classes**, **Product Fields**, **Donations**, **Reports** | `manage_woocommerce` | WooCommerce shop tools |
| Backup | **Scheduled Backup** | PTA Tools cap | Azure Blob backups, schedule, restore wizard |
| | **OneDrive Media** | PTA Tools cap | OneDrive/SharePoint media (partial) |
| System | **Critical**, **Logs**, **Schedules**, **Class Count**, **Admin Menu**, **Config**, **Rules**, **Mobile App** | Administrators | See [System](#system) |

Hidden / deep links:

| Screen | How you get there |
|--------|-------------------|
| **O365 Groups** | PTA Roles → Groups |
| **Role Editor** | PTA Roles or User Management → Role Editor |
| **Check-in scanner** | Tickets → Check-in (capability `scan_tickets`) |
| **Rule email editor** | System → Rules → edit a rule’s email |

Older links to Calendar → Config, Calendar → Volunteer, Selling → Rules and Home Screen redirect to the new screens.

---

## Dashboard

**PTA Tools → Dashboard**

1. Finish or re-run the **Setup Wizard** (organization, modules, Azure).
2. Toggle modules on the cards (SSO, Backup, Calendar, Email, Newsletter, Forms, PTA Roles, Selling pieces, OneDrive, Tickets, Home Screen).
3. Use **System → Logs → Danger Zone** only if you need to reset the wizard.

Widgets on **WP Admin → Dashboard** (when the matching module is on): PTA Tools overview, SSO stats, PTA Roles, Newsletter, Event Tickets, Auction, Backup, Parents counts.

---

## SSO

**PTA Tools → SSO**

1. Enter Tenant ID, Client ID, and Client Secret (or inherit common credentials).
2. Map Entra claims to WordPress users and roles.
3. Set the allowed email domain and exclusion list.
4. Test **Sign in with Microsoft** on the front end (`[azure_sso_login]`).

The iOS board app sends an Entra **id_token**. The plugin accepts that token’s audience as well as the website SSO client. See [SSO Module](SSO-Module).

---

## Backup

**PTA Tools → Backup → Scheduled Backup**

1. Connect Azure Blob Storage.
2. Choose what to include (database, uploads, plugins, themes).
3. Run a manual backup or set the schedule.
4. Restore from a listed backup via the restore wizard (progress bar on the same screen).

---

## Calendar

**PTA Tools → Scheduling & Events → Calendar**

| Tab | Use it to |
|-----|-----------|
| **Embed** | Shortcodes and mailbox/calendar IDs for `[azure_calendar]`. |
| **Sync** | Map Outlook calendars to `pta_event` categories; run or schedule sync. TEC is not required. |
| **Upcoming** | Preview and style `[up-next]` / `[nl-now-next]`. |

Microsoft 365 sign-in and app credentials are under **System → Config** (OAuth success lands there). Day-to-day: Config once, then Embed + Sync.

## Volunteer Sign up

**PTA Tools → Scheduling & Events → Volunteer Sign up**

Create sign-up sheets linked to a `pta_event` and copy `[volunteer_signup id="…"]`. A recurring Outlook series shows as one collapsed row; Edit and Delete on that row apply to every date, and **Reconnect** re-links a series that lost its Outlook dates. See [Volunteer Sign Up](Volunteer-Signup-Module).

---

## Emails

**PTA Tools → Emails**

| Tab | Use it to |
|-----|-----------|
| **Email Logs** | Search sent mail, status, errors. |
| **Sending** | Per-service routing table (which WordPress mail goes through Graph, ACS, Mailgun, etc.). |
| **Settings** | Module toggle, From name/address, credentials, queue display. |
| **Messages** | Edit the plugin's own emails (volunteer, account, backup, forms). WooCommerce order mail stays in its own editors. |

---

## Forms

**PTA Tools → Communications → Forms**

Build forms, read entries, export CSV, and set up parent self-registration. See [Forms](Forms-Module).

---

## Newsletter

**PTA Tools → Newsletter**

Typical campaign:

1. **Lists** — WordPress roles and/or custom subscribers.
2. **Templates** — save a layout (header images, colors, blocks).
3. **Campaigns** — New campaign → visual editor → test send → schedule or send.
4. **Queue** — watch delivery.
5. **Statistics** — opens, clicks, bounces.

Front end: `[pta_newsletter_signup]` for subscribe; `[newsletter-archive]` for a public archive of sent campaigns. Archive pages strip leftover email chrome so they read as web pages.

---

## PTA Roles

**PTA Tools → PTA Roles**

1. Enable the module.
2. Add **departments**, then **roles** (title, max occupants, description).
3. Assign WordPress users; vacancies show on `[pta-open-positions]` and the org chart.
4. Optional: sync role holders into Microsoft 365 groups (**O365 Groups**).

---

## Membership

**PTA Tools → Membership** (Finance role, shop manager, or administrator)

- See paid family / individual counts for the current year. **Students** is the class-size total from System → Class Count.
- Export CSV, or **GiveBacks Export** for the GiveBacks import format (one row per member).
- Front end directory: `[parent-directory]`.

iOS Home widget and Memberships screen use `GET /wp-json/ptsa/v1/memberships/summary` and `/memberships/members`.

---

## User Management

**PTA Tools → User Management**

| Tab | Use it to |
|-----|-----------|
| **Family Hierarchy** | Parent 1 ↔ Parent 2 ↔ children (connected family). |
| **Role Editor** | Capability matrix; Subscriber → Parent migration. |
| **Account Menu** | `[pta_user_dropdown]` / `[user-account-dropdown]` for the site header. Cached pages hydrate the signed-in menu via AJAX. |

---

## Selling

**PTA Tools → Selling** — WooCommerce shop tools, one menu item each.

| Tab | Use it to |
|-----|-----------|
| **Auction** | Auction products, bids, Buy It Now, winner emails. |
| **Classes** | Class products, sessions as `pta_event`, commit-to-buy. |
| **Product Fields** | Checkout fields and children profiles by product category. |
| **Donations** | Campaigns, checkout round-up, `[pta-donate]`, `[giving-levels]` and thermometer. |
| **Reports** | Saved order report layouts; export CSV. |

---

## Event Tickets *(WIP)*

**PTA Tools → Scheduling & Events → Tickets**

Venue seating, QR tickets, Apple Wallet, check-in scanner. Code exists; treat as not production-ready.

---

## OneDrive Media *(partial)*

**PTA Tools → OneDrive Media**

Connect a drive, browse, repair missing media. Sync/repair is not fully proven end-to-end.

---

## System

**PTA Tools → System**

| Tab | Use it to |
|-----|-----------|
| **Critical** | Hardening / incident notices. |
| **Logs** | Plugin log stream; Danger Zone (wizard reset). |
| **Schedules** | Cron jobs (calendar sync, newsletter queue, backups). |
| **Class Count** | Teachers, grades and class sizes, used by the Students count, class competitions and form Grade/Teacher fields. |
| **Admin Menu** | Hide or rename PTA Tools submenu items per role. |
| **Config** | Microsoft 365 sign-in, Azure app credentials, default sync schedule. |
| **Rules** | When an order contains product X, or a form is submitted → send this email. |
| **Mobile App** | Add-to-home-screen popup settings. See [Home Screen](Home-Screen-Module). |

---

## Related

- [Home](Home)
- [Shortcode Reference](Shortcode-Reference)
- [Donations Module](Donations-Module)
- [Forms Module](Forms-Module)
- [Membership Module](Membership-Module)
