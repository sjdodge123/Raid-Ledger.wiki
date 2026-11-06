# Community Lineup

The Community Lineup is how your community picks the next game to play
together. It runs in steps: members nominate games, everyone votes, the
winners become matches, and each match gets a scheduling poll that turns
into an event. Common Ground scoring surfaces the games your group already
owns, likes, and has played together, so nominating is a short list rather
than a blank search box.

## Starting a Lineup

1. Open the **Games** page. The **Community Lineup** banner at the top shows
   the active lineup, or a **Start Lineup** button when there is none
   (admins and operators only).
2. Pick a **preset**:
   - **LAN** — everyone is here now; 15-minute nominating and voting phases,
     one big match.
   - **Tonight** — play later today; 5 hours a phase.
   - **This Week** — 48 hours to nominate, 24 hours to vote, matches at 50%
     agreement.
   - **Series** — long-range, many games; 4 days to nominate, 3 to vote,
     5 votes per player, matches at 20% agreement.
   - **Custom** — set everything yourself.
3. Give it a **title** (defaults to "Lineup — Month Year") and an optional
   **description** (markdown is supported).
4. **More options** exposes what the presets set:
   - **Building Phase** / **Voting Phase** durations (15 minutes to 30 days).
   - **Player caps** — the match threshold, from "More matches" to "Fewer,
     larger matches".
   - **Votes per player** (1–10).
   - An optional **nomination target**: open voting early once nominations
     reach a chosen share of the nomination cap instead of waiting for the
     deadline.
   - **Include scheduling phase** — whether the decided matches open
     scheduling polls.
   - A default tiebreaker mode (bracket or veto).
5. Choose **Visibility**: **Public** (every community member can nominate
   and vote) or **Private** (only invited users plus admins; at least one
   invitee is required).
