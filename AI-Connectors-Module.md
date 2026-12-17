# AI Connectors Module

AI Connectors lets a staff member work on the site through an assistant with their own WordPress account. It is off by default. Use this page to decide who can connect and what they can do.

[Connect an assistant](Guide-Connect-An-AI-Assistant) · [All 70 MCP tools and arguments](MCP-Tool-Reference)

---

## Switching it on

**Administrator:** PTA Tools → Access & AI → AI Connectors. Older links or messages may call this **System → AI Connectors**.

1. Switch on **AI Connectors** and the modules you want to use. Check **Tools** for the site's inventory. This screen lists definitions, not what an individual connection can use.
2. In **Settings → Who can connect**, choose the minimum WordPress capability: `edit_posts` by default, `manage_woocommerce` or `manage_options`. Event Managers with `pta_manage_calendar_series` can also qualify without `edit_posts`. Eligibility is checked on each request.
3. In **Settings → What each role can do**, save the groups each WordPress role needs. Optionally enable **Brand guide** and select a page so the assistant is instructed to consult it before writing site copy.
4. Have each person connect from **Users → AI Connectors** or **Profile → AI Connectors**. Start read-only. Ask them to call `pta_whoami` and verify the site, account and available tools. Never share an administrator's connection.

**PTA Roles and departments are separate.** Assignments control tasks in wp-admin. They do not edit the connector grid or turn a department into a WordPress role. Hiding a menu link does not revoke a tool. At handover, check direct WordPress roles, capabilities and active connections as well as the person's PTA assignment.

---

## What each role can do

**A saved row replaces the defaults for that role.** Several WordPress roles combine their groups. Administrators receive all groups, including the reserved `admin` group. The connection scope, required capabilities, enabled modules and checks on the specific record still apply. A role with no groups can still use eligible ungrouped tools such as `pta_whoami`.

- **Azure AD User** (`azuread`): `content`, `content_create`, `media`, `reports`, `volunteer`. This includes saved report exports and sign-up counts, not volunteer contact details.
- **Editor** (`editor`): `content`, `content_create`, `content_trash`, `media`, `volunteer`.
- **Author** (`author`): `content`, `content_create`, `media`. **Contributor** (`contributor`): `content`, `content_create`. The grid does not grant publishing rights.
- **Shop Manager** (`shop_manager`): `media`, `reports`, `reports_edit`, `products`, `catalog`, `orders`, `coupons`.
- **Finance** (`finance`): the Shop Manager groups plus `stripe` (read-only).
- **Communications** (`communications`, if present): `newsletter`.
- **Other roles**, including Event Manager: no groups by default. Grant only those needed.

### Common access requests

- **Edit a newsletter:** Enable Newsletter and grant `newsletter` plus `pta_newsletter_edit`. Even reading a draft requires that capability. The plugin grants it once to `administrator` and `communications` when those roles exist. It does not recreate removed grants. A Communications department assignment or `pta_newsletter_draft` alone won't work. Image uploads also need `upload_files`. No tool can send or schedule mail, edit lists or inspect delivery queues.
- **Coordinate volunteers:** `volunteer` gives sheets and fill counts. To see names in a sheet, also grant `volunteer_people` and `access_pta_tools`. Exports require the latter two. `volunteer_create` and `volunteer_edit` are independent and also require `access_pta_tools`. Unlinking and removing slots are restricted to `admin`.
- **Plan a calendar series:** Under **PTA Tools → Settings → Calendar**, set up **Connection & defaults**, then **Sync & mappings**. Grant `calendar_series` for previews and `calendar_series_edit` for changes, including deletion. Both require `pta_manage_calendar_series` or `manage_options`. Enable **Allow MCP control** only on mappings the assistant may change. It starts off, even for administrators. The separate `calendar_sync` group needs `manage_options` and a write-enabled connection to run Outlook sync.
- **Review sales:** `reports` includes CSV exports, even on a read-only connection. Give `reports_edit` only to report designers. Stripe tools require the configured WooCommerce Stripe gateway and `manage_pta_finance`; they cannot issue refunds or initiate payouts.

---

## Safeguards

- **Apps:** Check the assistant and redirect domain before approval. Default HTTPS domains are `claude.ai`, `claude.com`, `chatgpt.com`, `chat.openai.com` and their subdomains. Local desktop callbacks and personal tokens don't need a hosted domain approval. Registration alone grants no access. Browser origins are a separate setting.
- **Connections:** Revoke a lost, shared or unused connection immediately. OAuth access tokens last one hour by default, with refresh for 30 days without use. The default maximum for a personal token is 365 days. Choose a shorter expiry when possible.
- **Audit log:** Review the actor, tool, time and outcome. Arguments are summarized, not a recoverable copy of content. Default retention is 90 days. Read access can expose personal data. Keep exports, order details and volunteer contacts private.
- **Limits:** The default is 60 requests per minute per connection. Newsletter, volunteer and series writes also have separate per-user limits, including calls in batches. Administrators can change limits and lifetimes in **Settings**.

## Troubleshooting

- **Missing tool:** Refresh `tools/list`. Compare `pta_whoami` with **Tools**, the saved role row, the required capabilities and module state. If reads work but edits are missing, check **Allow changes**. Reconnect if the scope needs changing.
- **401:** Reconnect with the intended WordPress account or replace an expired or revoked token. A WordPress application password isn't an MCP bearer token.
- **403:** Check HTTPS, the browser origin if present, role and capability checks, and the target calendar's `mcp_control` setting. If sign-in says “not approved yet,” review **Apps** and retry.
- **405:** A browser address bar sends GET. Configure the client to use Streamable HTTP POST.
- **409 or `confirm_required`:** Reread a stale draft or review the returned calendar impact with the user. Don't automatically retry a change with confirmation.
- **429:** Wait a minute before retrying. For uncertain writes, read the saved state first. A tool error may appear in `result.isError` even when HTTP status is 200.

---

## Related

- [Changelog](Changelog)
- [Selling](Selling-Module)
- [Admin screens](Admin-Screens)
