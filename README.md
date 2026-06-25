# monid-honeypot-killer

**Crypto Honeypot Killer** — a layered, pre-buy crypto scam screener powered by the
[Monid](https://monid.ai) data API. Run it before you ape into a token: it confirms the official
contract, runs the honeypot test across **two independent sources**, pulls the deployer's rap
sheet, and checks holder concentration / upgradeability / unlocks — then returns a blunt
**🚫 KILL / ⚠️ CAUTION / ✅ CLEAR** verdict. Read-only: it never buys, approves, or signs.

> A strong filter, not a bulletproof vest. A CLEAR verdict means the on-chain mechanics aren't
> obviously rigged — not that the token is safe. Manage the rest with small size + monitoring.

## Install

```bash
npx skills add Jasper0122/monid-honeypot-killer
```

Works with any agent that reads `SKILL.md` (Claude Code, Codex, Cursor, …).

## Setup

```bash
npm install -g @monid-ai/cli
monid keys add -k <your-key> -l main      # key from https://app.monid.ai/access/api-keys
```

Then say **"honeypot check 0x…"** / **"貔貅 查一下 0x…"** with a token contract address.

## What it checks

| Layer | Catches |
|---|---|
| Anti-impersonation | fake token reusing a real name (#1 scam) |
| Dual-source honeypot test (GoPlus ×2) | can-you-actually-sell; disagreement → treated as unsafe |
| Deployer rap sheet | a wallet that has deployed-and-dumped before |
| Concentration / upgradeability / unlocks | dump risk, mutable contracts, vesting cliffs |

Full screen ≈ **$0.075/token**. Read-only research, not financial advice. Security data via GoPlus;
second source by Heurist.

See [`skills/honeypot-killer/SKILL.md`](skills/honeypot-killer/SKILL.md) for the full pipeline.
