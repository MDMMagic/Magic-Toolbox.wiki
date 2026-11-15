# Pre-stage Audit

**Review every Mac and mobile device PreStage enrolment in one place.** Read-only.

## How to use it
1. **Connect to Jamf Pro** and click **Connect & Check Permissions**. The tool checks **Read Computer PreStage Enrollments** and **Read Mobile Device PreStage Enrollments**.
2. Click **Continue →** (or **Proceed Anyway →**) to scan. The tool reads every computer and mobile device PreStage and the devices assigned to each.

## Results

Counts at the top show the number of **Mac Pre-stages** and **Mobile Pre-stages**, and the total **Assigned Macs** and **Assigned Mobile** devices.

PreStages are listed in two sections, **Mac Pre-stages** and **Mobile Pre-stages**. Each shows its name, how many devices are assigned, and these flags:

| Flag | Meaning |
|---|---|
| **Default** | The default PreStage for new devices |
| **Auth Required** | Users must authenticate during enrolment |

Expand a PreStage to see the serial numbers of the devices assigned to it.

If a type can't be read, a warning explains why. For Mac PreStages, an *HTTP 404* warning means the server is older than Jamf Pro 10.31 (which added the computer PreStage API), or the account is missing **Read Computer PreStage Enrollments**. The tool uses the newest PreStage API your server supports. If neither type returns anything, you see **No Pre-stage Enrollments Found**.

![Pre-stage Audit: results](images/prestage-audit.png)

## Export
- **Export CSV** saves `PrestageAudit_<server>.csv`.
- **Export HTML** saves `PrestageAudit_<server>.html` with a table for each type.

**Scan Again** and **Reset** return to the start.

**Permissions:** Read Computer PreStage Enrollments, Read Mobile Device PreStage Enrollments. Without the mobile one, a warning says mobile PreStages couldn't be read.

To follow ADE devices from Apple Business or School Manager through to enrolment, use [Enrolment Funnel](Enrolment-Funnel).
