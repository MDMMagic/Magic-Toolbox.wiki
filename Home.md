# Magic Toolbox

**An all-in-one Jamf Pro admin suite for macOS, by [MDM Magic](https://mdmmagic.au).**

Magic Toolbox gives you 44 tools in one Mac app. They cover the jobs Jamf Pro admins keep coming back to: copying configuration between servers, creating objects, sending and scheduling MDM commands, troubleshooting devices, finding stale Macs and expiring certificates, checking patch and security compliance, finding conflicting profiles, auditing smart groups, scripts, extension attributes, Self Service and admin accounts, watching certificate and token expiry, testing firewall access, building, inspecting, signing and unsigning profiles, inspecting installers, and cleaning up test servers.

> **Download:** get the latest installer (`.pkg`) from the **[Releases page](https://github.com/MDMMagic/Magic-Toolbox/releases/latest)**. It installs **Magic Toolbox.app** in your Applications folder. See [Installation](Installation).

<img width="1100" alt="The Magic Toolbox Home screen" src="images/home.png" />

---

## Start here

| | |
|---|---|
| 🚀 **[Installation](Installation)** | System requirements, installing the `.pkg`, updating and uninstalling |
| 🔑 **[Licensing and Trial](Licensing-and-Trial)** | The 7-day free trial, Demo Mode, activating a licence and moving it to another Mac |
| 🧭 **[Getting Started](Getting-Started)** | A tour of the app, connecting to Jamf Pro and saving servers |
| 🔐 **[Jamf API Permissions](Jamf-API-Permissions)** | The API role privileges each tool needs |
| ⚙️ **[Preferences](Preferences)** | Appearance, app shortcuts, report branding, profile name prefixes and debug logging |
| 📦 **[Managed Preferences](Managed-Preferences)** | Configure the app for your whole organisation with a configuration profile, with a full example |
| 👥 **[Entra ID](Entra-ID)** | Choose who sees which tools with Microsoft Entra ID groups |
| 🔒 **[Privacy and Security](Privacy-and-Security)** | What the app stores, where it stores it, and what it connects to |
| 🛡️ **[Security FAQ](Security-FAQ)** | Answers for security teams approving the tool: TLS, storage, access, write access, tokens |
| 🩺 **[Troubleshooting and FAQ](Troubleshooting-and-FAQ)** | Common problems and how to fix them |
| 🔌 **[Jamf Integration Reference](Jamf-Integration-Reference)** | The Jamf APIs and endpoints the app uses, its User-Agent, and how it limits load on Jamf Pro |
| 📱 **[Magic Toolbox for iPhone and iPad](Magic-Toolbox-for-iPhone-and-iPad)** | The App Store app for iOS and iPadOS, and its Managed App Configuration |
| 💬 **[Support](Support)** | How to get help, report a bug or contact MDM Magic |

---

## The tools

### Jamf Pro Tools

![Jamf Pro Tools on the Home screen](images/home-jamf-pro-tools.png)

| Tool | What it does | Changes Jamf? |
|---|---|---|
| **[Clone](Clone)** | Copies policies, profiles, groups, scripts, EAs, apps and more from one server to one or more others | ✏️ Yes (destinations) |
| **[Compare](Compare)** | Compares two computers, two mobile devices, or 2–4 Jamf Pro servers, side by side | 👁️ Read-only |
| **[Wipe](Wipe)** | Makes an encrypted backup of a DEV or TEST server, then deletes the objects you choose. Includes a dry run | 🗑️ Yes (deletes) |
| **[Restore](Restore)** | Re-creates objects from an encrypted Wipe, Unused or Clone backup, or writes them back over the existing objects | ✏️ Yes (creates or updates) |
| **[Disable](Disable)** | Disables policies, Jamf Pro accounts and App Installers, and removes scope from profiles, restricted software and apps, with an encrypted undo backup | ✏️ Yes (disables) |
| **[Create](Create)** | Creates categories, policies, configuration profiles, API roles and clients, restricted software, groups, scripts and package records from one guided form, plus Jamf Platform Blueprints and Compliance Benchmarks | ✏️ Yes (creates) |
| **[Command](Command)** | Finds Macs or mobile devices by name or group and sends them MDM commands, now or on a schedule | ✏️ Yes (sends commands) |
| **[Broadcast Command](Broadcast-Command)** | Sends one MDM command to devices you pick on several Jamf Pro servers at once | ✏️ Yes (sends commands) |
| **[Device Logs](Device-Logs)** | Shows a device's policy logs, MDM commands, usage, audits and other history in one place | 👁️ Read-only |
| **[LAPS](LAPS)** | Shows the LAPS passwords for a Mac's managed local admin accounts, and rotates them | 👁️ Read-only (✏️ optional rotate) |
| **[MDM Command Queue](MDM-Command-Queue)** | Shows a Mac's, iPhone's or iPad's pending, failed and completed MDM commands | 👁️ Read-only |
| **[Redeploy](Redeploy)** | Reinstalls the Jamf management framework on one or more Macs | ✏️ Yes (sends commands) |
| **[Webhook Manager](Webhook-Manager)** | Lists webhooks, and turns them on or off or deletes them | ✏️ Yes (webhooks) |
| **[Self Service Descriptions](Self-Service-Descriptions)** | Writes standardised Self Service descriptions from an app name, website or script | 💻 Local only |

### Audit & Health Check

![Audit & Health Check on the Home screen](images/home-audit-health-check.png)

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

![Profile Builders on the Home screen](images/home-profile-builders.png)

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

![Content & Packages on the Home screen](images/home-content-packages.png)

| Tool | What it does | Changes Jamf? |
|---|---|---|
| **[Inspector](Inspector)** | Looks inside `.pkg` installers and `.app` bundles: verified signatures, files, scripts, a safety review | 💻 Local only |
| **[Downloader](Downloader)** | Downloads scripts, extension attributes and configuration profiles from Jamf Pro | 👁️ Read-only |
| **[Icons](Icons)** | Collects all Self Service icons, and turns an app's icon into a PNG for Self Service | ⬆️ Optional upload |
| **[App Icon Fetcher](App-Icon-Fetcher)** | Finds an app's icon on the App Store or Wikipedia and saves it as a PNG | ⬆️ Optional upload |

On the Home screen the tools are grouped into these four categories. Click a category to open it. Right-click any tool to pin it to **Favourites** at the top.

---

## What's new in 1.2.0

- **7-day free trial.** The trial is now 7 days instead of 72 hours. If MDM Magic has given you a trial extension code, enter it where you'd enter a licence key to extend the trial to 14 days. See [Licensing and Trial](Licensing-and-Trial#the-free-trial).
- **Demo Mode.** Try every Jamf Pro tool against two demo servers with realistic mock data, without connecting to a real Jamf Pro server. Switch it on in [Preferences](Preferences#demo-mode). When the trial ends without a licence, the app stays in Demo Mode until you activate one. See [Licensing and Trial](Licensing-and-Trial#after-the-trial-demo-mode).
- **Jamf Platform Blueprints and Compliance Benchmarks in [Create](Create#jamf-platform-blueprints-and-compliance-benchmarks).** Add optional Jamf Platform API credentials at the Connect step to create a Blueprint (with an option to deploy it straight away) or a Compliance Benchmark.
- **Saved Servers for the Jamf Platform API.** **Manage Servers…** has a second tab, **Jamf Platform API**, for saving Platform API credentials. See [Getting Started](Getting-Started#jamf-platform-api-profiles).
- **Jamf API requests identify Magic Toolbox.** Every request to Jamf Pro and the Jamf Platform API carries the User-Agent `MagicToolbox-macOS/<version>`, so Jamf and your server logs can tell Magic Toolbox traffic apart. See [Jamf Integration Reference](Jamf-Integration-Reference#user-agent).
- **Command and Broadcast Command:**
  - Broadcast Command starts with a **Connect** step and a permission check. The server you connect to is always a target, and you can add your other saved servers.
  - Lock Device and Wipe Device need a 6-digit PIN, and Enable Lost Mode needs a message and phone number.
  - **Set Activation Lock** now allows or prevents Activation Lock, and **Refresh Cellular Plans** is new for mobile devices.
  - Download Updates, Download & Install Updates (Macs) and Set Wallpaper (mobile devices) have been removed.
- **Permission screens** in [Cert & Token Expiry](Cert-and-Token-Expiry) and [Login Item Profiles](Login-Item-Profiles). The Connect buttons in every tool are now just **Connect**.
- **Saved Servers** asks before deleting a server.
- **Fixes and hardening:**
  - [Clone](Clone) no longer stops when copying an object whose destination scope it keeps (**No Scope**). If the destination returns something it can't read, it shows an error instead.
  - [Entra ID](Entra-ID) sign-in no longer signs you out during a short network outage. You're only signed out when Microsoft rejects the sign-in.
  - [Self Service Descriptions](Self-Service-Descriptions) won't look up local or private network addresses (for example `localhost`, `192.168.x.x` or `169.254.169.254`).
  - [Wipe](Wipe) clears the previous scan if the backup step fails, so a new scan never shows old results.
  - [Downloader](Downloader) no longer keeps spinning when you switch object type while a list is loading.
  - [Stale Devices](Stale-Devices) CSV exports handle device names that contain quotation marks.
  - Tools that page through large servers (Fleet Health, Conditional Access, Enrolment Funnel, LAPS, Smart Group Audit, Device Certificates) stop at a safe upper limit instead of looping on a server that keeps returning pages.

## What's new in 1.1.0

- **23 new tools, 44 in all:**
  - **Jamf Pro Tools:** [Create](Create), [Command](Command), [Broadcast Command](Broadcast-Command), [Device Logs](Device-Logs), [LAPS](LAPS), [MDM Command Queue](MDM-Command-Queue), [Redeploy](Redeploy), [Webhook Manager](Webhook-Manager) and [Self Service Descriptions](Self-Service-Descriptions) (based on the original work by [Russ Collis](https://github.com/RussCollis)).
  - **Audit & Health Check:** [Script Auditor](Script-Auditor), [Fleet Health](Fleet-Health), [Extension Attributes](Extension-Attributes), [Self Service Audit](Self-Service-Audit), [Stale Devices](Stale-Devices), [Profile Drift](Profile-Drift), [Policy Audit](Policy-Audit), [Patch Compliance](Patch-Compliance), [Conditional Access](Conditional-Access), [Category Audit](Category-Audit), [Pre-stage Audit](Pre-stage-Audit) and [Enrolment Funnel](Enrolment-Funnel).
  - **Profile Builders:** [Profile Inspector](Profile-Inspector).
  - **Content & Packages:** [App Icon Fetcher](App-Icon-Fetcher).
- **Tabs inside tools:**
  - [Command](Command) → **Scheduled Commands**: queue a command to be sent at a later time.
  - [Device Logs](Device-Logs) → **Device History**: a quick view of a Mac's policy runs, MDM commands and management history.
  - [Policy Audit](Policy-Audit) → **Policy Scope** (every policy scoped to a Mac, including exclusions) and **Policy Failures** (how often one policy completes or fails across its Macs).
  - [Cert & Token Expiry](Cert-and-Token-Expiry) → **Device Certificates**: find certificates on your Macs that are about to expire.
- **Favourites:** right-click a tool on the Home screen and choose **Pin to Favourites**. See [Getting Started](Getting-Started#favourites).
- **Saved Servers** have a **Test** button that checks a server's credentials in one click.
- **Licences from a configuration profile:** IT can activate Magic Toolbox on managed Macs with a `LicenseKey` in a configuration profile. Nobody needs to enter a key, and it can't be deactivated by mistake. See [Managed Preferences → Licensing](Managed-Preferences#licensing).
- **[Managed Preferences](Managed-Preferences):** configure Magic Toolbox from Jamf Pro or any MDM. Show only chosen tools, hide categories, require a PIN for chosen tools, pre-fill and lock the Jamf Pro server and username, set the organisation name on reports, add a **Contact IT Support** link to About, lock the appearance, and hide title bar buttons. The page includes a full example plist.
- **[Entra ID](Entra-ID) sign-in:** people sign in with their work Microsoft account, and see only the tools their Entra ID groups allow. A helpdesk group can get Command, Device Logs and LAPS while only senior admins see Wipe and Clone.
- **Custom Applications:** add shortcuts to other apps on the Home screen, or deploy them to everyone from a configuration profile. See [Preferences](Preferences#custom-applications).
- **Additional MDM Magic Tools:** the Home screen has tiles for the MDM Reporting Tool, Sparkle Feed AutoPkg and Terraform Builder. They're found automatically in your Applications folder, with no setup. See [Preferences](Preferences#third-party-tools).
- **Improvements to existing tools:**
  - **[Clone](Clone)** has a **Preview only** mode that shows what would be created and updated without changing anything.
  - **[Restore](Restore)** can restore a whole folder of backup files in one go.
  - **[Unused](Unused)** finds static groups and extension attributes nothing uses, and advanced searches that refer to deleted groups.
  - **[Disable](Disable)** disables Mac App Store and mobile device apps, instead of removing their scope.
  - **[Network Check](Network-Check)** tests your own Jamf Pro server, and saves sets of endpoints as profiles.
  - **[Account Audit](Account-Audit)** shows each API client's token lifetime, and warns when it has none.
  - **[Login Item Profiles](Login-Item-Profiles)** inspects the apps (and `.plist` files) you drop in, instead of scanning the whole Mac. It no longer needs access to your home folder.
  - **[Preferences](Preferences)**: sections fold away, and the report accent colour can be any colour.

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
- **Everything else:** email [info@mdmmagic.au](mailto:info@mdmmagic.au). See [Support](Support).
- **Licensing and purchases:** [Buy a licence](Licensing-and-Trial#buy-a-licence)
