# Home Screen Module

Pin-to-home-screen instructions for every phone visitor, and a list of notifications that land in the phone’s notification list.

---

## Overview

| Feature | Description |
|---------|-------------|
| **Pin instructions** | A small popup on phones explains how to add the site to the home screen |
| **Notifications** | Title, message, optional link, and a send time |
| **Audience** | Everyone who allowed notifications, or parents of a grade or teacher |
| **Delivery** | Web Push into the phone’s notification list |

---

## Enable the module

1. **PTA Tools → Dashboard**, and turn **Home Screen** on.
2. Notifications are under **Communications → Notifications**. The popup setting is under **System → Mobile App**.

**Show Pinning instructions** is on by default once the module is on. The popup is for every phone visitor. Closing it keeps it closed on that browser. It stays hidden when the site is already opened from the home-screen icon.

### Home-screen icon

The icon is served from `/apple-touch-icon.png`, `/pta-icon-192.png` and `/pta-icon-512.png`. It is chosen in this order:

1. A file returned by the `pta_home_screen_icon_file` filter (receives the default path and the size: 180, 192 or 512).
2. The WordPress **Site Icon** (Settings → General), if its file is on this server.
3. A generic icon bundled with the plugin.

```php
add_filter('pta_home_screen_icon_file', function ($file, $size) {
    $own = WP_CONTENT_DIR . '/branding/icon-' . $size . '.png';
    return is_readable($own) ? $own : $file;
}, 10, 2);
```

Phones cache the icon when the site is pinned, so people who pinned it earlier must remove and re-add it to see a change.

---

## How a parent receives a notice

1. They add the site to their home screen and open it from that icon.
2. They tap **Allow notifications**. The browser asks its own push service for an address for that phone, and the site stores the address.
3. When a notice is sent, the site posts it to that address. The phone’s push service delivers it, and it appears in the notification list. Tapping it opens the link.

iPhone uses Apple’s web push service. That works from the home-screen icon on iOS 16.4 or later. Android Chrome uses Google. Firefox uses Mozilla. The site signs each send with a key it generates itself. No APNs certificate, Apple Developer account, or Firebase project is required.

A phone that allowed notifications while signed out can receive an **everyone** notice. A grade or teacher notice only includes parents who allowed notifications while signed in and who have a matching child. One matching child is enough. A mixed class such as 4/5 overlaps a child stored as 4 or as 5.

---

## Sending

**PTA Tools → Communications → Notifications** lists notifications.

- **Save draft** keeps it off the schedule.
- **Schedule** sends at the chosen time, on the next hourly site cron after that time.
- **Send now** starts delivery from the admin page.
- **Delete** removes the row.

Grades and teachers come from **System → Class Count**.
