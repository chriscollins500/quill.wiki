# Scenarios and artwork

A greeting offers another way to begin. A scenario can have its own setting, opening, examples, instructions, images and saved conversation. Use **Tools → Scenarios & images** when those details need to travel together.

## Try the two-scene sample

Download the [Lyra Vale example](https://github.com/chriscollins500/quill/raw/main/examples/Lyra%20Vale%20-%20SillyTavern.byaf). Open it in Quill, then choose **Scenarios & images**. The sample has two scenarios and no saved conversation history.

1. Select **The second needle**. In **Story**, change the narrative or write a new opening. **Make first** sets the preferred scenario.
2. In **Images**, choose a cover and set a background for this scene. Select the other scene to confirm which artwork belongs to each.
3. In **Settings**, review the generation values. SillyTavern's model and preset choices can affect which values take effect.
4. Choose **Apply changes**. This creates one undoable edit. **Cancel** leaves the open draft alone.
5. Save a **BYAF archive** or **CHARX package** as your working copy. Reopen that copy to check both titles and their backgrounds.

If you have an existing SillyTavern character, use [Live editing](https://github.com/chriscollins500/quill/wiki/Live-editing) to open the original profile. The character's default scenario and the override for an existing chat are separate. Change the override in the actual conversation you want to affect.

## Bring the story into SillyTavern

- **From a file**, choose **SillyTavern BYAF** in the export menu. Import the result as a new character in SillyTavern. Use the character's chat list to switch scenarios. Keep the working copy too.
- **From the standalone editor**, choose **Save to SillyTavern**. Check the proposed new files and backup destination. A direct save of an authored archive includes the conversations in that draft, even if you previously excluded them from a separate download.

For a linked native chat, use **History** to inspect the conversation and alternate replies. Selecting an alternate reply previews it. Choose **Make active**, then **Apply changes** to keep that selection in the draft. Publishing back to the profile still needs **Back up and save**.

## Protect conversation history

The full export menu lets you clear **Include saved chats and swipes**. For a native chat imported from a profile, that removes its first assistant turn as well as the rest of that chat. Card greetings remain. An ordinary authored Backyard scenario keeps its opening.

PNG and JSON cannot carry the full collection. Quill blocks those exports for a Backyard archive. A PNG exported later by SillyTavern can also leave separate chats and artwork behind. To bring text edits back, open your working copy, choose **Tools → Compare cards**, and select only the intended changes from the newer PNG.

[Backyard format details](https://github.com/chriscollins500/quill/blob/main/docs/byaf.md) · [Follow an open profile →](https://github.com/chriscollins500/quill/wiki/Live-editing)
