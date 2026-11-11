# Magic Toolbox

**An all-in-one Jamf Pro admin suite for macOS, by [MDM Magic](https://mdmmagic.au).**

Magic Toolbox gives you 34 tools in one Mac app. They cover the jobs Jamf Pro admins keep coming back to: copying configuration between servers, creating objects, sending MDM commands, troubleshooting devices, finding conflicting profiles, auditing smart groups, scripts, extension attributes, Self Service and admin accounts, watching certificate and token expiry, testing firewall access, building, inspecting, signing and unsigning profiles, inspecting installers, and cleaning up test servers.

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
| **[Command](Command)** | Finds Macs or mobile devices by name or group and sends them MDM commands | ✏️ Yes (sends commands) |
| **[Device Logs](Device-Logs)** | Shows a device's policy logs, MDM commands, usage, audits and other history in one place | 👁️ Read-only |
| **[Policy Scope](Policy-Scope)** | Lists every policy scoped to a Mac, and whether it's through All Computers, direct scoping or a group | 👁️ Read-only |
| **[Pre-stage Audit](Pre-stage-Audit)** | Lists Mac and mobile device PreStage enrolments, with defaults, authentication and assigned devices | 👁️ Read-only |
| **[LAPS](LAPS)** | Shows the LAPS passwords for a Mac's managed local admin accounts, and rotates them | 👁️ Read-only (✏️ optional rotate) |
| **[MDM Command Queue](MDM-Command-Queue)** | Shows a Mac's pending, failed and completed MDM commands | 👁️ Read-only |
| **[Self Service Descriptions](Self-Service-Descriptions)** | Writes standardised Self Service descriptions from an app name, website or script | 💻 Local only |

### Audit & Health Check
| Tool | What it does | Changes Jamf? |
|---|---|---|
| **[Profile Conflicts](Profile-Conflicts)** | Finds configuration profiles that manage the same payloads or keys on the same devices | 👁️ Read-only |
| **[Smart Group Audit](Smart-Group-Audit)** | Checks smart groups for empty, overly complex, duplicate, contradictory and looping criteria | 👁️ Read-only |
| **[Account Audit](Account-Audit)** | Lists Jamf Pro admin accounts, API roles and API clients, and flags broad-access clients and single-admin risk | 👁️ Read-only |
| **[Cert & Token Expiry](Cert-and-Token-Expiry)** | Shows when the APNs push certificate, ADE tokens and VPP tokens expire, and whether an External CA is configured | 👁️ Read-only |
| **[Unused](Unused)** | Finds unused packages, scripts, dock items and categories, unscoped profiles, apps and restricted software, disabled policies, empty smart groups and searches, and unlinked buildings, departments and network segments | 🗑️ Optional delete (encrypted backup first) |
| **[Network Check](Network-Check)** | Tests whether this Mac can reach the endpoints Jamf, Apple, Microsoft, Google and other services need | 💻 Local only |
| **[Script Auditor](Script-Auditor)** | Lists every script with the policies that use it, and finds orphaned scripts | 👁️ Read-only |
| **[Fleet Health](Fleet-Health)** | Shows managed counts, check-in health and the top macOS versions across your Macs | 👁️ Read-only |
| **[Extension Attributes](Extension-Attributes)** | Lists computer extension attributes with the smart groups that use them, and finds orphaned ones | 👁️ Read-only |
| **[Self Service Audit](Self-Service-Audit)** | Finds Self Service policies that are disabled or have no description or icon | 👁️ Read-only |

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

On the Home screen the tools are grouped into these four categories. Click a category to open it.

---

## What's new in 1.1.0

- **Licences from a configuration profile:** IT can activate Magic Toolbox on managed Macs with a `LicenseKey` in a configuration profile. Nobody needs to enter a key, and it can't be deactivated by mistake. See [Managed Preferences → Licensing](Managed-Preferences#licensing).
- **More managed settings:** pre-fill and lock the Jamf Pro server and username, set the organisation name on reports, and add a **Contact IT Support** link to About. See [Managed Preferences](Managed-Preferences).
- **[Entra ID](Entra-ID) sign-in:** people sign in with their work Microsoft account, and see only the tools their Entra ID groups allow. A helpdesk group can get Command, Device Logs and LAPS while only senior admins see Wipe and Clone.
- **[Managed Preferences](Managed-Preferences):** configure Magic Toolbox from Jamf Pro or any MDM. Show only chosen tools, hide categories, require a PIN for chosen tools, lock the appearance, and hide title bar buttons. The page includes a full example plist.
- **Custom Applications:** add shortcuts to other apps on the Home screen, or deploy them to everyone from a configuration profile. See [Preferences](Preferences#custom-applications).
- **Additional MDM Magic Tools:** the Home screen now has tiles for the MDM Reporting Tool, Sparkle Feed AutoPkg and Terraform Builder. They're found automatically in your Applications folder, with no setup. See [Preferences](Preferences#third-party-tools).
- **SS Description Manager is now [Self Service Descriptions](Self-Service-Descriptions).**
- **Connect Config has been removed.**

### 1.0.5

- **13 new tools, 34 in all:**
  - **Jamf Pro Tools:** [Create](Create), [Command](Command), [Device Logs](Device-Logs), [Policy Scope](Policy-Scope), [Pre-stage Audit](Pre-stage-Audit), [LAPS](LAPS), [MDM Command Queue](MDM-Command-Queue) and [Self Service Descriptions](Self-Service-Descriptions) (previously SS Description Manager, based on the original work by [Russ Collis](https://github.com/RussCollis)).
  - **Audit & Health Check:** [Script Auditor](Script-Auditor), [Fleet Health](Fleet-Health), [Extension Attributes](Extension-Attributes) and [Self Service Audit](Self-Service-Audit).
  - **Profile Builders:** [Profile Inspector](Profile-Inspector).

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
