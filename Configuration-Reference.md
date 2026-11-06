# Configuration Reference

Raid Ledger is configured in two places:

- **Environment variables** on the container. You rarely need these.
- **Admin Settings** in the web app. Credentials, integrations and community options all live here.

## Environment Variables

**Every variable is optional.** The all-in-one container runs with no configuration at all:

- The database and Redis connections are built in.
- `JWT_SECRET` is generated on first start and saved to the `/data` volume.
- The CORS origin is derived automatically.

Set the variables below only when you need them.

### Core

| Variable | Default | What it does |
|----------|---------|--------------|
| `ADMIN_PASSWORD` | *(random, printed once)* | The `admin@local` password **when the account is first created**. On an existing account it does nothing by itself; pair it with `RESET_PASSWORD`. |
| `RESET_PASSWORD` | `false` | Set to `true` for **one** start to reset the admin password. With `ADMIN_PASSWORD` set, that becomes the new password; otherwise a new random one is printed to the log. Remove the variable afterwards. |
| `PORT` | `80` | The port nginx listens on inside the container. Normally you leave it alone and change the **host** side of the port mapping instead (`8080:80`). |
| `CLIENT_URL` | *(auto)* | Your instance's public URL, used in Discord embeds, OAuth redirects and calendar feed links. By default it is detected from incoming requests. Set it only if a proxy hides the public host. |
| `JWT_SECRET` | *(generated, kept in `/data/.jwt_secret`)* | Signs sessions and derives the key that encrypts stored settings. Leave it unset unless you are moving an install. A known insecure default stops the container at startup. |

### Reverse Proxy and Security

| Variable | Default | What it does |
|----------|---------|--------------|
| `CORS_ORIGIN` | *(auto-derived)* | `auto` means same-origin only: a browser request is allowed when its Origin hostname matches the request's Host. An explicit URL allows only that origin. If it's unset, the all-in-one image uses a detected platform public URL when it finds one, and `auto` otherwise. |
| `CORS_AUTO_MODE` | `enforce` | With `CORS_ORIGIN=auto`, `report` logs would-be rejections instead of blocking them. It's a rollback switch for unusual proxies. |
| `AUTH_ORIGIN_GUARD` | `enforce` | Origin check on the sign-in refresh and logout calls. `report` only logs. Use it if a proxy rewrites the Host header. |
| `TRUST_PROXY` | `loopback, linklocal, uniquelocal` | Which `X-Forwarded-For` hops are trusted when finding a visitor's IP for rate limits. Setting it **replaces** the default, so keep those three in the list. Don't use `true` on the internet. An invalid value stops the API at startup. |

### Logging and Telemetry

| Variable | Default | What it does |
|----------|---------|--------------|
| `LOG_LEVEL` | `log` | Server log threshold: `error`, `warn`, `log`, `debug` or `verbose`. |
| `DEBUG` | `false` | Turns on performance (`[PERF]`) log lines. If `LOG_LEVEL` is unset, it also raises the threshold to `debug`. |
| `ENABLE_TELEMETRY` | *(on)* | Anonymous error reporting to the maintainers. Set it to `false` to opt out. |
| `DISABLE_TELEMETRY` | `false` | `true` forces telemetry off and wins over `ENABLE_TELEMETRY`. |
| `MEMORY_RESTART_THRESHOLD_MB` | *(off)* | Warns when the API's memory use passes this many MB. |

### Limits and Storage

| Variable | Default | What it does |
|----------|---------|--------------|
| `HUB_MEDIA_MAX_BYTES_PER_HUB` | 2 GiB | Storage cap for one hub's media. |
| `HUB_MEDIA_INGEST_CONCURRENCY` | `2` | Media encodes that run at once. |
| `HUB_MEDIA_INGEST_QUEUE_MAX` | `50` | Media jobs that can wait in the queue. |
| `GUILD_CREST_UPLOAD_PER_HOUR` | `10` | Crest uploads each member may make per hour. |
| `COMPANION_BLOB_QUOTA_BYTES_PER_USER` | 64 MiB | Companion app upload quota per member. |
| `COMPANION_BLOB_TOTAL_MAX_BYTES` | 10 GiB | Total companion upload storage. |
| `COMPANION_MIN_APP_VERSION` | `0.0.0` | Oldest companion app version the server accepts. |
| `RECRUITMENT_SHORT_NOTICE_HOURS` | `12` | Recruitment reminders are skipped for events created less than this many hours before they start. |
| `DISCORD_API_TIMEOUT_MS` | `5000` | Timeout for some Discord API calls. |
| `VALHEIM_DEATH_POST_WINDOW_SEC` | `120` | Valheim plugin: the window for matching a death screenshot to its post. |
| `VALHEIM_MAP_MASK_CACHE_MB` | `64` | Valheim plugin: memory budget for the map cache. |

