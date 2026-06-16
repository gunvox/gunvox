<div align="center">

# GUNVOX

### Read the wind. Lob the shot. Take the pot. Skill decides, never the bag.

**Skill-stake voxel artillery on Solana. Stake `$GUNVOX`, duel head-to-head, and the better shooter takes the pot. The token never buys aim.**

[![Solana](https://img.shields.io/badge/Solana-Mainnet-14F195?logo=solana&logoColor=white)](https://solana.com)
[![Launch](https://img.shields.io/badge/Launch-PumpFun%20Fair-FF6B00)](https://pump.fun)
[![Three.js](https://img.shields.io/badge/Client-Three.js-000000?logo=threedotjs&logoColor=white)](https://threejs.org)
[![Anchor](https://img.shields.io/badge/Escrow-Anchor-512BD4)](https://www.anchor-lang.com)
[![Supply](https://img.shields.io/badge/Supply-1B%20fixed-blue)](#token-at-a-glance)
[![Team](https://img.shields.io/badge/Team%20Alloc-0%25-success)](#token-at-a-glance)

[🎮 Play](https://gunvox.fun) · [𝕏 @gunvox](https://x.com/gunvox) · [💬 Telegram](https://t.me/gunvox) · [🤖 @gunvox_bot](https://t.me/gunvox_bot) · [🐙 GitHub](https://github.com/gunvox)

</div>

---

## What is GUNVOX

GUNVOX is a turn-based voxel artillery game with an honest economy bolted to it. You read a live wind gauge, dial angle and power, and fire across destructible terrain. Two players stake `$GUNVOX`, and the sharper shooter takes the pot minus a small rake. The token locks the stake, gates access, and buys cosmetics. It never changes a single game value.

- **A real game, already built.** Playable versus AI today at [gunvox.fun](https://gunvox.fun). No install, runs in the browser.
- **Skill, not the bag.** Wind, angle, and power decide every match. No upgrade or purchase moves them.
- **Honest economy.** Wager pots are PvP, so they cannot be idle-farmed. 50% of all rake is burned.
- **100% fair launch.** One billion supply, 0% team, 0% presale, on PumpFun.

---

## Core Mechanics

| Variable | Range | Role |
|----------|-------|------|
| **Wind** | dir + strength, re-rolls every 10 turns | Horizontal force on the shell. Loud and learnable. |
| **Angle** | 5°–85°, 1° steps | Flat fire versus high lob. |
| **Power** | 0–100, set and locked before firing | Muzzle velocity. Commit a number, then fire. |
| **Terrain** | fully destructible | Each impact carves a crater that reshapes the match. |
| **Delay** | per-weapon | Lighter weapons act sooner. |

---

## The Core Loop

```
  read WIND ─► reposition (MOVE FUEL) ─► dial ANGLE + POWER ─► FIRE
                                                                │
        impact: proximity damage + KNOCKBACK + crater carve ◄──┘
                                │
                  DELAY decides who acts next
                                │
                  first mobile to 0 HP loses · best-of-3 for wager/ranked
```

Wager flow:

```
  A ──create_duel(stake)──► [escrow PDA] ◄──join_duel── B
                                 │
       best-of-3 on the relay (authoritative sim, replay logged)
                                 │
       relay ──settle_duel(winner)──► winner gets pot − rake
                                 │
              rake ─► 50% buyback-burn 🔥 · 50% treasury
```

---

## Repository Layout

This workspace holds five repositories. Each is independently publishable to GitHub.

| Repository | Role | Contents |
|------------|------|----------|
| [**gunvox-foundry**](./gunvox-foundry) | Engine / Core | Anchor escrow program, tokenomics scripts, C4 system design, CI |
| [**gunvox-codex**](./gunvox-codex) | Documentation | Whitepaper, STRIDE threat model, design rationale |
| [**gunvox-relay**](./gunvox-relay) | API / SDK | WS match protocol, REST reference, TypeScript SDK |
| [**gunvox-arena**](./gunvox-arena) | Frontend | Three.js browser client, play hub, HUD |
| [**gunvox-bestiary**](./gunvox-bestiary) | Lore / Content | Mobiles, maps, fairness invariants |

> Marketing collateral folders (`Article/`, `Caption/`) are generated separately. Use the `solana-blueprint-article` and `solana-blueprint-caption` skills for those.

---

## Tech Stack

| Layer | Choice |
|-------|--------|
| Game client | Three.js, Vite, TypeScript (browser, no install) |
| Match relay | Node.js WebSocket, server-authoritative turn sim |
| On-chain | Solana, Anchor (Rust), SPL token, PDA escrow vault |
| Storage | Managed PostgreSQL |
| SDK | TypeScript (`@gunvox/sdk`) |
| Launch | PumpFun fair launch → DEX on graduation |

---

## Token at a Glance

| Field | Value |
|-------|-------|
| Ticker | `$GUNVOX` |
| Chain | Solana |
| Total supply | 1,000,000,000 |
| Team allocation | 0% |
| Presale | 0% |
| Launch | PumpFun fair launch |
| Rake | 8% per pot (tiered to 4% for holders) |
| Rake split | 50% buyback-burn 🔥 · 50% treasury |
| Utility | Stakes, access tiers, cosmetics, spectator betting. Never power. |

**Holder tiers:** Recruit (0%) → Gunner (0.05%, rake 6% + private rooms) → Marksman (0.25%, spectator betting + higher brackets) → Warlord (1%, rake 4% + host tournaments + badge).

---

## Roadmap

| Phase | Focus | Window |
|-------|-------|--------|
| **1 — Launch** | Game vs AI (done), polish, landing page, fair launch on PumpFun | now → ~3 weeks |
| **2 — Multiplayer** | WS relay, lobbies, authoritative sim + replays, free ranked ELO, Telegram Mini App | ~1–2 months |
| **3 — Economy** | Audited escrow, wager duels, rake routing, tiered access, cosmetics, spectator betting | ~2–4 months |
| **4 — Esports** | Seasonal ladders + prize pools, tournaments, roster/map expansion, trust-minimized settlement R&D | 6–12 months |

---

## Quick Start

```bash
# clone the workspace
git clone https://github.com/gunvox/gunvox.git
cd gunvox

# run the browser client
cd gunvox-arena && npm install && npm run dev

# model the tokenomics from the engine repo
cd ../gunvox-foundry && npm install
npx ts-node scripts/tokenomics_calc.ts --pot 200 --tier gunner
```

---

## ⚠️ Scam Warning

GUNVOX launches **only** on PumpFun, announced **only** on the official channels below.

- The team will **never** DM you first.
- There is **no presale**, **no whitelist**, and **no "send SOL to double it"**. Anything claiming otherwise is a scam.
- Always verify the contract address from the pinned post on [@gunvox](https://x.com/gunvox) and [t.me/gunvox](https://t.me/gunvox) before trading.
- Anything from a stranger promising allocation, airdrops, or early access is a scam.

Official channels: [gunvox.fun](https://gunvox.fun) · [@gunvox](https://x.com/gunvox) · [t.me/gunvox](https://t.me/gunvox) · [@gunvox_bot](https://t.me/gunvox_bot) · [github.com/gunvox](https://github.com/gunvox)

---

## Reference Links

| Resource | Link |
|----------|------|
| Game | [gunvox.fun](https://gunvox.fun) |
| Whitepaper | [gunvox-codex/WHITEPAPER.md](./gunvox-codex/WHITEPAPER.md) |
| Threat Model | [gunvox-codex/THREAT_MODEL.md](./gunvox-codex/THREAT_MODEL.md) |
| API Reference | [gunvox-relay/ENDPOINTS.md](./gunvox-relay/ENDPOINTS.md) |
| System Design | [gunvox-foundry/SYSTEM_DESIGN.md](./gunvox-foundry/SYSTEM_DESIGN.md) |
| Bestiary | [gunvox-bestiary/BESTIARY.md](./gunvox-bestiary/BESTIARY.md) |
| X / Twitter | [@gunvox](https://x.com/gunvox) |
| Telegram | [t.me/gunvox](https://t.me/gunvox) |

---

<div align="center">
<sub>

`$GUNVOX` is a utility and access token for a skill-based game. It is not an investment, security, or a promise of profit. Wager outcomes depend on player skill and you can lose your staked tokens. Nothing here is financial advice. Crypto is volatile and high-risk. Only risk what you can afford to lose. Play responsibly. Token utility is for in-game access and cosmetics. It never alters game balance or grants power.

</sub>
</div>
