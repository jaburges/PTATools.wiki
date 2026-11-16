# AI Connectors Module

Lets PTA staff connect an AI assistant — Claude, ChatGPT, Gemini, Microsoft Copilot, Grok, or any MCP client — to the site. The assistant acts as that person, with exactly their WordPress permissions, and only sees the tools their roles allow. Off until an administrator switches it on.

---

## Switching it on

**Location:** PTA Tools → System → AI Connectors

The tab is always there with an on/off switch. Once on, it shows everyone's connections (with Revoke), the **audit log**, registered apps, the tool list, assistant domains waiting for approval, and **Settings**.

Each person connects their own assistant from **Users → AI Connectors**, which also has a **Download skill file** button (a SKILL.md with the server URL, how to connect each assistant, the rules and every tool).

---

## Connecting

- **Sign in with the site.** Give the assistant the server URL, `https://<your-site>/wp-json/pta-tools/v1/mcp`. It sends the person to the normal sign-in page (Microsoft sign-in included) and a consent screen listing what it will be able to do. Untick **Allow changes** for a read-only connection. Connections stay signed in for 30 days of use.
- **Personal access tokens** for assistants that can't sign in that way: named, expiring within a year, optionally read-only, shown once and stored only as a hash.

Staff means anyone who can edit posts (administrators, editors, Azure AD users, shop managers, finance). Parent, customer, alumni and school staff accounts cannot connect, and a connection stops working as soon as its owner no longer qualifies.

---

## What each role can do

**Settings → What each role can do** is a grid of tool groups against every staff role. Someone with several roles gets everything any of them allows; administrators always get everything; WordPress capabilities still apply on top.

| Role (default) | Gets |
|---|---|
| Azure AD User | Pages and posts (read, edit, publish and unpublish, create drafts) and read-only order reports |
| Shop manager | Order reports (read and edit), products, store setup, orders, coupons |
| Finance | The shop manager set plus Stripe (read only) |
| Editor | Pages and posts, including the trash |
| Author, Contributor | Pages and posts, without the trash |

### Tool groups

- **Pages and posts:** list, read, create (always as a draft), update, publish or unpublish, trash (the assistant must confirm with you first; nothing is ever permanently deleted).
- **Order reports:** list, read, create and update saved Selling → Reports layouts; export one as a one-time CSV link (expires after 15 minutes).
- **Products:** list, read, create (draft), update prices, stock, tax, shipping, categories, images and type; attributes and variations.
- **Store setup:** categories, store-wide attributes and their values, and Product Fields when that module is on.
- **Orders and coupons:** list and read orders; list and create coupons.
- **Stripe (finance and administrators):** balance, payouts with every charge, refund and fee matched to its order, fee summaries and disputes. There are no refund or payout tools.
- **Calendar sync:** list events and run the Outlook sync (administrators).
- **Brand guide:** when **Settings → Brand guide** points at a page, every assistant is told to read it before creating or updating content, through `pta_get_brand_guide`.

---

## Safeguards

- Sign-in codes are only sent to approved assistant domains (Claude and ChatGPT to start with). A new assistant waits under **Apps** for an administrator to approve its domain with one click.
- Every tool call is recorded in the **audit log** (kept 90 days by default), with secrets and long text left out.
- Rate limits, token lifetimes and allowed browser origins are under Settings.

---

## Related

- [Changelog](Changelog)
- [Selling](Selling-Module)
- [Admin screens](Admin-Screens)
