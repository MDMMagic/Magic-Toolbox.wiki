# System Extensions

**Build a system extension approval profile (`com.apple.system-extension-policy`) from an app or installer.**

Security and networking tools often install system extensions that users must approve in System Settings. This tool finds the extensions and their Team IDs for you and builds the profile that approves them silently.

![System Extensions](images/system-extensions.png)

## How to use it
1. Drag a **`.app`**, **`.systemextension`** or **`.pkg`** onto the window, or click **Choose File…**
   > **Use the installed `.app`.** From a `.pkg`, the Team ID shows as *Unknown*, the extension type can only be guessed, and every bundle the package declares is listed, including the main app. Untick anything that isn't a system extension.
2. Review what was found: each extension's name, **bundle ID**, **Team ID** and type:
   - **Endpoint Security**
   - **Network Extension**
   - **Driver Extension**
   - or *unknown*, in which case it's added to the general allowed list
3. Untick any extensions you don't want to include.
4. Edit the **Profile name** if you like. The default is `System Extensions — <source>`, with your [prefix](Preferences#profile-name-prefixes) in front if you've set one.
5. Check the **Profile payload preview**, which groups extensions by Team ID.
6. **Save .mobileconfig…** or **Upload to Jamf Pro…** (see [Uploading Profiles](Uploading-Profiles)).

## What goes into the profile
- `AllowedSystemExtensions`: Team ID → bundle IDs
- `AllowedSystemExtensionTypes`: Team ID → extension types

## Where it looks
- **`.app`**: `Contents/Library/SystemExtensions/`
- **`.pkg`**: the bundles declared in the package's metadata, including nested packages

## Troubleshooting
| Symptom | Fix |
|---|---|
| *"… contains no system extensions."* | Drop the installed `.app` from `/Applications`. Some vendors install the extension from a separate helper app, so try that app too. |
| Team ID shows **Unknown** | You probably dropped a `.pkg` or an unsigned bundle. Drop the installed, signed `.app`, or look up the Team ID in the vendor's documentation. Don't deploy a profile with *Unknown* as the Team ID. |
| Extension type is unknown | Check the vendor's documentation. If the vendor needs a specific type, confirm it's included in the preview before deploying. |

**Tip:** use [Inspector](Inspector) to look at a vendor's installer before and after installing it.
