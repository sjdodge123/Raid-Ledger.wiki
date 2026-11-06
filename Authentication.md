# Authentication

Raid Ledger has two ways to sign in — Discord and a local username/password — plus long-lived sessions so you are not asked to log in every day. Admins manage roles and moderation from the User Management page.

## Login Methods

### Discord

Once the Discord plugin is configured (see [Discord Bot Setup](Discord-Bot-Setup)), **Continue with Discord** is the main button on the login page:

1. Click it and authorise the application in Discord.
2. Your Discord account is linked to your Raid Ledger profile; username and avatar are synced from Discord.
3. If you arrived through an event invite link, the invite is carried through the Discord login and claimed for you afterwards.

Members who already have a local account can link Discord later from their profile (and unlink it again). Steam can be linked from the profile too — see [Game Library and IGDB](Game-Library-and-IGDB).

### Local username and password

- The built-in admin account (`admin@local`) is created on first start; its password comes from the container's first-run output or `ADMIN_PASSWORD` — see [Getting Started](Getting-Started). Lost it? Restart once with `RESET_PASSWORD=true` — see [Troubleshooting](Troubleshooting).
- When Discord login is configured the local form is tucked away behind **Sign in with username instead**; on a fresh install (no users yet) it is shown directly.

### Links from Discord

Buttons on the bot's replies and embeds (for example from `/events` or `/event create`) open the web app directly on the relevant page. They carry a short-lived link token (15 minutes); if you are not already signed in you sign in first and land on that page. Signing up from an event embed as a Discord user who has no account yet creates the account through Discord login and completes the signup automatically. Some buttons (for example **View games** on the LFG board) carry a personal sign-in link instead; it works once, and a used or expired one shows "Invalid or expired sign-in link". Admins can also have the bot post and pin a **Join Raid Ledger** sign-in button in a chosen channel — see [Discord Bot Setup](Discord-Bot-Setup).

## Sessions and Staying Signed In

- After you sign in the app holds a short-lived (1 hour) access token in memory only (it is never written to browser storage) and a secure, `httpOnly` refresh cookie. When the access token expires the app silently exchanges the cookie for a new one — an expired token never shows you a login screen.
- The refresh cookie lasts **60 days by default** and slides forward on every use, so normal activity keeps you signed in indefinitely. Admins can change the session length (1–365 days) under **Admin → Settings → General → Site Settings**.
- If your session does lapse and you signed in with Discord, the app makes one quiet Discord re-authorisation attempt before showing the login page.
- **Log out** ends the session on that device only. Kicks, bans, deactivation and a password change revoke every session on every device at once (after a password change the device you changed it on gets a fresh session).
- Refresh tokens are rotated on every use and stored only as a hash; reusing an old token revokes the whole session family.

## Roles

| Role | What it allows |
|------|----------------|
| **Admin** | Everything: settings, integrations and plugins, Discord configuration, backups, user management and moderation. |
| **Operator** | Community management on top of member rights: start and steer community lineups and tiebreakers, cancel scheduling polls, see analytics and insights, remove a member's custom avatar, impersonate a member to see what they see. |
| **Member** | Create events, sign up, vote in lineups and polls, manage their own profile, characters and game time. |

Admins change a member's role under **Admin → Settings → General → User Management**.

## Moderation

From **User Management** an admin can also:

- **Kick** — locks the member out (all sessions revoked) and optionally removes them from the Discord server. Their data is kept, and the kick can be undone.
- **Ban** — locks the member out, optionally wipes their data, optionally removes them from Discord, and keeps them out even if they rejoin the server. Unbanning does not reactivate the account by itself.
- **Reactivate** — brings a deactivated member back.
- **Delete** — removes the account entirely. Members can also delete their own account from their profile.

Every action is recorded in the member's admin-action history. A kicked or banned member trying to sign in sees "Your account has been suspended".

## Leaving the Discord Server

A member who leaves the Discord server is **deactivated** automatically: they stop receiving DMs, their upcoming signups are cancelled, and they disappear from the Players list. The bot notices when a DM to them fails and, as a backstop, runs a daily sweep (07:00 UTC) comparing the server's member list with the app. Rejoining the server reactivates them automatically unless they were banned; an admin can also reactivate them by hand.

## Invites

- `/invite event:"Friday Raid" user:@someone` invites a Discord member to an event; leave `user` empty to generate a shareable invite link instead.
- Invite links open a public page describing the event; claiming the slot requires signing in (Discord login carries the code through). See [Roster Management](Roster-Management) for how invited players fill roster slots.

## Next Steps

- [Discord Bot Setup](Discord-Bot-Setup) — configure Discord login
- [Plugin System](Plugin-System) — the Discord authentication plugin
- [Getting Started](Getting-Started) — initial setup
