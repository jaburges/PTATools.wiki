# Donations Module

Accept donations at WooCommerce checkout and on any page via shortcode. Create fundraising campaigns with goals and progress tracking. **Donation Items** maps suggested giving levels to WooCommerce product variations and can show a campaign thermometer.

---

## Overview

The Donations module adds these public pieces:

1. **Checkout Widget** — Round-up and/or quick-pick/custom amounts before Place Order
2. **`[pta-donate]`** — Standalone form; can also offer gift-product buttons (for example donate a membership)
3. **`[giving-levels]`** — Suggested giving levels (mapped variations) plus optional thermometer. The older name `[WAG]` still works.
4. **`[Donation-progress]` / `[donations-list]`** — Standalone bar, or a public gift table with no names
5. **`[class-competition]`** — Class race board scored from donation order lines
6. **Tax receipt** — My Account download for orders that contain a configured donation product

Purchases of mapped Donation Item products (including a Custom / typed amount on that parent product) count toward the giving-levels campaign even if the buyer never used `[giving-levels]`.

All checkout-fee donations are recorded in `azure_donation_records` and linked to campaigns and orders.

---

## Prerequisites

- **WooCommerce** must be installed and active
- At least one **active campaign** must be created

---

## Enable the Module

1. Go to **PTA Tools → Dashboard**
2. Under the **Selling** card, enable **Donations**
3. Open **PTA Tools → Selling → Donations**

---

## Configuration

### Settings

| Setting | Description |
|---------|-------------|
| **Enable Round-Up** | Show "Round up to nearest dollar" toggle at checkout |
| **Enable Custom Amount** | Show quick-pick donation buttons and custom input at checkout |
| **Quick Amounts** | Comma-separated dollar values displayed as buttons (e.g. `1,5,10,25`) |
| **Default Campaign** | Which campaign receives checkout donations |

### Campaigns

Create and manage campaigns from the Donations admin tab:

| Field | Description |
|-------|-------------|
| **Name** | Display name shown at checkout and on shortcode forms |
| **Description** | Brief text shown to donors |
| **Goal Amount** | Optional fundraising target (set to 0 for no goal) |
| **Active** | Only active campaigns accept donations |

Campaign progress (raised amount vs goal) is tracked automatically and displayed as a progress bar.

### Gift products

Optional buttons on `[pta-donate]` that add a real WooCommerce product (for example Individual or Staff membership) and skip Product Fields. Site admin is emailed on every gift-product donation. Uncheck the setting to hide the buttons without deleting the list.

### Donation Items (giving levels)

1. Enable **Show suggested giving levels via `[giving-levels]`**.
2. Optionally enable **Display progress bar** (sits inside the same `[giving-levels]` block).
3. Choose the **Campaign** those purchases count toward.
4. Set heading, section label, footer, background, and foreground colors.
5. Map three rows: amount, display name, suffix, product, variation. Rows left blank use the defaults: $500 Champion, $250 Supporter, $150 Friend, each per student.

The first button renders filled; the others are outline. Turn Donation Items off to hide `[giving-levels]` without deleting mappings. Mapped product sales still increment the campaign.

Use `[Donation-progress campaign="giving-levels"]` only if the thermometer must live on a different page.

A product with the slug `giving-levels` or a SKU starting `GIVING-` gets the giving-level product page, including a typed amount on its Custom variation, even if it is not mapped above. The older `wag-donation` slug and `WAG-` SKU prefix are still recognised.

---

## Checkout Widget

When checkout donation options are enabled, a widget appears before the Place Order button:

### Round-Up

- Toggle rounds the cart total to the nearest dollar
- Example: $47.30 total becomes $48.00, donating $0.70
- Only appears when "Enable Round-Up" is checked in settings

### Quick-Pick Buttons

- Pre-set amounts (configurable, default $1, $5, $10)
- Click to add that amount as a donation
- Only one can be selected at a time

### Custom Amount

- Free-form dollar input
- Debounced to avoid excessive AJAX calls

### Behavior

- Only one donation type is active at a time (round-up OR custom/quick-pick)
- Donation appears as a WooCommerce fee line item on the order
- Selecting a new option clears the previous one
- "Remove donation" link clears all donation selections

