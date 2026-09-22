# PPPC Analyser

**Work out which privacy (TCC) permissions an app is likely to ask for, and build a PPPC profile that pre-approves them.**

Writing a Privacy Preferences Policy Control profile by hand means looking up the app's bundle ID, its code requirement and which privacy services it uses. PPPC Analyser reads all of that from the app for you.

![PPPC Analyser](images/pppc-analyser.png)

## How to use it
1. Drag a **`.app`** onto the window, or click **Choose App…**
   > PPPC Analyser accepts **`.app` bundles only**. If you have an installer, install the app first and drop it from `/Applications`, or pull the app out of the package with [Inspector](Inspector).
2. Review the app details: **Bundle ID**, **Code Req** (the designated code requirement) and **Team ID**.
3. Review the detected permissions and untick any you don't want to pre-approve.
4. Choose an output:

| Button | Output |
|---|---|
| **Save Profile…** | `PPPC-<bundleID>.mobileconfig` |
| **Upload to Jamf…** | Creates a macOS Configuration Profile called **PPPC — <App>** in Jamf Pro, unscoped |
| **Export Report…** | HTML report: `PPPC Report.html` |
| **Copy Report** | Plain-text summary on the clipboard |

**Analyze Another App** starts over.

## What it detects
PPPC Analyser reads the privacy usage descriptions in the app's `Info.plist` and its code-signing entitlements.

| Permission | Detected from |
|---|---|
| Accessibility | `NSAccessibilityUsageDescription`, or the Apple Events automation entitlement |
| Camera | `NSCameraUsageDescription` |
| Microphone | `NSMicrophoneUsageDescription` |
| Address Book (Contacts) | `NSContactsUsageDescription` |
| Calendar | `NSCalendarsUsageDescription` |
| Reminders | `NSRemindersUsageDescription` |
| Photos | `NSPhotoLibraryUsageDescription`, `NSPhotoLibraryAddUsageDescription` |
| Screen Recording | Screen-capture entitlement or `NSScreenRecordingUsageDescription` |
| Documents Folder | `NSDocumentsFolderUsageDescription`, or the app declares document types |
| Desktop Folder | `NSDesktopFolderUsageDescription` |
| Downloads Folder | `NSDownloadsFolderUsageDescription` |
| All Files (Full Disk Access) | `NSSystemAdministrationUsageDescription` or a full file-access entitlement |
| Location Services | Any `NSLocation…UsageDescription` key |
| Apple Events | `NSAppleEventsUsageDescription`, or `NSAppleScriptEnabled` |
| Bluetooth | `NSBluetoothAlwaysUsageDescription` / `NSBluetoothPeripheralUsageDescription` |
| Home | `NSHomeKitUsageDescription` |
| Speech Recognition | `NSSpeechRecognitionUsageDescription` |
| Media Library | `NSAppleMusicUsageDescription` |
| Removable Volumes | `NSRemovableVolumesUsageDescription` |

Detection is based on what the app **declares**. An app can still request something it hasn't declared, so test the app on a managed Mac.

## Before you deploy
Apple limits what MDM can pre-approve. For example, **Camera** and **Microphone** always need the user's approval, and **Screen Recording** can at most be left for standard users to approve themselves. The generated profile follows these rules. Untick anything that doesn't apply, and test the profile on one Mac before scoping it widely.

## Troubleshooting
| Message / symptom | Fix |
|---|---|
| Code Req shows *"(not signed)"* | The app is unsigned. A PPPC profile for it won't work. |
| Upload fails with *Permission denied* | The account needs **Create macOS Configuration Profiles**. |

**Uploading:** see [Uploading generated profiles](Uploading-Profiles).
