# Backups and recovery

**If you think a chat disappeared, pause before making another write.** Leave the tab open. Preserve the original profile, any previous exports and the encrypted backup. Save your visible work to a separate file if possible.

## Choose the right copy

| What happened | Where to look |
| --- | --- |
| I rewrote a field and want the earlier version. | Try **Undo**. After an incoming merge, undo begins at the latest native version. Check **My cards** for a checkpoint. |
| My draft is missing after a browser change. | Return to the original browser profile and the same file location or local address. Check **My cards**. The online studio only keeps the current session. |
| I accepted a conflict decision or a chat disappeared during sync. | Open **My cards**. Look for **Before SillyTavern sync** or **Before SillyTavern removal**. Reopen a checkpoint as a new editable copy. |
| I saved an edit to the profile. | Find the encrypted `.qst` created by **Back up and save** in your chosen backup folder. |
| I need group histories, shared artwork, settings and all accounts' data. | A full profile backup covers one chosen account. Back up each account separately. Installation files and account administration are outside the profile. |

A checkpoint holds an editable draft in browser storage. Native backups preserve original files, including information the editor may never display.

## Make a backup

1. Close SillyTavern and other programs writing to the profile for a consistent full backup. Open the [downloaded Quill editor](https://github.com/chriscollins500/quill/releases/latest/download/Quill.html) in desktop Chrome or Edge.
2. Choose **SillyTavern → Choose profile folder**. Check the account. Choose **Back up full profile** for recovery, or check specific characters and choose **Back up selection**.
3. Review the files and any missing references. A shared group can bring in other members and their private histories. A full profile can include settings, credentials and local extension code.
4. Enter and confirm a unique passphrase. Keep it separately. Quill cannot reset it. Save to a new filename outside the profile.
5. Wait for **Backup verified**. If your browser offered **Download backup**, reopen the downloaded file with **Open backup** and run **Verify backup**.

## Test a restore

1. Keep SillyTavern closed. Use **SillyTavern → Open backup** and select the `.qst` file. Enter the passphrase and choose **Verify backup**. Read the inventory.
2. Choose **Restore to empty folder**. Pick a new empty folder outside your active profile. Leave the window open until **Restore complete**.
3. Choose **Open restored folder**. Check the expected character count, scenario titles, transcripts, selected replies and artwork. For a full recovery, confirm group files and settings as well.
4. Keep the original untouched while you compare. A selection only restores part of a profile. Use a separate test location to inspect it.

A stopped restore can leave plaintext files and a `quill-restore-incomplete.txt` marker. Keep that directory private and out of service. Retry in a different empty folder. Never open a backup as a character card, and only activate a trusted restored profile.

[Full restore and command-line instructions](https://github.com/chriscollins500/quill/blob/main/docs/tavern.md) · [Troubleshooting](https://github.com/chriscollins500/quill/wiki/Troubleshooting)
