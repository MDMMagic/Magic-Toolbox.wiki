# Unused

**Find clutter on a Jamf Pro server: packages and scripts not used by any policy, profiles with no scope, disabled policies, and smart groups with no criteria.** Optionally delete them.

## What it looks for

| Category | Found when… | On by default |
|---|---|:-:|
| **Packages** | The package isn't in any policy (enabled or disabled) or any patch policy | ✅ |
| **Scripts** | The script isn't in any policy | ✅ |
| **Config Profiles** | A **macOS** profile has no targets: not All Computers, and no computers, groups, buildings or departments | ✅ |
| **Disabled Policies** | The policy is disabled | ✅ |
| **Smart Groups** | A computer smart group has **no criteria**, so it matches every computer. Slower on large servers | ⬜ |

## How to use it
1. **Target Jamf Pro**: connect to the server you want to audit.
2. **What to Scan**: switch categories on or off.
3. Click **Start Scan**.

![Unused: choose what to scan](images/unused-setup.png)

   Each item is read one at a time, so large servers can take several minutes. There's no Abort button.
4. **Results**: pick a category on the left to see what was found.
   - **Copy List** copies the items as `[id] name` lines.
   - **Export HTML** saves `Unused_<server>.html` and opens it.

## Deleting items
1. Tick items (or **Select All**) in the current category.
2. Click **Delete Selected**, then confirm in the *"Delete N Items?"* dialog.

> ⚠️ **Deletions are permanent and there's no backup.** Unused doesn't save a copy first.
> - Treat the results as a **list to review, not a list to delete**. Check a sample in Jamf Pro before deleting.
> - Packages and scripts can be used in places Unused doesn't check, such as PreStage enrollments, App Installers, extension attributes, or scripts run outside policies.
> - If a policy can't be read during the scan, its packages and scripts may be listed as unused.
> - Profiles scoped **only** to users, user groups or network segments appear as unused.
> - If you need a safety net, back up first with [Downloader](Downloader) (scripts and profiles) or [Wipe's backup](Wipe#the-backup-file) (run Wipe, save the backup, then cancel at the confirm step).

After deleting, a message shows how many items were deleted and how many failed. Items that failed also disappear from the list, so click **Scan Again** (which returns to the setup screen) and run a new scan to see what's really left.

**Permissions:** Read (and Delete, if you'll delete) for Packages, Scripts, Policies, macOS Configuration Profiles and Smart Computer Groups.
