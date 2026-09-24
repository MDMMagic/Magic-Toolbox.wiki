# Wipe

**Back up a DEV or TEST Jamf Pro server, then delete the objects you choose, in an order that respects their dependencies.**

> 🛑 **For DEV and TEST servers only. Deletions are permanent.**
> Magic Toolbox can't tell a test server from a production one. Double-check the server name before you confirm. The only way back is [Restore](Restore), using the backup Wipe makes.

Use Wipe to reset a sandbox, clear out a lab tenant between training sessions, or remove leftovers after testing Clone.

## What can be wiped

Nothing is selected by default. Types are deleted in this order:

1. Advanced Computer Searches
2. Advanced Mobile Device Searches
3. Policies
4. macOS Config Profiles
5. iOS Config Profiles
6. Restricted Software
7. Computer Groups (smart and static)
8. Mobile Device Groups (smart and static)
9. Scripts
10. Computer EAs
11. Mobile Device EAs
12. Mac App Store Apps
13. Mobile Device Apps
14. Packages (the package records in Jamf Pro; files on your distribution point aren't touched)
15. Categories (*No category assigned* and *Unknown* are always skipped)
16. Computer Prestages
17. Mobile Device Prestages
18. Buildings
19. Departments
20. API Integrations
21. API Roles
22. App Installers
23. Jamf Pro Accounts (admin login accounts)
24. Jamf Users (the users in inventory, used for assignment and LDAP)

> ⚠️ Wiping **API Integrations** or **API Roles** can remove the API client Magic Toolbox itself is using. If that happens, later deletions fail.

> 🛡️ **Administrator lockout protection.** Wipe won't delete every enabled full-access administrator account. If your **Jamf Pro Accounts** selection would do that, or if every account is selected, a red warning appears and you can't continue until you untick at least one enabled administrator. Enabled administrators are marked **Admin** in the item list. An account counts as one when it has **Full Access**, the **Administrator** privilege set and is **Enabled**.
>
> Jamf Pro Accounts are listed in the backup by name only, not their full record, so [Restore](Restore) can't re-create them. Jamf Users are backed up in full.

## How to use it

### 1. Connect
Enter the server details. Three options are on this screen:
- **Skip backup**: turns off the backup. **Not recommended.** Without a backup nothing can be recovered.
- **Backup passphrase**: the backup file is encrypted with this passphrase (shown when **Skip backup** is off). You need it again to open the backup in [Restore](Restore). **It can't be recovered if you lose it.** If you leave it empty, Wipe stops before the backup and asks for one.
- **Retry passes** (1–10, default **5**): how many extra attempts Wipe makes at deletions that failed, usually because something else still depended on the object.

Click **Connect & Check Permissions**. Wipe checks **Read** and **Delete** for every type, then click **Continue →** (or **Proceed Anyway →** if some checks failed).

![Wipe: connect](images/wipe-connect.png)

### 2. Back up
Choose where to save the backup. The suggested name is `JamfWipe_Backup_<yyyyMMdd_HHmmss>.json`, for example `JamfWipe_Backup_20260922_141500.json`. If you cancel this dialog, you go back to the start. With **Skip backup** ticked there's no dialog and nothing is saved, but Wipe still scans the server.

Wipe then:
1. lists every object on the server
2. works out which objects depend on which (groups, policies, categories, scripts, packages, EAs and App Installers)
3. saves the **full configuration of every object** to the backup file, **not just the ones you'll delete**

![Wipe: creating the backup](images/wipe-backup.png)

### 3. Select what to wipe
- Tick a type to include all of it, or click **Choose…** (or the type's name) to pick individual items. In the item list, **Use All** selects every item of that type.
- **Select All** / **Select None** work across all types.
- Types that failed to load, or that you don't have access to, show **0** items.

![Wipe: select what to wipe](images/wipe-select.png)

**Dependency warnings** appear as you select, for example:
- *EA "OS Build" is used as a criterion by: Sonoma Macs*
- *Group "Pilot" is referenced in "member of" by: Pilot + IT*
- *Script "Rename Mac" is used by 3 policies: …*
- *Package "Chrome.pkg" is deployed by 2 policies: …*

**Auto-resolve** adds the groups that depend on your selection (groups that use a selected EA, or that refer to a selected group through *member of*), so the deletions don't fail. Click **Continue →** when you're ready.

![Wipe: choose individual items](images/wipe-choose-items.png)

### 4. Confirm: POINT OF NO RETURN
The confirmation screen shows:
- the **server**, the **total number of objects to delete**, and where the backup was saved
- every item to be deleted, by type. Items tagged **auto-added** were included by Wipe because they depend on something you selected:
  - groups that use a selected EA, or that refer to a selected group through *member of*
  - **policies scoped to a selected computer group**, including through exclusions or limitations
- **Related Items Detected**: other objects that block a deletion or use something you're deleting, for example a policy that runs a script you're removing, or an App Installer scoped to a group you're removing. **None of these are ticked.** Tick the ones you also want deleted.

Tick **"I understand this will permanently delete the selected objects and cannot be undone."**, then click **DELETE EVERYTHING SELECTED**. The button stays disabled until the box is ticked. **Cancel — Go Back** returns to the selection.

![Wipe: point of no return](images/wipe-confirm.png)

### 5. Wiping
Objects are deleted one at a time, in the order listed in [What can be wiped](#what-can-be-wiped). Deletions that fail are retried in later passes, up to the **Retry passes** limit. Retrying stops early if a pass deletes nothing new.

App Installers are deleted last. A computer group or category that an App Installer still uses fails on the first pass, then is retried once the App Installer has gone.

*No category assigned* and *Unknown* are never deleted. They're listed as **Skipped – Protected**.

**Abort Wipe** asks you to confirm, lets the current deletion finish, then stops and shows partial results.

### 6. Summary
The summary shows counts for **Deleted**, **Skipped** and **Failed**, and a table (Category, Object, Outcome) you can filter. Failed rows show the error from Jamf Pro.

**Export HTML** saves `WipeResults_<server>.html`. It has the totals, a section per type with each object's outcome (filter by **Deleted**, **Skipped** or **Failed**), and a warning if the wipe was aborted. It uses the organisation name and logo from [Preferences](Preferences#report-branding). **Done** takes you back to the start.

## The backup file
- Saved where you chose in step 2. Magic Toolbox doesn't keep another copy.
- **Encrypted** with the passphrase you entered in step 1 (AES-GCM). The file can't be read in a text editor, and [Restore](Restore) rejects it if the passphrase is wrong or the file has been changed.
- Once decrypted, it's JSON. It holds `createdAt` (the time of the backup, in UTC), `serverURL` and a list of `items`. Each item has its `category`, `id`, `name`, `endpoint`, `useProAPI` and a `payload`.
- The `payload` is the object's full record from Jamf Pro: Classic API XML for most types, and Jamf Pro API JSON for prestages, buildings, departments, API integrations and API roles.
- Contains the full configuration of every supported object on the server when the backup was taken, including script contents, extension attribute scripts and configuration profile payloads. It doesn't include the credentials you connected with.
- The key is derived from the passphrase with PBKDF2-HMAC-SHA256 (600,000 iterations), which slows down anyone trying to guess it. Use a long passphrase, and still keep the file somewhere safe.
- Can be used by [Restore](Restore) on the same server or a different one.
- **App Installers** are listed in the backup but can't be restored. Any object whose details couldn't be read during the backup is also saved without a payload, and can't be restored.

## Tips
- **Always keep the backup** until you're sure you don't need anything from it.
- When you select a computer group, Wipe also adds every policy scoped to it (including through exclusions and limitations) to the deletion. If you want to keep those policies, remove the group from their scope in Jamf Pro first.
- If some items still fail after all retry passes, the error in the results usually names what's blocking them. Delete or unscope that, then run Wipe again.

**Permissions:** see [Jamf API Permissions → Wipe](Jamf-API-Permissions#tools-that-change-jamf-pro).