### External Database

The built-in PostgreSQL and Redis are set up automatically. You need these only if you run your own:

| Variable | Default | Description |
|----------|---------|-------------|
| `DATABASE_URL` | *(internal)* | PostgreSQL connection string (`postgresql://user:password@host:port/db`) |
| `REDIS_URL` | *(internal socket)* | Redis connection URL |
| `DB_POOL_MAX` | `10` | Database connection pool size |

`DEMO_MODE` exists for development and testing only: it turns on fixture endpoints and demo data tools. Leave it unset in production.

Everything else is configured under **Admin Settings**, never through environment variables. That includes the Discord bot token, Discord OAuth, IGDB, Steam and calendar credentials, the community name, timezone and theme.

## Admin Settings

The **Admin Settings** sidebar has three sections. Credentials you enter are stored encrypted, and the pages only show whether a secret is set.

### General

| Page | What you set there |
|------|--------------------|
| **Site Settings** | Default Timezone; Session Length; branding (community name, privacy contact email); Community Insights thresholds; re-run the Setup Wizard |
| **User Management** | Member roles |
| **Demo Data** | Sample-data tools (self-hosted installs only) |
| **Hubs** | Hub management. Operators can also open this page. |
| **Scheduled Jobs** | The background jobs and their schedules |
| **Backups** | Database backups. See [Backup and Recovery](Backup-and-Recovery). |
| **Logs** | Container logs |

### Discord

This section appears while the Discord plugin is active. See [Discord Bot Setup](Discord-Bot-Setup).

| Page | What you set there |
|------|--------------------|
| **Overview** | Status at a glance |
| **Authentication** | Discord OAuth Client ID and Secret for "Sign in with Discord" |
| **Bot** | Bot token and connection |
| **Channels** | Default channels and game channel bindings. See [Channel Bindings](Channel-Bindings). Shown once the bot is connected. |
| **Channel automation** | Automatic creation and archiving of game channels |
| **Features** | Quick Play events, Voice attendance, Ephemeral Voice Channels, LFG board, Weekly digest, Game roles, Join post. Shown once the bot is connected. |

### Integrations

| Page | What you set there |
|------|--------------------|
| **IGDB / Twitch** | Client ID and Secret for game search. See [Game Library and IGDB](Game-Library-and-IGDB). |
| **Steam** | Steam Web API key |
| **ITAD** | IsThereAnyDeal API key |
| **Co-Optimus** | Co-op data source (self-hosted installs only) |
| **Calendar Sync** | On/off switch plus Google and Microsoft OAuth clients. See [Calendar Sync](Calendar-Sync). |
| *Plugin pages* | One page per integration of each **active** plugin, labelled with the plugin's name (see below) |
| **Manage Plugins** | Install, activate and deactivate plugins. See [Plugin System](Plugin-System). |

### Plugin Settings

A plugin's settings appear under **Integrations** only while that plugin is active:

- **Blizzard API** (World of Warcraft plugin): Battle.net Client ID and Secret for character sync. See [WoW: Forever Characters and LedgerLink](WoW-Forever-Characters-and-LedgerLink).
- **Pelican Panel**: the game-server panel URL and client API key. See [Valheim and Pelican Servers](Valheim-and-Pelican-Servers).
- **AI Features**: the AI provider, model, API keys and the AI feature switches.

For hub widgets and each plugin's setup checklist, see [Game Hubs and Plugins](Game-Hubs-and-Plugins). For the desktop companion, see [Companion App](Companion-App).

## Docker Compose (Development)

For local development with separate services:

```yaml
services:
  postgres:
    image: postgres:latest
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
      POSTGRES_DB: raid_ledger
    ports:
      - "5432:5432"

  redis:
    image: redis:latest
    ports:
      - "6379:6379"
```

Then copy `.env.example` to `.env` and run:

```bash
npm install
npm run dev
```

## Health Check

```
GET /api/health
```

Returns `200 OK` when the application is running and the database is connected. The container's own Docker health check probes `/api/health/live`. "Unhealthy" means the API isn't answering yet, so read the first screen of the container log.

## Next Steps

- [Getting Started](Getting-Started): initial deployment
- [Discord Bot Setup](Discord-Bot-Setup): configure the Discord bot
- [Calendar Sync](Calendar-Sync): turn on calendar integration
- [Plugin System](Plugin-System): plugins and their settings
- [Backup and Recovery](Backup-and-Recovery): database backup configuration
