# Enrolment Funnel

**Follow the devices assigned to each Automated Device Enrollment (ADE) token from Apple Business or School Manager through to enrolment in Jamf Pro.** Read-only.

Use it to find devices that have been assigned to Jamf Pro in ABM or ASM but haven't enrolled yet, for example new Macs still in their boxes, or Macs that were set up without going through Setup Assistant enrolment.

## How to use it
1. **Connect to Jamf Pro** and click **Connect →**. The tool checks **Read Computers**, **Read Mobile Devices** and **Read Computer PreStage Enrollments**. Then click **Continue →** (or **Proceed Anyway →**) to scan.
2. The tool reads your ADE tokens, then your computer and mobile device inventory, then every device assigned to each token.

If no ADE tokens are set up, you see **No ADE enrollments configured** with where to add one in Jamf Pro.

## Results

If you have more than one ADE token, pick one with the buttons at the top. Counts for the selected token:

| Count | Meaning |
|---|---|
| **In ABM/ASM** | Devices assigned to this token |
| **Enrolled in Jamf** | Devices whose serial number matches a computer or mobile device in Jamf Pro inventory |
| **Not Enrolled** | Devices with no matching device in inventory, leaving out devices whose ADE status is **Removed** |

Each device shows its **Serial Number**, **Description** (the model from Apple), **ADE Status** (**Assigned**, **Awaiting Enrolment**, **Removed** or **Unknown**) and **Enrolment**: the device's name in Jamf Pro, or **Not enrolled**.

![Enrolment Funnel: results](images/enrolment-funnel.png)

## Limitations
- Devices are matched by serial number, so a device that enrolled without ADE still counts as enrolled.
- Mobile device inventory is read through the Jamf Pro API, or the Classic API on servers where that isn't available. If neither can be read (for example without **Read Mobile Devices**), the scan still runs, but a banner says mobile inventory couldn't be read and iPhones and iPads show as **Not enrolled**.
- Device lists from Apple can lag behind ABM or ASM. If a recently assigned device is missing, sync the token in Jamf Pro and scan again.

**Permissions:** Read Computers, Read Automated Device Enrollment, Read Computer PreStage Enrollments. Read Mobile Devices to match iPhones and iPads.
