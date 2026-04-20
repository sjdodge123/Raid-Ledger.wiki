# Channel Bindings

Channel bindings connect Discord channels to specific games, event series, or events. This enables targeted event announcements and voice channel activity monitoring.

## Binding Types

### Text Channel Bindings

Text channels can be bound for **event announcements**:

- **Game-specific:** Binds a text channel to a specific game. Events for that game are announced in the bound channel.
- **General Lobby:** No game specified. The bot auto-detects games from Discord Rich Presence and routes announcements accordingly.
- **Series:** Binds to a recurring event series (recurrence group). All instances of that series are announced in the channel.

### Voice Channel Bindings

Voice channels are bound for **activity monitoring**:

- **Game-specific:** Monitors a voice channel for players of a specific game. Used by the ad-hoc voice event system.
- **General Lobby:** Monitors any voice activity and auto-detects games via Discord Rich Presence.

## Creating Bindings

### Via Discord Slash Command

```
/bind game:"World of Warcraft"
```

This binds the current channel to WoW. Options:

- `game` — Game name (autocomplete from IGDB catalog)
- `channel` — Target channel (defaults to current)
- `series` — Event series (recurrence group)
- `event` — Specific event (for notification channel override or game reassignment)

**Per-event binding** (overrides the default announcement channel for a specific event):

```
/bind event:"Friday Raid" channel:#raid-chat
```

### Via Web Admin Panel

1. Go to **Admin Settings** > **Integrations** > **Channel Bindings**
2. Click **Add Binding**
3. Select the channel, type, and optional game/series filter

## Removing Bindings

```
/unbind
```

Removes the binding from the current channel. Use the `channel` option to unbind a different channel.

## Listing Bindings

```
/bindings
```

Lists all active channel bindings in the server with their type, game, and behavior.

## Binding Behaviors

| Type | Game | Behavior |
|------|------|----------|
| Text | Specified | `game-announcements` — Events for that game post here |
| Text | None | `general-lobby` — Auto-detect games, route announcements |
| Voice | Specified | `game-voice-monitor` — Monitor for players of that game |
| Voice | None | `game-voice-monitor` — Monitor any voice activity |

## Binding Replacement

When you create a new binding that conflicts with an existing one (same guild + same game/behavior), the old binding is automatically replaced. The bot will notify you which channels were replaced.

## Per-Lineup Channel Override

Community Lineups can route their embeds to a dedicated channel without rebinding globally. Useful when a lineup is themed or segmented from the main event flow.

### How to Set

In the **Start Lineup** modal, the **Post embeds to** dropdown lists every text channel where the bot has `View Channel` + `Send Messages` + `Embed Links`. The default option — "Use community default channel" — preserves the current behavior (falls back to the guild-bound lineup channel, then the default announcement channel).

The override is set once at creation and is **immutable** after the lineup exists. The active override is shown as a `#channel-name` pill on the lineup detail page header.

### Dispatch Behavior

When an override is set, every lineup lifecycle embed posts there:
- Lineup created / building opens
- Nomination milestones (25/50/100%)
- Voting opens
- Decided / matches found
- Scheduling poll opens
- Event created

### Fallback on Lost Permissions

If the bot loses `Send Messages` or `Embed Links` on the override channel (or the channel is deleted) mid-lineup, the next dispatch:
1. Detects the missing permission at dispatch time.
2. Logs a single warning per `(lineupId, channelId)` pair (dedup'd to avoid log spam).
3. Falls back to the guild-bound lineup channel → default announcement channel chain.
4. Leaves the override ID untouched on the row — if the bot regains permission, later dispatches resume using the override automatically.

The operator-scoped `GET /discord/channels?permissions=postable` endpoint backs the picker and can be reused by other admin tools that need a permission-filtered channel list.

## Next Steps

- [Discord Bot Setup](Discord-Bot-Setup) — Full bot configuration
- [Ad-Hoc Voice Events](Ad-Hoc-Voice-Events) — Voice activity monitoring
- [Events and Scheduling](Events-and-Scheduling) — Event creation
