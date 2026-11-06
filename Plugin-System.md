# Plugin System

Optional integrations and game support ship as plugins. A plugin bundles a set of capabilities (a login method, a character importer, game content, hub tabs and widgets, scheduled jobs, AI features), the settings it needs, and usually an entry in the **Integrations** sidebar where you configure it. Anything a plugin adds stays hidden until it is active.

## Managing Plugins

1. Go to **Admin → Settings → Integrations → Manage Plugins** (`/admin/settings/plugins`).
2. Each card shows the plugin's name, version, author, description, capabilities, supported games, its **Integrations** (each marked *Configured* or *Not Configured*), what it **Adds to hubs**, and its **Setup** checklist.
3. Use the buttons on the card:

| Status | Buttons |
|--------|---------|
| Not installed | **Install** — installs the plugin and switches it on |
| Active | **Deactivate** — switches its features off; settings are kept |
| Inactive | **Activate** or **Uninstall** (with a confirmation) |

A plugin must be deactivated before it can be uninstalled. Uninstalling deletes the settings the plugin owns.

**Core** is built in: its card shows **Always on** and has no buttons — it cannot be deactivated or uninstalled.

### While a plugin is inactive

- Its web features, hub tabs and widgets disappear, and its API routes refuse requests (not just hide them).
- Its scheduled jobs, log parsers and importers do not run.
- Cleanup of data a user withdrew (for example, unlinking an account) still runs.

### The Setup checklist

Each plugin declares what an admin or players must do before it works — an admin setting, a server mod, a server secret, a Pelican egg or startup variable, a companion app, a Steam link, a Discord channel, or a manual step. The card shows a summary (*N steps left*, *Check setup*, *Ready* or *No setup needed*) and a status per step. Secrets are described by where they go, never shown. Details per plugin: [Game Hubs and Plugins](Game-Hubs-and-Plugins#the-setup-checklist).

## Plugins

| Plugin | What it adds | Configure under |
|--------|--------------|-----------------|
| **Core** (built in) | Hub tabs and widgets every hub can use, community hubs for any game, event-to-hub tagging, Gallery uploads, nightly Steam achievement refresh | Nothing to configure; Steam cards use **Integrations → Steam** |
| **Discord Authentication** | Discord OAuth login and account linking | **Admin → Settings → Discord** (no Integrations entry) |
| **World of Warcraft (Blizzard)** | Character import and sync, realm and instance data, boss/loot and dungeon quests, WoW guild hubs, LedgerLink exports, WoW: Forever guild widgets | **Integrations → Blizzard API** |
| **AI Features** | AI chat with the Discord bot, AI discovery categories, AI-assisted suggestions | **Integrations → AI Features** |
| **Pelican Panel** | Game servers from a self-hosted Pelican panel (status and schedules, read-only), game-server hubs, server schedules on the calendar, server status on event pages | **Integrations → Pelican Panel** |
| **Valheim** | Server presence for Quick Play, character and map import, deaths, claim suggestions, Valheim hub tabs. Requires Pelican Panel | Pelican Panel server rows (mod token) |
| **Baldur's Gate 3** | Campaign snapshots and session history from uploaded saves, Campaign tab, save pictures and screenshots in the Gallery | Nothing to configure; set up per hub |

### Discord Authentication

Its Client ID, Client Secret and callback URL live under **Admin → Settings → Discord** rather than an Integrations entry. See [Discord Bot Setup](Discord-Bot-Setup) and [Authentication](Authentication).

### World of Warcraft (Blizzard)

Supports retail and the Classic flavours, including WoW: Forever. Enter a Battle.net Client ID and Client Secret under **Integrations → Blizzard API**. Once active it adds character import on your profile, realm and instance lists for events, boss encounter and loot tables, a dungeon-quest tracker for event rosters, and a scheduled refresh of raid data (see **Admin → Settings → General → Scheduled Jobs**). Guild hubs, the LedgerLink addon and Forever characters: [WoW Forever Characters and LedgerLink](WoW-Forever-Characters-and-LedgerLink).

### AI Features

Provider-agnostic: Ollama (self-hosted), OpenAI, Anthropic Claude or Google Gemini, one at a time. Pick a provider, enter its API key (or the Ollama URL), choose a model, test the connection and switch individual features on. Usage statistics are on the same page. See [Community Lineup](Community-Lineup) for AI game suggestions.

### Pelican Panel and Valheim

Connect your panel with a client API key, bind each server to a game-server hub, and add the Valheim mod for live presence, characters and the map. See [Valheim and Pelican Servers](Valheim-and-Pelican-Servers).

### Baldur's Gate 3

Players upload saves (by dragging a file onto the hub or through the [Companion App](Companion-App)) and bind them to a campaign. See [Game Hubs and Plugins](Game-Hubs-and-Plugins#baldurs-gate-3).

### Not plugins

Some integrations are part of the core app and always listed under **Integrations**: IGDB / Twitch, Steam, ITAD, Co-Optimus and Calendar Sync. See [Game Library and IGDB](Game-Library-and-IGDB) and [Calendar Sync](Calendar-Sync).

## For Developers

- **Manifests (api).** Each plugin registers a manifest with `PluginRegistryService.registerManifest(...)` from its module: id, name, version, capabilities, the settings keys it owns, its game slugs, its Integrations entries and (for hub plugins) a `hub` section. Manifests live in `api/src/plugins/<plugin>/` (AI's in `api/src/ai/`).
- **Adapters (api).** Extension points (auth provider, character sync, content provider, game-server provider, log parser, cron registrar, …) are filled with `registerAdapter(extensionPoint, gameSlug, adapter, { ownerPluginId })`. `ownerPluginId` ties the adapter to the plugin's activate/deactivate, so core skips it while the plugin is off. Routes use `@RequirePlugin(slug)` with `PluginActiveGuard`; hub routes check the hub kind's owner instead.
- **Web.** `registerPlugin(slug, badge)` returns a `PluginHandle`; every registration goes through it — `registerSlot`, `registerHubWidget`, `registerHubGameTab`, `registerHubModule`, `registerCalendarLayer`. Each plugin's `web/src/plugins/<plugin>/register.ts` is imported in `App.tsx`.
- **Hub declarations.** Every hub widget, tab and behaviour is declared under exactly one plugin in `HUB_PLUGIN_MANIFESTS` (`packages/contract/src/plugin-hub-manifests.ts`); shared ones go under `core`. Each plugin also declares its `setup` requirements (`plugin-setup-requirements.ts`) — what is needed and where it goes, never a secret value.
- **Ownership guards.** `web/src/plugins/hub-plugin-ownership.guard.test.ts` and `api/src/plugins/plugin-host/hub-ownership.guard.spec.ts` fail on any hub registration that is unowned, undeclared, or declared but never registered.

## Next Steps

- [Game Hubs and Plugins](Game-Hubs-and-Plugins) — hub kinds, tabs, widgets and roles
- [Valheim and Pelican Servers](Valheim-and-Pelican-Servers) — game-server hubs
- [WoW Forever Characters and LedgerLink](WoW-Forever-Characters-and-LedgerLink) — WoW guild hubs
- [Companion App](Companion-App) — automatic uploads
- [Calendar Sync](Calendar-Sync) — calendar integrations
- [Configuration Reference](Configuration-Reference) — all settings
