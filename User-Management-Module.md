# User Management

One PTA Tools surface for families, WordPress capabilities, and the header account menu. Added so sites can leave MemberPlus without losing those pieces.

---

## Enable

User Management loads with the plugin. Open **PTA Tools → User Management**.

---

## Family Hierarchy

**Tab: Family Hierarchy**

- See Parent 1 ↔ Parent 2 ↔ children.
- Search families.
- Data lives in `azure_connected_family` (and children profiles).

Use this when two adults share kids, or when checkout “children” fields need a canonical family.

---

## Role Editor

**Tab: Role Editor**

- Visual capability matrix for custom roles (Parent, Finance, etc.).
- Subscriber → Parent migration tool.

This is the same editor linked from PTA Roles.

---

## Account Menu

**Tab: Account Menu**

1. Assign a WordPress menu to the `pta-account-menu` theme location, **or**
2. Place a shortcode in the header.

| Shortcode | Purpose |
|-----------|---------|
| `[pta_user_dropdown]` | Compact account dropdown |
| `[user-account-dropdown]` / `[user-account-menu]` | Same family of header account UI |

Anonymous page cache: the shortcode renders a guest shell. If the visitor has the signed-in marker cookie, a small script asks `admin-ajax.php` for the real menu so a cached page never shows someone else’s name.

---

## Related

- [Admin screens](Admin-Screens)
- [PTA Roles Module](PTA-Roles-Module)
- [Membership Module](Membership-Module)
- [Product Fields Module](Product-Fields-Module)
