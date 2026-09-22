# Admin screens

Every PTA Tools screen lives under **WP Admin → PTA Tools**. Capability-aware users see only the items they can use. This page is the map; each module page explains the settings.

---

## Menu

| Menu item | Who sees it | What it is |
|-----------|-------------|------------|
| **Dashboard** | Administrators | Module toggles, setup status, dashboard widgets |
| **SSO** | Administrators | Entra ID login, claims mapping, user sync |
| **Backup** | Administrators | Azure Blob backups, schedule, restore wizard |
| **Calendar** | PTA Tools cap | Config, embed, Outlook → `pta_event` sync, `[up-next]`, volunteer sheets |
| **Emails** | PTA Tools cap | Logs, sending routes, Graph/ACS credentials |
| **Newsletter** | PTA Tools cap | Campaigns, editor, lists, templates, stats, queue |
| **PTA Roles** | PTA Tools cap | Departments, roles, assignments, org chart |
| **Membership** | Finance / shop manager / admin | Paid members this year, CSV export |
| **User Management** | Administrators | Family hierarchy, role editor, header account menu |
| **OneDrive Media** | PTA Tools cap | OneDrive/SharePoint media (partial) |
| **Event Tickets** | PTA Tools cap | Seating / QR / Wallet *(WIP)* |
| **Selling** | `manage_woocommerce` | Auction, Classes, Product Fields, Donations, Reports, Rules |
| **System** | Administrators | Logs, schedules, critical notices, admin menu customizer |

Hidden / deep links:

| Screen | How you get there |
|--------|-------------------|
| **O365 Groups** | PTA Roles → Groups |
| **Forminator** | PTA Roles → Forminator |
| **Role Editor** | PTA Roles or User Management → Role Editor |
| **Check-in scanner** | Event Tickets → Check-in (capability `scan_tickets`) |
| **Rule email editor** | Selling → Rules → edit a rule’s email |

---

## Dashboard

**PTA Tools → Dashboard**

1. Finish or re-run the **Setup Wizard** (organization, modules, Azure).
2. Toggle modules on the cards (SSO, Backup, Calendar, Email, Newsletter, PTA Roles, Selling pieces, OneDrive, Tickets).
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

**PTA Tools → Backup**

1. Connect Azure Blob Storage.
2. Choose what to include (database, uploads, plugins, themes).
3. Run a manual backup or set the schedule.
4. Restore from a listed backup via the restore wizard (progress bar on the same screen).

---

## Calendar

**PTA Tools → Calendar** — five tabs.

| Tab | Use it to |
|-----|-----------|
| **Config** | Sign in to Microsoft 365, Azure app credentials, default sync schedule. Lands here after OAuth success. |
| **Embed** | Shortcodes and mailbox/calendar IDs for `[azure_calendar]`. |
| **Sync** | Map Outlook calendars to `pta_event` categories; run or schedule sync. TEC is not required. |
| **Upcoming** | Preview and style `[up-next]` / `[nl-now-next]`. |
| **Volunteer** | Create sign-up sheets linked to a `pta_event`; copy `[volunteer_signup id="…"]`. |

Day-to-day: Config once, then Embed + Sync. Volunteer sheets belong with the event, not Selling.

---

## Emails

**PTA Tools → Emails**

| Tab | Use it to |
|-----|-----------|
| **Email Logs** | Search sent mail, status, errors. |
| **Sending** | Per-service routing table (which WordPress mail goes through Graph, ACS, Mailgun, etc.). |
| **Settings** | Module toggle, From name/address, credentials, queue display. |
| **Messages** | Edit the plugin's own emails (volunteer, account, backup). WooCommerce order mail stays in its own editors. |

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
5. Optional: Forminator signup forms that write into a role.

---

## Membership

**PTA Tools → Membership** (Finance role, shop manager, or administrator)

- See paid family / individual counts for the current year. **Students** is the class-size total from System → Classes.
- Export CSV.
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

**PTA Tools → Selling** — WooCommerce shop tools.

| Tab | Use it to |
|-----|-----------|
| **Auction** | Auction products, bids, Buy It Now, winner emails. |
| **Classes** | Class products, sessions as `pta_event`, commit-to-buy. |
| **Product Fields** | Checkout fields and children profiles by product category. |
| **Donations** | Campaigns, checkout round-up, `[pta-donate]`, **WAG** giving levels and thermometer. |
| **Reports** | Saved order report layouts; export CSV. |
| **Rules** | If product X is ordered → send this email (rule email editor). |

---

## Event Tickets *(WIP)*

**PTA Tools → Event Tickets**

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
| **Logs** | Plugin log stream; Danger Zone (wizard reset). |
| **Schedules** | Cron jobs (calendar sync, newsletter queue, backups). |
| **Classes** | Class sizes used by the membership Students count and class competitions. |
| **Critical** | Hardening / incident notices. |
| **Menu** | Hide or rename PTA Tools submenu items per role. |

---

## Related

- [Home](Home)
- [Shortcode Reference](Shortcode-Reference)
- [Donations Module](Donations-Module)
- [Membership Module](Membership-Module)
