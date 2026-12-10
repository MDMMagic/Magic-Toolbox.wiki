# Magic Toolbox for iPhone and iPad

**The Jamf Pro tools from Magic Toolbox, on iPhone and iPad.** Available on the App Store in two editions.

| Edition | What it is | Bundle ID |
|---|---|---|
| **Magic Toolbox** | The full app: a paid download, with no in-app purchases, trial or licence key | `au.mdmmagic.MagicToolboxiOS` |
| **Magic Toolbox Free Demo** | Every tool, working only against two built-in demo servers with mock data. It never connects to a real Jamf Pro server, so it's safe to try anywhere | `au.mdmmagic.MagicToolboxiOS-demo` |

Because the full app is a normal paid App Store app, organisations can buy it in volume through Apple Business Manager and deploy it with Jamf Pro.

## Requirements

| | |
|---|---|
| **Device** | iPhone or iPad. iPad gives the most room for the wider tools |
| **iOS / iPadOS** | iOS and iPadOS 27 or later |
| **Jamf Pro** | Jamf Cloud or on-premises Jamf Pro 11 or later, reachable from the device. On-premises servers on your local network work too: allow **Local Network** access when asked |
| **Jamf account** | An API client or a Jamf Pro user account with the right privileges. They're the same as for the Mac app: see [Jamf API Permissions](Jamf-API-Permissions) |

## What's included

The iPhone and iPad app has the 32 Magic Toolbox tools that work through the Jamf API:

| Category | Tools |
|---|---|
| **Jamf Pro Tools** | [Broadcast Command](Broadcast-Command), [Clone](Clone), [Command](Command) (with Scheduled Commands), [Compare](Compare), [Create](Create), [Device Logs](Device-Logs), [Disable](Disable), [LAPS](LAPS), [MDM Command Queue](MDM-Command-Queue), [Redeploy](Redeploy), [Restore](Restore), [Webhook Manager](Webhook-Manager), [Wipe](Wipe) |
| **Audit & Health Check** | [Account Audit](Account-Audit), [Category Audit](Category-Audit), [Cert & Token Expiry](Cert-and-Token-Expiry), [Conditional Access](Conditional-Access), [Enrolment Funnel](Enrolment-Funnel), [Extension Attributes](Extension-Attributes), [Fleet Health](Fleet-Health), [Patch Compliance](Patch-Compliance), [Policy Audit](Policy-Audit), [Pre-stage Audit](Pre-stage-Audit), [Profile Conflicts](Profile-Conflicts), [Profile Drift](Profile-Drift), [Script Auditor](Script-Auditor), [Self Service Audit](Self-Service-Audit), [Smart Group Audit](Smart-Group-Audit), [Stale Devices](Stale-Devices), [Unused](Unused) |
| **Content & Packages** | [Downloader](Downloader), [Icons](Icons) |

