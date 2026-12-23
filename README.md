# OpenGenogram Symbols (MCP server)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-williamhsu-opengenogram-mcp-75a707ef/badge.svg)](https://www.tensorblock.co/mcp/servers/github-williamhsu-opengenogram-mcp-75a707ef)

Look up genogram symbols from Claude, ChatGPT, Cursor or any other MCP client. A genogram is a family map that also shows health and relationships, used in therapy, social work, nursing and medicine.

- Address: `https://opengenogram.com/mcp` (Streamable HTTP)
- Free, read-only, no account and no key
- 177 symbols from [Open Genogram Notation](https://opengenogram.com/notation/), made in collaboration with [GenogramAI](https://genogramai.com/notation)

## Tools

| Tool | What it does |
|---|---|
| `search_symbols` | Finds symbols by name, meaning or looks, such as "divorce", "zigzag" or "adopted child" |
| `explain_symbol` | One symbol in full: how to draw it, when to use it, a common mistake, similar symbols and an SVG file |
| `drawing_rules` | Eight rules for a clear chart |
| `printable_sheets` | Seven free one-page PDFs, including a cheat sheet and a blank template |
| `cite_notation` | Citations in APA, MLA, Chicago, AMA and BibTeX |

## Connect

Claude Code:

```
claude mcp add --transport http opengenogram https://opengenogram.com/mcp
```

Claude or ChatGPT: add a custom connector with the address above.

Cursor and other clients that read JSON:

```json
{ "mcpServers": { "opengenogram": { "url": "https://opengenogram.com/mcp" } } }
```

## Try

- "Which genogram line looks like a zigzag?"
- "How do I show an adopted child on a genogram?"
- "Find me a blank genogram template to print."

## Privacy

The server only explains symbols. It cannot open, draw or save a genogram. Leave names and health details of clients and relatives out of what you ask.

## Related

GenogramAI runs [a separate server](https://genogramai.com/mcp) that can also check and draw a genogram from Genogram JSON.

## License

This repository is MIT. The symbols, their meanings and the drawing rules are CC BY 4.0: [license and credit line](https://opengenogram.com/notation/license/).