6. Optionally pick a **Discord channel override** ("Use community default
   channel" is the default) and toggle the **public link**.
7. Click **Create Lineup** — you land on the lineup page.

Several lineups can run at once; chips under the banner link to the other
active ones.

There is no `/lineup` slash command. The Discord entry point is pasting a
Steam store link (see [Nominating from Discord](#nominating-from-discord)).

## Visibility

### Public lineups

Visible to every signed-in member. Lifecycle notifications (created, voting
open, tie, decided, aborted, deadline extended) post as embeds to the lineup
channel — see [Discord notifications](#discord-notifications). Explicit
invitees can still be added to a public lineup so the scheduling polls
enrol them.

### Private lineups

Visible only to the creator, admins and the invited users. The creator adds
or removes invitees from the lineup page (**Add invitees**). Every
notification goes out as a direct message instead of a channel embed, and
the public share page returns 404 even if the toggle is on. During voting
the creator sees a **still waiting** panel naming invitees who have not
used all their votes.

## Phases

The lineup page shows the step it is on ("Step 1 of 4 · Nominating").
Phases advance automatically — when the phase deadline passes, or earlier
when everyone has finished — and operators can move them by hand from the
operator menu (**Advance to …** / **Revert to …**). When a phase closes
early, a countdown banner ("Phase advances in …") gives a short grace window
to undo your last action before the next phase opens.

### 1. Nominating

The **Common Ground** hero suggests games in themed rows, each tile
carrying a one-line reason:

- **Played with this group before** — games this exact roster decided on
  or matched in an earlier lineup (cohort memory).
- **Owned by your group** — from linked Steam libraries.
- **Matches your taste** — from player taste profiles.
- **Trending or on sale** — community activity and live deal prices.
- **Suggested for you** — AI picks, when an AI provider is configured
  under **Admin → Settings → Plugins → AI**. Shows "AI suggestions
  unavailable" otherwise.

Filters above the grid: search, **Players**, **Co-op group size** and
**Min owners**. **Nominate** on a tile, or open **Nominate a Game** to
search by name or paste a Steam store URL and add an optional "Why this
game?" note. Your picks collect in a **Nominations** drawer; remove one to
take it back. The nomination cap grows with the number of nominators
(20 games, or 5 per nominator, whichever is larger). A banner nudges
members who have not linked Steam to do so, because their library cannot
count toward "Owned by your group" otherwise.

Nominating closes when the deadline passes, when every expected voter has
submitted their nominations, or when the nomination target is reached. If
the deadline arrives with fewer than two nominations, the window extends
once; if it is still short, the lineup aborts rather than opening an empty
vote.

### Nominating from Discord

While a lineup is nominating, pasting a Steam store link in a channel the
bot can read prompts you with **Nominate / Just Heart It / Always
Auto-Nominate / Dismiss**. With no lineup running the same paste offers
**Interested / Not Interested / Always Auto-Interest** (see
[Game Library and IGDB](Game-Library-and-IGDB)).

### 2. Voting

Each member spends their vote budget on the leaderboard ("X of N votes
used"). Votes autosave; **Submit my votes →** locks them in, and **Change
my votes** reopens them. A star marks your **top pick** — it counts as a
vote and breaks a tie if one happens. The leaderboard can sort games that
fit the whole group first. Voting closes at the deadline or once everyone
has submitted.

### 3. Decided

The winning game is locked in and the votes become matches:

- **Your matches** and **Other matches in this lineup** — each card shows
  who is in ("You + N others"), a **Pick a time →** link to that match's
  scheduling poll, or **View Event →** once a time is locked.
- Games that fell below the match threshold are **Carried Forward** as
  suggestions for the next public lineup.
- If some voters ended up in no match, a **Suggest more games?** row
  offers a follow-up.
- Members whose nominations lost get a one-tap **I'm up for &lt;game&gt;**
  prompt that raises a hand on the LFG board (see
  [Looking for Group](#looking-for-group-lfg)).

### 4. Archived

Once the matches are scheduled (or an operator archives it), the lineup
moves to history. Archived lineups stay viewable but accept no changes.
Aborted lineups land here too, with the reason shown.

## Ties

When voting ends with two or more games sharing the top vote count, the
lineup goes on hold instead of picking a winner by itself:

- A **Tie readiness** card compares the tied games for the people who
  voted: who already owns each one, its install size (members can enter a
  size in GB), and each member's estimated download time. Members can opt
  in to **Measure your connection** and share their ETA with lineup rosters.
- The card shows who the group is waiting on to make the pick; that person
  gets a one-click pick (with undo). Everyone else sees the same card.
- The Discord voting card flips to "Tied — waiting on … to pick", and
  reminders go out before the hold's deadline. A hold that is never
  resolved expires after its window and the group is told.

Operators can instead run a structured tiebreaker from the **Games are
tied!** prompt:

- **Bracket** — single elimination seeded by vote count; members vote each
  matchup and rounds advance when everyone has voted.
- **Veto** — blind vetoes, revealed when everyone has voted or the round
  deadline passes; at most `games − 1` vetoes so one survives.
- **Dismiss** — skip the tiebreaker and decide with the default match logic.

Operators can **force-resolve** an active tiebreaker, and members who
arrive late can still vote while the round is active. Members are reminded
24 hours and 1 hour before a round deadline.

## Scheduling Polls

Every decided match links to a scheduling poll at **Pick a time →**. A poll
can also be started on its own from the **Events** page (**Schedule a
Game → Create Poll**) with a pre-selected game, participants, a length
(2 weeks by default) and a minimum-votes threshold.

On the poll page:

- Suggested time slots are listed with votes; a leader card shows which
  time is ahead ("Finished ahead", "Majority reached", "No votes yet").
- Before you vote, a quick **game-time check** confirms your weekly
  availability is current (**Looks right / I'm away / Edit my week /
  Skip**). Your availability is managed on your profile — see
  [Events and Scheduling](Events-and-Scheduling).
- **Find a better time** opens the group availability heatmap: a solid fill
  counts members whose availability is fresh (updated in the last 14 days),
  a hatch marks stale members, and "unknown" counts members with no
  availability at all. Clicking a cell prefills **Suggest another →**.
- **Lock this time →** creates the event (or moves the linked event when
  the poll is a reschedule), signs every voter up and hearts the game for
  them. Locking before a majority asks for confirmation.
- Organizer tools: **Remind Voters**, **Rally** (nudge the members who
  have not voted), **Add Participants**, **Remove Participant**, **Cancel
  Poll** (with a reason).
- Finished polls show a read-only banner: **Time confirmed** (with **Open
  the event**), **Poll cancelled**, or **Poll expired**.

The poll posts a card to the lineup channel; members who have not voted on
a viable day get a DM every 24 hours until they do, plus reminders 24 hours
and 1 hour before the deadline. The organizer is notified when the minimum
vote threshold is reached. Reschedule polls for existing events are
described under [Events and Scheduling](Events-and-Scheduling).

## Participants

Every phase shows a **Participants** button in the hero. It opens a
read-only roster with avatar, name, role (**Organizer**, **Nominator**, or
**Member**) and status (**Nominated**, **Voted**, or **Waiting**). On a
scheduling poll the status reflects schedule votes instead. Public lineups
list the creator, nominators and voters; private lineups list the creator
plus invitees. Deactivated users are excluded.

## Operator Menu

Operators see a menu on the lineup page with:

- **Edit** — title and description.
- **Advance to … / Revert to …** — move the phase by hand; each direction
  explains what it will do (for example reverting to nominating discards
  existing votes).
- **Public link** — toggle the share page and copy its URL.
- **Abort Lineup** — a confirmation with a required reason. The lineup
  becomes archived and members are told (channel embed for public lineups,
  DMs for private ones).

## Public Share Link

Public lineups can be shared with people who have no account. With
**Public link** on, the lineup is served at:

```
https://your-host/p/lineup/<slug>
```

The page shows the title, status, the decision once the lineup is decided,
a "Made with Raid Ledger" footer, and a link preview image. Voters, votes,
invitees and nominees are never included. Turning the link off makes the
slug return 404; private lineups always return 404.

## Discord Notifications

Lineup embeds post to the channel set under **Admin → Settings → Discord →
Channels** (the lineup channel), unless the lineup has a channel override.
If the bot loses permission on the override channel it falls back to the
default. Embeds cover: lineup created, voting open, tie, decided, aborted,
and deadline extended; each carries a **View Lineup →** link and, during
voting, the vote buttons. Private lineups DM the same milestones to
invitees.

Reminders go out 24 hours and 1 hour before each phase deadline —
nominate, vote, schedule, tiebreaker — to members who have not acted yet.
See [Notifications and Reminders](Notifications-and-Reminders) for how
members control DMs.

## Looking for Group (LFG)

LFG is the lightweight sibling of a lineup: instead of a vote, members
raise a hand on a game and the app tells them when enough people are in.

- **Raise a hand** from the LFG chip on a game card or the **Looking for
  group** toggle on a game page, or with `/lfg game:<name> urgency:<when>`
  in Discord. Urgency is **This week** (the hand lasts 7 days), **Tonight**
  (until 4 a.m. community time) or **Right now** (30 minutes or 1 hour,
  with its own countdown). `/lfg-leave` lowers your hand from Discord.
- The **Games** page shows a "players are looking" grid and a filter chip;
  each game page carries a banner linking to its group.
- The **group page** (`/lfg/<game>`) shows who is in ("N looking · needs
  M more", "You have a full group"), an overlap strip of when members are
  free over the next two weeks, past sessions, suggested players (people
  who played, own or hearted the game), and **Find a time**, which opens a
  scheduling poll for the group. When the Discord board is on, the forum
  thread is mirrored read-only under the page, reactions included.
- **Invites**: a member can invite suggested players by DM — at most 3 per
  recipient a day, 6 per group a day, no repeat within 14 days, and
  recipients can decline.
- Two **right now** hands spawn a public voice event immediately, no poll.
  Signing up for an event for that game clears your hand; hands expire on
  their own.
- **Discord board**: **Admin → Settings → Discord → Features → Enable LFG
  board** makes the bot create and manage a forum channel where every
  forming group gets a post (LFG at one hand, upgraded to LFM at two).
  Posting is bot-only; replies stay open.

## Edge Cases

- **Zero or one nomination** at the deadline extends the phase once, then
  aborts the lineup instead of opening an empty vote.
- **Single voter** — percentages and match scores stay numeric.
- **Carryover** — below-threshold games from the most recent public
  decided lineup carry forward as suggestions; private lineups never
  contribute.
- **Reverted phases** pause auto-advance briefly so the lineup cannot
  bounce straight back.

## Next Steps

- [Channel Bindings](Channel-Bindings) — Bind the lineup channel and the LFG forum
- [Notifications and Reminders](Notifications-and-Reminders) — DM cadence and reminder rules
- [Events and Scheduling](Events-and-Scheduling) — Availability, reschedule polls, and the events a lineup creates
- [Game Library and IGDB](Game-Library-and-IGDB) — Steam linking, deal pricing and the game data behind Common Ground
