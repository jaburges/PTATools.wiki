# Donations Module

Accept donations at WooCommerce checkout and on any page via shortcode. Create fundraising campaigns with goals and progress tracking.

---

## Overview

The Donations module adds two donation mechanisms:

1. **Checkout Widget** — A donation panel appears before the "Place Order" button, offering round-up to the nearest dollar or quick-pick/custom amounts
2. **Shortcode Form** — Place `[pta-donate]` on any page for a standalone donation form with campaign progress

All donations are added as WooCommerce cart fees, recorded in the database, and linked to campaigns and orders.

---

## Prerequisites

- **WooCommerce** must be installed and active
- At least one **active campaign** must be created

---

## Enable the Module

1. Go to **PTA Tools > Main Settings**
2. Under the **Selling** card, check **Donations**
3. Navigate to **PTA Tools > Selling > Donations** tab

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

## Related

- **[Shortcode Reference](Shortcode-Reference)** — All shortcodes
- **[Product Fields Module](Product-Fields-Module)** — Custom checkout fields
- **[Auction Module](Auction-Module)** — Auction products
