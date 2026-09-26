# Magic Toolbox

**An all-in-one Jamf Pro admin suite for macOS, by [MDM Magic](https://mdmmagic.au).**

Magic Toolbox gives you 18 tools in one Mac app. They cover the jobs Jamf Pro admins keep coming back to: copying configuration between servers, finding conflicting profiles, auditing smart groups and admin accounts, watching certificate and token expiry, building privacy and system extension profiles, inspecting installers, and cleaning up test servers.

> **Download:** get the latest installer (`.pkg`) from the **[Releases page](https://github.com/MDMMagic/Magic-Toolbox/releases/latest)**. It installs **Magic Toolbox.app** in your Applications folder. See [Installation](Installation).

![Magic Toolbox home screen](images/home.png)

---

## Start here

| | |
|---|---|
| 🚀 **[Installation](Installation)** | System requirements, installing the `.pkg`, updating and uninstalling |
| 🔑 **[Licensing and Trial](Licensing-and-Trial)** | The 72-hour free trial, activating a licence and moving it to another Mac |
| 🧭 **[Getting Started](Getting-Started)** | A tour of the app, connecting to Jamf Pro and saving servers |
| 🔐 **[Jamf API Permissions](Jamf-API-Permissions)** | The API role privileges each tool needs |
| ⚙️ **[Preferences](Preferences)** | Appearance, report branding, profile name prefixes and debug logging |
| 🔒 **[Privacy and Security](Privacy-and-Security)** | What the app stores, where it stores it, and what it connects to |
| 🛡️ **[Security FAQ](Security-FAQ)** | Answers for security teams approving the tool: TLS, storage, access, write access, tokens |
| 🩺 **[Troubleshooting and FAQ](Troubleshooting-and-FAQ)** | Common problems and how to fix them |

---

## The tools

### Across Jamf Pro servers
| Tool | What it does | Changes Jamf? |
|---|---|---|
| **[Clone](Clone)** | Copies policies, profiles, groups, scripts, EAs, apps and more from one server to one or more others | ✏️ Yes (destinations) |
| **[Compare](Compare)** | Compares two computers, two mobile devices, or 2–4 Jamf Pro servers, side by side | 👁️ Read-only |
| **[Wipe](Wipe)** | Makes an encrypted backup of a DEV or TEST server, then deletes the objects you choose | 🗑️ Yes (deletes) |
| **[Restore](Restore)** | Re-creates objects from an encrypted Wipe or Unused backup file | ✏️ Yes (creates) |
| **[Disable](Disable)** | Disables policies, Jamf Pro accounts and App Installers, and removes scope from profiles, restricted software and apps, without deleting anything | ✏️ Yes (disables) |

### Audit and health checks
| Tool | What it does | Changes Jamf? |
|---|---|---|
| **[Profile Conflicts](Profile-Conflicts)** | Finds configuration profiles that manage the same payloads or keys on the same devices | 👁️ Read-only |
| **[Smart Group Audit](Smart-Group-Audit)** | Checks smart groups for empty, overly complex, duplicate, contradictory and looping criteria | 👁️ Read-only |
| **[Account Audit](Account-Audit)** | Lists Jamf Pro admin accounts, API roles and API clients, and flags broad-access clients and single-admin risk | 👁️ Read-only |
| **[Cert & Token Expiry](Cert-and-Token-Expiry)** | Shows when the APNs push certificate, ADE tokens and VPP tokens expire, and whether an External CA is configured | 👁️ Read-only |
| **[Unused](Unused)** | Finds unused packages, scripts, dock items and categories, unscoped profiles, apps and restricted software, disabled policies, empty smart groups and searches, and unlinked buildings, departments and network segments | 🗑️ Optional delete (encrypted backup first) |

### Profile builders
| Tool | What it does | Changes Jamf? |
|---|---|---|
| **[PPPC Analyser](PPPC-Analyser)** | Works out the privacy (TCC) permissions for an app or installer and builds a PPPC profile | ⬆️ Optional upload |
| **[System Extensions](System-Extensions)** | Builds system extension approval profiles | ⬆️ Optional upload |
| **[Web Content Filter](Web-Content-Filter)** | Builds content filter profiles, with the filter details filled in automatically | ⬆️ Optional upload |
| **[Notifications](Notifications)** | Builds notification settings profiles for an app | ⬆️ Optional upload |
| **[Login Item Profiles](Login-Item-Profiles)** | Builds Managed Login Items (background task) profiles | ⬆️ Optional upload |

### Content and packages
| Tool | What it does | Changes Jamf? |
|---|---|---|
| **[Inspector](Inspector)** | Looks inside `.pkg` installers and `.app` bundles: signing, files, scripts, a safety review | 💻 Local only |
| **[Downloader](Downloader)** | Downloads scripts, extension attributes and configuration profiles from Jamf Pro | 👁️ Read-only |
| **[Icons](Icons)** | Collects all Self Service icons, and turns an app's icon into a PNG for Self Service | ⬆️ Optional upload |

---

## Getting help

- **Bugs and feature requests:** [open an issue](https://github.com/MDMMagic/Magic-Toolbox/issues). Include your Magic Toolbox version, your macOS version and, if you can, a [debug log](Preferences#debug-logging).
- **Licensing and purchases:** [mdmmagic.au](https://mdmmagic.au)
