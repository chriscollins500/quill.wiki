# Troubleshooting

First identify where the change happened. A value can survive the file round trip and still be absent from a conversation.

## One test that narrows it down

1. Use a disposable copy. Add a distinctive phrase to a field, such as “the blue minute hand.”
2. Export in a format that supports that field. Import the actual downloaded file into Quill. Check for the phrase.
3. If it survived, inspect the same character in SillyTavern. Start a fresh chat and check the assembled prompt. Compare that with the original chat.
4. If you need help, report which step first differed. Use invented text and skip private attachments.

## Editing and files

| Symptom | Try this |
| --- | --- |
| The SillyTavern menu is missing. | Open [Quill.html](https://github.com/chriscollins500/quill/releases/latest/download/Quill.html) in desktop Chrome or Edge. The online studio has no profile access. On a narrow screen, check **Tools → SillyTavern backups**. |
| A PNG opens as plain artwork. | Locate the original card download. Screenshots, resized pictures and some sharing services can remove embedded card text. |
| My older draft is missing. | Return to the same browser profile and original file location or local URL. Look under **My cards**. Check [recovery options](https://github.com/chriscollins500/quill/wiki/Backups-and-recovery) before clearing any browser data. |
| The editor says **Unsaved**. | Export a separate copy before leaving. Check available browser storage, then retry the local save. |
| I cannot export my scenario archive as PNG. | Preserve it as CHARX or BYAF. A single PNG cannot carry that collection of conversations and artwork. |
| The spell checker missed a piece of writing. | Look for **Partial review**. Select a single field. Protected syntax, activation keys and scripts are skipped. |

## Conversations and preferences

| Symptom | Try this |
| --- | --- |
| My revised opening did not change the current conversation. | Start a new chat to test a card greeting. To change a saved scene, inspect that scene in **Scenarios & images**. |
| My lore exists but never activates. | In SillyTavern choose **More → Import Card Lore** for an embedded book. Check the assigned book, activation keys and budget. |
| A prompt field seems ignored. | Try **Tools → Prompt inspector** with the appropriate preset type. Check the Story String for Text Completion or the prompt order for Chat Completion. |
| A group-only greeting is missing. | SillyTavern 1.19.1 can choose the first message or alternates instead. **Copy to alternates** also exposes that greeting in solo chats. |
| A quiet character still speaks. | Natural Order can select a mentioned character or fall back to another speaker. Use the group's mute control to exclude a member from automatic selection. |
| An image prompt or regex has no effect. | Check local overrides, script permissions and placement in the host. Only enable scripts you trust. |

## Live changes

| Symptom | Try this |
| --- | --- |
| Quill has not picked up my changes. | Confirm **Following SillyTavern**, the account and the filename. Finish editing any open dialog. Save the change in the host and return to the Quill tab. Use **Reconnect** after a reload. |
| The open chat has not picked up a Quill edit. | **Saved locally** applies to the browser draft. Confirm that **Back up and save** succeeded. Check [Quill Live setup](https://github.com/chriscollins500/quill/wiki/Live-editing) and let any active generation or native save finish. |
| The original changed during a save. | Close the review, let the incoming change arrive and compare again before publishing. |
| The original was renamed. | Keep the current draft. Open the new filename separately and use **Tools → Compare cards**. Avoid creating a replacement under the old name. |
| A backup cannot be verified. | Check the passphrase and original file. Preserve the original and any existing restore attempts. See [Backups and recovery](https://github.com/chriscollins500/quill/wiki/Backups-and-recovery). |

[Ask a question](https://github.com/chriscollins500/quill/discussions/categories/q-a) · [Report a reproducible bug](https://github.com/chriscollins500/quill/issues/new/choose) · [Report a security concern privately](https://github.com/chriscollins500/quill/security/advisories/new)
