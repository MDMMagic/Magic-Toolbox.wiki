# Jamf API Permissions

Magic Toolbox works with either a **Jamf Pro API client** (recommended) or a **Jamf Pro user account**. Give the account only the privileges for the tools you use.

At the start of each session, the app shows which privileges are **Allowed** and which are **Denied**. Usually you can click **Proceed Anyway →** if something is missing, but any action that needs it will fail. There are two exceptions:
- If the app can't read the account's own privileges (see below), you have to fix that first.
- Profile uploads stop if **Create macOS Configuration Profiles** is missing.

> Privilege names below match the ones in **Jamf Pro → Settings → System → API Roles and Clients**. Jamf sometimes renames privileges between versions. If a name doesn't match exactly, pick the nearest one.

## Privileges every account needs

To show you the permission check, Magic Toolbox reads the account's own privileges. That needs:

| Account type | Extra privilege needed |
|---|---|
| API client | **Read API Integrations** and **Read API Roles** |
| Username & password | **Read Accounts** |

If these are missing, the app tells you which privilege to add and where to find it in Jamf Pro.

> **Username & password accounts:** the check reads privileges assigned to the account directly. Privileges that come only from a Jamf Pro **group** the account belongs to may show as *Denied*, even though they work. An API client avoids this.

The **[Compare](Compare)** tool is an exception. It tests access by making read requests, so it doesn't need the extra privileges above.

---

## By tool

### Read-only tools

| Tool | Privileges |
|---|---|
| **[Compare](Compare)**: Computers mode | Read Computers, Read Policies, Read macOS Configuration Profiles, Read Smart Computer Groups, Read Static Computer Groups |
| **[Compare](Compare)**: Instances mode | Read Policies, Read macOS Configuration Profiles, Read Smart Computer Groups, Read Static Computer Groups, Read Scripts, Read Computer Extension Attributes, Read Packages (on **each** server) |
| **[Profile Conflicts](Profile-Conflicts)** | Read macOS Configuration Profiles, Read iOS Configuration Profiles |
| **[Smart Group Audit](Smart-Group-Audit)** | Read Smart Computer Groups, Read Smart Mobile Device Groups |
| **[Downloader](Downloader)** | Read Scripts, Read Computer Extension Attributes, Read Mobile Device Extension Attributes, Read macOS Configuration Profiles, Read iOS Configuration Profiles |
| **[Icons](Icons)**: scan | Read Policies. Optional: read access to Self Service branding and Enrollment Customizations to include branding images |

### Tools that change Jamf Pro

| Tool | Privileges |
|---|---|
| **[Clone](Clone)**: source server | **Read** for every object type you clone |
| **[Clone](Clone)**: destination server(s) | **Read, Create, Update** for every object type you clone, plus **Create** for Categories, Scripts and Extension Attributes (created automatically as dependencies), **Read Packages** (to check for missing packages) and icon upload access (to copy Self Service icons) |
| **[Wipe](Wipe)** | **Read, Delete** for every object type you plan to wipe |
| **[Restore](Restore)** | **Read, Create** for every object type in the backup |
| **[Unused](Unused)** | **Read** for each category you scan: Packages, Scripts, Policies, macOS Configuration Profiles, Smart Computer Groups. **Delete** for the same, only if you delete items from the results. The smart group row can show *Denied* even when the privilege is there. If so, use **Proceed Anyway →** |

### Profile builders (upload only)

[PPPC Analyser](PPPC-Analyser), [System Extensions](System-Extensions), [Web Content Filter](Web-Content-Filter), [Notifications](Notifications) and [Login Item Profiles](Login-Item-Profiles) only talk to Jamf Pro when you click **Upload**. They need:

- **Create macOS Configuration Profiles**
- **Read macOS Configuration Profiles** and **Update macOS Configuration Profiles** (used when a profile with the same name already exists and gets updated)

### Icons: uploads

The **Extract from .app** feature in [Icons](Icons) needs permission to upload icons. **Attach to a Policy…** also needs **Read Policies** and **Update Policies**.

### No Jamf access needed

[Inspector](Inspector) runs entirely on your Mac. So does the analysis part of every profile builder.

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
| **Magic Toolbox – Audit** | Compare, Profile Conflicts, Smart Group Audit, Downloader, Icons, Unused (scan only) | All the *Read* privileges above, plus Read API Integrations and Read API Roles |
| **Magic Toolbox – Profiles** | Uploads from the profile builders | Read, Create and Update macOS Configuration Profiles, plus Read API Integrations and Read API Roles |
| **Magic Toolbox – Admin** | Clone destinations, Restore | Audit role, plus Create and Update for the object types you copy |
| **Magic Toolbox – DEV Wipe** | Wipe, on DEV/TEST servers **only** | Read and Delete for the types you wipe. **Never give this role to a client on a production server.** |
