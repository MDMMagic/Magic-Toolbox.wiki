# Uploading Generated Profiles

The five profile builders ([PPPC Analyser](PPPC-Analyser), [System Extensions](System-Extensions), [Web Content Filter](Web-Content-Filter), [Notifications](Notifications) and [Login Item Profiles](Login-Item-Profiles)) can each send their profile straight to Jamf Pro. The upload works the same way in all of them.

## How it works
1. Click **Upload to Jamf…** (or **Upload to Jamf Pro…**).
2. Pick a saved server or enter credentials, then click **Upload Profile**.
3. Magic Toolbox checks that the account has **Create macOS Configuration Profiles**, then creates a **macOS Configuration Profile** at **Computer** level.

The profile is created **with no scope, category or site**. Open it in Jamf Pro, then set its category and scope before it's deployed anywhere.

## If a profile with the same name already exists
If Jamf Pro reports a conflict, Magic Toolbox looks for an existing macOS profile with **the same name**. If it finds one, it **updates that profile in place** with the new payload: *"Updated existing profile — Profile ID: N"*.

If Jamf Pro refuses that update, a **new** profile with the same name is created instead, and the old one is left alone.

That means re-uploading is usually a quick way to update a profile you generated earlier. **But if you don't want to replace an existing profile, give the new one a different name**, either in the tool or with a [Profile Name Prefix](Preferences#profile-name-prefixes).

Some payload types can only exist in one profile per Jamf Pro server. If another profile already has that payload type, you'll see which profile it is, and you'll need to update or delete that one in Jamf Pro first.

## Messages
| Message | Meaning |
|---|---|
| *Uploaded successfully — Profile ID: N* | A new profile was created |
| *Updated existing profile — Profile ID: N* | An existing profile with the same name was updated |
| *Permission denied: …* | The account lacks **Create macOS Configuration Profiles** |
| *Upload failed: … (409)* | Jamf Pro rejected the profile. This usually means a required field is missing (see the tool's page) or a clash with an existing profile |

**Permissions:** Create, Read and Update macOS Configuration Profiles.
