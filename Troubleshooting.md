# Troubleshooting Guide

Solutions to common issues with Microsoft PTA plugin.

---

## 🔍 General Debugging

### Enable Debug Mode

Add to `wp-config.php`:

```php
define('WP_DEBUG', true);
define('WP_DEBUG_LOG', true);
define('WP_DEBUG_DISPLAY', false);
```

### View Plugin Logs

Go to **Azure Plugin → System Logs** to view:
- Error messages
- API responses
- Sync results
- Authentication issues

### Clear Caches

1. Clear browser cache
2. Clear WordPress caches:
   - Object cache
   - Page cache
   - Transient cache

---

## 🧙 Setup Wizard Issues

### Setup Wizard Not Appearing

**Symptoms:** No wizard on first install

**Solutions:**
1. Go to **Azure Plugin → System Logs → Danger Zone**
2. Click **Reset Setup Wizard**
3. Click the "Start Setup Wizard" link that appears

### Re-run Setup Wizard

To test or re-configure initial settings:
1. Go to **Azure Plugin → System Logs**
2. Scroll to **Danger Zone** section
3. Click **Reset Setup Wizard**
4. Navigate to the wizard from the main menu

### Dashboard Widgets Not Showing

**Symptoms:** Module stats not on WordPress dashboard

**Solutions:**
1. Verify modules are enabled in Azure Plugin settings
2. Check user has `manage_options` capability (admin)
3. Clear WordPress cache
4. Check Screen Options on dashboard (top right)

---

## 🔐 Authentication Issues

### "Invalid redirect URI"

**Symptoms:** Error after Microsoft sign-in

**Solutions:**
1. Check redirect URI in Azure matches exactly:
   ```
   https://yoursite.com/wp-admin/admin-ajax.php?action=azure_sso_callback
   ```
2. Verify HTTPS vs HTTP
3. Check for trailing slashes
4. Ensure domain matches exactly (www vs non-www)

### "Consent required"

**Symptoms:** Permission error during auth

**Solutions:**
1. Go to Azure → API permissions
2. Click "Grant admin consent"
3. Verify green checkmarks on all permissions

### "Token expired"

**Symptoms:** Features stop working after a while

**Solutions:**
1. Re-authenticate in module settings
2. Check token refresh is working
3. Verify Azure AD session policies

### "Invalid client secret"

**Symptoms:** Connection test fails

**Solutions:**
1. Client secrets expire (max 24 months)
2. Create new secret in Azure
3. Update in WordPress settings

---

## 📅 Calendar Issues

### "No calendars found"

**Symptoms:** Empty calendar list after auth

**Solutions:**
1. Verify delegate access to shared mailbox:
   - Check in Microsoft 365 Admin
   - User must have "Full Access" or "Send As"
2. Click "Refresh Calendars"
3. Check `Calendars.Read` permission granted

### "Events not showing"

**Symptoms:** Calendar displays but no events

**Solutions:**
1. Check date range settings
2. Verify events exist in Outlook
3. Clear calendar cache
4. Check timezone settings

### "Wrong timezone"

**Symptoms:** Events show at wrong times

**Solutions:**
1. Set timezone in shortcode:
   ```
   [azure_calendar timezone="America/Los_Angeles"]
   ```
2. Update default timezone in settings
3. Check WordPress timezone (Settings → General)
4. Verify Outlook event timezones

---

## 💾 Backup Issues

### "Backup stuck at X%"

**Symptoms:** Progress stops, never completes

**Solutions:**
1. Increase PHP limits:
   ```php
   // wp-config.php
   define('WP_MEMORY_LIMIT', '512M');
   ini_set('max_execution_time', 600);
   ```
2. Exclude large directories
3. Try backing up one component at a time
4. Check Azure Storage connectivity

### "Storage connection failed"

**Symptoms:** Can't connect to Azure Storage

**Solutions:**
1. Verify account name (no .blob.core.windows.net)
2. Check access key is correct (Key, not connection string)
3. Verify container name has no special characters
4. Check firewall settings on storage account

### "Restoration failed"

**Symptoms:** Can't restore from backup

**Solutions:**
1. Verify backup file exists in Azure
2. Check file permissions on server
3. Ensure sufficient disk space
4. Try partial restoration

---

## 📧 Email Issues

### "Email not sending"

