# Device Logs

**Look up a Mac or mobile device and browse its whole history in one place.** Read-only.

The tool has two tabs at the top:
- **Device Logs**: every kind of history for a Mac or mobile device, described first on this page.
- **Device History**: a quicker view of a Mac's policy runs, MDM commands and management history. See [Device History](#device-history) below.

## How to use it
1. **Connect to Jamf Pro** and click **Connect →**. The tool checks **Read Computers** (Mac logs) and **Read Mobile Devices** (mobile logs). Then click **Continue →** (or **Proceed Anyway →**).
2. Choose **Mac Computers** or **Mobile Devices** and start typing a **Device Name or Serial Number**. Matching devices are listed below the field as you type, with their serial numbers. You can also click **Search**.
3. Click the device in the list. Its history is loaded from Jamf Pro. **Back** returns to the search, with your results still there.

## Reading the history

Tabs across the top split the history into sections. Each tab shows how many entries it has.

| Section | What it shows |
|---|---|
| **All** | Every entry |
| **Policies** | Policy runs and their status |
| **MDM Commands** | Completed, pending and failed MDM commands |
| **Usage** | Usage logs |
| **Audits** | Audit entries |
| **Screen Sharing** | Screen sharing sessions |
| **Casper Remote** / **Casper Imaging** | Older Casper Remote and Imaging entries, where the server still has them |
| **User Location** | User and location snapshots |

Entries are marked as succeeded, failed, pending or for information. In the **All** section, the **Show:** chips limit the list to one or more of those statuses, and **Clear** shows everything again. Type in **Filter…** to narrow the list.

![Device Logs: a device's history](images/device-logs.png)

## Export
- **Copy Logs** copies the entries shown to the clipboard. **Copy Entry** copies one entry.
- **Save CSV…** saves the entries shown as `<device name>.csv`.
- **Send Command →** opens [Command](Command) with this device already selected.

---

## Device History

**A focused look at one Mac's policy runs, MDM commands and management history.**

1. On the **Device History** tab, **connect to Jamf Pro** and click **Connect →**. The tool checks **Read Computers**. Then click **Continue →** (or **Proceed Anyway →**).
2. Under **Find a Computer**, type a computer name or serial number. Suggestions appear as you type. Pick one, or click **Search** and choose from the list.
3. The Mac's history opens in three tabs:

| Tab | Columns |
|---|---|
| **Policy Runs** | Policy Name, Status, Date / Time, User |
| **MDM Commands** | Command, Status, Date / Time, User |
| **Management** | Event, Status, Date / Time, User |

Type in **Filter…** to narrow the list. **Back** returns to the search.

Device History is for Macs only. For mobile devices, usage logs, audits and CSV export, use the **Device Logs** tab.

---

![Device History: policy runs for a Mac](images/device-history.png)

## Tips
- To see only a Mac's pending and failed MDM commands, use [MDM Command Queue](MDM-Command-Queue).
- To see which policies apply to a Mac, rather than which have run, use [Policy Audit](Policy-Audit). To see how one policy is doing across many Macs, use its **Policy Failures** tab.

**Permissions:** Read Computers (Mac Computers and Device History), Read Mobile Devices (Mobile Devices).
