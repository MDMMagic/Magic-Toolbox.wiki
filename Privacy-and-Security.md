# Privacy and Security

> Approving Magic Toolbox for your organisation? The [Security FAQ](Security-FAQ) has detailed answers for security teams.

## At a glance
- Magic Toolbox is a **sandboxed** macOS app.
- It connects to the Jamf Pro servers you enter, to the MDM Magic licence server, and to download links your Jamf Pro server gives it (packages and icons).
- Credentials are kept in the **macOS Keychain**, and only when you choose to save them. They never sync to other devices.
- There is **no analytics or telemetry**. Nothing about your Jamf data is sent to MDM Magic.

## Network connections

| Destination | When | What is sent |
|---|---|---|
| **Your Jamf Pro server(s)** | When you connect in a tool | Your credentials (to get an access token) and the API requests the tool needs |
| **MDM Magic licence server** (`magictoolboxlicenses.mdmmagic.workers.dev`, on Cloudflare Workers) | Activation, deactivation, and at app launch when the licence token is due for renewal. Not during the trial | Your licence key and a random ID the app creates for this Mac, which links the licence to this Mac. No serial number or other hardware ID is sent |
| **Package download links from Jamf Pro** | [Downloader](Downloader), when you download a package | A request for the package. No Jamf token is sent |
| **Icon links from Jamf Pro** | [Icons](Icons) and [Clone](Clone) | Requests to download the images. The Jamf access token is only attached when the link points to your Jamf Pro server itself, never to other hosts |

If your network uses a firewall or proxy allow-list, allow outbound HTTPS to your Jamf Pro servers, to `magictoolboxlicenses.mdmmagic.workers.dev` (licensing), and to the hosts your Jamf Pro package and icon links point to ([Downloader](Downloader), [Clone](Clone) and [Icons](Icons)).

Access tokens are requested for each step and revoked on Jamf Pro when the step finishes, so they can't be reused. See [Are API tokens destroyed after use?](Security-FAQ#are-api-tokens-destroyed-after-use)

## What is stored on your Mac

| Data | Where |
|---|---|
| Jamf credentials you choose to save (per tool or as a Saved Server) | macOS Keychain, this Mac only |
| Saved Server names, URLs, usernames and Client IDs | App preferences, inside the app's sandbox container |
| Licence key, activation token, this Mac's random licence ID, trial start date and offline grace period | macOS Keychain, tied to this Mac |
| Preferences, reviewed conflicts | App preferences |
| [Login Item Profiles](Login-Item-Profiles) rule sets | The app's sandbox container (`~/Library/Containers/au.mdmmagic.MagicToolbox`) |
| Icons downloaded during an [Icons](Icons) scan | A temporary folder in the app's sandbox container, deleted when you click **Scan Again** |
| Debug logs | **Memory only**, cleared when the app quits |

## Files you create
Exported files are only written where **you** choose in a save or folder dialog. Take care with these:

- **Wipe backups (`.json`)** contain the full configuration of **every** object on the server: scripts, policies, profiles, extension attributes, API roles and more. They're **encrypted** with the passphrase you choose in Wipe. [Restore](Restore) needs the same passphrase and rejects a file that's been changed. Use a long passphrase and keep the file somewhere safe.
- **Unused backups (`.json`)** are saved before Unused deletes anything. They hold the full records of the deleted items, **encrypted** with the passphrase you enter when deleting, the same way as Wipe backups.
- **Web Content Filter profiles** with a server **Password** filled in store it as plain text in the `.mobileconfig`. The password is hidden on screen as you type it.
- **HTML reports** contain server names and object names. Check them before sharing outside your organisation.

## HTTPS only
Every connection uses HTTPS. If you type an `http://` address, in a tool or under **Saved Servers**, the app changes it to `https://`. macOS's App Transport Security is left at its defaults, so TLS 1.2 or later and a trusted certificate are required.

## Least privilege
Use separate API clients with tightly limited roles for each job. See [Jamf API Permissions → Suggested roles](Jamf-API-Permissions#suggested-roles). Keep Delete privileges off accounts that can reach production.
