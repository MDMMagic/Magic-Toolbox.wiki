# Inspector

**Look inside a `.pkg` installer or `.app` bundle without installing or running it.** Everything happens on your Mac. Inspector doesn't connect to Jamf Pro or the internet, doesn't run any command-line tools (such as `pkgutil`, `xar` or `codesign`), and doesn't unpack anything to a temporary folder. It reads the package in memory and uses the macOS Security framework for signatures.

Check a vendor's installer before you upload it to Jamf Pro: who signed it, what it installs, which scripts it runs, and whether any of those scripts do something risky.

## How to use it
Drag a **`.pkg`**, **`.mpkg`** or **`.app`** onto the window, or click **Choose File…**. Disk images (`.dmg`) aren't supported. Mount the image and drop the `.pkg` or `.app` from inside it.

**Inspect Another** starts over. If the file can't be read, **Try Another File** takes you back.

---

## Packages (.pkg)

The header shows the package title, identifier, version and a **Signed** / **Unsigned** badge. A sidebar on the left lists the sections (**Overview**, **Scripts**, **Items**, **Receipts** and **Review**), with a count next to each: scripts, installed items, components already installed, and Review warnings (or cautions, if there are no warnings). Drag the edge of the sidebar to make it wider or narrower.

![Inspector: package overview](images/inspector-overview.png)

### Overview
- Package type: **Distribution Package** with the number of components, or **Flat Package** with its identifier
- **Installs N items** and the size on disk
- **Signed by** (the developer certificate), or *Unsigned package*
- **Runs N install scripts**, or **No install scripts** (*Installs files only*)
- **Requires macOS X or later**, if the package declares it
- **Certificate Chain**: click a certificate for its issuer and expiry date. Expired certificates are flagged.
- **Components** or **Package** details: identifier, version, install location
- **Source**: the file name and folder of the package you dropped

The signer and Team ID come from the certificates embedded in the package. Inspector doesn't check that the signature is valid (see [Good to know](#good-to-know)).

### Scripts
- Every file in each component's `Scripts` archive (for example `preinstall`, `postinstall` and any helper scripts they call), with syntax colouring.
- Scripts containing `curl`, `wget`, `sudo`, `rm -rf` or `chmod 777` get a ⚠️ marker and a red banner.
- Toolbar buttons to search in the script (**Find in script…**), copy it to the clipboard, and export it to a file.
- Compiled (binary) scripts can't be shown, copied or exported.
- **Filter scripts…** to narrow the list.

