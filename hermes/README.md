# Den for Hermes

Den's hosted MCP server, `https://den.talk/mcp` (Streamable HTTP, OAuth 2.1 with dynamic client registration and PKCE). Configuration only: no local code.

Install from the catalog with `hermes plugins install den`, or add it by hand:

    hermes mcp add --url https://den.talk/mcp --auth oauth den

Sign in with your phone number when the browser opens, then `/reload-mcp`. Two tools: `read` (read-only) and `write`, which can send what you ask to people you name, so Hermes asks before it runs.

Privacy: https://den.talk/privacy. Support: support@den.talk.
