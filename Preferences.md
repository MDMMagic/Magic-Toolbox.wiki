# Preferences

Open Preferences with **⌘,**, or from the menu bar icon → **Preferences…**

## Appearance
Choose **Auto** (follow macOS), **Light** or **Dark**. The appearance button in the toolbar cycles through the same three options.

## Profile Name Prefixes
Add a prefix to the names of profiles the profile builders save or upload. For example, a prefix of `ACME - ` turns *Web Content Filter — Zscaler* into *ACME - Web Content Filter — Zscaler*. That keeps generated profiles grouped together in Jamf Pro.

Each tool has its own prefix. Leave a prefix blank for no prefix.

Prefixes apply to [PPPC Analyser](PPPC-Analyser), [Login Item Profiles](Login-Item-Profiles), [System Extensions](System-Extensions), [Web Content Filter](Web-Content-Filter) and [Notifications](Notifications).

![Appearance and Profile Name Prefixes](images/preferences-prefixes.png)

The profile name can also be edited in System Extensions and Web Content Filter before you save.

## Report Theme
The accent colour used in exported HTML reports: **Purple** (default), **Blue**, **Green**, **Red** or **Teal**.

## Report Branding
Put your organisation on exported HTML reports:
- **Organisation**: a name shown in the report header, e.g. *Acme Corp*
- **Upload Logo…**: an image (PNG or JPEG recommended) shown in the top-left corner of reports. **Remove Logo** clears it.

![Report Branding and Notifications Defaults](images/preferences-branding.png)

## Notifications Defaults
The starting values the [Notifications](Notifications) tool uses whenever you drop in an app. You can still change them per app before building the profile.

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
Turn on detailed logging for individual tools. This is useful when something isn't working or when reporting a bug.

![Debug Logging settings](images/preferences-debug-logging.png)

- Logs are **held in memory only** and are **cleared when the app quits**. Nothing is written to disk.
- **View Logs** opens the full log viewer, where you can filter by tool, **search** and **Copy** the entries.
- The **Debug Log** button in the toolbar opens a quick viewer with tool filters and **Clear**.
- **Clear All** empties the log.

![Debug log viewer](images/debug-log-viewer.png)

**When reporting an issue:** turn on logging for the tool, reproduce the problem, then open **Preferences → Debug Logging → View Logs**, click **Copy** and paste the log into your [GitHub issue](https://github.com/MDMMagic/MagicToolBox/issues). Check the log first and remove anything you consider sensitive, such as server names or object names.
