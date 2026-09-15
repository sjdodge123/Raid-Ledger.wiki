# API Reference

Raid Ledger is a JSON REST API. In a normal deployment the web server proxies `/api/` to the API, so every path below is called as `/api/<path>` (for example `GET /api/events`). Paths marked with `:id`-style segments take that value in the URL.

This page lists every endpoint the API serves today, grouped by area. The test-only fixtures under `/admin/test/*` (available only when `DEMO_MODE=true`, admin-only, used by the automated smoke tests) are deliberately not listed, nor are the deprecated GitHub-token settings routes.

## Using the API

- **Sign in** with `POST /auth/local` (username + password) or the Discord flow (`GET /auth/discord` → callback → `POST /auth/exchange-code`). Both return a short-lived access token (1 hour) and set an `httpOnly` refresh cookie.
- **Send the access token** as `Authorization: Bearer <token>` on every request marked *Signed in*, *Operator* or *Admin*.
- **Refresh** with `POST /auth/refresh` (cookie-based; rotates the cookie and returns a new access token). `POST /auth/logout` revokes the cookie for that device.
- **Auth column:** *Public* — no token needed; *Public (richer when signed in)* — works anonymously, returns more with a token; *Signed in* — any member; *Operator* — operator or admin role; *Admin* — admin role only; *plugin active* — additionally requires the relevant plugin to be active (otherwise `403`).
- Deactivated, kicked or banned accounts are refused (`403`) on every signed-in route even with a valid token. See [Authentication](Authentication).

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
| `POST` | `/auth/impersonate/:userId` | Issue a token as another user (debugging). | Operator |
| `POST` | `/auth/impersonate/exit` | Return to your own session. | Signed in |
| `GET` | `/auth/users` | User list for the impersonation picker. | Operator |

### Refresh and logout

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/auth/refresh` | Rotate the refresh cookie and mint a new access token. | Public |
| `POST` | `/auth/logout` | Revoke this device's session and clear the cookie. | Public |

### Discord OAuth

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/auth/discord` | Start Discord login. | Signed in |
| `GET` | `/auth/discord/callback` | Discord login callback. | Signed in |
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
| `POST` | `/users/me/characters/import/wow` | Import a character from an external game API via adapter. | Signed in, plugin active |
| `GET` | `/users/me/characters/:id` | Get a single character by ID. | Signed in |
| `PATCH` | `/users/me/characters/:id` | Update a character. | Signed in |
| `DELETE` | `/users/me/characters/:id` | Delete a character. | Signed in |
| `POST` | `/users/me/characters/:id/refresh` | Refresh a character's data from an external game API via adapter. | Signed in, plugin active |
| `PATCH` | `/users/me/characters/:id/set-main` | Set a character as the main for its game. | Signed in |

### Feedback

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/feedback` | Send feedback to the admins. | Signed in |
| `GET` | `/feedback` | Read submitted feedback. | Admin |

### Notifications

| Method | Path | What it does | Auth |
|---|---|---|---|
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
| `GET` | `/users` | List players. | Public |
| `GET` | `/users/recent` | Recently joined players. | Public |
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
| `GET` | `/events/:id/pugs` | List PUG slots. | Public |
| `PATCH` | `/events/:id/pugs/:pugId` | Update a PUG slot. | Signed in |
| `POST` | `/events/:id/pugs/:pugId/regenerate-code` | Regenerate the invite code. | Signed in |
| `DELETE` | `/events/:id/pugs/:pugId` | Delete a PUG slot. | Signed in |

### Signups and roster

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/events/:id/signup` | Sign up. | Signed in |
| `DELETE` | `/events/:id/signup` | Withdraw your signup. | Signed in |
| `GET` | `/events/:id/roster` | Roster with assignments. | Public |
| `PATCH` | `/events/:id/roster` | Update roster assignments. | Signed in |
| `DELETE` | `/events/:id/roster/me` | Leave the roster. | Signed in |
| `GET` | `/events/:id/roster/assignments` | Slot assignments. | Public |
| `GET` | `/events/:id/roster/availability` | Roster availability. | Public |
| `PATCH` | `/events/:id/signups/:signupId/confirm` | Confirm a tentative signup. | Signed in |
| `PATCH` | `/events/:id/signup/status` | Change your signup status (tentative / running late / …). | Signed in |
| `DELETE` | `/events/:id/signups/:signupId` | Remove a signup (host). | Signed in |

