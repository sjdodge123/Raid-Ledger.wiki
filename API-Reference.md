# API Reference

Raid Ledger is a JSON REST API. In a normal deployment the web server proxies `/api/` to the API, so every path below is called as `/api/<path>` (for example `GET /api/events`). Paths marked with `:id`-style segments take that value in the URL.

This page lists every endpoint the API serves today (633 of them), grouped by area. The test-only fixtures under `/admin/test/*` (available only when `DEMO_MODE=true`, admin-only, used by the automated smoke tests) are deliberately not listed, nor are the deprecated GitHub-token settings routes.

## Using the API

- **Sign in** with `POST /auth/local` (username + password), a one-time sign-in link (`POST /auth/redeem-magic-link`), or the Discord flow (`GET /auth/discord` → callback → `POST /auth/exchange-code`). All return a short-lived access token (1 hour) and set an `httpOnly` refresh cookie.
- **Send the access token** as `Authorization: Bearer <token>` on every request marked *Signed in* or higher.
- **Refresh** with `POST /auth/refresh` (cookie-based; rotates the cookie and returns a new access token). `POST /auth/logout` revokes the cookie for that device.
- Deactivated, kicked or banned accounts are refused (`403`) on every signed-in route even with a valid token. See [Authentication](Authentication).

### Auth column

| Value | Who may call it |
|---|---|
| *Public* | Anyone, no token. |
| *Public (richer when signed in)* | Anyone; a token returns more. |
| *Signed in* | Any member. |
| *Hub editor* / *Hub crest editor* / *Hub leader* / *Community hub leader* | A member holding that role on the hub named by `:id` (staff always qualify). See [Game Hubs and Plugins](Game-Hubs-and-Plugins). |
| *Operator* | Operator or admin role. |
| *Admin* | Admin role only. |
| *Companion device* / *Companion device or signed in* | The device token of a linked [Companion App](Companion-App) (or, where stated, a normal session). |
| *Valheim link token* | The per-server token used by the rl-valheim-link server mod. See [Valheim and Pelican Servers](Valheim-and-Pelican-Servers). |

Suffixes add a second condition:

- **plugin active (X)** — the plugin must be active, otherwise `403`.
- **hub's plugin active** — the plugin that owns the hub's kind must be active (`403` otherwise, `404` if no plugin claims it). Hidden hubs answer `404` to non-staff.
- **Calendar Sync on** — the admin has switched [Calendar Sync](Calendar-Sync) on; otherwise these routes answer `404`.
- **self-hosted only** — absent (`404`) on a managed cloud instance.

The Auth column is the route-level gate. Some handlers check further — for example only a lineup's creator or an operator may change its invitees — and answer `403` when the check fails.

## Health

### Health

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/` | Root. | Public |
| `GET` | `/health/live` | Liveness probe (no dependencies). | Public |
| `GET` | `/health/ready` | Readiness probe (checks database and Redis). | Public |
| `GET` | `/health` | Legacy health check (use /health/ready). | Public |

### System status

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/system/branding` | Public branding (community name, colours, logo). | Public |
| `GET` | `/system/status` | First-run flag, configured login providers, community name. | Public |

### Version

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/system/version` | Running version and commit. | Public |
| `GET` | `/admin/update-status` | Whether a newer release is available. | Admin |


## Authentication

### Session

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/auth/exchange-code` | Exchange the one-time code from an OAuth redirect for an access token. | Public |
| `GET` | `/auth/me` | Current user. | Signed in |
| `POST` | `/auth/redeem-intent` | Complete a deferred event signup started from a Discord embed. | Signed in |

### Local login and impersonation

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/auth/local` | Log in with username and password. | Public |
| `POST` | `/auth/impersonate/exit` | Return to your own session. | Public |
| `POST` | `/auth/impersonate/:userId` | Issue a token as another user (debugging). | Operator |
| `GET` | `/auth/users` | User list for the impersonation picker. | Operator |

### Refresh and logout

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/auth/refresh` | Rotate the refresh cookie and mint a new access token. | Public |
| `POST` | `/auth/logout` | Revoke this device's session and clear the cookie. | Public |

### Discord OAuth

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/auth/discord` | Start Discord login. | Public |
| `GET` | `/auth/discord/callback` | Discord login callback. | Public |
| `GET` | `/auth/discord/invite` | Initiate Discord OAuth with invite code in signed state. | Public |
| `GET` | `/auth/discord/silent` | Silent Discord re-authorisation (no prompt) when a session lapses. | Public |
| `GET` | `/auth/discord/link` | Initiate Discord OAuth for account linking. | Public |
| `GET` | `/auth/discord/link/callback` | Handle Discord OAuth callback for linking. | Public |

### Steam linking

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/auth/steam/link` | Start Steam linking. | Public |
| `GET` | `/auth/steam/link/callback` | Steam linking callback. | Public |
| `GET` | `/auth/steam/status` | Steam link status. | Signed in |
| `POST` | `/auth/steam/sync` | Sync Steam library and playtime. | Signed in |
| `POST` | `/auth/steam/sync-wishlist` | Sync Steam wishlist. | Signed in |
| `DELETE` | `/auth/steam/link` | Unlink Steam. | Signed in |

### Account linking

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/auth/discord/link/start` | Start linking Discord to the signed-in account. | Signed in |
| `POST` | `/auth/steam/link/start` | Start linking Steam to the signed-in account. | Signed in |

### Magic sign-in links

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/auth/redeem-magic-link` | Redeem a one-time sign-in link. | Public |


## Users

### My availability windows

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/users/me/availability` | List all availability windows for the current user. | Signed in |
| `GET` | `/users/me/availability/:id` | Get a specific availability window. | Signed in |
| `POST` | `/users/me/availability` | Create a new availability window. | Signed in |
| `PATCH` | `/users/me/availability/:id` | Update an existing availability window. | Signed in |
| `DELETE` | `/users/me/availability/:id` | Delete an availability window. | Signed in |

### Character detail

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/characters/:id` | Public character detail. | Public |

### My characters

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/users/me/characters` | Get all characters for the authenticated user. | Signed in |
| `POST` | `/users/me/characters` | Create a new character. | Signed in |
| `POST` | `/users/me/characters/import/wow` | Import a character from an external game API via adapter. | Signed in · plugin active (World of Warcraft) |
| `GET` | `/users/me/characters/:id` | Get a single character by ID. | Signed in |
| `PATCH` | `/users/me/characters/:id` | Update a character. | Signed in |
| `DELETE` | `/users/me/characters/:id` | Delete a character. | Signed in |
| `POST` | `/users/me/characters/:id/refresh` | Refresh a character's data from an external game API via adapter. | Signed in · plugin active (World of Warcraft) |
| `PATCH` | `/users/me/characters/:id/set-main` | Set a character as the main for its game. | Signed in |

### Feedback

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/feedback` | Send feedback to the admins. | Signed in |
| `GET` | `/feedback` | Read submitted feedback. | Admin |

### Notifications

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/notifications/game-mutes` | Games you have muted. | Signed in |
| `GET` | `/notifications/hub-mutes` | Hubs you have muted. | Signed in |
| `GET` | `/notifications` | Get all notifications for the current user (paginated). | Signed in |
| `GET` | `/notifications/unread/count` | Get unread notification count. | Signed in |
| `POST` | `/notifications/:id/read` | Mark a single notification as read. | Signed in |
| `POST` | `/notifications/read-all` | Mark all notifications as read. | Signed in |
| `GET` | `/notifications/preferences` | Get notification preferences for the current user. | Signed in |
| `PATCH` | `/notifications/preferences` | Update notification preferences. | Signed in |
| `GET` | `/notifications/channels` | Which notification channels are available to you. | Signed in |

### Taste profiles

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/users/:id/taste-profile` | A player's taste profile and archetype. | Signed in |
| `GET` | `/users/:id/similar-players` | Players with similar taste. | Signed in |

### My connection speed

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/users/me/connection-speed` | Your recorded connection speed. | Signed in |
| `PUT` | `/users/me/connection-speed` | Record a connection speed (needs speed-test consent). | Signed in |
| `PUT` | `/users/me/speed-test-consent` | Give or withdraw speed-test consent. | Signed in |
| `PUT` | `/users/me/download-eta-sharing` | "Share my download ETA with lineup rosters" — its own switch, default. | Signed in |

### User management (admin)

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/users/management` | All users with roles and status. | Admin |
| `PATCH` | `/users/:id/role` | Change a user's role. | Admin |
| `POST` | `/users/:id/reactivate` | Reactivate a deactivated user. | Admin |
| `DELETE` | `/users/:id` | Delete a user. | Admin |
| `DELETE` | `/users/:id/avatar` | Remove a user's custom avatar. | Operator |

