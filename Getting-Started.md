# Getting Started

## The Home screen

When you open Magic Toolbox you see its 44 tools in four categories: **Jamf Pro Tools**, **Audit & Health Check**, **Profile Builders** and **Content & Packages**. Each category shows how many tools it has. Click a category to open or close it, then click a tool to open it.

Below the categories, **Additional MDM Magic Tools** has tiles for the MDM Reporting Tool, Sparkle Feed AutoPkg and Terraform Builder. Each opens the app if it's installed, or the MDM Magic tools page if it isn't. See [Preferences](Preferences#third-party-tools).

If you've added app shortcuts in [Preferences](Preferences#custom-applications), or your organisation has deployed some, they appear in a **Custom Applications** section at the bottom.

If your organisation uses [Entra ID](Entra-ID) sign-in, the Home screen says **Sign In Required** until you sign in, then shows only the tools your groups allow. Your organisation can also hide tools or categories with a [configuration profile](Managed-Preferences).

Tools protected by [Tool Lock](Preferences#tool-lock) ask for your PIN before they open.

### Favourites
Pin the tools you use most to the top of the Home screen. **Right-click** a tool and choose **Pin to Favourites**. Pinned tools appear in a **Favourites** section above the categories, in the order you pinned them, with a count. Click **Favourites** to fold the section away.

To remove a tool, right-click it (in Favourites or its category) and choose **Unpin from Favourites**. Favourites are remembered on this Mac. A tool that's hidden by your organisation doesn't appear in Favourites, even if it's pinned.

Some tools have **tabs** at the top that switch between related views, for example **Send Command** and **Scheduled Commands** in [Command](Command).

![The Home screen](images/home.png)

![The Home screen with Jamf Pro Tools open](images/home-jamf-pro-tools.png)

The toolbar at the top of the window has these buttons:

| Button | What it does |
|---|---|
| **Home** | Goes back to the tool grid. Only shown while a tool is open |
| **Licence badge** (*Licensed* / *Trial – 6d 23h* / *Unlicensed*) | Opens **About**, where you activate or deactivate your licence |
| **Sign In** | Signs in with your Microsoft account. Only shown when your organisation has set up [Entra ID](Entra-ID). Once signed in, it shows your first name: click it to sign out |
| **Appearance** | Cycles through following the system, Light and Dark |
| **Debug Log** | Opens the captured logs (see [Preferences](Preferences#debug-logging)) |
| **About (?)** | Shows the version, licence details, and links to the website and GitHub |
| **Close** | Hides the window. The app keeps running in the menu bar |

### The menu bar icon
Magic Toolbox keeps a **wand** icon in the macOS menu bar. From there you can:
- open the main window, or go straight to any tool
- open **Preferences…** (also **⌘,**)
- **Quit Magic Toolbox** (⌘Q)

![Menu bar menu](images/menu-bar.png)

Closing the window does **not** quit the app. Use **Quit** in the menu bar menu to quit it completely.

### While a tool is changing Jamf Pro
While a tool is writing to Jamf Pro (cloning, wiping, disabling, restoring, deleting or uploading), the rest of the app waits for it:
- **Home** and the other tools are unavailable until it finishes.
- Closing the window or quitting asks first. **Keep Running** is the default. If you choose **Close Anyway**, the run carries on in the background and the Home screen says so when you reopen the window.
- If the trial ends during a run, the activation screen appears once the run has finished.

Only one copy of Magic Toolbox runs at a time. If you open it again, the window that's already running comes to the front.

---

## Connecting to Jamf Pro

Most tools start with a **Connect** step. The form looks the same everywhere:

1. **Jamf Pro Instance**: your server address. Your organisation may [fill this in for you](Managed-Preferences#jamf-pro-defaults), and may lock it so it can't be changed.
   - Typing just the tenant name, for example `acme`, fills in `acme.jamfcloud.com`.
   - Magic Toolbox always connects over HTTPS. `https://` is added if you leave it out, and an `http://` address is changed to `https://`.
   - On-premises servers work too: enter the full URL, including the port if you use one, e.g. `https://jamf.acme.com:8443`. The server needs a valid certificate your Mac trusts and TLS 1.2 or later.
2. **Authentication**, one of:
   - **API Client (OAuth)**: a Client ID and Client Secret. **Recommended.**
   - **Username & Password**: a Jamf Pro user account.
3. **Save credentials to Keychain** (optional) fills in the form automatically the next time you open **that tool**. The credentials are saved when you move on from the Connect step, not while you're typing. Turning the switch off, or clicking **Clear Saved**, removes the saved entry. If you have [Saved Servers](#saved-servers), click one to fill in the form, or click **Enter credentials manually…** to show the fields.
4. Click **Connect**.

[Compare](Compare) has its own connect form, with a **Save to Keychain** switch for each instance.

### How Magic Toolbox signs in
- **API Client (OAuth)**: the app requests an access token from `/api/oauth/token` with the client credentials grant.
- **Username & Password**: the app requests a token from `/api/v1/auth/token` with basic authentication.

Every request carries the User-Agent `MagicToolbox-macOS/<version>`, so the traffic can be identified in Jamf Pro and proxy logs. See [Jamf Integration Reference](Jamf-Integration-Reference).

The access token is kept in memory only and is never saved. Shortly before it expires, the app signs in again with the same credentials. When a step finishes, the app asks Jamf Pro to revoke the token, so it can't be used again (see the [Security FAQ](Security-FAQ#are-api-tokens-destroyed-after-use)). Each request times out after 30 seconds.

If Jamf Pro is busy and answers *Too Many Requests* (429) or *Service Unavailable* (503), the request is retried a few times before it fails. If sign-in fails for a reason other than wrong credentials, such as a wrong URL or a server error, the error shows what Jamf Pro actually returned rather than *Authentication failed*.

![Connect form](images/connect-form.png)

### The permission check
After you sign in, Magic Toolbox looks up what your account is allowed to do and lists each privilege the tool needs as **Allowed** or **Denied**:

- **All permissions verified**: click **Continue →**.
- **Permission issues detected**: you can fix the account in Jamf Pro (**Settings → System → API Roles & Clients**), or click **Proceed Anyway →**. Actions that need a missing privilege will fail, and the tool reports each failure.
- **Back** returns to the Connect step.

![Permission check with all privileges allowed](images/clone-permissions.png)

For the privilege checks to work, the account also needs to be able to read its own permissions. See [Jamf API Permissions](Jamf-API-Permissions#privileges-every-account-needs).

For a username and password account set to **Group Access**, the check combines the privileges of every local Jamf Pro account group it belongs to. Privileges that come from an **LDAP** group can't be read through the API, so the check says so and you can **Proceed Anyway →**.

### Creating an API client in Jamf Pro (recommended)
1. In Jamf Pro, go to **Settings → System → API Roles and Clients**.
2. **API Roles → New**: give it a name (e.g. *Magic Toolbox – Read Only*) and add the privileges from [Jamf API Permissions](Jamf-API-Permissions).
3. **API Clients → New**: give it a name, assign the role, set a token lifetime, and **enable** the client.
4. Click **Generate Client Secret**, then copy the Client ID and Secret into Magic Toolbox.

**Tip:** make separate roles for different jobs, for example a read-only role for auditing and a role with write access for Clone and Wipe, so you only use write access when you mean to.

---

## Saved Servers

If you work with several Jamf Pro servers, save them once and choose them from any tool.

1. On the Home screen, open **Saved Servers → Manage Servers…**

![Saved Servers](images/saved-servers.png)

2. Click **Add Server** and fill in:
   - **Display Name**, e.g. *Acme Production*
   - **Jamf Pro URL**, e.g. `company.jamfcloud.com`
   - **API Client (OAuth)** or **Username & Password** details
3. Click **Add Server**.

![Add Server sheet](images/add-server.png)

From then on, the Connect step of each tool shows a **Saved Servers** list. Click a server to fill in the form, or choose **Enter credentials manually…** to type different details. When you click a saved server and connect, the tool remembers which server you picked. It keeps a link to the saved server, not a copy of its password or secret, so the secret is only stored once.

The display name, URL, authentication type, username and Client ID are kept in the app's preferences. The full credentials, including the password or client secret, are kept in the macOS Keychain. In **Manage Servers…**, click **Test** next to a server to check that its credentials work: it signs in and shows **Connected** or **Failed** (hover over **Failed** to see why). You can also **Edit** a saved server (tools pick up the change the next time you open them) and drag servers to change their order. The trash button asks you to confirm, then deletes the server and its saved credentials from the Keychain. Deleting a server also removes every copy of its credentials that tools had saved, including in [Compare](Compare).

### Jamf Platform API profiles
**Manage Servers…** has two tabs: **Jamf Pro** and **Jamf Platform API**. The Jamf Platform API is only used by [Create](Create#jamf-platform-blueprints-and-compliance-benchmarks), for Blueprints and Compliance Benchmarks.

1. Open the **Jamf Platform API** tab. With nothing saved yet, it explains what the tab is for.
2. Click **Add Server** (the button adds to whichever tab is open) and fill in a display name, the **Region** (**US**, **EU** or **APAC**), the **Client ID**, the **Environment ID** and the **Client Secret**.
3. Click **Add Server**.

![Manage Servers: Jamf Platform API tab](images/saved-servers-platform.png)

**Edit** fills in the saved details. The secret is loaded from the Keychain, and you can leave it blank to keep the existing one. **Delete** asks first, and removes the profile and its secret from the Keychain. The **Jamf Pro** tab isn't affected by anything you do here.

You can also save Platform API credentials from inside Create, with **Save as Profile**.

---

## Common features

- **Step bar**: most tools show a step bar at the top (for example *Connect → Options → Scan → Results*) so you can see where you are.
- **HTML reports**: many tools can **Export HTML**. Reports are single, self-contained files that open in any browser. They all share one layout: a header, summary cards, collapsible sections you can search and filter, **Expand all** / **Collapse all**, and a light/dark switch that's remembered across every Magic Toolbox report. In [Preferences](Preferences#report-theme) you can set the accent colour and add your organisation's name and logo, used by every report.
- **Drag and drop**: tools that work on a local app or package (Inspector, PPPC Analyser, System Extensions, Web Content Filter, Notifications, and the Icons **Extract from .app** window) accept a file dropped onto the window. If you drop several files, only the first one is used. [Profile Signer](Profile-Signer) and [Profile Unsigner](Profile-Unsigner) take several files at once.
- **Journals**: [Clone](Clone), [Wipe](Wipe), [Disable](Disable), [Restore](Restore) and deleting in [Unused](Unused) write every change to a journal file as it happens, so there's a record even if the app is force-quit. It's saved next to the backup file when possible, otherwise in your Downloads folder, otherwise in the app's Application Support folder (`MagicToolbox/Journals`). The results screen shows where, with **Show in Finder**.
- **Incomplete results**: when something can't be read from Jamf Pro, tools say the results are incomplete and name what's missing, rather than showing an all-clear.
