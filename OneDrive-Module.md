# OneDrive Media Module

> **Status: Partial — not fully tested.**  
> The module is implemented (Graph auth, SharePoint/OneDrive browse, upload, import/sync, Repair Missing Media), but end-to-end sync and restore workflows have **not** been fully QA’d. Treat results as experimental until verified on your site.

Store WordPress media in **OneDrive** or **SharePoint**, with optional cloud serving and tools to re-pull files after a backup restore.

---

## Maturity

| Area | State |
|------|--------|
| OAuth / Graph auth | Implemented |
| OneDrive + SharePoint library browse | Implemented |
| Upload from WordPress → cloud | Implemented |
| Import / sync into Media Library | Implemented — **not fully tested** |
| Repair Missing Media | Implemented — **not fully tested** |
| Auto-sync cron | Implemented — **not fully tested** |
| Production confidence | **Low–medium** until you validate on staging |

---

## Overview

| Feature | Description |
|---------|-------------|
| Storage backends | OneDrive or SharePoint document library |
| Year-based folders | Organize under a base folder by year |
| Sync / Import | Pull cloud files into the WP media library |
| Repair Missing Media | Re-download mapped files missing locally (post-restore) |
| Sharing / CDN URLs | Anonymous or org sharing links; serve via attachment URL filters |
| Local copies | Optional keep-local vs cloud-oriented serving |

This is **not** only a “file picker in the editor.” Primary use is **media library storage + sync**, including backup/restore recovery paths.

---

## Requirements

- Azure App Registration with Microsoft Graph file permissions, typically:
  - `Files.Read.All` / `Files.ReadWrite.All` (Delegated)
  - `Sites.Read.All` (SharePoint)
- Module enabled under **PTA Tools → OneDrive Media**

---

## Configuration

### Location
**PTA Tools → OneDrive Media**

### Setup

1. Enable the module.
2. Authenticate with a Microsoft 365 account that can access the target drive.
3. Choose **OneDrive** or **SharePoint**, then browse site → drive → base folder.
4. Optionally enable year-based folders / auto-sync schedule.
5. Run **Sync / Import** on a small folder first and verify Media Library results before relying on it in production.

### After backup restore

Backups often **exclude** media binaries (SharePoint/OneDrive as source of truth). After restore:

1. Confirm OneDrive auth still works.
2. Prefer **Repair Missing Media** for attachments that already have mappings.
3. Use full sync/import only if mappings are missing — and verify counts.

---

## Troubleshooting

| Symptom | Check |
|---------|--------|
| Auth fails | Graph permissions + admin consent; redirect URI |
| Empty browse | Wrong site/drive; account lacks access |
| Sync incomplete / unexpected | Expected while module is not fully tested — capture logs, retry small batches |
| Missing files after restore | Repair Missing Media; confirm mappings exist |

Enable module debug under **PTA Tools → Main Settings → Debug Mode** if diagnosing.

---

## Related

- [Backup Module](Backup-Module) — media often excluded; sync after restore
- [Azure App Registration](Azure-App-Registration) — file permissions