### My game time

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/users/me/game-time` | Get current user's game time (composite view). | Signed in |
| `PUT` | `/users/me/game-time` | Save game time template. | Signed in |
| `PATCH` | `/users/me/game-time/confirm` | Confirm game time is still accurate without editing it. | Signed in |
| `PUT` | `/users/me/game-time/overrides` | Save per-hour date-specific overrides. | Signed in |
| `POST` | `/users/me/game-time/absences` | Create an absence range. | Signed in |
| `POST` | `/users/me/game-time/absences/:id/ignore` | Ignore an absence synced from your calendar. | Signed in |
| `DELETE` | `/users/me/game-time/absences/:id` | Delete an absence. | Signed in |
| `GET` | `/users/me/game-time/absences` | List current + future absences for current user. | Signed in |

### My profile

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/users/check-display-name` | Check if a display name is available. | Signed in |
| `PATCH` | `/users/me` | Update current user's profile (display name). | Signed in |
| `POST` | `/users/me/complete-onboarding` | Mark FTE onboarding as completed. | Signed in |
| `POST` | `/users/me/reset-onboarding` | Reset onboarding to allow wizard re-run. | Signed in |
| `GET` | `/users/me/discord-membership` | Check if current user is a Discord guild member. | Signed in |
| `GET` | `/users/me/preferences` | Get current user's preferences. | Signed in |
| `PATCH` | `/users/me/preferences` | Update a user preference. | Signed in |
| `DELETE` | `/users/me` | Self-delete account. | Signed in |
| `DELETE` | `/users/me/discord` | Unlink Discord from current user's account. | Signed in |
| `POST` | `/users/me/avatar` | Upload a custom avatar. | Signed in |
| `DELETE` | `/users/me/avatar` | Remove current user's custom avatar. | Signed in |

### Moderation (admin)

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/users/:id/kick` | Kick (lock out, keep data). | Admin |
| `POST` | `/users/:id/unkick` | Undo a kick. | Admin |
| `POST` | `/users/:id/ban` | Ban (lock out, optional data wipe). | Admin |
| `POST` | `/users/:id/unban` | Lift a ban. | Admin |
| `GET` | `/users/:id/admin-actions` | Moderation history for a user. | Admin |

### Players

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/users` | List players. | Public (richer when signed in) |
| `GET` | `/users/recent` | Recently joined players. | Public (richer when signed in) |
| `GET` | `/users/:id/profile` | Get a user's public profile by ID. | Public (richer when signed in) |
| `GET` | `/users/:id/characters` | Get a user's characters, optionally filtered by game. | Public (richer when signed in) |
| `GET` | `/users/:id/hearted-games` | Get games a user has hearted , paginated + steam filtered). | Public (richer when signed in) |
| `GET` | `/users/:id/steam-library` | Get a user's Steam library. | Public (richer when signed in) |
| `GET` | `/users/:id/steam-wishlist` | Get a user's Steam wishlist. | Public (richer when signed in) |
| `GET` | `/users/:id/activity` | Get a user's game activity. | Public (richer when signed in) |
| `GET` | `/users/:id/events/signups` | Get upcoming events a user has signed up for. | Public (richer when signed in) |


## Events

### Attendance analytics (operator)

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/analytics/attendance` | Attendance trend. | Operator |
| `GET` | `/analytics/attendance/users` | Per-player reliability. | Operator |
| `GET` | `/analytics/attendance/games` | Per-game attendance. | Operator |

### Event plans (poll-based scheduling)

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/event-plans/time-suggestions` | Get smart time suggestions for a game. | Public |
| `POST` | `/event-plans` | Create a new event plan and post a Discord poll. | Signed in |
| `GET` | `/event-plans/my-plans` | List all event plans. All authenticated users can view. | Signed in |
| `POST` | `/event-plans/from-event/:eventId` | Convert an existing event into an event plan (poll-based scheduling). | Signed in |
| `GET` | `/event-plans/:id` | Get a single event plan by ID. | Signed in |
| `GET` | `/event-plans/:id/poll-results` | Get poll results for an active plan. | Signed in |
| `PATCH` | `/event-plans/:id/cancel` | Cancel an active event plan. | Signed in |
| `PATCH` | `/event-plans/:id/restart` | Restart a cancelled or expired plan with a fresh Discord poll. | Signed in |

### Attendance and voice

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/events/:id/voice-sessions` | Voice sessions recorded for the event. | Signed in |
| `GET` | `/events/:id/voice-attendance` | Per-player voice attendance. | Signed in |
| `GET` | `/events/:id/metrics` | Attendance metrics. | Signed in |
| `GET` | `/events/:id/ad-hoc-roster` | Live roster of a Quick Play event. | Signed in |
| `GET` | `/events/:id/voice-channel` | Voice channel (and live members) for the event. | Public (richer when signed in) |
| `PATCH` | `/events/:id/attendance` | Mark attendance by hand. | Signed in |
| `GET` | `/events/:id/attendance` | Attendance records. | Signed in |

### Event detail

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/events/:id/detail` | Full event page payload. | Public (richer when signed in) |

### PUG invites

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/events/:id/pugs` | Create a PUG invite slot. | Signed in |
| `POST` | `/events/:id/invite-link` | Generate the event's shareable invite link. | Signed in |
| `GET` | `/events/:id/pugs` | List PUG slots. | Signed in |
| `PATCH` | `/events/:id/pugs/:pugId` | Update a PUG slot. | Signed in |
| `POST` | `/events/:id/pugs/:pugId/regenerate-code` | Regenerate the invite code. | Signed in |
| `DELETE` | `/events/:id/pugs/:pugId` | Delete a PUG slot. | Signed in |

### Signups and roster

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/events/:id/signup` | Sign up. | Signed in |
| `DELETE` | `/events/:id/signup` | Withdraw your signup. | Signed in |
| `GET` | `/events/:id/roster` | Roster with assignments. | Public (richer when signed in) |
| `PATCH` | `/events/:id/roster` | Update roster assignments. | Signed in |
| `DELETE` | `/events/:id/roster/me` | Leave the roster. | Signed in |
| `GET` | `/events/:id/roster/assignments` | Slot assignments. | Public (richer when signed in) |
| `GET` | `/events/:id/roster/availability` | Roster availability. | Signed in |
| `PATCH` | `/events/:id/signups/:signupId/confirm` | Confirm a tentative signup. | Signed in |
| `PATCH` | `/events/:id/signup/status` | Change your signup status (tentative / running late / …). | Signed in |
| `DELETE` | `/events/:id/signups/:signupId` | Remove a signup (host). | Signed in |

### Events

| Method | Path | What it does | Auth |
|---|---|---|---|
| `PATCH` | `/events/:id/series` | Edit the recurring series. | Signed in |
| `DELETE` | `/events/:id/series` | Delete the series. | Signed in |
| `PATCH` | `/events/:id/series/cancel` | Cancel the series. | Signed in |
| `POST` | `/events` | Create an event. | Signed in |
| `GET` | `/events` | List events (filters, pagination). | Public (richer when signed in) |
| `GET` | `/events/my-dashboard` | Your upcoming events and signups. | Signed in |
| `GET` | `/events/:id` | Event summary. | Public (richer when signed in) |
| `GET` | `/events/:id/activity` | Activity timeline. | Public (richer when signed in) |
| `GET` | `/events/:id/variant-context` | Game variant context for the signup form. | Signed in |
| `PATCH` | `/events/:id` | Edit an event. | Signed in |
| `PATCH` | `/events/:id/report-link` | Set or clear the event's report link (e.g. a log report). | Signed in |
| `GET` | `/events/:id/aggregate-game-time` | Roster game-time overlap. | Signed in |
| `PATCH` | `/events/:id/reschedule` | Reschedule (incl. host +15/+30 delay). | Signed in |
| `PATCH` | `/events/:id/cancel` | Cancel an event. | Signed in |
| `DELETE` | `/events/:id` | Delete an event. | Signed in |
| `POST` | `/events/:id/invite-member` | Invite a member to the event. | Signed in |
| `POST` | `/events/:id/share` | Create a share link. | Signed in |

### Invite links

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/invite/:code/og` | Render OG meta tags for social media crawlers. | Public |
| `GET` | `/invite/:code` | Resolve an invite code — public, no auth required. | Public |
| `POST` | `/invite/:code/claim` | Claim an invite code — requires authentication. | Signed in |

### Event templates

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/event-templates` | Save a template. | Signed in |
| `GET` | `/event-templates` | List templates. | Signed in |
| `DELETE` | `/event-templates/:id` | Delete a template. | Signed in |

### Series signup

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/events/:id/series/signup` | Your series signup state from this event forward. | Signed in |
| `POST` | `/events/:id/series/signup` | Sign up to the series from this event forward. | Signed in |
| `DELETE` | `/events/:id/series/signup` | Leave the series. | Signed in |


## Community lineups

### AI suggestions

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/lineups/:id/suggestions` | AI game suggestions for a lineup. | Signed in |