### Items (the files it installs)
- A folder tree of every file the package installs, read from the package payload (or from its bill of materials if the payload can't be read). Bundles such as `.app`, `.framework`, `.plugin`, `.kext` and `.systemextension` are shown as a single item with their total size.
- **Filter files…** searches by name.
- The ⚠️ toggle shows **only files installed to temporary locations** (`/tmp`, `/var/tmp`, `/var/folders` and their `/private` equivalents), which is a common sign of an installer that stages and runs something else. These items are labelled *Writable system path*.
- Select an item to see its **kind** (app, framework, launch item, system extension, kernel extension…), **architecture** (Apple Silicon, Intel or Universal), **size**, **permissions**, **owner** and **group**, and for bundles its identifier and version.
- **Copy Path** copies the install path.
- **Export File** / **Export Folder** extracts an item from the package straight to the place you choose, for example to inspect an embedded app or launch daemon plist. Nothing is installed.
- Right-click for **Copy Path** / **Copy Name**.

### Receipts
Shows whether each component is **already installed on this Mac**, with the installed version and date. Handy for checking what an upgrade will replace. Inspector reads the receipts in `/private/var/db/receipts/` on the Mac you're using, not your fleet.

### Review
A rule-based safety review of the package signature and the text of each script, with findings graded **Warning**, **Caution** and **Info**. Matches are not case-sensitive.

| Severity | Finding |
|---|---|
| ⚠️ Warning | Script downloads from the network (`curl`, `wget`) |
| ⚠️ Warning | Script changes security settings (`csrutil disable`, `spctl --master-disable`, `systemextensionsctl reset`) |
| ⚠️ Warning | Script runs decoded or piped code (`base64 --decode`, `base64 -D`, `\| bash`, `\| sh`, `\| python`, `eval`) |
| ⚠️ Warning | Install scripts are compiled binaries, so they can't be reviewed as text |
| 🟠 Caution | Package is unsigned |
| 🟠 Caution | Script mentions `/Library/LaunchDaemons` or `/Library/LaunchAgents` (installs a Launch Daemon or Launch Agent) |
| 🟠 Caution | Script uses `rm -rf` |
| 🟠 Caution | Script changes network configuration (`/etc/hosts`, `networksetup`, `scutil --set`) |
| 🟠 Caution | Script loads a kernel extension (`kextload`, `kextutil`, or mentions `/Library/Extensions`) |
| 🟠 Caution | Script sets world-writable permissions (`chmod 777`, `chmod a+rwx`, `chmod o+w`) |
| ℹ️ Info | Package is signed (developer and Team ID), number of scripts or *No install scripts*, component installs somewhere other than `/` |

> The review looks for text patterns. It flags *possible* concerns, including matches inside comments, and it is **not** malware detection. Use it to decide what to look at more closely.

---

## Apps (.app)

The header shows the icon, name, bundle ID, version and a **Signed** / **Ad Hoc** / **Unsigned** badge. The app is read from disk and never launched.

The sidebar on the left has two parts. **Bundle** holds **Overview**, **Signing** and **Review** (with a count of warnings or cautions). **Contents** lists every embedded component. Drag the edge of the sidebar to resize it.

- **Contents**: embedded frameworks (`Contents/Frameworks`), plug-ins (`Contents/PlugIns`), XPC services (`Contents/XPCServices`) and helper tools (`Contents/MacOS`, `Contents/Helpers`, `Contents/Library/PrivilegedHelperTools`). Click one to see its details, including its version, architecture and signer. This section only appears if the app has any.
- **Overview**: version and build, signer and **Team ID**, architecture, minimum macOS, copyright, category, main executable.
- **Signing**: signature status (**Signed (Valid)** or **Signed (Invalid)**), Team ID, **Hardened Runtime**, **Sandbox**, the certificate chain and **every entitlement**. Code-signing exceptions (`com.apple.security.cs.allow…` and `cs.disable…`) are shown in orange, and private Apple entitlements (`…private…`) in red.
- **Review**:

| Severity | Finding |
|---|---|
| ⚠️ Warning | App is unsigned |
| 🟠 Caution | Ad hoc signed · Hardened runtime not enabled · Not sandboxed |
| 🟠 Caution | Entitlements: Allow JIT, Allow Unsigned Executable Memory, Disable Library Validation, Allow DYLD Environment Variables |
| 🟠 Caution | Bundled Launch Daemons (run as root at boot) or Launch Agents (run at user login), found in `Contents/Library/LaunchDaemons` and `Contents/Library/LaunchAgents` |
| ℹ️ Info | Signed (developer and Team ID), hardened runtime, sandboxed, helper executables |

Entitlements are only flagged when set to `true`.

Many legitimate apps aren't sandboxed, especially admin and security tools. Treat Caution findings as context, not as problems.

## Good to know
- **Signature checks are informational.** For a package, Inspector shows the certificates embedded in it but doesn't check that the signature is valid. For an app, it checks the code signature on disk but skips the check of the app's resources. It never checks notarisation or contacts Apple. To confirm, run `pkgutil --check-signature` (packages) or `codesign --verify --deep` (apps), and `spctl -a -vv` (add `-t install` for packages), in Terminal.
- Very large packages show up to 10,000 items per component.
- **Useful with:** [PPPC Analyser](PPPC-Analyser) and [System Extensions](System-Extensions). Use Inspector to find the app or extension inside a package, export it, then drop it on those tools.
