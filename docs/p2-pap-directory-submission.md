# P2: Personal Agent Protocol (PAP 1.0) Directory Submission Draft

Status: Ready for George's review and submission after production deployment.

## Organization
- Name: BananaCrystal
- Domain: `bananacrystal.com`
- Discovery URL: `https://agentic.bananacrystal.com/.well-known/poppy.json`
- MCP Endpoint: `https://agentic.bananacrystal.com/mcp`
- Read-only MCP Endpoint: `https://agentic.bananacrystal.com/mcp/readonly`
- Support / Contact: `sales@bananacrystal.com`

## Scopes
- `view`: See wallet balances, transaction history, spending limits, verification status, incoming payment requests, and trusted counterparties. Read-only; does not move money or show profile contact details.
- `send`: Swap currencies, request payment approvals, and send single transfers up to owner-approved caps. Requires verified company domain + HTTPS redirect URI. Human approval takes place on BananaCrystal's own page (never through the agent).

## Auth & Security Posture (A6 & A14 Substitutes)
- Tokens are 256-bit random opaque tokens stored only as SHA-256 hashes (no JWT signing).
- Default lifetimes: 15-minute access token, 90-day refresh token (both admin-configurable).
- PKCE S256 required; refresh token rotation with reuse detection revokes the entire grant.
- Does NOT claim DPoP / token binding.
- No batch payout tool (single payments only).
- No inbound claim@ email inbox.

## Four Jobs-to-be-Done (P4)
- Pay a friend back or split a group cost.
- Pay a driver, guide, or host abroad who takes cash only.
- Collect what a group owes.
- Pay a person a bounty or task fee.
