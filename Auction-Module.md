# Auction Module

Sell items as WooCommerce **Auction** products with timed bidding, optional Buy It Now, max bid (auto-bid), and winner checkout. Payments run through WooCommerce checkout (e.g. Stripe via WooCommerce Stripe Gateway).

---

## 📋 Overview

| Feature | Description |
|---------|-------------|
| **Custom Product Type** | "Auction" product type in WooCommerce |
| **Bidding End** | Date and time when bidding closes |
| **Live Countdown** | Real-time countdown timer on the product page |
| **Quick Bid Buttons** | Compact +$5, +$10, +$20 buttons next to bid input |
| **Confirm Bid Modal** | Confirmation dialog prevents accidental bids |
| **Instant Updates** | Bid history and price update immediately after placing a bid |
| **Max Bid** | Set a maximum; system auto-bids when outbid (e.g. $5 increments) |
| **Masked Bidders** | Bidders shown as first 2 letters + "***" (e.g. Ja***) |
| **Buy It Now** | Optional fixed price to end the auction immediately |
| **Require Immediate Payment** | Buy It Now can send customer straight to checkout |
| **Audit Trail** | All bids, times, and IPs stored in `wp_azure_auction_bids` table |
| **Winner Flow** | Order created for winner; "You won" email with checkout link |

---

## 📦 Requirements

- **WooCommerce** installed and activated
- **WooCommerce Stripe Gateway** (or other gateway) for Stripe payments—no separate Stripe SDK in the plugin
- Users must be **logged in** to bid

---

## ⚙️ Configuration

### Location
**PTA Tools → Selling → Auction**

### Enable the Module

1. Go to **PTA Tools → Dashboard**
2. Enable **Auction** on the Selling card
3. Save settings
4. Open **PTA Tools → Selling → Auction** for stats, “display live”, and layout used by `[auction-display]`

### Creating an Auction Product

1. Go to **Products → Add New**
2. Set **Product type** to **Auction**
3. Open the **Auction** tab:
   - **Starting Bid** – the opening bid amount (saved as Regular Price)
   - **Bidding End Date** / **Bidding End Time** – when bidding closes
   - **Buy It Now** – enable and set price (optional)
   - **Require immediate payment** – when checked, Buy It Now sends customer to checkout immediately
4. Publish the product

### How Bidding Works

- **Single product page**: Shows current/starting bid with live countdown timer, compact quick-bid buttons (+$5, +$10, +$20), and optional "Set max bid"
- **Confirm bid modal**: After clicking "Place bid", a confirmation dialog shows the bid amount before submitting
- **Instant updates**: Bid history table and current price update immediately without page refresh
- **Recent bids**: Masked bidders (e.g. Ja***) and amounts in a table
- **Login required**: Non-logged-in users see "Register/Login to bid" with links
- **Max bid**: If set, the system auto-bids up to that amount in increments when the user is outbid

### When the Auction Ends

- When the bidding end time has passed, the auction is marked ended (checked on product load)
- The winner is the user with the highest bid at end time
- A WooCommerce order is created for the winning amount
- The winner receives a "You won" email with a link to checkout to pay (Stripe or other gateways as configured)

### Buy It Now

- If enabled and the auction has not ended, a **Buy It Now** button appears
- On click, an order is created at the Buy It Now price and the customer is redirected to checkout
- The auction is marked sold so the normal "winner" flow does not run

---

## 📌 Notes

- Auction products are sold and bid on via the standard WooCommerce single product page. Use `[auction-display]` for a public grid (coming-soon until **Display live** is on).
- "You won" emails use `wp_mail` (or your plugin email module if you route transactional mail through it)
- For Stripe, use **WooCommerce Stripe Gateway**; the plugin does not call the Stripe API directly