### Top pick

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/lineups/:id/star` | Set or clear your top pick. | Signed in |

### Lineups

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/lineups` | Create a new lineup (operator/admin). | Operator |
| `GET` | `/lineups/active` | Every lineup currently building or voting. | Signed in |
| `GET` | `/lineups/banner` | Lightweight banner for Games page. | Signed in |
| `GET` | `/lineups/common-ground` | Ownership overlap query. | Signed in |
| `GET` | `/lineups/:id` | Lineup detail by ID. | Signed in |
| `GET` | `/lineups/:id/participants` | Lineup participants. | Signed in |
| `GET` | `/lineups/:id/cohort-memory` | Games this exact roster has played before. | Signed in |
| `POST` | `/lineups/:id/vote` | Toggle a vote on a game. | Signed in |
| `POST` | `/lineups/:id/nominate` | Add a game to a lineup. | Signed in |
| `DELETE` | `/lineups/:id/nominations/:gameId` | Remove a nomination. | Signed in |
| `POST` | `/lineups/:id/abort` | Force-archive a lineup (operator/admin). | Operator |
| `PATCH` | `/lineups/:id/status` | Transition status (operator/admin). | Operator |
| `PATCH` | `/lineups/:id/metadata` | Update title/description. | Signed in |
| `GET` | `/lineups/:id/matches` | Grouped matches for the decided view. | Signed in |
| `POST` | `/lineups/:id/matches/:matchId/join` | Join a decided match. | Signed in |
| `POST` | `/lineups/:id/matches/:matchId/advance` | Advance a match to scheduling (operator). | Operator |
| `GET` | `/lineups/:id/activity` | Activity timeline for a lineup. | Signed in |
| `POST` | `/lineups/:id/invitees` | Add invitees to a private lineup. | Signed in |
| `PATCH` | `/lineups/:id/public-share` | Toggle the public share page. | Operator |
| `DELETE` | `/lineups/:id/invitees/:userId` | Remove an invitee. | Signed in |

### Public share pages

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/lineups/public/:slug/og` | OG meta tag HTML for social-media crawlers. | Public |
| `GET` | `/lineups/public/:slug` | Public JSON view of a community lineup. | Public |

### Scheduling banner

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/scheduling/banner` | Banner for events page. Anonymous returns null. | Public (richer when signed in) |

### Scheduling polls

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/lineups/:lineupId/schedule/:matchId` | Full poll page. | Public (richer when signed in) |
| `POST` | `/lineups/:lineupId/schedule/:matchId/suggest` | Suggest a slot. | Signed in |
| `POST` | `/lineups/:lineupId/schedule/:matchId/vote` | Toggle a vote. | Signed in |
| `POST` | `/lineups/:lineupId/schedule/:matchId/create-event` | Create event. | Signed in |
| `POST` | `/lineups/:lineupId/schedule/:matchId/cancel` | Cancel poll (operator). | Operator |
| `POST` | `/lineups/:lineupId/schedule/:matchId/remind` | Send a reminder to poll members. | Signed in |
| `POST` | `/lineups/:lineupId/schedule/:matchId/rally` | Nudge every member who has not voted (organiser). | Signed in |
| `POST` | `/lineups/:lineupId/schedule/:matchId/members` | Enrol members in the poll. | Signed in |
| `DELETE` | `/lineups/:lineupId/schedule/:matchId/members/:userId` | Remove a participant from a scheduling poll. | Signed in |
| `DELETE` | `/lineups/:lineupId/schedule/:matchId/votes` | Retract all votes. | Signed in |
| `GET` | `/lineups/:lineupId/schedule/:matchId/availability` | Heatmap data. | Signed in |
| `GET` | `/lineups/:lineupId/schedule/:matchId/other-polls` | Other polls. | Signed in |

### Standalone scheduling polls

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/scheduling-polls/:matchId/reopen-lock-in` | Reopen a poll stuck in lock-in. | Admin |
| `GET` | `/scheduling-polls/share/:token` | Preview a poll share link. | Public |
| `POST` | `/scheduling-polls/share/:token/join` | Join a poll through its share link. | Signed in |
| `GET` | `/scheduling-polls/active` | Active standalone polls. | Signed in |
| `POST` | `/scheduling-polls/:matchId/share-token/reset` | Rotate a private poll's share link (creator or admin). | Signed in |
| `POST` | `/scheduling-polls/:matchId/complete` | Mark a standalone poll complete. | Signed in |
| `POST` | `/scheduling-polls/:matchId/lock-in` | Lock in a poll's time. | Signed in |
| `POST` | `/scheduling-polls/:matchId/reschedule-lock-in` | Lock in a reschedule poll. | Signed in |
| `POST` | `/scheduling-polls` | Create a standalone poll. | Signed in |

### Submit nominations / votes

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/lineups/:id/submit-votes` | Mark your votes as submitted. | Signed in |

### Tie readiness

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/lineups/:id/tie-readiness` | Readiness comparison for a tied lineup. | Signed in |

### Tiebreakers

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/lineups/:id/tiebreaker` | Tiebreaker detail. | Signed in |
| `POST` | `/lineups/:id/tiebreaker` | Start a tiebreaker mode. | Signed in |
| `POST` | `/lineups/:id/tiebreaker/pick` | Pick one of the tied games. | Signed in |
| `POST` | `/lineups/:id/tiebreaker/pick/undo` | Reverse a pending pick. | Signed in |
| `POST` | `/lineups/:id/tiebreaker/dismiss` | Dismiss (operator). | Operator |
| `POST` | `/lineups/:id/tiebreaker/bracket-vote` | Vote on matchup. | Signed in |
| `POST` | `/lineups/:id/tiebreaker/veto` | Submit a veto. | Signed in |
| `POST` | `/lineups/:id/tiebreaker/resolve` | Force-resolve (operator). | Operator |


## Looking for group (LFG)

### Lineup → LFG bridge

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/lfg/bridge/:lineupId` | Losing nominations you can turn into an LFG hand. | Signed in |

### LFG intents and groups

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/lfg/:gameId/start-now` | Start this group playing right now. | Signed in |
| `POST` | `/lfg` | Raise a hand for a game (post an LFG intent). | Signed in |
| `GET` | `/lfg` | Active intents grouped by game, busiest first. | Signed in |
| `GET` | `/lfg/hearted` | Cold-start read: hearted games the caller has not posted an intent for. | Signed in |
| `GET` | `/lfg/offers` | Quick Play sessions that could satisfy your intent. | Signed in |
| `GET` | `/lfg/:gameId` | Group detail. 200 with a zero-count group when nobody is looking. | Signed in |
| `GET` | `/lfg/:gameId/overlap` | Group-page read: the windows the live roster could all play in. | Signed in |
| `GET` | `/lfg/:gameId/history` | Group-page read: past scheduled events and Quick Play sessions. | Signed in |
| `GET` | `/lfg/:gameId/suggestions` | Group-page read: players who might want in on this group. | Signed in |
| `DELETE` | `/lfg/:gameId` | Withdraw the caller's own intent. | Signed in |
| `POST` | `/lfg/:gameId/invites` | Invite a suggested player to the group (DM). | Signed in |
| `POST` | `/lfg/:gameId/convert` | Record that this group converted into a poll or an event. | Signed in |


## Games

### Game taste profile

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/games/:id/taste-profile` | A game's taste profile. | Signed in |

### Game taste vectors (admin)

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/games/:id/taste-vector` | Raw taste vector for a game. | Admin |
| `POST` | `/games/similar` | Games similar to a given vector. | Admin |

### Lookup

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/games/lookup-by-name` | Look up games by name. | Signed in |
| `GET` | `/games/slug/:slug` | Resolve a game slug. | Signed in |

### Install size

| Method | Path | What it does | Auth |
|---|---|---|---|
| `PUT` | `/games/:id/install-size` | Record an install size. | Signed in |

### Game library

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/games/configured` | Returns enabled games with config columns. | Public |
| `GET` | `/games/search` | Search for games by name. | Public (richer when signed in) |
| `GET` | `/games/discover` | Returns category rows for the browse page. | Public (richer when signed in) |
| `GET` | `/games/:id/event-types` | Returns event types for a game. | Public |
| `GET` | `/games/interest/batch` | Batch interest check. | Signed in |
| `GET` | `/games/pricing/batch` | Batch pricing. | Public |
| `GET` | `/games/by-steam-id/:steamAppId` | Lookup or discover game. | Public |
| `GET` | `/games/:id/activity` | Community activity for a game. | Public (richer when signed in) |
| `GET` | `/games/:id/now-playing` | Users currently playing this game. | Public (richer when signed in) |
| `GET` | `/games/:id/pricing` | ITAD price overview for a game. | Public |
| `GET` | `/games/:id` | Full game detail. | Public (richer when signed in) |
| `GET` | `/games/:id/streams` | Live Twitch streams for a game (SWR cached). | Public |
| `GET` | `/games/:id/interest` | Get interest status for a game. | Signed in |
| `POST` | `/games/:id/want-to-play` | Toggle want-to-play on. | Signed in |
| `DELETE` | `/games/:id/want-to-play` | Remove want-to-play. | Signed in |
| `POST` | `/games/sync-popular` | Admin-only: enqueue IGDB sync. | Admin |

### Game notification mute

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/games/:id/notification-mute` | Mute notifications for a game. | Signed in |
| `DELETE` | `/games/:id/notification-mute` | Unmute a game. | Signed in |


