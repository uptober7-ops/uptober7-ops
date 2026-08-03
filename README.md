# HOOKIFY — PRODUCT REQUIREMENTS DOCUMENT (PRD)

**Version:** 3.0  
**Date:** July 31, 2026  
**Product:** Hookify — Multichain Token Launch Infrastructure  
**Token:** $HOOK  
**UX Reference:** o1.exchange  
**Status:** Pre-Development Blueprint  

---

## TABLE OF CONTENTS

1. [Executive Summary](#1-executive-summary)
2. [Goals & Success Metrics](#2-goals--success-metrics)
3. [User Personas](#3-user-personas)
4. [User Stories & Requirements](#4-user-stories--requirements)
5. [User Flows (Complete)](#5-user-flows-complete)
6. [Feature Specifications](#6-feature-specifications)
7. [Page-by-Page Requirements](#7-page-by-page-requirements)
8. [Non-Functional Requirements](#8-non-functional-requirements)
9. [Scope: MVP vs Later](#9-scope-mvp-vs-later)
10. [Open Questions](#10-open-questions)
11. [Appendix: Acceptance Criteria](#11-appendix-acceptance-criteria)

---

## 1. EXECUTIVE SUMMARY

Hookify is an open-source, multichain token launchpad built on Uniswap v4 hooks with native in-pool bonding curves (Unified Launch Hook), static on-chain anti-sniper protection, and AI launch assistance. Social-native distribution (Twitter/X, Farcaster, Telegram) is a **deferred, post-MVP feature** (Phase 3/4).

**Problem:** Token creators face predatory fee extraction (30–50%), single-chain lock-in, sniper bots, no distribution channels, and opaque infrastructure. Programmable proved transparency + low fees win trust — but it's Ethereum-only, unaudited, has no social layer, no AI, and no anti-sniper.

**Solution:** Hookify = Programmable's open-source foundation + MVP multichain (**Ethereum L1, Base L2, Robinhood Chain**) + native BC→AMM bonding curve inside the v4 pool (ULH, atomic graduation) + static on-chain anti-sniper hooks + AI copilot + audit-first security. Social launch bots and additional chains (Solana, BNB) are deferred to later phases.

**Business model:** 0.15% protocol fee on swap volume + premium features + insurance vault fees. A $HOOK utility token is deferred to a **TBD (To Be Determined)** phase and is not part of the MVP business model.

---

## 2. GOALS & SUCCESS METRICS

### 2.1 Product Goals

| # | Goal | Why |
|---|------|-----|
| G1 | Make launching a fair token take < 5 minutes | Friction is the #1 drop-off cause |
| G2 | Make every launch verifiable and rug-proof at the contract level | Trust is the product |
| G3 | Give creators 98.5% of fee revenue | Fee alignment is the wedge vs Clanker/Pump.fun |
| G4 | Make launch distribution native (social bots) — **post-MVP (Phase 3/4)** | Tokens die without distribution |
| G5 | Never ship unaudited contracts to mainnet | One exploit kills the brand |

### 2.2 Success Metrics (North Star + supporting)

| Metric | 3-Month Target | 6-Month Target | Definition |
|--------|---------------|----------------|------------|
| **North Star: Weekly graduated tokens** | 50 | 300 | Tokens reaching v4 graduation |
| Launches created | 500/mo | 3,000/mo | On-chain launch txs |
| Launch → graduation rate | > 25% | > 35% | Bonding curve success |
| Total swap volume | $5M/mo | $50M/mo | All Hookify pools |
| Creator revenue paid | $75K/mo | $750K/mo | Fees claimed by creators |
| Protocol revenue | $7.5K/mo | $75K/mo | 0.15% of volume |
| Social-originated launches _(post-MVP; Phase 3/4)_ | — | — | Launches via bots (not an MVP target) |
| Repeat creators | 15% | 30% | Creators with 2+ launches |
| Time-to-launch (wizard) | < 5 min p50 | < 3 min p50 | Step 1 → tx confirmed |

### 2.3 Non-Goals (explicitly out of scope)

- ❌ Spot DEX / aggregator (we use Uniswap v4, not rebuild it)
- ❌ Lending, leverage, derivatives on launched tokens
- ❌ Centralized custody of any user funds
- ❌ KYC for standard launches (optional institutional tier in Phase 5)
- ❌ Native mobile app at MVP (PWA first)

---

## 3. USER PERSONAS

### P1 — "Meme Creator Mike" (Primary)
- Crypto-native, 18–35, launches memecoins/community tokens on Base
- Non-technical: can't write Solidity, uses Pump.fun/Clanker today
- **Needs:** fast launch, fair distribution, keeps most fees, viral tools
- **Pain:** snipers dump on his community; Clanker takes 60% of his fees

### P2 — "Community Lead Carla"
- Runs a 5–50K member Telegram/Discord/Farcaster community
- Wants a community token with dividends + token-gated chat
- **Needs:** TG bot launch, auto community setup, holder rewards
- **Pain:** stitching together Collab.land + launchpad + bots manually

### P3 — "Trader Tariq"
- Scans new launches daily, buys early, hates getting sniped/rugged
- **Needs:** anti-sniper signal, locked liquidity proof, insurance badge, trending feed
- **Pain:** 90% of launches are rugs; no trustworthy discovery surface

### P4 — "Builder Bayu"
- Solidity dev, wants to publish custom launch models and earn fees
- **Needs:** Hook Builder Program, model registry, revenue share, good docs
- **Pain:** no launchpad lets external devs ship models safely

### P5 — "AI Agent Dev Ana" (Phase 4+)
- Builds autonomous agents that need tokenized economies
- **Needs:** API-first launches, programmatic metadata, webhooks
- **Pain:** Virtuals is agent-specific; general launchpads have no API

---

## 4. USER STORIES & REQUIREMENTS

### 4.1 Explore & Discover (o1.exchange parity)

| ID | Story | Priority |
|----|-------|----------|
| US-01 | As Tariq, I see global stats (tokens launched, traders, volume) on the landing page so I trust the platform's activity | P0 |
| US-02 | As Tariq, I see a "Trending Now" carousel ranked by 24h volume so I find hot tokens fast | P0 |
| US-03 | As Tariq, I filter the token feed by Trending / Vol 24h / New / Liquidity so I can scan by my strategy | P0 |
| US-04 | As Tariq, I search by name, symbol, or contract address so I can find a specific token | P0 |
| US-05 | As Tariq, I see security badges (🛡️ Insured, ✅ Audited platform, 🔒 LP locked) on every token card so I can assess rug risk at a glance | P0 |
| US-06 | As Tariq, I switch chains from a network selector so I can browse launches on Base, Ethereum, Robinhood Chain | P0 |

### 4.2 Trade

| ID | Story | Priority |
|----|-------|----------|
| US-10 | As Tariq, I see a live price chart with timeframes (1H/4H/1D/1W/1M) on the token page | P0 |
| US-11 | As Tariq, I buy/sell from a sticky trade panel with live quote, price impact, and fee breakdown so I know exactly what I pay | P0 |
| US-12 | As Tariq, I see whether a token is in bonding-curve phase or graduated (DEX) phase, with a progress bar | P0 |
| US-13 | As Tariq, during anti-sniper windows, I see the current dynamic tax before I buy | P0 |
| US-14 | As Tariq, I see holders, transactions, and liquidity info on tabs | P1 |
| US-15 | As Tariq, I see a **Rug Check Score** panel on every token page showing: LP locked (on-chain proof link), supply distribution (top 10 holders' %), creator holding % (live from Transfer events), insurance vault status, and audit link if available — so I can assess rug risk in under 5 seconds | P1 |

### 4.3 Launch

| ID | Story | Priority |
|----|-------|----------|
| US-20 | As Mike, I launch via a 4-step wizard (Basics → Model → Fees & Security → Review) so I never feel lost | P0 |
| US-21 | As Mike, I optionally use AI Copilot to generate name, ticker, description, and image from a one-line concept | P0 |
| US-22 | As Mike, I pick my chain with a visual chain selector (color-coded, gas estimate shown) | P0 |
| US-23 | As Mike, I choose Native BC→AMM (ULH — curve and AMM in one v4 pool) or Classic (direct v4) with plain-language explanations | P0 |
| US-24 | As Mike, I set buy/sell fees with sliders (1–10%) and see my revenue per $1M volume in real time | P0 |
| US-25 | As Mike, I enable anti-sniper with window + starting tax, with a preview of the decay curve | P0 |
| US-26 | As Mike, I enable dividends (% to top N holders) and see estimated APY display text | P1 |
| US-27 | As Mike, I opt into the insurance vault (1–5% deposit) to earn the 🛡️ badge | P1 |
| US-28 | As Mike, I set 1–5 reward wallets with split percentages | P0 |
| US-29 | As Mike, I configure initial buy amount + custody (unlocked / lock / vest) | P0 |
| US-30 | As Mike, I review a complete launch summary (all params + gas estimate + risk score) before signing ONE transaction | P0 |
| US-31 | As Mike, after launch I get share cards pre-filled for Twitter, Farcaster, and Telegram | P0 |
| US-32 | As Mike, my token page is live within 10 seconds of tx confirmation | P0 |

### 4.4 Social Launch (Bots) — ⚠️ DEFERRED, NOT MVP (Upcoming Feature, Phase 3/4)

> **Scope note:** The entire Social Bot Launch feature (Twitter/X, Farcaster, Telegram bots, launch intents, and account binding for bot launches) is **removed from MVP scope** and moved to **Upcoming Features (Phase 3/4)**. Rationale: this avoids ERC-4337 / Paymaster / bot infrastructure overhead in the MVP. The stories below are retained for future reference only. Wallet connection and social account linking on the profile page (US-38/US-39) are only required to gate these deferred bot features; the profile page itself lives on the DApp at `app.hookify.io/profile`.

**Prerequisite stories (deferred — gate for bot features, Phase 3/4):**

| ID | Story | Priority |
|----|-------|----------|
| US-38 | As Carla, I connect my wallet on `app.hookify.io/profile` so the platform knows my on-chain identity | Deferred (gate for bot features, Phase 3/4) |
| US-39 | As Carla, I link my Twitter/X, Farcaster, or Telegram account to my connected wallet on the profile page, so the bot knows which wallet to bind my launch intents to | Deferred (gate for bot features, Phase 3/4) |

**Bot launch stories (deferred — Phase 3/4; require US-38 + US-39 completed):**

| ID | Story | Priority |
|----|-------|----------|
| US-40 | As Carla (wallet + Twitter linked), I tweet parameters to @hookifybot and receive a wallet-bound review link — only my connected wallet can sign the launch | Deferred (Phase 3/4) |
| US-40a | As Carla, if I have not linked my Twitter account, the bot replies with a clear message directing me to `app.hookify.io/profile` to connect first | Deferred (Phase 3/4) |
| US-40b | As any user, if I open a bot-reply intent link that is bound to a different wallet, I see a clear error explaining which wallet the link belongs to | Deferred (Phase 3/4) |
| US-41 | As Carla, I use a Farcaster Frame to configure and launch in-feed (requires FID linked on profile) | Deferred (Phase 3/4) |
| US-42 | As Carla, I use /launch in Telegram with a step-by-step wizard (requires Telegram user_id linked on profile) | Deferred (Phase 3/4) |
| US-43 | As Carla, after launch, a token-gated Telegram group is auto-created with the bot as admin | Deferred (Phase 3/4) |
| US-44 | As any user, the bot auto-posts a launch announcement with chart link after my launch confirms on-chain | Deferred (Phase 3/4) |

### 4.5 Creator Dashboard & Rewards

| ID | Story | Priority |
|----|-------|----------|
| US-50 | As Mike, I see all my created tokens with live revenue, volume, holders | P0 |
| US-51 | As Mike, I claim accrued fees per token or claim-all (multicall) directly from the vault | P0 |
| US-52 | As Mike, I see a holder growth chart and top-holder whale alerts | P1 |
| US-53 | As Mike with dividends enabled, I see distribution history and next distribution ETA | P1 |
| US-54 | As Mike, I see my insurance vault status and milestone submission flow | P2 |

### 4.6 Builder Program (Phase 4)

| ID | Story | Priority |
|----|-------|----------|
| US-60 | As Bayu, I read model development docs and a reference hook implementation | P2 |
| US-61 | As Bayu, I submit a model PR and track its review status | P2 |
| US-62 | As Bayu, I earn 10% of protocol fees generated by my model, claimable on-chain | P2 |

---

## 5. USER FLOWS (COMPLETE)

### 5.1 Flow: Discover → Trade (Primary Retail Flow)

```
┌──────────┐   ┌──────────┐   ┌───────────┐   ┌───────────┐   ┌─────────┐
│  Landing  │ → │ Explore  │ → │ Token     │ → │ Connect   │ → │ Trade   │
│  / hero   │   │ + filter │   │ detail    │   │ wallet    │   │ confirm │
└──────────┘   └──────────┘   └───────────┘   └───────────┘   └─────────┘
                                    │                              │
                                    ▼                              ▼
                              Check badges:                  Quote panel:
                              🛡️ Insured                     amount, impact,
                              🔒 LP locked                   fee 2% (0.15% protocol)
                              ✅ Anti-sniper                 → sign → toast
```

**Steps:**
1. User lands on `/` → hero stats + trending carousel (cached < 60s)
2. Clicks "Explore feed" or a trending card → `/explore`
3. Applies filter (default: 🔥 Trending) → token rows with metrics
4. Clicks row → `/token/{chain}/{address}`
5. Reviews: chart, metrics grid, badges, About tab (LP lock proof, fee config, insurance status)
6. If in bonding-curve phase: sees graduation progress bar + current curve price
7. If anti-sniper window active: sees live decaying tax % before buying
8. Connect wallet (RainbowKit) → Trade panel activates
9. Enters amount → live quote via Quoter → sees price impact + fee split
10. Signs → pending toast → confirmation → position appears in dashboard

**Edge cases:**
- API down → frontend reads on-chain directly (degraded banner shown)
- Quote stale > 10s → auto-refresh; slippage guard on tx
- User on wrong chain → wallet prompted to switch to token's chain

### 5.2 Flow: Launch (Creator Flow)

```
Step 1 BASICS          Step 2 MODEL          Step 3 FEES & SECURITY     Step 4 REVIEW
┌────────────────┐     ┌────────────────┐     ┌──────────────────┐      ┌────────────────┐
│ Name, ticker   │     │ ○ Classic      │     │ Buy/sell sliders │      │ Summary card   │
│ Description    │     │ ● BC→AMM (rec) │     │ Anti-sniper ⚙️   │      │ Gas estimate   │
│ Image / AI gen │ ──→ │ Threshold: 10Ξ │ ──→ │ Dividends ⚙️     │ ──→  │ Risk score     │
│ Chain selector │     │ Curve preview  │     │ Insurance ⚙️     │      │ [LAUNCH] btn   │
│ AI Copilot     │     │                │     │ Reward wallets   │      │                │
└────────────────┘     └────────────────┘     └──────────────────┘      └────────────────┘
                                                                            │
                                                                            ▼
                                              ┌──────────────────────────────────────┐
                                              │ Sign ONE tx → confirm → success      │
                                              │ + share cards (X / FC / TG)          │
                                              └──────────────────────────────────────┘
```

**Steps:**
1. `/launch` → Step 1: fill basics or click "Generate with AI" (concept → name/ticker/desc/image)
2. Chain selector shows per-chain gas estimate; Base pre-selected
3. Step 2: model cards; Native BC→AMM (ULH) recommended with explanation tooltip; set graduation threshold (default 10 ETH)
4. Step 3: fee sliders with live revenue calc; toggles for anti-sniper (window, start tax, decay preview), dividends (% , top-N), insurance (deposit %); add 1–5 reward wallets with splits (must total 100%)
5. Step 4: summary card + AI risk score (advisory) + gas estimate + terms checkbox
6. Click **Launch Token** → POST `/v1/launch/prepare` → wallet signs single tx
7. Pending screen with tx link → confirmation → success screen:
   - Token page link (live within 10s)
   - Pre-filled share cards: "Post to X" / "Share to Farcaster" / "Send to Telegram" (manual share links only — no bot integration in MVP)
8. (Auto-create token-gated TG group is a **deferred, post-MVP** bot feature — Phase 3/4)

**Edge cases:**
- Duplicate ticker on same chain → warning (not blocked; name+address uniqueness note)
- Risk score flags (e.g., tiny initial buy) → inline warning, user can override
- Tx fails → full state preserved in wizard (localStorage), one-click retry

### 5.3 Flow: Native BC → AMM Graduation (ULH)

```
Launch (Native BC→AMM / ULH)
   │
   ▼
v4 POOL EXISTS FROM BLOCK 0 (UnifiedLaunchHook attached)
   │
   ▼
BC MODE ─────────────────────────────────► threshold-crossing swap
 - swaps priced by the curve via                  │
   BeforeSwapDelta custom accounting              │
 - anti-sniper decay active                       ▼
 - progress bar on token page          afterSwap (SAME TRANSACTION, ATOMIC)
 - buys increase price                  │
                                        ├─ isGraduated[poolId] = true
                                        ├─ graduatedBlock[poolId] = block.number
                                        ├─ PoolManager.modifyLiquidity deposits
                                        │  hook ETH reserve + remaining tokens
                                        │  as permanent LP
                                        └─ emits Graduated
                                               │
                                               ▼
                                        AMM MODE
                                         - native v4 pricing (no BeforeSwapDelta)
                                         - liquidity permanently locked
                                         - hook fees active
                                         - aggregators can route
                                         - MEV guard: SELL forbidden in
                                           graduatedBlock (1-block delay)
                                         - badge: ✅ Graduated
```

- Graduation is **automatic and atomic** — there is no `graduate()` function, no keeper bot, no delay window, and no countdown UI (see Rule C-08 / S-01).
- Because the transition happens inside the threshold-crossing swap, there is no mempool-visible graduation transaction to sandwich: zero graduation MEV surface.
- **Graduation MEV guard:** the graduation `afterSwap` records `graduatedBlock[poolId] = block.number`. In AMM mode, `beforeSwap` forbids SELL swaps in the same block as graduation (a **1-block sell delay**). This defeats sandwich-exit MEV bots at the curve→AMM transition.
- Token page UI switches from "Curve" view → "DEX" view automatically after the indexer sees the `Graduated` event.
- Remaining curve reserves become the v4 pool's permanently locked liquidity.

### 5.4 Flow: Social Launch (Twitter Bot) — ⚠️ DEFERRED, NOT MVP (Upcoming Feature, Phase 3/4)

> **Scope note:** This bot launch flow is **not part of the MVP**. It is deferred to **Phase 3/4** to avoid ERC-4337 / Paymaster / bot infrastructure overhead. Retained below for future reference only.

```
User tweets params → bot parses → validates (+AI spam/risk check)
   → creates LaunchIntent (30 min expiry)
   → replies: preview card + app.hookify.io/launch?intent=xyz
→ user opens link → wizard pre-filled → signs on-chain
→ indexer confirms → bot posts announcement reply with token link
```

**Failure handling:** invalid params → bot replies with correction hints; expired intent → graceful error page with restart; spam → silent drop + rate limit.

### 5.5 Flow: Claim Rewards

```
Dashboard → Rewards tab
  → list: token | accrued ETH | dividends | claim btn
  → [Claim] per token  OR  [Claim All] (multicall)
  → direct vault contract call (no API dependency)
  → toast confirmation → balance updates
```

---

## 6. FEATURE SPECIFICATIONS

### 6.1 Native BC→AMM Launch Model — ULH (P0)

| Aspect | Spec |
|--------|------|
| Curve type | **Linear:** `price(n) = p0 + n·slope`. Implemented via **`BeforeSwapDelta` (Custom Accounting)** inside `UnifiedLaunchHook.beforeSwap` — the hook intercepts standard x·y=k pricing and forces all swaps to follow the bonding curve formula during Phase 1. **Token is in Uniswap v4 pool from day one** — no separate pre-DEX phase. |
| Default threshold | 10 ETH `totalRaised` (creator-configurable 2–50 ETH) |
| Graduation | **Fully automatic and on-chain** — no `graduate()` function, no keeper, no delay window. When `afterSwap` detects `totalRaised[poolId] >= threshold`, hook sets `isGraduated = true`, records `graduatedBlock[poolId] = block.number`, and atomically calls `PoolManager.modifyLiquidity` to deposit reserves as permanent LP. Transition is atomic within the threshold-crossing swap's transaction. |
| Graduation MEV guard | In AMM mode, `UnifiedLaunchHook.beforeSwap` forbids **SELL** swaps in the same block as graduation (`block.number == graduatedBlock[poolId]`) — a **1-block sell delay** that defeats sandwich-exit MEV bots at the curve→AMM transition. |
| Post-graduation liquidity | Full ETH hook reserve + remaining tokens deposited as v4 LP by `UnifiedLaunchHook` in the graduation `afterSwap`. Position owned by `LaunchRegistry` (immutable, no `removeLiquidity`). **Permanent lock enforced by contract immutability — v4 core issues no ERC-721 NFTs.** |
| Anti-sniper — Phase 1 (BC mode) | **Static, fully on-chain** logic in `UnifiedLaunchHook.beforeSwap`: (1) time-decay buy tax 90%→2% over the window (already on-chain); (2) a hard **Max Wallet cap of 1% of supply** strictly enforced during the **first 5 blocks** after launch. No off-chain keepers, no new-wallet penalty, no cluster blacklist. Same hook as Phase 2. |
| Anti-sniper — Phase 2 (AMM mode) | Same parameters continue in `UnifiedLaunchHook.beforeSwap` via `lpFeeOverride` (requires `DYNAMIC_FEE_FLAG` on pool init). Zero re-implementation; same code path. |
| Failed launch (threshold never met) | BC mode continues indefinitely (two-way: buyers and sellers). Creator cannot withdraw hook reserves. Buyers can always sell back at current curve price. |
| Composability from day 1 | Token pool exists in v4 PoolManager since launch. DEX aggregators (1inch, Paraswap) can see the pool address immediately, even during BC mode (pricing is hook-controlled but pool address is public). |

### 6.2 Anti-Sniper Hook (P0)

The anti-sniper protection is **static and fully on-chain** — it relies on hard block-based rules inside `UnifiedLaunchHook`, with no off-chain keepers or wallet-cluster analysis.

| Parameter | Range | Default |
|-----------|-------|---------|
| Time-decay tax window | 1–60 min | 10 min |
| Starting tax | 50–99% | 90% |
| Ending tax | = normal buy fee | 2% |
| Decay | Linear per second (fully on-chain) | — |
| Static Max Wallet cap | fixed 1% of supply | 1% |
| Max Wallet enforcement window | first N blocks after launch | first 5 blocks |
| UI | Live decaying tax % shown on Trade panel during window | — |

**Implementation notes:**
- **Single implementation:** anti-sniper lives in **one place only** — `UnifiedLaunchHook.beforeSwap` via the `_antiSniperTax()` helper. It applies identically in BC mode and AMM mode; there is no separate `BondingCurveLauncher.sol` or `GraduatedHook.sol`.
- **Dynamic fee requirement:** the pool **must** be initialized with `DYNAMIC_FEE_FLAG` (`fee = 0x800000`) so the hook can return `lpFeeOverride` in both modes.
- **Two hard on-chain rules only:** (1) a **time-decay buy tax** computed on-chain per second over the window; (2) a **static Max Wallet cap of 1% of supply**, strictly enforced during the **first 5 blocks** after launch by comparing `block.number` against the launch block. Both are deterministic, gas-cheap, and require no external inputs.
- **No off-chain keepers:** there is **no** `WalletIntelligence.sol`, **no** `KeeperRegistry.sol`, and **no** keeper-fed `isNewWallet` / `flaggedUntil` mappings or cluster graph analysis. Wallet-age and cluster-based penalties are removed entirely — they were latency-prone and could be bypassed.

### 6.3 Fee System (P0)

- Buy fee: 1–10% (creator), sell fee: 1–10% (creator)
- Protocol share: 0.15% of swap value, **included** in displayed fee (not added)
- Creator share: fee − 0.15%, split across 1–5 reward wallets
- Accrual: per-swap checkpointing in FeeVault; claims are pull-based, permissionless per beneficiary

### 6.4 Dividends (P1)

- Creator allocates 0–50% of their fee share to dividend pool
- Distribution: daily epoch, top-N holders (creator sets N: 50/100/500), proportional, **pull-based Merkle claim**
- Gas model: each epoch publishes one Merkle root on-chain (~50K gas, constant regardless of holder count). Holders claim their share by submitting a Merkle proof — they pay their own claim gas. Unclaimed amounts after 90 days return to the next epoch's pool.
- This model does **not** push ETH to 100 addresses per day (≈ 2–3M gas per distribution, $50–150 on mainnet) — that pattern is explicitly rejected as unscalable (see architecture.md §6).

### 6.5 Insurance Vault (P1)

- Creator deposits 1–5% of initial buy at launch
- Creator selects a **verifiable milestone** at launch time from an approved list of on-chain or objective oracle-checkable conditions. All volume and liquidity milestones are **ETH-denominated** (not USD) to remain trustless — no external price oracle is required. Approved milestones: "≥ 500 unique holders", "≥ 50 ETH cumulative volume in 30 days", "≥ 30 ETH pool liquidity at deadline", "creator holds ≥ 90% of initial allocation". Subjective text submissions ("we posted to Twitter") are **not accepted**.
- Milestone verification is **automated on-chain / via oracle** — no multisig required for normal path. Contract or oracle checks conditions and resolves automatically.
- Multisig/DAO approval is reserved only for edge-case disputes on borderline results.
- No milestone met within 30 days → holders claim pro-rata refund (pull-based, no loop)
- Badge: 🛡️ on all surfaces; +ranking boost in trending

### 6.6 AI Copilot (P0 basic / P1 advanced)

- MVP: name/ticker/description generation + risk scorer (rules-based)
- Later: image generation, timing advisor, narrative scanner, auto-social drafts

### 6.7 $HOOK Token (Phase TBD — deferred; spec only, not in MVP scope)

> **Scope note:** The $HOOK token is **deferred to a TBD (To Be Determined) phase** and is explicitly **out of MVP scope**. The spec below is retained for future reference only and is not part of the MVP business model.

- 1B fixed, utility: fee discount staking (0.15% → 0.10%), creator reward multiplier 1.2x, governance, featured slots
- 10% of protocol fees → buyback & burn
- Distribution: 40% community / 20% team (4y vest) / 15% treasury / 15% liquidity / 10% backers

---

## 7. PAGE-BY-PAGE REQUIREMENTS

The frontend is split into **two independent apps**:
- **Marketing Site** — `hookify.io`: landing, docs, education, SEO. Fast static, no Web3 state.
- **Web3 DApp** — `app.hookify.io`: Explore, Token Detail, Launch Wizard, Dashboard, Rewards, Profile. Holds all wallet/Web3 state.

### 7.1 Marketing Site (`hookify.io`) — static, SEO-focused

| Page | Route | Key Requirements |
|------|-------|-------------------------------|
| Landing | `hookify.io/` | Hero + 6 global stats + trending carousel + CTA buttons (CTAs deep-link to `app.hookify.io`) |
| Docs | `hookify.io/docs` | Models, fees, security properties, contract addresses, verification links; education content |

### 7.2 Web3 DApp (`app.hookify.io`)

| Page | Route | Key Requirements (o1-aligned) |
|------|-------|-------------------------------|
| Explore | `app.hookify.io/explore` | Filter tabs (🔥⚡🌱💧), sortable columns, token rows (icon, name, chain, age, liquidity, vol24h, mcap, holders, price, Trade btn) |
| Token Detail | `app.hookify.io/token/[chain]/[addr]` | Header w/ badges, metrics grid, chart, tabs (About/Holders/Txns/Liquidity/Social), sticky Trade panel, graduation progress bar (ETH raised vs. threshold — no countdown; graduation is automatic on-chain), **Rug Check Score** panel (LP locked ✅/❌, supply distribution top-10 holders, creator holding %, insurance vault status, audit link if any) |
| Launch | `app.hookify.io/launch` | 4-step wizard, AI Copilot panel, chain selector, live fee calc, risk score, summary, share cards on success |
| Dashboard | `app.hookify.io/dashboard` | Portfolio value, my tokens, positions, activity feed |
| Rewards | `app.hookify.io/dashboard/rewards` | Claimable fees, dividends, claim/claim-all |
| Profile | `app.hookify.io/profile/[addr]` | Public creator page: launches, cumulative creator revenue. Wallet connect + social account linking (US-38/US-39) are deferred with the bot features (Phase 3/4). |

**Global requirements:** glass design system (see `hookify-design-system.md`), dark mode default. The Marketing Site uses a lightweight static nav (Home/Docs + "Launch App" CTA to `app.hookify.io`). The DApp uses a sticky glass nav (Explore/Dashboard/Create/Profile + search + network selector + Connect Wallet), keyboard `/` opens search, responsive (mobile bottom nav).

---

## 8. NON-FUNCTIONAL REQUIREMENTS

| Category | Requirement |
|----------|-------------|
| Performance | Explore page LCP < 2.5s; token page interactive < 3s; quote latency < 800ms |
| Availability | 99.9% web/API; launches unaffected by API outage (client-side calldata fallback) |
| Security | Audit before mainnet; Immunefi bounty; no upgradeable contracts; SIWE auth |
| Privacy | No email/PII collection; wallet-only identity; no analytics on wallet contents |
| Accessibility | WCAG 2.1 AA; keyboard nav; reduced-motion support |
| Compatibility | Chrome/Brave/Firefox/Safari latest-2; mobile Safari + WalletConnect |
| Data integrity | On-chain is source of truth; DB is rebuildable cache (verified by reindex job) |

---

## 9. SCOPE: MVP vs LATER

### MVP (Phase 1–2, Months 1–4)
✅ Native BC→AMM + Classic launch on **Ethereum L1 + Base L2 + Robinhood Chain** · **static on-chain anti-sniper** (1% Max Wallet cap for first 5 blocks + on-chain time-decay tax) · graduation MEV guard (1-block sell delay) · explore/token/trade pages (o1 parity) · 4-step wizard · AI Copilot (basic) · dashboard + fee claims · audit + bounty
❌ **NOT in MVP:** social launch bots (Twitter/X, Farcaster, Telegram) · $HOOK token · Arbitrum · Solana · BNB

### Phase 3 (Months 5–6)
Dividends · insurance vault · **Social Bot Launch** (Twitter/X bot, Farcaster Frame, Telegram bot — deferred from MVP; requires ERC-4337/Paymaster infra) · attention markets MVP

### Phase 4 (Months 7–9)
Solana adapter · BNB · cross-chain buys (LayerZero) · Builder Program · token-gated communities

### Phase TBD (To Be Determined)
$HOOK token (TGE, utility, buyback & burn) — deferred, timing to be determined

### Phase 5 (Months 10–12)
AI agent marketplace · institutional tier · DAO governance · mobile native app

---

## 10. OPEN QUESTIONS

| # | Question | Owner | Needed By |
|---|----------|-------|-----------|
| Q1 | $HOOK TGE timing — deferred to Phase TBD (To Be Determined); sequencing vs. Solana adapter | Product | Phase TBD |
| Q2 | ~~Insurance milestone arbitration: multisig or Kleros-style?~~ **Resolved:** milestones are on-chain verifiable (holder count, volume, liquidity, creator holdings) and verified automatically by contract/oracle. Multisig used only for edge-case disputes on borderline results. Subjective text evidence is not accepted. | Legal + Tech | Phase 3 |
| Q3 | Solana: Meteora DBC vs Raydium CPMM for graduation target? | Tech | Phase 4 start |
| Q4 | Dividend push vs pull: is lazy-claim acceptable UX for Carla's community? | Product | Phase 3 |
| Q5 | Featured slots: ETH-priced for MVP (since $HOOK is deferred to Phase TBD); revisit $HOOK pricing when token ships | Product | Phase TBD |

---

## 11. APPENDIX: ACCEPTANCE CRITERIA (Key Flows)

**AC-1 (Launch):** Given a completed wizard, when the user signs one transaction, then token + v4 pool + `UnifiedLaunchHook` are initialized atomically (BC mode active), and the token page is live < 10s after confirmation. Token is immediately visible to DEX aggregators.

**AC-2 (Graduation — Automatic):** Given `totalRaised[poolId]` reaches threshold within a swap, then in that same transaction: `isGraduated[poolId]` is set to true, hook reserve deposits as permanent LP via `PoolManager.modifyLiquidity`, `LaunchRegistry` owns the position (no `removeLiquidity` — v4 core has no ERC-721 NFTs), and native AMM pricing activates — all within one atomic `afterSwap` callback. No external `graduate()` call. No keeper. No delay window.

**AC-3 (Anti-sniper — static on-chain):** Given a launch with a 10-min window/90% start tax, when a buy occurs at t+60s, then the on-chain effective tax ≈ 81% and decays linearly to base fee by t+600s. Additionally, during the first 5 blocks after launch, any buy that would push a wallet's balance above 1% of supply reverts (static Max Wallet cap). No off-chain keeper is involved.

**AC-4 (Fees):** Given a 2% buy fee, when $1M volume occurs, then creator wallets accrue $18,500 and protocol accrues $1,500, claimable independently.

**AC-5 (Resilience):** Given API is down, when a user opens a token page, then chart/metrics show on-chain data with a "degraded mode" badge and trading still works.

**AC-6 (Bot) — ⚠️ DEFERRED, NOT MVP (Phase 3/4):** Given a valid tweet command, when the bot replies, then the intent link opens a pre-filled wizard expiring in 30 min; bot never requests keys or signatures. _This criterion applies only when the deferred Social Bot Launch feature ships in Phase 3/4._

**AC-7 (Security gate):** No mainnet deployment without published audit report and active Immunefi bounty.

---

**Maintained by:** Hookify Product Team  
**Related docs:** `architecture_1785436690346.md` · `rules_1785436690345.md` · `schema.md` · `hookify_1785436690347.md` · `hookify-design-system_1785436690347.md` · `plan.md`

