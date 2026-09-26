# PPPC Analyser

**Work out which privacy (TCC) permissions an app is likely to ask for, and build a PPPC profile that pre-approves them.**

Writing a Privacy Preferences Policy Control profile by hand means looking up the app's bundle ID, its code requirement and which privacy services it uses. PPPC Analyser reads all of that from the app for you.

![PPPC Analyser](images/pppc-analyser.png)

## How to use it
1. Drag a **`.app`** or **`.pkg`** onto the window, or click **Choose App…**
   > **Use the installed `.app` if you can.** From a `.pkg`, PPPC Analyser reads the app's `Info.plist` from inside the package, but it can't read the code signature. **Code Req** and **Team ID** aren't available, entitlements aren't checked, and the generated profile has no `CodeRequirement`. You can also pull the app out of the package with [Inspector](Inspector).
2. Review the app details: **Bundle ID**, **Code Req** (the designated code requirement) and **Team ID**. These are read from the app's code signature.
3. Review the detected permissions. Untick any you don't want in the profile, and choose **Allow** or **Deny** for each one you keep. Everything starts as **Allow**, except Camera, Microphone and Screen Recording, which can only be **Deny** (see [Before you deploy](#before-you-deploy)).
4. Choose an output:

| Button | Output |
|---|---|
| **Save Profile…** | `PPPC-<bundleID>.mobileconfig` |
| **Upload to Jamf…** | Creates a macOS Configuration Profile called **PPPC — <App>** in Jamf Pro, with your [prefix](Preferences#profile-name-prefixes) in front if you've set one |
| **Export Report…** | HTML report: `PPPC Report.html` |
| **Copy Report** | Plain-text summary on the clipboard |
| **Export AppSettings (macOS 27+)…** | A Declarative Device Management declaration that pre-fills the privacy prompts (see [AppSettings declaration](#appsettings-declaration-macos-27)) |

**Save Profile…**, **Upload to Jamf…** and **Export AppSettings…** are unavailable until at least one permission is ticked. **Analyze Another App** starts over.

### What goes into the profile
- One `com.apple.TCC.configuration-profile-policy` payload.
- Under `Services`, one entry per ticked permission, with `Identifier` (the bundle ID), `IdentifierType` `bundleID`, `CodeRequirement` and `Authorization` (`Allow` or `Deny`).
- The profile name is **PPPC — <App>**, with your prefix in front if you've set one. The profile is unsigned.

## AppSettings declaration (macOS 27+)
macOS 27 adds a second way to manage privacy permissions: the Declarative Device Management **AppSettings** configuration (`com.apple.configuration.app.settings`). It works differently from a PPPC profile:

| | PPPC profile | AppSettings declaration |
|---|---|---|
| What it does | Silently grants (or denies) the permission | Pre-fills the system's own permission prompt with your reason. **The user can still decline** |
| Camera, Microphone, Screen Recording | Deny only | Can be suggested as Allow |
| Format | `.mobileconfig` | JSON declaration |

To make one:
1. Tick the permissions you want in the list, as for a PPPC profile.
2. Click **Export AppSettings (macOS 27+)…**
3. Optionally type an **Organization Justification**: the reason shown to the user, for example *"Needed for screen sharing in support sessions."*
4. Check the JSON preview, then **Copy JSON** or **Save to File…** (`AppSettings-<bundleID>.json`).

What goes into it: one `Privacy` → `PermissionDefaults` entry for the app, keyed on the bundle ID followed by its code requirement in braces (the bundle ID alone if the app is unsigned or came from a `.pkg`). Each ticked permission is set to `Allow`, and Location Services is set to **While Using** with **Precise** accuracy. The justification is included as `OrganizationJustification`.

> AppSettings needs **supervised** devices and an **AppKit-based** app. PPPC Analyser can't check either from the app you dropped, so check both before deploying. The declaration can't be uploaded to Jamf Pro from Magic Toolbox. Save it to a file and deploy it with your MDM's declarative management options.

## What it detects
PPPC Analyser reads the privacy usage descriptions in the app's `Info.plist` and the entitlements in its code signature. It uses the macOS Security framework for this and doesn't run any other tools. The app is never launched.

| Permission | Detected from |
|---|---|
| Accessibility | `NSAccessibilityUsageDescription`, or the `com.apple.security.automation.apple-events` entitlement |
| Camera | `NSCameraUsageDescription` |
| Microphone | `NSMicrophoneUsageDescription` |
| Address Book (Contacts) | `NSContactsUsageDescription` |
| Calendar | `NSCalendarsUsageDescription` |
| Reminders | `NSRemindersUsageDescription` |
| Photos | `NSPhotoLibraryUsageDescription`, `NSPhotoLibraryAddUsageDescription` |
| Screen Recording | `com.apple.security.screen-capture` entitlement or `NSScreenRecordingUsageDescription` |
| Documents Folder | `NSDocumentsFolderUsageDescription`, or the app declares document types (`CFBundleDocumentTypes`) |
| Desktop Folder | `NSDesktopFolderUsageDescription` |
| Downloads Folder | `NSDownloadsFolderUsageDescription` |
| All Files (Full Disk Access) | `NSSystemAdministrationUsageDescription` or the `com.apple.security.files.all` entitlement |
| Location Services | `NSLocationUsageDescription`, `NSLocationWhenInUseUsageDescription`, `NSLocationAlwaysUsageDescription` or `NSLocationAlwaysAndWhenInUseUsageDescription` |
| Apple Events | `NSAppleEventsUsageDescription`, or `NSAppleScriptEnabled` set to true |
| Bluetooth | `NSBluetoothAlwaysUsageDescription` / `NSBluetoothPeripheralUsageDescription` |
| Home | `NSHomeKitUsageDescription` |
| Speech Recognition | `NSSpeechRecognitionUsageDescription` |
| Media Library | `NSAppleMusicUsageDescription` |
| Removable Volumes | `NSRemovableVolumesUsageDescription` |

Detection is based on what the app **declares**. An app can still request something it hasn't declared, so test the app on a managed Mac.

## Before you deploy
Apple limits what MDM can pre-approve. **Camera**, **Microphone** and **Screen Recording** can't be silently approved: the user always has to grant them. PPPC Analyser only offers **Deny** for these three, and always writes `Deny` for them in the profile. Untick them if you don't want to block them. Untick anything else that doesn't apply, and test the profile on one Mac before scoping it widely.

## Troubleshooting
| Message / symptom | Fix |
|---|---|
| Code Req shows *"(not signed)"* | The app is unsigned. A PPPC profile for it won't work. |
| Code Req shows *"(not available…)"* | You dropped a `.pkg`. Install the app and drop the `.app` to get the code requirement. |
| *No application bundle found inside the package.* | The package's payload couldn't be read or has no app. Drop the installed `.app` from `/Applications` instead. |
| Upload fails with *Permission denied* | The account needs **Create macOS Configuration Profiles**. |

**Uploading:** the profile is uploaded unsigned, at **Computer** level, with no scope or category. If a profile with the same name exists, it's updated. See [Uploading generated profiles](Uploading-Profiles).
