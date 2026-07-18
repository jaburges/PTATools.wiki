# Classes Module (WooCommerce)

Create class-based products in WooCommerce that automatically generate native **`pta_event`** calendar sessions. Supports fixed and variable pricing with a commit-to-buy flow.

> **TEC retired.** Classes no longer require The Events Calendar. Sessions are `pta_event` posts; venues are `pta_venue` (legacy `tribe_venue` rows are accepted until migrated — see [TEC Migrator](TEC-Migrator)).

---

## Overview

| Feature | Description |
|---------|-------------|
| Custom Product Type | “Class” product type in WooCommerce |
| Calendar sessions | Auto-generates `pta_event` posts per occurrence |
| Variable Pricing | Price based on enrollment count |
| Commit-to-Buy | $0 checkout with later payment |
| Provider Management | Track class providers/instructors |

---

## Requirements

- **WooCommerce** plugin installed and activated
- Classes module enabled in PTA Tools
- **No The Events Calendar**
- No Azure credentials required for the product type itself

---

## Configuration

### Location
**PTA Tools → Selling → Classes** (or Classes admin entry as shown in your build)

### Enable the Module

1. Go to **PTA Tools** dashboard
2. Enable **Classes** under Selling
3. Save settings

---

## Creating a Class Product

### Step 1: New Product

1. **Products → Add New**
2. Product data type: **Class**
3. Use Class Schedule / Details / Pricing tabs

### Step 2: Class Schedule

| Field | Description | Required |
|-------|-------------|----------|
| **Start Date** | First class date | Yes |
| **Season** | Fall/Winter/Spring/Summer (auto-calculated if empty) | Yes |
| **Recurrence** | Daily, Weekly, 2-Weekly, Monthly | Yes |
| **Number of Occurrences** | How many sessions | Yes |
| **Start Time** | Class start time | Yes |
| **Duration** | Length in minutes | Yes |

### Step 3: Class Details

| Field | Description | Required |
|-------|-------------|----------|
| **Class Provider** | Company/instructor | Yes |
| **Venue** | `pta_venue` (or leftover `tribe_venue`) | Yes |
| **Chaperone** | WordPress user or invite email | Optional |

### Step 4: Class Pricing

**Fixed:** regular/sale price, spots, waitlist, tax  
**Variable:** min/max attendees with price at min/max; commit-to-buy then payment request when final price is set

---

## Automatic Event Creation

When you save a Class product:

1. A class category term is ensured under the native event taxonomy (naming like `{Class Name} - {Year} - {Season}` where applicable).
2. One **`pta_event`** is created/updated per occurrence, linked to the product, matching draft/publish status.
3. Venue is assigned from the selected `pta_venue`.

### Editing sessions

- Edit individual `pta_event` posts in WordPress admin (Events / PTA events UI as registered).
- Prefer adjusting schedule on the product when regenerating sessions; treat one-off holiday edits carefully so the next product save does not overwrite intentional changes.

---

## Pricing Models

### Fixed Pricing

Customer pays at checkout; order completes normally.

### Variable Pricing / Commit-to-Buy

1. Customer commits at $0 (or commitment flow as configured).
2. When enrollment is finalized, admin sets final price and sends payment request.
3. Customer pays remaining balance via WooCommerce checkout.

---

## Troubleshooting

| Symptom | Check |
|---------|--------|
| No purchase button | Product published; price/spots set; flush permalinks |
| Events not creating | Schedule fields complete; save product (not auto-draft); Classes module enabled |
| Old TEC dependency errors | TEC is not required — migrate leftovers with [TEC Migrator](TEC-Migrator) |

---

## Related

- [Calendar Sync](Calendar-Sync-Module)
- [Upcoming Events](Upcoming-Events-Module)
- [TEC Migrator](TEC-Migrator)
- [Volunteer Sign Up](Volunteer-Signup-Module)
