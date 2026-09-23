# Login Item Profiles

**Build a Managed Login Items profile (`com.apple.servicemanagement`) so approved launch agents, launch daemons and login items run without macOS "Background Items Added" alerts, and users can't turn them off.**

Finding the right Team ID, bundle ID or launchd label for every background item is tedious. This tool lists the items installed on your Mac so you can pick identifiers with a click.

> The scan covers **the Mac running Magic Toolbox**. Install the software you want to manage on your own Mac (or a test Mac running Magic Toolbox) first.

## The layout

**Left sidebar**
- **Profile**: your saved rule sets. A *Default* set is created for you. Use **+** to add a set and **−** to delete the selected one. **−** only appears when you have more than one set. Deleting a set happens straight away, with no confirmation.
- **⋯ menu**: **Export as .mobileconfig…**, **Upload to Jamf Pro…**, **Export rules as JSON…**
- **Search**: by name, Team ID, bundle ID or binary
- **Type** and **Status** filters: **All types**, Login Item, Launch Agent, Launch Daemon, Managed; **All statuses**, Allow, Deny, Ask
- The list of discovered items, then **Rescan** at the bottom
- **Home folder access needed**: Magic Toolbox is sandboxed, so it can't see items in your home folder until you click **Grant Access…** and choose your home folder. Access is remembered for later scans.

![Login Item Profiles: discovered items](images/login-item-profiles.png)

**What is scanned**
| Type | Location |
|---|---|
| Launch Agents | `/Library/LaunchAgents`, `~/Library/LaunchAgents` |
| Launch Daemons | `/Library/LaunchDaemons` |
| Login Items (apps) | Apps at the top level of `/Applications`, `/Library/Application Support` and `~/Library/Application Support` |

The `~/Library` locations are only scanned after you grant home folder access.

**How identifiers are found**
- **Launch agents and daemons**: the `Label` from the plist, and the program from `Program` or the first item in `ProgramArguments`.
- **Apps**: the bundle ID, name and executable from the app's `Info.plist`.
- **Team ID**: Magic Toolbox runs `/usr/bin/codesign -dvv` on the program (or on the plist, if it names no program) or on the app, and reads the `TeamIdentifier` line. Items without one show *No team ID*.

**Right-hand pane**: select an item to see its identifiers, its binary and path, and any rules it already has in the current set.

![Login Item Profiles: item details](images/login-item-profiles-detail.png)

## Building a profile
1. Select an item.
2. Under **MDM Identifier Fields**, click the **pin** next to the identifier you want to use:

| Identifier | Rule type | Covers |
|---|---|---|
| **Team ID** | `TeamIdentifier` | **Everything** signed by that developer. The simplest and most robust choice |
| **Bundle ID** | `BundleIdentifier` | One app or helper |
| **Label** | `Label` | One launchd job (for launch agents and daemons) |

3. In **Add Rule to Profile**, under **What should this rule do?**, choose what the rule does:
   - **Allow**: runs silently. **This is the only kind included in the exported profile.**
   - **Deny** / **Ask**: kept in your rule set for your own reference, but **not exported**.
4. Edit the **Rule comment (shown in Jamf Pro)**, then click **Add Rule**. It starts as the app or item name. If you clear it, the rule value is used as the comment.

Magic Toolbox won't add a rule that's already in the set. It warns you, but still lets you add the rule, when a Team ID rule for the same developer already covers a Bundle ID rule, or when a new Team ID rule may make existing Bundle ID rules redundant.

To remove a rule, click **−** next to it in the right-hand pane. Clicking a filled pin only removes the pin: the rule stays in the set.

5. From the **⋯** menu:
   - **Export as .mobileconfig…**: preview the XML, then **Copy XML** or **Save to File…** The suggested file name is the app name when all the Allow rules match one app, otherwise the rule set name.
   - **Upload to Jamf Pro…**: creates a profile named after the rule set, with your [prefix](Preferences#profile-name-prefixes) in front if you've set one. It's unavailable until the set has at least one Allow rule. The profile is uploaded unsigned, at **Computer** level, with no scope or category. See [Uploading Profiles](Uploading-Profiles).
   - **Export rules as JSON…**: a copy of all your rule sets, including Deny and Ask rules, to paste into your own notes or version control.

The profile contains one `com.apple.servicemanagement` payload with a `Rules` array. Each Allow rule has a `RuleType` (`TeamIdentifier`, `BundleIdentifier` or `Label`), a `RuleValue` and a `Comment`.

Rule sets are saved automatically to `profiles.json` in the app's Application Support folder (`MagicToolbox/BackgroundTaskProfiler`), and are still there next time you open the app.

## Tips
- **Prefer Team ID rules** unless you need to allow only part of a vendor's software. They keep working when the vendor renames a helper or adds a new one.
- For launch agents and daemons, the **Bundle ID** field shows the launchd **Label**. Use the **Label** pin for launchd jobs. For apps, the **Label** field shows the app name, which isn't a launchd label, so don't pin it.
- Check your profile on a test Mac: in Terminal, `sfltool dumpbtm` lists background items and shows whether they're managed.
