# Login Item Profiles

**Build a Managed Login Items profile (`com.apple.servicemanagement`) so approved launch agents, launch daemons and login items run without macOS "Background Items Added" alerts, and users can't turn them off.**

Finding the right Team ID, bundle ID or launchd label for every background item is tedious. This tool lists the items installed on your Mac so you can pick them with a click.

> The scan covers **the Mac running Magic Toolbox**. Install the software you want to manage on your own Mac (or a test Mac running Magic Toolbox) first.

The tool walks you through five steps: **Connect → Scan → Select → Confirm → Done**.

## 1. Connect
Connecting to Jamf Pro is only needed if you want to upload the finished profile.

- **Connect & Check Permissions**: signs in and checks **Create macOS Configuration Profiles**. Click **Continue →** (or **Proceed Anyway →**) to start the scan.
- **Continue Without Connecting**: skips Jamf Pro and goes straight to the scan. You can still save a `.mobileconfig` or export JSON at the end. To upload later, click **Start Over** and connect at this step.

## 2. Scan
Magic Toolbox scans this Mac for login items, launch agents and launch daemons.

| Type | Location |
|---|---|
| Launch Agents | `/Library/LaunchAgents`, `~/Library/LaunchAgents` |
| Launch Daemons | `/Library/LaunchDaemons` |
| Login Items (apps) | Apps at the top level of `/Applications`, `/Library/Application Support` and `~/Library/Application Support` |

The `~/Library` locations are only scanned after you grant home folder access (see below).

**How identifiers are found**
- **Launch agents and daemons**: the `Label` from the plist, and the program from `Program` or the first item in `ProgramArguments`.
- **Apps**: the bundle ID, name and executable from the app's `Info.plist`.
- **Team ID**: Magic Toolbox runs `/usr/bin/codesign -dvv` on the program (or on the plist, if it names no program) or on the app, and reads the `TeamIdentifier` line.

## 3. Select
Items are listed by type (Login Item, Launch Agent, Launch Daemon), each showing its name, Team ID and bundle ID or label.

- **Search** by name, Team ID or bundle ID, and filter by **Type**.
- Each type has **Select All** and **Deselect All**. **Rescan** scans the Mac again.
- **Home folder access needed**: Magic Toolbox is sandboxed, so it can't see items in your home folder until you click **Grant Access…** and choose your home folder. Access is remembered for later scans.

Tick an item to give it a rule. Two menus then appear on its row:

| Menu | Options |
|---|---|
| **Identifier** | **Team ID**, **Bundle ID** or **Label**. Only the identifiers the item has are offered |
| **Action** | **Allow**, **Deny** or **Ask** |

A new rule starts as **Allow**, using the **Team ID** if the item has one, otherwise its **Bundle ID**, otherwise its **Label**.

| Identifier | Rule type | Covers |
|---|---|---|
| **Team ID** | `TeamIdentifier` | **Everything** signed by that developer. The simplest and most robust choice |
| **Bundle ID** | `BundleIdentifier` | One app or helper |
| **Label** | `Label` | One launchd job (for launch agents and daemons) |

If you've built a profile before, your saved rules are matched to the scanned items and ticked for you, with the same identifier and action.

Click **Review Rules** when you're ready. The footer shows how many items are selected.

## 4. Confirm
- Edit the **Profile name**. It defaults to the name of your saved rule set.
- Rules are grouped under **Allow**, **Deny** and **Ask**, each showing the item, rule type and value.
- **Only Allow rules are exported or uploaded.** Deny and Ask rules are kept in your saved rules for your own reference, because Apple's Managed Login Items payload only supports allowing items.
- Warnings are shown in orange when:
  - a **Bundle ID** rule is already covered by a **Team ID** rule for the same developer (redundant, but harmless), or
  - two selected items give the **same rule** (for example, two helpers from one vendor both set to Team ID). Only one rule is created.

Tick *"I've reviewed these rules and any conflicts noted above."* and click **Save Rules**. **Back** returns to the selection.

## 5. Done
The summary shows how many Allow rules were saved.

- **Upload to Jamf Pro**: first click **Scan Instance** under **Scope & Category**, then choose a **Category** and a **Scope** (**All Computers**, or a **Computer Group**). The button stays unavailable until the scan has run and there's at least one Allow rule. The profile is named after the profile name, with your [prefix](Preferences#profile-name-prefixes) in front if you've set one, and is uploaded unsigned at **Computer** level. See [Uploading Profiles](Uploading-Profiles).
- **Save .mobileconfig…**: preview the XML, then **Copy XML** or **Save to File…** The suggested file name is the profile name without spaces.
- **Export JSON…**: a copy of your saved rules, including Deny and Ask rules, to paste into your own notes or version control.
- **Start Over** goes back to the Connect step.

The profile contains one `com.apple.servicemanagement` payload with a `Rules` array. Each Allow rule has a `RuleType` (`TeamIdentifier`, `BundleIdentifier` or `Label`), a `RuleValue` and a `Comment` (the app or item name).

Your rules are saved automatically to `profiles.json` in the app's Application Support folder (`MagicToolbox/BackgroundTaskProfiler`), and are still there next time you open the app. Saving replaces the previous rules with your latest selection.

## Tips
- **Prefer Team ID rules** unless you need to allow only part of a vendor's software. They keep working when the vendor renames a helper or adds a new one.
- For launch agents and daemons, use **Label** to target one launchd job. For apps, the **Label** option uses the app name, which isn't a launchd label, so use Team ID or Bundle ID instead.
- Check your profile on a test Mac: in Terminal, `sfltool dumpbtm` lists background items and shows whether they're managed.

**Permissions:** none for the scan and exports. To upload: Create, Read and Update macOS Configuration Profiles, plus Read Categories and Read Computer Groups for the scope and category scan. See [Jamf API Permissions](Jamf-API-Permissions#profile-builders-upload-only).
