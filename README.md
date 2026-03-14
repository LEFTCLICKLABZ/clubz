# clubz.fun

Premium fantasy competition for NFT floor-price action, built with Next.js 15, App Router, TypeScript, and Tailwind CSS.

## Setup

1. Install Node.js 20+.
2. Install dependencies:

```bash
npm install
```

3. Start the development server:

```bash
npm run dev
```

4. Open [http://localhost:3000](http://localhost:3000).

## Current phase

This phase upgrades the original MVP in place with:

- premium dark branding across the app
- a reusable `clubz.fun` logo system
- a provider-based NFT data architecture
- a contest lifecycle with `UPCOMING`, `OPEN`, `LOCKED`, and `FINISHED` states
- contest snapshot scoring
- live refresh on load, every 5 minutes, and on demand
- graceful refresh fallback and last-updated state
- a dedicated leaderboard hub with momentum and ownership widgets
- a dedicated collections browser with tier filters and search
- a season standings page layered on top of weekly contests
- a shareable team social card endpoint for X/Twitter-style posting

## Environment variables for real providers later

The app currently defaults to the mock provider.

To plug in OpenSea later, add:

```bash
NFT_DATA_PROVIDER=opensea
OPENSEA_API_KEY=your_key_here
OPENSEA_API_BASE_URL=https://api.opensea.io/api/v2
```

## Core game rules

- Draft 1 NFT collection from each of 6 tiers
- Choose 1 captain from Tier 1 or Tier 2 only
- Points = `((currentFloorUsd - startFloorUsd) / startFloorUsd) * 100`
- Round scores to 2 decimals
- Captain score gets a 1.5x multiplier
- Tier 5 and Tier 6 collections must have at least 1 sale in the last 24 hours

## Project structure

```text
app/
  page.tsx                    Landing page
  collections/page.tsx        Collections browser route
  draft/page.tsx              Draft route
  live/page.tsx               Live contest route
  leaderboard/page.tsx        Leaderboard route
  season/page.tsx             Season standings route
  results/page.tsx            Final results route
  api/contest/live/route.ts   Live refresh endpoint
  api/share/team/route.tsx    Social share card image endpoint

components/
  brand/clubz-logo.tsx        Reusable logo system
  collections/                Collections browser UI
  draft/                      Draft UI and interaction
  leaderboard/                Leaderboard and analytics widgets
  live/                       Live dashboard UI
  results/                    Final results UI
  share/                      Share-card controls
  ui/                         Shared theme primitives

data/
  mock-collections.ts         Seed collections, draft defaults, contest entries
  mock-season.ts              Seed weekly season finishes and point awards

hooks/
  use-live-contest.ts         Client refresh hook for live contest data with previous snapshot tracking

lib/
  contest/                    Lifecycle, snapshot, feed, analytics, and roster utilities
  nft/                        Provider layer, tier rules, temporary repository
  season/                     Season standings and rank movement utilities
  draft-state.ts              Local draft persistence helpers
  scoring.ts                  Reusable score utilities
  types.ts                    Shared domain models
```

## Where to plug in real OpenSea credentials later

- Provider selection happens in [lib/nft/providers/index.ts](C:/Users/mitch/Downloads/noids-battle-v2-10of10/clubz/lib/nft/providers/index.ts)
- OpenSea request scaffolding lives in [lib/nft/providers/opensea-provider.ts](C:/Users/mitch/Downloads/noids-battle-v2-10of10/clubz/lib/nft/providers/opensea-provider.ts)
- Example local env keys live in [.env.example](C:/Users/mitch/Downloads/noids-battle-v2-10of10/clubz/.env.example)
- The live contest endpoint uses the provider-backed feed from [app/api/contest/live/route.ts](C:/Users/mitch/Downloads/noids-battle-v2-10of10/clubz/app/api/contest/live/route.ts)

## Temporary persistence model

- Collection market data is stored in a temporary in-memory repository
- Contest snapshot baselines are stored separately from current market data
- Contest lifecycle and seasonal standings are still computed from mock/server memory state
- Local user drafts still persist in browser storage
- This keeps the app easy to migrate to Postgres or Supabase later

## Next steps for production ingestion

1. Replace the in-memory repository in [lib/nft/repository.ts](C:/Users/mitch/Downloads/noids-battle-v2-10of10/clubz/lib/nft/repository.ts) with Postgres or Supabase-backed persistence.
2. Implement real OpenSea collection and stats mapping in [lib/nft/providers/opensea-provider.ts](C:/Users/mitch/Downloads/noids-battle-v2-10of10/clubz/lib/nft/providers/opensea-provider.ts).
3. Add a scheduled sync job that imports the top 250 to 500 collections on a cadence and persists them outside memory.
4. Persist weekly contest snapshots at lock time instead of creating them in memory.
5. Store user entries, lineups, leaderboard movement history, and ownership snapshots in the database.
6. Replace local-only share card query params with a persisted contest-entry share token.
7. Add auth and wallet identity once contest state and ingestion are production-ready.
