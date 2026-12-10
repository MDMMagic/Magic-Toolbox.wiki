# Preferences

Open Preferences with **⌘,**, or from the menu bar icon → **Preferences…**. Changes are saved as you make them. Click **Done** to close the sheet.

Each section is folded away when you first open Preferences. Click a section's heading to open or close it. Which sections are open is remembered.

> **Managed by your organisation?** IT can set or lock some of these settings with a configuration profile. Locked settings show **Managed** and can't be changed here. See [Managed Preferences](Managed-Preferences).

![Preferences, with every section folded away](images/preferences.png)

## Appearance
Choose **Auto** (follow macOS), **Light** or **Dark**. The default is **Auto**. The appearance button in the toolbar cycles through the same three options.

If your organisation [locks the appearance](Managed-Preferences#appearance-and-the-title-bar), the toolbar button is hidden and this setting has no effect.

## Profile Name Prefixes
Add a prefix to the names of profiles the profile builders save or upload. For example, a prefix of `ACME -` turns *Web Content Filter — Zscaler* into *ACME - Web Content Filter — Zscaler*. That keeps generated profiles grouped together in Jamf Pro.

Each tool has its own prefix. Leave a prefix blank for no prefix.

Every tool trims spaces from the prefix and adds exactly one space between the prefix and the name, so you don't need a trailing space. System Extensions and Web Content Filter add the prefix when they fill in the profile name for you.

Prefixes apply to [PPPC Analyser](PPPC-Analyser), [Login Item Profiles](Login-Item-Profiles), [System Extensions](System-Extensions), [Web Content Filter](Web-Content-Filter) and [Notifications](Notifications).

![Appearance and Profile Name Prefixes](images/preferences-prefixes.png)

The profile name can also be edited in System Extensions and Web Content Filter before you save.

## Profile Signing Certificate
The certificate [Profile Signer](Profile-Signer) signs with. The list shows every identity in your keychain, meaning a certificate together with its private key. Choose one, or **None Selected**. Click **Refresh** after adding a certificate to your keychain.

If no identities are found, a warning says so. Import your signing certificate and its private key into your login keychain (for example from a `.p12` file), then click **Refresh**.

## Third-Party Tools
Shows the other MDM Magic apps that have tiles in the **Additional MDM Magic Tools** section of the Home screen:

- **MDM Reporting Tool**
- **Sparkle Feed AutoPkg**
- **Terraform Builder**

There's nothing to set up. Magic Toolbox looks for each app in `/Applications` and `~/Applications`, and each row says **Installed** or **Not installed**. Clicking a tile opens the app if it's installed, or [mdmmagic.au/tools](https://mdmmagic.au/tools.html) if it isn't.

**Show tile on Home screen** hides or shows the section. It's on by default. Your organisation can also hide it with a [configuration profile](Managed-Preferences#appearance-and-the-title-bar).

![Preferences: Third-Party Tools](images/preferences-third-party-tools.png)

![Additional MDM Magic Tools on the Home screen](images/home-additional-tools.png)

## Custom Applications
Add shortcuts to other apps on your Mac, such as Self Service, Terminal or a remote support tool. They appear as tiles in a **Custom Applications** section on the Home screen.

1. Switch on **Show Custom Applications on Home screen**.
2. Click **Add Application…** and choose an app.
3. To remove a shortcut, click the **−** button on its row.

If an app is moved or uninstalled, its tile shows **Not installed**.

![Preferences: Custom Applications](images/preferences-custom-applications.png)

**Apps deployed by IT.** Your organisation can add shortcuts for everyone with a [configuration profile](Managed-Preferences#custom-applications). These are listed under **Deployed by IT**, always appear on the Home screen and can't be removed. Your own shortcuts are listed under **Your shortcuts**. If your organisation has turned off adding shortcuts, Preferences says *Adding custom applications has been disabled by your IT department* and only the IT apps are shown.

![Custom Applications deployed by IT, with adding shortcuts turned off](images/preferences-custom-applications-managed.png)

## Entra ID Integration
This section only appears when your organisation has set up [Entra ID](Entra-ID) sign-in. It shows:

- the **Tenant ID**, **Client ID** (last eight characters) and number of **Group Mappings** received from the configuration profile
- who you're signed in as, with a **Sign Out** button. To sign in, use the **Sign In** button in the title bar
- **Show Sign In button in title bar**. If your organisation sets this, it shows **Managed** and can't be changed

![Preferences: Entra ID Integration](images/preferences-entra-id.png)

## Report Theme
The accent colour used in every exported HTML report. Click the colour well next to **Accent colour** to choose any colour. A sample report header below it shows how the colour looks. The default is purple.

If you chose one of the preset colours (Purple, Blue, Green, Red or Teal) in an earlier version, it's kept.

![Preferences: Report Theme with the colour picker](images/preferences-report-theme.png)

## Report Branding
Put your organisation on every exported HTML report, from [Clone](Clone), [Compare](Compare), [Wipe](Wipe), [Disable](Disable), [Profile Conflicts](Profile-Conflicts), [Smart Group Audit](Smart-Group-Audit), [Account Audit](Account-Audit), [Cert & Token Expiry](Cert-and-Token-Expiry), [Unused](Unused), [PPPC Analyser](PPPC-Analyser) and [Downloader](Downloader):
- **Organisation**: a name shown in the report header, e.g. *Acme Corp*. If your organisation [sets it in a configuration profile](Managed-Preferences#report-branding-and-support), the field shows **Managed** and can't be changed
- **Upload Logo…**: an image shown in the top-left corner of reports. You can choose a PNG, JPEG, GIF, TIFF or BMP file (PNG or JPEG recommended). The app shrinks it to fit within 400 × 160 pixels and keeps a PNG copy in its preferences, so you can move or delete the original. **Remove Logo** clears it.

![Report Branding and Notifications Defaults](images/preferences-branding.png)

## Notifications Defaults
The starting values the [Notifications](Notifications) tool uses whenever you drop in an app. You can still change them per app before building the profile. If you turn off **Notifications Enabled**, the other settings are hidden.

**Alert Type** can be **None**, **Temporary Banner** or **Persistent Banner**.

| Setting | Default |
|---|---|
| Notifications Enabled | On |
| Alert Type | Temporary Banner |
| Badges Enabled | On |
| Sounds Enabled | On |
| Show in Notification Center | On |
| Show in Lock Screen | On |
| Show in CarPlay | Off |
| Critical Alert Enabled | Off |

## Tool Lock
Require a PIN before chosen tools can be opened, for example to keep [Wipe](Wipe) away from anyone who borrows your Mac.

1. Click **Set Up Tool Lock…**, enter a **New PIN** and **Confirm PIN**, then click **Set PIN**.
2. Under **Select which tools require the PIN**, switch on the tools to lock, or use **Lock All** / **Unlock All**.

When you click a locked tool on the Home screen, it asks for the PIN. Once unlocked, the tool stays open to you until the app quits, or until you click **Lock Session Now**.

![Preferences: Tool Lock](images/preferences-tool-lock.png)

**Tools locked by your organisation.** A [configuration profile](Managed-Preferences#tool-visibility) can require the PIN for chosen tools. These show a shield lock on the Home screen and ask for the PIN **every time** they open. They use this same PIN, so a PIN must be set on the Mac before they can be opened.

**Change PIN…** asks for the current PIN first. **Remove** asks for the current PIN, then turns Tool Lock off and unlocks every tool.

![Removing Tool Lock](images/preferences-tool-lock-remove.png)

The PIN is stored in the macOS Keychain as a SHA-256 hash, not as the PIN itself. Tool Lock is a convenience against casual use, not a security boundary: anyone with your Mac account can remove it by deleting its Keychain item. If you forget the PIN, delete the `toolLock.hashedPin` item for `com.mdmmagic.MagicToolbox` in **Keychain Access**.

## Demo Mode
Explore every Jamf Pro tool with realistic mock data, without connecting to a real Jamf Pro server. Useful for showing the tools to a colleague, or trying a write tool such as [Wipe](Wipe) before using it for real.

- Switch on **Enable Demo Mode**. A banner says *Demo Mode is on — all tools use demo.jamfcloud.com with mock data.*

![Preferences: Demo Mode](images/preferences-demo-mode.png)

- Each tool's Connect step then shows **Demo Servers**: **Demo Server** (`demo.jamfcloud.com`) and **Demo Server 2** (`demo2.jamfcloud.com`), for tools such as [Compare](Compare) and [Clone](Clone) that use two servers. Click one to connect. The demo account has every privilege.
- Demo servers are answered inside the app. No request leaves your Mac, and nothing changes on any real server.
- While Demo Mode is on, your [Saved Servers](Getting-Started#saved-servers) are hidden and can't be added or edited, and the [Profile Builders](Home#profile-builders) are unavailable.
- During the trial you can switch Demo Mode on and off whenever you like. Once the trial has ended without a licence, it stays on until you activate one. See [Licensing and Trial](Licensing-and-Trial#after-the-trial-demo-mode).

## Debug Logging
Turn on detailed logging for individual tools. Each of the 44 tools has its own switch, and they're all off by default. The switches are remembered between launches. This is useful when something isn't working or when reporting a bug.

![Debug Logging settings](images/preferences-debug-logging.png)

- Logs are **held in memory only** and are **cleared when the app quits**. Nothing is written to disk. The newest 5,000 entries are kept.
- Each entry has a time, the tool name and a message. Messages include things like server host names, object names and the error text Jamf Pro returns. Passwords, client secrets and tokens aren't logged. As a safeguard, anything that looks like one (a `Bearer` token, or a value after *password*, *passphrase*, *secret*, *client secret*, *API key* or *token*) is replaced with `[REDACTED]` before it's stored.
- **View Logs**, and the **Debug Log** button in the toolbar, open the same log viewer, newest entries first. You can filter by tool (listed alphabetically), **Search messages…** and **Copy** the entries shown. **Clear** empties the log for the selected tool, or all of it.
- **Clear All** empties the log.

![Debug log viewer](images/debug-log-viewer.png)

**When reporting an issue:** turn on logging for the tool, reproduce the problem, then open **Preferences → Debug Logging → View Logs**, click **Copy** and paste the log into your [GitHub issue](https://github.com/MDMMagic/Magic-Toolbox/issues). Check the log first and remove anything you consider sensitive, such as server names or object names.
