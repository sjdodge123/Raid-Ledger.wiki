# Valheim and Pelican Servers

Raid Ledger can show the game servers you run on a self-hosted [Pelican](https://pelican.dev) panel: live status, server hours on the calendar, a community hub per server, and Quick Play when people join. The **Valheim** plugin builds on that with characters, a shared map, chest materials, a crafting planner and death tracking, fed by the **RL Valheim Link** server mod.

Both are plugins. Neither is installed automatically — install them from **Admin → Settings → Integrations → Manage Plugins**. Valheim needs Pelican installed first.

## Pelican: What It Does (and Doesn't)

The Pelican plugin is **read-only**. It reads servers, their power state and their schedules from the panel. Raid Ledger has **no Start / Stop / Restart controls** — power actions and schedules are managed in Pelican itself.

| Job | Runs |
|-----|------|
| Server sync (server list, schedules) | Every 15 minutes, or on **Sync now** |
| Status poll | Every 2 minutes |
| Server-hub "still online" touch | Every 10 minutes |

A status older than three missed polls shows as **Unknown**.

## Connecting a Pelican Panel

1. In Pelican, create a dedicated user for Raid Ledger.
2. On each server you want shown, open **Users → Invite** and add that user as a **subuser** with **Schedule: Read only**, **Control: nothing** (no Console, Start, Stop or Restart), and everything else unchecked.
3. Signed in as that user, open **Account → API Keys** and create a **client** key (starts with `pacc_` — not an application key). Set its **Allowed IPs** to your Raid Ledger host.
4. In Raid Ledger open **Admin → Settings → Integrations → Pelican Panel**, enter the **Panel URL** and **Client API key**, save, then choose **Test Connection**.

The key is stored encrypted and is write-only — it is never shown again. Uninstalling the plugin removes both settings.

## The Servers Table

After the first sync (or **Sync now**), the **Servers** section lists every server the subuser can see:

| Column | What it does |
|--------|--------------|
| **Server** | The panel name (admins see it unredacted). "Missing from panel" marks a server that left the panel. |
| **Status** | Running / Starting / Stopping / Offline / Suspended / Unknown. |
| **Game** | Map the server to a game in your library. Only servers with a game and **Show on calendar** on get status checks. |
| **Timezone** | The server's own timezone for day-based stats (Valheim skill trends, death times). Empty = **Community default**. |
| **Show on calendar** | Adds the server's schedules to the calendar. |
| **Detect Quick Play** | Reads the server console to see who is playing. Needs the game's plugin (e.g. Valheim). |
| **Community hub** | Makes the server a game-server hub (needs a game). Shows **Open hub** once on, or **Hidden** if the hub is hidden. |
| **Last synced** | When the server was last read from the panel. |
| **Mod link** | Valheim only — see [RL Valheim Link](#rl-valheim-link-server-mod). |

## Server Schedules and Hours

Schedules from the panel are always projected in **UTC**. Start/stop schedules become server-hour bands and restarts/backups become markers on the calendar's Month and Schedule views; members can toggle them with the **Server schedules** filter. A start-only schedule still counts as "online from" a time.

The **Server hours** widget on a server hub collapses the week into readable hours and says what's happening now — e.g. **Online now**, **Offline · usually up until …**, or **Online now · outside its usual hours** with the next scheduled start. Events tied to a server also show a live status chip.

## Member-Facing Redaction

Panel names are admin-typed and may contain an address. Everywhere members see a server or schedule name, Raid Ledger strips IPv4/IPv6 addresses, URLs, `host:port`, UUIDs and 8-hex ids. If nothing is left, the server shows as `Server <id>` and a schedule falls back to its effect (**Restart**, **Stop**, **Server online**, **Backup**…). A suspended server shows to members as offline. Members never see the panel URL or connection details.

## Game-Server Hubs

Turning on **Community hub** gives the server its own hub, with:

- **Header** — game icon, status chip and **N online**, plus "· N not linked yet" when online players have no claimed character.
- **Join / Leave** — members join explicitly (**Join**, then **Joined · Leave** with a confirm). Anyone seen on the server is also a member for 90 days after their last sighting; Leave sticks until they next arrive.
- **Members** — Player, Character, Online now, Last seen. Visitors see "Join to see who plays here".
- **Widgets** — **Server hours** and **Recent arrivals**.
- **Quick Play tab** — past and live ("Live now") Quick Play sessions on this server.

Admins can hide a hub with **Hide this hub** in the hub's settings. A hidden hub returns "not found" to members; staff still get Quick Play, Join and Leave.

## Quick Play from Server Presence

With **Detect Quick Play** on, Raid Ledger follows the server console and starts a Quick Play (ad-hoc event) once enough players are on — by default **2**, or the game's voice-channel binding's minimum if one exists. Server players and a bound voice channel share one Quick Play per game. Raw console lines are never stored (they can contain the server password); only join/leave/death events are kept.

## Valheim Plugin

Valheim adds, on hubs whose server is mapped to Valheim:

| Tab / widget | What members get |
|--------------|------------------|
| **Characters** | Every character seen on the server, owner status (Unclaimed / Claimed / Assigned by an admin), an **Unclaimed only** toggle, and a character page with gear, skills (with "+N over 3 sessions" trends), trophies and owner history. |
| **Map** | Pannable, zoomable world map masked to what *you* have explored, optional cartography-table layer, pins with a filter panel (types, **This character** / **Everyone** / **Choose players**, label search), **Scanned portals**, **Chests** and death pins. |
| **Materials** | **Shared chest totals** across the server with daily trend chips and bases; your own **Personal chests** for characters you've claimed. Admins and operators also see personal chests. |
| **Planner** | Pick items or pieces to build a **Shopping list** — full requirement tree, upgrade-station steps, source picker, netted against chest stock. **Hide undiscovered** / "Not discovered yet" hide recipes nobody on the server has found. |
| **Claim your character** widget | A dismissible banner nudging players to claim. |
| **Deaths** widget | Top players by deaths; the name opens their character page, the count opens their death pins, "+N" opens their death pictures. |

Server-wide layers (Deaths widget, death pins, other players' pins) are for hub members and staff only. SteamIDs are never shown to members.

### Log Parsing

The Valheim plugin reads the Pelican console for joins, leaves and deaths (vanilla log lines only; mod chatter is ignored). Death times use the server's timezone, then the community default, then UTC.

### Character Claims and Suggestions

- **Automatic** — players who link Steam on their profile get their characters matched automatically.
- **Manual** — **Claim this character** on a character page (one-step confirm; "Someone claimed this first" if beaten to it). Admins can assign owners.
- **Suggestions** — every 5 minutes Raid Ledger looks for unclaimed characters playing now whose name looks like a member's, or who are on while that member is in the hub's voice channel, and DMs a suggestion ("Is *name* yours?"). Throttled per user and per character; nothing is sent while the plugin is inactive.

### Death Pictures in the Gallery

If your server runs a screenshot mod that posts to a Discord channel linked to the hub, its "*name* met their demise!" posts become hub **Gallery** pictures linked to that death; "captured this screenshot!" posts become plain pictures. Deleting the post removes a death that was only inferred from it.

## RL Valheim Link Server Mod

A BepInEx server mod ([rl-valheim-link](https://github.com/Raid-Ledger-Plugins/rl-valheim-link)) that uploads characters, the map and pins, the item catalogue, chest contents, recipes, scanned portals and death history to Raid Ledger.

**Pairing:** in **Pelican Panel → Servers**, choose **Generate token** in the Valheim server's **Mod link** cell (disabled until the server is mapped to Valheim). The token is shown once; copy the config block (`BaseUrl`, `ServerId`, `ServerToken`) into `BepInEx/config/RaidLedger.ValheimLink.cfg` under `[RaidLedger]` and restart the server. The mod sends it as a bearer token. **Rotate token** / **Revoke token** cut the old one off at once; after rotating, uploads resume within 10 minutes with no restart. Uploads are refused while Valheim or Pelican is inactive, and repeated bad tokens from one address are rate-limited.

Players can opt out with `[Client] OptOut = true` in the same file on their own PC.

## Setup Checklist

The plugin install sheet shows these as a checklist:

| Step | Required |
|------|----------|
| **Connect your Pelican panel** — client API key + panel URL, Test Connection | Yes |
| **Bind a server to a hub** — unbound servers stay off every hub | Yes |
| **A Valheim server on Pelican, mapped to Valheim** — a Valheim egg with BepInEx | Yes (Valheim) |
| **Install the RL Valheim Link mod** — into `BepInEx/plugins/`, restart | Yes (Valheim) |
| **The server's mod token** — Generate token, copy config, restart | Yes (Valheim) |
| **A server admin joins after each game update** — a SteamID64 in `adminlist.txt` (`Steam_7656…`) exports item names and icons | Optional |
| **Players link Steam** — auto-matches characters | Optional |

## Next Steps

- [Plugin System](Plugin-System) — installing and managing plugins
- [Ad-Hoc Voice Events](Ad-Hoc-Voice-Events) — how Quick Play works
- [Events and Scheduling](Events-and-Scheduling) — the calendar
- [Channel Bindings](Channel-Bindings) — linking Discord channels
