# Verschoon plugin for Cursor

## What is Verschoon?

Verschoon is a platform that helps manage diaper use, collection and recycling. The Verschoon apps for phone, watch and Windows use it. Through Verschoon you work with groups, locations, pails, people, diaper changes, notifications and more. Access is checked for every record: you only see and change the data you have been given access to.

This plugin connects Cursor to the [Verschoon](https://verschoon.nl) platform through the official Verschoon MCP server at `https://mcp.verschoon.nl/mcp`.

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

## Skills

- **Verschoon - Link and Migrate Account** (skills/account-link-and-migrate, Dutch version in SKILL.nl.md): guided, admin-only workflow to create or migrate a Verschoon user account and link it to a person, groups and locations. Read-only until you confirm the proposal.
