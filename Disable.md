# Disable

**Switch things off on a Jamf Pro server without deleting them: disable policies, Jamf Pro accounts and App Installers, and remove the scope from profiles, restricted software and apps.**

> ⚠️ **Disable changes your server straight away.** Nothing is deleted, and there's no backup. To undo a change, re-enable the item or scope it again by hand in Jamf Pro.

Use Disable when you want something to stop taking effect but may want it back later, for example before a clean-up, while you investigate a problem policy, or to lock out old admin accounts. If you want objects gone for good, use [Wipe](Wipe) instead.

## What can be disabled

| Type | What Disable does |
|---|---|
| **Policies** | Turns the policy off (**Enabled** unticked) |
| **Jamf Pro Accounts** | Sets the admin login account to **Disabled** |
| **macOS Config Profiles** | Removes all scope |
| **iOS Config Profiles** | Removes all scope |
| **Restricted Software** | Removes all scope |
| **Mac App Store Apps** | Removes all scope |
| **Mobile Device Apps** | Removes all scope |
| **App Installers** | Turns the App Installer deployment off (**Enabled** set to off). Its scope and other settings are left as they are |

**Removes all scope** clears everything under the object's scope: targets, exclusions and limitations. It also turns off **All Computers**, **All Mobile Devices** and **All Users**, so an object scoped to everyone is unscoped too. The object stays on the server but no longer applies to any device or user.

## How to use it

### 1. Connect
Enter the server details and click **Connect & Check Permissions**. Disable checks **Read** and **Update** for every type, then click **Continue →** (or **Proceed Anyway →** if some checks failed).

### 2. Select what to disable
Disable lists every object of each type. **Nothing is selected by default.**
- Tick a type to include all of it, or click **Choose…** to pick individual items. In the item list, **Use All** selects every item of that type.
- **Select All** / **Select None** work across all types.
- Each type shows what will happen to it: *disable* or *remove scope*.
- Enabled full-access administrator accounts are marked **Admin**.

Click **Continue →** when you're ready.

### 3. Confirm
The confirmation screen shows the server, the total number of objects affected and a list of everything selected, grouped by type. Tick *"I understand this will immediately disable the selected policies/accounts/App Installer deployments and remove scope…"*, then click **DISABLE SELECTED**. **Cancel — Go Back** returns to the selection.

### 4. Disabling
Objects are changed one at a time. **Abort** asks for confirmation. The current item finishes, then the run stops and shows what was done so far.

### 5. Results
Counts for **Disabled / Unscoped** and **Failed**, and a list you can filter by **All**, **Disabled/Unscoped** or **Failed**. Failed rows show the error from Jamf Pro.

**Export HTML** saves `DisableResults_<server>.html`, with the totals and a section per type. **Done** returns to the start.

## Administrator lockout protection

Disable won't let you disable every enabled full-access administrator account. If your selection would do that, or if every Jamf Pro account is selected, a red warning appears and **Continue →** and **DISABLE SELECTED** stay disabled until you untick at least one enabled administrator.

An account counts as an enabled administrator when it has **Full Access**, the **Administrator** privilege set and is **Enabled**.

## Tips
- Disabling your own account, or the account behind the API client you're using, can stop the run partway through.
- Removing scope can't be reversed automatically. If you might need the old scope back, export it first (for example with [Downloader](Downloader) for profiles) or note it down.
- To find candidates, run [Unused](Unused) or [Account Audit](Account-Audit) first.

**Permissions:** Read and Update for each type you disable: Policies, Accounts, macOS Configuration Profiles, iOS Configuration Profiles, Restricted Software, Mac Applications, Mobile Device Applications. App Installers are listed using **Read Mac Apps**, and turning one off also needs update access to App Installers.
