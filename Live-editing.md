# Live editing

Use [Quill.html](https://github.com/chriscollins500/quill/releases/latest/download/Quill.html) on the same computer as your SillyTavern profile. Open it in desktop Chrome or Edge. Keep the online studio for editing copies.

| Direction | What starts it | What happens |
| --- | --- | --- |
| SillyTavern → Quill | Open the character from a profile folder. | Quill follows saved changes to the active linked draft. No extension is required. |
| Quill → SillyTavern files | Choose **Save to SillyTavern**, review the files and confirm the backup. | Quill writes the reviewed changes after verifying an encrypted backup. |
| Quill → already-open SillyTavern tab | Add the optional Quill Live extension once. | The tab can pick up confirmed direct saves without a manual refresh. |

## Follow a character

1. Choose **SillyTavern → Choose profile folder**. Select the folder containing `characters` and `chats`. This is usually `SillyTavern/data/default-user` or the folder for your named account.
2. Select **Open** beside a character. Leave **Open card only** unchecked if you want solo chats, their scenarios and supported artwork. Confirm the filename and **Following SillyTavern** status.
3. Try a small example on a test character. Edit **Personality** in Quill. Change **Description** in SillyTavern and let the host finish saving. The open draft can now contain both changes. The personality still belongs to your local draft until you publish it.
4. Choose **Pause** to stop following. After a pause or a browser reload, choose **Reconnect** and select the original profile.

The open library list follows additions and removals without switching your character. A downloaded PNG or a folder opened through a basic file upload is a snapshot. Group histories are preserved through [profile backups](https://github.com/chriscollins500/quill/wiki/Backups-and-recovery). They stay outside the solo scenario editor.

## Resolve a conflict

If both apps change the same description, **Review changes** shows what each version says.

| Choice | Result in Quill |
| --- | --- |
| **Keep mine** | Retain the local value for that field. |
| **Use SillyTavern** | Take the value saved in the profile for that field. |
| **Apply choices** | Combine your decisions with any independent edits. Preserve the previous draft as a checkpoint. |
| **Keep both copies** | Open the newest profile version and place your earlier draft in **My cards** as a separate checkpoint. |

Close the review if you need time. If another change arrives before you confirm, compare again. When an image or conversation cannot be matched safely, keep both copies and inspect the differences. After a merge, undo returns to the latest native version so new chat turns stay in place.

## Save back

Let any active reply finish. Avoid editing the same files in other tabs during a save. Choose **Save to SillyTavern**. Confirm the profile, filename and file list. Select **Backup folder** outside the profile and supply a backup passphrase. Choose **Back up and save**. Wait for **Saved to SillyTavern** and keep the backup.

A card created in Quill or imported from an ordinary file gets a new filename. To update an existing character with its original chat links, open it from the profile first.

## Add the optional companion

1. Get [quill-live.zip](https://github.com/chriscollins500/quill/releases/latest/download/quill-live.zip) or choose **SillyTavern → Quill Live → Get Quill Live** in the downloaded editor.
2. Extract into the chosen profile's `extensions` folder. Check for `extensions/Quill-Live/manifest.json` beside `index.js` and `changes.json`. Avoid an extra nested folder. For an update, finish pending changes and keep the existing `changes.json`.
3. Finish unsaved edits, then reload each SillyTavern tab once. Confirm **Quill Live** in **Extensions → Manage extensions**. A server restart is unnecessary.

The companion responds to direct saves through Quill. Background tabs can take longer. A running generation, modal, native save or active edit can delay delivery. If the extension is unavailable, finish pending edits and refresh SillyTavern manually.

[Detailed profile guide](https://github.com/chriscollins500/quill/blob/main/docs/tavern.md) · [Recover a previous version →](https://github.com/chriscollins500/quill/wiki/Backups-and-recovery)
