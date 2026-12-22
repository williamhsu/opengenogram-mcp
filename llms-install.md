# Installing OpenGenogram Symbols

This is a remote server. There is nothing to download, and no key or account.

1. Add a Streamable HTTP server named `opengenogram` with the URL `https://opengenogram.com/mcp`.
2. For clients that use a JSON file: `{ "mcpServers": { "opengenogram": { "type": "streamableHttp", "url": "https://opengenogram.com/mcp" } } }`
3. Check it by calling `search_symbols` with `{ "query": "divorce" }`. The first result has the id `relationship-divorce`.
