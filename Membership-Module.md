# Membership Module

Track paid PTA memberships for the school year and show a public parent directory.

---

## Who can use it

**PTA Tools → Membership** is limited to Finance, shop manager, or administrator. The same gate applies to the REST summary used by the iOS Home widget.

---

## Admin screen

1. Open **PTA Tools → Membership**.
2. Review family vs individual counts for the current year.
3. Browse the member list.
4. **Export CSV** when you need a spreadsheet for the board or state PTA.

Membership is driven by WooCommerce membership products / orders — it is not a second user database.

---

## Front end

### `[parent-directory]` (alias `[Parent-directory]`)

Public or members-only directory of paid parent accounts (depending on how you place the page).

```
[parent-directory]
```

Put it on a page such as `/membership/` or `/directory/`.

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
