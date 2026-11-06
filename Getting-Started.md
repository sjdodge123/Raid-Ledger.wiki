# Getting Started

Everything (app, PostgreSQL, Redis) runs from **one container**. Nothing needs configuring before the first start; you only choose a port and an admin password. Three steps and you are done.

## Requirements

- Docker (Docker Compose, Portainer, Synology Container Manager and unRAID all work)
- 1 GB of RAM (2 GB recommended)
- One free host port (80 is fine on a plain server; NAS devices usually own 80 and 443, so use something like 8080)

## Step 1: Run the container

Paste this stack (Portainer → Stacks → Add stack, or `docker compose up -d`):

```yaml
services:
  raid-ledger:
    image: ghcr.io/sjdodge123/raid-ledger:main
    container_name: raid-ledger
    restart: unless-stopped
    ports:
      - "8080:80"                 # <any free host port>:80 — the container always listens on 80
    volumes:
      - raid-ledger-data:/data    # a NAMED volume — not a host folder
    environment:
      ADMIN_PASSWORD: "choose-a-real-password"   # used when the admin account is first created

volumes:
  raid-ledger-data:
```

Or, without Compose:

```bash
docker run -d --name raid-ledger --restart unless-stopped \
  -p 8080:80 -v raid-ledger-data:/data \
  -e ADMIN_PASSWORD=choose-a-real-password \
  ghcr.io/sjdodge123/raid-ledger:main
```

The first start takes about a minute (database init, migrations). The container reports **healthy** once the app answers.

Two things that matter:

- **Use a named volume** (`raid-ledger-data:/data`), not a host folder. On NAS devices a bind mount keeps the host's own ACLs, the container's `chown` does not stick, and the app user cannot write to `/data`. The container refuses to start in that state and prints `❌ FATAL: /data is not writable by the app user (uid 1001).` — see [Troubleshooting](Troubleshooting).
- **Map to container port 80.** The container always listens on 80 (`PORT` changes that); the host side is yours. `8080:8080` maps to nothing.

## Step 2: Sign in as the admin

Open `http://<your-host>:8080/login`, choose **Sign in with username instead**, and log in as **`admin@local`** with the password you set in `ADMIN_PASSWORD`.

If you did not set one, a random password was generated and printed **once**, in the first screen of the container log:

```
docker logs raid-ledger | head -80
```

```
========================================================
  INITIAL ADMIN CREDENTIALS
========================================================
  Email:    admin@local
  Password: xK9mP2vL...
========================================================
```

Lost it? Start the container **once** with `RESET_PASSWORD=true` and `ADMIN_PASSWORD=<your choice>`, log in, then remove `RESET_PASSWORD`. (`ADMIN_PASSWORD` on its own does nothing once the account exists.)

### Setup wizard

On first login you are guided through a short wizard: secure the admin account (change the password, optionally link your Discord account), name your community and pick its timezone, then a guided **Discord** step that walks you through creating the Discord app, its sign-in links, the keys and bot token, and inviting the bot. You can skip any step; **Finish later** on the Discord step takes you to the Discord admin pages.

## Step 3: Connect Discord

This lets your community sign in and powers the bot. All of it happens in the app — nothing goes in the container config. Full details: [Discord Bot Setup](Discord-Bot-Setup).

1. In the [Discord Developer Portal](https://discord.com/developers/applications) create an application. On its **Bot** tab click **Reset Token** and copy the token; under **Privileged Gateway Intents** enable **Presence**, **Server Members** and **Message Content**.
2. In Raid Ledger open **Admin → Settings → Discord → Bot**, paste the bot token, save. (The setup wizard's Discord step covers the same ground.)
3. Use the **invite URL shown on that page** to add the bot to your server (it requests exactly the permissions this version needs).
4. Open **Admin → Settings → Discord → Authentication** and follow the in-app instructions so members can sign in with Discord.

**That is the whole setup.** Members sign in with Discord; `admin@local` stays as your break-glass account.

> **Want to look around first?** Demo data can be installed (and removed) from **Admin → Settings → General → Demo Data**, so you can explore a fully populated community before wiring up Discord.

## Next Steps

- [Discord Bot Setup](Discord-Bot-Setup) — the bot, its permissions and slash commands
- [Configuration Reference](Configuration-Reference) — the (all optional) environment variables and admin settings
- [Events and Scheduling](Events-and-Scheduling) — start creating events
