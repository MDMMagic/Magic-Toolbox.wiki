# Smart Group Audit

**Health-check every computer and mobile device smart group on a Jamf Pro server.** Read-only.

Smart groups pile up over time. Some are empty, some are overly complicated, and a few are simply wrong. This tool finds them.

## How to use it
1. **Connect to Jamf Pro** and check permissions.
2. **Options**, choose the checks to run (all on by default):
   - **Empty groups (0 members)**
   - **Over-complex criteria**
   - **Duplicate criteria**
   - **Conflicting criteria (logical AND)**
   - **Nested membership loops (cycles)**

   Set the **Over-complex** threshold (2–50 criteria, default **5**).
3. Click **Run Audit**.

![Smart Group Audit: options](images/smart-group-audit-options.png)

## The checks

| Check | Severity | Flags a group when… |
|---|---|---|
| **Empty Group** | 🟠 Warning | It has 0 members. It may be unused or misconfigured. |
| **Over-Complex** | 🟠 Warning | It has more criteria than your threshold. |
| **Duplicate Criteria** | 🟠 Warning | The same field + operator + value appears more than once. |
| **Conflicting Criteria** | 🔴 Error | The same field must equal two different values at once, e.g. *Model is A* **and** *Model is B*. Such a group can never have members. |
| **Nested Loop** | 🔴 Error | The group refers to itself through *Computer Group* / *Member of* criteria, directly or through a chain (A → B → A). |

Criteria joined by **OR** (*Model is A* **or** *Model is B*) are valid and aren't flagged.

## Results
- Counts for **Errors**, **Warnings** and **Clean**, a filter, and **Search groups…**.
- Each group shows its platform (**Mac** / **Mobile**), member count, the issues found, and its criteria laid out as **IF / AND / OR**, including parentheses.
- Groups with errors are listed first.

## Exports
| Button | File | Contents |
|---|---|---|
| **Export CSV** | `SmartGroupAudit_<server>.csv` | Columns `Group, Severity, Check, Detail`. Clean groups get one `Clean` row |
| **Export HTML** | `SmartGroupAudit_<server>.html` | Errors and Warnings with a criteria table for each group, and a list of clean groups |

## Tips
- Empty groups aren't always a problem. Some groups (such as *"Macs with outdated macOS"*) are *meant* to be empty most of the time.
- Very large servers: the audit reads up to 1,000 smart groups per platform.

**Permissions:** Read Smart Computer Groups, Read Smart Mobile Device Groups.
