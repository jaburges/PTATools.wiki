# Changelog

Same notes as the GitHub release **[v3.147.116](https://github.com/jaburges/PTATools/releases/tag/v3.147.116)**.

Changes since v3.147.107. This is the version running on the live site.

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

Changes since v3.147.103. This is the version running on the live site.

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
- A reminder goes out about two hours before the shift. Subject: `Wilder PTSA volunteering reminder`. One hourly sweep sends every due reminder. There is not a separate scheduled job per person.
- Azure AD users who can open PTA Tools can create, edit, and delete sign-up sheets.

## Donations and class competitions

- Donation orders on My Account have a **Receipt** download. The PDF uses the 501(c)(3) wording configured under Donations. Memberships and classes are left out of that wording.
- `[class-competition]` draws a class race. Lanes are classes, the track counts participating kids from Child Info, and the score comes from donation order lines rather than the analytics lookup. `enable_link` wraps the board in an http(s) URL.

## Membership

- `[parent-directory]` is limited to a logged-in account with a paid Family, Individual, or Staff membership for the current school year. Who is listed is unchanged: parents who opted in, member or not. Administrators can still open the page.
- Membership checkout creates the parent account before payment, and asks for email and password before Apple Pay, Google Pay, or Amazon Pay.

## Access

- The Azure AD User role includes `manage_options`, in addition to editor capabilities and PTA Tools access.
