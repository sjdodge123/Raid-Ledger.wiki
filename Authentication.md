# Authentication

Raid Ledger supports multiple authentication methods for flexibility.

## Login Methods

### Local Authentication

The default authentication method. Users log in with an email and password.

- The initial admin account is created automatically on first startup (`admin@local`)
- The admin password is displayed in the container logs on first run
- Lost the admin password? Start the container once with `RESET_PASSWORD=true` and `ADMIN_PASSWORD=<new>` — see [Troubleshooting](Troubleshooting)

### Discord OAuth

When the Discord plugin is configured, users can log in via Discord OAuth:

1. Click **Login with Discord** on the login page
2. Authorize the Discord application
3. Your Discord account is linked to your Raid Ledger profile

Discord OAuth provides:
- One-click login
- Automatic username and avatar sync
- Account linking between Discord and Raid Ledger

### Magic Links

Magic links provide passwordless navigation from Discord to the web app:

- When a user interacts with the bot (e.g., `/events`), embeds include a **magic link button**
- Clicking the button opens the web app directly to the relevant page
- Magic links contain a short-lived token (15-minute expiry)
- For users already logged in, the link navigates seamlessly to the target page

> **Note:** Auto-authentication for users who are not already logged in is not yet implemented. Users who aren't logged in will be redirected to the login page. This is tracked as a planned improvement.

## Sessions and Sign-In Persistence

Raid Ledger keeps you signed in across visits without forcing a daily re-login.

- **Short-lived access token + long-lived refresh:** after you sign in, the app holds a 1-hour access token plus a secure, `httpOnly` refresh cookie. When the access token expires the app silently exchanges the refresh cookie for a new one in the background — you never see a login screen for a merely-expired token.
- **Session length:** the refresh cookie lasts **60 days by default** and slides forward on every use, so normal day-to-day activity keeps you signed in indefinitely. Admins can change this under **Admin → Settings → Session Length** (1–365 days).
- **Silent Discord re-auth:** if your session does lapse and you originally signed in with Discord, the app makes one quiet Discord re-authorization attempt before showing the login screen — usually signing you straight back in with no clicks.
- **Logging out** clears your session on that device immediately (other devices stay signed in). **Account deactivation** (e.g. leaving the Discord server) revokes every session on all devices at once.
- **Security:** refresh tokens are rotated on every use and stored only as a hash on the server; reusing an old token immediately revokes the whole session family. The raw token never leaves the `httpOnly` cookie.

## User Roles

| Role | Permissions |
|------|------------|
| **Admin** | Full access — manage settings, users, plugins, and all events |
| **Operator** | Manage events, bindings, and community settings |
| **User** | Create and sign up for events, manage own profile |

## Invite System

Admins can invite new users through:
- The admin panel user management page
- Discord `/invite` command (creates PUG slots with invite links)

## Setting Up Discord OAuth

See [Discord Bot Setup](Discord-Bot-Setup) for full instructions on configuring Discord OAuth.

## Next Steps

- [Discord Bot Setup](Discord-Bot-Setup) — Configure Discord login
- [Plugin System](Plugin-System) — Authentication plugins
- [Getting Started](Getting-Started) — Initial setup
