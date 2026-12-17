# Writing and testing

Use three different checks for three different questions. **Preview** shows the writing. **Check card** looks for issues in the draft. **Prompt inspector** estimates which fields the selected configuration can use.

## Give the character a recognizable answer

In **Dialogue → Compose examples**, write what the visitor says and how the character answers. **Add message** continues the exchange. **Add scene** starts another independent example. To try a script, choose **Paste script** and use the speaker names Visitor and Tala.

```text
Visitor: Are you closing?
Tala: Nine sharp. You have twenty seconds to tell me why your bag is ticking.
<START>
Visitor: Does the watch still work?
Tala: *She takes a step back.* It knows the time. That's the problem.
```

Check **Preview card text**. Choose **Use examples**. Quill formats the speaker labels and scene separators. **Append scenes** preserves an existing script that you want to leave intact. Examples teach a pattern of replies. The **First message** controls the opening.

## Try another way in

Give Tala an alternate greeting in **Dialogue**. Change the premise instead of repeating the first sentence. What if the reader is already locked inside the museum? Use **Preview** to check both openings. An existing conversation has its own first turn. Start a new chat when testing a revised greeting.

## Proofread without losing the voice

Press **F7** or choose **Proofread**. Choose one field or **All writing** and set your English dialect. Use **Ignore** for a deliberate fragment. **Add word** helps with invented names. Accepted edits can be undone.

Quill checks English locally with Harper. It protects macros, links and code while checking the surrounding prose. Lore activation keys, regex scripts and image prompts are outside the review. If you see **Partial review**, try a smaller field. [Proofreading details](https://github.com/chriscollins500/quill/blob/main/docs/proofreading.md)

## Check whether instructions can reach a model

Open **Tools → Prompt inspector**. Choose a built-in example or **Load preset** with an exported Chat Completion preset or Context Template. Match the host's settings for character preferences, examples and system prompts. The trial does not rewrite the preset.

| Result | What to do |
| --- | --- |
| Eligible | The field has a route into a normal one-to-one prompt. Check budget, history and lore conditions if the host still omits it. |
| Blocked | Read the explanation. For Text Completion, try adding the missing placeholder to the temporary Story String. |
| Check | Inspect the actual prompt in SillyTavern. A helper, condition or custom placement may change the outcome. |
| Empty | Add text if the field matters for this character. |

To isolate a problem, add a unique phrase to a copy, such as "the blue minute hand." Reopen the export and look for the phrase. Then inspect a fresh SillyTavern prompt. If the phrase reaches the prompt, the model has the opportunity to use it. The reply can still vary.

## Shortcuts

| Action | Keys |
| --- | --- |
| Find a field or tool | Ctrl+K |
| Import a card | Ctrl+O |
| Export | Ctrl+S |
| Undo or redo | Ctrl+Z or Ctrl+Y |
| Find and replace | Ctrl+Shift+F |
| Apply an expanded text edit | Ctrl+Enter |

[Compare format choices →](https://github.com/chriscollins500/quill/wiki/Formats-and-upgrades)