**Symptoms:** Emails fail silently

**Solutions:**
1. Check Email Logs for errors
2. Verify `Mail.Send` permission
3. Test with simple recipient
4. Check sender email is valid M365 mailbox

### "Emails going to spam"

**Symptoms:** Deliverability issues

**Solutions:**
1. Verify SPF record includes Microsoft
2. Check DKIM is configured
3. Use organizational domain
4. Avoid spam trigger words

---

## 👥 PTA/Roles Issues

### "Table doesn't exist"

**Symptoms:** Database errors in PTA module

**Solutions:**
1. Go to **Azure Plugin → PTA Roles**
2. Click **Reimport Default Tables**
3. Tables are created automatically

### "O365 Groups not syncing"

**Symptoms:** Group membership not updating

**Solutions:**
1. Check `Group.ReadWrite.All` permission
2. Grant admin consent
3. Verify group exists in M365
4. Check sync logs for errors

---

## 🛒 Classes Issues

### "Add to Cart not showing"

**Symptoms:** No purchase button on class products

**Solutions:**
1. Ensure product is published (not draft)
2. Verify stock/spots available
3. Check price is set (fixed) or variable pricing enabled
4. Flush permalinks (Settings → Permalinks → Save)

### "Events not creating"

**Symptoms:** TEC events not generated

**Solutions:**
1. Verify The Events Calendar is active
2. Check all schedule fields are complete
3. Ensure dates are in the future
4. Save product (not auto-draft)

### "Provider taxonomy error"

**Symptoms:** "Invalid Taxonomy" message

**Solutions:**
1. Ensure Classes module is enabled
2. Flush permalinks
3. Deactivate/reactivate plugin

---

## 🔨 Auction Issues

### "Bid UI Not Showing on Product Page"

**Symptoms:** Auction product only shows the image and title, no bid form

**Solutions:**
1. Ensure **Auction** module is enabled in Main Settings
2. Set a **Starting Bid** in the product's Auction tab
3. Check the product type is set to "Auction" in WooCommerce
4. Flush permalinks (Settings > Permalinks > Save)

---

## 🙋 Volunteer Sign Up Issues

### "Sign-Up Sheet Not Displaying"

**Symptoms:** Shortcode shows nothing on the page

**Solutions:**
1. Enable **Volunteer Sign Up** under Calendar on Main Settings
2. Verify the sheet ID in the shortcode: `[volunteer_signup id="1"]`
3. Ensure the sheet status is "Open"

### "TEC Events Not in Dropdown"

**Symptoms:** No events shown when creating a sheet

**Solutions:**
1. Ensure **The Events Calendar** plugin is active
2. Events must be published and have a future start date

---

## 💝 Donations Issues

### "Campaign Save Failed (400)"

**Symptoms:** Creating or editing a campaign shows "Save failed: 400"

**Solutions:**
1. Enable the **Donations** module under Selling on Main Settings
2. Reload the page after enabling — the AJAX handlers register on page load

---

## 🎨 UI / Display Issues

### "Icons misaligned in admin tabs or buttons"

**Symptoms:** Dashicons appear above or below text in tab bars or action buttons

**Solutions:**
1. Update to v3.46+ which fixes icon alignment in flex containers
2. Clear browser cache to reload CSS

### "Donation shortcode buttons have invisible text"

**Symptoms:** Amount buttons appear as colored blocks with no visible label

**Solutions:**
1. Update to v3.46+ which sets explicit text color on donation buttons
2. This is caused by themes that override default button colors — the fix ensures buttons always have visible dark text

### "Calendar Sync enable toggle won't stay on"

**Symptoms:** Clicking the big enable toggle at the top of the Calendar Sync page visually flips but reverts or doesn't save

**Solutions:**
1. Update to v3.48+ — the toggle was using a class that had no JavaScript handler bound, so clicks were never persisted. It now uses the universal module-toggle handler that every other module uses.
2. Also fixed in v3.48: the sub-toggle under "Calendar" on the main settings page now correctly flips only its own state instead of re-colouring the whole card.

### "Calendar Sync: Authenticate Calendar button never appears"

**Symptoms:** You've saved your M365 email and mailbox email but the "Authenticate Calendar" button never shows up

**Solutions:**
1. Update to v3.48+ — the button was gated on an undefined template variable (`$tec_calendar_email`) that was impossible to ever be non-empty. It now appears correctly once both M365 and mailbox emails are saved.