## Game hubs

### Hub administration (operator)

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/hubs` | List every hub. | Operator |
| `GET` | `/admin/hubs/proposals` | Pending hub proposals. | Operator |
| `POST` | `/admin/hubs/proposals/:id/approve` | Approve a hub proposal. | Operator |
| `POST` | `/admin/hubs/proposals/:id/reject` | Reject a hub proposal. | Operator |
| `POST` | `/admin/hubs` | Create a hub. | Operator |

### Community hubs

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/hubs` | Community hub directory. | Signed in |
| `GET` | `/hubs/by-game/:gameId` | Hubs for a game. | Signed in |
| `PATCH` | `/hubs/:id` | Edit the hub blurb. | Hub editor |
| `POST` | `/hubs/:id/join` | Join a hub. | Signed in |
| `DELETE` | `/hubs/:id/join` | Leave a hub. | Signed in |
| `DELETE` | `/hubs/:id/members/:userId` | Remove a member. | Hub editor |
| `PATCH` | `/hubs/:id/members/:userId/role` | Change a member's hub role. | Community hub leader |
| `GET` | `/hubs/:id/bans` | Banned members. | Hub editor |
| `PUT` | `/hubs/:id/bans/:userId` | Ban a member from the hub. | Hub editor |
| `DELETE` | `/hubs/:id/bans/:userId` | Lift a hub ban. | Hub editor |
| `POST` | `/hubs/:id/leader` | Transfer hub leadership. | Community hub leader |
| `PATCH` | `/hubs/:id/status` | Archive or reopen a hub. | Community hub leader |

### Hub proposals

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/hubs/proposals` | Propose a new hub. | Signed in |
| `GET` | `/hubs/proposals/mine` | Your hub proposals. | Signed in |
| `DELETE` | `/hubs/proposals/:id` | Withdraw a proposal. | Signed in |

### Auto-membership and join prompts

| Method | Path | What it does | Auth |
|---|---|---|---|
| `PATCH` | `/hubs/:id/auto-membership` | Set a community hub's auto-membership mode (off, suggest or auto). | Community hub leader |
| `GET` | `/users/me/hub-join-prompts` | Hubs suggested for you to join. | Signed in |
| `POST` | `/users/me/hub-join-prompts/:id/accept` | Accept a join prompt. | Signed in |
| `POST` | `/users/me/hub-join-prompts/:id/dismiss` | Dismiss a join prompt. | Signed in |

### Hub invite links

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/hubs/invites/:token` | Preview a hub invite link. | Public (richer when signed in) |
| `POST` | `/hubs/invites/:token/join` | Join a hub through an invite link. | Signed in |
| `GET` | `/hubs/:id/invites` | The hub's invite links. | Signed in |
| `POST` | `/hubs/:id/invites` | Create an invite link. | Signed in |
| `DELETE` | `/hubs/:id/invites/:inviteId` | Revoke an invite link. | Signed in |

### Crest

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/guilds/:id/crest` | The hub crest. | Hub crest editor · hub's plugin active |
| `PUT` | `/guilds/:id/crest` | Choose the active crest: a preset, the uploaded image, or none. | Hub crest editor · hub's plugin active |
| `POST` | `/guilds/:id/crest/upload` | Upload a crest image (≤ 1 MiB). | Hub crest editor · hub's plugin active |
| `POST` | `/guilds/:id/crest/from-gallery` | Use a picture from the hub gallery as the crest. | Hub crest editor · hub's plugin active |
| `DELETE` | `/guilds/:id/crest/upload` | Remove the uploaded crest. | Hub crest editor · hub's plugin active |

### Discord channel

WoW guild hubs also answer the same routes under `/plugins/wow/guilds/:id/discord…`.

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/guilds/:id/discord` | The hub's mirrored Discord channel. | Signed in · hub's plugin active |
| `GET` | `/guilds/:id/discord/channels` | Channels the hub can bind. | Hub leader · hub's plugin active |
| `PUT` | `/guilds/:id/discord/channel` | Bind the hub to a Discord channel. | Hub leader · hub's plugin active |
| `DELETE` | `/guilds/:id/discord/channel` | Unbind the hub's Discord channel. | Hub leader · hub's plugin active |
| `POST` | `/guilds/:id/discord/welcome` | Re-post the hub welcome embed in the bound channel. | Hub leader · hub's plugin active |

### Gallery — Discord media channel

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/guilds/:id/media-channel` | The Discord channel the gallery imports pictures from. | Hub leader · hub's plugin active |
| `PUT` | `/guilds/:id/media-channel` | Set the gallery's Discord media channel. | Hub leader · hub's plugin active |
| `DELETE` | `/guilds/:id/media-channel` | Clear the media channel. | Hub leader · hub's plugin active |
| `POST` | `/guilds/:id/media-channel/backfill` | Import past pictures from the media channel. | Hub leader · hub's plugin active |
| `GET` | `/guilds/:id/media-channel/backfill` | Backfill progress. | Hub leader · hub's plugin active |

### Hub pages

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/guilds/mine` | Hubs you belong to. | Signed in |
| `POST` | `/guilds/:id/notification-mute` | Mute this hub's notifications. | Signed in · hub's plugin active |
| `DELETE` | `/guilds/:id/notification-mute` | Unmute this hub. | Signed in |
| `GET` | `/guilds/onboarding` | Hub onboarding tips you have seen or dismissed. | Signed in |
| `POST` | `/guilds/onboarding/:key/dismiss` | Dismiss an onboarding tip. | Signed in |
| `DELETE` | `/guilds/onboarding/:key/dismiss` | Restore an onboarding tip. | Signed in |
| `GET` | `/guilds/taggable` | Hubs you can tag an event with. | Signed in |
| `GET` | `/guilds/:id` | Hub page. | Signed in · hub's plugin active |
| `GET` | `/guilds/:id/raids` | Hub events. | Signed in · hub's plugin active |
| `GET` | `/guilds/:id/profile` | Hub profile. | Signed in · hub's plugin active |
| `PATCH` | `/guilds/:id/profile` | Edit the hub profile. | Hub editor · hub's plugin active |
| `PATCH` | `/guilds/:id/widget-prefs` | Save (or reset) the Overview widget layout. | Hub editor · hub's plugin active |
| `PATCH` | `/guilds/:id/name` | Rename the hub (or reset a server hub to its server name). | Community hub leader · hub's plugin active |
| `GET` | `/guilds/:id/editors` | Hub editors. | Signed in · hub's plugin active |
| `POST` | `/guilds/:id/editors` | Add a hub editor. | Signed in · hub's plugin active |
| `DELETE` | `/guilds/:id/editors/:editorId` | Remove a hub editor. | Signed in · hub's plugin active |
| `PATCH` | `/guilds/:id/hidden` | Hide or unhide the hub. | Admin · hub's plugin active |
| `GET` | `/hubs/:id/polls` | The hub's scheduling polls. | Signed in |

### Posts

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/guilds/:id/posts` | Hub posts, newest first. | Signed in · hub's plugin active |
| `GET` | `/guilds/:id/posts/composer` | Composer defaults (Discord relay state). | Hub editor · hub's plugin active |
| `GET` | `/guilds/:id/posts/:postId` | One post. | Signed in · hub's plugin active |
| `POST` | `/guilds/:id/posts` | Publish a post (notifies members; optionally relays to Discord). | Hub editor · hub's plugin active |
| `PATCH` | `/guilds/:id/posts/:postId` | Edit a post. | Hub editor · hub's plugin active |
| `DELETE` | `/guilds/:id/posts/:postId` | Delete a post. | Hub editor · hub's plugin active |

### Session note

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/guilds/:id/session-note` | The hub session note (checklist). | Signed in · hub's plugin active |
| `PUT` | `/guilds/:id/session-note` | Save the session note. | Hub editor · hub's plugin active |
| `DELETE` | `/guilds/:id/session-note` | Clear the session note. | Hub editor · hub's plugin active |
| `PATCH` | `/guilds/:id/session-note/items/:itemId` | Tick or untick a checklist item. | Signed in · hub's plugin active |

### Gallery

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/hubs/:guildId/media/:id/:variant` | Gallery picture bytes. | Signed in |
| `POST` | `/hubs/:guildId/media` | Upload a picture to the gallery. | Signed in |
| `GET` | `/hubs/:guildId/media` | Gallery pictures, newest first. | Signed in |
| `GET` | `/hubs/:guildId/media/:id` | One gallery picture. | Signed in |
| `PATCH` | `/hubs/:guildId/media/:id` | Hide or unhide a picture. | Signed in |
| `DELETE` | `/hubs/:guildId/media/:id` | Delete a picture. | Signed in |

### Steam achievements

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/hubs/:guildId/steam-stats` | Steam achievement stats for the hub's game. | Signed in |


## Calendar Sync

