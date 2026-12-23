# Merkle Proofs and Proof of Reserves MCP server

[![npm version](https://img.shields.io/npm/v/merkle-proof-of-reserves-mcp.svg)](https://www.npmjs.com/package/merkle-proof-of-reserves-mcp)
[![CI](https://github.com/marginsystems/merkle-proof-of-reserves-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/marginsystems/merkle-proof-of-reserves-mcp/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A language model cannot work out a keccak256 or SHA-256 hash by itself. This MCP server does it exactly.

It builds Merkle trees for allowlists and airdrops, says why a proof fails, proves that a Bitcoin transaction is in a block, and tells what an exchange's proof of reserves shows and what it leaves out.

Made by [The Merkle](https://themerkle.com). No account, no API key.

| | |
| --- | --- |
| Remote MCP server | `https://themerkle.com/mcp` |
| The same tool as a web page | [themerkle.com/tools/merkle-proof-of-reserves](https://themerkle.com/tools/merkle-proof-of-reserves) |
| REST API | [themerkle.com/v1](https://themerkle.com/v1), [OpenAPI](https://themerkle.com/v1/openapi.json) |
| Local stdio bridge | `npx -y merkle-proof-of-reserves-mcp` |
| MCP Registry name | `io.github.marginsystems/merkle-proof-of-reserves` |

If it helps you, a star on this repo helps other people find it.

## Ask your agent

> MerkleProof.verify returns false in my contract. Here are the root, the leaf and the proof. Find out why.

> Build a Merkle tree from this airdrop list and give me the root and the proof for each address.

> What does Kraken's proof of reserves show, and what does it leave out?

## Tools

| Tool | What it does |
| --- | --- |
| `build_merkle_tree` | Builds a Merkle tree from a list and returns the root and the proofs. |
| `verify_merkle_proof` | Checks a proof and shows the hash at every step. When it fails, it tries the usual mistakes and names the one that fits. |
| `verify_bitcoin_inclusion` | Proves that a Bitcoin transaction is in a block, with the path from one block explorer and the block header from another. |
| `exchange_proof_of_reserves` | What 10 exchanges publish: whether customer balances are in it, the kind of tree, the newest snapshot and who checked it. |
| `verify_exchange_proof` | Recomputes a customer's own proof file from Binance, Bitget, Bybit or Gate, or a Kraken leaf, with the exchange's published rules. |

Every tool is read-only. The limit is 60 calls a minute per network address.

## What an answer looks like

Given a proof that OpenZeppelin's `MerkleProof` rejects, `verify_merkle_proof` answers:

> The proof does not fit the openzeppelin rules, but it does lead to this root in another way. The leaf is hashed once, keccak256(abi.encode(values)), where OpenZeppelin's StandardMerkleTree hashes it twice.

The full answer also holds the data behind it, the sources and the time it is from.

## Connect

### Claude Code

```bash
claude mcp add --transport http merkle-proof-of-reserves https://themerkle.com/mcp
```

### Claude and ChatGPT

Add a custom connector with this address and no sign-in:

```text
https://themerkle.com/mcp
```

### Cursor and other `mcpServers` clients

```json
{
  "mcpServers": {
    "merkle-proof-of-reserves": {
      "url": "https://themerkle.com/mcp"
    }
  }
}
```

### VS Code

In `.vscode/mcp.json`:

```json
{
  "servers": {
    "merkle-proof-of-reserves": {
      "type": "http",
      "url": "https://themerkle.com/mcp"
    }
  }
}
```

### Gemini CLI

```bash
gemini extensions install https://github.com/marginsystems/merkle-proof-of-reserves-mcp
```

### Clients that only run local servers

The bridge in this repo passes messages between a local client and the hosted server. It needs Node.js 20 or newer and has no dependencies.

```bash
claude mcp add merkle-proof-of-reserves -- npx -y merkle-proof-of-reserves-mcp
```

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

`MERKLE_PROOF_OF_RESERVES_MCP_URL` or `--url` points it at another address.

## Use it without MCP

Every tool also answers over plain HTTP:

```bash
curl "https://themerkle.com/v1/exchange_proof_of_reserves?exchange=kraken"
```

An answer has a `summary` in plain words, the `data` behind it, the `sources` and the time it is from (`asOf`).

## Where the answers come from

Bitcoin data comes from [mempool.space](https://mempool.space) and [Blockstream](https://blockstream.info). The facts about exchanges come from their own pages and published verifiers. Each one has a link and the day it was read, and stays empty when it could not be read.

## Good to know

- It gives no opinion on whether an exchange is safe.
- Lists, proofs and proof files you send are not stored or logged.
- Your own exchange proof file shows a balance. The page checks it in your browser without sending it anywhere, so use that for a real file.

## Develop

```bash
npm test
node bin/merkle-proof-of-reserves-mcp.mjs --help
```

## License

MIT
