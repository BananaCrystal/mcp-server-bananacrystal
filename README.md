# BananaCrystal MCP Server

**Hold and convert 140+ currencies with human-approved single agent payments via @name, cash pickup, bank, mobile money, or native USDC.**

One hosted MCP endpoint. 25 tools on `/mcp` (plus a 16-tool strictly read-only `/mcp/readonly` endpoint). Zero batch payout tools. Free sandbox.

Four core jobs your agent can handle (with human approval on BananaCrystal's own page):
1. Pay a friend back or split a group cost.
2. Pay a driver, guide, or host abroad who takes cash only.
3. Collect what a group owes.
4. Pay a person a bounty or task fee.

Note: OAuth uses opaque 256-bit random tokens with PKCE S256 and refresh rotation (no DPoP / token binding claimed).

```
https://agentic.bananacrystal.com/mcp
https://agentic.bananacrystal.com/mcp/readonly
```

[Docs](https://agents.bananacrystal.com/docs/mcp) · [Get a free sandbox key](https://agents.bananacrystal.com/account) · [API reference](https://agents.bananacrystal.com/docs/api) · [Security policy](SECURITY.md)

[![MCP Badge](https://lobehub.com/badge/mcp/bananacrystal-mcp-server)](https://lobehub.com/mcp/bananacrystal-mcp-server)

---

## What this is

BananaCrystal is a hosted MCP server that gives an AI agent a wallet it can actually spend from. The agent can check balances, get a live exchange rate, swap between 140+ local-currency stablecoins, send money to another user, and move funds in and out of fiat, all through standard MCP tool calls. Limits are enforced on our side, so the agent never holds a private key and can never spend past the cap you set.

This repository holds the configuration files for connecting an MCP client to the hosted server. There is nothing to install or run locally. The server itself is hosted and maintained by BananaCrystal.

## Connect in five minutes

1. Create a free account at [agents.bananacrystal.com/account](https://agents.bananacrystal.com/account) and copy a sandbox key. Sandbox keys start with `bc_test_` and come with test balances, so nothing real moves.
2. Add the server to your MCP client.
3. Ask your agent: *"What is my USDb balance?"*

### Claude Desktop, Claude Code, Cursor, Windsurf, VS Code

Add this to your client's MCP config (`claude_desktop_config.json`, `~/.cursor/mcp.json`, `.vscode/mcp.json`, or the equivalent):

```json
{
  "mcpServers": {
    "bananacrystal": {
      "url": "https://agentic.bananacrystal.com/mcp",
      "headers": {
        "x-api-key": "bc_test_your_key"
      }
    }
  }
}
```

Clients that do not yet accept a `url` entry directly (older Claude Desktop builds) can use `mcp-remote`:

```json
{
  "mcpServers": {
    "bananacrystal": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote",
        "https://agentic.bananacrystal.com/mcp",
        "--header", "x-api-key:${BANANACRYSTAL_API_KEY}"
      ],
      "env": { "BANANACRYSTAL_API_KEY": "bc_test_your_key" }
    }
  }
}
```

### Claude Code (one line)

```bash
claude mcp add --transport http bananacrystal https://agentic.bananacrystal.com/mcp --header "x-api-key: bc_test_your_key"
```

### Gemini CLI

```bash
gemini extensions install https://github.com/BananaCrystal/mcp-server-bananacrystal
export BANANACRYSTAL_API_KEY=bc_test_your_key
```

### Kiro

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=bananacrystal&config=%7B%22url%22%3A%22https%3A%2F%2Fagentic.bananacrystal.com%2Fmcp%22%2C%22headers%22%3A%7B%22x-api-key%22%3A%22bc_test_your_key%22%7D%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)

Click the badge to add the server to Kiro, then replace `bc_test_your_key` with your own key.

### ChatGPT, Claude.ai connectors, and OAuth clients

- **Full wallet (any client that can send a header):** add `https://agentic.bananacrystal.com/mcp` with your API key in the `x-api-key` header, as in the config above. The key's scopes decide what the agent can do.
- **Sign in with OAuth, no key (ChatGPT, Cursor, Claude Code, custom OAuth clients):** add `https://agentic.bananacrystal.com/mcp` and leave the API key empty. The client will walk you through OAuth 2.0 sign-in (`/.well-known/oauth-protected-resource/mcp`). An app connected this way is view only: it can read balances, rates and history, and cannot send or swap.
- **Strictly read-only (Claude Connectors Directory and read-only assistants):** add `https://agentic.bananacrystal.com/mcp/readonly` (`/.well-known/oauth-protected-resource/mcp/readonly`). It exposes only 16 read-only tools and cannot sign, prepare, or submit transfers, swaps, or account changes.

### Any language, no SDK

The server speaks Streamable HTTP, so any MCP client library works. The only thing you need is the URL and a key.

```bash
curl -s https://agentic.bananacrystal.com/mcp \
  -H "content-type: application/json" \
  -H "x-api-key: bc_test_your_key" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## What your agent can do

The `/mcp` endpoint exposes **25 tools** (17 read-only, 8 write/money/settings). The `/mcp/readonly` endpoint exposes **16 strictly read-only tools** (excludes all write/money tools and `bc_genesis_claim`). Prediction market, leveraged order, and escrow tools have been removed.

| Group | Tools | Fee |
|---|---|---|
| Read-only (17 on `/mcp`, 16 on `/mcp/readonly`) | `ping`, `get_server_info`, `echo`, `get_my_profile`, `list_supported_currencies`, `list_available_tokens`, `get_kyc_status`, `get_balances`, `get_transaction_history`, `get_exchange_rate`, `estimate_swap_fees`, `get_my_limits`, `check_approval_status`, `list_incoming_requests`, `list_my_counterparties`, `get_agent_config` (plus `bc_genesis_claim` on `/mcp`, informational only) | Free |
| Verification and safety settings (2 on `/mcp`) | `initiate_kyc`, `update_my_agent_settings` (can only tighten protections or clear callback URL) | Free |
| Transfer (2 on `/mcp`) | `request_transfer_otp`, `transfer_tokens` | 0.3% |
| Swap (1 on `/mcp`) | `swap_currency` across 140+ local-currency stablecoins | 0.5% |
| OTP and agent approvals (3 on `/mcp`) | `request_mcp_otp`, `request_agent_transaction`, `execute_approved_transaction` | 0.3% on executed transfers |

Fiat bank deposits and withdrawals are completed in the BananaCrystal app, not through MCP tools. The full live list with input schemas is returned through `tools/list` on each endpoint.

### Example: pay an invoice in rupiah

```
User:  Pay Putri's invoice: Rp 1,500,000 from my USD balance.

Agent: get_exchange_rate(USD, IDR)           -> 1 USD = 16,360 IDR
       swap_currency(91.69 USDb -> IDRb)      -> 1,500,000 IDRb, fee 0.5%
       request_transfer_otp()                 -> code sent to your email
       [you enter the 6-digit code]
       transfer_tokens(1,500,000 IDRb, @putri) -> settled in 3.4s

       Paid. Total cost $0.73. Receipt saved.
```

## Guardrails

Everything that limits spending lives on the server, not in the agent's prompt.

- **Scoped API keys.** Each key gets only the scopes it needs: `read_only`, `transfer`, `swap`, `fiat`. A `read_only` key cannot call transfer or swap tools (it can only call read tools plus `update_my_agent_settings` to tighten safety controls). The `/mcp/readonly` endpoint never registers any write, settings, OTP, swap, or transfer tool at all.
- **Per-transaction maximum and rolling 24-hour cap**, set per key in your account and enforced server-side. A runaway loop stops at the number you chose.
- **Email one-time code on transfers, swaps, and approved transactions, on by default.** The agent can request the code; only the account owner receives it. Owners can change OTP or approval settings only in the BananaCrystal app.
- **Idempotent requests.** Retrying a call with the same idempotency key never pays twice.
- **Sandbox is a separate environment.** `bc_test_` keys route to sandbox and never touch real balances.

## Pricing

Reads are free. On `/mcp`, transfers cost 0.3% and swaps 0.5%, charged in the currency you send. There is no monthly fee, no minimum and no per-call charge. Fiat deposits and withdrawals are done in the BananaCrystal app.

## Sandbox and production

| | Sandbox | Production |
|---|---|---|
| Key format | `bc_test_` prefix | 64 hex characters, no prefix |
| Balances | Test funds, reset on request | Real |
| KYC | Not required | Required before fiat tools |
| Rate limit | Returned by `get_my_limits` | Returned by `get_my_limits` |

## About BananaCrystal

BananaCrystal is a registered money services business in the United States (FinCEN) and Canada (FINTRAC). Stablecoins are issued on Hedera and each local-currency token is backed one to one by the deposits that minted it. Learn more at [bananacrystal.com](https://www.bananacrystal.com).

## Support and security

- Questions and integration help: [support@bananacrystal.com](mailto:support@bananacrystal.com)
- Security reports: [security@bananacrystal.com](mailto:security@bananacrystal.com). Please read [SECURITY.md](SECURITY.md) before reporting.
- Privacy policy: [bananacrystal.com/privacy](https://www.bananacrystal.com/privacy/)

## License

The configuration files in this repository are released under the MIT License. Use of the hosted server is governed by the [BananaCrystal Terms and Conditions](https://www.bananacrystal.com/terms/).
