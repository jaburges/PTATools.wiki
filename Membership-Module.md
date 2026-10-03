# Membership Module

Track paid PTA memberships for the school year and show a public parent directory.

---

## Who can use it

**PTA Tools → Membership** is limited to Finance, shop manager, or administrator. The same gate applies to the REST summary used by the iOS Home widget.

---

## Admin screen

1. Open **PTA Tools → Membership**.
2. Review family vs individual counts for the current year. **Students** is the sum of class sizes from **System → Class Count**.
3. Browse the member list.
4. **Export CSV** when you need a spreadsheet for the board or state PTA.
5. **GiveBacks Export** writes the GiveBacks import format: First Name, Last Name, Email, Phone Number, Member Type, School Year Ending. There is one row per member, so a Family membership also exports Parent 2. Family and Individual are *Parent/Guardian*, Staff is *Faculty/Staff*. Donated memberships and duplicates are left out. The last word of a name is the last name.

Membership is driven by WooCommerce membership products / orders — it is not a second user database.

---

## Front end

### `[parent-directory]` (alias `[Parent-directory]`)

Directory of parents who opted in. Viewing the page requires a logged-in account with a paid Family, Individual, or Staff membership for the current school year. Who is listed does not change: a parent can appear without being a member if their opt-in is set. Administrators can open the page without a membership.

```
[parent-directory]
```

Put it on a page such as `/membership/` or `/directory/`.

Membership checkout creates the parent account before payment. Email and password are required before Apple Pay, Google Pay, or Amazon Pay.

---

## REST (board app / integrations)

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/wp-json/ptsa/v1/memberships/summary` | Counts + headline |
| GET | `/wp-json/ptsa/v1/memberships/members` | Member rows |

Requires an Entra bearer token and the same Finance / shop_manager / admin capability.

---

## Related

- [Admin screens](Admin-Screens)
- [User Management](User-Management-Module)
- [Donations Module](Donations-Module)
