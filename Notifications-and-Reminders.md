# Notifications and Reminders

Raid Ledger keeps a community informed without anyone having to chase people: reminders before events, live no-show nudges during them, follow-up prompts after, and roster changes as they happen.

## Where Notifications Arrive

Every notification can go to up to three channels:

- **In-App** — the bell in the web app (`/profile/notifications` lists them, with **Mark All Read**)
- **Push** — a column in the preference grid that is saved but **not delivered yet** (no device push sender ships today); leave it off
- **Discord** — a DM from the bot, when the bot is connected and you are in the server

## Notification Preferences

**Profile → Notifications** shows a grid of notification types against the three channels; tick or untick each combination. Types you can control:

| Type | What triggers it |
|------|------------------|
| Event Reminders | The 24-hour / 1-hour / 15-minute reminders before events you signed up for |
| New Events | An event is created for a game you follow |
| Subscribed Games | Activity for games you follow |
| Event Rescheduled | An event you are on moves to a new time |
| Event Cancelled | An event you are on is cancelled |
| Slot Vacated | A full event you could fill has lost a player |
| Bench Promoted | You were promoted from the bench into a slot |
| Roster Reassignment | The organizer moved you to a different slot |
| Tentative Displaced | Your tentative signup was displaced by a confirmed one |
| Member Returned | A departed player came back to the event |
| Post-Event Follow-Ups | Follow-up prompts after an event ends |
| Community Lineup | Lineup phases, vetoes and tiebreakers — see [Community Lineup](Community-Lineup) |
| LFG group forming / LFG player invites | Looking-for-group activity — see [Community Lineup](Community-Lineup) |
| Group posts / Group events | A leader posts an update in, or an event is tagged to, a group (hub) you belong to |
| Hub proposals / Hub proposal decisions | Someone proposes a community hub (staff), or your proposal is approved or rejected |
| Character claim suggestions | A Valheim character on a server looks like yours |

Delay, running-late, recruitment, role-gap and no-show notices are always sent through your enabled channels; system and moderation notices are in-app only. Each game page also has its own notification **bell** beside the heart: muting it silences that game's notifications without un-hearting it. Event times in DMs and in the app are shown in your profile timezone (**Profile → Preferences**).

## Before the Event

### Reminders

Each event chooses which of the **24-hour**, **1-hour** and **15-minute** reminders it sends (all on by default; set on the create form). Reminders go to signed-up and tentative players as a DM with two buttons:

- **Running Late** — tells the organizer and the roster you are on your way, gives you extra time before no-show detection, and asks the host whether to delay the event for everyone (**+15 min / +30 min**). See [Events and Scheduling](Events-and-Scheduling).
- **Roach Out** — back out of your signup from the reminder

### Recruitment reminder

About 24 hours before an event that still has open slots, members who follow the game but have not signed up get a DM, and the event's Discord embed is bumped in its channel. Events created inside that window are given a grace period first, and full events are skipped.

### Role gap alert

About 4 hours before an MMO event, the organizer is told which roles are still short (for example "needs 1 Tank, 2 Healers"). Alerts are held while a reschedule poll is open on the event.

## During the Event

### Live no-show detection

Attendance is read from Discord voice presence, in two phases:

1. **5 minutes** after start — signed-up players not in voice get a DM asking them to join
2. **15 minutes** after start — the organizer gets one DM naming everyone still absent, with a note that their slots can be given to PUGs

A player who pressed **Running Late** is judged 15 minutes later (20 and 30 minutes). Escalation is skipped when the roster was only partly filled. Each phase fires once per event.

### Departures

A player who leaves the voice channel mid-event is marked departed after a grace period; a **Member Returned** notice goes out if they come back. See [Roster Management](Roster-Management).

## After the Event

About 15 minutes after a scheduled event ends:

- The organizer gets a **Schedule a follow-up?** DM; accepting opens the create form pre-filled with the ended event's settings
- When a follow-up is created, the attendees get a quick sign-up DM for it

## Roster and Schedule Changes

| Change | Who is told |
|--------|-------------|
| Rescheduled | Every signup, with **Confirm / Tentative / Decline** buttons; all confirmations reset to pending |
| Delayed (+15 / +30) | Every signup, a short notice with the new start — confirmations are kept |
| Cancelled | Every signup, with the reason if one was given |
| Slot vacated | Members who could fill it, only when the event was full; held for 3 minutes so a leave-and-rejoin does not fire |
| Bench promoted | The promoted player |
| Tentative displaced | The displaced player |
| Roster reassigned | The moved player |
| Running late | The organizer and the roster |

Scheduling-poll notices — the organizer alert when a poll reaches its minimum votes, the 48-hour vote nudge and the manual **Remind Voters** button — are on [Community Lineup](Community-Lineup).

## Discord Delivery

- DMs are sent through a queue and de-duplicated, so a change that flips back and forth does not spam anyone, and a burst of notices to one person is rate-limited
- Announcement embeds in bound channels update in place as signups, times and states change; cancellations flip the embed to a cancelled state
- Which channel an event announces to is decided by [channel bindings](Channel-Bindings) — a game-bound channel, a series binding, or a per-event override set with `/bind event`
- A member who leaves the Discord server stops receiving DMs and is dropped from upcoming signups; rejoining restores them
- Admins can switch on a **weekly digest** posted to a chosen channel on a chosen day and hour (**Admin → Settings → Discord → Features → Enable weekly digest**)

## Next Steps

- [Events and Scheduling](Events-and-Scheduling) — Creating events and choosing their reminders
- [Roster Management](Roster-Management) — Slots, bench and no-show handling
- [Discord Bot Setup](Discord-Bot-Setup) — Connecting the bot
- [Channel Bindings](Channel-Bindings) — Where announcements go