### Connected calendars

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/users/me/calendars/apple` | Connect an Apple (iCloud) calendar. | Signed in · Calendar Sync on |
| `GET` | `/users/me/calendars` | Calendar Sync overview: connections and whether the feature is on. | Signed in |
| `DELETE` | `/users/me/calendars/:id` | Disconnect a calendar. | Signed in |
| `PUT` | `/users/me/calendars/settings` | Save which connected calendars are read for busy time. | Signed in · Calendar Sync on |
| `GET` | `/users/me/calendars/:id/calendars` | Calendars available on a connection. | Signed in · Calendar Sync on |
| `POST` | `/users/me/calendars/:id/sync` | Sync a connection now. | Signed in · Calendar Sync on |
| `PATCH` | `/users/me/calendars/:id` | Update a connection's settings. | Signed in · Calendar Sync on |
| `GET` | `/users/me/calendars/oauth/:provider/start` | Start connecting a Google or Microsoft calendar. | Signed in · Calendar Sync on |
| `GET` | `/calendar-sync/oauth/:provider/callback` | Calendar provider OAuth callback. | Public |

### Subscription feed

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/cal/u/:file` | Personal subscription feed (ICS) addressed by its secret file name. | Public |
| `GET` | `/users/me/calendars/feed` | Your subscription feed URL. | Signed in · Calendar Sync on |
| `POST` | `/users/me/calendars/feed` | Create or reset your subscription feed URL. | Signed in · Calendar Sync on |
| `DELETE` | `/users/me/calendars/feed` | Revoke your subscription feed. | Signed in · Calendar Sync on |

### Calendar Sync settings (admin)

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/settings/calendar-sync` | Calendar Sync settings. | Admin |
| `PUT` | `/admin/settings/calendar-sync` | Update Calendar Sync settings (omitted fields unchanged, empty string clears). | Admin |

### Per-event calendar copies

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/users/me/calendars/events/:eventId` | Where this event was copied into your calendars. | Signed in |
| `POST` | `/users/me/calendars/events/:eventId/undo` | Remove this event's copies from your calendars. | Signed in · Calendar Sync on |
| `GET` | `/events/:id/ics` | Download one event as an .ics file. | Public (richer when signed in) |


## Companion app

### Uploads

| Method | Path | What it does | Auth |
|---|---|---|---|
| `PUT` | `/companion/v1/blobs/:sha256` | Upload one content-addressed image (screenshots, save thumbnails). | Companion device or signed in |
| `GET` | `/companion/v1/config` | Companion configuration (what this instance accepts). | Public (companion token optional) |
| `POST` | `/companion/v1/messages/:contract` | Upload one message (LedgerLink export, BG3 save, …) under a named contract. | Companion device or signed in |

### Device linking

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/companion/v1/devices/link` | Start a device link; returns a code to approve in the browser. | Public |
| `POST` | `/companion/v1/devices/link/poll` | The app polls until the link is approved or denied. | Public |
| `POST` | `/companion/v1/devices/link/decision` | Approve or deny a pending device link. | Signed in |
| `POST` | `/companion/v1/devices/link/preview` | Preview a pending device link before deciding. | Signed in |

### Devices

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/companion/v1/device` | The calling device's own record. | Companion device |
| `GET` | `/companion/v1/devices` | Your linked devices. | Signed in |
| `PATCH` | `/companion/v1/devices/:id` | Rename a device. | Signed in |
| `DELETE` | `/companion/v1/devices/:id` | Revoke a device. | Signed in |


## Discord

### Channels (operator)

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/discord/channels` | Operator-scoped text channel list. | Operator |

### Server members

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/discord/members/list` | List Discord server members (initial load for Invite modal). | Signed in |
| `GET` | `/discord/members/search` | Search Discord server members by username query. | Signed in |

### Server membership

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/discord/server-invite` | Generate a Discord server invite URL for the current user. | Signed in |
| `GET` | `/discord/guild-membership` | Check if the current user is already a member of the Discord server. | Signed in |

### Mirrored threads

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/discord/threads/:threadId/messages` | One page of a mirrored thread, ascending by snowflake. | Signed in |


## Plugins

### AI Features (admin)

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/ai/status` | Provider connectivity and current model. | Admin · plugin active (AI Features) |
| `POST` | `/admin/ai/test-connection` | Test provider connectivity. | Admin · plugin active (AI Features) |
| `GET` | `/admin/ai/usage` | Usage statistics from the DB. | Admin · plugin active (AI Features) |
| `GET` | `/admin/ai/features` | Read AI feature toggle states. | Admin · plugin active (AI Features) |
| `PUT` | `/admin/ai/features` | Update AI feature toggles. | Admin · plugin active (AI Features) |
| `POST` | `/admin/ai/test-chat` | Send a test message to the active LLM. | Admin · plugin active (AI Features) |

### AI providers (admin)

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/ai/providers` | List all providers with status. | Admin · plugin active (AI Features) |
| `POST` | `/admin/ai/providers/:key/configure` | Save provider config. | Admin · plugin active (AI Features) |
| `POST` | `/admin/ai/providers/:key/activate` | Set as active provider. | Admin · plugin active (AI Features) |
| `POST` | `/admin/ai/providers/ollama/setup` | Start async Docker setup. | Admin · plugin active (AI Features) · self-hosted only |
| `POST` | `/admin/ai/providers/ollama/stop` | Stop Ollama (Docker or native). | Admin · plugin active (AI Features) · self-hosted only |

### Plugin management (admin)

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/plugins` | List plugins with status. | Admin |
| `POST` | `/admin/plugins/:slug/install` | Install a plugin. | Admin |
| `POST` | `/admin/plugins/:slug/uninstall` | Uninstall a plugin. | Admin |
| `POST` | `/admin/plugins/:slug/activate` | Activate a plugin. | Admin |
| `POST` | `/admin/plugins/:slug/deactivate` | Deactivate a plugin. | Admin |

### World of Warcraft — Blizzard data

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/blizzard/realms` | Realm list. | Public · plugin active (World of Warcraft) |
| `GET` | `/blizzard/character-preview` | Preview a Battle.net character before import. | Signed in · plugin active (World of Warcraft) |
| `GET` | `/blizzard/instances` | Dungeon / raid list. | Public · plugin active (World of Warcraft) |
| `GET` | `/blizzard/instance/:id` | Instance detail. | Public · plugin active (World of Warcraft) |

### World of Warcraft — boss encounters

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/plugins/wow-classic/instances/:id/bosses` | Bosses in an instance. | Public · plugin active (World of Warcraft) |
| `GET` | `/plugins/wow-classic/bosses/:id/loot` | Loot table for a boss. | Public · plugin active (World of Warcraft) |

### World of Warcraft — dungeon quests

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/plugins/wow-classic/instances/:id/quests` | Quests for an instance. | Public · plugin active (World of Warcraft) |
| `GET` | `/plugins/wow-classic/quests/:questId/chain` | Quest chain. | Public · plugin active (World of Warcraft) |
| `GET` | `/plugins/wow-classic/instances/:id/quests/enriched` | Quests with enrichment. | Public · plugin active (World of Warcraft) |

### World of Warcraft — quest progress

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/plugins/wow-classic/events/:eventId/quest-progress` | Roster quest progress for an event. | Signed in · plugin active (World of Warcraft) |
| `GET` | `/plugins/wow-classic/events/:eventId/quest-coverage` | Quest coverage for an event. | Signed in · plugin active (World of Warcraft) |
| `PUT` | `/plugins/wow-classic/events/:eventId/quest-progress` | Update quest progress. | Signed in · plugin active (World of Warcraft) |


## Plugins — Pelican game servers

### Server hubs

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/plugins/pelican/hubs/:id/join` | Join a server hub. | Signed in · plugin active (Pelican) |
| `DELETE` | `/plugins/pelican/hubs/:id/join` | Leave a server hub. | Signed in · plugin active (Pelican) |
| `GET` | `/plugins/pelican/hubs/:id/quick-play` | This server's recent Quick Play sessions. | Signed in · plugin active (Pelican) |

### Panel connection (admin)

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/plugins/pelican/config` | Panel URL and whether an API key is stored. | Admin · plugin active (Pelican) |
| `PUT` | `/admin/plugins/pelican/config` | Save the panel URL / API key. | Admin · plugin active (Pelican) |
| `POST` | `/admin/plugins/pelican/test` | Test the stored panel connection. | Admin · plugin active (Pelican) |
| `POST` | `/admin/plugins/pelican/sync` | Sync servers from the panel now. | Admin · plugin active (Pelican) |

### Servers (admin)

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/plugins/pelican/servers` | Every synced server (missing ones included). | Admin · plugin active (Pelican) |
| `PATCH` | `/admin/plugins/pelican/servers/:id` | Set a server's game, calendar visibility and Quick Play options. | Admin · plugin active (Pelican) |

### Server schedule and status

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/game-servers/calendar` | Server schedules for the calendar layer. | Signed in |
| `GET` | `/game-servers/status` | Live server status. | Signed in |


## Plugins — Valheim

### Character claims

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/plugins/valheim/armory/characters/:id/claim` | Claim an unclaimed character. | Signed in · plugin active (Valheim) |
| `PUT` | `/admin/plugins/valheim/armory/characters/:id/owner` | Assign or unassign a character's owner. | Admin · plugin active (Valheim) |
| `GET` | `/admin/plugins/valheim/armory/characters/:id/claim-events` | A character's claim history. | Admin · plugin active (Valheim) |

