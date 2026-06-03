# Events and Scheduling

Events are the core of Raid Ledger. Create one-time or recurring events, manage signups, and keep your community organized.

## Creating Events

### From the Web App

1. Navigate to the **Events** page
2. Click the **Create Event** button (floating action button on mobile)
3. Fill in the event details:
   - **Title** — Event name
   - **Game** — Select from the IGDB game catalog (optional)
   - **Start Time / End Time** — When the event takes place
   - **Max Attendees** — Limit signups (optional)
   - **Roster Type** — Generic (headcount) or MMO (Tank/Healer/DPS slots)
   - **Description** — Additional details (optional)
   - **Recurrence** — Set up recurring events (weekly, biweekly, etc.)

### From Discord

Use the `/event create` slash command:

```
/event create title:"Friday Night Raid" game:"World of Warcraft" time:"tonight 8pm"
```

The bot supports natural language time parsing including:
- "tonight 8pm"
- "Friday 7:30pm"
- "tomorrow at 6pm"
- "next Wednesday 9pm EST"

Time is interpreted using the user's timezone preference, the community default timezone, or Eastern Time as a fallback.

## Event Views

### Events List

The events page shows upcoming events with:
- Game name and cover art
- Start time with relative countdown
- Signup count vs max attendees
- Creator name
- Live status badge for ad-hoc voice events

### Calendar View

Toggle to calendar view to see events displayed across the month. Click any event for details.

### Event Detail

The event detail page shows:
- Full event information
- Roster with role assignments
- Signup/decline buttons
- Description and game info
- Links to the event creator's profile

## Recurring Events

Events can be set up with recurrence rules:
- **Weekly**, **biweekly**, or **monthly** frequency
- A recurrence end date (`until`) controls how far ahead instances are generated
- Events in a recurrence group share the same recurrence group ID
- Channel bindings can target an entire series via `/bind series:"Series Name"`

## Event Planning (Polls)

Use `/event plan` in Discord or the web planning form to:
1. Propose multiple candidate time slots
2. Community members vote on preferred times
3. The best time is automatically selected

### Scheduling Poll page (unified composite)

The scheduling poll page (`/community-lineup/:lineupId/schedule/:matchId`) is **one component with two entry points**:

- **From a lineup match** (after the Decide phase): shows the 4-phase progress ribbon (Nominate → Vote → Decide → Schedule) and, when the lineup has multiple matches, a "Match N of M" badge plus a "Next: <game>" hint.
- **Standalone** (the **Schedule a Game** button on /events): no phase ribbon — a "🗓 Scheduling Poll · started by you" badge with an operator-perspective subline ("You invited N members · X of N have voted on times so far").

Both modes share the same layout:

- A sticky hero card at the top. Inside it, on one row: the game reference (cover + name — click it to open the game's detail page) on the left, and the submit button ("Submit my times" / "Lock this time" / "Change my times") on the right. The organizer also sees a **Cancel Poll** control and, when a minimum-vote threshold is set, a compact "X/Y voted · unlocks at majority" progress bar.
- A **group-availability heatmap** auto-populated from each invited member's saved [Game Time](Events-and-Scheduling) profile availability — no per-poll re-painting. Click a cell to pre-fill a suggested time.
- A **suggested-times** list: every member gets a **+ Vote** toggle per row; the organizer additionally gets a **Lock this time →** action per row (gated by the majority-vote threshold, with an early-lock confirmation) that creates/reschedules the event.
- A **Suggest another time** field to add new candidate slots.

Submitting your times marks you "done" for this poll; the hero shifts to a waiting state until the group finishes or the organizer locks a time.

## Signups

Users can set one of three signup statuses:

- **Signed Up** — Confirmed attendance
- **Tentative** — Might attend (counted separately from confirmed)
- **Declined** — Not attending (declining less than 23 hours before the event is tracked as a late cancel)

### Bench Slots

"Bench" is a **roster slot role**, not a signup status. When creating an event with an MMO roster, organizers can allocate bench slots alongside Tank, Healer, DPS, Flex, and Player slots. Benched players are reserves who get promoted automatically when a main slot opens (if the event has **auto-unbench** enabled).

Admins can manage signups on behalf of other users.

## Discord Integration

When the Discord bot is connected:
- **Automatic announcements** — Events are announced in bound channels
- **Embed updates** — Event embeds update in real-time as signups change
- **Magic links** — Discord embeds include magic links for one-click web access

## Next Steps

- [Roster Management](Roster-Management) — Role assignments and slot management
- [Ad-Hoc Voice Events](Ad-Hoc-Voice-Events) — Spontaneous events
- [Notifications and Reminders](Notifications-and-Reminders) — Automated event reminders