### "Calendar Sync AJAX fails with 'Invalid nonce' or 'Email is required'"

**Symptoms:** Save Settings or Authenticate Calendar returns an error even with correct input

**Solutions:**
1. Update to v3.48+ — fixed two bugs: (a) the `azureTecAdmin` nonce was being generated with one action but verified with another; (b) the authorize AJAX read `$_POST['email']` while the JS sent `user_email`.

### "Calendar Sync 'Save Settings' does nothing"

**Symptoms:** Entering emails and clicking Save Settings shows no error but nothing actually saves; Authenticate Calendar button never appears even after Save.

**Solutions:**
1. Update to v3.49+ — the `azure_save_tec_calendar_email`, `azure_tec_calendar_authorize` and `azure_tec_calendar_check_auth` AJAX actions were registered in **two** classes (`class-admin.php` and `class-tec-integration-ajax.php`). WordPress fires them in registration order and `wp_send_json_*()` calls `wp_die()`, so the first handler won every time. The duplicates have been removed and `Azure_TEC_Integration_Ajax` is now always instantiated in admin so its handlers fire immediately after toggling the module on.

### "PTA Roles module toggle won't save / keeps reverting"

**Symptoms:** Toggling "PTA Roles Manager" on the main PTA Tools page or on the PTA Roles page visually flips but reverts on reload, or the module stays in the previous state.

**Solutions:**
1. Update to v3.50+ — same root-cause pattern as the v3.49 Calendar Sync fix. The PTA Roles page had its own `.pta-module-toggle` class + inline AJAX handler, and the main page had a *second* `.module-toggle` inline handler that duplicated the one in `admin.js`. On disable, one of the duplicate AJAX calls could fire its `fail` path and revert the checkbox even though the save itself succeeded. v3.50 unifies everything onto the standard `class="module-toggle" data-module="pta"` pattern and lets `admin.js` be the single source of truth for the AJAX save.

---

## 🔧 Performance Issues

### "Slow page loads"

**Symptoms:** Pages with plugin content load slowly

**Solutions:**
1. Enable caching (plugin caches API responses)
2. Increase cache duration in settings
3. Use page caching plugin
4. Limit API requests per page

### "Memory exhausted"

**Symptoms:** Fatal error about memory

**Solutions:**
```php
// wp-config.php
define('WP_MEMORY_LIMIT', '512M');
define('WP_MAX_MEMORY_LIMIT', '512M');
```

### "Timeout errors"

**Symptoms:** Operations fail with timeout

**Solutions:**
```php
// wp-config.php or php.ini
ini_set('max_execution_time', 300);
```

---

## 🔄 Sync Issues

### "Duplicate events"

**Symptoms:** Same event appears multiple times

**Solutions:**
1. Check for manually created duplicates
2. Use "Outlook wins" conflict resolution
3. Review sync mapping configuration

### "Sync never completes"

**Symptoms:** Sync runs but doesn't finish

**Solutions:**
1. Reduce lookahead/lookback days
2. Check for API rate limiting
3. Run sync in off-peak hours

---

## 📱 SSO Issues

### "Infinite redirect loop"

**Symptoms:** Browser keeps redirecting

**Solutions:**
1. Check redirect URI matches exactly
2. Disable "Require SSO" temporarily
3. Clear browser cookies
4. Verify user exists or auto-create is enabled

### "User not created"

**Symptoms:** SSO works but no WP user

**Solutions:**
1. Enable "Auto Create Users"
2. Check `User.Read` permission
3. Verify email claim is present
4. Check logs for creation errors

---

## 💡 Still Stuck?

### Check Logs

1. WordPress debug log: `/wp-content/debug.log`
2. Plugin logs: **Azure Plugin → System Logs**
3. Browser console: F12 → Console tab

### Gather Information

When reporting issues, include:
- WordPress version
- PHP version
- Plugin version
- Error messages
- Steps to reproduce

### Get Help

- [Open an issue](https://github.com/jamieburgess/microsoft-wp/issues)
- Include all relevant details
- Share sanitized logs (remove credentials!)

---

## ➡️ Related

- **[Advanced Configuration](Advanced-Configuration)** - Power user settings
- **[Development](Development)** - Debug techniques


