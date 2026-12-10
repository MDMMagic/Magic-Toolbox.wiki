# Jamf Integration Reference

How Magic Toolbox talks to Jamf: which APIs and endpoints it uses, how it identifies itself, and how it keeps its load on Jamf Pro low. This page is for Jamf administrators, security teams and Jamf, and applies to both the Mac app and [Magic Toolbox for iPhone and iPad](Magic-Toolbox-for-iPhone-and-iPad).

For the privileges each tool needs, see [Jamf API Permissions](Jamf-API-Permissions).

## At a glance

| | |
|---|---|
| **Jamf products** | Jamf Pro (Jamf Cloud and on-premises). Jamf Platform API for Blueprints and Compliance Benchmarks in [Create](Create#jamf-platform-blueprints-and-compliance-benchmarks). Jamf School isn't used |
| **APIs** | Jamf Pro Classic API (`/JSSResource`), Jamf Pro API (`/api`), Jamf Platform API (`https://{region}.api.jamfcloud.com`) |
| **Authentication** | Jamf Pro API client (client credentials, recommended) or a Jamf Pro user account (basic auth to get a bearer token). Jamf Platform API client for the Platform API |
| **Installed on Jamf Pro** | Nothing. No plug-ins, scripts, extension attributes or webhooks are added unless an admin uses a tool to create them |
| **Runs** | Only when an admin opens a tool and starts it. There's no background sync or polling. The one exception is [Scheduled Commands](Command#scheduled-commands), which send at the time the admin chose |
| **Data** | Kept on the admin's Mac, iPhone or iPad. Nothing from Jamf Pro is sent to MDM Magic. See [Privacy and Security](Privacy-and-Security) |

## User-Agent

Every request to Jamf Pro and to the Jamf Platform API carries a User-Agent header that identifies the app and its version:

| App | User-Agent |
|---|---|
| Magic Toolbox for macOS | `MagicToolbox-macOS/<version>`, for example `MagicToolbox-macOS/1.2.0` |
| Magic Toolbox for iPhone and iPad | `MagicToolbox-iOS/<version>` |
| Magic Toolbox Free Demo for iPhone and iPad | `MagicToolbox-iOS-Demo/<version>`. The demo only talks to its built-in mock servers, so this never reaches a real Jamf server |

Use it to find Magic Toolbox traffic in Jamf Pro access logs, proxy logs or a web application firewall.

## Load on Jamf Pro

Magic Toolbox follows Jamf's API scalability best practices:
- **One token per session.** The app gets a bearer token once and reuses it until shortly before it expires, instead of signing in for every request. When a step finishes, it asks Jamf Pro to invalidate the token.
- **Paged lists.** Lists are read in pages (usually 200 records, up to 1,000 for smart group lists), with the `section` parameter on inventory requests so only the parts of each record a tool needs are returned.
- **Few requests at once.** Tools that read many records run at most 4 to 6 requests in parallel.
- **Back-off on busy servers.** *Too Many Requests* (429) and *Service Unavailable* (503) responses are retried a few times with an increasing delay, honouring the server's `Retry-After` header.
- **Timeouts and limits.** Each request times out after 30 seconds. Paged reads stop at a safe upper limit, so a server that keeps returning pages can't make a tool loop.
- **Nothing in the background.** Requests are only made while an admin is using a tool.

## Working alongside Jamf Pro

Magic Toolbox only uses Jamf's published APIs. It doesn't change how Jamf Pro works: it reads configuration, and its write tools create, update or delete objects in the same way an admin would in the Jamf Pro console.
- Tools that change Jamf Pro are marked ✏️ or 🗑️ on the [Home](Home) page. Everything else is read-only.
- Write tools check the account's privileges first, and ask for confirmation before they change anything.
- [Clone](Clone), [Disable](Disable), [Wipe](Wipe) and [Unused](Unused) (when it deletes) make a backup first, and [Restore](Restore) can put objects back. Every change is written to a journal file as it happens.

## Endpoints by tool

`{id}` and similar are placeholders. Classic API paths start with `/JSSResource`, Jamf Pro API paths with `/api`.

### Sign-in (every tool that connects to Jamf Pro)

| Method | Endpoint |
|---|---|
| POST | `/api/oauth/token` (API client) or `/api/v1/auth/token` (user account) |
| POST | `/api/v1/auth/invalidate-token` (when a step finishes) |
| GET | `/JSSResource/accounts`, `/JSSResource/accounts/userid/{id}`, `/JSSResource/accounts/groupid/{id}` (user accounts: reading the account's own privileges) |
| GET | `/api/v1/api-integrations`, `/api/v1/api-integrations/{id}`, `/api/v1/api-roles` (API clients: reading the client's own privileges) |

### Jamf Pro Tools

| Tool | Method | Endpoints |
|---|---|---|
| **[Clone](Clone)** | GET | `/JSSResource/{type}` and `/JSSResource/{type}/id/{id}` on the source and destinations, for categories, buildings, departments, sites, networksegments, scripts, computerextensionattributes, mobiledeviceextensionattributes, computergroups, mobiledevicegroups, policies, osxconfigurationprofiles, mobiledeviceconfigurationprofiles, macapplications, mobiledeviceapplications and restrictedsoftware. `/JSSResource/packages` to check for missing packages. Matching `/api/v1/…` and group endpoints for the permission check |
| | POST, PUT | `/JSSResource/{type}/id/0` (create) and `/JSSResource/{type}/id/{id}` (update) on the destinations. `/api/v1/icon` (Self Service icons) |
| **[Compare](Compare)** | GET | `/api/preview/computers` (falls back to `/api/v4/computers-inventory`), `/api/v4/computers-inventory/{id}`, `/JSSResource/computers/id/{id}`, `/JSSResource/mobiledevices`, `/JSSResource/mobiledevices/id/{id}`, `/JSSResource/policies`, `/JSSResource/policies/id/{id}`, `/JSSResource/osxconfigurationprofiles`, `/JSSResource/mobiledeviceconfigurationprofiles`, `/JSSResource/mobiledeviceapplications`, `/JSSResource/computergroups`, `/JSSResource/mobiledevicegroups`, `/JSSResource/scripts`, `/JSSResource/computerextensionattributes`, `/JSSResource/packages` |
| **[Wipe](Wipe)** | GET, DELETE | `/JSSResource/{type}` and `/JSSResource/{type}/id/{id}` for advancedcomputersearches, advancedmobiledevicesearches, policies, osxconfigurationprofiles, mobiledeviceconfigurationprofiles, restrictedsoftware, computergroups, mobiledevicegroups, scripts, computerextensionattributes, mobiledeviceextensionattributes, macapplications, mobiledeviceapplications, packages, categories, departments, users. `/JSSResource/accounts/userid/{id}` |
| | GET, DELETE | `/api/v3/computer-prestages/{id}`, `/api/v3/mobile-device-prestages/{id}`, `/api/v1/buildings/{id}`, `/api/v1/api-integrations/{id}`, `/api/v1/api-roles/{id}`, `/api/v1/app-installers/deployments/{id}`. Lists from the same paths, plus `/api/v1/departments`, `/api/v1/app-installers` and `/api/v2/app-installers` |
| **[Restore](Restore)** | POST, PUT | `/JSSResource/{type}/id/0` (create) or `/JSSResource/{type}/id/{id}` (update) for the Classic types above. `/api/v3/computer-prestages`, `/api/v3/mobile-device-prestages`, `/api/v1/buildings`, `/api/v1/api-integrations`, `/api/v1/api-roles` |
| **[Disable](Disable)** | GET, PUT | `/JSSResource/policies/id/{id}`, `/JSSResource/accounts/userid/{id}`, `/JSSResource/macapplications/id/{id}`, `/JSSResource/mobiledeviceapplications/id/{id}`, `/JSSResource/osxconfigurationprofiles/id/{id}`, `/JSSResource/mobiledeviceconfigurationprofiles/id/{id}`, `/JSSResource/restrictedsoftware/id/{id}`, `/api/v1/app-installers/deployments/{id}` |
| **[Create](Create)** | GET | `/JSSResource/categories`, `/JSSResource/packages`, `/JSSResource/scripts`, `/JSSResource/computergroups`, `/JSSResource/mobiledevicegroups`, `/api/v1/api-roles`, `/api/v1/api-role-privileges` |
| | POST | `/JSSResource/{type}/id/0` for categories, policies, osxconfigurationprofiles, mobiledeviceconfigurationprofiles, restrictedsoftware, computergroups, mobiledevicegroups, scripts and packages. `/api/v1/api-roles`, `/api/v1/api-integrations`, `/api/v1/api-integrations/{id}/client-credentials` |
| **[Command](Command)** and **[Broadcast Command](Broadcast-Command)** | GET | `/JSSResource/computers/match/{term}`, `/JSSResource/mobiledevices/match/{term}`, `/JSSResource/computergroups`, `/JSSResource/computergroups/id/{id}`, `/JSSResource/mobiledevicegroups`, `/JSSResource/mobiledevicegroups/id/{id}`, `/api/v4/computers-inventory/{id}`, `/api/v2/mobile-devices/{id}` |
| | POST | `/JSSResource/computercommands/command/{command}`, `/JSSResource/mobiledevicecommands/command/{command}`, `/api/v2/mdm/commands`, `/api/v2/mdm/blank-push`, `/api/v1/mdm/renew-profile`, `/api/v1/managed-software-updates/plans`, `/api/v4/computers-inventory/{id}/remove-mdm-profile` |
| **[Device Logs](Device-Logs)** | GET | `/JSSResource/computers/match/{term}`, `/JSSResource/mobiledevices/match/{term}`, `/JSSResource/computerhistory/id/{id}`, `/JSSResource/computerhistory/name/{name}`, `/JSSResource/mobiledevicehistory/name/{name}` |
| **[LAPS](LAPS)** | GET | `/api/v4/computers-inventory` (find the Mac), `/api/v2/local-admin-password/{clientManagementId}/accounts`, `/api/v2/local-admin-password/{clientManagementId}/account/{username}/password` |
| | PUT | `/api/v2/local-admin-password/{clientManagementId}/set-password` (rotate) |
| **[MDM Command Queue](MDM-Command-Queue)** | GET | `/JSSResource/computers/match/{term}`, `/JSSResource/mobiledevices/match/{term}`, `/JSSResource/computerhistory/id/{id}/subset/Commands`, `/JSSResource/mobiledevicehistory/id/{id}/subset/Commands` |
| **[Redeploy](Redeploy)** | GET, POST | GET `/JSSResource/computers/match/{term}`. POST `/api/v1/jamf-management-framework/redeploy/{id}` |
| **[Webhook Manager](Webhook-Manager)** | GET, PUT, DELETE | `/api/v1/webhooks`, `/api/v1/webhooks/{id}`. On servers without it, `/JSSResource/webhooks` and `/JSSResource/webhooks/id/{id}` |
| **[Create](Create)**: Jamf Platform API | POST | `/auth/token` (client credentials; every request also sends `X-Environment-Id`) |
| | GET | `/device-groups/v1/device-groups`, `/compliance-benchmarks/v1/baselines`, `/compliance-benchmarks/v1/rules?baseline-id={id}` |
| | POST | `/blueprints/v1/blueprints`, `/blueprints/v1/blueprints/{id}/deploy`, `/compliance-benchmarks/v1/benchmarks` |

### Audit & Health Check (all GET)

| Tool | Endpoints |
|---|---|
| **[Profile Conflicts](Profile-Conflicts)** | `/JSSResource/osxconfigurationprofiles`, `/JSSResource/osxconfigurationprofiles/id/{id}`, `/JSSResource/mobiledeviceconfigurationprofiles`, `/JSSResource/mobiledeviceconfigurationprofiles/id/{id}` |
| **[Smart Group Audit](Smart-Group-Audit)** | `/api/v2/computer-groups/smart-groups`, `/api/v2/computer-groups/smart-groups/{id}`, `/api/v1/mobile-device-groups/smart-groups`, `/api/v1/mobile-device-groups/smart-groups/{id}` |
| **[Account Audit](Account-Audit)** | `/JSSResource/accounts`, `/JSSResource/accounts/userid/{id}`, `/JSSResource/accounts/groupid/{id}`, `/api/v1/api-integrations`, `/api/v1/api-roles` |
| **[Cert & Token Expiry](Cert-and-Token-Expiry)** | `/api/v1/notifications`, `/api/v1/pki/certificate-authority/active`, `/api/v1/device-enrollments`, `/api/v1/volume-purchasing-locations` (falls back to `/JSSResource/vppaccounts`). Device Certificates tab: `/api/v1/computers-inventory?section=GENERAL&section=CERTIFICATES` |
| **[Unused](Unused)** | `/JSSResource/{type}` and `/JSSResource/{type}/id/{id}` for packages, scripts, policies, patchpolicies, patchsoftwaretitles, osxconfigurationprofiles, mobiledeviceconfigurationprofiles, computergroups, mobiledevicegroups, advancedcomputersearches, advancedmobiledevicesearches, macapplications, mobiledeviceapplications, dockitems, ebooks, printers, restrictedsoftware, computerextensionattributes, buildings, departments, categories, networksegments. `/api/v1/packages`, `/api/v1/scripts`, `/api/v3/computer-prestages` (or v2), `/api/v2/mobile-device-prestages`. Deleting uses DELETE `/JSSResource/{type}/id/{id}` |
| **[Script Auditor](Script-Auditor)** | `/JSSResource/scripts`, `/JSSResource/policies`, `/JSSResource/policies/id/{id}` |
| **[Fleet Health](Fleet-Health)** | `/api/v4/computers-inventory?section=…`, `/JSSResource/osxconfigurationprofiles`, `/JSSResource/osxconfigurationprofiles/id/{id}` |
| **[Extension Attributes](Extension-Attributes)** | `/JSSResource/computerextensionattributes`, `/JSSResource/computerextensionattributes/id/{id}`, `/JSSResource/computergroups`, `/JSSResource/computergroups/id/{id}` |
| **[Self Service Audit](Self-Service-Audit)** | `/JSSResource/policies`, `/JSSResource/policies/id/{id}` |
| **[Stale Devices](Stale-Devices)** | `/api/v4/computers-inventory?section=GENERAL&section=HARDWARE&section=OPERATING_SYSTEM&section=USER_AND_LOCATION` |
| **[Profile Drift](Profile-Drift)** | `/JSSResource/osxconfigurationprofiles`, `/JSSResource/osxconfigurationprofiles/id/{id}`, `/api/v1/computers-inventory?section=CONFIGURATION_PROFILES` |
| **[Policy Audit](Policy-Audit)** | `/JSSResource/computers/match/{term}`, `/JSSResource/computers/id/{id}`, `/JSSResource/computerhistory/id/{id}`, `/JSSResource/policies`, `/JSSResource/policies/id/{id}`, `/api/v1/computers-inventory?section=GENERAL`. **Remove from scope** uses PUT `/JSSResource/policies/id/{id}` |
| **[Patch Compliance](Patch-Compliance)** | `/JSSResource/patchsoftwaretitles`, `/JSSResource/patchreports/patchsoftwaretitleid/{id}` |
| **[Conditional Access](Conditional-Access)** | `/api/v1/computers-inventory?section=GENERAL&section=HARDWARE&section=OPERATING_SYSTEM&section=DISK_ENCRYPTION&section=SECURITY&section=USER_AND_LOCATION` |
| **[Category Audit](Category-Audit)** | `/JSSResource/categories`, `/JSSResource/sites`, `/JSSResource/scripts`, `/JSSResource/packages`, `/JSSResource/policies`, `/JSSResource/policies/id/{id}`, `/JSSResource/osxconfigurationprofiles`, `/JSSResource/mobiledeviceconfigurationprofiles`, `/api/v1/computers-inventory?section=GENERAL` |
| **[Pre-stage Audit](Pre-stage-Audit)** | `/api/v3/computer-prestages` (falls back to v2, then v1), `/api/v2/computer-prestages/{id}/scope`, `/api/v2/mobile-device-prestages`, `/api/v2/mobile-device-prestages/{id}/scope`, `/api/v2/jamf-pro-information` |
| **[Enrolment Funnel](Enrolment-Funnel)** | `/api/v1/device-enrollments`, `/api/v1/device-enrollments/{id}/devices`, `/api/v1/computers-inventory?section=GENERAL&section=HARDWARE`, `/api/v1/mobile-devices` (falls back to `/JSSResource/mobiledevices`) |
| **[Network Check](Network-Check)** | No Jamf API calls. Tests TCP and UDP connections to the endpoints you choose |

### Profile Builders and Content & Packages

| Tool | Method | Endpoints |
|---|---|---|
| **Profile builders**: [PPPC Analyser](PPPC-Analyser), [System Extensions](System-Extensions), [Web Content Filter](Web-Content-Filter), [Notifications](Notifications), [Login Item Profiles](Login-Item-Profiles) | GET, POST, PUT | Only when you click **Upload**: GET `/JSSResource/osxconfigurationprofiles` and `/JSSResource/osxconfigurationprofiles/id/{id}` (find an existing profile with the same name), then POST `/JSSResource/osxconfigurationprofiles/id/0` or PUT `/JSSResource/osxconfigurationprofiles/id/{id}`. Notifications and Login Item Profiles also GET `/JSSResource/categories` and `/JSSResource/computergroups` |
| **[Downloader](Downloader)** | GET | `/JSSResource/{type}` and `/JSSResource/{type}/id/{id}` for scripts, computerextensionattributes, mobiledeviceextensionattributes, osxconfigurationprofiles, mobiledeviceconfigurationprofiles and packages. `/api/v1/cloud-distribution-point/files` (Jamf Cloud package download links), `/api/v1/packages/{id}/download` (on-premises) |
| **[Icons](Icons)** | GET, POST, PUT | GET `/JSSResource/policies`, `/JSSResource/policies/id/{id}`, `/api/v1/self-service/branding/{platform}`, `/api/v1/branding-images/download/{id}`, `/api/v2/enrollment-customizations`. POST `/api/v1/icon`. PUT `/JSSResource/policies/id/{id}` (**Attach to a Policy…**) |
| **[App Icon Fetcher](App-Icon-Fetcher)** | POST | `/api/v1/icon`, only when you click **Upload to Jamf** |
| [Inspector](Inspector), [Profile Signer](Profile-Signer), [Profile Unsigner](Profile-Unsigner), [Profile Inspector](Profile-Inspector), [Self Service Descriptions](Self-Service-Descriptions) | | No Jamf API calls |

## Related
- [Jamf API Permissions](Jamf-API-Permissions): the privileges for each tool
- [Privacy and Security](Privacy-and-Security): every network connection the app makes
- [Security FAQ](Security-FAQ): TLS, storage, tokens and write access
