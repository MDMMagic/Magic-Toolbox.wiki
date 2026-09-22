# Profile Conflicts

**Find configuration profiles that manage the same payload or preference key on the same devices.** Read-only.

When two profiles set the same thing on the same Mac or iPhone, whichever installs last wins, and the result can seem random. Profile Conflicts reads every macOS and iOS configuration profile on your server and shows where they clash.

## How to use it
1. **Connect to Jamf Pro** and click **Connect & Check Permissions**, then **Continue →**.
2. The scan downloads each profile, with a progress bar.
3. Review the results.

![Profile Conflicts: scanning](images/profile-conflicts-scan.png)

## Reading the results

| Severity | Meaning |
|---|---|
| 🔴 **Error**: exclusive payload | Only one profile may manage this payload type on a device, for example Wi-Fi, VPN, Dock, Login Window, Firewall, Screen Saver, certificates, SCEP or the content filter. *"The device will apply whichever profile arrives last, silently overwriting the other."* |
| 🟠 **Warning**: conflicting keys | Two or more profiles set the **same key** in the same payload. The conflicting keys are listed. |
| 🟠 **Warning**: shared payload type | Several profiles use the same payload type but no overlapping keys were found. Worth a look, but often harmless. |

Each conflict shows the payload type, the target (bundle ID, domain and so on) where relevant, and the profiles involved with their scope. Expand a profile to see the conflicting `key → value` pairs. Click **Open** to view that profile in Jamf Pro in your browser.

**Filter** by All / Error / Warning, or **Search…** by payload type or profile name.

### Mark Reviewed
Once you've checked a conflict and decided it's fine (for example, the values are identical on purpose), click **Mark Reviewed**. It moves to the **Reviewed** section at the bottom and stays there between sessions. If the set of profiles involved changes later, the conflict comes back as unreviewed.

## How conflicts are detected
- **Scope overlap:** profiles are only compared if they can reach the same devices. That means either one is scoped to *All Computers* / *All Mobile Devices*, or both directly target the same group, device, building or department. Unscoped profiles are ignored.
- **Per-target payloads** are only compared when they target the same thing, so separate profiles for different apps or vendors don't count as conflicts:
  - PPPC (`com.apple.TCC.configuration-profile-policy`): by app identifier
  - Notifications (`com.apple.notificationsettings`): by bundle ID
  - Managed Login Items (`com.apple.servicemanagement`): by rule value
  - System Extensions (`com.apple.system-extension-policy`): by Team ID
- **Custom Settings** (`com.apple.ManagedClient.preferences`) are compared per preference domain, so `com.google.Chrome` and `com.microsoft.Edge` never conflict with each other.
- Payload metadata keys (identifier, UUID, display name and so on) are ignored.

## Limitations
- Overlap is judged from **direct targets**. Two *different* groups that happen to contain the same Mac aren't treated as overlapping, so some real conflicts may not be shown.
- **Exclusions and limitations are ignored**, so a conflict may be listed that an exclusion already prevents.
- macOS and iOS profiles with the same payload type (for example Wi-Fi or certificates) can be reported together, even though they never reach the same device.
- Profiles that fail to download are skipped and aren't included in the *Profiles Scanned* total.

## Export
**Export HTML** saves `ProfileConflicts_<server>.html`. It includes every conflict with **Same** / **Differs** markers on each shared key, a **% match** figure for warnings, scope details, and a separate *Reviewed* section.

**Permissions:** Read macOS Configuration Profiles, Read iOS Configuration Profiles.
