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
| 🔴 **Error**: exclusive payload | Only one profile may manage this payload type on a device (see the list below). Flagged even when the profiles share no keys. *"The device will apply whichever profile arrives last, silently overwriting the other."* |
| 🟠 **Warning**: conflicting keys | Two or more profiles set the **same key** in the same payload. The conflicting keys are listed. |
| 🟠 **Warning**: shared payload type | Several profiles manage the same payload type (and the same target, where relevant) but no overlapping keys were found. Worth a look, but often harmless. |

Each conflict shows the payload type, the target (bundle ID, domain and so on) where relevant, and the profiles involved with their scope. Each profile is expanded by default to show its conflicting `key → value` pairs; click its name to collapse it. Click **Open** to view that profile in Jamf Pro in your browser.

The **Errors** and **Warnings** counts are at the top. **Filter** by All / Error / Warning, or **Search…** by payload type or profile name. **Scan Again** returns to the Connect screen.

### Exclusive payload types
These payload types are always treated as errors when two profiles with overlapping scope use them:

`com.apple.wifi.managed`, `com.apple.vpn.managed`, `com.apple.screensaver`, `com.apple.loginwindow`, `com.apple.security.firewall`, `com.apple.systempolicy.managed`, `com.apple.security.scep`, `com.apple.certificate-payload`, `com.apple.Global`, `com.apple.desktop`, `com.apple.dock`, `com.apple.security.smartcard`, `com.apple.relay.managed`, `com.apple.education`, `com.apple.networkextension.content-filter`, `com.apple.ADCertificate.managed`, `com.apple.security.pkcs1`, `com.apple.security.root`.

Every other payload type is a warning at most.

### Mark Reviewed
Once you've checked a conflict and decided it's fine (for example, the values are identical on purpose), click **Mark Reviewed**. It moves to the **Reviewed** section at the bottom and stays there between sessions. Click **Unreview** to move it back. If the set of profiles involved changes later, the conflict comes back as unreviewed.

Reviewed marks are saved on your Mac, keyed on the payload type, target and profile IDs. They aren't tied to a server, so a conflict with the same payload and profile IDs on another server also shows as reviewed.

## How conflicts are detected
- **Scope overlap:** profiles are only compared if they can reach the same devices. That means either one is scoped to *All Computers* / *All Mobile Devices*, or both directly target the same group, device, building or department. Unscoped profiles are ignored.
- **Exclusions:** if everything a profile targets is excluded from the other profile, they can't reach the same device, so they aren't compared. For example, a profile for *All Computers excluding Finance* and a profile scoped only to *Finance* don't conflict. Each profile's scope in the results shows its exclusions, for example *All Devices (excluding: Finance)*.
- **Per-target payloads** are only compared when they target the same thing, so separate profiles for different apps or vendors don't count as conflicts:
  - PPPC (`com.apple.TCC.configuration-profile-policy`): by app identifier
  - Notifications (`com.apple.notificationsettings`): by bundle ID
  - Managed Login Items (`com.apple.servicemanagement`): by rule value
  - System Extensions (`com.apple.system-extension-policy`): by Team ID

  If none of the profiles has a value to compare on, they fall back to the shared-key check.
- **Custom Settings** (`com.apple.ManagedClient.preferences`) are compared per preference domain, so `com.google.Chrome` and `com.microsoft.Edge` never conflict with each other. A conflict needs at least one setting key in common.
- **`com.apple.MCX`** payloads are also compared per domain (for example Energy Saver desktop and battery settings are kept apart). A conflict needs at least one setting key in common.
- **Other payload types** are flagged when two or more profiles set at least one of the same keys.
- Payload metadata keys (identifier, UUID, display name and so on) are ignored.

## Limitations
- Overlap is judged from **direct targets**. Two *different* groups that happen to contain the same Mac aren't treated as overlapping, so some real conflicts may not be shown.
- **Limitations are ignored**, and exclusions only rule out an overlap when they cover **every** target of the other profile. A partial exclusion (for example, excluding one of two groups the other profile targets) still counts as an overlap.
- macOS and iOS profiles with the same payload type (for example Wi-Fi or certificates) can be reported together, even though they never reach the same device. Group and device targets are matched by ID only, so a computer group and a mobile device group with the same ID count as the same target.
- If a profile's scope can't be read, it's treated as overlapping every other profile.
- Profiles that fail to download are skipped and aren't included in the *Profiles Scanned* total.

## Export
**Export HTML** saves `ProfileConflicts_<server>.html` to a location you choose. It includes every conflict (filters and search don't apply), with each profile's keys for that payload, **Same** / **Differs** markers on each shared key, a **% match** figure for warnings, scope details, and a separate *Reviewed* section. It also shows the number of errors, warnings and profiles scanned.

**Permissions:** Read macOS Configuration Profiles, Read iOS Configuration Profiles.
