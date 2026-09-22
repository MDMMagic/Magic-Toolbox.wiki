# Clone

**Copy Jamf Pro objects from one source server to up to four destination servers.**

Use Clone to promote configuration from TEST to PROD, set up a new tenant from a known-good template, or keep several environments in step. The source server is only ever read. Clone never changes it.

> ⚠️ **Clone writes to your destination servers.** If an object with the **same name** already exists on a destination, it is **overwritten**. There is no undo. Try it on a non-production destination first.

## What can be cloned

| Section | Object types |
|---|---|
| **Infrastructure** | Categories, Buildings, Departments, Sites, Network Segments |
| **Content** | Scripts |
| **Extension Attributes** | Computer EAs, Mobile Device EAs |
| **Groups** | Smart Computer Groups, Smart Mobile Device Groups, Static Computer Groups, Static Mobile Device Groups |
| **Management** | Policies, macOS Config Profiles, iOS Config Profiles |
| **Apps** | Mac Apps, Mobile Device Apps, Restricted Software |

**Not cloned:** package files, PreStage enrollments, advanced searches, patch policies, App Installers, accounts and other object types not listed. Passwords and other secrets aren't returned by the Jamf API, so they can't be copied either.

## How to use it

### 1. Connect to the source
Enter the **Source Jamf Pro Instance** details and click **Connect & Check Permissions**. On the source, only **Read** access is checked.

![Clone: choose the source server](images/clone-source.png)

### 2. Select objects
Clone loads every supported object from the source, grouped by section.
- Tick a whole type, or expand it and tick individual objects.
- Click an object's **ⓘ** to see its category, scripts, packages, criteria and scope.
- Use **Search…**, **Select All** and **Select None** to narrow your selection.

Click **Review →**.

![Clone: select objects](images/clone-select.png)

### 3. Review & Options
**Scope**: choose how policies, profiles, apps and restricted software are scoped on the destination:

| Option | Result |
|---|---|
| **No Scope** *(default)* | Objects arrive with an **empty scope**: no targets, exclusions or limitations. Nothing is deployed until you scope it on the destination. |
| **Clone Scope** | Scope is copied exactly as it is on the source. Groups, buildings and so on that the scope refers to must already exist on the destination, or be included in this clone. |

**Dependencies**: Clone checks what your selected objects rely on:

| Dependency | What happens |
|---|---|
| **Categories** | Created automatically on the destination if missing |
| **Scripts** used by selected policies | Copied automatically if missing |
| **Extension Attributes** used in smart group criteria | Copied automatically if missing |
| **Packages** used by selected policies | **Must be uploaded manually.** Clone can't transfer package files. Missing packages are listed as failures in the results |

Groups used in scope or in *Member of* criteria are **not** added automatically. Select them yourself if they don't already exist on the destination.

Click **Add Destinations →**.

![Clone: Review & Options](images/clone-review.png)

### 4. Add destinations
Enter credentials for **Destination 1**. Click **+ Add Destination** for more, up to four. Then click **Connect & Check Permissions**.

Clone checks **Read, Create and Update** on each destination for the types you selected.

![Clone: destination servers](images/clone-destinations.png)

> **The clone starts as soon as you click Continue → (or Proceed Anyway →)** on the destination permission screen. Review your selection before this step.

### 5. Cloning
Categories, scripts and EAs are created first, then objects are copied in order: infrastructure → scripts → EAs → groups → policies and profiles → apps.

Clone matches objects **by exact name** (including capitalisation) within each type:
- **No match on the destination:** the object is **created**.
- **Match found:** the destination object is **updated** (overwritten).

Self Service icons on policies are copied to the destination too.

**Abort Clone** stops after the object currently being copied. Anything already copied stays.

### 6. Results
The results show counts for **Created**, **Updated** and **Failed**, and a table (Category, Object, Destination, Outcome) you can filter by outcome. For failed rows, the error message from Jamf Pro is shown.

Click **Export HTML** to save a report (`CloneReport_<source>.html`) with a section per destination.

## Tips and limitations
- **Package files** are never copied. Upload them to each destination (or use your distribution point's replication), with **the same package name**, before or after cloning.
- **Static groups** refer to specific devices. Members that don't exist on the destination won't be added.
- Secrets such as account passwords in policies, and certificate passwords in profiles, aren't available through the API. Re-enter them on the destination.
- Clone compares by name only. Two different objects with the same name on the source and destination are treated as the same object, and the destination one is overwritten.
- Run [Compare → Instances](Compare) afterwards to confirm the environments match.

**Permissions:** see [Jamf API Permissions → Clone](Jamf-API-Permissions#tools-that-change-jamf-pro).
