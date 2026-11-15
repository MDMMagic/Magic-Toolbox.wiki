# Webhook Manager

**See every webhook in Jamf Pro, turn webhooks on or off, and delete the ones you don't need.** ✏️ Changes webhooks.

## How to use it
1. **Connect to Jamf Pro** and click **Connect →**. The tool checks it can read **Webhooks**. Then click **Continue →** (or **Proceed Anyway →**).
2. Every webhook is listed. The header shows how many there are, and how many are enabled and disabled. Webhooks are read through the Jamf Pro API, or the Classic API on servers where that isn't available. If they can't be read at all, you go back to the Connect step with the reason.

If there aren't any, you see **No webhooks configured** with where to add one in Jamf Pro.

![Webhook Manager with no webhooks](images/webhook-manager-empty.png)

## The list
Each webhook shows its **Name**, the **Event** that triggers it, its **Status** and its URL. Type in **Filter…** to search. **Refresh** reloads the list from Jamf Pro.

Under **Actions**:
- The **enabled switch** turns the webhook on or off in Jamf Pro straight away. There's no confirmation, but you can switch it back.
- The **trash** button (*Delete webhook*) asks first: *This will permanently remove the webhook from Jamf Pro. This cannot be undone.* Click **Delete** to confirm.

If a change fails, the reason is shown above the list.

## Tips
- Turn a webhook off rather than deleting it while you check whether anything still depends on it. The receiving service won't get events while it's off.
- Webhooks aren't included in [Wipe](Wipe) backups or [Clone](Clone). Note a webhook's settings in Jamf Pro before you delete it.

**Permissions:** Read Webhooks. **Update Webhooks** to turn webhooks on or off, and **Delete Webhooks** to delete them. The permission screen only checks read access.
