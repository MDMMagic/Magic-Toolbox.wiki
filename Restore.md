# Restore

**Re-create objects from a Wipe or Unused backup file on any Jamf Pro server.**

Restore is how you undo [Wipe](Wipe). You can also use it to copy a few objects from an old backup onto a different server.

> Restore only **creates** objects. It never updates or deletes anything. If an object with the same name already exists on the target, restoring it either creates a duplicate or fails, depending on the object type. Delete or rename the existing object first if you want the backup copy.

## How to use it

### 1. Open a backup
Click **Choose Backup File…** and pick a `JamfWipe_Backup_*.json` file made by [Wipe](Wipe), or an `Unused_*_Backup_*.json` file made by [Unused](Unused) before it deleted items. In **Enter Backup Passphrase**, type the passphrase used when the backup was made, then click **Decrypt & Continue**. A wrong passphrase, or a file that's been changed, shows *"Incorrect passphrase, or the backup file is corrupt or has been tampered with."*

Restore only opens encrypted backups. Backups saved as plain JSON by older versions of Magic Toolbox can't be opened.

The screen then shows when the backup was taken (in UTC), the server it came from, and how many items can be restored. If the file has no restorable items, Restore shows an error and doesn't continue. Restore only reads the backup file. It never changes it.

![Restore: open a backup file](images/restore-open-backup.png)

### 2. Connect
Connect to the **Target Jamf Pro** server where the items should be created, then click **Connect & Check Permissions**. This can be the original server or a different one. The permission screen checks **Read** and **Create** for each type in the backup. Click **Continue →** (or **Proceed Anyway →** if some checks failed), or **Back** to change the server.

### 3. Select
- Items are grouped by type, in alphabetical order. Use **All** / **None** for a type, or **Select All** / **Deselect All** for everything.
- **Nothing is selected by default.**
- Items shown as *(no payload)*, such as App Installers, can't be restored.

Click **Continue →**.

![Restore: select items](images/restore-select.png)

### 4. Confirm
The **Ready to Restore** screen shows how many items will be created and on which server. Tick **"I understand — proceed with restore"**, then click **Start Restore**.

### Restoring
While the restore runs, every selected item is listed by type. Each one shows as waiting, in progress, ✅ created or ❌ failed (with the error from Jamf Pro), so you can follow along as it goes.

### 5. Summary
The summary shows counts for **Created** and **Failed**. Each item shows **Created — ID: 123** with its new Jamf Pro ID, or the error message from Jamf Pro. **Restore Again** starts over.

## What can be restored
Advanced Computer and Mobile Device Searches, Policies, macOS and iOS Config Profiles, Restricted Software, Computer and Mobile Device Groups, Scripts, Computer and Mobile Device EAs, Mac App Store and Mobile Device Apps, Package records, Categories, Computer and Mobile Device Prestages, Buildings, Departments, API Integrations and API Roles.

## Important notes
- **Every restored object gets a new ID.** Anything that referred to the old ID may need re-linking.
- **Objects are restored in dependency order**, so the things other objects refer to are created first:

| Order | Types |
|---|---|
| 1 | Categories, Buildings, Departments, API Roles |
| 2 | Scripts, Packages, Computer and Mobile Device EAs, Restricted Software, Mac App Store and Mobile Device Apps, Jamf Pro Accounts, Jamf Users, API Integrations |
| 3 | Computer and Mobile Device Groups, Advanced Computer and Mobile Device Searches |
| 4 | Policies, macOS and iOS Config Profiles |
| 5 | Computer and Mobile Device Prestages |

  Within each step, items keep the order they have in the backup. If an item still fails because something it references doesn't exist yet (for example a group that refers to another group restored after it), **run Restore a second time and select only the failed items**.
- Items are sent to Jamf Pro as they were saved: Classic API XML for most types, and Jamf Pro API JSON for prestages, buildings, departments, API integrations and API roles.
- **API Integrations** get a **new Client ID and no secret**. Generate a new secret in Jamf Pro and update anything that used the old one.
- **Packages** are restored as package records only. Make sure the package files are on your distribution point.
- There's no Abort button once a restore has started, so select carefully.

**Permissions:** see [Jamf API Permissions → Restore](Jamf-API-Permissions#tools-that-change-jamf-pro).
