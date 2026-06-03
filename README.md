<p align="center">
  <img src="assets/cover.svg" alt="Axon — the non-custodial trading skill for AI agents" width="100%" />
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@axon-trading/cli"><img alt="npm" src="https://img.shields.io/npm/v/@axon-trading/cli?color=4ade80&label=%40axon-trading%2Fcli"></a>
  <a href="https://docs.axonterminal.ai"><img alt="docs" src="https://img.shields.io/badge/docs-axonterminal.ai-4ade80"></a>
  <a href="LICENSE"><img alt="license" src="https://img.shields.io/badge/license-MIT-4ade80"></a>
</p>

<h1 align="center">Axon Skills</h1>

<p align="center">
  Give your AI agent the ability to <strong>trade</strong> — perps, spot, and lending — through a local,
  non-custodial daemon. Your keys never leave your machine. Every intent is checked against your
  policy before it signs.
</p>

---

## Quick start

**Option A — Claude Code plugin (one line):**

```
/plugin marketplace add Strykr-Labs/axon-skills
/plugin install axon@axon-skills
```

**Option B — any MCP runtime (Claude Desktop, Cursor, Codex, Cline, Windsurf, …):**

```bash
# 1. Install + run the local daemon (your keys, your machine)
npm i -g @axon-trading/cli@latest
axon                      # first run opens the setup wizard

# 2. Wire the skill + MCP tools into every detected agent
axon skills install
```

Then just ask your agent:

> *"Open a 3× BTC long for $200 on Hyperliquid."*

The daemon signs locally, RiskGuard validates the intent against your policy first, and the trade is audit-logged.

## Available skills

| Skill | What it does | Tools |
|-------|--------------|-------|
| [`axon-trading`](skills/axon-trading/SKILL.md) | Open/close perps, swap spot, manage Aave lending, run signed strategies, manage wallets, inspect trades + audit, react to agent alerts. | ~30 typed MCP tools via `@axon-trading/mcp` |

## Example prompts

- *"What's my balance and any open positions?"*
- *"Swap $50 USDC to WETH on Base."* *(execute is opt-in per venue)*
- *"Open a 2× ETH long for $100, stop loss at 5%."*
- *"Supply $200 USDC to Aave on Arbitrum and keep my health factor above 1.5."*
- *"Install the Prism momentum strategy and run it."*
- *"Did anything happen while I was away?"* → the agent calls `get_pending_alerts` first thing every turn.
- *"Arm the kill switch."* *(disarming requires your passphrase, locally)*

## How it works

```
┌─────────────────────────┐        MCP / local HTTP        ┌──────────────────────────┐
│  Your AI agent           │  ───────────────────────────▶ │  Axon daemon (your machine)│
│  (Claude Code, Cursor,   │   open_perp, swap, supply…    │  • encrypted keystore       │
│   Codex, Cline, …)       │ ◀─────────────────────────── │  • RiskGuard policy engine  │
└─────────────────────────┘   typed results + rejections   │  • hash-chained audit log   │
                                                            │  • hold-to-arm kill switch  │
                                                            └────────────┬───────────────┘
                                                                         │ signs locally
                                                                         ▼
                                          Hyperliquid · Uniswap V3 · PancakeSwap V3 ·
                                          Aave V3 · GMX v2 · Phoenix (Solana)
```

The agent never sees your owner key. The venue never sees a forbidden intent.

## Security

- **Non-custodial.** The owner key is encrypted on your disk; the daemon signs locally. No hosted backend in the trade path.
- **Passphrase stays local.** High-privilege actions (deposits, disarming the kill switch, policy edits) require your passphrase in a local browser confirm — never through the agent.
- **Policy first.** RiskGuard validates every intent (leverage / size / slippage / daily-loss caps / health factor) *before* signing, and returns typed rejections.
- **Kill switch.** Arm it any time to halt trading and cancel open orders. The agent can arm it; only you can disarm it.
- **Audit.** Every intent + signature + fee is appended to a SHA-256 hash-chained log, anchored on-chain weekly.

## Links

- **Site** — https://axonterminal.ai
- **Docs** — https://docs.axonterminal.ai
- **CLI** — https://www.npmjs.com/package/@axon-trading/cli
- **Desktop app** — https://github.com/Strykr-Labs/Axon-Agent-Trading/releases

<p align="center"><sub>Built by <a href="https://strykr.ai">Strykr Labs</a> · MIT</sub></p>
