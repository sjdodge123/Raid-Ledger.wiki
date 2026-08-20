# Game Library and IGDB

Raid Ledger includes a built-in game catalog powered by IGDB (Internet Game Database) with over 200,000 games.

## Game Catalog

The game catalog is pre-populated with games from IGDB. Each game includes:
- **Name** — Official game title
- **Cover Art** — Game cover image
- **Genres** — Genre classifications for filtering
- **Summary** — Game description

## Browsing Games

### Web App

Navigate to the **Games** page to browse the catalog:
- **Search** — Type to filter by game name
- **Genre Filter** — Filter by genre (RPG, FPS, Strategy, etc.)
- **Game Pages** — Click a game to see its dedicated page with events and players

### Discord

Games are available via autocomplete in slash commands:
- `/event create game:` — Type to search games
- `/bind game:` — Type to search games
- `/playing game:` — Type to search games

## Game Registry

The game registry tracks which games your community actively plays. Games appear in the registry when:
- An event is created for that game
- A channel binding is configured for that game

## Game Time

Each user's profile shows their "Game Time" — a breakdown of which games they've played and how much time they've spent in events for each game.

## IGDB Integration

The IGDB catalog is included in the Docker image. No external API calls are needed for basic game lookups. The catalog includes:
- Game names and IDs
- Cover art URLs
- Genre metadata
- Platform information

## Co-Op Data (Co-Optimus)

Games can be enriched with editorial co-op facts from [Co-Optimus](https://www.co-optimus.com): max online / couch / LAN player counts, split-screen, drop-in/drop-out, campaign co-op, and combo co-op. When a game has been synced:

- The **game detail page** shows a "Co-Op Support" section — Core Features (Online / Local / LAN Play or System Link / Combo Co-Op (Local + Online)) and Co-Op Extras (Campaign Co-Op, Drop In/Drop Out, Split-Screen, Downloadable Only). Every enriched page carries a "Co-op data from Co-Optimus" credit linking to that game's Co-Optimus page.
- **Game cards** on the library page show a compact co-op badge (e.g. "👥 4 online") when the game supports online or couch co-op.
- Games Co-Optimus has been asked about but has no entry for show "No co-op support reported"; games never synced show nothing.

Setup is permission-first: enrichment is disabled until an allowlisted user-agent (granted by the Co-Optimus site owner) is entered under **Admin → Settings → Integrations → Co-Optimus**. Once configured and verified with Test, co-op data syncs weekly (or on demand from Admin → Scheduled Jobs). A separate "Show editorial prose" toggle (default off) controls whether Co-Optimus's written "The Co-Op Experience" blurb and description render on detail pages — leave it off unless prose reuse has been agreed.

## Next Steps

- [Events and Scheduling](Events-and-Scheduling) — Create events for specific games
- [Channel Bindings](Channel-Bindings) — Bind channels to games
- [Analytics and Metrics](Analytics-and-Metrics) — Game popularity metrics
