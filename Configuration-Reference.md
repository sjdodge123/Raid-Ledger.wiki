# Configuration Reference

## Environment Variables

**Every variable is optional** — the container runs with no configuration at all. Set these on the container only if you need them.

| Variable | Default | What it does |
|----------|---------|--------------|
| `ADMIN_PASSWORD` | *(random, printed once)* | The `admin@local` password **when the account is first created**. On an existing account it does nothing by itself — pair it with `RESET_PASSWORD`. |
| `RESET_PASSWORD` | `false` | Set to `true` for **one** start to reset the admin password (with `ADMIN_PASSWORD` to choose it, otherwise a new random one is printed to the log). Remove it afterwards. |
| `PORT` | `80` | The port the container listens on. Normally leave it and change the **host** side of the port mapping instead (`8080:80`). |
| `CLIENT_URL` | *(auto)* | The public URL of your instance, used in Discord embeds and OAuth redirects. Detected from incoming requests by default; set it only if you sit behind a proxy that hides the public host. |
| `DEBUG` | `false` | Verbose logging (query details, startup diagnostics, plugin internals). |
| `DISABLE_TELEMETRY` | `false` | `true` disables anonymous error reporting to the maintainers (Sentry). |

Everything else — the Discord **bot token**, Discord OAuth credentials, IGDB keys, community name, timezone, theme — is configured in the web app under **Admin Settings**, never through environment variables.

### External Database

The built-in PostgreSQL and Redis are configured automatically. Only needed if you want to use an external database:

| Variable | Default | Description |
|----------|---------|-------------|
| `DATABASE_URL` | *(internal)* | PostgreSQL connection string (`postgresql://user:password@host:port/db`) |

## Admin Settings

These settings are configured through the web admin panel at **Admin Settings**.

### General

- **Community Name** — Display name for your community
- **Default Timezone** — Timezone used for event display when users haven't set a preference

### Integrations

- **Discord → Connection** — the bot token and the bot's invite URL (configured here, not via env vars)
- **Discord OAuth** — Client ID and Client Secret for Discord login (configured here, not via env vars)
- **IGDB** — Twitch/IGDB Client ID and Secret for game catalog search (configured here, not via env vars)
- **Channel Bindings** — Manage Discord channel-to-game bindings
- **Blizzard API** — Client ID and Secret for WoW character sync (requires the wow-common plugin)

### Site Settings

- **Banner** — Optional announcement banner shown across the site
- **Theme** — Multiple built-in themes including dark gaming themes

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

Then run the application:

```bash
npm install
npm run dev
```

## Health Check

The API exposes a health check endpoint:

```
GET /api/health
```

Returns `200 OK` when the application is running and the database is connected. The container's own Docker health check probes `/api/health/live`; "unhealthy" means the API is not answering yet — read the first screen of the container log.

## Next Steps

- [Getting Started](Getting-Started) — Initial deployment
- [Discord Bot Setup](Discord-Bot-Setup) — Configure the Discord bot
- [Backup and Recovery](Backup-and-Recovery) — Database backup configuration
