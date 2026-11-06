# Raid Ledger

A unified dashboard for gaming communities — plan raids and events, track schedules and attendance, and boost engagement.

## Quick Start

```bash
docker run -d --name raid-ledger --restart unless-stopped \
  -p 8080:80 -v raid-ledger-data:/data \
  -e ADMIN_PASSWORD=choose-a-real-password \
  ghcr.io/sjdodge123/raid-ledger:main
```

Then open `http://<your-host>:8080/login`, choose **Sign in with username instead**, and log in as `admin@local` with that password. Three required steps in total — see [Getting Started](Getting-Started).

## Documentation

### Setup
- [Getting Started](Getting-Started) — Deploy and first login
- [Discord Bot Setup](Discord-Bot-Setup) — Connect the Discord bot
- [Channel Bindings](Channel-Bindings) — Bind channels to games and events
- [Configuration Reference](Configuration-Reference) — Environment variables and admin settings

### Features
- [Ad-Hoc Voice Events](Ad-Hoc-Voice-Events) — Spontaneous voice channel events
- [Community Lineup](Community-Lineup) — Nominate, vote, and decide what to play next
- [Events and Scheduling](Events-and-Scheduling) — Create and manage events
- [Game Library and IGDB](Game-Library-and-IGDB) — Browse 200,000+ games
- [Roster Management](Roster-Management) — Role assignments and PUG invites
- [Analytics and Metrics](Analytics-and-Metrics) — Track community engagement
- [Notifications and Reminders](Notifications-and-Reminders) — Automated alerts
- [Plugin System](Plugin-System) — Install, activate and configure plugins
- [Game Hubs and Plugins](Game-Hubs-and-Plugins) — Hub pages for guilds, communities and game servers
- [Valheim and Pelican Servers](Valheim-and-Pelican-Servers) — Game-server hubs and the Valheim plugin
- [WoW Forever Characters and LedgerLink](WoW-Forever-Characters-and-LedgerLink) — Character sheets from the LedgerLink addon
- [Companion App](Companion-App) — Desktop app that uploads addon exports, saves and screenshots
- [Calendar Sync](Calendar-Sync) — Busy time, sign-ups and a subscribe link for your calendar
- [Authentication](Authentication) — Login methods and Discord OAuth

### Operations
- [Backup and Recovery](Backup-and-Recovery) — Database backups and restore
- [Updating](Updating) — Update to the latest version
- [Troubleshooting](Troubleshooting) — Common issues and solutions

### Reference
- [API Reference](API-Reference) — REST API endpoints

## Links

- [GitHub Repository](https://github.com/sjdodge123/Raid-Ledger)
- [Marketing Site](https://sjdodge123.github.io/Raid-Ledger/)
- [Issue Tracker](https://github.com/sjdodge123/Raid-Ledger/issues)
