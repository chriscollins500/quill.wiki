# Formats and upgrades

If you have a single portrait and a character, start with **PNG**. For several pictures or scenarios, keep a **CHARX** or **BYAF** working copy. A library backup has a different job.

| You need | Choose | What to know |
| --- | --- | --- |
| A portrait card for SillyTavern | PNG | Carries V3 and V2 card text inside the image. An image editor or messaging service may strip these records. |
| A working package with attached files | CHARX | Carries V3 data and bundled files. Quill can reopen its embedded Backyard scenario records. Other readers may use only V3. |
| Backyard editing | BYAF archive | Keeps native scenarios, images and settings. Check whether saved conversations should travel too. |
| Separate scenario chats in SillyTavern | SillyTavern BYAF | Import as a **new** character. Replacing an existing one can skip scenario chats and backgrounds. |
| Card data for a script | JSON V3 | References can survive, but the file has no separate image or attachment bytes. |
| A client that requires an older card | JSON V2 | Read the list of omissions before exporting. Keep your V3 copy. |
| Recovery of native profile files | Quill backup, `.qst` | An encrypted file for the [recovery workflow](https://github.com/chriscollins500/quill/wiki/Backups-and-recovery). Never use it as a shareable character. |

## Upgrade an older card

1. Keep the original. Choose **Tools → Upgrade cards**. Drop in a PNG, JSON, CHARX, BYAF or supported legacy YAML file. You can review up to 32 files together, within 128 MiB total input.
2. Review the change list and warnings. A legacy `char_persona` can supply the description. If the current `data` field already contains an intentional empty string, Quill respects it.
3. Download a separate V3 copy, or choose **Edit as new draft** to inspect it. Download any other pending results before leaving batch review.
4. Open the saved copy and compare its first message, alternate greetings, scenario, example dialogue and artwork with your original. **Tools → Compare cards** can help.

PNG, JSON and CHARX upgrades keep their format. YAML becomes JSON. For a YAML card with new artwork, edit the upgraded draft, add a portrait and export a PNG. BYAF batch upgrades produce CHARX copies so the native scenario files can stay together.

## Before sharing

A portrait can contain a complete character, including hidden lore and prompts. An archive may include private chat branches and every alternate reply. Batch results keep histories, and the batch ZIP includes a report with original filenames.

For a shareable archive, open a single file in the full editor. Clear **Include saved chats and swipes** in the export menu. Inspect the resulting copy, including its other attachments. The option omits conversations in that export, while authored text, filenames, images and metadata can still identify a person.

[Upgrade reference](https://github.com/chriscollins500/quill/blob/main/docs/upgrade.md) · [Handling multiple scenarios →](https://github.com/chriscollins500/quill/wiki/Scenarios-and-artwork)