### Events

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/events` | Create an event. | Signed in |
| `GET` | `/events` | List events (filters, pagination). | Public (richer when signed in) |
| `GET` | `/events/my-dashboard` | Your upcoming events and signups. | Signed in |
| `GET` | `/events/:id` | Event summary. | Public (richer when signed in) |
| `GET` | `/events/:id/activity` | Activity timeline. | Public |
| `GET` | `/events/:id/variant-context` | Game variant context for the signup form. | Signed in |
| `PATCH` | `/events/:id` | Edit an event. | Signed in |
| `GET` | `/events/:id/aggregate-game-time` | Roster game-time overlap. | Signed in |
| `PATCH` | `/events/:id/reschedule` | Reschedule (incl. host +15/+30 delay). | Signed in |
| `PATCH` | `/events/:id/cancel` | Cancel an event. | Signed in |
| `DELETE` | `/events/:id` | Delete an event. | Signed in |
| `POST` | `/events/:id/invite-member` | Invite a member to the event. | Signed in |
| `PATCH` | `/events/:id/series` | Edit the recurring series. | Signed in |
| `DELETE` | `/events/:id/series` | Delete the series. | Signed in |
| `PATCH` | `/events/:id/series/cancel` | Cancel the series. | Signed in |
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
| `POST` | `/lineups/:id/invitees` | Add invitees to a private lineup. | Operator |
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
| `POST` | `/lineups/:lineupId/schedule/:matchId/members` | Enrol members in the poll. | Signed in |
| `DELETE` | `/lineups/:lineupId/schedule/:matchId/votes` | Retract all votes. | Signed in |
| `GET` | `/lineups/:lineupId/schedule/:matchId/availability` | Heatmap data. | Signed in |
| `GET` | `/lineups/:lineupId/schedule/:matchId/other-polls` | Other polls. | Signed in |

### Standalone scheduling polls

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/scheduling-polls/active` | Active standalone polls. | Signed in |
| `POST` | `/scheduling-polls/:matchId/complete` | Mark a standalone poll complete. | Signed in |
| `POST` | `/scheduling-polls` | Create a standalone poll. | Signed in |

### Submit nominations / votes

| Method | Path | What it does | Auth |
|---|---|---|---|
| `POST` | `/lineups/:id/submit-nominations` | Mark your nominations as submitted. | Signed in |
| `POST` | `/lineups/:id/submit-votes` | Mark your votes as submitted. | Signed in |

### Tie readiness

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/lineups/:id/tie-readiness` | Readiness comparison for a tied lineup. | Signed in |

### Tiebreakers

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/lineups/:id/tiebreaker` | Tiebreaker detail. | Signed in |
| `POST` | `/lineups/:id/tiebreaker` | Start a tiebreaker mode. | Operator |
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
| `GET` | `/games/search` | Search for games by name. | Public (richer when signed in) |
| `GET` | `/games/discover` | Returns category rows for the browse page. | Public (richer when signed in) |
| `GET` | `/games/configured` | Returns enabled games with config columns. | Public |
| `GET` | `/games/:id/event-types` | Returns event types for a game. | Public |
| `GET` | `/games/interest/batch` | Batch interest check. | Signed in |
| `GET` | `/games/pricing/batch` | Batch pricing. | Public |
| `GET` | `/games/by-steam-id/:steamAppId` | Lookup or discover game. | Public |
| `GET` | `/games/:id/activity` | Community activity for a game. | Public |
| `GET` | `/games/:id/now-playing` | Users currently playing this game. | Public |
| `GET` | `/games/:id/pricing` | ITAD price overview for a game. | Public |
| `GET` | `/games/:id` | Full game detail. | Public (richer when signed in) |
| `GET` | `/games/:id/streams` | Live Twitch streams for a game (SWR cached). | Public |
| `GET` | `/games/:id/interest` | Get interest status for a game. | Signed in |
| `POST` | `/games/:id/want-to-play` | Toggle want-to-play on. | Signed in |
| `DELETE` | `/games/:id/want-to-play` | Remove want-to-play. | Signed in |
| `POST` | `/games/sync-popular` | Admin-only: enqueue IGDB sync. | Admin |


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
| `GET` | `/admin/ai/status` | Provider connectivity and current model. | Admin |
| `GET` | `/admin/ai/models` | List models from the active provider. | Admin |
| `POST` | `/admin/ai/test-connection` | Test provider connectivity. | Admin |
| `GET` | `/admin/ai/usage` | Usage statistics from the DB. | Admin |
| `GET` | `/admin/ai/features` | Read AI feature toggle states. | Admin |
| `PUT` | `/admin/ai/features` | Update AI feature toggles. | Admin |
| `POST` | `/admin/ai/test-chat` | Send a test message to the active LLM. | Admin |

