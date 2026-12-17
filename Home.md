# PTA Tools - Documentation

Welcome to the PTA Tools plugin documentation. This guide covers Microsoft 365 and WooCommerce integration for PTAs, nonprofits, and schools. (Also known as **Microsoft WP**.)

The public GitHub repo is **the WordPress plugin only**. Plugin PHP tests stay in the repo. Site salvage, summer-placeholder assets, and the board **iOS app** are not published here. The iOS app lives in the private repo [jaburges/PTA-Tools-iOSApp](https://github.com/jaburges/PTA-Tools-iOSApp).

**How to use the admin UI:** start at [Admin screens](Admin-Screens) — every PTA Tools menu item and tab, in order.

**Using an AI assistant?** [Connect your bot](Guide-Connect-An-AI-Assistant) · [Check permissions](AI-Connectors-Module) · [Browse all 70 MCP tools and arguments](MCP-Tool-Reference)

## Module status (as of v3.147.214)

**Download the latest release: [pta-tools.zip](https://github.com/jaburges/PTATools/releases/latest/download/pta-tools.zip)** ([release notes](https://github.com/jaburges/PTATools/releases/latest)). Every change is in the [Changelog](Changelog).

| Module | Status | Notes |
|--------|--------|-------|
| SSO | Stable | Entra ID login, claims mapping, exclusion list; also accepts the iOS app id_token audience |
| Backup | Stable | Azure Blob backups + restore |
| Calendar Embed | Stable | Outlook calendar shortcodes |
| Calendar Sync | Stable | Outlook → native `pta_event` CPT (TEC retired) |
| Upcoming Events | Stable | `[up-next]`, `[nl-now-next]`, `[ptsa-meetings]` |
| Email | Stable | Graph / ACS routing — **PTA Tools → Emails** (Logs / Sending / Settings) |
| Newsletter | Stable | Editor, campaigns, `[pta_newsletter_signup]`, `[newsletter-archive]` |
| Forms | Stable | `[pta_form]` builder, entries + CSV, email rules, Turnstile, parent self-registration (replaces Forminator) |
| PTA Roles | Stable | Org chart, O365 groups |
| Membership | Stable | Paid members this year, CSV, GiveBacks export, `[parent-directory]` |
| User Management | Stable | Family hierarchy, role editor, header account menu |
| Classes | Stable | WooCommerce class products → `pta_event` sessions |
| Auction | Stable | Bidding, Buy It Now, winner checkout, `[auction-display]` |
| Product Fields | Stable | Checkout fields + children profiles |
| Donations | Stable | Round-up, campaigns, gift products, `[pta-donate]`, `[giving-levels]` + thermometer, class race |
| Selling Reports | Stable | Saved WooCommerce order report layouts + CSV |
| Rules | Stable | Product ordered or form submitted → designed email (System → Rules) |
| Volunteer Sign Up | Stable | Sheets linked to `pta_event`, including a recurring series per Outlook event |
| Event Tickets | Stable | Seating plans, seat holds, QR + Apple Wallet, door PINs, app scanner, seat Visualizer with right-click check-in and door sales |
| AI Connectors | Stable | Staff connect Claude, ChatGPT, Copilot and other MCP assistants with their own permissions; role grid, audit log |
| **OneDrive Media** | **Partial** | Implemented; sync/repair **not fully tested** end-to-end |
| **TEC Migrator** | Tooling | One-shot ops script to leave The Events Calendar — see [TEC Migrator](TEC-Migrator) |

---

## Table of Contents

### Getting Started
- **[Prerequisites](Prerequisites)** — What you need before installing
- **[Quick Start](Quick-Start)** — Get up and running
- **[Installation](Installation)** — Detailed installation guide
- **[Azure App Registration](Azure-App-Registration)** — Setting up your Azure app
- **[Admin screens](Admin-Screens)** — Every PTA Tools menu and tab
- **[Changelog](Changelog)** — every release, newest first

### Module Guides
- **[SSO Authentication](SSO-Module)**
- **[Backup to Azure](Backup-Module)**
- **[Calendar Embed](Calendar-Embed-Module)**
- **[Calendar Sync](Calendar-Sync-Module)** — Outlook → `pta_event`
- **[TEC Migrator](TEC-Migrator)** — Retire The Events Calendar on existing sites
- **[Upcoming Events](Upcoming-Events-Module)**
- **[Email via Graph API](Email-Module)**
- **[Newsletter](Newsletter-Module)**
- **[PTA Roles](PTA-Roles-Module)**
- **[Membership](Membership-Module)**
- **[User Management](User-Management-Module)**
- **[Forms](Forms-Module)** — form builder, entries, parent registration
- **[Selling](Selling-Module)** — Auction, Classes, Fields, Donations, Reports
- **[Classes (WooCommerce)](Classes-Module)**
- **[Event Tickets](Event-Tickets-Module)** — seating, QR tickets, door check-in, Visualizer
- **[AI Connectors](AI-Connectors-Module)** — connect AI assistants with each person's permissions
- **[Auction](Auction-Module)**
- **[Product Fields](Product-Fields-Module)**
- **[Donations](Donations-Module)** — including giving levels (Donation Items)
- **[Volunteer Sign Up](Volunteer-Signup-Module)**
- **[Home Screen](Home-Screen-Module)** — pin instructions and phone notifications
- **[OneDrive Media](OneDrive-Module)** *(not fully tested)*

### Advanced Topics
- **[Advanced Configuration](Advanced-Configuration)**
- **[Shortcode Reference](Shortcode-Reference)**
- **[MCP tool reference](MCP-Tool-Reference)** — inputs, permissions, confirmation rules and client examples
- **[Troubleshooting](Troubleshooting)**

### Development
- **[Contributing](Contributing)**
- **[Development Setup](Development)**

---

## What This Plugin Does

| Feature | Benefit |
|---------|---------|
| **SSO Login** | Users sign in with Microsoft 365 |
| **Automated Backups** | Azure Blob Storage backups and restore |
| **Calendar Integration** | Embed Outlook calendars; sync into native `pta_event` posts |
| **Graph API Email** | Send mail through Microsoft; per-service routing table |
| **Newsletter** | Visual editor, campaigns, public archive, signup form |
| **Role Management** | Volunteers, departments, O365 group sync |
| **Membership** | Paid member counts, CSV, parent directory |
| **User Management** | Families, capability matrix, cached-safe header menu |
| **Class Products** | Sell classes with automatic `pta_event` sessions |
| **Event Tickets** | Seating, seat holds, QR, Apple Wallet, door check-in and Visualizer |
| **AI Connectors** | Staff use Claude, ChatGPT or Copilot on the site with their own permissions |
| **Auction** | Bidding, max bid, Buy It Now, winner checkout |
| **Product Fields** | Custom checkout fields with children profiles |
| **Donations** | Round-up, gift products, suggested giving levels, campaign thermometer |
| **Forms** | Sign-up and information forms, entries, parent self-registration |
| **Order reports & rules** | Saved CSVs; “product ordered → email staff” |
| **Volunteer Sign Up** | Sign-up sheets linked to `pta_event`, with a list of reminders |
| **Media Integration** | *(partial)* OneDrive/SharePoint media storage |

### Events without The Events Calendar

As of **v3.97**, PTA Tools no longer requires **The Events Calendar**. Events live in the plugin’s own `pta_event` / `pta_venue` / `pta_organizer` post types. Sites that still have TEC installed can use the [TEC Migrator](TEC-Migrator) to rename posts in place and clean up legacy tables/settings.

---

## Setup Wizard

First-time users get a guided setup wizard:

1. Configure your organization
2. Select modules
3. Connect to Azure
4. Configure each enabled module

Day-to-day work is then **PTA Tools →** each module. Walk every screen in [Admin screens](Admin-Screens).

Reset from **System → Logs → Danger Zone** if you need to re-run the wizard.

---

## Free for Nonprofits

### Microsoft 365 Business Basic (Free)
- **300 free licenses** for email, Teams, SharePoint, OneDrive  
- [Apply at Microsoft Nonprofits](https://nonprofit.microsoft.com/en-us/getting-started)

### Azure Credits ($3,500/year)
- **$3,500 annual Azure credits** for cloud services  
- [Azure for Nonprofits](https://www.microsoft.com/en-us/nonprofits/azure)

---

## Quick Links

- **[Latest release](https://github.com/jaburges/PTATools/releases/latest)** — download `pta-tools.zip`; see the [Changelog](Changelog) for every change
- **[GitHub Repository](https://github.com/jaburges/PTATools)** — WordPress plugin source and issues
- **[Admin screens](Admin-Screens)** — how to use each PTA Tools page
- **[Quick Start Guide](Quick-Start)**
- **[Troubleshooting](Troubleshooting)**

---

## Plugin Version

**Current Version:** see the [latest release](https://github.com/jaburges/PTATools/releases/latest) (3.147.214 at the time of writing)  
**Requires WordPress:** 5.0+  
**Requires PHP:** 7.4+  
**Requires WooCommerce:** Classes, Auction, Product Fields, Donations, Membership counts, Selling Reports/Rules (and Event Tickets when enabled)  
**Does not require:** The Events Calendar  
**License:** GPL v2 or later

---

*Need help? Check [Troubleshooting](Troubleshooting) or [open an issue](https://github.com/jaburges/PTATools/issues).*
