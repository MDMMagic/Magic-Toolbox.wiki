# Unused

**Find clutter on a Jamf Pro server: unused packages, scripts, dock items and categories, profiles, apps and restricted software with no scope, disabled policies, smart groups and advanced searches with no criteria, and buildings, departments and network segments nothing refers to.** Optionally delete them, with an encrypted backup saved first.

## What it looks for

| Category | Found when… | On by default |
|---|---|:-:|
| **Packages** | The package isn't in any policy (enabled or disabled) or any patch policy | ✅ |
| **Scripts** | The script isn't in any policy (enabled or disabled) | ✅ |
| **Config Profiles** | A **macOS** profile has no targets: not All Computers, and no computers, computer groups, buildings or departments | ✅ |
| **Disabled Policies** | The policy is disabled | ✅ |
| **Smart Groups** | A computer smart group has **no criteria**, so it matches every computer. Slower on large servers | ⬜ |
| **Mac Advanced Searches** | An advanced computer search has no criteria | ✅ |
| **Mobile Advanced Searches** | An advanced mobile device search has no criteria | ✅ |
| **Mac Applications** | A Mac App Store app has no scope at all (see below) | ✅ |
| **Mobile Applications** | A mobile device app has no scope at all | ✅ |
| **Mac Dock Items** | The dock item isn't in any policy's Dock Items payload | ✅ |
| **Mac Restricted Software** | A restricted software title has no scope at all | ✅ |
| **Buildings** | No policy, patch policy, macOS configuration profile, Mac app, mobile app or restricted software title targets or excludes it | ⬜ |
| **Departments** | Same rule as buildings | ⬜ |
| **Categories** | No policy, macOS configuration profile, Mac app or mobile app uses it | ⬜ |
| **Network Segments** | No policy, patch policy, macOS configuration profile, Mac app or mobile app uses it as a limitation or exclusion, **and** its building or department isn't set to one that exists | ⬜ |

**No scope at all** means the item targets nothing, excludes nothing and has no limitations: no All Computers / All Mobile Devices / All Users, and no devices, groups, buildings, departments, users, user groups, network segments or iBeacons.

The four infrastructure categories (buildings, departments, categories, network segments) are off by default. Turning any of them on makes the scan read every policy, patch policy, profile and app to see what refers to them, so it takes longer.

## How to use it
1. **Target Jamf Pro**: connect to the server you want to audit.
2. **What to Scan**: switch categories on or off:
   - **Packages not assigned to any policy**
   - **Scripts not assigned to any policy**
   - **Configuration profiles with no scope**
   - **Disabled policies**
   - **Smart groups with no criteria**
   - Under **Apps, Searches & Dock Items**: **Mac advanced searches with no criteria**, **Mobile advanced searches with no criteria**, **Mac applications with no scope**, **Mobile applications with no scope**, **Dock items not linked**, **Restricted software not linked**
   - Under **Infrastructure**: **Buildings not linked**, **Departments not linked**, **Categories not linked**, **Network segments not linked**
3. Click **Check Permissions →**. The permission screen checks Read and Delete access for the categories you picked. Click **Continue →** (or **Proceed Anyway →**) to start the scan.

![Unused: choose what to scan](images/unused-setup.png)

   Each item is read one at a time, so large servers can take several minutes. There's no Abort button.
4. **Results**: pick a category on the left to see what was found. Categories you didn't scan show *"Not included in this scan"*.
   - **Copy List** copies the items as `[id] name` lines.
   - **Export HTML** asks where to save `Unused_<server>.html`, then opens it. It has a section for each scanned category, listing each item's name and ID. It uses your organisation name and logo if you've set them in [Preferences](Preferences#report-branding).

## Deleting items
1. Tick items (or **Select All**) in the current category.
2. Click **Delete Selected**. The *"Delete N Items?"* window warns that this *"will permanently delete the selected … from Jamf Pro. This action cannot be undone."*
3. Enter a **Backup passphrase**, then click **Delete**. **Delete** stays greyed out until you enter one. You'll need the passphrase to open the backup in [Restore](Restore), and **it can't be recovered if you lose it**.
4. **Save the backup.** Unused reads the full record of each selected item, then asks where to save the backup. The suggested name is `Unused_<Category>_Backup_<yyyyMMdd_HHmmss>.json`. Nothing is deleted until the backup is saved. If you cancel the save dialog, or the file can't be written, the delete is cancelled.

Items are then deleted one at a time. Delete works in every category.

If an item's record can't be read for the backup, it **isn't deleted**. It stays in the list and the message says how many were skipped.

**The backup file** is encrypted and laid out the same way as a [Wipe backup](Wipe#the-backup-file), so [Restore](Restore) can re-create the deleted items from it, with the passphrase. Restored items get new IDs.

> ⚠️ **Deletions are permanent.** Restore re-creates items as new objects; anything that referred to the old ones may need re-linking.
> - Treat the results as a **list to review, not a list to delete**. Check a sample in Jamf Pro before deleting.
> - Packages and scripts can be used in places Unused doesn't check, such as PreStage enrollments, App Installers, extension attributes, or scripts run outside policies.
> - If a policy or patch policy can't be read during the scan, it's skipped, so its packages and scripts may be listed as unused.
> - Profiles count as scoped if they have any target, exclusion or limitation, including users, user groups, network segments and iBeacons, the same check used for apps and restricted software.
> - **Buildings and departments:** computer and mobile device assignments aren't checked, and neither are network segments that point to them. A building or department used only by devices or segments can show up here.
> - **Categories:** only policies, macOS configuration profiles and apps are checked. Categories used only by packages, scripts, mobile device profiles, printers or other objects can show up here.
> - **Network segments:** restricted software scope isn't checked.

After deleting, a message shows how many items were deleted, how many failed and how many were skipped. Only deleted items are removed from the list. Failed and skipped items stay listed so you can try again or check them in Jamf Pro.

**Permissions:**
- Read (and Delete, if you'll delete) for each category you scan: Packages, Scripts, macOS Configuration Profiles, Policies, Smart Computer Groups, Advanced Computer Searches, Advanced Mobile Device Searches, Mac Applications, Mobile Device Applications, Dock Items, Restricted Software, Buildings, Departments, Categories and Network Segments. The permission screen only checks the categories you switched on.
- Some categories read other objects too, and those aren't checked on the permission screen:
  - Packages, scripts and dock items read every policy, so they need **Read Policies** even if **Disabled policies** is off. Packages also read patch policies.
  - Buildings, departments, categories and network segments read policies, macOS configuration profiles, Mac apps and mobile apps. Buildings, departments and network segments also read patch policies. Buildings and departments also read restricted software.
  - Network segments also read buildings and departments.
- If an object can't be read, it's skipped, and whatever it uses may be listed as unused.
