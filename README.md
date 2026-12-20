# Verschoon plugin for Cursor

Connects Cursor to [Verschoon](https://verschoon.nl) through the official Verschoon MCP server at `https://mcp.verschoon.nl/mcp`.

## Usage
1. Install the **Verschoon** plugin from the Cursor Marketplace.
2. When Cursor first connects, sign in with your Verschoon account (OAuth). No API key or token is needed.
3. Ask the agent to work with your Verschoon data; it will use the Verschoon tools.

## Configuration
`mcp.json` registers the remote server:

```json
{ "mcpServers": { "verschoon": { "url": "https://mcp.verschoon.nl/mcp" } } }
```

No secrets are stored in this repository.

## Support
https://verschoon.nl
