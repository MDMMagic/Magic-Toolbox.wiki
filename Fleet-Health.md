# Fleet Health

**A one-screen overview of your Macs: how many are managed, how recently they checked in, which macOS versions they run, and how they score on key security settings.** Read-only.

## How to use it
1. **Connect to Jamf Pro** and click **Connect & Scan**. The tool checks **Read Computers** and **Read macOS Configuration Profiles**. Then click **Continue →** (or **Proceed Anyway →**) to scan.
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

![Fleet Health dashboard](images/fleet-health.png)

### Security Compliance
An overall security score, then a row for each setting with the share of Macs that comply, a progress bar, and how many Macs didn't report it:

| Setting | Complies when |
|---|---|
| **FileVault Enabled** | The startup disk is encrypted |
| **Gatekeeper Enforced** | Only App Store and identified-developer apps can run |
| **System Integrity Protection** | SIP is on |
| **Firewall Enabled** | The application firewall is on |
| **Activation Lock Enabled** | Activation Lock is on |
| **Recovery Lock Enabled** | A Recovery Lock password is set |
| **Remote Desktop Disabled** | Screen Sharing (Apple Remote Desktop) is off |
| **Auto Login Disabled** | Automatic login is off |
| **Bootstrap Token Allowed** | A Bootstrap Token is escrowed with MDM |
| **Secure Boot (Full Security)** | Secure Boot is set to Full Security |
| **External Boot Disallowed** | Booting from external media is blocked |

Scores are coloured green (95% or more), amber (80–94%) or red (under 80%). Macs that didn't report a setting are counted separately and left out of its score.

**XProtect Definitions** shows which XProtect versions your Macs have, with how many on each.

Two rows check your **configuration profiles** instead of inventory: **Login Banner** and **Password Hint Disabled**. On servers with more than 100 profiles that set login window options, the first 100 are checked and the [debug log](Preferences#debug-logging) notes it. Each shows **Configured** if a scoped macOS profile sets it (login window text, or password hints turned off), with **Via:** and the profile names, or **Not Configured**.

### Devices
Below that is a table of every computer with its name, serial number, macOS version, last check-in (**Never** if it hasn't checked in) and **Managed** or **Unmanaged**. Last check-ins over 30 days are shown in orange, and over 60 days in red. Type in **Search devices…** to filter the table.

## Export
**Export HTML** saves `FleetHealth_<server>.html` with the counts, the OS version breakdown, the security scores and the device table. **Scan Again** returns to the start.

## Tips
- Macs that haven't checked in for a long time are good candidates for clean-up. [Stale Devices](Stale-Devices) lists them with a threshold you choose, and exports them. Check them in Jamf Pro before removing anything.
- To see why a Mac isn't checking in, look at its pending commands in [MDM Command Queue](MDM-Command-Queue) and its history in [Device Logs](Device-Logs).
- To test Macs against a set of rules you choose, use [Conditional Access](Conditional-Access).

**Permissions:** Read Computers. Read macOS Configuration Profiles for the **Login Banner** and **Password Hint Disabled** rows. Without it, those rows show **Not Configured**.
