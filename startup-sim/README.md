# Startup Simulator — Founder Cockpit

A turn-based founder strategy game. You run a SaaS startup month by month: allocate
founder focus, hire (and fire) a team, set pricing, raise money, fend off competitors
and a shifting market, react to events, and try to build something valuable before the
cash runs out. Everything is one self-contained `index.html` — no backend, no build step.

## What's inside
- **Two currencies:** cash and founder focus.
- **Pricing lever** with demand elasticity (cheap = more volume/thin margin, premium = fewer/richer deals + churn risk).
- **Living market:** a drifting market index and a competitor that ramps over time.
- **Up to 3 events per month** drawn from a 71-event library (expandable — see the schema note at the top of the `EVENTS` array in `index.html`).
- **Hiring with salary negotiation** (offer below ask and they may decline) and **firing** (severance + morale hit).
- **Cofounder, cap table, fundraising, and personal net worth** — every round dilutes; net worth = your stake × valuation.
- **Month Report** dashboard + reconciling **P&L and Cash Flow** statements.
- **Product archetypes** (B2B / Prosumer / Enterprise) and Easy / Standard / Hard difficulty.
- Deterministic per seed — same seed + same choices = identical run, so scenarios are shareable.

## Deploy to Vercel (static, ~2 minutes)
1. Push this folder to a new GitHub repo.
2. On https://vercel.com → **Add New… → Project** → import the repo.
3. Framework Preset: **Other**. Build Command: **(leave empty)**. Output Directory: **`./`** (root).
4. **Deploy.** Vercel serves `index.html` directly.

Or deploy from your machine without GitHub:
```bash
npm i -g vercel
vercel        # follow prompts; accept defaults
vercel --prod # promote to production
```

## Run locally
```bash
npm run dev   # serves on http://localhost:3000 via `serve`
```
(Or just open `index.html` in a browser — it works from the file system too.)

## Saving / sharing
- Saves persist in the browser's `localStorage` (per browser / per device — not synced across people).
- Use **Save / Load** in the header. Click the **seed** in the header to copy it; share a seed so others can play the exact same starting conditions.

## Extending the event library
Open `index.html`, find `const EVENTS=[`. The block directly above it documents every
supported `trigger`, `effect`, and `requires` key. Append new event objects to the array —
no other code changes needed. New cap-table-affecting events can use `dilute` + `_holder`.

## Tech
Vanilla HTML/CSS/JS, single file. Fonts via Google Fonts CDN. Mobile-friendly layout.