### Map

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/plugins/valheim/armory/servers/:serverId/blobs/:sha256` | Map image bytes. | Signed in · plugin active (Valheim) |
| `GET` | `/plugins/valheim/armory/characters/:id/maps/:mapId/base-map` | Base map image (masked to what the viewer may see). | Signed in · plugin active (Valheim) |
| `GET` | `/plugins/valheim/armory/characters/:id/maps/:mapId/fog` | Fog-of-war layer. | Signed in · plugin active (Valheim) |
| `GET` | `/plugins/valheim/armory/servers/:serverId/pins` | Map pins of characters on one world. | Signed in · plugin active (Valheim) |
| `GET` | `/plugins/valheim/armory/servers/:serverId/portals` | Portals on the world. | Signed in · plugin active (Valheim) |

### Characters

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/plugins/valheim/armory/characters` | Characters on the server(s). | Signed in · plugin active (Valheim) |
| `GET` | `/plugins/valheim/armory/servers/:serverId/claim-status` | Claim banner state for the viewer. | Signed in · plugin active (Valheim) |
| `GET` | `/plugins/valheim/armory/characters/:id` | One character sheet. | Signed in · plugin active (Valheim) |
| `GET` | `/plugins/valheim/armory/characters/:id/maps/:mapId` | Map metadata. | Signed in · plugin active (Valheim) |
| `GET` | `/admin/plugins/valheim/armory/characters` | Character owner management list. | Admin · plugin active (Valheim) |

### Deaths

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/plugins/valheim/armory/servers/:serverId/deaths` | Per-player death counts. | Signed in · plugin active (Valheim) |
| `GET` | `/plugins/valheim/armory/servers/:serverId/deaths/pins` | Death pins on the world map. | Signed in · plugin active (Valheim) |

### Materials

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/plugins/valheim/armory/servers/:serverId/materials` | Shared and personal material totals. | Signed in · plugin active (Valheim) |
| `GET` | `/plugins/valheim/armory/servers/:serverId/containers` | Chests and their positions. | Signed in · plugin active (Valheim) |
| `GET` | `/plugins/valheim/armory/servers/:serverId/containers/:key` | One chest's contents. | Signed in · plugin active (Valheim) |
| `GET` | `/plugins/valheim/armory/servers/:serverId/chest-focus` | Focus a chest on the map. | Signed in · plugin active (Valheim) |

### Planner

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/plugins/valheim/armory/servers/:serverId/recipes` | Planner catalogue (items, pieces, stations). | Signed in · plugin active (Valheim) |
| `GET` | `/plugins/valheim/armory/servers/:serverId/recipes/plan` | Plan crafting targets against stock. | Signed in · plugin active (Valheim) |
| `GET` | `/plugins/valheim/armory/servers/:serverId/recipes/stock` | Your stock totals for the planner. | Signed in · plugin active (Valheim) |
| `GET` | `/plugins/valheim/armory/servers/:serverId/recipes/:prefab/tree` | Craft tree for one item. | Signed in · plugin active (Valheim) |

### rl-valheim-link mod ingest

| Method | Path | What it does | Auth |
|---|---|---|---|
| `PUT` | `/plugins/valheim/link/blobs/:sha256` | The server mod uploads one map image. | Valheim link token |
| `POST` | `/plugins/valheim/link/messages/:kind` | The server mod uploads one snapshot (characters, map, chests, …). | Valheim link token |

### Link tokens (admin)

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/plugins/valheim/link-tokens` | Link-token status of every Valheim server. | Admin · plugin active (Valheim) |
| `GET` | `/admin/plugins/valheim/link-tokens/:id` | One server's token status (never the secret). | Admin · plugin active (Valheim) |
| `POST` | `/admin/plugins/valheim/link-tokens/:id` | Issue a link token. | Admin · plugin active (Valheim) |
| `POST` | `/admin/plugins/valheim/link-tokens/:id/rotate` | Rotate a link token. | Admin · plugin active (Valheim) |
| `DELETE` | `/admin/plugins/valheim/link-tokens/:id` | Revoke a link token. | Admin · plugin active (Valheim) |


## Plugins — Baldur's Gate 3

### Campaigns

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/plugins/bg3/hubs/:hubId/campaigns` | Create a campaign. | Signed in · plugin active (Baldur's Gate 3) |
| `PATCH` | `/plugins/bg3/campaigns/:campaignId` | Edit a campaign. | Signed in · plugin active (Baldur's Gate 3) |
| `PUT` | `/plugins/bg3/me/campaign-keys/:campaignKey` | Attach one of your save lines to a campaign. | Signed in · plugin active (Baldur's Gate 3) |
| `DELETE` | `/plugins/bg3/me/campaign-keys/:campaignKey` | Detach a save line. | Signed in · plugin active (Baldur's Gate 3) |
| `PUT` | `/plugins/bg3/me/default-campaign` | Set your default campaign for new saves. | Signed in · plugin active (Baldur's Gate 3) |

### My saves

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/plugins/bg3/me/saves` | Your uploaded saves. | Signed in · plugin active (Baldur's Gate 3) |
| `GET` | `/plugins/bg3/me/saves/:saveId/thumbnail` | A save's thumbnail. | Signed in · plugin active (Baldur's Gate 3) |
| `DELETE` | `/plugins/bg3/me/data` | Delete all your BG3 data. | Signed in |
| `POST` | `/plugins/bg3/me/saves/remove` | Remove selected saves. | Signed in |