Not every feature of the Mac version is available on iPhone and iPad. For screenshots and details of the iPhone and iPad app, see [mdmmagic.au](https://mdmmagic.au/tools.html). These tools are Mac-only, because they work with apps, packages, signing certificates or the Mac's network: Inspector, PPPC Analyser, System Extensions, Login Item Profiles, Notifications, Web Content Filter, Profile Signer, Profile Unsigner, Profile Inspector, Network Check, App Icon Fetcher and Self Service Descriptions. In [Icons](Icons), **Extract from .app** is Mac-only too.

## Differences from the Mac app

- **Saving files.** Reports, exports and backups are saved in **Files → On My iPhone (or iPad) → Magic Toolbox → Exports**. After a file is saved, the share sheet opens so you can also save a copy somewhere else. Backups made by [Wipe](Wipe), [Disable](Disable) and [Clone](Clone) are always kept in Exports. On the Home screen, **⋯ → Exports & Backups** opens the folder.
- **Keep the app open while it changes Jamf Pro.** iOS pauses apps soon after you leave them, so keep Magic Toolbox in front while a tool such as Wipe or Clone is running. A banner reminds you, and the back button is hidden until the tool finishes.
- **Scheduled Commands** are only sent while the app is open.
- **Copying secrets.** LAPS passwords and API client secrets are copied to this device only (not to your other devices through Universal Clipboard), and are cleared from the clipboard after 2 minutes.
- Text fields never auto-capitalise or autocorrect, so server names, IDs and serial numbers are typed exactly.

## Managed App Configuration

You can configure the full app for your organisation from Jamf Pro, with the same keys as the Mac app's [Managed Preferences](Managed-Preferences). The Free Demo doesn't read managed configuration.

### In Jamf Pro
1. Go to **Devices → Mobile Device Apps**, and add or open **Magic Toolbox** (`au.mdmmagic.MagicToolboxiOS`).
2. Open the **App Configuration** tab and click **Edit**.
3. Paste your configuration into **Preferences**: start from the [example](#example-configuration) below and remove the keys you don't need.
4. Save. The configuration is sent to devices that have the app installed by Jamf Pro.

### Keys

| Key | Type | What it does |
|---|---|---|
| `AllowedTools` | Array of strings | Only these tools appear. Use the names in the [list of tool names](Managed-Preferences#tool-names). Leave it out for no restriction |
| `HiddenCategories` | Array of strings | Hides whole categories: `Jamf Pro Tools`, `Audit & Health Check` or `Content & Packages` |
| `LockedTools` | Array of strings | These tools always ask for the Tool Lock PIN before they open |
| `LockAppearance` | String | `auto`, `light` or `dark` |
| `HideDebugLog` | Boolean | `true` hides the **Debug Log** button |
| `HidePreferences` | Boolean | `true` hides the **About** button |
| `HideAdditionalTools` | Boolean | `true` hides the **Additional MDM Magic Tools** section |
| `DefaultJamfServerURL` | String | Fills in the **Jamf Pro Instance** field, for example `https://your-instance.jamfcloud.com` |
| `DefaultJamfUsername` | String | Fills in the username for username and password sign-in |
| `LockDefaultServer` | Boolean | `true` stops people editing the server address. Only applies when `DefaultJamfServerURL` is set |
| `OrganisationName` | String | The organisation name on exported reports |
| `SupportContact` | String | Adds a **Contact IT Support** link to **About**: an email address or an `https://` link |
| `EntraTenantID` | String | Your Entra tenant ID or verified domain. Required for [Entra ID](Entra-ID) sign-in |
| `EntraClientID` | String | The Application (client) ID of your Magic Toolbox app registration. Required for Entra ID sign-in |
| `ShowEntraSignIn` | Boolean | Shows or hides the **Sign In** button. The default is `true` |
| `EntraGroupMappings` | Dictionary | Maps Entra group display names to arrays of tool names (or `*` for every tool) |

The Mac-only keys `CustomApplications`, `AllowUserCustomApps`, `LicenseKey`, `ExtendedTrial` and `DisableLicensePrompt` aren't used on iPhone and iPad.

**Entra ID sign-in.** Add the redirect URI `magictoolbox://auth` to your app registration under **Mobile and desktop applications**, the same as for the Mac app. See [Entra ID](Entra-ID).

### Example configuration

Copy this into the **Preferences** field in Jamf Pro and edit it:

```xml
<dict>
    <key>DefaultJamfServerURL</key>
    <string>https://your-instance.jamfcloud.com</string>
    <key>LockDefaultServer</key>
    <true/>
    <key>OrganisationName</key>
    <string>Acme Corporation</string>
    <key>SupportContact</key>
    <string>itsupport@example.com</string>
    <key>HiddenCategories</key>
    <array>
        <string>Content &amp; Packages</string>
    </array>
    <key>LockedTools</key>
    <array>
        <string>Wipe</string>
        <string>Disable</string>
    </array>
    <key>LockAppearance</key>
    <string>auto</string>
    <key>EntraTenantID</key>
    <string>example.onmicrosoft.com</string>
    <key>EntraClientID</key>
    <string>00000000-0000-0000-0000-000000000000</string>
    <key>ShowEntraSignIn</key>
    <true/>
    <key>EntraGroupMappings</key>
    <dict>
        <key>MT-FullAccess</key>
        <array>
            <string>*</string>
        </array>
        <key>MT-Helpdesk</key>
        <array>
            <string>Command</string>
            <string>Device Logs</string>
            <string>LAPS</string>
            <string>MDM Command Queue</string>
        </array>
    </dict>
</dict>
```

### AppConfig specification file

An [AppConfig](https://www.appconfig.org) specification file for the app is published as `au.mdmmagic.MagicToolboxiOS-specfile.xml` on the [Releases page](https://github.com/MDMMagic/Magic-Toolbox/releases). MDMs that support specification files, including Jamf Pro, can use it to show a form for these keys instead of raw XML. `EntraGroupMappings` is a dictionary, which specification files can't describe, so set it in the XML.

## Get it

Search for **Magic Toolbox** by MDM Magic on the App Store, or see [mdmmagic.au](https://mdmmagic.au/tools.html). For help, see [Support](Support).
