# Preferences

Open Preferences with **⌘,**, or from the menu bar icon → **Preferences…**. Changes are saved as you make them. Click **Done** to close the sheet.

## Appearance
Choose **Auto** (follow macOS), **Light** or **Dark**. The default is **Auto**. The appearance button in the toolbar cycles through the same three options.

## Profile Name Prefixes
Add a prefix to the names of profiles the profile builders save or upload. For example, a prefix of `ACME - ` turns *Web Content Filter — Zscaler* into *ACME - Web Content Filter — Zscaler*. That keeps generated profiles grouped together in Jamf Pro.

Each tool has its own prefix. Leave a prefix blank for no prefix.

- **PPPC Analyser**, **Login Item Profiles** and **Notifications** add a space between the prefix and the name for you. PPPC Analyser and Login Item Profiles also trim spaces from the prefix. Notifications doesn't, so leave off a trailing space there.
- **System Extensions** and **Web Content Filter** put the prefix in front of the name exactly as you typed it, so include a trailing space if you want one. The prefix is added when the tool fills in the profile name for you.

Prefixes apply to [PPPC Analyser](PPPC-Analyser), [Login Item Profiles](Login-Item-Profiles), [System Extensions](System-Extensions), [Web Content Filter](Web-Content-Filter) and [Notifications](Notifications).

![Appearance and Profile Name Prefixes](images/preferences-prefixes.png)

The profile name can also be edited in System Extensions and Web Content Filter before you save.

## Report Theme
The accent colour used in every exported HTML report: **Purple** (default), **Blue**, **Green**, **Red** or **Teal**.

## Report Branding
Put your organisation on every exported HTML report, from [Clone](Clone), [Compare](Compare), [Wipe](Wipe), [Disable](Disable), [Profile Conflicts](Profile-Conflicts), [Smart Group Audit](Smart-Group-Audit), [Account Audit](Account-Audit), [Cert & Token Expiry](Cert-and-Token-Expiry), [Unused](Unused), [PPPC Analyser](PPPC-Analyser) and [Downloader](Downloader):
- **Organisation**: a name shown in the report header, e.g. *Acme Corp*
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

## Debug Logging
Turn on detailed logging for individual tools. Each of the 18 tools has its own switch, and they're all off by default. The switches are remembered between launches. This is useful when something isn't working or when reporting a bug.

![Debug Logging settings](images/preferences-debug-logging.png)

- Logs are **held in memory only** and are **cleared when the app quits**. Nothing is written to disk.
- Each entry has a time, the tool name and a message. Messages include things like server host names, object names and the error text Jamf Pro returns. Passwords, client secrets and tokens aren't logged. As a safeguard, anything that looks like one (a `Bearer` token, or a value after *password*, *passphrase*, *secret*, *client secret*, *API key* or *token*) is replaced with `[REDACTED]` before it's stored.
- **View Logs** opens the full log viewer, newest entries first. You can filter by tool, **Search messages…** and **Copy** the entries shown. **Clear** empties the log for the selected tool, or all of it.
- The **Debug Log** button in the toolbar opens a quick viewer, oldest entries first, with a filter for each tool that has entries and **Clear**.
- **Clear All** empties the log.

![Debug log viewer](images/debug-log-viewer.png)

**When reporting an issue:** turn on logging for the tool, reproduce the problem, then open **Preferences → Debug Logging → View Logs**, click **Copy** and paste the log into your [GitHub issue](https://github.com/MDMMagic/Magic-Toolbox/issues). Check the log first and remove anything you consider sensitive, such as server names or object names.
