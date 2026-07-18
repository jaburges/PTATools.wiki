# PTA Tools - Documentation

Welcome to the PTA Tools plugin documentation. This guide covers Microsoft 365 and WooCommerce integration for PTAs, nonprofits, and schools. (Also known as **Microsoft WP**.)

## Module status (as of v3.141)

| Module | Status | Notes |
|--------|--------|-------|
| SSO | Stable | Azure AD login, sync, exclusion list |
| Backup | Stable | Azure Blob backups + restore |
| Calendar Embed | Stable | Outlook calendar shortcodes |
| Calendar Sync | Stable | Outlook → native `pta_event` CPT (TEC retired) |
| Upcoming Events | Stable | `[up-next]` reads `pta_event` |
| Email | Stable | Microsoft Graph / ACS routing |
| Newsletter | Stable | Editor, campaigns, tracking |
| PTA Roles | Stable | Org chart, O365 groups, Forminator |
| Classes | Stable | WooCommerce class products → `pta_event` sessions |
| Auction | Stable | Bidding, Buy It Now, winner checkout |
| Product Fields | Stable | Checkout fields + children profiles |
| Donations | Stable | Round-up, campaigns, `[pta-donate]` |
| Volunteer Sign Up | Stable | Sheets linked to `pta_event` |
| **Event Tickets** | **WIP** | Seating / QR / Wallet / check-in code exists; not production-ready |
| **OneDrive Media** | **Partial** | Implemented; sync/repair **not fully tested** end-to-end |
| **TEC Migrator** | Tooling | One-shot ops script to leave The Events Calendar — see [TEC Migrator](TEC-Migrator) |

---

## Table of Contents

### Getting Started
- **[Prerequisites](Prerequisites)** — What you need before installing
- **[Quick Start](Quick-Start)** — Get up and running
- **[Installation](Installation)** — Detailed installation guide
- **[Azure App Registration](Azure-App-Registration)** — Setting up your Azure app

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
- **[Classes (WooCommerce)](Classes-Module)**
- **[Event Tickets](Event-Tickets-Module)** *(WIP)*
- **[Auction](Auction-Module)**
- **[Product Fields](Product-Fields-Module)**
- **[Donations](Donations-Module)**
- **[Volunteer Sign Up](Volunteer-Signup-Module)**
- **[OneDrive Media](OneDrive-Module)** *(not fully tested)*

### Advanced Topics
- **[Advanced Configuration](Advanced-Configuration)**
- **[Shortcode Reference](Shortcode-Reference)**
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
| **Graph API Email** | Send mail through Microsoft |
| **Newsletter** | Visual editor, campaigns, analytics |
| **Role Management** | Volunteers, departments, O365 group sync |
| **Class Products** | Sell classes with automatic `pta_event` sessions |
| **Event Tickets** | *(WIP)* Seating, QR, Apple Wallet, check-in |
| **Auction** | Bidding, max bid, Buy It Now, winner checkout |
| **Product Fields** | Custom checkout fields with children profiles |
| **Donations** | Round-up, campaign goals, `[pta-donate]` |
| **Volunteer Sign Up** | Sign-up sheets linked to `pta_event` |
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

Reset from **System → Logs → Danger Zone** if you need to re-run it.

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

- **[GitHub Repository](https://github.com/jaburges/PTATools)** — Source code and issues
- **[Quick Start Guide](Quick-Start)**
- **[Troubleshooting](Troubleshooting)**

---

## Plugin Version

**Current Version:** 3.141.12  
**Requires WordPress:** 5.0+  
**Requires PHP:** 7.4+  
**Requires WooCommerce:** Classes, Auction, Product Fields, Donations (and Event Tickets when enabled)  
**Does not require:** The Events Calendar  
**License:** GPL v2 or later

---

*Need help? Check [Troubleshooting](Troubleshooting) or [open an issue](https://github.com/jaburges/PTATools/issues).*
