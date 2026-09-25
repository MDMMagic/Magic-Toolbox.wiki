# Clone

**Copy Jamf Pro objects from one source server to one or more destination servers.**

Use Clone to promote configuration from TEST to PROD, set up a new tenant from a known-good template, or keep several environments in step. The source server is only ever read. Clone never changes it.

> ⚠️ **Clone writes to your destination servers.** If an object with the **same name** already exists on a destination, it is **overwritten**. Clone asks you first, but once you confirm there is no undo. Try it on a non-production destination first.

## What can be cloned

| Section | Object types |
|---|---|
| **Infrastructure** | Categories, Buildings, Departments, Sites, Network Segments |
| **Content** | Scripts |
| **Extension Attributes** | Computer EAs, Mobile Device EAs |
| **Groups** | Smart Computer Groups, Smart Mobile Device Groups, Static Computer Groups, Static Mobile Device Groups |
| **Management** | Policies, macOS Config Profiles, iOS Config Profiles |
| **Apps** | Mac Apps, Mobile Device Apps, Restricted Software |

Types are listed, and copied, in the order above. Clone reads, creates and updates objects through the Classic API, as XML. Self Service icons are uploaded through the Jamf Pro API.

**Not cloned:** package files, PreStage enrollments, advanced searches, patch policies, App Installers, accounts and other object types not listed. Passwords and other secrets aren't returned by the Jamf API, so they can't be copied either.

## How to use it

### 1. Connect to the source
Enter the **Source Jamf Pro Instance** details and click **Connect & Check Permissions**. On the source, only **Read** access is checked, for every supported type. Click **Continue →** (or **Proceed Anyway →** if some checks failed).

![Clone: choose the source server](images/clone-source.png)

### 2. Select objects
Clone loads every supported object from the source, grouped by section.
- Tick a whole type, or expand it and tick individual objects.
- Click an object's **ⓘ** to see its category, scripts, packages, criteria and scope.
- Use **Search…** to filter by name. **Select All** and **Select None** work across every type.

Click **Review →**.

![Clone: select objects](images/clone-select.png)

### 3. Review & Options
**Scope**: choose how policies, profiles, apps and restricted software are scoped on the destination:

| Option | Result |
|---|---|
| **No Scope** *(default)* | Objects arrive with an **empty scope**: no targets, exclusions or limitations, and **All Computers**, **All Mobile Devices** and **All Users** turned off. Nothing is deployed until you scope it on the destination. |
| **Clone Scope** | Scope is copied from the source. Computer and mobile device groups in the scope, exclusions and limitations are matched **by name** to the groups on each destination, and their IDs are changed to the destination's. A group with no same-named match on the destination is **removed** from the scope, so the clone never points at an unrelated group that happens to have the same ID. Buildings, departments and so on must already exist on the destination, or be included in this clone. |

**Dependencies**: Clone checks what your selected objects rely on:

| Dependency | What happens |
|---|---|
| **Categories** used by selected objects | Created automatically on the destination if missing (name only) |
| **Scripts** used by selected policies | Copied automatically if missing |
| **Extension Attributes** used in smart group criteria | Copied automatically if missing |
| **Packages** used by selected policies | **Must be uploaded manually.** Clone can't transfer package files. Missing packages are listed as failures in the results |

Dependencies are matched by name. One that already exists on the destination is left as it is, not updated. Dependencies you've already selected are cloned in the normal way instead.

Groups used in scope or in *Member of* criteria, and sites, buildings and departments, are **not** added automatically. Select them yourself if they don't already exist on the destination.

Click **Add Destinations →**.

![Clone: Review & Options](images/clone-review.png)

### 4. Add destinations
Enter credentials for **Destination 1**. Click **+ Add Destination** to add more. There's no fixed limit. Then click **Connect & Check Permissions**.

Clone checks **Read, Update and Create** on each destination, for the types you selected only.

![Clone: destination servers](images/clone-destinations.png)

> **The clone starts as soon as you click Continue → (or Proceed Anyway →)** on the destination permission screen. Review your selection before this step.

### 5. Cloning
First, Clone checks each destination for objects with the same name as the ones you selected. If it finds any, it pauses and shows **Overwrite N Existing Objects?**, listing them as *Type: 'Name' on server* (the first 8, then *…and N more*):
- **Overwrite & Continue** runs the clone.
- **Cancel** goes back to the destination permission screen. Nothing has been changed on any destination.

Missing categories, scripts and EAs (the dependencies above) are then created. After that, your selected objects are copied type by type, in the order shown in [What can be cloned](#what-can-be-cloned): infrastructure, scripts, EAs, smart groups, static groups, policies and profiles, then apps. Each type is copied to every destination before the next type starts.

Clone matches objects **by exact name** (including capitalisation) within each type:
- **No match on the destination:** the object is **created**.
- **Match found:** the destination object is **updated** (overwritten).

The full object from the source is sent as it is, apart from the scope when **No Scope** is chosen.

Self Service icons on policies are uploaded to the destination too. If an icon can't be copied, the policy is still cloned without it.

**Abort Clone** stops the clone straight away, without asking. Anything already copied stays, and the results show what was done.

### 6. Results
The results show counts for **Created**, **Updated** and **Failed**, and a table (Category, Object, Destination, Outcome) you can filter by outcome. For failed rows, the error message from Jamf Pro is shown. Dependencies appear as their own rows, for example *Category (dependency)*, and missing packages as *Package (missing — upload manually)*.

Click **Export HTML** to save a report (`CloneReport_<source>.html`). It has the Created, Updated and Failed totals and a section per destination, each with a searchable table you can filter by outcome. **Start Over** goes back to the source screen.

## Tips and limitations
- **Package files** are never copied. Upload them to each destination (or use your distribution point's replication), with **the same package name**, before or after cloning.
- **Static groups** are copied with the source's member list. Devices usually have different IDs on another server, so check the membership on the destination.
- Secrets such as account passwords in policies, and certificate passwords in profiles, aren't available through the API. Re-enter them on the destination.
- Clone compares by name only. Two different objects with the same name on the source and destination are treated as the same object, and the destination one is overwritten. If the destination has more than one object with that name, the first one found is updated.
- Run [Compare → Instances](Compare) afterwards to confirm the environments match.

**Permissions:** see [Jamf API Permissions → Clone](Jamf-API-Permissions#tools-that-change-jamf-pro).
