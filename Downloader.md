# Downloader

**Download scripts, extension attributes and configuration profiles from Jamf Pro as ready-to-use files.** Read-only.

Useful for backups, code review, keeping Jamf content in Git, or reusing a script or profile somewhere else.

## How to use it
1. **Connect to Jamf Pro**, check permissions, then **Continue →**.
2. Pick a **Resource Type** in the sidebar:
   - Scripts
   - Computer EAs
   - Mobile Device EAs
   - macOS Config Profiles
   - iOS Config Profiles
3. Use **Filter…** to find items, then either:
   - click the **download** button on a single row and choose where to save it, or
   - tick several items (or **Select All**) and click **Download Selected**, then choose a folder.
4. Each row shows ✅ or ❌ (with the error). After downloading, click **Export Report** for an HTML summary: `DownloadReport_<server>_<timestamp>.html`.
5. **Disconnect** when you're finished.

![Downloader: browse scripts](images/downloader.png)

## What you get

| Type | Saved as |
|---|---|
| Scripts | `<name>.sh`, containing the script. The extension is always `.sh`, even for Python or zsh scripts. The first line shows the real interpreter |
| Extension Attributes (script) | `<name>.sh`, containing the EA script |
| Extension Attributes (pop-up menu, text field, etc.) | `<name>.xml`, the full Jamf Pro definition |
| Configuration Profiles | `<name>.mobileconfig`, the profile payload as readable XML |

Characters that aren't allowed in file names (`/ \ : * ? " < > |`) are replaced with `-`.

## Good to know
- **Select All selects every item of the current type, including ones hidden by your filter.** Clear the filter first if you only want what's shown.
- When downloading to a folder, a file with the **same name is overwritten**. This includes two items whose names become the same once characters are replaced.
- Profiles downloaded from Jamf Pro are **unsigned**. Certificates and passwords that Jamf Pro doesn't return through the API aren't included.
- **Packages** show *"Package Downloads Coming Soon"*. Package download isn't available yet.

**Permissions:** Read Scripts, Read Computer Extension Attributes, Read Mobile Device Extension Attributes, Read macOS Configuration Profiles, Read iOS Configuration Profiles.

The permission screen also lists **Read Packages** and **Read Jamf Cloud Distribution Service Files**. These are only needed for package downloads, so you can ignore them for now.
