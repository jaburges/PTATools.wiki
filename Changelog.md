# Changelog

Release notes for PTA Tools, newest first. Download the latest release: **[pta-tools.zip](https://github.com/jaburges/PTATools/releases/latest/download/pta-tools.zip)** ([release notes](https://github.com/jaburges/PTATools/releases/latest)). The same notes are in [CHANGELOG.md](https://github.com/jaburges/PTATools/blob/main/CHANGELOG.md) in the repository.

Changes between 3.147.150 and 3.147.174 are in the [v3.147.173 release notes](https://github.com/jaburges/PTATools/releases/tag/v3.147.173).

## 3.147.214 — Sell seats at the door from the Visualizer

### Added

- **Right-click a free seat → Sold at the door** marks it sold for cash at the door: it shows as checked in, counts in the "checked in" figure, and is taken for online buyers and on the PTSA Board app, so it can't be sold twice. The tooltip says who sold it and when. **Undo door sale** on the same seat frees it again; it never touches a seat sold online.

### Fixed

- Releasing or selling seats for "order 0" no longer matches every cart hold and door sale; those calls now do nothing.

## 3.147.213 — Check people in from the seat Visualizer

### Added

- **Tickets → Visualizer: right-click a sold seat** for a menu with **View order** and **Check in…**, for people at the ticket desk who can't find their QR code. Check in opens a box with two big buttons: **Check in all** checks in every seat on that order for the performance straight away, and **Choose seats** shows each seat on the order as a large button to tap, for when only part of the party has arrived. Seats already checked in show their time and can't be picked again. The map and the "checked in" count update without a reload, and the box closes itself once everyone on the order is in. The menu key or Shift+F10 opens the same menu from the keyboard.
- **Undo check-in** appears in the menu on a checked-in seat, for a wrong click: it takes back that one seat's check-in, so its QR code scans again, and the map and count update.
- Check-ins from the map go through the same check-in as a QR scan, so they appear in the check-in log and stats under the person who clicked, and a ticket scanned meanwhile on the door app is reported as already in rather than checked in twice. Only shop managers and administrators can use it, as with the rest of the Visualizer.

## 3.147.212 — AI Connectors moves under System

### Changed

- **AI Connectors** is now a tab under **PTA Tools → System**, next to Admin Menu, instead of its own PTA Tools menu entry. The tab is always there with an on/off switch, so administrators can find it while the module is off; connections, the audit log, apps, tools and settings appear below the switch once it is on. The dashboard card's Configure button goes to the new tab. Users → AI Connectors, where each person connects their own assistant, has not moved.

## 3.147.211 — AI Connectors: what each role can do, plus store, report and Stripe tools

### Changed

- **AI Connectors → Settings → What each role can do** replaces the "Microsoft Entra accounts" and "Pages and posts" sections. It is a grid of tool groups (pages and posts, order reports, products, store setup, orders, coupons, Stripe, calendar sync) against every staff role. Someone with several roles gets everything any of them allows, so an Azure AD user who is also a shop manager gets both sets. Administrators always get everything. WordPress capabilities still apply on top, so a ticked box never lets a role do more than it can in wp-admin.
- Defaults until an administrator saves the grid:

  | Role | Gets |
  |---|---|
  | Azure AD User | Pages and posts (read, edit, publish and unpublish, create drafts) and read-only order reports |
  | Shop manager | Order reports (read and edit), products, store setup, orders, coupons |
  | Finance | The shop manager set plus Stripe |
  | Editor | Pages and posts, including the trash |
  | Author, Contributor | Pages and posts, without the trash |

  Roles not in the table get only the basic tools until they are ticked.
- New pages and posts are always created as drafts (or pending review). Publishing and unpublishing are a separate update.
- `pta_whoami` lists the account's tool groups instead of the old Entra and shop manager flags. The consent screen, Users → AI Connectors, the Tools tab and the skill file describe the grid.
- `pta_get_brand_guide` is open to every staff member who can connect, so it can guide product descriptions too.

### Fixed

- **System → Admin Menu** now keeps each role's layout. Saving looked successful, but the save request checked the ticked items against a menu list that WordPress only builds when it draws the sidebar, which it never does for that request. Every item was dropped, so reselecting the role or reloading showed the default menu. The tab now records the items it shows, and the save checks against that. An Admin Menu tab left open from before this update needs one reload before its first save.
- **Appearance → Customize** can now be hidden. WordPress puts the current page's address into that link, so a saved choice only matched on the page where it was made. Menu items are now matched without that part, and HTML-encoded links are decoded.
- In the Admin Menu editor, unticking a top-level item and ticking it again brings back the sub-items exactly as they were, and saving a hidden top-level item no longer also saves each of its sub-items.

### Added

- **Order reports**: `pta_get_report`, `pta_list_report_columns`, `pta_create_report` and `pta_update_report`, alongside the existing list and export. Reading needs only `edit_posts`, so Azure AD users can pull any saved report. Creating and editing needs `manage_woocommerce`. Unknown columns are refused by name rather than dropped.
- **Products**: `pta_create_product` (always a draft), a richer `pta_update_product` (prices and sale price, tax status and class, shipping class, dimensions, stock, categories, images, visibility, publish or unpublish, and changing between simple, variable, grouped and external), `pta_store_options` (product types, tax classes, shipping classes, stock statuses), `pta_set_product_attributes`, and `pta_list_variations`, `pta_create_variation` and `pta_update_variation`. A sale price at or above the regular price is refused instead of silently dropped.
- **Store setup**: `pta_list_categories`, `pta_create_category`, `pta_update_category`, `pta_list_attributes`, `pta_create_attribute` and `pta_update_attribute` (store-wide attributes and their values). When the Product Fields module is on: `pta_list_product_fields`, `pta_save_product_field_group` and `pta_save_product_field`.
- **Stripe (finance and administrators, read only)**: `pta_stripe_balance`, `pta_stripe_list_payouts`, `pta_stripe_get_payout` (every charge, refund and fee in a payout, matched to its order, with totals), `pta_stripe_fees` (sales, refunds, disputes, fees and net by month, week or day) and `pta_stripe_list_disputes`. They use the WooCommerce Stripe Gateway's own keys and mode. There are no refund or payout tools.

## 3.147.210 — AI Connectors: brand guide

### Added

- **AI Connectors → Settings → Brand guide**: a checkbox to make assistants follow a brand guide, and a dropdown to pick the page that holds it. Private and draft pages can be picked, since assistants read the page through a tool rather than visiting it. **Create a starter Brand Guide page** makes a private page from what the site already has (its name, tagline, logo and recent featured images) with example colours and fonts to replace, and selects it.
- While it is on, the MCP server's sign-in instructions tell every connected assistant to read the brand guide before it creates or updates a page or post. The create and update tool descriptions, `pta_whoami` and the downloadable skill file say the same.
- **`pta_get_brand_guide`** (read-only, for anyone who can edit content) returns the page's agent prompt, its colours, its typography section, its images and its full text. The agent prompt is the block with the CSS class `pta-brand-prompt`, or otherwise the section under an "Agent prompt" heading. Colours are every hex code on the page, labelled with the rest of their line or table row. Editing the page changes what every assistant follows; nothing is cached.
- `docs/brand-guide/wilder-ptsa-brand-guide.html` is the origin site's guide as block markup, ready to paste into the page's code editor.

## 3.147.209 — Door PINs: volunteers can scan tickets without a board sign-in

### Added

- **Door PIN for volunteers** on each performance (the Variations tab, or the Event Tickets tab for a single-performance product). 6 to 8 digits; blank means only signed-in board members can scan. Volunteers type it into the PTSA Board app's "Just use the ticket scanner" option on the sign-in screen.
- **`POST /wp-json/ptsa/v1/tickets/door`** (`{pin}`) swaps the PIN for a door token for the performance it opens. A PIN works from 12 hours before the performance starts until 8 hours after, and so does the token. After 10 wrong PINs from one address (or 50 site-wide) in 15 minutes, PINs are refused until the window passes.
- `tickets/checkin`, `tickets/lookup` and `tickets/{id}/undo` accept `Authorization: Door <token>` as well as the app sign-in. A door token only works for its own performance. Its answers carry the outcome, ticket number and name, but not the checked-in counter, the seat or who scanned. Check-ins are recorded with no WordPress user.
- Changing or clearing a performance's PIN ends every volunteer session that used the old one.
- Signed-in app users see each performance's `door_pin` in `tickets/performances`, so a board member can read it out to volunteers. The performance list and the door list are still sign-in only.
- **`GET /wp-json/ptsa/v1/tickets/performances/{id}/seats`** gives the PTSA Board app the Visualizer's seat map, already laid out. Each seat comes with its position, size and angle; its state (free, sold, checked in, in a cart, awaiting payment, or not on public sale); the name on its ticket, its order and when it was checked in; and which sides of the bought-together outline to draw. The response also has the stage, areas, labels and general admission boxes with their counts, the row letters, the seat totals, and each order's buyer, email, phone, status and seats. Like the Visualizer tab, it needs `manage_woocommerce`. Performances now say whether they have a seating plan (`has_seats`).

## 3.147.208 — Tickets: seat Visualizer and door printout

### Added

- **Tickets → Visualizer** shows one performance's seat map with who has each seat. Pick the event, then a chip for each performance (with seats sold so far). Seats are drawn as free, sold, checked in, in someone's cart, awaiting payment, or not on public sale, and the seats bought on one order (or held in one cart) have a single outline around them. Hovering over or tabbing to a seat shows the seat, the ticket name, the order number and status, the buyer's name, email and phone, and every seat on that order, and lights up the rest of the order; clicking opens the order. A search box picks out seats by name, email or order number. Shop managers and administrators only, since it shows buyers' details.
- **Printout** asks which performance (e.g. Fri 13 Nov or Sat 14 Nov), the paper (Letter, Tabloid, A4 or A3) and whether to write names on the sold seats, then opens a print preview of a full-size seating map tiled across four landscape pages, with the title, counts, legend and print time across the top. Sold seats carry the initial and surname ("W. Darling"); free seats are left blank with their number, for checking people in and selling the rest by hand once online sales close. Each page is numbered with its position, and corner marks show where to trim the inner edges before taping.

## 3.147.207 — Printed Calendars

### Added

- **Calendar → Printed Calendars** makes a wall poster of one calendar's month from the live events. Pick the calendar, the month, Mon–Fri or the full week, and the paper (A3, 11×17″, Letter or A4, all landscape), check the preview, then print it or save it as a PDF from the print dialog. Text and lines are vector, so a print shop can enlarge the PDF to A2 or 24×36″.
- The poster has a header picture, the site logo, a colour-coded chip for each grade named at the start of an event title ("4th- Harewood", "Kindergarten - …", "4/5 …") with a legend for the grades that month, the time, and the location when it isn't the calendar's usual one. A QR code in the footer links to the page that shows the calendar. Busy months shrink the event text to fit, and the preview says if a month still doesn't fit. In Mon–Fri mode the footer says how many weekend events were left off.
- Each calendar keeps its own header picture (chosen from the media library) and poster text: the line above the title, the line under the month, the usual location, a footer message, and the QR link if it shouldn't be found automatically. The preview warns when the picture is under 2500px wide, since it will print soft.

## 3.147.206 — Selling and System pages opened from the menu load their styles and scripts

### Fixed

- **Selling → Reports opened from the side menu had no styling and a dead Products box.** Since the Selling and System tabs got their own menu entries (`?page=azure-plugin-selling-reports` and so on), the page knew which tab to show but the stylesheet and script loading still only recognised the tab-link form (`?page=azure-plugin-selling&tab=reports`). The menu entries now load the same assets as the tab links: the tab bar styles on every Selling and System tab, the report builder and product search on Reports, the rules editor on System → Rules, the menu editor on System → Admin Menu, and the Config styles.
- **Products search box on Reports rendered unstyled next to the raw list.** WooCommerce has no `select2` style handle outside its own screens, so the search widget's styles never loaded on either URL. The report builder now loads WooCommerce's `select2.css` directly.
- The Products search placeholder showed a literal `\u2026` instead of "…".

## 3.147.205 — Ticket lookup for the mobile app; app wording

### Added

- **`POST /wp-json/ptsa/v1/tickets/lookup`** for the PTSA Board app's scanner. Same body as `tickets/checkin` (`code`, `product_id`) and the same answers — `wrong_performance`, `already_used`, `invalid`, `not_found` — but it never checks the ticket in: a ticket that would be let in comes back as `valid`. Check-in and lookup share one set of checks, so they always agree.

### Changed

- Issues filed from the app's tech backlog are titled "Mobile app - …" instead of "iOS app - …", since the same app now runs on Android. Code comments say "mobile app" too; the `IOS_CLIENT_ID` constant and `ptsa_rest_ios_client_id` option keep their names so the saved setting still applies.
- `ios-app/` is no longer ignored here: the app lives in [PTA-Tools-iOSApp](https://github.com/jaburges/PTA-Tools-iOSApp).
- The wilderptsa.net image build leaves out git-ignored files in `Azure Plugin/` (a local wiki clone, debug logs), so only the plugin ships.

### Removed

- Leftovers from the wilderptsa.net App Service, which no longer exists: the `promote-prod.yml` slot-swap workflow and its skill doc, the staging-slot setup script, the App Service `wp-config.php` reference, the Logic App cron definition (the `wilderptsa-wpcron` job replaced it), the dev → staging → prod runbook, and the staging targets in `infra/post-change-smoke.sh`. `Deploy-PtaTools.ps1` now only targets lwptsa.net, and CONTRIBUTING describes the image deploy for wilderptsa.net.
- Job definitions for Container Apps jobs that no longer exist: `db-onedrive-audit`, `fix-woo-page-ids`, `outbound-test`.
- `improvements.md`, the May 2026 App Service performance audit; the move to containers replaced it.

## 3.147.204 — Products sold in packs (10 concession tickets at a time)

### Added

- **Simple products can be sold in packs.** Three new fields on the product's **General** tab: **Sold in multiples of** (e.g. 10), **Add button text** (e.g. "Add 10 tickets") and **Buying tip** (e.g. "We recommend around 10 tickets per person"). The upsell list, cart cross-sells, product lists and PTA product cards add a whole pack per click and show the tip under the button; the product page's quantity box starts at the pack size and steps by it; the cart's quantity picker only allows whole packs.

## 3.147.203 — The seat hold countdown sits at the top of the screen

### Changed

- **The "Your seats are held for 9:56" countdown is now a yellow bar pinned to the top of the screen** on the seat map, cart and checkout, so buyers can see how long they have left. It used to be a dark strip along the bottom that was easy to miss and covered part of the *Proceed to checkout* button. It still turns red in the last minute. On the cart and checkout the page moves down to make room for it; on the seat map it lies over the page, so the map doesn't shift when the first seat is tapped.

## 3.147.202 — Microsoft sign-in no longer dead-ends on "Invalid state parameter"

### Fixed

- **Signing in with Microsoft no longer fails when a WordPress session ends or starts mid-sign-in.** The sign-in state was a WordPress nonce, which changes with the visitor's sign-in status, so anyone whose session expired between clicking *Sign in with Microsoft* and returning (or who signed in again while already signed in) saw "Invalid state parameter". The state is now a random code kept on the server for 15 minutes, tied to the browser by a cookie and usable once.
- **A stale or reused sign-in link sends people somewhere useful.** Someone already signed in carries on to the dashboard; anyone else returns to the login page with the "link expired" notice and a fresh button.
- **Sign-in buttons are safe on cached pages.** Login links now go through `admin-ajax.php?action=azure_sso_start`, which creates the state on click. The login page also keeps its `redirect_to` destination for Microsoft sign-in.
## 3.147.201 — Seats leave the cart when the hold runs out

### Changed

- **When a buyer's seat hold runs out, their seats are removed from the cart** with "Your 10 minutes to check out ran out, so your seats were let go and removed from your cart. Please choose them again." Previously the cart quietly held them again whenever they were still free, so a cart left open (the cart page reloads when the countdown ends) or revisited later could keep the same seats indefinitely. The minutes come from **Seat Reservation Timeout**. Seats already on an order awaiting payment are unaffected.

## 3.147.200 — Ticket links survive a change of security keys

### Fixed

- **QR code images in ticket emails no longer break when the site's security keys change.** The image is shown for any real ticket code even if the link was signed under old keys; it only shows the code back to someone who already has it.
- **Apple Wallet links already emailed can be honoured after a key change.** The exact links sent can be recorded in the database (`pta_wallet_issued_order_links`), and each opens only its own order, performance and part. New links are signed as before.

The site's security keys (`AUTH_KEY` and the rest) were being regenerated at random on every container start, which logged everyone out on each deploy, made the stored Apple Wallet certificate unreadable, and broke the QR and Wallet links in emails sent before the restart. They now come from Key Vault and stay the same.

## 3.147.199 — Assign seats from a spreadsheet

### Added

- **CSV template and upload on Tickets → Assign seats.** "Download CSV template" gives every cast & crew order for the performance, one row per ticket bought, with the seats already assigned filled in and blank rows for the rest. Fill in the Seat column (and Name, if it should differ) and upload it. Each order in the file gets exactly the seats listed; orders with no seats in the file are left alone. The whole file is checked first (unknown orders, seats that don't exist, more seats than tickets, a seat listed twice, seats bought by someone else or in a cart) and nothing is saved if any row is wrong. Seats can move between orders in one upload. Uploading never emails anyone.
- **Each order shows whether its tickets have been emailed**: "Emailed Thu 29 Oct, 4:05pm" in green, or "Not emailed yet". Once sent, the checkbox reads "Email tickets again". Test sends don't count.

### Fixed

- Ticking **Email tickets** and saving said "Tickets emailed." even when the email failed to send. It now names the address it went to, or says it could not be sent.

## 3.147.198 — Themed ticket emails

### Changed

- **New ticket email design** for every ticket order: a banner, the performance date, time and location, the seats as a large bold list, one QR code per seat, and a "Good to know" footer. Built with tables and inline styles so it holds together in Gmail, Outlook and on phones. Cast & crew orders are greeted as such; other buyers get the general wording.
- **One Apple Wallet button for the whole order.** "Add all 6 tickets to Apple Wallet" downloads every pass for that performance in one tap (a `.pkpasses` bundle, iOS 15 and later; orders over 10 tickets get one button per 10). A single ticket still downloads a single pass.

### Added

- **Ticket email settings** on the ticket product (Seating & Prices): banner image, show name (also used in the subject), headline, location, questions-to address and a closing line. Blank fields fall back to the product name, venue and site admin email.
- **Preview email** and **Send a test to me** on Tickets → Assign seats, per order. The test goes only to the signed-in admin, marked "[Test]" with the address it would have gone to, and changes no seats.

## 3.147.197 — Seats are held when tapped

### Changed

- **Tapping a seat on a ticket seat map now holds it straight away**, before Add to cart, so a buyer can no longer pick seats that someone else takes while they are filling in names. If the seat has just gone, the buyer is told at once and the seat greys out. Tapping it again lets it go.
- **One window per buyer per performance** (10 minutes unless **Tickets > Settings > Seat Reservation Timeout** says otherwise, 5 to 60), starting at their first seat. That setting was previously saved but unused. A countdown shows on the map and carries on into the cart and checkout. When it runs out the seats are let go, the map clears the selection and asks them to choose again. Reloading the page keeps the seats and the countdown.
- **Seat maps stay current while open.** Every 15 seconds (only while the tab is visible) the map picks up seats others have taken or let go. That refresh is the same for every buyer and is fetched without cookies (`/?pta_seat_state=<performance>`), so Front Door can answer it for up to 5 seconds without reaching the site.
- Switching performance, removing a seat from the summary, or seats becoming unavailable lets those holds go at once instead of waiting for them to lapse.

## 3.147.196 — AI Connectors

### Added

- **AI Connectors module** (PTA Tools dashboard, off until switched on). PTA staff can connect an AI assistant (Claude, ChatGPT, Gemini, Microsoft Copilot, Grok, or any MCP client) to the site from **Users > AI Connectors**. Staff means anyone who can edit posts by default (administrators, editors, Entra accounts, shop managers, finance); parent, customer, alumni and school staff accounts cannot connect, and a connection stops working as soon as its owner no longer qualifies. The assistant acts as that person, with exactly their WordPress permissions, and only sees the tools their account can use.
- **Sign in with the site.** Assistants that support MCP sign-in find everything from the server URL (`/wp-json/pta-tools/v1/mcp`), send the person to the normal sign-in page (Microsoft sign-in included), and show a consent screen listing what the assistant will be able to do. Untick **Allow changes** for a read-only connection. Connections stay signed in for 30 days of use and can be revoked at any time.
- **Personal access tokens** for assistants that cannot sign in that way: named, with an expiry of up to a year, optionally read-only, shown once and stored only as a hash.
- **First tools:** who am I; list, read, create, update and trash pages and posts; list calendar events and run the Outlook sync (admins); list and read products and update them; list and read orders; list and create coupons; export a saved Selling > Reports report as a CSV download link. Admins can also see which modules are on.
- **Safeguards.** Accounts on the Azure AD User role can only read and update through AI connections, never delete or use admin tools, even though the role can delete in wp-admin (an admin setting can let them create). Shop managers keep every store tool but can only read and update pages and posts, not create or trash them, even though WooCommerce gives them editor capabilities (also a setting). Administrators keep full tools whatever other roles they have. Trashing a page needs the assistant to confirm with you first, and deleting only ever moves to the trash. Sign-in codes are only sent to approved assistant domains (Claude and ChatGPT to start with), so an app that names itself after a real assistant cannot collect them; when staff try an assistant that is not on the list, it waits under **PTA Tools > AI Connectors > Apps** for an admin to approve its domain with one click. Personal access tokens and desktop apps that sign in through localhost do not need this. Report download links work once and expire after 15 minutes. Every tool call is recorded in **PTA Tools > AI Connectors > Audit log** (kept 90 days by default), with secrets and long text left out.
- **Skill file.** Users > AI Connectors has a **Download skill file** button: a SKILL.md for this site with the server URL, how to connect each assistant, the rules, and every tool, marked with the ones you can use.
- **Admin page** (PTA Tools > AI Connectors): everyone's connections with Revoke, the audit log, registered apps, the tool list with what each needs, and assistant domains waiting for approval, settings for who can connect, approved assistant domains, the Entra and shop manager rules, token lifetimes, rate limit and browser origins.

### Changed

- The Calendar Sync **Sync now** button and the AI calendar sync tool run the same code.

## 3.147.195 — Reorder product fields by dragging

### Fixed

- **The move handles in Product Fields now work.** Drag a field by the handle on the left of its row to change the order fields appear in on the product page; the new order saves as soon as you drop the row.

## 3.147.194 — Order-only product fields, file-access hardening

### Added

- **Order (no profile) field scope.** Product Fields has a fourth scope next to Child, Parent and Family. Order fields show as plain inputs on the product page with no Child's Name picker, are never pre-filled from or saved to the buyer's profile (Save to user profile is turned off for them), and still honour Required, type, placeholder and dropdown options. They are checked on Add to cart, shown in the cart and at checkout, and saved to the order line like the other scopes. An Order field whose label mentions a child's name is not used to find or create a child.

### Fixed

- **Apostrophes in field labels.** Labels such as "Actor's Name" were saved as "Actor\'s Name". Field labels, placeholders, dropdown options and group names and descriptions are now saved as typed; re-save an affected field to clean up its label. Values customers type with an apostrophe (O'Brien) are no longer saved with a backslash either.

### Changed

- **Child profile data stays off pages without the picker.** The Child's Name picker still shows only when a field on the product uses Child scope; product pages that do not show it no longer carry the buyer's saved child details.
- **Plugin working files are kept private.** Logs and backup working files now live in private storage instead of alongside public files, and existing ones are moved there on the first request after the update. Set `AZURE_PLUGIN_PRIVATE_DIR` in `wp-config.php` to keep them in a folder of your choice outside the web root. The container image's web server also refuses these locations directly.
- **Logs no longer record full email addresses.** Addresses are shortened to the first letter and the domain (`j***@example.com`), including in logs carried over from earlier versions.

## 3.147.193 — Parent Sign In button

### Changed

- **Volunteer sign-up chooser:** the sign-in option now reads **Parent Sign In** and is a button styled like **Teen volunteer** and **Cancel**, instead of a plain link.

## 3.147.192 — Teen volunteer sign-ups

### Added

- **Allow Teen Volunteer signups** (per sign-up sheet, under Group Signups). On a sheet with it ticked, a signed-out visitor who clicks **Sign Up** can sign in as before or choose **Teen volunteer**. The teen form asks them to confirm they are 13 or older and have done (or will do) the LWSD volunteer training, plus an email address. A teen always signs up one person, even when group signups are on, and counts toward the activity's spaces straight away. The sheet shows them as "Teen volunteer".
- **Teen Volunteer accounts.** Each teen gets an account holding only their email: no name, no children, no profile fields, no sign-in, no newsletters (left out of All Users sends, list syncs, counts and the role picker). An email that already belongs to a regular account is asked to sign in instead.
- **Teen emails.** The confirmation and reminders give the time and location with a private **Cancel my sign-up** link instead of the calendar Subscribe button. The link opens a confirm page and the cancellation itself needs a button press, so mail scanners can't free a spot. Organizers get the usual sign-up and cancellation notices.
- **End-of-year deletion.** A daily check deletes teen accounts, and their past sign-ups, that have no shift in the current school year. After June 30 that is everyone without a shift booked for the new year.
- **Teen volunteer questions email** (Volunteer settings box). Shown in the training checkbox; the site admin email until set.

## 3.147.191 — Anti-spam no longer blocks joined-name email addresses

### Fixed

- **Real parents could be refused at registration** with "Your response could not be accepted". The gibberish check flagged any email address with two runs of three consonants, so addresses that join first and last names (`hendricksonbreanne@`, `andrewschmidt@`) were treated as bot-made. Email addresses are now flagged only for mixed-case gibberish or six or more consonants in a row. Usernames and throwaway-domain checks are unchanged, and every address from the June spam wave is still blocked.

## 3.147.190 — Ticket sponsors sidebar

### Added

- **Ticket sponsors widget area** (Appearance → Widgets). On a ticket product with **Has Sponsors** ticked in Ticket settings, its widgets replace the regular sidebar, keeping the theme's sidebar styling. The setting covers every performance of the product. Other pages keep the regular sidebar, and so does a ticked product while the sponsor area is empty.

## 3.147.189 — Full-width seat map with a section selector

### Changed

- **The seat map uses the full page width** below the product image and details. The date, performance chooser and legend stay beside the image.
- **Choose a section, then seats.** Buttons above the map (All sections, Front left, Front right, Left, Right) zoom to a section. On a phone, tapping a section on the map zooms in, and "‹ All sections" in the corner zooms back out. A block with hidden seat numbers counts as part of the section above it, so Row C goes with Front left or Front right.
- Zoom buttons sit below the map instead of over it. Seats no longer flash grey or keep a hover outline when tapped on a phone.

## 3.147.188 — Ticket performances as variations, cleaner seat map, 10-minute seat holds

### Added

- **One ticket product, several performances.** The Ticket product type is now a variable product. Add a variation per performance (for example Friday 7pm, Saturday 2pm), each with its own date, online sales close and linked event. The venue, sections, prices and extras are shared. The product page shows a performance chooser above the seat map. Ticket products without variations keep working as one performance.
- **Countdown for held seats.** A bar on the cart, the checkout and the extras step shows how long the seats are held. If the hold runs out on the cart page and the seats are still free, they are held again; if someone else took one, the seats are removed with an explanation.
- **"Hide seat numbers" for a section.** Tick it in the layout designer for a block that carries on from the one above, such as a row with an extra seat.

### Changed

- **Seat holds last a fixed 10 minutes** from "Add to cart". Revisiting the cart no longer extends them (it was 15 minutes, extended on every visit).
- **Seat map look.** Sections have no fill or title. Seats are outlined in the section colour, row letters use the same colour, and seat numbers sit above the first row. The legend shows each colour's price. Your choice is orange. Wheelchair and companion seats are called "ADA space" and "ADA companion seat".
- **Sections not on sale yet are greyed out**, without an "on sale" note.

## 3.147.187 — Door check-in from the PTSA Tools app

### Added

- **Ticket scanning in the PTSA Tools iPhone app.** New app endpoints under `ptsa/v1/tickets` list upcoming performances with sold and checked-in counts, return a performance's door list by seat, check in a scanned or typed code, and undo a check-in. Anyone who can sign in to the app can use them. Event Tickets must be turned on.

### Fixed

- **A ticket for another night is refused at the door.** Scanning in the app checks the ticket against the chosen performance and names the right night. "Already scanned" now says when and by whom, and a cancelled ticket says it was cancelled.

## 3.147.186 — Theater tickets: wheelchair spaces, cast & crew seats, extras, Apple Wallet

### Added

- **Angled, staggered seating with continuous numbering.** Seated sections can be rotated up to 45° and have alternate rows offset by half a seat. A section can start at any seat number, so seats run on across a centre aisle (left A1–A8, right A9–A16). Layouts can be exported to and imported from a JSON file.
- **Wheelchair spaces and companion seats.** Paint seats as Wheelchair or Companion. A wheelchair space next to a "no seat" is drawn two chairs wide. Until the release switch is on, companion seats can only be bought together with a wheelchair space.
- **Regular and ADA tickets.** Choosing a wheelchair space opens a short self-attestation; the buyer's confirmation and its time are saved on the order. Wheelchair spaces sell as ADA tickets, at the section price or a separate ADA price. The seat map shows Regular and ADA counts as seats are clicked on and off.
- **Sections that open later.** Each section can have an "Opens" date and time; until then buyers see when it goes on sale.
- **Online sales close at midnight before the performance**, or at a time set on the product.
- **Cast & crew seats assigned by hand.** Link a hidden product that families buy without choosing a seat, then use **Tickets → Assign seats** to paste each order's seats (for example "D4 Jane Smith"). Saving takes the seats off the map and creates tickets; tick "Email tickets" to send them. Cancelling the order frees the seats. The product can stop selling when the held rows open to everyone.
- **Extras after choosing seats.** Pick products to offer (flowers, stargrams, concessions) under a heading such as "Jazz up your theater experience". They appear after seats are added and again below the cart, with their product fields.
- **Apple Wallet passes.** Each ticket in the ticket email has an "Add to Apple Wallet" button. The pass shows the performance, row, seat, section and QR code. Upload the Pass Type ID certificate (.p12 from Keychain Access) under **Tickets → Settings**; the Pass Type ID and Team ID are read from it.

### Changed

- **Apple Pay and Google Pay only at checkout for tickets**, so buyers don't skip seat choice or the extras. Tick **Checkout** under the Stripe express checkout locations to offer them there.
- **Ticket products say "Choose seats"** in product lists and blocks, and link to the seat map.
- **The ticket email leaves out cancelled tickets** and lists seats in order.

### Security

- **The Wallet certificate is no longer saved under uploads.** It is kept in the database with its private key encrypted by the site's secret keys. Passes are made when downloaded through a signed link and never stored as files.

## 3.147.185 — PHP 8.4

### Security

- **The site image moves to PHP 8.4.27**, which fixes the two critical PHP remote code execution flaws disclosed on 21 October 2026 (CVE-2026-109618 and CVE-2026-109619). The previous image ran PHP 8.3.33 under Apache mod_php, the configuration where unauthenticated exploitation was demonstrated. WordPress core stays at 7.0.2.

### Changed

- **No PHP 8.4 deprecation notices.** CSV imports and exports pass their separator, enclosure and escape characters explicitly, so files read and write exactly as before. Backup restore checks a dropped database connection with a query instead of the deprecated `mysqli_ping()`.

## 3.147.184 — Seated event tickets

### Added

- **Event Tickets works end to end.** Turning on Event Tickets in PTA Tools now loads the module; before this the switch did nothing. Draw a seating plan once under **Tickets → Venues**, then sell each performance as a WooCommerce product of type Ticket that uses it.
- **Seating plan designer.** Add seated sections, a stage and labels, plus **Area (not sold)** blocks for things like a floor mat. Each seated section shows its seats as you set rows and seats per row; paint seats as accessible (♿) or no seat to leave gaps. Drag, resize, duplicate, nudge with the arrow keys, and zoom. Sections keep their identity when you rename or move them, so prices and sold seats stay attached.
- **Prices and limits per section.** On the product's **Seating & Prices** tab each section has its own price, a seat limit, an on-sale switch and who may buy (everyone or eligible families), with a count of seats already taken. **Release unsold accessible seats** opens accessible seats to anyone near the show; until then buyers confirm they need one.
- **Family-only sections.** Choose who counts as an eligible family: paste or upload a list of emails, and/or pick products (for example a cast or crew registration) bought since a date, matched by account or billing email. Set a per-family ticket limit. Families who aren't signed in see a sign-in link; others see the section as locked.
- **Seat map for buyers.** Buyers pick seats on a map that fits the screen, with zoom for phones (tapping a seat that is too small zooms in first). Seats show as available, taken, yours, accessible, locked or off sale. Sections without seat numbers use a − / + count. Optional or required names per ticket, and a per-order limit. Seats are held for 15 minutes while in the cart, become yours at checkout and are released if the order is cancelled, fails or is refunded. Other performances of the same show are linked at the top.
- **QR codes on tickets.** Each ticket gets a 10-character code and a QR code made on the site (no outside service). The ticket email shows the section, row and seat for every ticket in one message.
- **Check-in.** The check-in page accepts a scanned QR or a typed code, and a second scan of the same ticket is refused as already used.

## 3.147.183 — PTA Products three across in a sidebar

### Fixed

- **PTA Products cards fit a sidebar three across.** With Columns set to 3 or 4 the cards are compact (smaller title, price and button, tighter spacing), so three memberships sit side by side in the homepage sidebar instead of one huge card each. A sidebar on a phone keeps 3 across; only a very narrow space drops to one column, and 4 columns drop to 2 in narrow spaces. Columns now follow the width of the block rather than the screen.
- **Theme styles no longer reshape the cards.** In a sidebar the theme turned the button text dark grey on blue, dropped the last card's bottom border and padding, and added a 1em gap above and below each button. The cards now keep their own white button text, borders and spacing.

## 3.147.182 — PTA Products block

### Added

- **PTA Products block for sidebars and pages.** Add "PTA Products" from the Widgets category in the block or widget editor and set everything by clicking: pick a category from a dropdown, tick specific products from a searchable list (and put them in order), or both. A **Show input fields** switch decides what the cards do. Off: each card shows the image, name, price and a Select options / View product button that opens the product page, and nothing is added from the card. On: products with product fields show them on the card with Add to cart, as on the yearbook order page. Family memberships and products with options always open their page. Columns (1 for a sidebar, up to 4), image, price and button text are adjustable, and the editor shows a live preview. The same cards are available as `[pta-products category="membership" fields="off"]` (also `products="12,34"`, `columns`, `limit`, `image`, `price`, `button`). Existing product grids, including the yearbook order page, are unchanged.

## 3.147.181 — Breathing room around newsletter emails

### Changed

- **Newsletters keep 5px clear of the edge.** Every newsletter now has a 5px buffer inside the white email box, so headings and anything else that ran edge to edge no longer touch it, and 5px between the box and the screen edge on phones, where the box fills the width. It is one buffer around the whole email, not extra padding per section, so section spacing is unchanged; the dark footer sits inside it too. It is added when the email is sent (test sends, campaigns and order-rule emails), so existing and scheduled campaigns get it without editing, and the Review step preview shows it. A 600px-wide header image is sized to 590px so Outlook keeps the email at 600px.

## 3.147.180 — RSVP for more than one person

### Added

- **Bring guests with − and +.** The RSVP box on an event page shows − and + buttons around your name: tap + and it reads "Jamie +1", "Jamie +2" and so on, then tap **RSVP**. On event lists (`[up-next]`, `[azure_calendar_events]`, /events) tapping **RSVP** opens the same picker with **Confirm** and × to close; nothing is saved until Confirm. The RSVP is filed under the signed-in person (first name, else display name) and afterwards shows as "You're going: Jamie +1." on the event page and **Going ✓ +1** on lists. The picker never goes past the event's guest limit or the spaces left.

### Changed

- **Guests are allowed by default.** An event with the *Plus-guests allowed per RSVP* box left blank now allows up to 5 guests (it used to allow none). Enter 0 for events where people RSVP only for themselves. Capacity still counts guests.

## 3.147.179 — Automatic backups run, restorable database dumps, accurate backup widget

### Fixed

- **Automatic backups run.** "Run backups automatically" never scheduled anything: the scheduler was set up from inside WordPress's `init` step and hooked itself onto that same step, which WordPress does not run. The daily backup and the weekly cleanup are now scheduled on the first admin or cron request after the update.
- **Database dumps restore correctly.** When `mysqldump` was not available, the PHP export wrote a random 64-character code in place of every `%` (a side effect of WordPress's `esc_sql()`), so a restore would have corrupted URLs, CSS percentages and serialized settings. New dumps write real `%`, and restoring an older PHP dump turns the codes back into `%`. The container image now includes `mysqldump`, which takes a consistent snapshot in one transaction.
- **The Backup Status widget counts your backups.** It read activity-log entries that the backup job never writes, so it always said 0. It now reads the backup list, shows the last good backup even after a failure, and says when the next automatic backup is due (or that automatic backups are off or not yet scheduled).
- **Cleanup deletes whole backups.** Expired backups had only their manifest removed, leaving every archive behind in storage. Cleanup now removes all of a backup's files, keeps the row (and retries next week) if any file could not be deleted, and always keeps the three newest completed backups whatever their age. It no longer deletes activity-log history at the backup retention period; that housekeeping keeps 90 days.

## 3.147.178 — Bullets in sent newsletters, Pacific times on calendar hovers, RSVP on event lists

### Fixed

- **Bulleted and numbered lists show in sent newsletters (#17).** The CSS added at send time (for test sends and campaigns) set list items to `display: block`, which removes the bullet or number in Gmail and every other client that reads `<style>`. The editor never had that CSS, which is why drafts looked fine. List items now stay list items. Lists also get their bullet style and indent written inline, so clients that strip `<style>` keep them too. HTML saved by older versions is corrected when it is sent.
- **Calendar hover times are in Pacific time (#20).** The calendar took the time text from each event as it arrived and ignored its timezone. Outlook sends times in UTC when the site is set to UTC or to a plain offset such as UTC−7, so a 10 AM meeting showed "5:00pm" on hover. Times are now converted to the site timezone (Settings → General) before the calendar sees them. The hover text is written by the server in that timezone, and "today" follows the site clock, so all visitors see the same times wherever they are. All-day events and daylight-saving changes are covered. The `[azure_calendar_events]` list also formats times in the site timezone.
- **Subscribe on My Account → Signups (#21)** opens the same calendar-app chooser page as the reminder emails, instead of a bare `webcal://` link that Android browsers ignore.
- **`[up-next]` loads its styles.** The plugin loads `[up-next]` while the page is already rendering, after the point where it would add its stylesheet, so its Join buttons could appear unstyled. The styles now load in that case.

### Added

- **Donate after signing up (#18).** In the sign-up sheet editor, set *Donate after sign-up* to a donation page link, with optional button text and amounts (whole dollars, $5 to $100; the default is $5, $10, $25, $50, $100). Then tick **Ask to donate** on the options that should prompt. When someone signs up for one of them, a donate button and the amount buttons appear right away; the page reloads when they tap **Done**. A `[pta-donate]` page preselects the amount they tapped. It is off unless both are set: a sheet without a donation link, or without any option ticked, shows no donate button and sends no donate wording in any email. Signing up for several options already worked by signing up for each row; group sign-ups set how many people.
- **Sheet organizers hear about sign-ups and cancellations.** Whoever created a sign-up sheet now gets a short email when someone signs up, changes their group size or withdraws. It covers both the sheet and My Account → Signups. The email says who it was (with their email), which options and how many people, and links to the sheet in PTA Tools. Replying goes to the volunteer. No email is sent when the organizer signs themselves up, or when the sheet has no creator or the creator's account is gone or has no email. Edit the wording under Emails → Messages (*Sheet organizer: new sign-up* / *cancellation*).
- **Sign-ups CSV per sheet (#18).** The download button on each sheet in PTA Tools → Volunteer Sign up gives one row per person per option: activity, time, name, email, number of people, and sign-up time.
- **RSVP dashboard widget (#26).** The WP Dashboard has an **Event RSVPs** widget, and PTA Tools → RSVP shows the same cards above its table. There is one card per event with RSVP on, soonest first. Each card shows the date, time and status (drafts are marked), people vs capacity, the deadline, and the RSVPs (name, email, guests, time). Each card has links to the full RSVP list, the CSV export and the event editor. Past events are collapsed. Only people who can manage PTA Tools see it.
- **RSVP beside "Join meeting" on event lists (#29).** This covers `[up-next]`, `[azure_calendar_events]` cards and the /events list.
  - Signed in: an **RSVP** button, or **Going ✓** with **Cancel**. These use the same checks as the event page (duplicates, capacity, deadline).
  - Signed out: **Log in to RSVP**, which comes back to the same page.
  - **Full** and **RSVPs closed** show when they apply. Nothing shows when RSVP is off.
  - The button matches the Join button and goes full width on phones.
  - `[up-next]`'s cached HTML holds no one's RSVP; each visitor's state is filled in per page view. In a newsletter the slot is a plain **RSVP** link to the event page.
- **How-to video cards.** `[pta-video-gallery]` lays out `[pta-video src="…" poster="…" title="…"]description[/pta-video]` cards: the video with its thumbnail, a title and a short description. `[pta-team-only message="…"]` shows its content to administrators and PTSA team (Azure AD) users, and the optional message to everyone else. Used on FAQ → How To.
- **Forms warn when no confirmation goes out (#19).** A form's Settings tab now says when the person filling it in gets the on-screen message but no email, and how to send them a copy (`{submitter_email}`).

### Changed

- **Mobile header (#28).** Members now get a small blue star in a circle on the corner of their avatar, with the tooltip "PTSA member". It replaces the "PTSA" text mark and the "PTSA Member" pill in the header. The header account menu keeps the avatar, name and caret on one line, and a long name ends with "…" instead of wrapping. Phones get tighter spacing. Profiles and the directory keep the text pill.

## 3.147.177 — RSVP in previews, and a pointer for editors

### Fixed

- **Previewing a draft event now shows the RSVP box to editors.** Before, the box only appeared on published events, so an editor previewing a draft saw nothing and couldn't tell whether RSVP was set up. The preview shows the count and guest picker, with the RSVP button disabled and "Preview: members can RSVP once this event is published." Members and visitors still see nothing on drafts, and nobody can RSVP to a draft.

### Added

- **A note for editors when RSVP is off.** If an event doesn't take RSVPs, people who can edit it now see "Only editors see this: RSVP is off for this event…" where the RSVP box would be. It says where to turn RSVP on and links to the editor. Members and visitors see nothing.

### Where to find it

- **Module switch:** PTA Tools dashboard → Calendar card → *RSVP* switch, or PTA Tools → Scheduling & Events → RSVP.
- **Per-event setting:** the event editor's right-hand sidebar → *Event* tab → **RSVP** panel at the bottom, below Categories → **Enable RSVP**.

## 3.147.176 — Product fields on Product Collection cards

### Changed

- **Product Collection cards show the product's fields.** On a card for a product whose category or tag maps to product fields, the Add to cart button is replaced by those fields (for example Child Name, Grade and Teacher) and an **Add to cart** button. This is how the yearbook appears in *Recommended products* on the order page. Logged-in parents pick a saved child, and that child's details fill in.
- **The card add uses the same checks and cart data as the product page.**
  - With JavaScript, it posts to `?wc-ajax=azure_pf_add_to_cart`, which runs WooCommerce's add-to-cart validation and the plugin's cart-item fields.
  - Missing fields are listed under the card and nothing is added.
  - On success the item and its values appear in the cart, the mini-cart and the header cart count.
  - Without JavaScript the card posts as a normal form. Errors show under the card, and a successful add returns to the card.
- **Built for phones.** Inputs on the card are full width, 44px tall and 16px text, so iPhones don't zoom into them.
- **Unchanged from 3.147.175:**
  - Family membership and variable products keep the *Select options* link to their product page.
  - Classic loops, shortcodes and the JS product blocks keep linking to the product page.
  - A background add without the fields is still refused.
  - Express checkout stays hidden on product pages and appears on the cart and checkout.

### Upgrade note

- **3.147.175 never reached the live site.** The release was published, but the site kept running 3.147.174, so its yearbook button still added in the background and was refused. After releasing this version, install it on the site, then purge the Front Door cache for the order page, which is cached for 5 minutes.

## 3.147.175 — Product fields are always collected before add-to-cart

### Fixed

- **"Add to cart" in grids and blocks for products with product fields.** Previously these buttons added the item in the background, so the fields were never shown and the add was refused. This hit the yearbook in the *Recommended products* block on the order page. These buttons now say **Select options** and open the product page. This covers:
  - Product Collection and All Products blocks
  - legacy product grid blocks
  - `[products]` shortcodes
  - related products and shop archives
  - the Store API.

  Products without fields still add from the grid as before.
- **Refused adds go to the product page.** If an add-to-cart is ever refused because the fields are missing, for example an old `?add-to-cart=` link, the shopper goes to the product page with "“…” needs a few details first. Fill them in below, then add it to your cart." The notice now survives that redirect for guests with an empty cart. A Store API add gets the same message, pointing at the product page.

### Changed

- **Field groups can be assigned to product tags** as well as categories (Selling → Product Fields). A product shows a group's fields when any of its categories or tags is ticked.
- **Express checkout is unchanged:** Apple Pay, Google Pay and Amazon Pay stay hidden on product pages for products with required fields, now including products mapped by tag. They appear on the cart and checkout.

## 3.147.174 — Event RSVPs

### Before you upgrade

1. **Turn RSVP on.** It is a new sub-module under Scheduling & Events and starts off. Use the RSVP switch on the PTA Tools dashboard (Calendar card) or on PTA Tools → RSVP.
2. **New table `wp_azure_event_rsvps`.** It is created on the first admin, AJAX or cron request after the upgrade, or by the first visitor to an event page if that comes first. No existing data changes, and nothing needs to run by hand.
3. **Nothing is RSVP-enabled by default.** Each event needs *Enable RSVP* ticked in its editor.

### RSVP (new)

- **Event editor:** a new **RSVP** box on each event has *Enable RSVP*, an optional capacity (guests count toward it), an optional deadline, and how many plus-guests each person may bring (0–20). Without a deadline, RSVPs close when the event starts.
- **Event page:** signed-in people see an **RSVP** button, a guest picker when guests are allowed, and a count of spots taken. After they RSVP they see a **Cancel RSVP** button. Logged-out visitors are asked to log in and are brought back to the event. Full and closed events say so. `[event_rsvp id="…"]` shows the same box on any page.
- **Rules:** one RSVP per person per event, enforced by the database. The request needs a valid nonce and a signed-in account. A party is refused if it would exceed capacity, with the number of spaces left. People can cancel after the deadline. Someone who cancels can RSVP again.
- **Emails:** the confirmation email has the event title, date and time, location, description, party size, and the person's own https **Subscribe** link. A cancellation email is sent when they cancel. Both can be edited in Emails → Messages under *Events*.
- **Calendar feed:** RSVP'd events are added to the same private feed as volunteer shifts (`?pta_volunteer_ics=<token>`, offered by the `?pta_volunteer_subscribe=<token>` page). Each RSVP has a stable UID, so a subscribed calendar updates it in place. An event leaves the feed when the RSVP is cancelled, when the event is trashed or unpublished, or once it is over. A trashed event keeps its RSVPs, so Restore brings them back. Deleting an event permanently deletes its RSVPs.
- **The feed works without the Volunteer module.** With RSVP on and Volunteer off, the private feed and subscribe page are still served.
- **Admin:** PTA Tools → RSVP lists every RSVP-enabled event with people going, capacity, deadline and guests allowed. Each event has a list of RSVPs (name, email, guests and RSVP time, in site time) and a **CSV export** that neutralises spreadsheet formulas.

## 3.147.150 and earlier

Same notes as the GitHub release **[v3.147.150](https://github.com/jaburges/PTATools/releases/tag/v3.147.150)**.

Changes since v3.147.116. The version number in brackets is the build that first carried each change.

### Before you upgrade

1. **Forminator forms must be rebuilt.** Nothing is migrated. Rebuild each form in [Forms](Forms-Module) and set *Replaces old form* to its Forminator ID so existing pages keep working. Until then visitors see nothing where the old form was.
2. **Turn Forms on** from the PTA Tools dashboard. Its tables are added on the next page load.
3. **PTA Roles no longer has a Sign Up button** on role cards or the org chart. Use a form instead.
4. **Settings moved.** Calendar → Config is now System → Config, Selling → Rules is now System → Rules, Volunteer Sign up is its own screen, and Home Screen is split into Communications → Notifications and System → Mobile App. Old links redirect.
5. **Home-screen icon.** Set a Site Icon under Settings → General, or a generic icon is used. A site can supply its own with the `pta_home_screen_icon_file` filter. People who already pinned the site must remove and re-add it to see a new icon.
6. **Class race markers** are coloured tokens; no mascot images ship with the plugin. Use the `pta_class_race_runner_url` filter for your own.
7. **Giving levels.** Unsaved default level names change to Champion, Supporter and Friend. Save your own names to keep them.

### Forms (new)

- **Forms** is a new module under Communications that replaces the Forminator integration. It has a drag-and-drop builder with a live preview, and forms are embedded with `[pta_form id="…"]` or `[pta_form slug="…"]`. *(3.147.143)*
- **Field types:** heading, paragraph, text, email, phone, number, long text, dropdown, checkboxes, radio, date and consent. Fields can be full or half width. *(3.147.143)*
- **Form settings:**
  - Draft, open or closed status, an automatic close date and a closed message.
  - A success message or redirect page.
  - A signed-in-only option, a per-person limit and entry retention.
  - Form duplication. *(3.147.143)*
- **Spam protection** uses a hidden trap field, a minimum fill time, a rate limit and the site's sign-up spam check. Cloudflare Turnstile is optional per form. *(3.147.143, 3.147.145)*
- **Entries** have New, Read and Spam filters, a detail view and a formula-safe CSV export. Old entries are deleted daily after the retention period. *(3.147.143)*
- **Form themes** set colours, frame, header and footer. They can be copied from an `[up-next]` theme. *(3.147.143)*
- **Form submitted rules:** System → Rules has a *Form submitted* trigger with an optional "field equals value" condition. Recipients can be fixed addresses, `{submitter_email}` or `{field:name}`. Form emails live in Emails → Messages under *Forms*. *(3.147.144)*
- **Child, Grade and Teacher fields:** Child suggests the parent's children. Grade and Teacher use the class list. *Show only if* hides a field until another field has a given value. *(3.147.145)*
- **Replaces old form** lets a leftover `[forminator_form id="…"]` show the new form. *(3.147.145)*
- **Reply-To:** notification emails reply to the person who filled in the form. *(3.147.146)*
- **Send responses to:** this field on the Settings tab takes comma-separated addresses and `{submitter_email}`. Clearing it pauses the rule. Deleting a form deletes its rules; the emails are kept. *(3.147.148)*

### Parent registration (new)

- **Create a parent account from each response:** this form option creates a locked Parent account. The account gets the family, children and emergency contact from a *Children (repeating)* field and each field's *Save to the new account as* setting. *(3.147.149)*
- **Activation:** the parent gets an activation email with a 7-day link to WooCommerce's choose-a-password page. Accounts that are never activated are deleted after 8 days. *(3.147.149)*
- **Existing accounts:** an email that already has an account gets the normal thank-you message, so the form never reveals who is registered. The owner gets an *already registered* email, at most hourly. *(3.147.149)*
- **Register link:** a *Register a new parent account* link appears under the sign-in form once the page is chosen in Forms → Settings. *(3.147.149)*
- **Cleanup fix:** the first request after a plugin upgrade no longer fails partway through, so the daily cleanup of expired activation links is scheduled again. *(3.147.147)*

### Volunteer sign-up

- **Series Edit and Delete:** on a collapsed series row, Edit and Delete apply to every date, after a confirmation. Calendar events are never changed. *(3.147.118)*
- **Deleted events:** deleting an event, by sync or permanently, deletes its sign-up sheet, roles and signups. Each sync also removes sheets whose event is gone. *(3.147.132)*
- **Series warnings and Reconnect:** a series row warns when its Outlook series has no upcoming dates, or when some dates have no sheet. **Reconnect** previews how many sheets and signups change before applying. *(3.147.133)*
- **My Account → Signups:** groups start collapsed with the expand button on the left. Rows name the event before the role, and long names wrap. *(3.147.140, 3.147.141)*
- **Own screen:** Volunteer Sign up has its own admin screen instead of a Calendar tab. *(3.147.125)*

### Calendar and events

- **Spots filled:** `[azure_calendar_events include_signups="true"]` shows volunteer spots filled next to each event, coloured red, amber or green. *(3.147.117–3.147.120)*
- **Time zone:** month-view hover text and pop-ups show the time in the calendar's time zone, plus the location. *(3.147.131)*
- **Portrait images:** these are shown whole instead of cropped on lists, the archive and the event banner. *(3.147.134)*
- **Sync now:** the Calendar Sync dashboard widget has a **Sync now** button for admins. Manual syncs use the configured sync window. *(3.147.135)*
- **Outlook descriptions** keep links, line breaks, bold, italic and lists. Safe Links are unwrapped to the real address. *(3.147.136)*

### Upcoming events (`[up-next]`)

- **New theme options:** *Compact cards* and *Group events on the same day into one card*. *(3.147.129)*
- **Week spacing:** *Week gap* and *Week header size* settings no longer reset when a theme is saved. *(3.147.130)*
- **Footer links:** plain addresses in the footer become links. *(3.147.130)*
- **`show-location="true"`** moves the location onto the time line. *(3.147.131)*
- **`include-volunteer-spaces="true"`** keeps counts current on every page load. *(3.147.131)*

### Membership

- **GiveBacks Export:** writes one row per member, Parent 2 included. Columns are First Name, Last Name, Email, Phone Number, Member Type and School Year Ending. Donated memberships and duplicates are left out. *(3.147.137–3.147.139)*

### Checkout

- **Wallet buttons:** Apple Pay and Google Pay are hidden on the staff membership product page, because they skipped required product fields. Wallets still work from the cart. *(3.147.142)*

### Home screen

- **Pin bar and icon routes:** the add-to-home-screen bar shows reliably and has steps for Edge on iPhone. The icon is served from `/apple-touch-icon.png`, `/pta-icon-192.png` and `/pta-icon-512.png`. *(3.147.123–3.147.128)*
- **Site name:** the pin pop-up and notifications use the site's name. *(3.147.134)*

### Admin

- **Menu groups:** PTA Tools is grouped into Roles & Access, Scheduling & Events, Communications, Selling, Backup and System. Only the group you are in is expanded. See [Admin screens](Admin-Screens). *(3.147.125, 3.147.127)*
- **Renames:** Event Tickets is now Tickets, Backup is now Scheduled Backup, and System → Classes is now Class Count. *(3.147.125)*
- **Forminator removed:** the Forminator settings page and role-card sign-up are gone. Leftover `[forminator_form]` shortcodes no longer print as raw text. *(3.147.134)*

### Organization-neutral defaults (3.147.150)

- **`[giving-levels]`** is the new name for the suggested giving levels block. `[WAG]` and `[wag]` still work. `[Donation-progress]` uses `campaign="giving-levels"` by default.
- **Default names and heading:** default giving level names are Champion, Supporter and Friend. The default heading no longer names a fixed goal. Saved names are unchanged.
- **Product recognition:** giving-level products are also recognised by the `giving-levels` slug or a `GIVING-` SKU.
- **Home-screen icon:** the icon comes from the `pta_home_screen_icon_file` filter, then the WordPress Site Icon, then a generic icon.
- **Class race markers:** markers are coloured tokens. The `pta_class_race_runner_url` filter supplies per-lane images.
- **Clean-up:** organization-specific text was removed from placeholders, push fallbacks, comments and the role-description library. The release check now also scans JavaScript, CSS and JSON. Runtime log files are no longer in the repository.

---

### v3.147.116

Same notes as the GitHub release **[v3.147.116](https://github.com/jaburges/PTATools/releases/tag/v3.147.116)**.

Changes since v3.147.107.

### Home Screen push notifications

- **PTA Tools → Home Screen** is a new module. Turn it on from the main PTA Tools screen or from the Home Screen screen itself. Volunteer, Newsletter, Classes, Product Fields, Donations, and Auction can also be switched on from their own screens.
- **Show Pinning instructions** shows a small popup on phones that explains how to add the site to the home screen. Closing it keeps it closed. The popup stays hidden when the site is already opened from that icon.
- Notifications are a separate list. Each one has a title, message, optional link, and a send time. The audience is everyone who allowed notifications, parents of a grade, or parents of a teacher. A parent matches when any of their children match, and a mixed class such as 4/5 overlaps a child stored as 4 or as 5. A phone that was pinned while signed out is included only in an everyone notice.
- Delivery is Web Push, so the notice is written into the phone’s notification list. iPhone uses Apple’s web push service after the site is opened from the home-screen icon (iOS 16.4 or later). Android Chrome uses Google. No APNs certificate is required. See [Home Screen](Home-Screen-Module).
- **Send now** goes out while you are still on the admin page. A scheduled notice leaves on the next hourly site cron after the time you picked.

### Volunteer sign-up

- The account menu item is **Signups**, under Orders. Each opening is one row: name, date, time, colored slots, and a checkbox. Checked rows get a floating Sign up button. The activity name links to the event.
- Volunteer confirmation and reminder emails use the same HTML card as the other account emails, with a **Subscribe** button for that person’s calendar feed. The .ics file is no longer attached.

### Membership and the board

- A paid membership can list extra emails on the order, so a second account for the same person (such as a board address) is credited without buying membership again.
- The roles directory accepts `show-PTSA-memberships="false"` to hide the member pill on that view.

### Header

- Facebook and Instagram icons sit to the left of the cart.

### Classes

- **System → Classes** is the teacher list, including each class’s grade and size.

---

### v3.147.107

Same notes as the GitHub release **[v3.147.107](https://github.com/jaburges/PTATools/releases/tag/v3.147.107)**.

Changes since v3.147.103.

### Upcoming events

- `[up-next show-location="true"]` puts a join link at the top right of an online event. An in-person event shows its location there when it has one. Existing shortcodes stay as they were until you add the attribute.
- `[up-next include-volunteer-spaces="true"]` shows spots filled out of spots needed, such as 1/2, next to the title when that event has a volunteer signup. Red when nobody has signed up, yellow while spots remain, green when the signup is full.

### Volunteer sign-up

- The top of Volunteer Sign Up is a list of reminders. **Add reminder** appends another lead, such as 2 days and then 2 hours. One hourly sweep sends each reminder once, when the shift enters that window. A person who already received the old single reminder is not sent that same one again.
- Confirmation and reminder wording is edited under **Emails → Messages**. The reminder subject defaults to `{site_name} volunteering reminder`.

### Emails and site wording

- **Emails → Messages** holds the mail the plugin writes itself: volunteer confirmation and reminder, membership account, parent welcome, parent activation, Office 365 welcome, and backup notification. WooCommerce order mail stays in its own editors.
- Shipped copy uses the site name and settings. The default donation receipt no longer names one PTA or its EIN. A receipt paragraph already saved on the site is left as it was.

### Membership and classes

- The membership dashboard **Students** count is the sum of class sizes.
- Class sizes are edited under **System → Classes**.

---

### v3.147.103

Same notes as **[v3.147.103](https://github.com/jaburges/PTATools/releases/tag/v3.147.103)**. Changes since the wiki update on 9 September 2026.

### Calendar

- A `[azure_calendar]` embed that names one calendar `id` shows only that Outlook calendar. The month grid, the event list, and the subscribe link stay on that calendar. An embed with no `id` still shows every published event.
- Calendar mappings have a **Calendar name**. Outlook titles every mailbox calendar "Calendar", so Now and Next and other labels use this name (then the PTA category) instead.
- Several mailboxes can sync at once. Guest wallet checkout no longer opens before required membership fields are on the cart.

### Upcoming events and newsletter

- This week starts on Sunday for `[up-next]` and `[nl-now-next]`. Pass `week-start="monday"` to keep a Monday week.
- Both shortcodes accept `exclude-calendars`. The value can be the calendar’s display name, PTA category, or mapping. The shared Outlook title "Calendar" is ignored when more than one mapping uses it.
- Now and Next can set that exclude list from the newsletter block settings.
- Teams and Zoom links on Upcoming cards are a compact **Join** control on the time row.
- The newsletter designer’s phone preview, Section starter, block delete, and Settings selection behave on a narrow screen.

### Volunteer sign-up

- A recurring sheet copies onto every event in an Outlook series. Each date has its own sheet and its own signups. Cancelling or trashing the Outlook event takes that date’s sheet with it.
- The admin list groups a series into one row, collapsed. Expand it to edit a single date. One-off sheets stay as their own rows.
- The confirmation email names the event, the shift date, and the activity’s Pacific start and end time. It includes **Access Event Page** with a link to that event, where the volunteer can withdraw. A calendar invite is still attached.
- A reminder goes out about two hours before the shift. Subject: `{site_name} volunteering reminder`. One hourly sweep sends every due reminder. There is not a separate scheduled job per person.
- Azure AD users who can open PTA Tools can create, edit, and delete sign-up sheets.

### Donations and class competitions

- Donation orders on My Account have a **Receipt** download. The PDF uses the 501(c)(3) wording configured under Donations. Memberships and classes are left out of that wording.
- `[class-competition]` draws a class race. Lanes are classes, the track counts participating kids from Child Info, and the score comes from donation order lines rather than the analytics lookup. `enable_link` wraps the board in an http(s) URL.

### Membership

- `[parent-directory]` is limited to a logged-in account with a paid Family, Individual, or Staff membership for the current school year. Who is listed is unchanged: parents who opted in, member or not. Administrators can still open the page.
- Membership checkout creates the parent account before payment, and asks for email and password before Apple Pay, Google Pay, or Amazon Pay.

### Access

- The Azure AD User role includes `manage_options`, in addition to editor capabilities and PTA Tools access.
