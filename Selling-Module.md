# Selling

WooCommerce shop tools live under **PTA Tools → Selling**. You need the `manage_woocommerce` capability (Shop Manager or Administrator).

Enable Auction, Classes, Product Fields, and Donations from **PTA Tools → Dashboard** (Selling card). Reports and Rules are always on the Selling page once WooCommerce is active.

---

## Tabs

| Tab | What you do there |
|-----|-------------------|
| **Auction** | Auction products, bids, Buy It Now, winner emails. See [Auction](Auction-Module). |
| **Classes** | Class products and `pta_event` sessions. See [Classes](Classes-Module). |
| **Product Fields** | Checkout fields and children profiles by category. See [Product Fields](Product-Fields-Module). |
| **Donations** | Campaigns, checkout round-up, gift products, **Donation Items** (giving levels). See [Donations](Donations-Module). |
| **Reports** | Build, save, and export order CSVs (includes Product Fields). |

Old bookmarks for Parent Tools / children import / field consolidate now redirect to **PTA Tools → User Management**.

---

## Reports

**PTA Tools → Selling → Reports**

1. Open **New Report**.
2. Name the report.
3. Choose granularity (order vs line item).
4. Pick columns (order data, customer, product, and checkout Product Fields).
5. Filter by date range and order status.
6. **Export** CSV, or **Save** so you can re-run it later.

**Saved Reports** lists every layout: edit, export, duplicate, or delete. Last-exported time and row count are shown so you know whether a board spreadsheet is current.

Typical uses: class rosters, auction pickup lists, donation line items, membership orders.

---

## Rules

**PTA Tools → System → Rules**

Automations for “someone just bought this product.” Example: a celebration book purchase emails the librarian.

1. **Name** the rule (for you, not the customer).
2. **Trigger** — product ordered (the default), or **Form submitted** for a [form](Forms-Module), optionally only when a field equals a value.
3. **Product** — which WooCommerce product fires it.
4. **To** — one or more staff addresses.
5. Save, then open **Edit email** to design the message (subject + HTML body) on the hidden Rule email screen.
6. Leave the rule **enabled**. Disable it from the list when the sale is over.

The email uses the site’s sending stack (**PTA Tools → Emails**). Check **Emails → Logs** if a rule fires but mail does not arrive.

---

## Front end

Shop pages are normal WooCommerce products. Extra shortcodes:

| Shortcode | Module |
|-----------|--------|
| `[auction-display]` | Grid of live auction items (coming-soon message until you flip “display live”) |
| `[class_schedule]` / `[class_pricing]` | Class details |
| `[pta-donate]` / `[giving-levels]` / `[Donation-progress]` / `[donations-list]` | Donations |

---

## Related

- [Admin screens](Admin-Screens)
- [Auction Module](Auction-Module)
- [Classes Module](Classes-Module)
- [Product Fields Module](Product-Fields-Module)
- [Donations Module](Donations-Module)
