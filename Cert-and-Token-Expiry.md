# Cert & Token Expiry

**See when a Jamf Pro server's Apple push certificate, Automated Device Enrollment tokens and Volume Purchasing tokens expire, and whether it uses an External CA.** Read-only.

When one of these lapses, devices stop checking in, stop enrolling or stop getting apps. This tool puts all the expiry dates in one place.

## How to use it
Enter the server details and click **Connect & Scan**. There's no separate permission screen. The scan checks, in order:

| Check | Source |
|---|---|
| **APNs Push Certificate** | The server's MDM push certificate |
| **Certificate Authority** | Whether an **External CA** is configured, or the server uses Jamf Pro's built-in CA |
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
| **Info** | Not an expiry check. Used for the **External CA** row |

Counts for **Expired**, **Critical**, **Warning** and **OK** are shown at the top. Items are listed soonest first, and you can filter by status.

**Unknown** usually means:
- **APNs Push Certificate:** Jamf Pro versions report the push certificate differently, and the tool couldn't find its expiry date. Check **Settings → Global Management → Push Certificates** in Jamf Pro.
- **ADE / VPP:** none are set up on the server, or the list couldn't be read.

### External CA
Jamf Pro's built-in certificate authority doesn't expire, so this row has no date. It shows **Info** with one of these:

| Result | Meaning |
|---|---|
| **Configured** | An External CA is set up in **Settings → Global Management → PKI Certificates** |
| **Not configured — using Jamf's built-in CA** | The server uses Jamf Pro's own CA |
| **Could not determine** / **Could not fetch** | The CA details couldn't be read or understood. Check **Settings → Global Management → PKI Certificates** in Jamf Pro |

## Export
**Export HTML** saves `CertExpiry_<server>.html` with the counts and a section per type that you can filter by status. The Certificate Authority section has no **Expires** column. **Scan Again** returns to the start.

## Tips
- Run it regularly, or before a renewal date, so nothing lapses unnoticed.
- Apple push certificates must be renewed with the **same Apple Account** that created them. Renewing with a different one means re-enrolling every device.

**Permissions:** read access to Push Certificates, PKI (certificate authority), Automated Device Enrollment and Volume Purchasing Locations. If one can't be read, that row shows **Unknown** (or **Could not fetch** for the External CA row) and the rest of the scan continues.
