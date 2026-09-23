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
| **MDM Magic licence server** (`magictoolboxlicenses.dan-df5.workers.dev`, on Cloudflare Workers) | Activation, deactivation, and at app launch when the licence token is due for renewal. Not during the trial | Your licence key and your Mac's hardware serial number, which links the licence to this Mac |
| **Package download links from Jamf Pro** | [Downloader](Downloader), when you download a package | A request for the package. No Jamf token is sent |
| **Icon links from Jamf Pro** | [Icons](Icons) and [Clone](Clone) | Requests to download the images. Self Service branding and Enrollment Customization images ([Icons](Icons)) and policy icons ([Clone](Clone)) are requested with your Jamf access token attached |

If your network uses a firewall or proxy allow-list, allow outbound HTTPS to your Jamf Pro servers, to `magictoolboxlicenses.dan-df5.workers.dev` (licensing), and to the hosts your Jamf Pro package and icon links point to ([Downloader](Downloader), [Clone](Clone) and [Icons](Icons)).

Access tokens are requested for each session. [Compare](Compare) revokes its tokens when you disconnect or start a new comparison. Other tools don't revoke their tokens: they expire on Jamf Pro's schedule.

## What is stored on your Mac

| Data | Where |
|---|---|
| Jamf credentials you choose to save (per tool or as a Saved Server) | macOS Keychain, this Mac only |
| Saved Server names, URLs, usernames and Client IDs | App preferences, inside the app's sandbox container |
| Licence key and activation token | macOS Keychain, tied to this Mac |
| Preferences, trial start date, reviewed conflicts | App preferences |
| [Login Item Profiles](Login-Item-Profiles) rule sets | The app's sandbox container (`~/Library/Containers/au.mdmmagic.MagicToolbox`) |
| Icons downloaded during an [Icons](Icons) scan | A temporary folder in the app's sandbox container, deleted when you click **Scan Again** |
| Debug logs | **Memory only**, cleared when the app quits |

## Files you create
Exported files are only written where **you** choose in a save or folder dialog. Take care with these:

- **Wipe backups (`.json`)** contain the full configuration of **every** object on the server: scripts, policies, profiles, extension attributes, API roles and more. The file is **not encrypted**. Store it as you would any sensitive configuration export. [Restore](Restore) trusts the file it's given, so only restore backups you created.
- **Web Content Filter profiles** with a server **Password** filled in store it as plain text in the `.mobileconfig`.
- **HTML reports** contain server names and object names. Check them before sharing outside your organisation.

## Using HTTP
The app allows plain `http://` server addresses. If you type one in a tool's credentials form, the app warns you that credentials will be sent unencrypted. There's no warning for an `http://` address added under **Saved Servers**. Use `https://` unless you're on an isolated private network.

## Least privilege
Use separate API clients with tightly limited roles for each job. See [Jamf API Permissions → Suggested roles](Jamf-API-Permissions#suggested-roles). Keep Delete privileges off accounts that can reach production.
