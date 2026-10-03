# Changelog

Same notes as the GitHub release **[v3.147.150](https://github.com/jaburges/PTATools/releases/tag/v3.147.150)**.

Changes since v3.147.116. The version number in brackets is the build that first carried each change.

## Before you upgrade

1. **Forminator forms must be rebuilt.** Nothing is migrated. Rebuild each form in [Forms](Forms-Module) and set *Replaces old form* to its Forminator ID so existing pages keep working. Until then visitors see nothing where the old form was.
2. **Turn Forms on** from the PTA Tools dashboard. Its tables are added on the next page load.
3. **PTA Roles no longer has a Sign Up button** on role cards or the org chart. Use a form instead.
4. **Settings moved.** Calendar → Config is now System → Config, Selling → Rules is now System → Rules, Volunteer Sign up is its own screen, and Home Screen is split into Communications → Notifications and System → Mobile App. Old links redirect.
5. **Home-screen icon.** Set a Site Icon under Settings → General, or a generic icon is used. A site can supply its own with the `pta_home_screen_icon_file` filter. People who already pinned the site must remove and re-add it to see a new icon.
6. **Class race markers** are coloured tokens; no mascot images ship with the plugin. Use the `pta_class_race_runner_url` filter for your own.
7. **Giving levels.** Unsaved default level names change to Champion, Supporter and Friend. Save your own names to keep them.

## Forms (new)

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

## Parent registration (new)

- **Create a parent account from each response:** this form option creates a locked Parent account. The account gets the family, children and emergency contact from a *Children (repeating)* field and each field's *Save to the new account as* setting. *(3.147.149)*
- **Activation:** the parent gets an activation email with a 7-day link to WooCommerce's choose-a-password page. Accounts that are never activated are deleted after 8 days. *(3.147.149)*
- **Existing accounts:** an email that already has an account gets the normal thank-you message, so the form never reveals who is registered. The owner gets an *already registered* email, at most hourly. *(3.147.149)*
- **Register link:** a *Register a new parent account* link appears under the sign-in form once the page is chosen in Forms → Settings. *(3.147.149)*
- **Cleanup fix:** the first request after a plugin upgrade no longer fails partway through, so the daily cleanup of expired activation links is scheduled again. *(3.147.147)*

## Volunteer sign-up

- **Series Edit and Delete:** on a collapsed series row, Edit and Delete apply to every date, after a confirmation. Calendar events are never changed. *(3.147.118)*
- **Deleted events:** deleting an event, by sync or permanently, deletes its sign-up sheet, roles and signups. Each sync also removes sheets whose event is gone. *(3.147.132)*
- **Series warnings and Reconnect:** a series row warns when its Outlook series has no upcoming dates, or when some dates have no sheet. **Reconnect** previews how many sheets and signups change before applying. *(3.147.133)*
- **My Account → Signups:** groups start collapsed with the expand button on the left. Rows name the event before the role, and long names wrap. *(3.147.140, 3.147.141)*
- **Own screen:** Volunteer Sign up has its own admin screen instead of a Calendar tab. *(3.147.125)*

## Calendar and events

- **Spots filled:** `[azure_calendar_events include_signups="true"]` shows volunteer spots filled next to each event, coloured red, amber or green. *(3.147.117–3.147.120)*
- **Time zone:** month-view hover text and pop-ups show the time in the calendar's time zone, plus the location. *(3.147.131)*
- **Portrait images:** these are shown whole instead of cropped on lists, the archive and the event banner. *(3.147.134)*
- **Sync now:** the Calendar Sync dashboard widget has a **Sync now** button for admins. Manual syncs use the configured sync window. *(3.147.135)*
- **Outlook descriptions** keep links, line breaks, bold, italic and lists. Safe Links are unwrapped to the real address. *(3.147.136)*

## Upcoming events (`[up-next]`)

- **New theme options:** *Compact cards* and *Group events on the same day into one card*. *(3.147.129)*
- **Week spacing:** *Week gap* and *Week header size* settings no longer reset when a theme is saved. *(3.147.130)*
- **Footer links:** plain addresses in the footer become links. *(3.147.130)*
- **`show-location="true"`** moves the location onto the time line. *(3.147.131)*
- **`include-volunteer-spaces="true"`** keeps counts current on every page load. *(3.147.131)*

## Membership

- **GiveBacks Export:** writes one row per member, Parent 2 included. Columns are First Name, Last Name, Email, Phone Number, Member Type and School Year Ending. Donated memberships and duplicates are left out. *(3.147.137–3.147.139)*

## Checkout

- **Wallet buttons:** Apple Pay and Google Pay are hidden on the staff membership product page, because they skipped required product fields. Wallets still work from the cart. *(3.147.142)*

## Home screen

- **Pin bar and icon routes:** the add-to-home-screen bar shows reliably and has steps for Edge on iPhone. The icon is served from `/apple-touch-icon.png`, `/pta-icon-192.png` and `/pta-icon-512.png`. *(3.147.123–3.147.128)*
- **Site name:** the pin pop-up and notifications use the site's name. *(3.147.134)*

## Admin

- **Menu groups:** PTA Tools is grouped into Roles & Access, Scheduling & Events, Communications, Selling, Backup and System. Only the group you are in is expanded. See [Admin screens](Admin-Screens). *(3.147.125, 3.147.127)*
- **Renames:** Event Tickets is now Tickets, Backup is now Scheduled Backup, and System → Classes is now Class Count. *(3.147.125)*
- **Forminator removed:** the Forminator settings page and role-card sign-up are gone. Leftover `[forminator_form]` shortcodes no longer print as raw text. *(3.147.134)*

## Organization-neutral defaults (3.147.150)

- **`[giving-levels]`** is the new name for the suggested giving levels block. `[WAG]` and `[wag]` still work. `[Donation-progress]` uses `campaign="giving-levels"` by default.
- **Default names and heading:** default giving level names are Champion, Supporter and Friend. The default heading no longer names a fixed goal. Saved names are unchanged.
- **Product recognition:** giving-level products are also recognised by the `giving-levels` slug or a `GIVING-` SKU.
- **Home-screen icon:** the icon comes from the `pta_home_screen_icon_file` filter, then the WordPress Site Icon, then a generic icon.
- **Class race markers:** markers are coloured tokens. The `pta_class_race_runner_url` filter supplies per-lane images.
- **Clean-up:** organization-specific text was removed from placeholders, push fallbacks, comments and the role-description library. The release check now also scans JavaScript, CSS and JSON. Runtime log files are no longer in the repository.

---

## v3.147.116

Same notes as the GitHub release **[v3.147.116](https://github.com/jaburges/PTATools/releases/tag/v3.147.116)**.

Changes since v3.147.107.

## Home Screen push notifications

- **PTA Tools → Home Screen** is a new module. Turn it on from the main PTA Tools screen or from the Home Screen screen itself. Volunteer, Newsletter, Classes, Product Fields, Donations, and Auction can also be switched on from their own screens.
- **Show Pinning instructions** shows a small popup on phones that explains how to add the site to the home screen. Closing it keeps it closed. The popup stays hidden when the site is already opened from that icon.
- Notifications are a separate list. Each one has a title, message, optional link, and a send time. The audience is everyone who allowed notifications, parents of a grade, or parents of a teacher. A parent matches when any of their children match, and a mixed class such as 4/5 overlaps a child stored as 4 or as 5. A phone that was pinned while signed out is included only in an everyone notice.
- Delivery is Web Push, so the notice is written into the phone’s notification list. iPhone uses Apple’s web push service after the site is opened from the home-screen icon (iOS 16.4 or later). Android Chrome uses Google. No APNs certificate is required. See [Home Screen](Home-Screen-Module).
- **Send now** goes out while you are still on the admin page. A scheduled notice leaves on the next hourly site cron after the time you picked.

## Volunteer sign-up

- The account menu item is **Signups**, under Orders. Each opening is one row: name, date, time, colored slots, and a checkbox. Checked rows get a floating Sign up button. The activity name links to the event.
- Volunteer confirmation and reminder emails use the same HTML card as the other account emails, with a **Subscribe** button for that person’s calendar feed. The .ics file is no longer attached.

## Membership and the board

- A paid membership can list extra emails on the order, so a second account for the same person (such as a board address) is credited without buying membership again.
- The roles directory accepts `show-PTSA-memberships="false"` to hide the member pill on that view.

## Header

- Facebook and Instagram icons sit to the left of the cart.

## Classes

- **System → Classes** is the teacher list, including each class’s grade and size.

---

## v3.147.107

Same notes as the GitHub release **[v3.147.107](https://github.com/jaburges/PTATools/releases/tag/v3.147.107)**.

Changes since v3.147.103.

## Upcoming events

- `[up-next show-location="true"]` puts a join link at the top right of an online event. An in-person event shows its location there when it has one. Existing shortcodes stay as they were until you add the attribute.
- `[up-next include-volunteer-spaces="true"]` shows spots filled out of spots needed, such as 1/2, next to the title when that event has a volunteer signup. Red when nobody has signed up, yellow while spots remain, green when the signup is full.

## Volunteer sign-up

- The top of Volunteer Sign Up is a list of reminders. **Add reminder** appends another lead, such as 2 days and then 2 hours. One hourly sweep sends each reminder once, when the shift enters that window. A person who already received the old single reminder is not sent that same one again.
- Confirmation and reminder wording is edited under **Emails → Messages**. The reminder subject defaults to `{site_name} volunteering reminder`.

## Emails and site wording

- **Emails → Messages** holds the mail the plugin writes itself: volunteer confirmation and reminder, membership account, parent welcome, parent activation, Office 365 welcome, and backup notification. WooCommerce order mail stays in its own editors.
- Shipped copy uses the site name and settings. The default donation receipt no longer names one PTA or its EIN. A receipt paragraph already saved on the site is left as it was.

## Membership and classes

- The membership dashboard **Students** count is the sum of class sizes.
- Class sizes are edited under **System → Classes**.

---

## v3.147.103

Same notes as **[v3.147.103](https://github.com/jaburges/PTATools/releases/tag/v3.147.103)**. Changes since the wiki update on 9 September 2026.

## Calendar

- A `[azure_calendar]` embed that names one calendar `id` shows only that Outlook calendar. The month grid, the event list, and the subscribe link stay on that calendar. An embed with no `id` still shows every published event.
- Calendar mappings have a **Calendar name**. Outlook titles every mailbox calendar "Calendar", so Now and Next and other labels use this name (then the PTA category) instead.
- Several mailboxes can sync at once. Guest wallet checkout no longer opens before required membership fields are on the cart.

## Upcoming events and newsletter

- This week starts on Sunday for `[up-next]` and `[nl-now-next]`. Pass `week-start="monday"` to keep a Monday week.
- Both shortcodes accept `exclude-calendars`. The value can be the calendar’s display name, PTA category, or mapping. The shared Outlook title "Calendar" is ignored when more than one mapping uses it.
- Now and Next can set that exclude list from the newsletter block settings.
- Teams and Zoom links on Upcoming cards are a compact **Join** control on the time row.
- The newsletter designer’s phone preview, Section starter, block delete, and Settings selection behave on a narrow screen.

## Volunteer sign-up

- A recurring sheet copies onto every event in an Outlook series. Each date has its own sheet and its own signups. Cancelling or trashing the Outlook event takes that date’s sheet with it.
- The admin list groups a series into one row, collapsed. Expand it to edit a single date. One-off sheets stay as their own rows.
- The confirmation email names the event, the shift date, and the activity’s Pacific start and end time. It includes **Access Event Page** with a link to that event, where the volunteer can withdraw. A calendar invite is still attached.
- A reminder goes out about two hours before the shift. Subject: `{site_name} volunteering reminder`. One hourly sweep sends every due reminder. There is not a separate scheduled job per person.
- Azure AD users who can open PTA Tools can create, edit, and delete sign-up sheets.

## Donations and class competitions

- Donation orders on My Account have a **Receipt** download. The PDF uses the 501(c)(3) wording configured under Donations. Memberships and classes are left out of that wording.
- `[class-competition]` draws a class race. Lanes are classes, the track counts participating kids from Child Info, and the score comes from donation order lines rather than the analytics lookup. `enable_link` wraps the board in an http(s) URL.

## Membership

- `[parent-directory]` is limited to a logged-in account with a paid Family, Individual, or Staff membership for the current school year. Who is listed is unchanged: parents who opted in, member or not. Administrators can still open the page.
- Membership checkout creates the parent account before payment, and asks for email and password before Apple Pay, Google Pay, or Amazon Pay.

## Access

- The Azure AD User role includes `manage_options`, in addition to editor capabilities and PTA Tools access.
