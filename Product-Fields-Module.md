# Product Fields Module

Add custom fields to WooCommerce checkout that are saved to user accounts and auto-populated on return visits. Group fields together and apply them by product category.

---

## Overview

Product Fields lets you create custom checkout fields (like "Child's Name", "Allergies", "Grade Level") that:

- Appear on checkout when the cart contains products from assigned categories
- Save values to user accounts (usermeta) for auto-population next time
- Store values as order line item meta for order management
- Are organized into groups that can be applied to multiple categories

### Children Profiles

Parents can manage multiple child profiles on their **My Account** page. During checkout, saved profile data auto-populates the product fields. This avoids re-entering the same information for each order.

---

## Prerequisites

- **WooCommerce** must be installed and active

---

## Enable the Module

1. Go to **PTA Tools > Main Settings**
2. Under the **Selling** card, check **Product Fields**
3. Navigate to **PTA Tools > Selling > Product Fields** tab

---

## Configuration

### Step 1: Create a Field Group

1. Click **New Group**
2. Enter a group name (e.g. "Student Information", "Dietary Needs")
3. Click **Save Group**

### Step 2: Add Fields to the Group

1. Select the group
2. Click **Add Field**
3. Configure the field:
   - **Label**: Display label on checkout (e.g. "Child's Full Name")
   - **Type**: Text, select, checkbox, textarea, etc.
   - **Required**: Whether the field must be filled
   - **Options**: For select/radio types, define the choices
4. Save the field

### Step 3: Assign to Categories

1. In the group settings, select which **WooCommerce product categories** this group applies to
2. When a customer's cart contains any product from those categories, the fields appear at checkout

---

## How It Works

1. **Checkout**: Fields appear on the checkout page for applicable products
2. **Validation**: Required fields are enforced before order placement
3. **Order storage**: Values saved as order line item meta
4. **User storage**: Values saved to usermeta with keys like `_pf_{field_id}`
5. **Auto-population**: On next visit, saved values pre-fill the fields automatically

---

## Database Tables

| Table | Purpose |
|-------|---------|
| `wp_azure_product_field_groups` | Field group definitions |
| `wp_azure_product_fields` | Individual field definitions (label, type, options) |
| `wp_azure_product_field_categories` | Group-to-category mappings |
| `wp_azure_user_children` | Children profile records (name, linked to user) |
| `wp_azure_user_children_meta` | Children profile field values |

Tables are created automatically via `dbDelta()` on plugin activation or upgrade.

---

## Troubleshooting

### Fields Not Showing on Checkout

- Ensure WooCommerce is active and Product Fields module is enabled
- Verify field groups are created with at least one field
- Confirm the group is assigned to the correct product categories
- Check that the cart contains products from those categories

### Values Not Saving

- Check PTA Tools > System > Logs for database errors
- Verify the `azure_product_fields` table exists
- Ensure the user is logged in (values are stored in usermeta)

---

## Related

- **[Donations Module](Donations-Module)** — Checkout donations
- **[Classes Module](Classes-Module)** — Class products
- **[Shortcode Reference](Shortcode-Reference)** — All shortcodes
