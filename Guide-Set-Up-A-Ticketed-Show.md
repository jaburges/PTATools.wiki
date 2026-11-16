# Set up a ticketed show

From an empty site to tickets on sale: a seating plan, one product with a variation per performance, prices by section and the ticket email. Allow about an hour the first time; the seating plan is reused for every later show.

**You need:** WooCommerce active and **Event Tickets** switched on in the PTA Tools dashboard.

---

## 1. Draw the venue once

1. Go to **PTA Tools → Scheduling & Events → Tickets → Venues** and add a venue.
2. Add a **seated section** for each block of seats. Set the rows (for example A to M), seats per row, and the first seat number. Rotate a section up to 45° or stagger its rows if the room needs it.
3. Add the **stage**, any **labels** and **Area (not sold)** blocks for things like the sound desk.
4. Paint individual seats as **Wheelchair**, **Companion** or **No seat** where the room needs it.
5. Save. You can rename or move sections later without losing prices or sold seats.

## 2. Create the ticket product

1. **Products → Add New**, choose the **Ticket** product type and give it the show's name and picture.
2. Add a **variation for each performance**, for example *Friday 6pm* and *Saturday 2pm*. For each one set the date and time, when online sales close (midnight before the show if left empty) and an optional **door PIN** for volunteers.

## 3. Seating & Prices

On the product's **Seating & Prices** tab:

1. Pick the venue.
2. For each section set the **price**, a seat limit, whether it's **on sale**, an optional **Opens** date, and who may buy: everyone, or only **eligible families** (an email list or buyers of chosen products).
3. Decide on accessible seating: leave wheelchair and companion seats protected, or tick **Release unsold accessible seats** to open them to anyone.
4. Set the **per-order limit**, whether a **name is required on each ticket**, any **extras** (flowers, concessions) and **sponsors**.
5. Fill in the **ticket email**: banner, show name, headline, location, a questions address and a closing line. The test order at the end shows you the result.

## 4. Check the hold time and Wallet passes

Under **Tickets → Settings**:

- **Seat Reservation Timeout** is how long a tapped seat is held for a buyer (default 10 minutes).
- Upload an Apple **Pass Type ID** certificate (.p12) if you want **Add to Apple Wallet** in the ticket email. It's optional.

## 5. Publish and test

Publish the product, open it in a private window, pick a seat and go through checkout with a test order. You should get one email with a QR code for each seat. Refund or cancel the test order to release the seat.

---

**Next:** [Check people in at the door](Guide-Check-In-At-The-Door) · Full reference: [Event Tickets](Event-Tickets-Module)
