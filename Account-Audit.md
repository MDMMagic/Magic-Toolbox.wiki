# Account Audit

**Review who can administer a Jamf Pro server: admin accounts, API roles and API clients, with broad-access clients flagged.** Read-only.

## How to use it
1. **Connect to Jamf Pro** and click **Connect & Check Permissions**. The tool checks **Read** for Jamf Pro Accounts, API Integrations and API Roles.
2. Click **Continue →** (or **Proceed Anyway →**). The scan reads every account, API role and API client.

## Results

Counts at the top:

| Count | Meaning |
|---|---|
| **Accounts** | Every Jamf Pro admin login account |
| **Enabled Admins** | Enabled accounts with **Full Access** and the **Administrator** privilege set |
| **Disabled** | Accounts that are disabled |
| **Broad-Access** | API clients flagged as having broad access (see below) |

Switch between two tables:

- **Accounts**: name, access level, privilege set, source (**Local** or **LDAP**) and status. Enabled administrators are marked **Admin**, and disabled accounts are greyed out.
- **API Roles & Clients**: each API client with its status, assigned roles and total privilege count. Clients with broad access are marked **Broad**.

### Administrator warning
If there's only **one** enabled full-access administrator, or **none**, a warning appears above the tables. With a single admin, losing access to that account would lock everyone out of Jamf Pro.

### What counts as broad access
An API client (or role) is flagged **Broad** when it has more than 60 privileges, or any privilege that controls who can administer Jamf Pro:

- Create, Update or Delete **Accounts**
- Create, Update or Delete **API Roles**
- Create, Update or Delete **API Integrations**

A client's privileges are all the privileges from all its assigned roles combined.

## Export
**Export HTML** saves `AccountAudit_<server>.html` with the counts, an accounts table you can filter to **Admins** or **Disabled**, and an API clients table you can filter to **Broad Access**. **Scan Again** returns to the start.

## Tips
- Accounts that come from a directory service show as **LDAP**. Jamf Pro user *groups* aren't listed.
- To switch off accounts you no longer need, use [Disable](Disable).

**Permissions:** Read Accounts, Read API Integrations, Read API Roles.
