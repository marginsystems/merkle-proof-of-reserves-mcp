# Installing the Merkle Proofs and Proof of Reserves MCP server

For AI coding agents (Cline, Claude Code, Cursor, Windsurf, Codex) that set this server up. It needs no account, API key or OAuth.

## Option 1: remote server (recommended)

- Server name: `merkle-proof-of-reserves`
- Transport: Streamable HTTP
- URL: `https://themerkle.com/mcp`

```json
{
  "mcpServers": {
    "merkle-proof-of-reserves": {
      "url": "https://themerkle.com/mcp"
    }
  }
}
```

## Option 2: local stdio bridge

Needs Node.js 20 or newer.

```json
{
  "mcpServers": {
    "merkle-proof-of-reserves": {
      "command": "npx",
      "args": ["-y", "merkle-proof-of-reserves-mcp"]
    }
  }
}
```

## Check that it works

Call `exchange_proof_of_reserves` with `{"exchange":"kraken"}`. The answer has to say what Kraken publishes, with links and dates.
