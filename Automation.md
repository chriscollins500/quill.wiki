# Automation

Quill has an authenticated HTTP service for local programs and an MCP server for trusted clients. Get the [source for a release](https://github.com/chriscollins500/quill/releases/latest) and use Node.js 26 from the project directory. The standalone HTML is sufficient for writing cards in a browser.

## Pick an interface

| | HTTP | MCP |
| --- | --- | --- |
| Start | Run `node server.mjs`. | Configure your client to launch `node` with the absolute path to `mcp.mjs` as one argument. |
| Connection | IPv4 loopback, by default `http://127.0.0.1:4198` | Standard input and output |
| Authorization | Bearer token from the local process | Trust the client that launches and controls the process |
| Discover | Authenticated `GET /api/v1/tools` or `GET /api/v1/openapi.json` | List tools in your MCP client |

Neither interface opens your editor drafts or SillyTavern profile. Pass an object or place an approved file in `exchange/`. A connected client can access supported files in this folder by name. Keep private materials elsewhere. Never paste a real token into chat or a public report.

## Create a test card

Call MCP tool `card_export` or send an authenticated JSON request to `POST /api/v1/export`. Use a new output filename.

```json
{
  "data": {
    "name": "Tala Finch",
    "description": "Keeper of the Museum of Borrowed Things.",
    "first_mes": "Put that watch on the counter, {{user}}."
  },
  "format": "png",
  "output": "Tala.png"
}
```

The first successful export can create `exchange/`. Check the returned filename, size, SHA-256 and warnings. Open `Tala.png` in Quill and check the description and first message.

## Revise it without losing artwork

Call the same export operation with the original file and a patch. An existing output filename is rejected.

```json
{
  "input": "Tala.png",
  "patch": {
    "personality": "Answers uncomfortable questions with the exact time."
  },
  "format": "png",
  "output": "Tala-v2.png"
}
```

A patch applies to the fields inside `card.data`. Objects merge recursively, arrays replace the whole list, and `null` removes a field. Inspect before changing a list. Keep the source file as input when preserving its portrait or attachments.

## Inspect before exporting

| MCP | HTTP | Result |
| --- | --- | --- |
| `card_schema` | `GET /api/v1/schema` | Field schema and template |
| `card_create` | `POST /api/v1/create` | New card object |
| `card_inspect` | `POST /api/v1/inspect` | Normalized view, upgrade notes and file count |
| `card_validate` | `POST /api/v1/validate` | Diagnostics on the original input |
| `card_proofread` | `POST /api/v1/proofread` | English writing suggestions |
| `card_edit` | `POST /api/v1/edit` | Revised in-memory card |
| `card_export` | `POST /api/v1/export` | File or download |

[Full automation guide with request examples and limits](https://github.com/chriscollins500/quill/blob/main/docs/automation.md)
