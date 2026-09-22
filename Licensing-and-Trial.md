# Licensing and Trial

Magic Toolbox is a paid app with a **free 72-hour trial**. A licence is a **one-time purchase** from **[mdmmagic.au](https://mdmmagic.au)**.

## The free trial

- The trial starts the first time you open Magic Toolbox and lasts **72 hours**.
- During the trial **every tool is fully usable**.
- The toolbar badge shows how long is left, for example **Trial – 41h 12m**. You can see the same in **About (?)**: *"Free Trial — 41h 12m remaining"*.
- When the trial ends, the main window changes to **Activate Magic Toolbox**, with a field for your licence key.

> During the trial, credentials saved to the Keychain in the **Compare** tool are only kept for the first instance. Once you've activated a licence, all four instances are saved.

## Activating a licence

1. Buy a licence at [mdmmagic.au](https://mdmmagic.au). Your key looks like this:
   ```
   MAGIC-XXXXXXXX-XXXXXXXX-XXXXXXXX
   ```
2. In Magic Toolbox, click the **licence badge** in the toolbar or the **About (?)** button. If your trial has ended, the activation screen is already showing.
3. Paste your key and click **Activate License**.
4. A confirmation appears and the badge changes to **Licensed**.

![About window showing an active licence](images/about-licence.png)

Activation needs an internet connection. The key is checked against the MDM Magic licence server and linked to this Mac.

## One key, one Mac

Each licence key is active on **one Mac at a time**. If you try to activate a key that's already in use on another Mac, you'll see:

> *Licence key is already active on another machine.*

### Moving a licence to another Mac
1. On the **old** Mac, **make sure you're online**, then open **About (?)** and click **Deactivate**. This frees the key. It happens straight away, with no confirmation. If you're offline, the licence is only removed from that Mac and the key stays linked to it.
2. On the **new** Mac, activate the key as usual.

If the old Mac is lost, broken or already wiped and you can't deactivate it, contact MDM Magic through [mdmmagic.au](https://mdmmagic.au) to have the key released.

## Working offline

When Magic Toolbox starts, it renews its licence with the server if needed, about once a day. You don't need to be online all the time:

- After a successful check, the app can start offline for about **a day**.
- If it starts after that and still can't reach the licence server, you get a **72-hour grace period** before tools lock.
- Connect to the internet again at any point and the licence renews the next time the app starts.

If the licence server rejects a key outright, for example because it was refunded or revoked, the app goes back to unlicensed straight away.

## Licence troubleshooting

| Message | What it means / what to do |
|---|---|
| *Invalid key format — please check your licence key.* | The key must look like `MAGIC-` followed by three groups of 8 characters (0–9, A–F), separated by hyphens. Check for missing characters or extra spaces. |
| *Licence key not recognised…* / *Licence key not found.* | The key doesn't exist. Copy it again from your purchase email. |
| *Licence key is already active on another machine.* | Deactivate it on the other Mac first (see above). |
| *Licence key has been revoked.* | Contact MDM Magic. |
| *Could not reach the licence server — check your internet connection.* | Check your network, proxy or firewall. The app needs outbound HTTPS to the licence server. See [Privacy and Security](Privacy-and-Security#network-connections). |

Buying or billing questions: **[mdmmagic.au](https://mdmmagic.au)**.
