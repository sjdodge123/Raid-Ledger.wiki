# Events and Scheduling

Events are the core of Raid Ledger. Create one-time or recurring events, run a poll when the date is undecided, manage signups, and let the Discord bot keep everyone in the loop.

## Creating Events

### From the Web App

1. Open **Events** in the main navigation
2. Click **Create Event** (a floating button on phones)
3. Fill in the form, which is split into four sections:
   - **Details** — Title, game (searched from the game library, optional) and description
   - **When** — Date, start time and end time, plus an optional **Repeat** (weekly / biweekly / monthly) with a **Repeat Until** date
   - **Roster** — Generic slots (a headcount) or MMO roles (Tank / Healer / DPS / Flex counts), optional bench slots, a max-attendees cap and the auto-unbench switch. See [Roster Management](Roster-Management).
   - **Reminders** — which of the 24-hour, 1-hour and 15-minute reminders fire for this event (all on by default)
4. Optionally turn on **Ephemeral voice channel for this event** to have the bot create a temporary voice room for it (and mark it private so only the roster can join). See [Ad-Hoc Voice Events](Ad-Hoc-Voice-Events).
5. Click **Create Event**

### Templates

Your own event setups can be saved and reused:

- **Save as Template** on the create form stores the title, game, duration, roster layout, max attendees, auto-unbench and recurrence under a name you choose
- **Load template** on the next create form pre-fills everything; **Delete template** removes one
- Templates are personal — each member sees only the templates they saved

### From Discord

Use the `/event create` slash command:

```
/event create title:"Friday Night Raid" game:"World of Warcraft" time:"tonight 8pm"
```

Options: `title` (required), `game`, `time`, `slots` (max attendees), `roster` (generic or MMO) and, for MMO rosters, `tanks` / `healers` / `dps` slot counts. The bot understands natural-language times such as "tonight 8pm", "Friday 7:30pm", "tomorrow at 6pm" or "next Wednesday 9pm EST". Times are read in your profile timezone, falling back to the community default.

`/events` lists the upcoming events; `/event plan` points you to the web planning form (below).

## Event Views

### Events Page

**Events** has four tabs — **Upcoming**, **My Events** (what you have signed up for), **Past** (completed sessions) and **Plans** (open planning polls) — plus a search box and a genre filter. Each card shows the game and cover art, the start time with a countdown, signups against the cap, the organizer and a **LIVE** badge for events that are in progress.

### Calendar

