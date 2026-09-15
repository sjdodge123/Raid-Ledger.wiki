# Plugin System

Optional integrations ship as plugins. A plugin bundles a set of capabilities (a login method, a character importer, game content, scheduled jobs, AI features), the settings it needs, and an entry in the **Integrations** sidebar where you configure it. Plugins are installed and switched on from the admin panel; anything a plugin adds stays hidden until it is active.

## Managing Plugins

1. Go to **Admin → Settings → Integrations → Manage Plugins**.
2. Each card shows the plugin's name, version, description and status.
3. **Install** registers the plugin; **Activate** turns its features on; **Deactivate** turns them off without losing settings; **Uninstall** (with a confirmation) removes it.
4. Configure credentials from the plugin's own page under **Integrations** (each active plugin adds one entry there).

While a plugin is inactive, its web features and API routes are switched off (requests are refused, not just hidden), and its scheduled jobs do not run.

## Built-in Plugins

### Discord Authentication

Discord OAuth for logging in and linking accounts. Its settings — application Client ID, Client Secret and callback URL — are managed under **Admin → Settings → Discord → Authentication** rather than a separate Integrations entry. See [Discord Bot Setup](Discord-Bot-Setup) and [Authentication](Authentication).

### World of Warcraft (Blizzard)

Battle.net API integration for World of Warcraft (retail, Classic Era, Burning Crusade Classic, Wrath Classic and the anniversary edition).

What it adds once active:

- **Character import** — on your profile, import a character from Battle.net by name, realm and region instead of typing it in; refresh it later to pull current gear and spec.
- **Realm and instance data** — realm lists for the import form, dungeon and raid lists for event setup.
- **Boss encounters and loot** — encounter and loot tables for raid instances.
- **Dungeon quests** — quest chains per instance, and a per-event quest-progress tracker for the roster.
- **Scheduled refresh** — a job that keeps boss data current (visible under **Admin → Settings → General → Scheduled Jobs**).

**Configuration:** **Admin → Settings → Integrations → Blizzard API** — enter a Battle.net Client ID and Client Secret and use **Test** to confirm they work.

### AI Features

Provider-agnostic language-model support for the app's AI features. Supported providers: Ollama (self-hosted), OpenAI, Anthropic Claude and Google Gemini; one is active at a time.

What it adds once active:

- **AI chat** — a conversational DM interface with the Discord bot (feature toggle).
- **Dynamic discovery categories** — AI-generated rows on the game browse page that an admin approves or rejects before they show (feature toggle).
- AI-assisted suggestions elsewhere in the app, such as lineup game suggestions — see [Community Lineup](Community-Lineup).

**Configuration:** **Admin → Settings → Integrations → AI Features** — pick a provider, enter its API key (or the Ollama URL), choose a model, test the connection, and switch the individual features on. Usage statistics are shown on the same page.

## For Developers

A plugin declares a manifest (id, name, version, capabilities, the settings keys it owns, the game slugs it applies to, and its Integrations entries) and implements one or more extension points: an auth provider / login method, a character-sync adapter, a content provider, a data enricher, a settings provider, or a cron registrar. Core features look adapters up from the plugin registry at runtime, so a game with no plugin simply has no character import or content.

## Next Steps

- [Discord Bot Setup](Discord-Bot-Setup) — configure the Discord integration
- [Authentication](Authentication) — login methods
- [Configuration Reference](Configuration-Reference) — all settings
