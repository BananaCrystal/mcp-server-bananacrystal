# P5: Registry Listings (Ready to List)

Prepared per George's Dec 26, 2026 ruling (`Substitute accepted by George, 26 December`): all four registry entries and the plugin package are ready for George to review and submit once Agent Door is live on production.

Single source of truth: `GET https://agentic.bananacrystal.com/mcp/door/facts` (`src/mcp/agent-door-facts.json`).

## Package Summary
- Server name: `com.bananacrystal/mcp`
- Version: `1.3.0`
- Hosted endpoints: `https://agentic.bananacrystal.com/mcp` and `https://agentic.bananacrystal.com/mcp/readonly`
- Auth: PAP 1.0 Agent Door OAuth (opaque 256-bit random tokens, PKCE S256, short-lived 15m default access / 90d default refresh, NO DPoP / NO token binding claimed) or owner-created API key (`x-api-key`).
- Tools: 25 tools on `/mcp` (0 batch tools per B9 drop), 16 read-only tools on `/mcp/readonly`.
- Prohibited claims check: ZERO mention of "Nobody else does this", "Pays out in 140+ currencies", "Pay anyone's bank account", "Instant" cash/bank, "Only ID at the counter", "No KYC", "Refunds", or Instinct partnership.

## Four Jobs-to-be-Done (P4)
1. Pay a friend back or split a group cost.
2. Pay a driver, guide, or host abroad who takes cash only.
3. Collect what a group owes.
4. Pay a person a bounty or task fee.

## 1. Official MCP Registry (`registry.modelcontextprotocol.io`)
- Source file: `server.json`
- Title: `BananaCrystal: Hold and convert 140+ currencies with human-approved agent payments`
- Description: `Hold and convert 140+ currencies, check live FX rates, estimate swap fees, and send approved single payments via BananaCrystal @name, cash pickup, bank, mobile money, or native USDC (plus read-only /mcp/readonly).`
- Submission action: Merge PR to `main`, then run GitHub Actions workflow **Publish to the MCP Registry**.

## 2. Glama (`glama.ai`)
- Source file: `glama.json` + `README.md`
- Maintainer: `IanLaFlair`
- Summary: Use the exact description above plus the 4 P4 jobs-to-be-done and funding rules (native USDC on Hedera, Stellar with 9-digit memo, Polygon).

## 3. Claude Connectors / Directory (`claude.ai`)
- Source file: `plugin.json`
- Endpoint: `https://agentic.bananacrystal.com/mcp`
- OAuth mode: PAP 1.0 Agent Door (dynamic registration routes strictly through Agent Door consent; unverified apps are view-only until admin marks domain Allowed (Verified)).
- Note: Does NOT claim DPoP or token binding.

## 4. Gemini Extension
- Source file: `gemini-extension.json`
- Name: `bananacrystal`
- Description: `Hold and convert 140+ currencies, check live FX rates, and send human-approved single payments via @name, cash pickup, bank, mobile money, or native USDC.`
