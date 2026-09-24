# Cert & Token Expiry

**See when a Jamf Pro server's Apple push certificate, Automated Device Enrollment tokens and Volume Purchasing tokens expire.** Read-only.

When one of these lapses, devices stop checking in, stop enrolling or stop getting apps. This tool puts all the expiry dates in one place.

## How to use it
Enter the server details and click **Connect & Scan**. There's no separate permission screen. The scan checks, in order:

| Check | Source |
|---|---|
| **APNs Push Certificate** | The server's MDM push certificate |
| **Device Enrollment (ADE)** | Every Automated Device Enrollment (DEP) server token |
| **Volume Purchasing (VPP)** | Every volume purchasing location's token |

## Results

Each item gets a status from the days left until it expires:

| Status | Days left |
|---|---|
| **Expired** | Already expired |
| **Critical** | Fewer than 30 |
| **Warning** | 30 to 89 |
| **OK** | 90 or more |
| **Unknown** | No expiry date could be read. The row explains why |

Counts for **Expired**, **Critical**, **Warning** and **OK** are shown at the top. Items are listed soonest first, and you can filter by status.

**Unknown** usually means:
- **APNs Push Certificate:** Jamf Pro versions report the push certificate differently, and the tool couldn't find its expiry date. Check **Settings → Global Management → Push Certificates** in Jamf Pro.
- **ADE / VPP:** none are set up on the server, or the list couldn't be read.

## Export
**Export HTML** saves `CertExpiry_<server>.html` with the counts and a section per type that you can filter by status. **Scan Again** returns to the start.

## Tips
- Run it regularly, or before a renewal date, so nothing lapses unnoticed.
- Apple push certificates must be renewed with the **same Apple Account** that created them. Renewing with a different one means re-enrolling every device.

**Permissions:** read access to Push Certificates, Automated Device Enrollment and Volume Purchasing Locations. If one can't be read, that row shows **Unknown** and the rest of the scan continues.
