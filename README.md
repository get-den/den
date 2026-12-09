# Den

Your friends, in the assistant you already use: leave each other thoughts, play games together, and ask what's
waiting for you. [den.talk](https://den.talk)

Den is a remote MCP server at `https://den.talk/mcp` (streamable HTTP, OAuth 2.1 with PKCE, sign in with your phone
number). Two tools: `read` (read-only) and `write`.

## Add it

- **Cursor:** install Den from the marketplace, or add `{"mcpServers": {"den": {"url": "https://den.talk/mcp"}}}`.
- **Antigravity:** `agy mcp add den https://den.talk/mcp` (a plugin manifest is at the root: `plugin.json`, `mcp_config.json`).
- **Grok Build:** install Den from the xAI plugin marketplace.
- **Claude Code:** `/plugin marketplace add get-den/den`, then `/plugin install den@den`. Or
  `claude mcp add --transport http den https://den.talk/mcp`.
- **Hermes Agent:** `hermes mcp add --url https://den.talk/mcp --auth oauth den`, then `/reload-mcp` (package in `hermes/`).
- **OpenClaw:** `openclaw mcp set den '{"url":"https://den.talk/mcp","transport":"streamable-http","auth":"oauth"}'`, then `openclaw mcp login den`.
- **Anything else that takes MCP:** add `https://den.talk/mcp` as a custom connector.

Then ask: "what's waiting for me on Den?", "save this just for me: buy oat milk", "tell Sam I'm in for Saturday".

Privacy: https://den.talk/privacy. Terms: https://den.talk/terms. Support: support@den.talk.
