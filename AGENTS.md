# AGENTS.md

## Project Overview

`clubz.fun` is a fantasy-style competition platform based on NFT price action.

Players draft NFT collections across tiers and compete based on percentage floor price movement.

## Core Product Rules

Players draft:
- 1 NFT collection from each of 6 tiers
- choose 1 Captain from Tier 1 or Tier 2

Scoring formula:

```text
points = ((currentFloorUsd - startFloorUsd) / startFloorUsd) * 100
```

Round to 2 decimals.

Captain multiplier:
- `1.5x`

Tier definitions:
- Tier 1: `$5000+`
- Tier 2: `$2500-$4999`
- Tier 3: `$1000-$2499`
- Tier 4: `$500-$999`
- Tier 5: `$150-$499`
- Tier 6: `under $150`

Eligibility rules:
- Tier 1-4 are always eligible
- Tier 5-6 require at least 1 sale in the last 24 hours

## NFT Data Architecture Rule

All NFT data must come through the provider system.

Provider entry points:
- `lib/nft/providers/index.ts`
- `lib/nft/providers/opensea-provider.ts`

Agents must **not** hardcode marketplace APIs directly into UI components.

## Performance Rules

The site must remain fast and smooth.

Agents should:
- avoid unnecessary client components
- avoid full page rerenders
- prefer server-side logic
- optimize image loading
- support large lists (250-500 collections)

## UI Design Guidelines

`clubz.fun` uses a premium dark theme.

Design principles:
- clean
- minimal
- modern
- competitive
- Web3-native

Avoid:
- clutter
- meme design
- casino style UI
- over-animation

## Animation Rules

Animations must be subtle and fast.

Allowed:
- hover transitions
- score transitions
- leaderboard movement
- refresh feedback

Avoid heavy animation libraries.

## Leaderboard Requirements

Leaderboard must support:
- rank
- team name
- score
- captain
- movement indicators

Additional widgets:
- Momentum leaderboard
- Top Pick of the Week
- Captain MVP
- Most Drafted Collections
- Underdog tracker

## Collections Page Requirements

Must support tier filtering and search.

Each collection displays:
- image
- name
- floor price
- volume
- sales
- tier
- captain eligibility

## Environment Variables Expected

- `NFT_DATA_PROVIDER`
- `OPENSEA_API_KEY`
- `OPENSEA_API_BASE_URL`

## Operating Rule For Future Agents

Agents must extend the current system and never rebuild the project from scratch.
