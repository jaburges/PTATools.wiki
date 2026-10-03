# Event Tickets Module

> **Status: WIP — not production-ready.**  
> The module code ships in the plugin (product type, seating designer, QR generation, Apple Wallet helpers, check-in UI), but it is still under active development and should **not** be treated as a finished feature for live ticket sales.

Sell event tickets as WooCommerce products with seating, QR codes, Apple Wallet passes, and check-in — linked to native **`pta_event`** posts (not The Events Calendar).

---

## Maturity

| Area | State |
|------|--------|
| WooCommerce “Event Ticket” product type | Implemented (WIP) |
| Venue / seating designer | Implemented (WIP) |
| Frontend seat selection | Implemented (WIP) |
| QR ticket generation | Implemented (WIP) |
| Apple Wallet | Implemented (WIP) |
| Check-in admin | Implemented (WIP) |
| End-to-end production hardening / QA | **Incomplete** |
| TEC dependency | **None** — uses `pta_event` / `pta_venue` |

If you need ticketing in production today, plan on finishing QA for this module first, or use an external ticketing product.

---

## Intended overview (when complete)

| Feature | Description |
|---------|-------------|
| **Custom Product Type** | “Event Ticket” in WooCommerce |
| **Seating Designer** | Visual layout for venues |
| **Seat Selection** | Customers pick seats on the product page |
| **QR Code Tickets** | Generated after purchase |
| **Apple Wallet** | Pass generation for supported devices |
| **Check-in** | Admin check-in / validation |
| **Event link** | Attach product to a `pta_event` post |

---

## Requirements

- **WooCommerce** installed and activated
- PTA Tools Event Tickets module enabled
- Events/venues from PTA Tools (`pta_event` / `pta_venue`) — **The Events Calendar is not required**
- No Azure credentials required for basic ticket sales

---

## Configuration (current UI)

**Location:** PTA Tools → Scheduling & Events → Tickets (and Tickets → Check-in)

1. Enable **Event Tickets** on the main dashboard (WIP — expect rough edges).
2. Create a WooCommerce product; set type to **Event Ticket**.
3. Link to a `pta_event`, configure seating / ticket options in the product tabs.
4. After purchase, ticket generation hooks run on `processing` / `completed` order status.
5. Use **Tickets → Check-in** to validate / mark attendance.

---

## Notes

- Product-based flow — no primary shortcode for selling tickets.
- Do not document or promise TEC venue linking; that path was retired with TEC.
- File map (for contributors): `includes/class-tickets-*.php`, `admin/tickets-*.php`, `js/tickets-*.js`.

---

## Related

- [Classes Module](Classes-Module)
- [Upcoming Events](Upcoming-Events-Module)
- [Admin screens](Admin-Screens)
- [Calendar Sync](Calendar-Sync-Module)
