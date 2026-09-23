# Troubleshooting and FAQ

## Connecting to Jamf Pro

**Connecting shows *"Permission check blocked: … missing the "Read API Integrations" privilege"*** (or *Read API Roles* / *Read Accounts*).
Magic Toolbox needs to read the account's own permissions to show the permission check. Add the privilege it names to the API role (for API clients) or to the account (for username and password). See [Jamf API Permissions](Jamf-API-Permissions#privileges-every-account-needs).

**Permissions show *Denied*, but I know the account has them.**
- **Username & password accounts:** privileges that come from a Jamf Pro **group** may not be detected. Click **Proceed Anyway →** (the actions will still work), or use an API client instead.
- **API clients:** check that the client is **enabled** and that the role is actually assigned to it. The app reads the privileges each time you connect, so after changing the role, go **Back** and connect again.
- Jamf sometimes renames privileges between versions. If the tool works after **Proceed Anyway →**, you can ignore the warning.

**I get *"Authentication failed — please check your credentials."***
- API client: check the Client ID and Secret, check the client is **enabled**, and make sure the secret hasn't been regenerated.
- Username & password: accounts that sign in only through SSO can't use the API directly. Use an API client.
- Check the server address. Just `acme` becomes `acme.jamfcloud.com`. For on-premises servers, include `https://` and the port.

**The connection times out.**
Check that your Mac can reach the server (VPN, proxy, firewall). Each request times out after 30 seconds, and a network failure shows as *"Network error: …"*.

**A tool fails partway through on a large server.**
Very large servers can hit Jamf Pro API rate limits or time-outs. Run the tool again. Tools that only read are always safe to repeat. Turn on [debug logging](Preferences#debug-logging) for the tool to see which request failed.

## Licensing
See [Licensing and Trial → Licence troubleshooting](Licensing-and-Trial#licence-troubleshooting).

**All the tools are locked and the window says *Activate Magic Toolbox*.**
The 72-hour trial has ended, or the licence was removed from this Mac. Enter your licence key. See [Licensing and Trial](Licensing-and-Trial#whats-locked-without-a-licence).

## The app

**I closed the window and can't find the app.**
It's still running in the menu bar. Click the **wand** icon and choose **Open Magic Toolbox**.

**How do I quit completely?**
Click the menu bar icon → **Quit Magic Toolbox** (⌘Q).

**Where are my saved credentials?**
In the macOS Keychain, on this Mac only. Each tool saves its own, and only when **Save credentials to Keychain** is on. Use **Saved Servers** on the Home screen to share one set of credentials across all tools. See [Getting Started → Saved Servers](Getting-Started#saved-servers).

**Drag and drop does nothing.**
Check the file type the tool accepts. Unsupported files are ignored. Inspector takes `.pkg`, `.mpkg` and `.app`. PPPC Analyser and Notifications take `.app` and `.pkg`. System Extensions takes `.app`, `.systemextension` and `.pkg`. Web Content Filter and the Icons **Extract from .app** window take `.app` only. Disk images (`.dmg`) aren't supported anywhere: mount the image first and drop what's inside.

## Tool questions

**Is it safe to point Magic Toolbox at production?**
These tools are **read-only** and safe on production: [Compare](Compare), [Profile Conflicts](Profile-Conflicts), [Smart Group Audit](Smart-Group-Audit), [Downloader](Downloader), the [Icons](Icons) scan, and the scan in [Unused](Unused).
These **change** Jamf Pro: [Clone](Clone) (destinations), [Restore](Restore), deleting in [Unused](Unused), uploads from the profile builders and [Icons](Icons), and [Wipe](Wipe) (**never on production**).

**Can Clone copy packages?**
No. Package files can't be transferred through the Jamf Pro API. Clone lists any missing packages so you can upload them yourself. See [Clone](Clone#tips-and-limitations).

**Can I undo a Wipe?**
Only with the backup file and [Restore](Restore). Restore creates new objects with new IDs. App Installers can't be restored.

**Can I undo a delete in Unused?**
No. Unused doesn't make a backup. See the warning in [Unused](Unused#deleting-items).

**My uploaded profile replaced an existing one.**
Uploading updates an existing profile with the same name. See [Uploading Profiles](Uploading-Profiles#if-a-profile-with-the-same-name-already-exists).

**Does Magic Toolbox support Intune, Kandji/Iru, Mosyle or other MDMs?**
Magic Toolbox is built for **Jamf Pro**. The local tools ([Inspector](Inspector) and the profile builders' `.mobileconfig` output) work with any MDM that accepts custom configuration profiles.

**Where do I download Magic Toolbox?**
From the [Releases page](https://github.com/MDMMagic/MagicToolBox/releases/latest). Download the `.pkg` under **Assets** and run it to install **Magic Toolbox.app**. See [Installation](Installation).

## Reporting a bug
1. Turn on [debug logging](Preferences#debug-logging) for the tool.
2. Reproduce the problem.
3. Open **Preferences → Debug Logging → View Logs**, click **Copy**, and remove anything sensitive.
4. [Open an issue](https://github.com/MDMMagic/MagicToolBox/issues) with:
   - your Magic Toolbox version (**About (?)**) and macOS version
   - your Jamf Pro version (and whether it's Jamf Cloud or on-premises)
   - the steps to reproduce, what you expected and what happened
   - the debug log
