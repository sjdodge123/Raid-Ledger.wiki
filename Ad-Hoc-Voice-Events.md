# Ad-Hoc Voice Events (Quick Play)

Quick Play events are events the bot creates on its own when people gather in a monitored voice channel and start playing. Nobody schedules them: the bot watches voice presence, works out what each group is playing, opens an event, tracks attendance from voice, and closes the event when the group leaves. In the admin panel and in Discord they are called **Quick Play**; on the events pages they appear alongside scheduled events.

## How It Works

1. **Voice monitoring** — the bot watches every voice channel that has a voice [channel binding](Channel-Bindings).
2. **Game detection** — for each member in the channel the bot reads their Discord Rich Presence (or a `/playing` override) and resolves it against the game library. Where a game server is connected (for example a Pelican-hosted Valheim server), players on the server count as well.
3. **Threshold** — when a group of players on the same game reaches the binding's **Minimum players** (default 2), a Quick Play event is created for that game.
4. **Live tracking** — while the session runs, joins and leaves update the roster and the event's voice attendance, exactly as they do for scheduled events.
5. **Auto-close** — when that group's members have all left, a grace period (default 5 minutes) starts; if nobody comes back the event is finalised.

A game has at most **one live Quick Play at a time across all voice channels**: players of that game in a second channel join the existing session instead of opening another.

Quick Play never runs on top of a planned event: if a scheduled event for the same game is live in that voice channel, the bot leaves it alone and extends the scheduled event instead of opening a duplicate.

## Turning It On

1. Go to **Admin → Settings → Discord → Features** and enable **Quick Play Events** (it is a single master switch for the whole server).
2. Bind at least one voice channel (see [Channel Bindings](Channel-Bindings)). Voice channels bound **without** a game become **General Lobbies**; voice channels bound **to** a game are **Activity Monitors**.
3. The bot needs the **Presence Intent** to see what people are playing — see [Discord Bot Setup](Discord-Bot-Setup).

## General Lobbies vs Activity Monitors

| Binding | What the bot does | What "Minimum players" counts |
|---------|-------------------|-------------------------------|
| **General Lobby** (voice, no game) | Auto-detects each member's game and groups them by game. Every group that clears the threshold gets its own Quick Play event, so one lobby can host several sessions at once. | Per detected game. Five people across three different games is zero events — that is intended. |
| **Activity Monitor** (voice + game) | Assumes everyone in the channel is there for the bound game. | Everyone connected to the channel, including members whose game Discord cannot see. |

Members with no visible game are ignored in a General Lobby unless the binding's **Just Chatting** option is on, in which case they form their own "in voice" group under the same threshold. Both **Minimum players** and **Auto-close after group empties** are per-binding settings, editable from `/bind` or the Channels page.

## Manual Game Override

Not everyone shares Rich Presence. Anyone in a General Lobby can tell the bot what they are playing:

```
/playing game:"World of Warcraft"
```

The override lasts 30 minutes or until cleared with `/playing` (no arguments). Overrides take priority over whatever Discord reports.

## What Discord Shows

- **General Lobby channels** get **one live message per channel**, posted to the server's announcement channel and edited in place as the room changes: a lead embed for the room plus one embed per game group. When the room empties the same message becomes the **session recap** — who was in voice, for how long, and what they played — even if no group ever cleared the threshold.
- **Activity Monitor channels** get a compact **Quick Play card per event**: the roster, a link to the event, and while the session is live the game's co-op and sale badges. Members who were in the session but have left are shown ~~struck through~~ until the event closes.
- **Quick Play Announcements** — if a text channel is bound as the game's Quick Play Announcements channel, every Quick Play card for that game (from a lobby or a monitor) posts there.
- Every Quick Play event also exists on the web: it shows on the Events list and has an event page with the live voice roster and, afterwards, its attendance record.

## Running Long, Running Late

- **Auto-extend** — any event (scheduled or Quick Play) whose voice channel is still busy at its end time is extended in 15-minute steps, up to a 12-hour ceiling, so attendance keeps being recorded.
- **Orphan cleanup** — if the bot misses a leave (restart, network hiccup) an event could sit open forever; a sweep every 5 minutes force-closes any Quick Play event that ended more than 30 minutes ago. A live Quick Play that players are still in is spared, up to a 4-hour backstop past its end.
- **Daily health check** — a **Quick Play health** job in **Admin → Settings → General → Scheduled Jobs** fails loudly if bound channels have gone quiet while nothing spawned, so a silent stall shows up as a failed job instead of a mystery.

## Related: LFG "Right Now"

The LFG board can also create a temporary voice event: when two people raise a "right now" hand for the same game, the bot opens a public temp-voice event for them without a poll. That flow lives on the LFG pages — see [Community Lineup](Community-Lineup).

## Next Steps

- [Channel Bindings](Channel-Bindings) — bind the voice channels Quick Play watches
- [Discord Bot Setup](Discord-Bot-Setup) — bot token, intents and permissions
- [Events and Scheduling](Events-and-Scheduling) — scheduled events, attendance and ephemeral voice channels
