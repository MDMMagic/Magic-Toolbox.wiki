# Licensing and Trial

> [!WARNING]
> **Licence purchasing is not available at the moment, but will be in the near future.** If you would like a licence, email [licensing@mdmmagic.au](mailto:licensing@mdmmagic.au) to be notified once purchasing becomes available. In the meantime, every new install includes a 72-hour free trial with all features unlocked.

Magic Toolbox is a paid app with a **free 72-hour trial**. A licence is a **one-time purchase** from **[mdmmagic.au](https://mdmmagic.au)**.

## The free trial

- The trial starts the first time you open Magic Toolbox and lasts **72 hours**. It counts clock time from that first launch, so it keeps running while the app is closed. The start date is kept in the macOS Keychain, so reinstalling the app doesn't restart it.
- During the trial **every tool is fully usable**.
- The toolbar badge shows how long is left, for example **Trial – 41h 12m**. You can see the same in **About (?)**: *"Free Trial — 41h 12m remaining"*.
- When the trial ends, the main window changes to **Activate Magic Toolbox**, with a field for your licence key. This happens even if a tool is open.

> During the trial, credentials saved to the Keychain in the **Compare** tool are only kept for the first instance. Once you've activated a licence, all four instances are saved.

## What's locked without a licence

Once the trial has ended and there's no active licence:
- **Every tool is locked**, including the ones that run only on your Mac, such as [Inspector](Inspector). The window shows the activation screen instead of the tool grid.
- The toolbar still works. You can open **About (?)** to activate a key, **Preferences** and the **Debug Log**.
- **About (?)** shows *"Trial Expired — all tools are locked"* and the badge shows **Unlicensed**.

Your saved servers, credentials and preferences are kept. They're there again as soon as you activate.

## Activating a licence

1. Buy a licence at [mdmmagic.au](https://mdmmagic.au). Your key looks like this:
   ```
   MAGIC-XXXXXXXX-XXXXXXXX-XXXXXXXX
   ```
2. In Magic Toolbox, click the **licence badge** in the toolbar or the **About (?)** button. If your trial has ended, the activation screen is already showing.
3. Paste your key and click **Activate License** (in **About**) or **Activate Licence** (on the activation screen).
4. A confirmation appears and the badge changes to **Licensed**.

![About window showing an active licence](images/about-licence.png)

The key isn't case-sensitive, and spaces before or after it are ignored. On the activation screen, the field formats the key for you: it adds the `MAGIC-` prefix and hyphens, and drops any character that can't be part of a key. **Activate Licence** stays greyed out until the key is complete.

Activation needs an internet connection. The app sends your licence key and a random ID it created for this Mac to the MDM Magic licence server, which links the key to this Mac. The ID is kept in the macOS Keychain. No serial number or other hardware ID is sent. See [Privacy and Security](Privacy-and-Security#network-connections).

Once activated, **About (?)** shows **Licensed** and a masked copy of your key (only the last group of characters is visible). The key and a signed licence token are stored in the macOS Keychain on this Mac only.

## One key, one Mac

Each licence key is active on **one Mac at a time**. If you try to activate a key that's already in use on another Mac, you'll see:

> *Licence key is already active on another machine.*

Activating the same key again on the Mac it's already linked to works, for example after the key has been removed from that Mac. If macOS is reinstalled, or the app's `machine-id` Keychain entry is deleted, the Mac gets a new ID and counts as a different Mac: deactivate first, or contact MDM Magic to have the key released.

### Moving a licence to another Mac
1. On the **old** Mac, **make sure you're online**, then open **About (?)** and click **Deactivate**. This frees the key. It happens straight away, with no confirmation. If you're offline, the licence is only removed from that Mac and the key stays linked to it.
2. On the **new** Mac, activate the key as usual.

After you deactivate, the old Mac goes back to the trial if there's time left on it. Otherwise it shows the activation screen.

If the old Mac is lost, broken or already wiped and you can't deactivate it, contact MDM Magic through [mdmmagic.au](https://mdmmagic.au) to have the key released.

## Working offline

Each successful activation or check gives the Mac a signed licence token that's valid for **25 hours**. The licence is checked when the app starts, not while it's running:

- If the token has more than 12 hours left, the app doesn't contact the server at all.
- Otherwise it asks the server for a new token. If the server can't be reached but the token hasn't expired yet, the app stays licensed.
- If the token has expired and the server still can't be reached, a **72-hour grace period** starts. It starts once and doesn't reset each time you open the app. Its end date is kept in the macOS Keychain. During the grace period the app stays licensed.
- If the app starts after the grace period has ended and still can't reach the server, it removes the licence key from this Mac. Once you're back online, activate the same key again. It's still linked to this Mac, so it activates straight away.

Connect to the internet at any point before then and the licence renews the next time the app starts.

If the licence server rejects a key outright, for example because it was refunded or revoked, the app removes the key from this Mac and goes back to unlicensed straight away.

## Licence troubleshooting

| Message | What it means / what to do |
|---|---|
| *Invalid key format — please check your licence key.* | The key must look like `MAGIC-` followed by three groups of 8 characters (0–9, A–F), separated by hyphens. Check for missing or extra characters. |
| *Licence key not recognised…* / *Licence key not found.* | The key doesn't exist. Copy it again from your purchase email. |
| *Licence key is already active on another machine.* | Deactivate it on the other Mac first (see above). |
| *Licence key has been revoked.* | Contact MDM Magic. |
| *Could not reach the licence server — check your internet connection.* | Check your network, proxy or firewall. The app needs outbound HTTPS to the licence server, and gives up after 10 seconds. See [Privacy and Security](Privacy-and-Security#network-connections). |

Buying or billing questions: **[mdmmagic.au](https://mdmmagic.au)**.
