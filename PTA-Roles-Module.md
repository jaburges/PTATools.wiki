# PTA Roles Module

Manage organizational roles, departments, and volunteer assignments with optional Microsoft 365 Groups synchronization.

---

## 📋 Overview

| Feature | Description |
|---------|-------------|
| Department Management | Organize by functional areas |
| Role Tracking | Define positions and requirements |
| User Assignments | Assign members to roles |
| O365 Groups Sync | Sync with Microsoft 365 Groups |
| Audit Logging | Track all changes |

---

## ⚙️ Configuration

### Location
**Azure Plugin → PTA Roles**

### Initial Setup

1. Enable the PTA module
2. Click **Reimport Default Tables**
   - Creates database tables
   - Imports sample departments/roles
3. Customize as needed

---

## 🏢 Department Management

### Creating Departments

1. Go to **PTA Roles** tab
2. Click **Add Department**
3. Fill in:
   - Department name
   - Description
   - VP assignment (optional)
4. Click **Save**

### Department Fields

| Field | Description |
|-------|-------------|
| **Name** | Department name (e.g., "Communications") |
| **Description** | Purpose of department |
| **VP** | Vice President/Lead |
| **Order** | Display order |

---

## 👔 Role Management

### Creating Roles

1. Select a department
2. Click **Add Role**
3. Fill in:
   - Role name
   - Description
   - Max occupants
   - Requirements
4. Click **Save**

### Role Fields

| Field | Description |
|-------|-------------|
| **Name** | Role title (e.g., "Newsletter Editor") |
| **Department** | Parent department |
| **Max Occupants** | Limit (0 = unlimited) |
| **Description** | Role responsibilities |
| **Requirements** | Skills/availability needed |

---

## 👥 User Assignments

### Assigning Users

1. Go to **PTA Roles**
2. Find the role
3. Click **Assign User**
4. Select WordPress user
5. Set as primary role (optional)
6. Click **Save**

### Assignment Options

| Option | Description |
|--------|-------------|
| **Primary Role** | User's main position |
| **Secondary Roles** | Additional responsibilities |
| **Start Date** | When assignment begins |
| **End Date** | When assignment ends |

---

## 🔄 O365 Groups Sync

### Location
**Azure Plugin → PTA Groups**

### Prerequisites
- Azure App Registration with `Group.ReadWrite.All` permission

### Setup

1. Click **Authenticate**
2. Complete Microsoft sign-in
3. Click **Fetch Groups**
4. Create mappings:
   - Map roles to groups
   - Map departments to groups
5. Click **Sync Now**

### Sync Behavior

- Users assigned to role → Added to mapped group
- Users removed from role → Removed from group
- Can be scheduled automatically

---

## 📝 Shortcodes

### Roles Directory

```
[pta-roles-directory]
```

Displays all roles with assignees.

**Attributes:**
| Attribute | Default | Description |
|-----------|---------|-------------|
| `department` | "all" | Filter by department |
| `columns` | "3" | Layout columns |
| `show_empty` | "true" | Show unfilled roles |

### Department Roles

```
[pta-department-roles department="communications"]
```

Shows roles in a specific department.

### Organization Chart

```
[pta-org-chart]
```

Visual organization hierarchy.

**Attributes:**
| Attribute | Default | Description |
|-----------|---------|-------------|
| `department` | "all" | Filter by department |
| `interactive` | "true" | Clickable nodes |

### Open Positions

```
[pta-open-positions]
```

Lists unfilled roles.

**Attributes:**
| Attribute | Default | Description |
|-----------|---------|-------------|
| `limit` | "10" | Max positions shown |
| `department` | "all" | Filter by department |

### Department VP

```
[pta-department-vp department="fundraising"]
```

Shows the VP for a department.

---

## 🛡️ Role Editor (v3.48+)

**Location:** `PTA Roles → Role Editor` (or via the "Role Editor" quick-action button)

Visually edit any WordPress role's capabilities, including custom roles created by the SSO module (e.g. `azuread` / "Azure AD User"). Perfect for fine-tuning what synced users are allowed to do in WordPress without writing any code.

### Features

- **Dropdown** lists every WP role. Azure-AD-synced roles (those with the `azure_ad_user` capability) are clearly labelled and flagged with a cloud chip.
- **Grouped capabilities** — caps are organized into collapsible sections:
  - Core & Administration
  - Users & Profiles
  - Posts / Pages / Media / Comments
  - Taxonomies & Links
  - Themes & Appearance, Plugins, Tools
  - WooCommerce (auto-detected)
  - The Events Calendar (auto-detected if still installed; not required by PTA Tools)
  - PTA Tools / Azure (auto-detected)
  - Other / Custom
- **Friendly labels** — core WP caps show plain-English descriptions alongside their slug.
- **Dangerous-cap badges** — sensitive capabilities like `activate_plugins`, `edit_files`, `unfiltered_html`, and `update_core` are visually flagged.
- **Toolbar actions**:
  - **Select all visible** / **Clear all** — bulk-toggle with an active filter
  - **Copy from...** — pull the full capability map from another role (Subscriber, Editor, etc.) and stage it for save
  - **Reset** — discard unsaved changes
  - **Filter** — live search across slug and friendly label
  - Sticky **Save Changes** button follows you down the page
- **Group "All"** toggle — turn every cap in a group on/off with one click.

### Safety

- The **Administrator** role is locked from edits to prevent accidental lockout (both in the UI and server-side).
- `azure_ad_user` marker is preserved automatically so roles stay identifiable as SSO-synced.
- A confirmation prompt appears before saving.
- All changes are written to the activity log.

### Typical workflow

1. SSO module creates an "Azure AD User" role when a user first signs in with Microsoft.
2. Open **PTA Roles → Role Editor** and select that role from the dropdown.
3. Start from the existing caps, or click **Copy from...** → choose `Editor` (or whatever baseline you want).
4. Toggle specific admin capabilities off (e.g. disable `edit_others_posts`, `delete_posts`) or on (e.g. enable `edit_shop_orders` for WooCommerce helpers).
5. Click **Save Changes**. The change takes effect immediately for every user in that role.

---

## 📊 Audit Log

All changes are logged:
- Role assignments
- User removals
- Role/department changes
- O365 sync operations
- **Role capability edits (v3.48+)**

View at: **PTA Roles → Audit Log**

---

## 📥 Import/Export

### CSV Import

1. Prepare CSV with columns:
   - department, role, max_occupants, description
2. Go to **PTA Roles → Import**
3. Upload file
4. Review and confirm

### CSV Export

1. Go to **PTA Roles → Export**
2. Click **Download CSV**
3. Opens in Excel/Sheets

---

## 🔧 Troubleshooting

### "Table doesn't exist"

1. Go to **PTA Roles**
2. Click **Reimport Default Tables**
3. Tables are created automatically

### "O365 sync failing"

1. Verify Group.ReadWrite.All permission
2. Check admin consent is granted
3. Ensure groups exist in M365

---

## ➡️ Related

- **[SSO Module](SSO-Module)** - Azure AD authentication
- **[Azure App Registration](Azure-App-Registration)** - Permissions setup


