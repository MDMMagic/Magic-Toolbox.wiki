# Fleet Health

**A one-screen overview of your Macs: how many are managed, how recently they checked in, and which macOS versions they run.** Read-only.

## How to use it
1. **Connect to Jamf Pro** and click **Connect & Scan**. There's no permission screen: the tool reads the computer list straight away.
2. The dashboard opens when the scan finishes.

## The dashboard

Counts at the top:

| Count | Meaning |
|---|---|
| **Total** | Every computer in Jamf Pro |
| **Managed** | Computers marked as managed |
| **Checked In Today** | Computers that checked in within the last 24 hours |
| **>30 Days** | Computers that haven't checked in for more than 30 days, or never have |
| **>60 Days** | Computers that haven't checked in for more than 60 days, or never have |

**Top OS Versions** shows the ten most common macOS versions, with how many Macs run each.

Below that is a table of every computer with its name, serial number, macOS version, last check-in (**Never** if it hasn't checked in) and **Managed** or **Unmanaged**. Last check-ins over 30 days are shown in orange, and over 60 days in red. Type in **Search devices…** to filter the table.

## Export
**Export HTML** saves `FleetHealth_<server>.html` with the counts, the OS version breakdown and the device table. **Scan Again** returns to the start.

## Tips
- Macs that haven't checked in for a long time are good candidates for clean-up. Check them in Jamf Pro before removing anything.
- To see why a Mac isn't checking in, look at its pending commands in [MDM Command Queue](MDM-Command-Queue) and its history in [Device Logs](Device-Logs).

**Permissions:** Read Computers.
