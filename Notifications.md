# Notifications

**Build a notification settings profile (`com.apple.notificationsettings`) for an app.**

Choose exactly how an app's notifications behave (banners, badges, sounds, Lock Screen) and lock it in with MDM, without looking up bundle IDs or payload keys.

![Notifications](images/notifications.png)

## How to use it
1. Drag a **`.app`** or **`.pkg`** onto the window, or click **Choose App…**
   > From a `.pkg`, the app name and bundle ID are read from the app's `Info.plist` inside the package payload. Nothing is installed or written to disk.
2. Check the app name and **bundle ID**.
3. Set the **Notification Settings**:

| Setting | Options |
|---|---|
| **Notifications Enabled** | On / Off. When off, the app's notifications are turned off, the other settings are hidden and left out of the profile |
| **Alert Type** | Temporary Banner · Persistent Banner |
| **Badges Enabled** | On / Off |
| **Sounds Enabled** | On / Off |
| **Show in Notification Center** | On / Off |
| **Show in Lock Screen** | On / Off |
| **Show in CarPlay** | On / Off |
| **Critical Alert Enabled** | On / Off |

The starting values come from [Preferences → Notifications Defaults](Preferences#notifications-defaults) and are applied again each time you drop in an app. If you haven't set any defaults, everything starts on except **Show in CarPlay** and **Critical Alert Enabled**, and **Alert Type** is **Temporary Banner**.

4. **Save Profile…** or **Upload to Jamf…**. **Analyze Another App** starts over.

### Uploading with a scope and category
In the upload window, once the credentials are filled in, click **Scan Instance** under **Scope & Category**. Magic Toolbox reads the server's categories and computer groups, then you choose:
- **Category**: any category on the server
- **Scope**: **All Computers**, or **Computer Group** and pick a group

**Upload Profile** stays unavailable until the scan has run. If you change the server or credentials, scan again. **Rescan** refreshes the lists.

When the upload succeeds, a **Profile Uploaded** message shows the result. Click **OK** to close the upload window. If the upload fails, the error is shown in the upload window so you can fix it and try again.

### What goes into the profile
One `com.apple.notificationsettings` payload with a single `NotificationSettings` entry: `BundleIdentifier`, `NotificationsEnabled`, and, when notifications are on, `AlertType` (1 Temporary Banner, 2 Persistent Banner, written as a number), `BadgesEnabled`, `SoundsEnabled`, `ShowInNotificationCenter`, `ShowInLockScreen`, `ShowInCarPlay` and `CriticalAlertEnabled`.

| Output | Name |
|---|---|
| File | `<App> Notifications.mobileconfig`, or `<prefix> <App> Notifications.mobileconfig` |
| Jamf Pro profile | **<App> Notifications**, or **<prefix> <App> Notifications** with a [prefix](Preferences#profile-name-prefixes) |

The profile is uploaded unsigned, at **Computer** level, with the category and scope you chose. If a profile with that name exists, you're asked before it's overwritten. See [Uploading Profiles](Uploading-Profiles).

The profile's identifiers are based on its name, so saving or uploading it again under the same name updates the profile on devices instead of adding a second one. **Analyze Another App** is unavailable while an upload is running.

## Tips
- Each profile covers **one app**. Build one per app. [Profile Conflicts](Profile-Conflicts) won't flag separate notification profiles for different apps.
- To set notifications for a whole team of apps, set up [Notifications Defaults](Preferences#notifications-defaults) first, then drop in each app in turn.
