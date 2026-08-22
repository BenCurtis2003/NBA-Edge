# NBA Edge

An autonomous decision engine that estimates true event probabilities from a noisy, biased market signal, then sizes positions against that estimate under uncertainty.

It runs unattended on a cron schedule, places and settles simulated bets against live NBA markets, and tracks a running bankroll. No login, no user input, no manual intervention — every visitor sees the same live portfolio.

**Live:** https://nba-edge.vercel.app

---

## The problem

Sportsbook odds are a probability estimate wrapped in two distortions:

1. **Vig** — books quote both sides at a margin, so raw implied probabilities sum to more than 100%.
2. **Disagreement** — books disagree with each other, and some are meaningfully sharper than others.

Naively converting odds to probability and betting anything that looks positive is how you lose money slowly. The engine's job is to strip the bias out of the signal, decide how much to trust what remains, and only then act.

---

## How it estimates probability

**De-vigging.** `noVigProb()` normalizes both sides of a market to remove the book's margin and recover an implied fair probability.

**Weighted consensus.** Books are not equal evidence. Pinnacle, BetRivers, and LowVig are weighted `3x`; retail books (DraftKings, FanDuel, BetMGM, Caesars) weighted `1x`. The consensus is a sharpness-weighted average rather than a flat mean.

**Market dispersion as a confidence signal.** `marketIQR()` measures the interquartile spread of lines across all books and labels the market `SHARP` (< 2pp), `SOFT` (2–5pp), or `WIDE` (> 5pp). Tight agreement means an efficient market and a trustworthy estimate; wide disagreement means either genuine opportunity or a stale line, and is treated with suspicion.

**Closing line value.** `clvScore()` compares the entry price to where the market settles — the standard check on whether an edge was real or imagined.

**Ensemble.** `ensembleScore()` combines conviction, raw edge, market dispersion, and CLV into a single confidence number rather than trusting any one input.

---

## How it sizes decisions

Fractional Kelly, with the fraction itself conditioned on confidence:

```js
dynamicKellyFraction(convictionScore, edge)
  base 0.20
  + 0.10 if conviction >= 80,  + 0.05 if >= 70
  + 0.05 if edge >= 6%,        + 0.02 if >= 4%
  capped at 0.35
```

Entry is gated on multiple independent thresholds, all of which must clear:

| Gate | Threshold | Why |
|---|---|---|
| Standard EV edge | 3.5% | Below this, estimation error dominates |
| Longshot edge (> +125) | 7% | Higher variance demands a wider margin |
| Conviction score | 70 | Model-side agreement, independent of price |
| Min payout ratio | 10% | Blocks anything worse than roughly -1000 |
| Min EV payout ratio | 15% | A tiny edge on a huge favorite is not worth the capital |

Exit uses a 3.5% buffer (`getAtOrBetter`) so a position is abandoned once the edge decays below the entry bar, rather than held out of inertia.

---

## Signals beyond price

- **Conviction plays** (`buildConvictionPlays`) — team statistics, injury reports, and rest-day data from ESPN, scored independently of market price so that model and market can be compared rather than conflated.
- **Player props** (`lib/props.js`) — per-player stat-line projections built from season averages and last-5 form, adjusted by opponent defensive stats, then compared against prop markets.
- **Prediction markets** (`fetchKalshiOdds`, `mergeKalshiIntoGames`) — Kalshi contracts merged into the same consensus as a non-sportsbook source of evidence.

---

## Architecture

```
GitHub Actions (*/8 min)  ─┐
Vercel Cron (4x daily)    ─┴─→ /api/cron/run-engine
                                 · fetch live odds        (The Odds API)
                                 · fetch context          (ESPN, Kalshi, BDL)
                                 · de-vig + score + gate
                                 · place qualifying bets
                                 · write state ──────────┐
                                                          │
                              /api/cron/resolve-bets      │  Upstash Redis
                                 · fetch final scores     │  (shared KV)
                                 · settle pending bets    │
                                 · update bankroll ───────┘
                                                          │
              every visitor → /api/portfolio ─────────────┘
                                 · same live state for everyone
                                 · refreshes on a 60s interval
```

**Stack:** Next.js 14, React 18, Recharts, Upstash Redis, deployed on Vercel.

Two independent schedulers run the engine — Vercel Cron for fixed daily slots aligned to tip-off windows, and a GitHub Actions workflow every 8 minutes for continuous line monitoring. Cron endpoints are authenticated with a bearer secret so they cannot be triggered by arbitrary traffic.

State lives entirely in shared KV. There is no per-user state and no client-side persistence, which is what allows every visitor to see one consistent, continuously updating portfolio.

---

## Layout

```
lib/engine.js       core loop: de-vig, consensus, scoring, gating, sizing, settlement
lib/props.js        player projections and prop-market EV
lib/odds-keys.js    odds provider client and quota handling
lib/store.js        KV persistence
lib/discord.js      bet notifications
pages/api/cron/     run-engine, resolve-bets
pages/api/admin/    manual correction endpoints (patch, unresolve, reset)
pages/api/debug-*   per-integration introspection
```

---

## Running locally

```bash
cp .env.example .env.local     # fill in your own keys
npm install
npm run dev
```

Requires an [Odds API](https://the-odds-api.com) key (free tier: 500 requests/month) and an Upstash Redis instance. See `DEPLOY.md` for full deployment setup.

---

## Notes

Simulated bankroll only — the engine places no real wagers. Built as an exercise in probability estimation from noisy sources, decision-making under uncertainty, and running an unattended system that has to keep working without supervision.
