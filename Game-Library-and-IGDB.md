# Game Library and IGDB

Raid Ledger keeps a game library built from IGDB (the Internet Game
Database), enriched with live deal prices from IsThereAnyDeal, ownership and
playtime from linked Steam accounts, and co-op facts from Co-Optimus. The
library feeds events, channel bindings, the Community Lineup's Common Ground
suggestions, and the LFG board.

## The Games Page

**Games** in the top navigation opens the library.

### Discover rows

The top of the page is a set of horizontal rows built from your community's
own data:

- **Your Community Has Been Playing** — the last 14 days of Discord
  presence, Steam playtime and attended events, ranked by how many members
  played.
- **Your Community Wants to Play** — games members have hearted.
- **Most Wishlisted** — from linked Steam wishlists.
- **Trending Multiplayer**, **Highest Rated**, **Recently Released** — from
  IGDB.
- **Best Price**, **Most Played Games On Sale**, **Community Wishlisted On
  Sale** — from the stored IsThereAnyDeal prices; rows are seasonal-sale
  aware.
- Admin-curated **dynamic categories** appear above the static rows when
  approved (see [Dynamic categories](#dynamic-categories)).

### Game library

Below the rows is the full library with:

- **Search** by name.
- **Genre** pills — Adventure, Fighting, Indie, MMORPG, MOBA, RPG, Racing,
  Shooter, Simulator, Sport, Strategy.
- **Player count** — 2, 3, 4, 5+. The player-count badge on a game card is
  itself a filter.
- **Co-op** filters — Co-op campaign, Couch co-op, LAN co-op, Split-screen
  (from Co-Optimus data).
- An **LFG** chip that narrows the library to games players are looking
  for, plus a "players are looking" grid — see
  [Looking for Group](Community-Lineup#looking-for-group-lfg).

Filters live in the URL, so a filtered view can be shared. At 1024px and
up a **Filters** funnel opens an inline panel; below that a floating
**Filters** button opens them in a bottom sheet.

### Game pages

Click a game to open its page:

- **Want to Play** hearts the game (**Remove from List** takes it back).
  Games you have real playtime in are auto-hearted and labelled as such.
  A separate notification **bell** beside the heart mutes the game's
  notifications without touching the heart.
- **Price** — best current price, an **On Sale** badge and **View on
  Steam** when IsThereAnyDeal is configured.
- **Co-Op Support** — see [Co-op data](#co-op-data-co-optimus).
- **Players**, **Platforms**, **Game Modes**, **Crossplay** from IGDB.
- **Community Activity** — who played this month and who is playing right
  now.
- **Upcoming Events** for the game, **Screenshots**, **Trailers**, and
  **Live on Twitch** streams.
- The game's **Taste Profile** — the same axes as a player's profile,
  aggregated from the community's play signals (see
  [Analytics and Metrics](Analytics-and-Metrics)).
- A **Looking for group** toggle and a banner linking to the game's LFG
  group.

### Discord

Games autocomplete in slash commands: `/event create game:`,
`/bind game:`, `/playing game:` and `/lfg game:`.

Pasting a Steam store link in a channel the bot reads prompts you with
**Interested / Not Interested / Always Auto-Interest**; while a Community
Lineup is nominating it offers **Nominate** instead.

## Data Sources and Setup

All integrations live under **Admin → Settings → Integrations**. Each has an
enable toggle and a **Test** action; each background sync appears under
**Admin → Settings → General → Scheduled Jobs**, where it can be run on demand.

### IGDB / Twitch

**Enable game discovery and live stream integration.** IGDB is accessed
with Twitch developer credentials, which also power the **Live on Twitch**
section on game pages. The library is refreshed on a schedule (every six
hours) and popular games can be pulled in on demand. Games created from
other sources (Steam links, IsThereAnyDeal) are back-filled with IGDB
metadata and de-duplicated by name.

### IsThereAnyDeal

**Enable game deal tracking and price comparison via ITAD.** Game search
uses IsThereAnyDeal first and enriches results with IGDB. Prices are
stored and refreshed by a sync every four hours, so the Games page never
calls the deal API while you browse.

### Steam

**Enable Steam account linking and game library sync.** Members link Steam
from **Profile → Integrations** (and during onboarding). Linking pulls the
member's library, playtime and wishlist; **Sync** buttons on the profile
refresh them. A private Steam profile is reported as a sync error rather
than silently returning an empty library.

What Steam data feeds:

- **Owned by your group** and **Min owners** in the Community Lineup.
- **Most Wishlisted** and the on-sale discover rows.
- Auto-hearting games you actually play, and player taste profiles.
- The **Steam library** and **wishlist** sections on a member's profile.

### Co-op data (Co-Optimus)

Games can be enriched with editorial co-op facts from
[Co-Optimus](https://www.co-optimus.com): max online / couch / LAN player
counts, split-screen, drop-in/drop-out, campaign co-op, combo co-op and
downloadable-only. When a game has been synced:

- The game page shows a **Co-Op Support** section — Online Co-Op, Local
  Co-Op, LAN, Campaign Co-Op, Drop In/Drop Out, Split-Screen, Downloadable
  Only — with a "From Co-Optimus" credit linking to that game's page.
- Game cards show a compact co-op badge, and the library's co-op filters
  use the same data.
- Games Co-Optimus has been asked about but has no entry for show "Not
  Supported"; games never synced show nothing.

Setup is permission-first: enrichment stays off until an allowlisted
user-agent (granted by the Co-Optimus site owner) is entered under
**Integrations → Co-Optimus**. Once configured and verified with **Test**,
co-op data syncs weekly (under **Data Sync** in Scheduled Jobs, or on demand). A
separate "Show editorial prose" toggle (default off) controls whether
Co-Optimus's written "The Co-Op Experience" blurb renders on game pages —
leave it off unless prose reuse has been agreed.

### Dynamic categories

With an AI provider configured (**Admin → Settings → Plugins → AI**), a
weekly job proposes new discover rows from what the community is playing.
Proposals appear in the same AI panel as **Pending** cards; admins
**Approve**, **Reject**, or edit a category's title, and can **Regenerate**
on demand. Approved categories show at the top of the Games page until they
expire.

## Watched Games

**Profile → Gaming → Watched Games** lists the games you have hearted and
holds the **auto-heart** toggle: when on (Discord must be linked), games
you are seen playing are hearted for you. Hearts drive **Your Community
Wants to Play**, Common Ground suggestions and LFG player suggestions.

## Game Availability ("Game Time")

Your weekly availability — used by scheduling polls and the LFG overlap
strip — lives at **Profile → Gaming → Game Time**. It is described under
[Events and Scheduling](Events-and-Scheduling).

## Next Steps

- [Events and Scheduling](Events-and-Scheduling) — Create events for specific games
- [Channel Bindings](Channel-Bindings) — Bind channels to games
- [Community Lineup](Community-Lineup) — Common Ground suggestions and the LFG board
- [Analytics and Metrics](Analytics-and-Metrics) — Taste profiles and community insights
