# Forms

Build sign-up, interest and information forms in WordPress and embed them anywhere with `[pta_form]`. Responses are stored as entries, can be exported to CSV, and can send email through the same rules engine as orders. A form can also create a parent account from each response.

Forms replaces the old Forminator integration. Forminator is not needed and its PTA settings are gone.

---

## Turn it on

The module is off by default. Turn on **Forms** from the PTA Tools dashboard. It appears under **PTA Tools → Communications → Forms**, and its database tables are created on the first page load after you turn it on.

---

## Build a form

**Forms → Add new form** opens the builder. The left side is the form as visitors will see it; the right side edits the selected field.

| Tab | Use it to |
|-----|-----------|
| **Build** | Add fields by clicking or dragging them onto the form. Reorder by dragging. |
| **Settings** | Status, who can fill it in, emails, limits, retention, theme and registration. |
| **Preview** | See the form exactly as it renders on the site. |

**Save form**, then **Copy shortcode** and paste it into any page:

```
[pta_form id="3"]
[pta_form slug="register-parent"]
[pta_form id="3" theme="compact"]
```

The form's script and styles load only on pages that use it.

### Field types

| Type | Notes |
|------|-------|
| Heading, Paragraph | Text between fields; nothing is stored. |
| Text, Email, Phone, Number, Long text, Date | Standard inputs. Email and phone are validated. |
| Dropdown, Checkboxes, Radio buttons | One option per line. |
| Consent | A single checkbox that must be ticked. |
| Child | Suggests the signed-in parent's children; anyone can type a name. |
| Grade, Teacher | Dropdowns built from **System → Class Count**. |
| Children (repeating) | Up to 10 children (default 6), each with name, grade and teacher. Used by registration. |

Every field has a label, optional help text, required, and full or half width. Name and email fields can be filled in automatically for signed-in members.

**Show only if** makes a field appear only when another field has a given value. A hidden field is never required and is not saved.

### Settings tab

| Setting | What it does |
|---------|--------------|
| **Status** | *Draft* (editors only), *Open*, or *Closed*. |
| **Close automatically** | Closes the form at a date and time in the site time zone. |
| **Closed message** | Shown instead of the form when it is closed. Leave empty to show nothing. |
| **Send responses to** | Comma-separated addresses that get each response. `{submitter_email}` sends the person a copy. See [Emails](#emails). |
| **Submit button** / **Success message** / **Redirect to** | What happens after a response is sent. |
| **Who can fill it in** | Anyone, or only signed-in members. |
| **Limit per person** | Maximum responses per signed-in member or email. |
| **Keep entries for** | Days to keep entries (default 365). Older ones are deleted daily; 0 keeps them forever. |
| **Spam check** | Adds Cloudflare Turnstile to this form (needs keys in Forms → Settings). |
| **Theme** | Colours, frame, header and footer from the Themes tab. |
| **Slug** | Lets you use `[pta_form slug="…"]`. |
| **Replaces old form** | A Forminator form ID. Pages that still contain `[forminator_form id="…"]` with that ID show this form instead. |
| **Create a parent account from each response** | See [Parent registration](#parent-registration). |

---

## Spam protection

Every form has a hidden trap field, a minimum time to fill it in, a per-visitor rate limit, and the site's sign-up spam check. Turnstile is optional per form. Add the **Site key** and **Secret key** under **Forms → Settings → Cloudflare Turnstile**, then tick **Spam check** on the forms that need it.

---

## Entries

**Forms → Entries** on each form lists responses with *New*, *Read* and *Spam* filters. Open an entry to see every answer, mark it as spam, or delete it. **Export CSV** downloads the filtered list. Cells that a spreadsheet would treat as formulas are escaped.

---

## Emails

**Send responses to** is the quickest way to get responses by email. It edits the form's own rule in **System → Rules**, which sends a notification with every answer. Reply-To is set to the person who filled in the form, so replying goes straight to them. Clearing the field pauses that rule rather than deleting it.

For anything more specific, add a rule in **System → Rules** with the trigger **Form submitted**:

- Optionally limit it to responses where a field equals a value (for example *Grade* is *K*).
- Send to fixed addresses, `{submitter_email}`, or `{field:name}`.
- Pick an email from **Emails → Messages**, or **+ Create new email**. Form emails appear in the *Forms* group there.

Tokens available in form emails: `{form_title}`, `{field:name}`, `{all_fields}`, `{submitted_at}`, `{entry_link}`, `{site_name}`.

Deleting a form deletes its rules. The emails stay in Emails → Messages.

---

## Parent registration

A form with **Create a parent account from each response** turned on registers a new parent:

1. The visitor fills in the form. It must have first name, last name, email and a **Children (repeating)** field; the builder shows a checklist until it does. Use **Save to the new account as** on each field to choose where the answer is stored (phone, address, emergency contact, and so on).
2. The plugin creates a locked Parent account and saves the family and children where Family Info and checkout read them.
3. The parent gets an activation email. The link lasts 7 days and opens WooCommerce's *choose a password* page, so there are no temporary passwords and no admin approval.
4. Accounts that are not activated within 8 days are deleted by the daily cleanup.

Privacy and abuse protection:

- If the email already has an account, the visitor sees the normal thank-you message, so the form never reveals who is registered. The account owner gets an *already registered* email, at most once an hour.
- Signed-in visitors are told they are already signed in. Addresses on the organization's Microsoft 365 domain are told to use Microsoft sign-in.

Under **Forms → Settings → Parent registration**, pick the page that holds the form. A *New here? Register a new parent account* link then appears under the My Account and wp-login sign-in forms.

Nobody is notified of new registrations unless **Send responses to** is filled in on the form. Both registration emails can be edited under **Emails → Messages → Accounts**.

---

## Moving off Forminator

Forminator forms are not migrated automatically. For each one:

1. Rebuild it in Forms.
2. Set **Replaces old form** to the Forminator form ID, so pages that still contain the old shortcode show the new form.
3. Fill in **Send responses to**, or add a rule in System → Rules.

Until a form is rebuilt, visitors see nothing where the old form was; editors see a notice.

---

## Related

- [Shortcode Reference](Shortcode-Reference)
- [Email Module](Email-Module)
- [Membership Module](Membership-Module)
- [Admin screens](Admin-Screens)
