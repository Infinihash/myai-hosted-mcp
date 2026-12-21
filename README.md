# MyAI MCP Server

MyAI is a hosted MCP server and OpenAI-compatible API that runs inference on a network of owner-run GPUs, operated by InfiniHash LLC. Pricing is flat per completed job in US dollars. Failed or timed-out jobs are never charged. MyAI has no token and nothing to trade; everything is priced, billed and credited in USD.

- MCP endpoint: `https://api.myaitoken.io/mcp` (Streamable HTTP)
- REST API base: `https://api.myaitoken.io/v1` (OpenAI Chat Completions compatible)
- Docs: https://myaitoken.io/build/mcp
- Machine-readable facts: https://myai.infinihash.com/llms.txt and `GET https://api.myaitoken.io/.well-known/myai.json`

## Install

Claude Code:

```bash
claude mcp add --user myai https://api.myaitoken.io/mcp
```

Any MCP client with remote server config:

```json
{
  "mcpServers": {
    "myai": {
      "url": "https://api.myaitoken.io/mcp",
      "headers": { "Authorization": "Bearer <redacted>" }
    }
  }
}
```

## Auth

Two options:

1. OAuth 2.0 authorization code with PKCE. Discovery at `https://api.myaitoken.io/.well-known/oauth-protected-resource` and `https://api.myaitoken.io/.well-known/oauth-authorization-server`.
2. A Bearer API key (`myai-sk-...`), the same key used for the REST API.

Get a key instantly, no email or card: `POST https://api.myaitoken.io/v1/keys/auto-issue` with `{"machine_id": "..."}`. New keys carry a $5.00 trial credit that does not expire. Founding cohort: the first 100 new keys get $25.00 in credit instead of $5.00. Live slots issued and remaining are reported by `GET https://api.myaitoken.io/v1/pricing`.

Run auto-issue once per machine and store the key: calling it again with the same `machine_id` rotates the key and revokes the previous secret.

## Tools (8)

| Tool | What it does |
| --- | --- |
| `quote_job` | USD price for one job before anything is billed, with estimated completion window and recent completion rate |
| `chat` | Non-streaming chat completion via `POST /v1/chat/completions` |
| `embed` | Embeddings via `POST /v1/embeddings` (768 dimensions, nomic-embed-text default) |
| `list_models` | The live model catalog from `GET /v1/models` |
| `gpu_online` | Online agents, GPUs and models in the supplier pool |
| `pool_status` | Compact summary of the supplier pool |
| `account_balance` | Your balance in USD, prepaid credit available and reserved, plus the top-up URL |
| `transcribe_audio` | Submit a public audio URL for transcription and get a batch id to poll |

## Pricing (flat per completed job, USD)

| Tier | Models | Price |
| --- | --- | --- |
| Small | up to 8B | $0.02 per job |
| Medium | over 8B to 32B | $0.08 per job |
| Large | over 32B | $0.25 per job |

Transcription: $0.10 per audio hour, $0.01 minimum, billed on completion only. Context up to 32,768 tokens per job. Live pricing: `GET https://api.myaitoken.io/v1/pricing`.

## Registry

This repo carries the `server.json` for the official MCP Registry entry `com.infinihash/myai`, mirroring the pattern used for `com.infinihash/oryah-mail`.

Operated by InfiniHash LLC. Support: https://support.infinihash.com
