# Login Item Profiles

**Build a Managed Login Items profile (`com.apple.servicemanagement`) so approved launch agents, launch daemons and login items run without macOS "Background Items Added" alerts, and users can't turn them off.**

Finding the right Team ID, bundle ID or launchd label for every background item is tedious. This tool lists the items installed on your Mac so you can pick identifiers with a click.

> The scan covers **the Mac running Magic Toolbox**. Install the software you want to manage on your own Mac (or a test Mac running Magic Toolbox) first.

## The layout

**Left sidebar**
- **Profile**: your saved rule sets. A *Default* set is created for you. Use **+** to add a set and **−** to delete one. Deleting a set happens straight away, with no confirmation.
- **⋯ menu**: **Export as .mobileconfig…**, **Upload to Jamf Pro…**, **Export rules as JSON…**
- **Search**: by name, Team ID, bundle ID or binary
- **Type filter**: Login Item, Launch Agent, Launch Daemon
- The list of discovered items, then **Rescan** at the bottom

![Login Item Profiles: discovered items](images/login-item-profiles.png)

**What is scanned**
| Type | Location |
|---|---|
| Launch Agents | `/Library/LaunchAgents`, `~/Library/LaunchAgents` |
| Launch Daemons | `/Library/LaunchDaemons` |
| Login Items (apps) | Apps at the top level of `/Applications`, `/Library/Application Support` and `~/Library/Application Support` |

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

3. In **Add Rule to Profile**, choose what the rule does:
   - **Allow**: runs silently. **This is the only kind included in the exported profile.**
   - **Deny** / **Ask**: kept in your rule set for your own reference, but **not exported**.
4. Edit the **Rule comment**, which is shown in Jamf Pro, then click **Add Rule**.

Magic Toolbox warns you about duplicate rules, and about Bundle ID rules that a Team ID rule for the same developer already covers.

5. From the **⋯** menu:
   - **Export as .mobileconfig…**: preview the XML, then **Copy XML** or **Save to File…**
   - **Upload to Jamf Pro…**: creates a profile named after the rule set. See [Uploading Profiles](Uploading-Profiles).
   - **Export rules as JSON…**: a copy of all your rule sets, including Deny and Ask rules, to paste into your own notes or version control.

Rule sets are saved automatically and are still there next time you open the app.

## Tips
- **Prefer Team ID rules** unless you need to allow only part of a vendor's software. They keep working when the vendor renames a helper or adds a new one.
- For launch agents and daemons, the **Bundle ID** field shows the launchd **Label**. Use the **Label** pin for launchd jobs.
- Check your profile on a test Mac: in Terminal, `sfltool dumpbtm` lists background items and shows whether they're managed.
