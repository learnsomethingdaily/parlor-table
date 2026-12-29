# Parlor Table MCP server

Classic table games (cards, board, dice) with rules, played free in the browser, and daily puzzles.

Parlor Table (https://parlortable.com) is free to use. This is its public, read only [Model Context Protocol](https://modelcontextprotocol.io) server. No account, no API key and no sign-in.

**Server URL:** `https://parlortable.com/mcp` (Streamable HTTP)

## Tools

- `find_game`: Find a classic card, dice, domino or board game and how to play it
- `open_score_sheet`: Keep score for a game at a real table, in the chat (Spades with bids, nil and bags)
- `count_cribbage_hand`: Count a cribbage hand or crib card by card

Every answer is a short summary with a link to the full page on Parlor Table.

## Add it to your AI assistant

- **Claude** (claude.ai, Desktop): Settings, Connectors, Add custom connector, paste `https://parlortable.com/mcp`.
- **Claude Code:** `claude mcp add --transport http parlor-table https://parlortable.com/mcp`
- **ChatGPT:** Settings, Apps and Connectors, Advanced, Developer mode, then Create, paste `https://parlortable.com/mcp` (no authentication).
- **Gemini CLI:** `gemini extensions install https://github.com/learnsomethingdaily/parlor-table`
- **Cursor:** add to `~/.cursor/mcp.json`:
  ```json
  { "mcpServers": { "parlor-table": { "url": "https://parlortable.com/mcp" } } }
  ```
- **VS Code (GitHub Copilot):** add to `.vscode/mcp.json`:
  ```json
  { "servers": { "parlor-table": { "type": "http", "url": "https://parlortable.com/mcp" } } }
  ```
- **Any other MCP client:** use `https://parlortable.com/mcp` as a Streamable HTTP server.

Also listed in the official MCP Registry as `com.parlortable/parlor-table`.

## Privacy

The server is read only and keeps no conversation data. See https://parlortable.com/privacy.

## Support

https://parlortable.com/contact
