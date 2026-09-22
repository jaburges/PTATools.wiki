# Changelog

Same notes as the GitHub release **[v3.147.103](https://github.com/jaburges/PTATools/releases/tag/v3.147.103)**.

Changes since the wiki update on 9 September 2026 (admin screens documented at v3.147.79). This is the version running on the live site.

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