### AI providers (admin)

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/ai/providers` | List all providers with status. | Admin |
| `POST` | `/admin/ai/providers/:key/configure` | Save provider config. | Admin |
| `POST` | `/admin/ai/providers/:key/activate` | Set as active provider. | Admin |
| `POST` | `/admin/ai/providers/ollama/setup` | Start async Docker setup. | Admin |
| `POST` | `/admin/ai/providers/ollama/stop` | Stop Ollama (Docker or native). | Admin |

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
| `GET` | `/blizzard/realms` | Realm list. | Signed in, plugin active |
| `GET` | `/blizzard/character-preview` | Preview a Battle.net character before import. | Signed in |
| `GET` | `/blizzard/instances` | Dungeon / raid list. | Signed in, plugin active |
| `GET` | `/blizzard/instance/:id` | Instance detail. | Signed in, plugin active |

### World of Warcraft — boss encounters

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/plugins/wow-classic/instances/:id/bosses` | Bosses in an instance. | Signed in, plugin active |
| `GET` | `/plugins/wow-classic/bosses/:id/loot` | Loot table for a boss. | Signed in, plugin active |

### World of Warcraft — dungeon quests

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/plugins/wow-classic/instances/:id/quests` | Quests for an instance. | Signed in, plugin active |
| `GET` | `/plugins/wow-classic/quests/:questId/chain` | Quest chain. | Signed in, plugin active |
| `GET` | `/plugins/wow-classic/instances/:id/quests/enriched` | Quests with enrichment. | Signed in, plugin active |

### World of Warcraft — quest progress

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/plugins/wow-classic/events/:eventId/quest-progress` | Roster quest progress for an event. | Signed in |
| `GET` | `/plugins/wow-classic/events/:eventId/quest-coverage` | Quest coverage for an event. | Signed in |
| `PUT` | `/plugins/wow-classic/events/:eventId/quest-progress` | Update quest progress. | Signed in |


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
| `PUT` | `/admin/settings/discord-bot/lfg-board` | Enable or disable the LFG board. | Admin |

### Lineup channel

| Method | Path | What it does | Auth |
|---|---|---|---|
| `GET` | `/admin/settings/discord-bot/lineup-channel` | Get the current lineup notification channel. | Admin |
| `PUT` | `/admin/settings/discord-bot/lineup-channel` | Set the lineup notification channel. | Admin |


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
| `GET` | `/admin/settings/cooptimus` | Co-Optimus settings. | Admin |
| `PUT` | `/admin/settings/cooptimus/prose` | Opt in or out of Co-Optimus editorial prose. | Admin |
| `PUT` | `/admin/settings/cooptimus` | Save Co-Optimus settings. | Admin |
| `POST` | `/admin/settings/cooptimus/test` | Test the Co-Optimus connection. | Admin |
| `POST` | `/admin/settings/cooptimus/clear` | Clear Co-Optimus settings. | Admin |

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
| `GET` | `/admin/settings/demo/status` | Demo data status. | Admin |
| `POST` | `/admin/settings/demo/install` | Install demo data. | Admin |
| `POST` | `/admin/settings/demo/clear` | Remove demo data. | Admin |
| `GET` | `/admin/settings/steam` | Steam API key status. | Admin |
| `PUT` | `/admin/settings/steam` | Save the Steam API key. | Admin |
| `POST` | `/admin/settings/steam/test` | Test the Steam API key. | Admin |
| `POST` | `/admin/settings/steam/clear` | Clear the Steam API key. | Admin |
| `GET` | `/admin/settings/github` | @deprecated — GitHub PAT replaced by Sentry. | Admin |
| `PUT` | `/admin/settings/github` | @deprecated. | Admin |
| `POST` | `/admin/settings/github/test` | @deprecated. | Admin |
| `POST` | `/admin/settings/github/clear` | @deprecated. | Admin |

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

Common status codes: `400` validation error · `401` not signed in / token expired (refresh and retry) · `403` insufficient role, plugin inactive, or account deactivated · `404` not found · `409` conflict (for example a duplicate signup or a colliding channel binding) · `429` rate limited.

## Next Steps

- [Authentication](Authentication) — login methods, sessions and roles
- [Configuration Reference](Configuration-Reference) — settings and environment variables
- [Plugin System](Plugin-System) — plugin-provided endpoints
