# Restore

**Re-create objects from a Wipe backup file on any Jamf Pro server.**

Restore is how you undo [Wipe](Wipe). You can also use it to copy a few objects from an old backup onto a different server.

> Restore only **creates** objects. It never updates or deletes anything. If an object with the same name already exists on the target, restoring it either creates a duplicate or fails, depending on the object type. Delete or rename the existing object first if you want the backup copy.

## How to use it

### 1. Open a backup
Click **Choose Backup File…** and pick a `JamfWipe_Backup_*.json` file made by [Wipe](Wipe). The screen shows when the backup was taken, the server it came from, and how many items can be restored.

![Restore: open a backup file](images/restore-open-backup.png)

### 2. Connect
Connect to the **Target Jamf Pro** server where the items should be created. This can be the original server or a different one. Restore goes straight to selection without showing a permission summary, so make sure the account has **Read** and **Create** for each type in the backup.

### 3. Select
- Items are grouped by type. Use **All** / **None** for a type, or **Select All** / **Deselect All** for everything.
- **Nothing is selected by default.**
- Items shown as *(no payload)*, such as App Installers, can't be restored.

![Restore: select items](images/restore-select.png)

### 4. Confirm
Review the count, tick **"I understand — proceed with restore"**, then click **Start Restore**.

### 5. Summary
Each item shows **Created — ID: 123** with its new Jamf Pro ID, or the error message from Jamf Pro. **Restore Again** starts over.

## What can be restored
Advanced Computer and Mobile Device Searches, Policies, macOS and iOS Config Profiles, Restricted Software, Computer and Mobile Device Groups, Scripts, Computer and Mobile Device EAs, Mac App Store and Mobile Device Apps, Package records, Categories, Computer and Mobile Device Prestages, Buildings, Departments, API Integrations and API Roles.

## Important notes
- **Every restored object gets a new ID.** Anything that referred to the old ID may need re-linking.
- **Order matters.** Objects are created in the order they appear in the backup, which can put a policy before the script or category it uses. If some items fail because something they reference doesn't exist yet, **run Restore a second time and select only the failed items**. By then their dependencies will exist.
- **API Integrations** get a **new Client ID and no secret**. Generate a new secret in Jamf Pro and update anything that used the old one.
- **Packages** are restored as package records only. Make sure the package files are on your distribution point.
- There's no Abort button once a restore has started, so select carefully.

**Permissions:** see [Jamf API Permissions → Restore](Jamf-API-Permissions#tools-that-change-jamf-pro).