### Character claims

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/plugins/bg3/campaigns/:campaignId/claims` | Claim a party character. | Signed in · plugin active (Baldur's Gate 3) |
| `DELETE` | `/plugins/bg3/campaigns/:campaignId/claims/:slotKey` | Clear a character claim. | Signed in · plugin active (Baldur's Gate 3) |

### Campaign hub

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/plugins/bg3/hubs/:hubId/campaigns` | The hub's campaigns. | Signed in · plugin active (Baldur's Gate 3) |
| `GET` | `/plugins/bg3/hubs/:hubId/snapshot` | Latest party snapshot. | Signed in · plugin active (Baldur's Gate 3) |
| `GET` | `/plugins/bg3/hubs/:hubId/campaigns/:campaignId/sessions` | Session history of a campaign. | Signed in · plugin active (Baldur's Gate 3) |
| `GET` | `/plugins/bg3/hubs/:hubId/saves/:saveId/thumbnail` | A save's thumbnail. | Signed in · plugin active (Baldur's Gate 3) |
| `PUT` | `/plugins/bg3/hubs/:hubId/settings` | Campaign tab settings. | Signed in · plugin active (Baldur's Gate 3) |


## Plugins — World of Warcraft

### LedgerLink addon import

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/admin/plugins/wow/characters/:id/unlink` | Unlink a character's addon-imported data. | Admin · plugin active (World of Warcraft) |
| `POST` | `/plugins/wow/characters/addon-import` | Create a character from a LedgerLink export. | Signed in · plugin active (World of Warcraft) |
| `POST` | `/plugins/wow/characters/:id/addon-import` | Update a character from a LedgerLink export. | Signed in · plugin active (World of Warcraft) |

### Character quests

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/plugins/wow/characters/:id/quests` | A character's quests (if not hidden). | Public · plugin active (World of Warcraft) |

### Event readiness

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/plugins/wow-classic/events/:eventId/quest-readiness` | Roster quest readiness for an event. | Signed in · plugin active (World of Warcraft) |
| `GET` | `/plugins/wow-classic/events/:eventId/raid-readiness` | Roster raid readiness for an event. | Signed in · plugin active (World of Warcraft) |
| `GET` | `/plugins/wow-classic/events/:eventId/quest-prereqs/me` | Your quest prerequisites for an event. | Signed in · plugin active (World of Warcraft) |

### WoW: Forever (admin)

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/blizzard/capabilities` | Which WoW variants may use Armory import. | Public · plugin active (World of Warcraft) |
| `GET` | `/admin/plugins/blizzard/forever` | WoW: Forever settings. | Admin · plugin active (World of Warcraft) |
| `PUT` | `/admin/plugins/blizzard/forever` | Update WoW: Forever settings. | Admin · plugin active (World of Warcraft) |
| `GET` | `/admin/plugins/blizzard/forever-probe` | Last Forever API probe result. | Admin · plugin active (World of Warcraft) |
| `POST` | `/admin/plugins/blizzard/forever-probe/run` | Run the Forever API probe. | Admin · plugin active (World of Warcraft) |
| `PUT` | `/admin/plugins/blizzard/forever-probe/config` | Configure the Forever API probe. | Admin · plugin active (World of Warcraft) |
| `GET` | `/admin/plugins/blizzard/forever/realm-rulesets` | Realm → ruleset map. | Admin · plugin active (World of Warcraft) |
| `PUT` | `/admin/plugins/blizzard/forever/realm-rulesets` | Replace the realm → ruleset map. | Admin · plugin active (World of Warcraft) |

### Guild hubs

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/plugins/wow/guilds/:id/profile` | Guild profile. | Signed in · plugin active (World of Warcraft) |
| `PATCH` | `/plugins/wow/guilds/:id/profile` | Edit the guild profile. | Hub editor · plugin active (World of Warcraft) |
| `GET` | `/plugins/wow/guilds/:id/addons` | Recommended addons list. | Signed in · plugin active (World of Warcraft) |
| `POST` | `/plugins/wow/guilds/:id/addons` | Add a recommended addon. | Hub editor · plugin active (World of Warcraft) |
| `PUT` | `/plugins/wow/guilds/:id/addons/order` | Reorder recommended addons. | Hub editor · plugin active (World of Warcraft) |
| `PATCH` | `/plugins/wow/guilds/:id/addons/:addonId` | Edit a recommended addon. | Hub editor · plugin active (World of Warcraft) |
| `DELETE` | `/plugins/wow/guilds/:id/addons/:addonId` | Remove a recommended addon. | Hub editor · plugin active (World of Warcraft) |
| `GET` | `/plugins/wow/guilds` | WoW guild hubs. | Signed in · plugin active (World of Warcraft) |
| `GET` | `/plugins/wow/guilds/mine` | Your WoW guild hubs. | Signed in · plugin active (World of Warcraft) |
| `GET` | `/plugins/wow/guilds/by-character/:characterId` | The guild hub of a character. | Signed in · plugin active (World of Warcraft) |
| `GET` | `/plugins/wow/guilds/:id` | Guild hub page (alias of /guilds/:id). | Signed in · plugin active (World of Warcraft) |
| `GET` | `/plugins/wow/guilds/:id/raids` | Raids tab and Overview widgets. | Signed in · plugin active (World of Warcraft) |
| `GET` | `/plugins/wow/guilds/:id/roster-insights` | Class / level / role / profession breakdown. | Signed in · plugin active (World of Warcraft) |
| `GET` | `/plugins/wow/guilds/:id/recent-dings` | Level-ups in the last 30 days. | Signed in · plugin active (World of Warcraft) |
| `GET` | `/plugins/wow/guilds/:id/editors` | Guild hub editors. | Signed in · plugin active (World of Warcraft) |
| `POST` | `/plugins/wow/guilds/:id/editors` | Add a guild hub editor. | Signed in · plugin active (World of Warcraft) |
| `DELETE` | `/plugins/wow/guilds/:id/editors/:editorId` | Remove a guild hub editor. | Signed in · plugin active (World of Warcraft) |


## Insights

### Community insights (operator)

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/insights/community/radar` | Community radar. | Operator |
| `GET` | `/insights/community/engagement` | Engagement over time. | Operator |
| `GET` | `/insights/community/churn` | Churn risk. | Operator |
| `GET` | `/insights/community/cohort-game-frequency` | Which cohorts play which games. | Operator |
| `GET` | `/insights/community/social-graph` | Social graph / cliques. | Operator |
| `GET` | `/insights/community/temporal` | When the community plays. | Operator |
| `GET` | `/insights/community/key-insights` | Headline insights. | Operator |
| `POST` | `/insights/community/refresh` | Recompute insights. | Operator |


## Admin — Discord settings

### Channel bindings

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/discord/bindings/health` | Tier-4 health probe. Reports every binding whose (channelType. | Admin |
| `GET` | `/admin/discord/bindings` | List channel bindings. | Admin |
| `POST` | `/admin/discord/bindings` | Create a binding. | Admin |
| `PATCH` | `/admin/discord/bindings/:id` | Edit a binding. | Admin |
| `DELETE` | `/admin/discord/bindings/:id` | Delete a binding. | Admin |

### Bot invite URL

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/settings/discord-bot/invite-url` | The OAuth2 install URL plus the human-readable permission list it. | Admin |

### Bot connection and channels

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/settings/discord-bot` | Bot status. | Admin |
| `GET` | `/admin/settings/discord-bot/permissions` | Bot permission check. | Admin |
| `POST` | `/admin/settings/discord-bot/sync-emojis` | Re-sync the bot's custom emojis. | Admin |
| `PUT` | `/admin/settings/discord-bot` | Save the bot token / enabled flag. | Admin |
| `POST` | `/admin/settings/discord-bot/test` | Test a bot token. | Admin |
| `POST` | `/admin/settings/discord-bot/clear` | Clear the bot token. | Admin |
| `GET` | `/admin/settings/discord-bot/channels` | Text channels in the server. | Admin |
| `GET` | `/admin/settings/discord-bot/channel` | Default notification channel. | Admin |
| `PUT` | `/admin/settings/discord-bot/channel` | Set the default notification channel. | Admin |
| `GET` | `/admin/settings/discord-bot/setup-status` | Aggregated setup completion status for the Discord Overview dashboard. | Admin |
| `POST` | `/admin/settings/discord-bot/reconnect` | Force disconnect + reconnect the bot. | Admin |
| `POST` | `/admin/settings/discord-bot/test-message` | Send a test embed to the default notification channel. | Admin |
| `GET` | `/admin/settings/discord-bot/members/characters` | Look up characters for a Discord user by their Discord ID and game. | Admin |
| `GET` | `/admin/settings/discord-bot/voice-channels` | List voice channels available in the guild. | Admin |
| `GET` | `/admin/settings/discord-bot/voice-channel` | Get default voice channel for Discord Scheduled Events. | Admin |
| `PUT` | `/admin/settings/discord-bot/voice-channel` | Set default voice channel for Discord Scheduled Events. | Admin |
| `GET` | `/admin/settings/discord-bot/ad-hoc` | Get ad-hoc events enabled status. | Admin |
| `PUT` | `/admin/settings/discord-bot/ad-hoc` | Enable or disable ad-hoc events. | Admin |

### Ephemeral voice channels

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/settings/discord-bot/ephemeral-voice` | Current ephemeral-voice config. | Admin |
| `PUT` | `/admin/settings/discord-bot/ephemeral-voice` | Partial update of the ephemeral-voice config. | Admin |
| `GET` | `/admin/settings/discord-bot/ephemeral-voice/categories` | Guild categories for the parent-category picker. | Admin |

### LFG board

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/settings/discord-bot/lfg-board` | Current state of the LFG forum-board master toggle (default off), plus. | Admin |
| `PUT` | `/admin/settings/discord-bot/lfg-board/indicator-emoji` | Set the LFG board's "forming group" emoji. | Admin |
| `PUT` | `/admin/settings/discord-bot/lfg-board` | Enable or disable the LFG board. | Admin |

### Lineup channel

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/settings/discord-bot/lineup-channel` | Get the current lineup notification channel. | Admin |
| `PUT` | `/admin/settings/discord-bot/lineup-channel` | Set the lineup notification channel. | Admin |

### Voice attendance

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/settings/voice-attendance` | Voice-attendance settings. | Admin |
| `PUT` | `/admin/settings/voice-attendance` | Update voice-attendance settings. | Admin |

### Managed game channels

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/discord/lifecycle/settings` | Managed game-channel settings. | Admin |
| `PATCH` | `/admin/discord/lifecycle/settings` | Update managed game-channel settings. | Admin |
| `GET` | `/admin/discord/lifecycle/activity` | Per-game activity and what the reconciler would do. | Admin |
| `POST` | `/admin/discord/lifecycle/reconcile` | Run the channel reconciler now (dry run by default). | Admin |
| `GET` | `/admin/discord/lifecycle/suppressions` | Games whose managed channel was deleted or unbound by hand. | Admin |
| `DELETE` | `/admin/discord/lifecycle/suppressions/:gameId` | Clear a suppression so the channel is recreated. | Admin |

### Game roles

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/settings/discord-bot/game-roles` | Games with a managed Discord role. | Admin |
| `GET` | `/admin/settings/discord-bot/roles` | Server roles for the picker. | Admin |
| `POST` | `/admin/settings/discord-bot/game-roles/:gameId/preflight` | Check a game-role link before saving. | Admin |
| `PUT` | `/admin/settings/discord-bot/game-roles/:gameId` | Link a game to a role (or create the role). | Admin |
| `DELETE` | `/admin/settings/discord-bot/game-roles/:gameId` | Stop managing a game's role. | Admin |
| `POST` | `/admin/settings/discord-bot/game-roles/run` | Run the role sync now. | Admin |
| `GET` | `/admin/settings/discord-bot/game-roles/:gameId/audit` | Role-sync history for a game. | Admin |

### Join post

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/settings/discord-bot/join-post` | Where the join post lives. | Admin |
| `POST` | `/admin/settings/discord-bot/join-post` | Post (or re-post) the join message to a channel. | Admin |
| `DELETE` | `/admin/settings/discord-bot/join-post` | Delete the join post. | Admin |

### Weekly digest

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/settings/discord-bot/weekly-digest` | Weekly digest settings. | Admin |
| `PUT` | `/admin/settings/discord-bot/weekly-digest` | Update weekly digest settings. | Admin |


## Admin — settings and integrations

### Session length

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/settings/session` | Read the session length (days). | Admin |
| `PUT` | `/admin/settings/session` | Set the session length (1–365 days). | Admin |

### Maintenance

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/check` | Confirms the caller is an admin. | Admin |
| `GET` | `/admin/queues/health` | Background queue health. | Admin |
| `POST` | `/admin/games/dedup-cleanup` | Merge duplicate game rows. | Admin |
| `POST` | `/admin/games/dedup-cleanup-by-name` | Merge game rows with the same normalised name. | Admin |
| `POST` | `/admin/scheduled-events/recover-orphans` | Delete orphaned Discord scheduled events. | Admin |

### Branding

| Method | Path | What it does | Auth |
|---|---|---|---|
| `PATCH` | `/admin/branding` | Update branding text/color settings. | Admin |
| `POST` | `/admin/branding/logo` | Upload community logo. Admin-only endpoint with magic byte validation. | Admin |
| `POST` | `/admin/branding/reset` | Reset all branding to defaults. | Admin |

### Co-Optimus

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/settings/cooptimus` | Co-Optimus settings. | Admin · self-hosted only |
| `PUT` | `/admin/settings/cooptimus/prose` | Opt in or out of Co-Optimus editorial prose. | Admin · self-hosted only |
| `PUT` | `/admin/settings/cooptimus` | Save Co-Optimus settings. | Admin · self-hosted only |
| `POST` | `/admin/settings/cooptimus/test` | Test the Co-Optimus connection. | Admin · self-hosted only |
| `POST` | `/admin/settings/cooptimus/clear` | Clear Co-Optimus settings. | Admin · self-hosted only |

### Game dedup audit

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/games/dedup-audit` | Latest duplicate-game audit. | Admin |
| `POST` | `/admin/games/dedup-audit/run` | Run the duplicate-game audit. | Admin |

### IsThereAnyDeal

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/settings/itad` | IsThereAnyDeal key status. | Admin |
| `PUT` | `/admin/settings/itad` | Save the ITAD key. | Admin |
| `POST` | `/admin/settings/itad/test` | Test the ITAD key. | Admin |
| `POST` | `/admin/settings/itad/clear` | Clear the ITAD key. | Admin |

### Setup wizard

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/onboarding/status` | Setup-wizard progress. | Admin |
| `POST` | `/admin/onboarding/complete` | Mark the setup wizard complete. | Admin |
| `POST` | `/admin/onboarding/reset` | Restart the setup wizard. | Admin |
| `PATCH` | `/admin/onboarding/step` | Record the current wizard step. | Admin |
| `POST` | `/admin/onboarding/change-password` | Change the admin password during setup. | Admin |
| `PATCH` | `/admin/onboarding/community` | Set community name and timezone. | Admin |
| `GET` | `/admin/onboarding/data-sources` | Which data sources are configured. | Admin |
| `POST` | `/setup/claim` | Claim a fresh instance with its one-time setup code. | Public |

### Community insights

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/settings/community-insights` | Community-insights settings. | Admin |
| `PUT` | `/admin/settings/community-insights` | Save community-insights settings. | Admin |

### Game catalogue

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/settings/igdb/sync-status` | IGDB catalogue sync status. | Admin |
| `POST` | `/admin/settings/igdb/sync` | Start an IGDB sync. | Admin |
| `GET` | `/admin/settings/games` | Configured games and their settings. | Admin |
| `POST` | `/admin/settings/games/:id/reset-enrichment` | Reset IGDB enrichment status for a game (admin only). | Admin |
| `POST` | `/admin/settings/games/:id/ban` | Ban a game from the catalogue. | Admin |
| `POST` | `/admin/settings/games/:id/unban` | Unban a game. | Admin |
| `POST` | `/admin/settings/games/:id/hide` | Hide a game. | Admin |
| `POST` | `/admin/settings/games/:id/unhide` | Unhide a game. | Admin |
| `GET` | `/admin/settings/igdb/adult-filter` | Adult-content filter setting. | Admin |
| `PUT` | `/admin/settings/igdb/adult-filter` | Set the adult-content filter. | Admin |

### Integration credentials

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/settings/demo/status` | Demo data status. | Admin · self-hosted only |
| `POST` | `/admin/settings/demo/install` | Install demo data. | Admin · self-hosted only |
| `POST` | `/admin/settings/demo/clear` | Remove demo data. | Admin · self-hosted only |
| `GET` | `/admin/settings/oauth` | Discord OAuth credentials. | Admin |
| `PUT` | `/admin/settings/oauth` | Save Discord OAuth credentials. | Admin |
| `POST` | `/admin/settings/oauth/test` | Test Discord OAuth credentials. | Admin |
| `POST` | `/admin/settings/oauth/clear` | Clear Discord OAuth credentials. | Admin |
| `GET` | `/admin/settings/igdb` | IGDB / Twitch credentials. | Admin |
| `PUT` | `/admin/settings/igdb` | Save IGDB credentials. | Admin |
| `POST` | `/admin/settings/igdb/test` | Test IGDB credentials. | Admin |
| `POST` | `/admin/settings/igdb/clear` | Clear IGDB credentials. | Admin |
| `GET` | `/admin/settings/blizzard` | Blizzard credentials. | Admin |
| `PUT` | `/admin/settings/blizzard` | Save Blizzard credentials. | Admin |
| `POST` | `/admin/settings/blizzard/test` | Test Blizzard credentials. | Admin |
| `POST` | `/admin/settings/blizzard/clear` | Clear Blizzard credentials. | Admin |
| `GET` | `/admin/settings/timezone` | Community timezone. | Admin |
| `PUT` | `/admin/settings/timezone` | Set the community timezone. | Admin |
| `GET` | `/admin/settings/steam` | Steam API key status. | Admin |
| `PUT` | `/admin/settings/steam` | Save the Steam API key. | Admin |
| `POST` | `/admin/settings/steam/test` | Test the Steam API key. | Admin |
| `POST` | `/admin/settings/steam/clear` | Clear the Steam API key. | Admin |

### Discovery categories

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/discovery-categories` | List AI discovery categories. | Admin |
| `PATCH` | `/admin/discovery-categories/:id` | Edit a category. | Admin |
| `POST` | `/admin/discovery-categories/:id/approve` | Approve a category. | Admin |
| `POST` | `/admin/discovery-categories/:id/reject` | Reject a category. | Admin |
| `POST` | `/admin/discovery-categories/regenerate` | Regenerate categories. | Admin |

### Relay

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/relay` | Relay status. | Admin |
| `PATCH` | `/admin/relay` | Update relay settings. | Admin |
| `POST` | `/admin/relay/connect` | Connect the relay. | Admin |
| `POST` | `/admin/relay/disconnect` | Disconnect the relay. | Admin |


## Admin — operations

### Backups

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/backups` | List backups. | Admin |
| `POST` | `/admin/backups` | Create a backup now. | Admin |
| `GET` | `/admin/backups/:type/:filename/download` | Download a backup. | Admin |
| `DELETE` | `/admin/backups/:type/:filename` | Delete a backup. | Admin |
| `POST` | `/admin/backups/:type/:filename/restore` | Restore a backup. | Admin |
| `POST` | `/admin/backups/reset-instance` | Reset the instance to empty. | Admin |

### Scheduled jobs

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/cron-jobs` | List all registered cron jobs. | Admin |
| `GET` | `/admin/cron-jobs/:id/executions` | Execution history for a job. | Admin |
| `PATCH` | `/admin/cron-jobs/:id/pause` | Pause a cron job. | Admin |
| `PATCH` | `/admin/cron-jobs/:id/resume` | Resume a paused cron job. | Admin |
| `PATCH` | `/admin/cron-jobs/:id/schedule` | Update the cron schedule. | Admin |
| `POST` | `/admin/cron-jobs/:id/run` | Manually trigger a cron job. | Admin |

### CSP reports

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/csp-report` | Browser CSP violation reports. | Public |

### Logs

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/logs` | List log files. | Admin |
| `GET` | `/admin/logs/export` | Export logs. | Admin |
| `GET` | `/admin/logs/:filename` | Read a log file. | Admin |


## Validation and Errors

Request bodies and query strings are validated against the shared contract schemas; an invalid request returns `400` with the validation message. Errors use the standard shape:

```json
{
  "statusCode": 400,
  "message": "Validation error message",
  "error": "Bad Request"
}
```

Common status codes: `400` validation error · `401` not signed in / token expired (refresh and retry) · `403` insufficient role, plugin inactive, or account deactivated · `404` not found (also a hidden hub, or a feature that is switched off) · `409` conflict (for example a duplicate signup or a colliding channel binding) · `413` upload too large · `429` rate limited.

## Next Steps

- [Authentication](Authentication) — login methods, sessions and roles
- [Configuration Reference](Configuration-Reference) — settings and environment variables
- [Plugin System](Plugin-System) — plugin-provided endpoints
- [Game Hubs and Plugins](Game-Hubs-and-Plugins) — hub roles
