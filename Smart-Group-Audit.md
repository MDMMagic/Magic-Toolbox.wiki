# Smart Group Audit

**Health-check every computer and mobile device smart group on a Jamf Pro server.** Read-only.

Smart groups pile up over time. Some are empty, some are overly complicated, and a few are simply wrong. This tool finds them.

## How to use it
1. **Connect to Jamf Pro**, click **Connect & Check Permissions**, then **Continue →**.
2. **Options**: under **Checks to Run**, choose the checks (all on by default):
   - **Empty groups (0 members)**
   - **Over-complex criteria**
   - **Duplicate criteria**
   - **Conflicting criteria (logical AND)**
   - **Nested membership loops (cycles)**

   Under **Thresholds**, set **Over-complex if criteria count exceeds** (2–50, default **5**).
3. Click **Run Audit**.

![Smart Group Audit: options](images/smart-group-audit-options.png)

## The checks

| Check | Severity | Flags a group when… |
|---|---|---|
| **Empty Group** | 🟠 Warning | Jamf Pro reports 0 members. It may be unused or misconfigured. |
| **Over-Complex** | 🟠 Warning | It has more criteria than your threshold. |
| **Duplicate Criteria** | 🟠 Warning | The same field + operator + value appears more than once, whether joined by AND or OR. |
| **Conflicting Criteria** | 🔴 Error | The same field uses the *is* operator with two different values, and both criteria are joined by **AND** (or one is the first criterion). For example *Model is A* **and** *Model is B*. Such a group can never have members. |
| **Nested Loop** | 🔴 Error | The group refers to itself through a group-membership criterion (any criterion with "group" in its name, except directory service group criteria). This can be direct, a pair (A → B → A) or a longer chain (A → B → C → A). |

Criteria joined by **OR** (*Model is A* **or** *Model is B*) are valid and aren't flagged as conflicting. Parentheses aren't taken into account.

Nested loops are matched on group **names**, across computer and mobile device groups.

## Results
- Counts for **Errors**, **Warnings** and **Clean**. These count groups: a group with both an error and a warning counts in both.
- Filter by **All**, **Errors**, **Warnings** or **Clean**, or **Search groups…** by name.
- Each group shows its platform (**Mac** / **Mobile**), member count, the issues found, and its criteria laid out as **IF / AND / OR**, including parentheses.
- Groups with errors are listed first.
- **Start Over** returns to the Connect screen.

## Exports
Both exports ask where to save, and always include every group (filters and search don't apply).

| Button | File | Contents |
|---|---|---|
| **Export CSV** | `SmartGroupAudit_<server>.csv` | Columns `Group, Severity, Check, Detail`. One row per issue. Clean groups get one `Clean` row |
| **Export HTML** | `SmartGroupAudit_<server>.html` | Summary counts, then **Errors** and **Warnings** sections with the issues and a criteria table for each group, and a **Clean** table (name, platform, members, number of criteria) |

The HTML report uses your organisation name and logo if you've set them in [Preferences](Preferences#report-branding).

## Tips
- Empty groups aren't always a problem. Some groups (such as *"Macs with outdated macOS"*) are *meant* to be empty most of the time.
- Very large servers: the audit reads up to 1,000 smart groups per platform.
- If the mobile device group list can't be read, the audit carries on with computer groups only. Groups whose details can't be read are skipped.

**Permissions:** Read Smart Computer Groups, Read Smart Mobile Device Groups.
