# Installing the MyAI MCP Server

MyAI is a remote (hosted) MCP server. There is nothing to build or run locally.

## Endpoint

`https://api.myaitoken.io/mcp` (Streamable HTTP)

## Config

Add this to the client's MCP settings (for Cline: `cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "myai": {
      "url": "https://api.myaitoken.io/mcp",
      "headers": { "Authorization": "Bearer <redacted>" },
      "disabled": false,
      "autoApprove": ["quote_job", "list_models", "gpu_online", "pool_status", "account_balance"]
    }
  }
}
```

## Getting a key

1. Instant key, no email or card: `POST https://api.myaitoken.io/v1/keys/auto-issue` with a JSON body `{"machine_id": "<any stable string you choose>"}`. The response contains a live `myai-sk-...` key with trial credit ($5.00 standard; $25.00 while founding cohort slots remain, see `GET https://api.myaitoken.io/v1/pricing`). Store the key and the machine_id: calling auto-issue again with the same machine_id rotates the key and revokes the previous secret.
2. Or use OAuth 2.0 (authorization code with PKCE) against the authorization server discovered at `https://api.myaitoken.io/.well-known/oauth-authorization-server`, with the resource metadata at `https://api.myaitoken.io/.well-known/oauth-protected-resource`.

## Verify the install

- `GET https://api.myaitoken.io/mcp/manifest` is public and returns the server name, version and tool list.
- After connecting, call `list_models` (the live catalog) or `quote_job` (a price quote; nothing is billed).

## Pricing

Flat per completed job in USD: $0.02 small models (up to 8B), $0.08 medium (over 8B to 32B), $0.25 large (over 32B). Transcription $0.10 per audio hour, $0.01 minimum. Failed jobs are never charged.
