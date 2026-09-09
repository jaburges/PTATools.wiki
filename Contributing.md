# Contributing Guide

Thank you for your interest in contributing to Microsoft WP! This guide will help you get started.

---

## 🤝 Ways to Contribute

### Report Bugs

Found a bug? Use our **[Bug Report template](https://github.com/jaburges/PTATools/issues/new?template=bug_report.yml)** which asks for:
- WordPress version and PHP version
- PTA Tools plugin version
- Module affected (SSO, Backup, Calendar, Emails, PTA Roles, OneDrive, Classes, Newsletter, Tickets, Auction, Product Fields, Donations, System)
- Steps to reproduce
- Expected vs actual behavior
- Screenshots or log output (check PTA Tools > System > Logs)

### Suggest Features

Have an idea? Use our **[Feature Request template](https://github.com/jaburges/PTATools/issues/new?template=feature_request.yml)** which asks for:
- Plugin version and module affected
- Problem or use case
- Proposed solution
- Alternatives considered

### Submit Code

Ready to code? Follow the process below.

### Improve Documentation

Documentation improvements are always welcome:
- Fix typos
- Clarify confusing sections
- Add examples
- Translate to other languages

---

## 🔧 Development Setup

### Prerequisites

- PHP 7.4+
- WordPress development environment
- Git
- Composer (for dependencies)
- Node.js (for asset building)

### Clone the Repository

```bash
# Fork the repo first, then clone your fork
git clone https://github.com/YOUR-USERNAME/PTATools.git

# Navigate to plugins directory
cd /path/to/wordpress/wp-content/plugins/

# Link or move the cloned repo
ln -s /path/to/PTATools/"Azure Plugin" "Azure Plugin"

# Plugin PHP tests stay in this repo. Do not add ios-app, salvage, or
# summer-placeholder — they are gitignored. The iOS app is a separate
# private repo: https://github.com/jaburges/PTA-Tools-iOSApp
```

### Install Dependencies

```bash
cd PTATools

# No external build tools required
# The plugin uses vanilla PHP, CSS, and jQuery
```

---

## 📝 Pull Request Process

### 1. Create a Branch

```bash
# Start from main branch
git checkout main
git pull origin main

# Create feature branch
git checkout -b feature/your-feature-name
# or
git checkout -b fix/your-bug-fix
```

### 2. Make Your Changes

- Write clean, documented code
- Follow existing code style
- Add comments for complex logic
- Test thoroughly

### 3. Commit Your Changes

```bash
# Stage changes
git add .

# Commit with clear message
git commit -m "Add feature: brief description"
# or
git commit -m "Fix: brief description of bug fixed"
```

### 4. Push and Create PR

```bash
# Push to your fork
git push origin feature/your-feature-name
```

Then:
1. Go to GitHub
2. Click "Compare & pull request"
3. Fill in the PR template
4. Submit for review

---

## 📋 Code Style Guidelines

### PHP

- Follow [WordPress Coding Standards](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/)
- Use meaningful variable names
- Document functions with PHPDoc

```php
/**
 * Brief description.
 *
 * Longer description if needed.
 *
 * @since 2.0.0
 *
 * @param string $param Description.
 * @return bool Description.
 */
public function example_function( $param ) {
    // Code here
}
```

### JavaScript

- Use ES6+ features
- Avoid jQuery when possible
- Use meaningful names

```javascript
/**
 * Brief description.
 *
 * @param {string} param - Description.
 * @returns {boolean} Description.
 */
function exampleFunction(param) {
    // Code here
}
```

### CSS

- Use BEM naming convention
- Avoid !important
- Mobile-first responsive

```css
/* Block */
.azure-calendar { }

/* Element */
.azure-calendar__header { }

/* Modifier */
.azure-calendar--compact { }
```

---

## 🧪 Testing

### Manual Testing

Before submitting PR:
1. Test on clean WordPress install
2. Test with required plugins (WooCommerce for selling modules; TEC is not required)
3. Test with PHP 7.4 and 8.0+
4. Test edge cases

### Test Checklist

- [ ] Works with latest WordPress
- [ ] Works with required plugins
- [ ] No PHP errors/warnings
- [ ] No JavaScript console errors
- [ ] Mobile responsive (if UI changes)
- [ ] Backward compatible

---

## 📁 Project Structure

```
Azure Plugin/
├── admin/                          # Admin page templates
│   ├── main-page.php               # Dashboard with module toggles
│   ├── selling-page.php            # Tabbed: Auction/Classes/Product Fields/Donations
│   ├── calendar-combined-page.php  # Tabbed: Embed/Sync/Upcoming
│   ├── system-page.php             # Tabbed: Logs/Schedules/Critical
│   ├── emails-page.php             # Tabbed: Logs/Settings
│   └── {module}-page.php           # Individual module pages
├── css/                            # Stylesheets
│   ├── admin-tabs.css              # Shared tab styling
│   └── {module}-frontend.css       # Frontend styles per module
├── includes/                       # PHP classes
│   ├── class-admin.php             # Admin menus, AJAX handlers
│   ├── class-settings.php          # Settings storage
│   ├── class-database.php          # All table creation (dbDelta)
│   ├── class-logger.php            # Logging system
│   └── class-{module}-module.php   # One singleton per module
├── js/                             # JavaScript files
├── azure-plugin.php                # Main plugin file, version, bootstrap
└── README.md
```

### Key Files

| File | Purpose |
|------|---------|
| `azure-plugin.php` | Main plugin file, version, module loading |
| `includes/class-admin.php` | Admin menus, AJAX handlers, module toggles |
| `includes/class-settings.php` | Settings storage (single wp_options row) |
| `includes/class-database.php` | All table creation via dbDelta() |
| `includes/class-logger.php` | Logging system with rotation |
| `includes/class-{module}-module.php` | Module class (singleton pattern) |

---

## 🏷️ Versioning

We use [Semantic Versioning](https://semver.org/):

- **MAJOR** (X.0.0): Breaking changes
- **MINOR** (0.X.0): New features, backward compatible
- **PATCH** (0.0.X): Bug fixes

---

## 📜 License

By contributing, you agree that your contributions will be licensed under the GPL v2 or later.

---

## 💬 Getting Help

- **Questions?** Open a discussion on GitHub
- **Stuck?** Check existing issues and PRs
- **Need review?** Tag maintainers in your PR

---

## 🙏 Thank You!

Every contribution helps make PTA Tools better. We appreciate your time and effort!

---

## Module Architecture

Each module follows the same pattern. When adding a new module:

1. **Class file** (`includes/class-{module}-module.php`): Singleton with `get_instance()`, hooks registered in constructor
2. **Admin page** (`admin/{module}-page.php`): Wrapped with `azure_tab_mode` check for tab compatibility
3. **Wire in `azure-plugin.php`**: Add file to include list, add `init_{module}_components()` method, call conditionally based on `enable_{module}` setting
4. **Register in `class-admin.php`**: Add to `$valid_modules` array for toggle support
5. **Dashboard toggle** (`admin/main-page.php`): Add checkbox in the appropriate module card
6. **Database tables** (`class-database.php`): Define via `dbDelta()` which runs on install and upgrade

## Issue Templates

We use structured GitHub issue templates. When creating an issue, you'll be guided to provide:

- **Bug Reports**: WordPress version, plugin version, PHP version, affected module, reproduction steps, expected/actual behavior, screenshots/logs
- **Feature Requests**: Plugin version, affected module, use case, proposed solution, priority

[Create an issue](https://github.com/jaburges/PTATools/issues/new/choose)


