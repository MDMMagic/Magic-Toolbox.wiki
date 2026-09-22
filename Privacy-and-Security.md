# Privacy and Security

## At a glance
- Magic Toolbox is a **sandboxed** macOS app.
- It connects **only** to the Jamf Pro servers you enter and to the MDM Magic licence server.
- Credentials are kept in the **macOS Keychain**, and only when you choose to save them.
- There is **no analytics or telemetry**. Nothing about your Jamf data is sent to MDM Magic.

## Network connections

| Destination | When | What is sent |
|---|---|---|
| **Your Jamf Pro server(s)** | When you connect in a tool | Your credentials (to get an access token) and the API requests the tool needs |
| **MDM Magic licence server** (a Cloudflare Workers endpoint) | Activation, deactivation, and a licence check when the app starts | Your licence key and your Mac's hardware serial number, which links the licence to this Mac |
| **Your Jamf Pro download links** | [Icons](Icons) | Requests to download Self Service icons from the links Jamf Pro provides |

If your network uses a firewall or proxy allow-list, allow outbound HTTPS to your Jamf Pro servers, to `*.workers.dev` (licensing), and to any host your Jamf Pro Self Service icon links point to (Clone and Icons).

Access tokens are requested for each session. [Compare](Compare) revokes its tokens when you disconnect or start a new comparison.

## What is stored on your Mac

| Data | Where |
|---|---|
| Jamf credentials you choose to save (per tool or as a Saved Server) | macOS Keychain |
| Saved Server names, URLs, usernames and Client IDs | App preferences, inside the app's sandbox container |
| Licence key and activation token | macOS Keychain, tied to this Mac |
| Preferences, trial start date, reviewed conflicts | App preferences |
| [Login Item Profiles](Login-Item-Profiles) rule sets | The app's sandbox container (`~/Library/Containers/au.mdmmagic.MagicToolbox`) |
| Debug logs | **Memory only**, cleared when the app quits |

## Files you create
Files are only written where **you** choose in a save dialog. Take care with these:

- **Wipe backups (`.json`)** contain the full configuration of **every** object on the server: scripts, policies, profiles, extension attributes, API roles and more. The file is **not encrypted**. Store it as you would any sensitive configuration export.
- **Web Content Filter profiles** with a server **Password** filled in store it as plain text in the `.mobileconfig`.
- **HTML reports** contain server names and object names. Check them before sharing outside your organisation.

## Using HTTP
If you enter an `http://` server address, the app warns you that credentials will be sent unencrypted. Use `https://` unless you're on an isolated private network.

## Least privilege
Use separate API clients with tightly limited roles for each job. See [Jamf API Permissions → Suggested roles](Jamf-API-Permissions#suggested-roles). Keep Delete privileges off accounts that can reach production.
