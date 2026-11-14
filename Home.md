# Magic Toolbox

**An all-in-one Jamf Pro admin suite for macOS, by [MDM Magic](https://mdmmagic.au).**

Magic Toolbox gives you 44 tools in one Mac app. They cover the jobs Jamf Pro admins keep coming back to: copying configuration between servers, creating objects, sending and scheduling MDM commands, troubleshooting devices, finding stale Macs and expiring certificates, checking patch and security compliance, finding conflicting profiles, auditing smart groups, scripts, extension attributes, Self Service and admin accounts, watching certificate and token expiry, testing firewall access, building, inspecting, signing and unsigning profiles, inspecting installers, and cleaning up test servers.

> **Download:** get the latest installer (`.pkg`) from the **[Releases page](https://github.com/MDMMagic/Magic-Toolbox/releases/latest)**. It installs **Magic Toolbox.app** in your Applications folder. See [Installation](Installation).

<img width="1200" height="750" alt="image" src="https://github.com/user-attachments/assets/a99beb1f-a39d-4700-aa7a-7d77feed09d4" />

---

## Start here

| | |
|---|---|
| 🚀 **[Installation](Installation)** | System requirements, installing the `.pkg`, updating and uninstalling |
| 🔑 **[Licensing and Trial](Licensing-and-Trial)** | The 72-hour free trial, activating a licence and moving it to another Mac |
| 🧭 **[Getting Started](Getting-Started)** | A tour of the app, connecting to Jamf Pro and saving servers |
| 🔐 **[Jamf API Permissions](Jamf-API-Permissions)** | The API role privileges each tool needs |
| ⚙️ **[Preferences](Preferences)** | Appearance, app shortcuts, report branding, profile name prefixes and debug logging |
| 📦 **[Managed Preferences](Managed-Preferences)** | Configure the app for your whole organisation with a configuration profile, with a full example |
| 👥 **[Entra ID](Entra-ID)** | Choose who sees which tools with Microsoft Entra ID groups |
| 🔒 **[Privacy and Security](Privacy-and-Security)** | What the app stores, where it stores it, and what it connects to |
| 🛡️ **[Security FAQ](Security-FAQ)** | Answers for security teams approving the tool: TLS, storage, access, write access, tokens |
| 🩺 **[Troubleshooting and FAQ](Troubleshooting-and-FAQ)** | Common problems and how to fix them |

---

## The tools

### Jamf Pro Tools
| Tool | What it does | Changes Jamf? |
|---|---|---|
| **[Clone](Clone)** | Copies policies, profiles, groups, scripts, EAs, apps and more from one server to one or more others | ✏️ Yes (destinations) |
| **[Compare](Compare)** | Compares two computers, two mobile devices, or 2–4 Jamf Pro servers, side by side | 👁️ Read-only |
| **[Wipe](Wipe)** | Makes an encrypted backup of a DEV or TEST server, then deletes the objects you choose. Includes a dry run | 🗑️ Yes (deletes) |
| **[Restore](Restore)** | Re-creates objects from an encrypted Wipe, Unused or Clone backup, or writes them back over the existing objects | ✏️ Yes (creates or updates) |
| **[Disable](Disable)** | Disables policies, Jamf Pro accounts and App Installers, and removes scope from profiles, restricted software and apps, with an encrypted undo backup | ✏️ Yes (disables) |
| **[Create](Create)** | Creates categories, policies, configuration profiles, API roles and clients, restricted software, groups, scripts and package records from one guided form | ✏️ Yes (creates) |
| **[Command](Command)** | Finds Macs or mobile devices by name or group and sends them MDM commands, now or on a schedule | ✏️ Yes (sends commands) |
| **[Broadcast Command](Broadcast-Command)** | Sends one MDM command to devices you pick on several Jamf Pro servers at once | ✏️ Yes (sends commands) |
| **[Device Logs](Device-Logs)** | Shows a device's policy logs, MDM commands, usage, audits and other history in one place | 👁️ Read-only |
| **[LAPS](LAPS)** | Shows the LAPS passwords for a Mac's managed local admin accounts, and rotates them | 👁️ Read-only (✏️ optional rotate) |
| **[MDM Command Queue](MDM-Command-Queue)** | Shows a Mac's, iPhone's or iPad's pending, failed and completed MDM commands | 👁️ Read-only |
| **[Redeploy](Redeploy)** | Reinstalls the Jamf management framework on one or more Macs | ✏️ Yes (sends commands) |
| **[Webhook Manager](Webhook-Manager)** | Lists webhooks, and turns them on or off or deletes them | ✏️ Yes (webhooks) |
| **[Self Service Descriptions](Self-Service-Descriptions)** | Writes standardised Self Service descriptions from an app name, website or script | 💻 Local only |

### Audit & Health Check
| Tool | What it does | Changes Jamf? |
|---|---|---|
| **[Profile Conflicts](Profile-Conflicts)** | Finds configuration profiles that manage the same payloads or keys on the same devices | 👁️ Read-only |
| **[Smart Group Audit](Smart-Group-Audit)** | Checks smart groups for empty, overly complex, duplicate, contradictory and looping criteria | 👁️ Read-only |
| **[Account Audit](Account-Audit)** | Lists Jamf Pro admin accounts, API roles and API clients, and flags broad-access clients and single-admin risk | 👁️ Read-only |
| **[Cert & Token Expiry](Cert-and-Token-Expiry)** | Shows when the APNs push certificate, ADE tokens and VPP tokens expire, whether an External CA is configured, and which certificates on your Macs are about to expire | 👁️ Read-only |
| **[Unused](Unused)** | Finds unused packages, scripts, static groups, extension attributes, dock items and categories, unscoped profiles, apps and restricted software, disabled policies, empty smart groups and searches, and unlinked buildings, departments and network segments | 🗑️ Optional delete (encrypted backup first) |
| **[Network Check](Network-Check)** | Tests whether this Mac can reach the endpoints Jamf, Apple, Microsoft, Google and other services need | 💻 Local only |
| **[Script Auditor](Script-Auditor)** | Lists every script with the policies that use it, and finds orphaned scripts | 👁️ Read-only |
| **[Fleet Health](Fleet-Health)** | Shows managed counts, check-in health, the top macOS versions and security compliance scores across your Macs | 👁️ Read-only |
| **[Extension Attributes](Extension-Attributes)** | Lists computer extension attributes with the smart groups that use them, and finds orphaned ones | 👁️ Read-only |
| **[Self Service Audit](Self-Service-Audit)** | Finds Self Service policies that are disabled or have no description or icon | 👁️ Read-only |
| **[Stale Devices](Stale-Devices)** | Finds Macs that haven't checked in within a number of days you choose | 👁️ Read-only |
| **[Profile Drift](Profile-Drift)** | Finds profiles installed on few Macs or none, and profiles on Macs that are no longer in Jamf Pro | 👁️ Read-only |
| **[Policy Audit](Policy-Audit)** | Lists every policy scoped to a Mac, and shows how often a policy completes or fails across its Macs | 👁️ Read-only (✏️ optional remove from scope) |
| **[Patch Compliance](Patch-Compliance)** | Shows each patch title's latest version and how many Macs are on it | 👁️ Read-only |
| **[Conditional Access](Conditional-Access)** | Checks Macs against rules you set (OS version, inventory age, FileVault, Gatekeeper, SIP, firewall) | 👁️ Read-only |
| **[Category Audit](Category-Audit)** | Finds unused categories, sites with no computers and policies with no scope | 👁️ Read-only |
| **[Pre-stage Audit](Pre-stage-Audit)** | Lists Mac and mobile device PreStage enrolments, with defaults, authentication and assigned devices | 👁️ Read-only |
| **[Enrolment Funnel](Enrolment-Funnel)** | Follows ADE devices from Apple Business or School Manager through to enrolment in Jamf Pro | 👁️ Read-only |

### Profile Builders
| Tool | What it does | Changes Jamf? |
|---|---|---|
| **[PPPC Analyser](PPPC-Analyser)** | Works out the privacy (TCC) permissions for an app or installer and builds a PPPC profile | ⬆️ Optional upload |
| **[System Extensions](System-Extensions)** | Builds system extension approval profiles | ⬆️ Optional upload |
| **[Web Content Filter](Web-Content-Filter)** | Builds content filter profiles, with the filter details filled in automatically | ⬆️ Optional upload |
| **[Notifications](Notifications)** | Builds notification settings profiles for an app | ⬆️ Optional upload |
| **[Login Item Profiles](Login-Item-Profiles)** | Builds Managed Login Items (background task) profiles | ⬆️ Optional upload |
| **[Profile Signer](Profile-Signer)** | Signs `.mobileconfig` profiles and `.pkg` installers with a certificate from your keychain | 💻 Local only |
| **[Profile Unsigner](Profile-Unsigner)** | Removes the signature from `.mobileconfig` profiles and `.pkg` installers | 💻 Local only |
| **[Profile Inspector](Profile-Inspector)** | Shows every payload and setting in a `.mobileconfig` file | 💻 Local only |

### Content & Packages
| Tool | What it does | Changes Jamf? |
|---|---|---|
| **[Inspector](Inspector)** | Looks inside `.pkg` installers and `.app` bundles: verified signatures, files, scripts, a safety review | 💻 Local only |
| **[Downloader](Downloader)** | Downloads scripts, extension attributes and configuration profiles from Jamf Pro | 👁️ Read-only |
| **[Icons](Icons)** | Collects all Self Service icons, and turns an app's icon into a PNG for Self Service | ⬆️ Optional upload |
| **[App Icon Fetcher](App-Icon-Fetcher)** | Finds an app's icon on the App Store or Wikipedia and saves it as a PNG | ⬆️ Optional upload |

On the Home screen the tools are grouped into these four categories. Click a category to open it. Right-click any tool to pin it to **Favourites** at the top.

---

## What's new in 1.2.0

- **11 new tools, 44 in all:**
  - **Jamf Pro Tools:** [Broadcast Command](Broadcast-Command), [Redeploy](Redeploy) and [Webhook Manager](Webhook-Manager).
  - **Audit & Health Check:** [Stale Devices](Stale-Devices), [Profile Drift](Profile-Drift), [Policy Audit](Policy-Audit), [Patch Compliance](Patch-Compliance), [Conditional Access](Conditional-Access), [Category Audit](Category-Audit) and [Enrolment Funnel](Enrolment-Funnel).
  - **Content & Packages:** [App Icon Fetcher](App-Icon-Fetcher).
- **New tabs in existing tools:**
  - [Command](Command) → **Scheduled Commands**: queue a command to be sent at a later time.
  - [Device Logs](Device-Logs) → **Device History**: a quick view of a Mac's policy runs, MDM commands and management history.
  - [Cert & Token Expiry](Cert-and-Token-Expiry) → **Device Certificates**: find certificates on your Macs that are about to expire.
- **Policy Scope is now [Policy Audit](Policy-Audit)**, with a new **Policy Failures** tab. Policy Scope now takes exclusions into account, and can remove a Mac from a policy's direct scope. Profiles and Entra ID mappings that list `Policy Scope` keep working. See [Managed Preferences → Tool names](Managed-Preferences#tool-names).
- **Pre-stage Audit** has moved to **Audit & Health Check**.
- **Favourites:** right-click a tool on the Home screen and choose **Pin to Favourites**. See [Getting Started](Getting-Started#favourites).
- **Saved Servers** have a **Test** button that checks a server's credentials in one click.
- **[Command](Command)** has many more commands, including Lock Computer, Wipe Computer, software updates, Bluetooth, roaming, Personal Hotspot, Set Time Zone and Recommend Software Update, and suggests devices as you type.
- **[Fleet Health](Fleet-Health)** adds security compliance scores (FileVault, Gatekeeper, SIP, firewall, Activation Lock, Recovery Lock, Secure Boot and more), XProtect versions, and login banner and password hint checks.
- **[Clone](Clone)** has a **Preview only** mode that shows what would be created and updated without changing anything.
- **[Restore](Restore)** can restore a whole folder of backup files in one go.
- **[Unused](Unused)** finds static groups and extension attributes nothing uses, and advanced searches that refer to deleted groups.
- **[Network Check](Network-Check)** tests your own Jamf Pro server, and saves sets of endpoints as profiles.
- **[Disable](Disable)** now disables Mac App Store and mobile device apps, instead of removing their scope.
- **[MDM Command Queue](MDM-Command-Queue)** now works for iPhones and iPads as well as Macs, and finds devices as you type.
- **[LAPS](LAPS)** lists every Mac straight away, with a filter, instead of a search.
- **[Account Audit](Account-Audit)** shows each API client's token lifetime, and warns when it has none.
- **[Preferences](Preferences)**: sections fold away, and the report accent colour can be any colour.

### 1.1.0

- **13 new tools, 34 in all:**
  - **Jamf Pro Tools:** [Create](Create), [Command](Command), [Device Logs](Device-Logs), [Policy Scope](Policy-Scope), [Pre-stage Audit](Pre-stage-Audit), [LAPS](LAPS), [MDM Command Queue](MDM-Command-Queue) and [Self Service Descriptions](Self-Service-Descriptions) (based on the original work by [Russ Collis](https://github.com/RussCollis)).
  - **Audit & Health Check:** [Script Auditor](Script-Auditor), [Fleet Health](Fleet-Health), [Extension Attributes](Extension-Attributes) and [Self Service Audit](Self-Service-Audit).
  - **Profile Builders:** [Profile Inspector](Profile-Inspector).
- **Licences from a configuration profile:** IT can activate Magic Toolbox on managed Macs with a `LicenseKey` in a configuration profile. Nobody needs to enter a key, and it can't be deactivated by mistake. See [Managed Preferences → Licensing](Managed-Preferences#licensing).
- **More managed settings:** pre-fill and lock the Jamf Pro server and username, set the organisation name on reports, and add a **Contact IT Support** link to About. See [Managed Preferences](Managed-Preferences).
- **[Entra ID](Entra-ID) sign-in:** people sign in with their work Microsoft account, and see only the tools their Entra ID groups allow. A helpdesk group can get Command, Device Logs and LAPS while only senior admins see Wipe and Clone.
- **[Managed Preferences](Managed-Preferences):** configure Magic Toolbox from Jamf Pro or any MDM. Show only chosen tools, hide categories, require a PIN for chosen tools, lock the appearance, and hide title bar buttons. The page includes a full example plist.
- **Custom Applications:** add shortcuts to other apps on the Home screen, or deploy them to everyone from a configuration profile. See [Preferences](Preferences#custom-applications).
- **Additional MDM Magic Tools:** the Home screen now has tiles for the MDM Reporting Tool, Sparkle Feed AutoPkg and Terraform Builder. They're found automatically in your Applications folder, with no setup. See [Preferences](Preferences#third-party-tools).

### Earlier

- **Three new tools:** [Network Check](Network-Check), [Profile Signer](Profile-Signer) and [Profile Unsigner](Profile-Unsigner).
- **Tool Lock:** require a PIN before chosen tools can be opened. See [Preferences](Preferences#tool-lock).
- **Safer write tools:** [Clone](Clone) backs up destination objects before overwriting them, [Disable](Disable) saves an undo backup, [Wipe](Wipe) has a dry run, and every change is written to a journal file as it happens. Wipe and Restore's update mode ask you to type the server name to confirm.
- **[Restore](Restore)** can update existing objects in place, opens Clone backups, and re-links restored objects to each other.
- **Profile uploads** ask before overwriting a profile with the same name. See [Uploading Profiles](Uploading-Profiles).
- **[Inspector](Inspector)** now verifies package and app signatures.
- **Incomplete results are flagged.** When something can't be read, the audit tools say so instead of reporting an all-clear, and [Unused](Unused) won't let you delete from an incomplete list.
- A tile on the Home screen opens the **MDM Reporting Tool**.
- The app asks before you quit or close the window while a tool is writing to Jamf Pro.

---

## Getting help

- **Bugs and feature requests:** [open an issue](https://github.com/MDMMagic/Magic-Toolbox/issues). Include your Magic Toolbox version, your macOS version and, if you can, a [debug log](Preferences#debug-logging).
- **Licensing and purchases:** [Buy a licence](Licensing-and-Trial#buy-a-licence)
