# Jamf API Permissions

Magic Toolbox works with either a **Jamf Pro API client** (recommended) or a **Jamf Pro user account**. Give the account only the privileges for the tools you use.

At the start of each session, the app shows which privileges are **Allowed** and which are **Denied**. Usually you can click **Proceed Anyway →** if something is missing, but any action that needs it will fail. There are two exceptions:
- If the app can't read the account's own privileges (see below), you have to fix that first. You go back to the Connect step with a message that names the missing privilege.
- Profile uploads stop if **Create macOS Configuration Profiles** is missing, or if the app can't read the account's privileges.

> For the API endpoints behind each tool, see [Jamf Integration Reference](Jamf-Integration-Reference#endpoints-by-tool).

> Privilege names below match the ones in **Jamf Pro → Settings → System → API Roles and Clients**. Jamf sometimes renames privileges between versions. If a name doesn't match exactly, pick the nearest one.

## Privileges every account needs

To show you the permission check, and before every profile upload, Magic Toolbox reads the account's own privileges. That needs:

| Account type | Extra privilege needed |
|---|---|
| API client | **Read API Integrations** and **Read API Roles** |
| Username & password | **Read Accounts** |

For an API client, the app finds the API client whose Client ID matches yours, then collects the privileges from every API role assigned to it. For a username and password, it finds the account with that username and reads its privileges.

If these privileges are missing, the app tells you which privilege to add and where to find it in Jamf Pro.

> **Username & password accounts:** the check reads the privileges assigned to the account. If the account is set to **Group Access**, it also combines the privileges of every local Jamf Pro account group the account belongs to. Privileges that come from an **LDAP** group can't be read through the API, so the check stops with a message explaining that. Profile uploads can't skip this check, so they're refused. An API client avoids this.

The **[Compare](Compare)** tool is an exception. It tests access by making a read request to each endpoint it uses, so it doesn't need the extra privileges above. In Instances mode it only tests the first server. An unexpected error from a test request is shown as *Denied*, not *Allowed*.

---

## By tool

### Read-only tools

| Tool | Privileges |
|---|---|
| **[Compare](Compare)**: Computers mode | Read Computers, Read Policies, Read macOS Configuration Profiles, Read Smart Computer Groups, Read Static Computer Groups |
| **[Compare](Compare)**: Mobile Devices mode | Read Mobile Devices, Read Mobile Device Applications, Read iOS Configuration Profiles, Read Smart Mobile Device Groups, Read Static Mobile Device Groups |
| **[Compare](Compare)**: Instances mode | Read Policies, Read macOS Configuration Profiles, Read Smart Computer Groups, Read Static Computer Groups, Read Scripts, Read Computer Extension Attributes, Read Packages (on **each** server) |
| **[Profile Conflicts](Profile-Conflicts)** | Read macOS Configuration Profiles, Read iOS Configuration Profiles |
| **[Smart Group Audit](Smart-Group-Audit)** | Read Smart Computer Groups, Read Smart Mobile Device Groups |
| **[Account Audit](Account-Audit)** | Read Accounts (accounts and account groups), Read API Integrations, Read API Roles |
| **[Cert & Token Expiry](Cert-and-Token-Expiry)** | Read access to Jamf Pro notifications (used for the push certificate warning), PKI (certificate authority), Automated Device Enrollment and Volume Purchasing Locations (or Volume Purchasing accounts in the Classic API, used if the Jamf Pro API list fails). The permission screen checks these four. Anything it can't read shows as **Unknown** (the External CA row shows **Could not fetch**). The **Device Certificates** tab needs Read Computers |
| **[Downloader](Downloader)** | Read Scripts, Read Computer Extension Attributes, Read Mobile Device Extension Attributes, Read macOS Configuration Profiles, Read iOS Configuration Profiles, Read Packages. To download package files from Jamf Cloud: **Read Jamf Cloud Distribution Service Files** |
| **[Icons](Icons)**: scan | Read Policies. Optional: read access to Self Service branding and Enrollment Customizations to include branding images |
| **[Device Logs](Device-Logs)** | Read Computers (Macs and the Device History tab), Read Mobile Devices (mobile devices) |
| **[Policy Audit](Policy-Audit)** | Read Computers, Read Policies (both tabs). **Update Policies** only to use **Remove from scope** (see below). The Policy Scope permission screen lists it, so read-only accounts see it as *Denied* |
| **[Pre-stage Audit](Pre-stage-Audit)** | Read Computer PreStage Enrollments, Read Mobile Device PreStage Enrollments |
| **[MDM Command Queue](MDM-Command-Queue)** | Read Computers (Macs), Read Mobile Devices (iPhones and iPads) |
| **[LAPS](LAPS)**: view | Read Computers, View Local Admin Password |
| **[Script Auditor](Script-Auditor)** | Read Scripts, Read Policies |
| **[Fleet Health](Fleet-Health)** | Read Computers. Read macOS Configuration Profiles for the login banner and password hint checks |
| **[Extension Attributes](Extension-Attributes)** | Read Computer Extension Attributes, Read Smart Computer Groups |
| **[Self Service Audit](Self-Service-Audit)** | Read Policies |
| **[Stale Devices](Stale-Devices)** | Read Computers |
| **[Profile Drift](Profile-Drift)** | Read Computers, Read macOS Configuration Profiles |
| **[Patch Compliance](Patch-Compliance)** | Read Patch Management Software Titles |
| **[Conditional Access](Conditional-Access)** | Read Computers |
| **[Category Audit](Category-Audit)** | Read Categories, Read Sites, Read Scripts, Read Packages, Read Policies, Read Computers. Also Read macOS and iOS Configuration Profiles, which aren't on the permission screen |
| **[Enrolment Funnel](Enrolment-Funnel)** | Read Computers, Read Automated Device Enrollment, Read Computer PreStage Enrollments. Read Mobile Devices to match iPhones and iPads |

### Tools that change Jamf Pro

| Tool | Privileges |
|---|---|
| **[Clone](Clone)**: source server | **Read** for every object type you clone. The check lists all 18 types, so you can ignore *Denied* rows for types you don't clone |
| **[Clone](Clone)**: destination server(s) | **Read, Create, Update** for every object type you clone, plus **Create** for Categories, Scripts and Extension Attributes (created automatically as dependencies), **Read Packages** (to check for missing packages) and icon upload access (to copy Self Service icons) |
| **[Wipe](Wipe)** | **Read, Delete** for every object type you plan to wipe. The check lists every type. The Computer Groups and Mobile Device Groups rows check the *Smart* group privileges only, so add the matching *Static* group privileges too if you wipe static groups. The App Installers row checks the Mac Applications privileges. **Jamf Pro Accounts** needs Read/Delete Accounts, and **Jamf Users** needs Read/Delete User (Jamf Pro names this privilege in the singular) |
| **[Disable](Disable)** | **Read, Update** for every type you disable: Policies, Accounts, macOS Configuration Profiles, iOS Configuration Profiles, Restricted Software, Mac Applications, Mobile Device Applications. For **App Installers**, any one of Read Mac Apps, Read Mac Applications or Read App Installers counts, and the same for Update. Undo needs the same Update privileges |
| **[Restore](Restore)** | **Read, Create** for every object type in the backup. In **Update existing objects** mode, **Read, Update** instead. The permission screen checks the ones for the mode you chose |
| **[Create](Create)** | **Create** for each type you create: Categories, Policies, macOS Configuration Profiles, iOS Configuration Profiles, API Roles, API Integrations (API clients), Restricted Software, Smart and Static Computer Groups, Smart and Static Mobile Device Groups, Scripts, Packages. Plus **Read** for the categories, packages, scripts, groups and API roles the form lists. **Blueprints** and **Compliance Benchmarks** use a separate Jamf Platform API client instead (see [Create → Permissions](Create#permissions)) |
| **[Command](Command)** | Read Computers or Read Mobile Devices, plus Read Smart and Static Computer (or Mobile Device) Groups to search by group. To send, the **Send … Command** privilege for each command you use, under Jamf Pro Server Actions, and the Managed Software Updates privileges for the software update commands. The permission screen checks the Read privileges, and that the account has at least one computer and one mobile device send privilege. **Scheduled Commands** need the same privileges on the account you enter when scheduling |
| **[Broadcast Command](Broadcast-Command)** | On **each** saved server: Read Computers or Read Mobile Devices, plus the **Send … Command** privilege for the command. The permission screen checks Read Computers and Read Mobile Devices on the server you connect to |
| **[Redeploy](Redeploy)** | Read Computers, Send Computer Remote Command to Install Package |
| **[Webhook Manager](Webhook-Manager)** | Read Webhooks. **Update Webhooks** to turn them on or off, and **Delete Webhooks** to delete them. The permission screen only checks read access |
| **[Policy Audit](Policy-Audit)**: Remove from scope | **Update Policies**, as well as the read privileges |
| **[LAPS](LAPS)**: rotate | Rotate Local Admin Password, as well as the view privileges |
| **[Unused](Unused)** | **Read** for each category you scan: Packages, Scripts, Policies, macOS Configuration Profiles, Smart Computer Groups, Advanced Computer Searches, Advanced Mobile Device Searches, Mac Applications, Mobile Device Applications, Dock Items, Restricted Software, Buildings, Departments, Categories, Network Segments, Static Computer Groups, Computer Extension Attributes. **Plus Read** for everything those categories are checked against, for example policies, patch policies, patch software titles, PreStages, printers, smart groups and advanced searches. The permission screen lists all of these for the categories you switched on. If one can't be read, the affected categories are marked incomplete and can't be deleted from. **Delete** for the category itself, only if you delete items from the results |

### Profile builders (upload only)

[PPPC Analyser](PPPC-Analyser), [System Extensions](System-Extensions), [Web Content Filter](Web-Content-Filter), [Notifications](Notifications) and [Login Item Profiles](Login-Item-Profiles) only talk to Jamf Pro when you click **Upload**. They need:

- **Create macOS Configuration Profiles**
- **Read macOS Configuration Profiles** and **Update macOS Configuration Profiles** (used when a profile with the same name already exists and gets updated)
- the privileges to read the account's own permissions (see [above](#privileges-every-account-needs)). The upload checks for **Create macOS Configuration Profiles** first, and stops if it can't read the account's privileges.
- for [Notifications](Notifications) and [Login Item Profiles](Login-Item-Profiles) only: **Read Categories**, **Read Smart Computer Groups** and **Read Static Computer Groups**, for the **Scan Instance** step that lets you pick a category and scope.

### Icons: uploads

The **Extract from .app** feature in [Icons](Icons), and **Upload to Jamf** in [App Icon Fetcher](App-Icon-Fetcher), need permission to upload icons. **Attach to a Policy…** also needs **Read Policies** and **Update Policies**.

### No Jamf access needed

[Inspector](Inspector), [Network Check](Network-Check), [Profile Signer](Profile-Signer), [Profile Unsigner](Profile-Unsigner), [Profile Inspector](Profile-Inspector) and [Self Service Descriptions](Self-Service-Descriptions) don't connect to Jamf Pro. Neither does [App Icon Fetcher](App-Icon-Fetcher) unless you upload an icon. Neither does the analysis part of every profile builder.

---

## Object types used by Clone, Wipe and Restore

| Object type | Clone | Wipe | Restore |
|---|:-:|:-:|:-:|
| Categories | ✅ | ✅ | ✅ |
| Buildings | ✅ | ✅ | ✅ |
| Departments | ✅ | ✅ | ✅ |
| Sites | ✅ | | |
| Network Segments | ✅ | | |
| Scripts | ✅ | ✅ | ✅ |
| Computer Extension Attributes | ✅ | ✅ | ✅ |
| Mobile Device Extension Attributes | ✅ | ✅ | ✅ |
| Smart / Static Computer Groups | ✅ | ✅ | ✅ |
| Smart / Static Mobile Device Groups | ✅ | ✅ | ✅ |
| Policies | ✅ | ✅ | ✅ |
| macOS Configuration Profiles | ✅ | ✅ | ✅ |
| iOS (Mobile Device) Configuration Profiles | ✅ | ✅ | ✅ |
| Mac Applications (Mac App Store apps) | ✅ | ✅ | ✅ |
| Mobile Device Applications | ✅ | ✅ | ✅ |
| Restricted Software | ✅ | ✅ | ✅ |
| Advanced Computer Searches | | ✅ | ✅ |
| Advanced Mobile Device Searches | | ✅ | ✅ |
| Packages (records only) | | ✅ | ✅ |
| Computer PreStage Enrollments | | ✅ | ✅ |
| Mobile Device PreStage Enrollments | | ✅ | ✅ |
| API Integrations | | ✅ | ✅ |
| API Roles | | ✅ | ✅ |
| App Installers | | ✅ | ❌ (can't be backed up) |

## Suggested roles

| Role | Use for | Privileges |
|---|---|---|
| **Magic Toolbox – Audit** | Compare, Profile Conflicts, Smart Group Audit, Downloader, Icons, Unused (scan only), Device Logs, Policy Audit, Pre-stage Audit, MDM Command Queue, Script Auditor, Fleet Health, Extension Attributes, Self Service Audit, Stale Devices, Profile Drift, Patch Compliance, Conditional Access, Category Audit, Enrolment Funnel | All the *Read* privileges above, plus Read API Integrations and Read API Roles |
| **Magic Toolbox – Profiles** | Uploads from the profile builders | Read, Create and Update macOS Configuration Profiles, plus Read API Integrations and Read API Roles |
| **Magic Toolbox – Admin** | Clone destinations, Restore, Disable, Create, Webhook Manager | Audit role, plus Create and Update for the object types you copy, create or disable |
| **Magic Toolbox – Help Desk** | Command, Broadcast Command, Redeploy, LAPS | Read Computers and Read Mobile Devices, the **Send … Command** privileges you allow, and View (and optionally Rotate) Local Admin Password |
| **Magic Toolbox – DEV Wipe** | Wipe, on DEV/TEST servers **only** | Read and Delete for the types you wipe. **Never give this role to a client on a production server.** |
