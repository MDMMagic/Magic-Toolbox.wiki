# Icons

**Collect every Self Service icon used by your Jamf Pro policies, and turn any app's icon into a PNG ready for Self Service.**

Icons has two parts:
- **Scan**: read-only. Collects icons from your server.
- **Extract from .app**: makes a new icon, and can optionally upload it to Jamf Pro.

---

## Scan

1. **Connect to Jamf Pro.** Under **Additional Sources** (both on by default), you can also collect:
   - **Self Service branding icons**
   - **Enrollment Customization branding icons**
2. Check permissions, then **Continue →**. Magic Toolbox reads every policy and downloads each unique icon. **Abort** stops the scan.

![Icons: scanning policies](images/icons-scan.png)
3. **Results**: a table of icons with:
   - a thumbnail
   - **Source / Used By**: the file name, plus the policies that use it (or the branding it came from)
   - **Hash**: Jamf's identifier for the file (**Copy full hash**)
   - **URL** (**Copy URL**)
   - **Download**: save that one icon
4. **Download ZIP** saves every icon as `jamf-icons.zip`. Duplicate file names get `-1`, `-2` and so on.

**Scan Again** starts over.

**Use it to:** spot policies that share (or should share) the same icon, find low-quality icons worth replacing, or keep a copy of all icons before a migration.

Only icons attached to policies are found. Icons in the library that no policy uses aren't listed.

---

## Extract from .app

Click **Extract from .app** at any time to open the **Extract App Icon** window.

1. Drop an **`.app`**. Magic Toolbox takes the highest-resolution version of its icon.
2. Choose the **Output size**: **512 × 512** or **1024 × 1024** (default).
3. Then choose one of:
   - **Save as PNG**: saves `install.png`, or any name you choose
   - **Upload → Upload to Jamf Icon Library**: adds it to Jamf Pro's icons and shows the new **Icon ID** and URL
   - **Upload → Attach to a Policy…**: enter a **Policy ID** (the number in the policy's URL in Jamf Pro). The icon is uploaded and set as that policy's Self Service icon, **replacing the existing one**

**Try Another** starts over and **Done** closes the window.

> **Upload** uses the server and credentials entered on the Icons **Connect** screen. Fill those in first, even if you haven't run a scan.
> **Attach to a Policy…** changes the policy straight away, with no further confirmation. Check the Policy ID before you click **Upload & Attach**.

**Permissions:** Read Policies for the scan. For uploads, icon upload access, plus Read and Update Policies to attach to a policy.
