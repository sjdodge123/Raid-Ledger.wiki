# Channel Bindings

A channel binding tells the bot what a Discord channel is for: where to announce events for a game or series, which voice channels to watch for [Quick Play](Ad-Hoc-Voice-Events) sessions and attendance, and which forum hosts the LFG board. Bindings are created with `/bind` in Discord or from **Admin → Settings → Discord → Channels**; both describe the same settings in the same words. (When **Admin → Settings → Discord → Channel automation** is switched on, the bot can also create, bind and archive game channels on its own.)

## Binding Purposes

The purpose follows from the channel type and whether a game is attached. The one choice you make is for a text channel: `/bind purpose:` (or the form's **Purpose** select) picks **Announcements** (the default) or **Quick Play Announcements**.

| Channel | Game | Purpose | What it does |
|---------|------|---------|--------------|
| Text | Yes | **Announcements** | Events for that game are announced here. |
| Text | Yes | **Quick Play Announcements** | Every Quick Play session of that game, from any voice channel, posts its card here. One channel per game; not for a series. |
| Voice | Yes | **Activity Monitor** | The channel is watched for that game; everyone in it counts toward the game's Quick Play threshold and attendance. |
| Voice | No | **General Lobby** | The channel is watched for any game; players are grouped by what Discord says they are playing. |
| Forum | — | **LFG board** | The forum the bot posts one thread per forming LFG group into. |

The pairs are enforced: a text channel can only carry announcements (event or Quick Play), a voice channel can only be a monitor or a lobby (and a monitor always needs a game), and a forum can only be the LFG board. A voice monitor that somehow lost its game shows an **Inert** badge on the Channels page with a one-click fix.

## Creating Bindings

### From Discord

```
/bind game:"World of Warcraft"                  # this text channel announces WoW events
/bind channel:#wow-voice game:"World of Warcraft"   # activity monitor for WoW
/bind channel:#general-voice                    # general lobby, any game
```

Options:

- `channel` — the text or voice channel to bind (defaults to the channel you run the command in)
- `game` — game name, with autocomplete from the game library
- `series` — an event series (recurring event); see below
- `event` — a specific event; see "Per-event overrides"
- `purpose` — text channels only: **Announcements** or **Quick Play Announcements**

The reply confirms the binding, its purpose and its current settings, and warns you if it **replaced** an existing binding on another channel. Adding a second Activity Monitor to a voice channel that already has one asks you to confirm first.

### Series bindings

A recurring series can have **two** bindings at once: a voice channel where its events are hosted and a text channel where they are announced.

```
/bind series:"Friday Raid" channel:#raid-voice
/bind series:"Friday Raid" channel:#raid-chat
```

A voice channel bound to a series does not assume the series' game — a variety-night series stays open to whatever the group is playing.

### Per-event overrides

```
/bind event:"Friday Raid" channel:#raid-chat        # announce this one event somewhere else
/bind event:"Friday Raid" game:"Deep Rock Galactic" # reassign the event's game
/bind event:"Friday Raid" channel:#other-voice      # move the event's voice channel
```

You need permission to edit the event (its creator, or an operator/admin). Channel binds (without `event`) need a linked Raid Ledger operator or admin account, and `/bind` / `/unbind` are hidden from members without **Manage Server** by default. `/unbind event:"Friday Raid"` clears the override.

### From the admin panel

1. Go to **Admin → Settings → Discord → Channels**.
2. Under **Channel Bindings**, click **+ Add binding**, pick the channel and (optionally) a game, and save.
3. Use **Edit** on any binding to change its settings (below), or delete it.

## Binding Settings

Voice bindings carry a few settings, editable from the admin form (they are shown in the `/bind` reply too):

- **Minimum players** — how many players it takes to open a Quick Play event. Default 2. Counted **per game** on a General Lobby, **in channel** on an Activity Monitor.
- **Just Chatting** (General Lobby only) — count members whose game Discord cannot see as their own "in voice" group. Off by default.
- **Auto-close after group empties** and its **grace period** (default 5 minutes) — closing is per event group, not per channel: other groups in the same lobby keep running.
- **Notification channel** — where this binding's Quick Play messages post instead of the server default.

## Removing and Listing

```
/unbind                        # remove the binding on this channel
/unbind channel:#wow-voice     # remove the binding on another channel
/unbind series:"Friday Raid"   # remove only that series' binding from the channel
/unbind event:"Friday Raid"    # clear a per-event override
/bindings                      # list every binding on the server
```

`/bindings` lists channel, purpose, game and series for each binding and links to the admin page.

## Where Announcements Go

Event announcements resolve in this order (shown on the Channels page as **Event Routing Priority**):

1. A game-specific (or series) binding — posts to that channel.
2. The **Default Notification Channel** set on the Channels page.
3. Nothing configured — the event page shows a warning and nothing is posted.

The same page also sets the **Default Voice Channel** (used for Discord Scheduled Events when an event has no voice channel of its own) and the **Lineup Channel**, where community-lineup embeds post. A lineup can also be given its own channel when it is started; see [Community Lineup](Community-Lineup).

## The LFG Board Forum

Turn on **Enable LFG board** under **Admin → Settings → Discord → Features** and the bot creates and manages a forum channel itself: one thread per forming group that members can +1 to join, the forum locked to bot-only posts (replies stay open). To use a forum you already have instead, bind it on **Admin → Settings → Discord → Channels**, where a forum can only take the **LFG Board** purpose (`/bind` itself accepts only text and voice channels).

## Next Steps

- [Ad-Hoc Voice Events](Ad-Hoc-Voice-Events) — what the voice bindings drive
- [Discord Bot Setup](Discord-Bot-Setup) — bot token, intents and channel permissions
- [Events and Scheduling](Events-and-Scheduling) — scheduled events and series
