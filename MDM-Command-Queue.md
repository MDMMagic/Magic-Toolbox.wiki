# MDM Command Queue

**Look up a Mac, iPhone or iPad and see its pending, failed and completed MDM commands.** Read-only.

Use it when a profile, app or command hasn't reached a device and you want to know whether the command is still waiting, or failed.

## How to use it
1. **Connect to Jamf Pro** and click **Connect & Check Permissions**. The tool checks **Read Computers** and **Read Mobile Devices**. You only need the one for the type of device you look up. Then click **Continue →** (or **Proceed Anyway →**).
2. Choose **Mac** or **iPhone / iPad**. Switching clears the search.
3. Under **Search for a device**, type a device name or serial number. Matching devices are listed as you type. You can also click **Search**.
4. Click the device in the list to load its commands. The list is shown even when there's only one match.

## Results

Commands are split into three tabs, each with a count:

| Tab | What it shows |
|---|---|
| **Failed** | Commands that failed, with the error message Jamf Pro recorded |
| **Pending** | Commands still waiting for the device to pick them up |
| **Completed** | Commands the device has completed |

Each command shows its name, when it was issued, the **Last push** date and, where Jamf Pro recorded one, the user who sent it.

**New Search** looks up another device, and **Reset** goes back to the start.

![MDM Command Queue: a device's pending commands](images/mdm-command-queue.png)

## Tips
- Lots of pending commands and an old **Last push** date usually mean the device isn't checking in. Try a **Blank Push** from [Command](Command), and if that doesn't help, run [Network Check](Network-Check) from a Mac on the same network.
- For the device's full history, use [Device Logs](Device-Logs).

**Permissions:** Read Computers (Macs), Read Mobile Devices (iPhones and iPads).