---

## Shortcode

### `[pta-donate]`

Place on any page to show a standalone donation form.

```
[pta-donate]
[pta-donate campaign_id="3" amounts="10,25,50,100" button_text="Support Our School"]
[pta-donate show_custom="no" amounts="5,10,20"]
```

### Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `campaign_id` | Default campaign | Specific campaign ID to donate to |
| `amounts` | `5,10,25,50` | Comma-separated quick-pick dollar amounts |
| `show_custom` | `yes` | Show custom amount input (`yes` / `no`) |
| `button_text` | `Donate Now` | Submit button text |

### What the Form Displays

- Campaign name and description
- Progress bar (if campaign has a goal)
- Amount selection buttons (compact single row, equal width)
- Optional custom amount input
- Submit button that adds donation to WooCommerce cart

> **Note:** Amount buttons use explicit colors so they display correctly on all themes, including those that override default button styles.

### `[giving-levels]`

Also available as `[WAG]` / `[wag]`, so existing pages keep working. No attributes. Copy and colors come from the Donation Items settings above. Returns nothing when Donation Items is disabled.

### `[Donation-progress]` / `[donation-progress]`

```
[Donation-progress campaign="giving-levels"]
```

`campaign` defaults to `giving-levels` (the Donation Items campaign; `WAG` is the same thing). You can also pass a numeric campaign ID or name.

### `[donations-list]`

```
[donations-list limit="25"]
```

Date, donor role (Parent / Staff / Guest), product or amount. Never names or emails.

---

## How It Works

1. **Donor selects** round-up, quick amount, or enters custom value
2. **AJAX call** stores the selection in the WooCommerce session
3. **Cart fee** is calculated during `woocommerce_cart_calculate_fees`
4. **Order completion** triggers recording in `azure_donation_records`
5. **Campaign updated** — `raised_amount` incremented automatically
6. **Session cleared** after recording

---

## Donation Records

All donations are tracked in the admin panel under **PTA Tools > Selling > Donations**:

- Total donation count and sum
- Individual records with date, campaign, type (roundup/custom), amount, and linked WooCommerce order
- Filter by campaign

---

## Database Tables

| Table | Purpose |
|-------|---------|
| `wp_azure_donation_campaigns` | Campaign definitions: name, description, goal, raised amount, active status |
| `wp_azure_donation_records` | Individual records: amount, type, campaign ID, order ID, user ID, timestamp |

Tables are created automatically via `dbDelta()` on plugin activation or upgrade.

---

## Troubleshooting

### Donations Not Appearing at Checkout

- Ensure WooCommerce is active
- Enable the Donations module in Main Settings > Selling card
- Create at least one active campaign
- Enable "Round-Up" and/or "Custom Amount" in Donations settings

### Donation Not Recorded

- Check that the WooCommerce order completed successfully
- Look for errors in PTA Tools > System > Logs
- Verify the `azure_donation_records` table exists

---

## Tax receipts

Orders that contain a product in the receipt categories (or a donation fee, when fees are included) show a **Receipt** action on My Account. The download is a PDF with the 501(c)(3) text from **Selling → Donations**. Membership and class products are not given that wording.

## Class competitions

`[class-competition]` renders a class race. Each lane is a class. The score counts participating kids from Child Info on donation order lines. `enable_link` must be an http(s) URL if the whole board should be a link.

```
[class-competition]
[class-competition id="12" enable_link="https://example.org/giving/"]
```

Each lane's runner is a coloured marker. To use your own artwork (for example the school mascot), return an image URL from the `pta_class_race_runner_url` filter. Images render at 104×54 and should be transparent PNGs facing right:

```php
add_filter('pta_class_race_runner_url', function ($url, $lane_index) {
    return content_url('uploads/race/mascot-' . $lane_index . '.png');
}, 10, 2);
```

## Related

- **[Admin screens](Admin-Screens)** — Selling → Donations
- **[Selling](Selling-Module)** — Reports of donation orders
- **[Shortcode Reference](Shortcode-Reference)**
- **[Product Fields Module](Product-Fields-Module)**
- **[Membership Module](Membership-Module)** — gift membership products