**Calendar** shows events across the month. The **Filters** funnel in the calendar toolbar (a floating **Filters** button below 1024px, opening a bottom sheet) lets you hide games, listed as **Your Games** (games you follow or play) and **Other Games**, and switch calendar layers; **Clear all** shows everything again. Days are shaded against your saved [game time](#game-time-your-weekly-availability): an event that fits your usual hours reads "Fits your schedule", one that does not reads "Overlaps with your game time". Click an event to open it.

### Event Detail

The event page shows the full description and game, the roster with role slots, the signup buttons, the organizer, and — while the event is live — who is in the voice channel. The organizer and admins also get **Edit Event**, **Reschedule**, **Cancel Event**, **Delete Event**, **Invite** and **Copy Event Link**, and can share the event to bound Discord channels. **Event Metrics** opens the attendance breakdown for that event (see [Analytics and Metrics](Analytics-and-Metrics)).

## Recurring Events (Series)

An event created with a **Repeat** rule becomes a series:

- **Weekly**, **biweekly** or **monthly**, generated up to the **Repeat Until** date
- Editing, cancelling or deleting an event in a series asks for a scope: **This event only**, **This and following events** or **All events in series**
- A series badge on the event card and page marks its members
- **Join series** (beside **Sign Up**) signs you up for every night of the series at once; afterwards **Skip this night** declines a single night and **Leave series** takes you off the remaining nights (past nights stay as they are)
- Channel bindings can target the whole series with `/bind series` — see [Channel Bindings](Channel-Bindings)

## Planning an Event with a Poll

When you know *what* to play but not *when*, plan it instead of scheduling it. Click **Plan Event** from the Events page (`/events/plan`, or `/event plan` in Discord for the link):

1. Fill in the same details, roster and reminder settings as a normal event, plus an **Event Duration**
2. Under **Candidate Time Slots**, pick between 2 and 9 suggested times (or **Add Custom Time**). A "None of these work" option is included for voters.
3. Under **Poll Settings**, choose the **Poll Duration** (1–72 hours) and the **Poll Mode** — **Standard** (the most-voted time wins) or **All or Nothing** (only a time everyone can make wins)
4. Click **Start Poll** — the poll is posted to the bound Discord channel and listed under the **Plans** tab

When the poll closes the winning time becomes a real event, everyone who voted for it is signed up automatically, and the poll card links to the event. The organizer can cancel the plan, or restart the poll with a new round if nothing won. Time suggestions on the form come from the community's saved game time.

Scheduling polls that start from a [Community Lineup](Community-Lineup) match (with the group-availability heatmap and the pre-vote game-time check) are described on that page.

## Rescheduling, Delaying and Cancelling

- **Reschedule** opens a modal with two paths: pick a **New Time** (and optionally a new duration), or **Poll for Best Time** to convert the event into a planning poll and let the community decide. Moving the time resets every signup to *pending*; attendees get a DM with **Confirm / Tentative / Decline** buttons and the roster shows who has re-confirmed.
- **Delay** is the light-weight alternative for a slipping start. When an attendee presses **Running Late** on their reminder DM, the host is asked "Delay the event for everyone?" with **+15 min** / **+30 min** buttons. A delay shifts the start without resetting confirmations and sends a short notice instead of the full reschedule prompt.
- **Cancel Event** soft-cancels with an optional reason; the Discord embed flips to a cancelled state and attendees are notified. **Delete Event** removes it and its Discord messages entirely.
- Events that overrun keep going: while people are still in the event's voice channel the end time is extended automatically.

## Signups

Everyone picks one of three responses, on the web page or on the Discord embed's **Sign Up / Tentative / Decline** buttons:

- **Signed Up** — confirmed attendance; auto-allocated into a roster slot (or the bench when the roster is full)
- **Tentative** — might attend; counted separately and can be displaced by a confirmed signup when slots run out
- **Declined** — not attending

Signups on ended or cancelled events are refused. Organizers and admins can add, move and remove other members' signups. The full slot, bench, confirmation and PUG story is on [Roster Management](Roster-Management).

## Game Time (your weekly availability)

**Profile → Gaming → My Game Time** (`/profile/gaming/game-time`) is where you tell the community when you usually play:

- Paint your typical week as availability blocks (drag to resize on desktop; tap-and-adjust blocks on phones), then **Save**
- The **I'm away** panel blocks out a date range — **Add time away** with the quick ranges **This weekend** / **Next week** or a **Custom** range (From / To), with an optional reason — so polls and heatmaps know you are away
- Your signed-up events are drawn on the grid; the popover lets you **Confirm** a pending signup, **Leave** an event or open it
- Availability is set once during onboarding and edited here; the pre-vote check on scheduling polls asks you to confirm it is still right

Game time feeds the calendar's fit warnings, conflict warnings when creating events, planning-poll time suggestions and the group availability heatmap on [Community Lineup](Community-Lineup) scheduling polls.

## Discord Integration

When the bot is connected (see [Discord Bot Setup](Discord-Bot-Setup)):

- **Announcements** — new events are posted to the channels bound to their game or series; organizers can also share to channels by hand
- **Live embeds** — the announcement embed updates as signups, times and states change (scheduled, live, delayed, rescheduling, cancelled, ended)
- **Discord scheduled events** — each event is mirrored as a native Discord scheduled event, renamed when the game is decided
- **Buttons** — Sign Up / Tentative / Decline on the embed; Running Late and reschedule responses on DMs

## Next Steps

- [Roster Management](Roster-Management) — Slots, bench, confirmation and PUGs
- [Notifications and Reminders](Notifications-and-Reminders) — What gets sent, and when
- [Ad-Hoc Voice Events](Ad-Hoc-Voice-Events) — Ephemeral voice rooms and auto-detected sessions
- [Community Lineup](Community-Lineup) — Voting on what to play, and scheduling polls
