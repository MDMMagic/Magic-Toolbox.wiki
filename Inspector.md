# Inspector

**Look inside a `.pkg` installer or `.app` bundle without installing or running it.** Everything happens on your Mac. Inspector doesn't connect to Jamf Pro.

Check a vendor's installer before you upload it to Jamf Pro: who signed it, what it installs, which scripts it runs, and whether any of those scripts do something risky.

## How to use it
Drag a **`.pkg`**, **`.mpkg`** or **`.app`** onto the window, or click **Choose File…**. Disk images (`.dmg`) aren't supported. Mount the image and drop the `.pkg` or `.app` from inside it.

**Inspect Another** starts over.

---

## Packages (.pkg)

The header shows the package title, identifier, version and a **Signed** / **Unsigned** badge.

![Inspector: package overview](images/inspector-overview.png)

### Overview
- Package type (distribution or flat) and number of components
- **Installs N items** and the size on disk
- **Signed by** (the developer certificate), or *Unsigned package*
- **Runs N install scripts**, or *Installs files only*
- **Requires macOS X or later**, if the package declares it
- **Certificate Chain**: click a certificate for its issuer and expiry date. Expired certificates are flagged.
- **Components** or **Package** details: identifier, version, install location

### Scripts
- Every pre-install and post-install script, with syntax colouring.
- Scripts containing `curl`, `wget`, `sudo`, `rm -rf` or `chmod 777` get a ⚠️ marker and a red banner.
- **Find in script…**, **Copy**, and **Export** (save the script as a file).
- **Filter scripts…** to narrow the list.

### Items (the files it installs)
- A folder tree of every file the package installs.
- **Filter files…** searches by name.
- The ⚠️ toggle shows **only files installed to temporary locations** (`/tmp`, `/var/tmp`, `/var/folders`), which is a common sign of an installer that stages and runs something else.
- Select an item to see its **kind** (app, framework, launch item, system extension, kernel extension…), **architecture** (Apple Silicon, Intel or Universal), **size**, **permissions**, **owner** and **group**, and for bundles its identifier and version.
- **Export File** / **Export Folder** extracts a single item from the package, for example to inspect an embedded app or launch daemon plist.
- Right-click for **Copy Path** / **Copy Name**.

### Receipts
Shows whether each component is **already installed on this Mac**, with the installed version and date. Handy for checking what an upgrade will replace. It checks the Mac you're using, not your fleet.

### Review
A rule-based safety review, with findings graded **Warning**, **Caution** and **Info**:

| Severity | Finding |
|---|---|
| ⚠️ Warning | Script downloads from the network (`curl`, `wget`) |
| ⚠️ Warning | Script changes security settings (`csrutil disable`, `spctl --master-disable`, `systemextensionsctl reset`) |
| ⚠️ Warning | Script runs decoded or piped code (`base64 -D`, `\| bash`, `eval` …) |
| ⚠️ Warning | Install scripts are compiled binaries, so they can't be reviewed as text |
| 🟠 Caution | Package is unsigned |
| 🟠 Caution | Script installs a Launch Daemon or Launch Agent |
| 🟠 Caution | Script uses `rm -rf` |
| 🟠 Caution | Script changes network configuration (`/etc/hosts`, `networksetup`, `scutil --set`) |
| 🟠 Caution | Script loads a kernel extension |
| 🟠 Caution | Script sets world-writable permissions |
| ℹ️ Info | Package is signed (developer and Team ID), number of scripts, non-standard install location |

> The review looks for text patterns. It flags *possible* concerns, including matches inside comments, and it is **not** malware detection. Use it to decide what to look at more closely.

---

## Apps (.app)

The header shows the icon, name, bundle ID, version and a **Signed** / **Ad Hoc** / **Unsigned** badge.

- **Components**: embedded frameworks, plug-ins, XPC services and helper tools, with the version and signature of each. Click one to see its details.
- **Overview**: version and build, signer and **Team ID**, architecture, minimum macOS, category.
- **Signing**: signature status, Team ID, **Hardened Runtime**, **Sandbox**, the certificate chain and **every entitlement**. Risky entitlements are highlighted.
- **Review**:

| Severity | Finding |
|---|---|
| ⚠️ Warning | App is unsigned |
| 🟠 Caution | Ad hoc signed · Hardened runtime not enabled · Not sandboxed |
| 🟠 Caution | Entitlements: Allow JIT, Allow Unsigned Executable Memory, Disable Library Validation, Allow DYLD Environment Variables |
| 🟠 Caution | Bundled Launch Daemons (run as root at boot) or Launch Agents (run at user login) |
| ℹ️ Info | Signed, hardened runtime, sandboxed, helper executables |

Many legitimate apps aren't sandboxed, especially admin and security tools. Treat Caution findings as context, not as problems.

## Good to know
- **Signature checks are informational.** Inspector shows the certificates in a package, but it doesn't verify notarisation or check with Apple. To confirm, run `pkgutil --check-signature` and `spctl -a -vv -t install` in Terminal.
- Very large packages show up to 10,000 items per component.
- **Useful with:** [PPPC Analyser](PPPC-Analyser) and [System Extensions](System-Extensions). Use Inspector to find the app or extension inside a package, export it, then drop it on those tools.
