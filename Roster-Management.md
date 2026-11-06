# Roster Management

The roster turns signups into a lineup: role slots, automatic allocation, a bench that promotes itself, confirmation after changes, PUG (Pick-Up Group) invites and voice-based attendance.

## Roster Types

### Generic Roster

A headcount. Signups fill **Player** slots up to the max-attendees cap; anything beyond that goes to the **Bench**.

### MMO Roster

Role-based slots for MMO-style content:

- **Tank**, **Healer**, **DPS** — the core trinity
- **Flex** — can fill any role
- **Bench** — reserves, promoted when a slot opens

Slot counts are set per event (for example 2 Tanks, 3 Healers, 15 DPS, 2 Bench). When the game has character classes, signups carry the player's character and preferred roles, and the roster shows class icons and professions.

## Signing Up

Players can sign up from:

- The event page — **Sign Up for Event**, with a role picker on MMO rosters and a character card when the game has characters; on a recurring event, **Join series** signs you up for every night (see [Events and Scheduling](Events-and-Scheduling#recurring-events-series))
- The Discord announcement embed — **Sign Up / Tentative / Decline** buttons
- A PUG invite link or DM

What happens next is automatic:

- **Auto-allocation** places the signup in a free slot that matches its role (on MMO rosters, rearranging other players' slots when that frees a better fit)
- **Full roster** → the signup lands on the bench, from every signup method
- **Tentative** signups hold a slot only while nobody confirmed needs it; a confirmed signup can displace a tentative one, who is told and moved to the bench
- **Bench promotion** — when a slot opens and the event has **auto-unbench** on, the longest-waiting bench player is promoted after a short grace window and notified

### Confirmation

Every signup has a confirmation state — **Pending**, **Confirmed** or **Changed** — shown as a badge on the roster. Rescheduling an event resets everyone to *Pending*; players confirm again from the reschedule DM (**Confirm / Tentative / Decline**), from the event page, or by simply signing up again in Discord. Being placed in a real (non-bench) slot by the organizer also confirms a signup.

### Leaving and departing

- **Leave** (web) or **Decline** (Discord) frees the slot immediately
- A player who drops out of the event's voice channel mid-event is marked **Departed** after a grace period so a brief disconnect does not cost them the slot; if they return they are restored and the roster is told

## Managing the Roster

Organizers and admins manage the roster on the event page:

- **Click a slot to assign** — pick a player for an empty slot, or **Remove from slot** to send someone back to the unassigned bar
- **Auto-Fill Roster** fills open slots from the unassigned and benched players by their preferred roles; **Clear All** empties the roster
- **Auto-sub** on an empty slot promotes a benched player into it
- **Remove from Event** removes a signup entirely
- Admins can sign up, move and remove other members

### Viewing the Roster

**Web app:** the event page lists every slot with its occupant, confirmation badge, class and professions, plus the bench and the unassigned players.

**Discord:** use `/roster`:

```
/roster event:"Friday Night Raid"
```

The reply groups players by role with slot counts (Tank 2/2), totals against max attendees and a link to the event. Custom role emojis are used when the server has them.

### Attendance

Attendance comes from Discord voice presence. While an event is live the event page shows who is in the voice channel; afterwards the **Event Metrics** page shows who attended (voice classes **Full**, **Partial**, **Late**, **Early Leaver**, **No-Show**), and organizers can correct a record to **Attended**, **No Show** or **Excused**. Joining voice more than a few minutes after the start counts as late — admins set the threshold with **Late after (minutes)** (0–60, default 5) under **Admin → Settings → Discord → Features**. See [Analytics and Metrics](Analytics-and-Metrics).

## Invites and PUGs

### Inviting members

**Invite** on the event page opens a search over your Discord server members; an invited member gets a DM with a link to the event.

### PUG (Pick-Up Group) invites

PUGs are outside players who need a slot without an account:

- **Invite a PUG** on the event page names the player (Discord username, class and spec) and reserves a slot for them. Share the generated invite link; the PUG's status moves from **Invited** to **Claimed** to **Accepted** as they open and accept it. Links can be copied, regenerated or removed.
- From Discord, `/invite event:"Raid Night"` returns a shareable link anyone can use to join, and `/invite event:"Raid Night" user:@Player` creates a named PUG slot and DMs that user.

## Keeping the Roster Full

The bot watches rosters that are not full and nudges the right people (details on [Notifications and Reminders](Notifications-and-Reminders)):

- About **24 hours** before an event that still has open slots, members who follow the game but have not signed up get a recruitment DM and the channel embed is bumped
- About **4 hours** before an MMO event, the organizer is warned which roles are still short
- When a **full** event loses a player, the people who could fill the slot are told the slot is vacant (a 3-minute buffer swallows leave-and-rejoin flickers)

## No-Show Detection

No-shows are detected live from voice presence, in two phases:

1. **5 minutes** after the start, signed-up players who are not in voice get a DM reminder to join
2. **15 minutes** after the start, the organizer gets one DM listing who is still absent, noting that their slots are free to PUG

A player who pressed **Running Late** gets more time (nudged at 20 minutes, reported at 30). No-show escalation is skipped when the roster was only partly filled to begin with.

## Next Steps

- [Events and Scheduling](Events-and-Scheduling) — Creating events and setting up the roster
- [Notifications and Reminders](Notifications-and-Reminders) — Every roster notification and when it fires
- [Ad-Hoc Voice Events](Ad-Hoc-Voice-Events) — Voice channels and voice-detected sessions
- [Analytics and Metrics](Analytics-and-Metrics) — Attendance tracking
