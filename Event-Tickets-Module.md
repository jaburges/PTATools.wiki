# Event Tickets Module

Sell seated (or general admission) event tickets as WooCommerce products: a venue seating plan, a seat map buyers pick from, seats held while they check out, QR code tickets with Apple Wallet passes, and check-in at the door from a phone, a volunteer PIN or the seat Visualizer. Used for live theater sales since 3.147.184.

Events and venues are the plugin's own `pta_event` / `pta_venue` posts; **The Events Calendar is not required**.

---

## Requirements

- **WooCommerce** installed and active
- **Event Tickets** switched on in the PTA Tools dashboard
- Optional: an Apple **Pass Type ID** certificate for Wallet passes, and the PTSA Board mobile app for scanning

---

## Setting up a show

**Location:** PTA Tools → Scheduling & Events → Tickets

1. **Draw the seating plan once** under **Tickets → Venues**. Add seated sections (rows, seats per row, starting row and seat number, rotation up to 45°, staggered rows), a stage, labels and **Area (not sold)** blocks. Paint single seats as **Wheelchair** (ADA space), **Companion** or **No seat**. Sections keep their identity when renamed or moved, so prices and sold seats stay attached. Layouts export to and import from JSON.
2. **Create a WooCommerce product of type Ticket.** Add a **variation per performance** (for example Friday 6pm, Saturday 2pm), each with its own date, online sales close, linked event and door PIN. A ticket product without variations is a single performance.
3. **Seating & Prices tab:** pick the venue, then for each section set its price, seat limit, on-sale switch, an optional "Opens" date, and who may buy (everyone or eligible families). Also here:
   - **Release unsold accessible seats** opens wheelchair and companion seats to anyone; until then companion seats sell only with a wheelchair space and ADA buyers confirm they need one. An optional separate ADA price.
   - **Eligible families**: a pasted or uploaded email list and/or buyers of chosen products since a date, with a per-family limit.
   - Per-order ticket limit, required names per ticket, **extras** offered after seats are chosen (flowers, concessions), a **sponsors** sidebar, and the **ticket email** theme (banner, show name, headline, location, questions address, closing line).
   - **Cast & crew** products whose seats are assigned by hand (see below).
4. **Tickets → Settings:** the seat hold time (**Seat Reservation Timeout**, 5 to 60 minutes, default 10) and the Apple Wallet certificate (.p12; the Pass Type ID and Team ID are read from it).

Online sales close at midnight before the performance unless a close time is set on the variation.

---

## What buyers see

- A full-width seat map with a performance chooser, section buttons (zoom to Front left, Left, Right…) and pinch zoom on phones.
- **Tapping a seat holds it** for that buyer straight away; a yellow countdown bar follows them to the cart and checkout. When the time runs out the seats are let go and removed from the cart.
- Open seat maps refresh every 15 seconds, so seats others take grey out.
- Apple Pay and Google Pay are offered only at checkout for tickets, so seat choice and extras aren't skipped.
- After payment, one email lists the seats with a QR code per seat and an **Add all tickets to Apple Wallet** button.

---

## Cast & crew seats

**Tickets → Assign seats.** Families buy a hidden cast & crew product without choosing seats; staff then give each order its seats, by pasting ("D4 Jane Smith") or by downloading the **CSV template**, filling in the Seat column and uploading it. The whole file is checked before anything is saved. Each order shows whether its tickets have been emailed, with **Preview email** and **Send a test to me**.

---

## At the door

| Tool | Who | What it does |
|------|-----|--------------|
| **Tickets → Check-in** | Signed-in staff | Scan or type a code; a second scan is refused as already used |
| **PTSA Board app** | Board members, or volunteers with the **door PIN** | Phone scanner and door list. A ticket for another night is refused and names the right one |
| **Door PIN for volunteers** | Set per performance | 6–8 digits; works from 12 hours before the start until 8 hours after. Changing it ends every session that used the old one |
| **Tickets → Visualizer** | Shop managers and administrators | The seat map with who has every seat (below) |

### The seat Visualizer

**Tickets → Visualizer** shows one performance's seat map: free, sold, checked in, in someone's cart, awaiting payment, or not on public sale, with an outline around the seats bought together. Hover over a seat for the ticket name, the order and the buyer's contact details; search by name, email or order number; click a seat to open its order.

**Right-click** (or the menu key / Shift+F10):

- **On a sold seat → Check in…** for people without their QR code. **Check in all** checks in every seat on the order at once; **Choose seats** shows each seat as a big button to tap when only part of the party has arrived. Check-ins are logged exactly like a scan.
- **On a checked-in seat → Undo check-in** for a wrong click; the QR code scans again.
- **On a free seat → Sold at the door** for cash sales once online sales have closed. The seat shows as checked in and is taken online and in the app, so it can't be sold twice. **Undo door sale** frees it again.

The map shows the moment the page loaded plus your own clicks; reload to see check-ins made elsewhere.

**Printout** opens a full-size seating map tiled across four landscape pages (Letter, Tabloid, A4 or A3), with names on the sold seats and free seats left blank, for checking people in and selling the rest by hand.

---

## Notes

- Seats on an order become sold at payment and are released if the order is cancelled, fails or is fully refunded. A partial refund does not release seats or cancel their tickets.
- Product-based flow: there is no shortcode for selling tickets.
- File map (for contributors): `includes/class-tickets-*.php`, `admin/tickets-*.php`, `js/tickets-*.js`, `css/tickets-*.css`.

---

## Related

- [Changelog](Changelog)
- [Upcoming Events](Upcoming-Events-Module)
- [Admin screens](Admin-Screens)
- [Classes Module](Classes-Module)
