# Troubleshooting

Common issues and solutions for Raid Ledger.

## Startup Issues

**Check the logs first — the FIRST screen, not the last:**
```bash
docker logs raid-ledger | head -100
```
A crash loop repeats the same restart noise forever; the real cause is printed once at the top.

### `❌ FATAL: /data is not writable by the app user (uid 1001).`

You mounted a host folder (for example `/volume1/docker/raid-ledger:/data`). NAS permission systems keep their own ACLs there, the container's `chown` does not stick, and rather than crash-loop the container stops with this line. Switch to a named volume (`-v raid-ledger-data:/data`), or make the folder writable with `chmod -R a+rwX /path/to/folder`, and start it again.

### The container is "unhealthy"

The app is not answering `/api/health/live` yet. Wait a minute on first start (database init + migrations), then read the first screen of the log for the cause.

### The page never loads

Check the port mapping: the container listens on **80**, so the mapping must be `<host port>:80` (for example `8080:80`). `8080:8080` maps to nothing.

### "driver failed programming external connectivity" / port already allocated

Something on the host already owns that port (on a Synology, DSM owns 80 and 443). Pick another host port, for example `8080:80`.

### Lost Admin Password

Start the container **once** with `RESET_PASSWORD=true` and `ADMIN_PASSWORD=<your choice>`, log in, then remove `RESET_PASSWORD`:

```bash
docker run -d --name raid-ledger -p 8080:80 -v raid-ledger-data:/data \
  -e RESET_PASSWORD=true -e ADMIN_PASSWORD=newpassword \
  ghcr.io/sjdodge123/raid-ledger:main
```

`ADMIN_PASSWORD` on its own does nothing once the account exists. Every start after the first prints a reminder of this recipe in the log.

## Discord Bot Issues

### Slash Commands Not Appearing

- Discord can take up to 1 hour to propagate new slash commands
- Restart the container to re-register commands
- Verify the bot token is saved under **Admin → Settings → Discord → Bot**
- Check that members have Discord's **Use Application Commands** permission in that channel (a server or channel permission for people; the bot does not request it)

### Bot Not Responding

- Check that the bot is showing as online in your Discord server
- Verify the bot token is correct
- Check container logs for Discord connection errors
- Ensure the **Presence Intent** and **Server Members Intent** are enabled in the Discord Developer Portal

### Rich Presence Not Detected

- The user must have Discord Rich Presence enabled (User Settings > Activity Privacy)
- Some games don't support Rich Presence — use `/playing` as a manual fallback
- The bot requires the **Presence Intent** to be enabled

### Event Announcements Not Posting

- Check that a [channel binding](Channel-Bindings) exists for the target channel
- Verify the bot has **Send Messages** and **Embed Links** permissions in the channel
- Check if the event's game matches the binding's game filter

## Database Issues

### Database Connection Errors

The built-in PostgreSQL starts automatically. If you see connection errors:
- Wait a few seconds — the database may still be initializing
- Check available disk space — PostgreSQL needs space for WAL files
- Review logs for PostgreSQL-specific errors

### Data Not Persisting After Restart

Ensure you're using a named Docker volume:

```bash
docker run -d --name raid-ledger -p 8080:80 -v raid-ledger-data:/data ghcr.io/sjdodge123/raid-ledger:main
```

Without a named volume, data is stored in an anonymous volume that may be lost.

## Performance Issues

### Slow Page Loads

- Enable `DEBUG=true` to see query timing in the logs
- Check available memory — the container runs PostgreSQL, Redis, and the Node.js application
- Ensure the host machine has sufficient resources (recommended: 2+ GB RAM)

## Health Check

Use the health check endpoint to verify the application is running:

```bash
curl http://localhost:8080/api/health
```

Returns `200 OK` when healthy.

## Debug Mode

Enable verbose logging for troubleshooting:

```bash
docker run -d --name raid-ledger -p 8080:80 -v raid-ledger-data:/data -e DEBUG=true ghcr.io/sjdodge123/raid-ledger:main
```

Debug mode outputs:
- Query details and timing
- Startup diagnostics
- Plugin internals
- Discord bot event logs

## Getting Help

- [GitHub Issues](https://github.com/sjdodge123/Raid-Ledger/issues) — Report bugs or request features
- [Configuration Reference](Configuration-Reference) — All environment variables
- [Getting Started](Getting-Started) — Initial setup guide
