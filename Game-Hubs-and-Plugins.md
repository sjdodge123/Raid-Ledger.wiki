# Game Hubs and Plugins

A **hub** is a home page for a group of players: a World of Warcraft guild, a community around one game, or a self-hosted game server. Each hub has its own page at `/hubs/<id>` with tabs (Overview, Members, Events, …) and an Overview made of widgets that leaders can arrange. Everything a hub shows beyond the basics comes from a **plugin**, so a hub only gets game-specific tabs and widgets when that game's plugin is active.

## Hub Kinds

Every hub has a kind, and each kind is owned by one plugin:

| Kind | What it is | Owning plugin |
|------|------------|---------------|
| `game_community` | A community hub for any game | Core (always on) |
| `game_server` | A hub for a game server on your Pelican panel | Pelican Panel |
| `wow_guild` | A World of Warcraft guild hub | World of Warcraft (Blizzard) |

The **Hubs** directory only lists kinds whose plugin is active. Requests to a hub whose owning plugin is switched off are refused.

## Finding and Creating Hubs

- **Browse:** the **Hubs** menu in the top bar (the **Hubs** button in the phone bottom bar) lists your hubs and links to the full directory at `/hubs`. Old `/guilds/<id>` links redirect to `/hubs/<id>`.
- **Community hubs:** on a game's page, the **Hubs** section lists that game's hubs and offers **Start a community hub**. Pick a hub name (3–64 characters, unique for that game) and choose **Send for review**; an admin reviews it and you become its Leader once approved. Admins and operators skip review — the button reads **Create hub** and the hub goes live right away.
- **Admin review:** **Admin → Settings → General → Hubs** has Pending, Active and Archived tabs: approve or reject proposals, rename, transfer the leader, archive and restore. **Create hub** there makes an active hub directly. Operators can open this page too.
- **Game-server hubs:** after the Pelican panel syncs, bind each server to a game-server hub under **Admin → Settings → Integrations → Pelican Panel**. See [Valheim and Pelican Servers](Valheim-and-Pelican-Servers).
- **WoW guild hubs:** come from a LedgerLink guild export. See [WoW Forever Characters and LedgerLink](WoW-Forever-Characters-and-LedgerLink).

## What Each Plugin Adds

Core's widgets and tabs are available on every hub. A game plugin adds its widgets and tabs only to hubs of its own game, on any hub kind.

### Core (built in)

- **Tabs:** Overview, Members, Events, Resources, Posts.
- **Widgets:** Leader post, Discord channel, Schedule, Events, Attendance leaderboard, Gallery, Before next session (a shared note and checklist), Achievement race and Playtime (Steam).
- **Behaviours:** community hubs for any game; tagging events with the hub they belong to; member uploads to the hub Gallery; a nightly refresh of Steam achievements for game hubs.

### Valheim

- **Tabs** (Valheim hubs): Characters, Map, Materials, Planner.
- **Widgets:** Claim your character, Deaths.
- **Behaviours:** reads joins, leaves and deaths from the server log; imports characters and the map from the server; suggests character claims to players; shows one player's death pictures in the Gallery. Requires the Pelican Panel plugin.

### Pelican Panel

- **Tab:** Quick Play.
- **Widgets:** Server hours, Recent arrivals.
- **Behaviours:** game-server hubs; syncs servers from the panel and polls their status.

### World of Warcraft (Blizzard)

- **Tab:** Raids. (Progression and Loot tabs are not available yet.)
- **Widgets:** Role composition and Members summary, plus the WoW: Forever guild widgets — Class breakdown, Level progression, Role breakdown, Dungeon quests, Recent dings, Guild professions, Who's saved, Last seen, Gear readiness, Raid progress, Ready for next run.
- **Behaviours:** WoW guild hubs; character sync and raid data refresh; reading LedgerLink exports that the [Companion App](Companion-App) uploads.

### Baldur's Gate 3

- **Tab:** Campaign.
- **Widgets:** Where we are, Party, Session history.
- **Behaviours:** reads the saves players upload; thins old save history to one save per session; copies one save picture per play session into the Gallery (checked every 15 minutes); adds BG3 screenshots sent from the Companion to the Gallery; hides save pictures and screenshots while the hub's spoiler setting is on.

## The Setup Checklist

Each plugin card on **Manage Plugins** has an **Adds to hubs** list and a **Setup** checklist taken from the plugin's declaration. A summary chip reads *N steps left*, *Check setup*, *Ready* or *No setup needed*, and each step shows **Done**, **To do**, **Not set up**, **Not checked** or **Manual step**; steps the plugin works without are marked **Optional**.

Step types include: an admin setting, a server mod, a server secret, a Pelican egg or startup variable, a companion app, a Steam link, a Discord channel, or another manual step. Examples:

| Plugin | Steps |
|--------|-------|
| Core | Steam Web API key (optional); players link Steam (optional) |
| Pelican Panel | Connect your Pelican panel; bind a server to a hub |
| Valheim | A Valheim server on Pelican; install the RL Valheim Link mod; the server's mod token; a server admin joins after each game update; players link Steam |
| World of Warcraft | Battle.net API client; LedgerLink addon (players); Raid Ledger Companion (optional auto-upload) |
| Baldur's Gate 3 | Players upload their saves; bind a campaign to the hub; save pictures in the Gallery; screenshots from the Companion |

A secret step tells you *where* the value goes — the value itself is issued in Raid Ledger and never shown in the checklist. The **Apply on Pelican** button is not available yet ("Coming later").

## Active and Inactive Plugins

- While a plugin is inactive, its tabs and widgets disappear from hubs, its routes are refused and its scheduled jobs, log parsers and importers do not run.
- **Cleanup still runs.** Removing data a user withdrew (for example, unlinking Steam detaches auto-claimed Valheim characters) happens even while the plugin is off.
- **Core cannot be deactivated or uninstalled.** Its card shows **Always on**.

## Hub Roles

| Who | Can do |
|-----|--------|
| Admins and operators | Manage every hub, including Discord channel binding |
| Leader | Leads a community hub: manages members, settings and the Discord channel binding |
| Officers / editors | Edit the hub (content, layout) — but cannot rebind its Discord channel |
| In-game GM (top guild rank) | Change a WoW guild hub's crest, in addition to editors |
| Members | See members-only widgets and add pictures to the Gallery |

## Hub Gallery

The **Gallery** widget shows pictures from the hub's linked Discord channel, member uploads and plugin sources (Valheim deaths, BG3 saves and screenshots). Members use **Add picture** to upload a PNG, JPEG or WebP image up to 9 MB. Uploads are limited to 20 per member per hour by default (the `HUB_MEDIA_UPLOAD_PER_HOUR` environment variable changes it). Visitors who are not members cannot upload.

## Next Steps

- [Plugin System](Plugin-System) — install, activate and configure plugins
- [Valheim and Pelican Servers](Valheim-and-Pelican-Servers) — game-server hubs
- [WoW Forever Characters and LedgerLink](WoW-Forever-Characters-and-LedgerLink) — guild hubs from addon exports
- [Companion App](Companion-App) — automatic uploads from players' PCs
- [Channel Bindings](Channel-Bindings) — linking Discord channels
