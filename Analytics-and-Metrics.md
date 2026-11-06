# Analytics and Metrics

Raid Ledger turns attendance, voice presence, Steam playtime and lineup
results into three kinds of insight: a community-wide **Insights** hub,
per-event metrics, and a **taste profile** for every player and game.

## Insights Hub

**Insights** in the top navigation (any signed-in member) opens
`/insights` with two tabs.

### Community tab

Built from a nightly snapshot; a **Run refresh now** button rebuilds it on
demand.

- **Key Insights** — short, generated headlines about the community.
- **Engagement Health** — an engagement trend over time.
- **Community Taste Overview** — the aggregate taste radar, an archetype
  distribution, an intensity histogram, taste leaders, and an 8-week
  taste drift chart for the top three axes.
- **Most-matched games by group size** — which games this community's
  lineups settle on at each roster size (needs decided lineups to
  populate).
- **When the Community Plays** — a day-by-hour heatmap and peak hours.
- **Community Social Graph** — who plays with whom, detected cliques and
  each member's top partners; a table view is available instead of the
  graph.
- **Players at risk of churn** — members whose activity is fading.

### Events tab

Attendance analytics across events (the old `/event-metrics` page
redirects here):

- **Attendance Summary** and **Attendance Trends** over the selected period.
- **Day-of-Week Activity**.
- **Per-Game Breakdown** — attendance by game, with a **Late %** bar (Late is part of attendance; events without a voice channel never show as late).
- **No-Show Patterns** with **Repeat Offenders**.
- **Reliability Leaderboard** — the members who show up when they sign up, with a sortable **Late** column.

## Per-Event Metrics

Each event page links to its metrics page (`/events/<id>/metrics`): an
attendance donut, a roster breakdown table, and a voice timeline showing
when each attendee joined and left voice. Attendance itself comes from
real voice presence — see [Roster Management](Roster-Management) for how
attendance and no-shows are recorded.

## Player Taste Profiles

Every member's profile page carries a **Taste Profile** section:

- A radar of taste axes (genre and play-style signals, including a
  dedicated FPS axis) built from attended events, Discord presence and
  Steam playtime.
- An **archetype** pill composed from the strongest axes and an intensity
  tier (for example "Hardcore Raider"), with an intensity badge (0–100)
  and a note on whether play is focused or varied.
- **Frequently plays with** — the member's top partners from the co-play
  graph, with a full list in a modal.
- **Game Activity**, hearted games, and the linked **Steam library** and
  **wishlist**.

Game pages show the same axes for the game itself, aggregated from the
community's play. The vectors, co-play graph and weekly intensity roll-up
are refreshed by scheduled jobs (listed under **Admin → Settings → General
→ Scheduled Jobs**); the profile fills in as members link Steam and attend
events.

Taste profiles feed the **Matches your taste** row and AI suggestions in
the [Community Lineup](Community-Lineup) and the similar-player
suggestions on LFG group pages.

## Next Steps

- [Events and Scheduling](Events-and-Scheduling) — Creating events
- [Roster Management](Roster-Management) — Attendance and no-show tracking
- [Community Lineup](Community-Lineup) — Common Ground scoring and cohort memory
- [Game Library and IGDB](Game-Library-and-IGDB) — Steam linking and game data
