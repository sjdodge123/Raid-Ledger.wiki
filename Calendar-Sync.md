# Calendar Sync

Calendar Sync links Raid Ledger with members' own calendars, in both directions:

- **Read**: a connected calendar tells Raid Ledger when a member is busy. Busy hours show up in scheduling polls, and whole days away are added to the member's Game Time. Only busy times are read, never titles, places or who is invited.
- **Write**: events a member signs up for are added to their calendar, and they move or disappear when the event changes.
- **Subscribe link**: a private ICS feed of the member's sign-ups, for calendar apps Raid Ledger can't connect to directly.

Calendar Sync is **off by default**. An admin has to turn it on.

## Supported Calendars

| Provider | How a member connects | Admin setup needed |
|----------|-----------------------|--------------------|
| **Google Calendar** | Signs in with Google (OAuth) | A Google OAuth client (Client ID + Client Secret) |
| **Outlook / Microsoft 365** | Signs in with Microsoft (OAuth) | A Microsoft OAuth client (Client ID + Client Secret) |
| **Apple iCloud** | Apple ID email plus an **app-specific password** (CalDAV) | None beyond turning Calendar Sync on |
| **Any other app** | **Subscribe link** (ICS feed) | None beyond turning Calendar Sync on |

A member can connect more than one account, including several Google accounts or Apple IDs.

## Admin Setup

Go to **Admin Settings → Integrations → Calendar Sync**.

1. Switch on **Enable Calendar Sync**. While it is off, the member-facing calendar routes return "not found" and members see *"Calendar sync is turned off for this community."*
2. For Google and/or Outlook, enter the OAuth **Client ID** and **Client Secret**. The page shows a step-by-step guide and the exact redirect (callback) URL to register in the provider's console. It has the form `<your site>/api/calendar-sync/oauth/<google|microsoft>/callback`.
3. Apple iCloud and the subscribe link need no credentials.

If a provider's client isn't set up, members see *"Not set up on this server yet. Ask an admin."* on that row.

Client secrets are stored encrypted with the other app settings and are never sent back to the browser. The admin page only reports whether a secret is set.

## Connecting a Calendar (Members)

Go to **Profile → My Integrations → Calendars**.

- **Google / Outlook**: click **Connect** and approve access with the provider. Raid Ledger asks for permission to see when you are busy and to manage its own calendar.
- **Apple iCloud**: click **Connect**, then enter your Apple ID email and an app-specific password (it looks like `xxxx-xxxx-xxxx-xxxx`). App-specific passwords need two-factor authentication on the Apple ID. Raid Ledger stores the password encrypted. You can revoke it at any time from your Apple account.
- Each connection shows a status: **Connected**, **Needs reconnecting** or **Sync error**.
- **Manage → Disconnect** stops syncing with that account. Raid Ledger removes the copies it wrote, and the days it synced as away disappear.

The first-run setup wizard also offers calendar setup (Google and Apple) after the Game Time step.

### Reading busy time

- Raid Ledger looks four weeks ahead.
- Busy hours feed into scheduling polls. Days where the calendar says you're busy can be added to your Game Time as away days. You choose which days count under *"When a calendar says you are busy"*, and you can ignore a single synced day.
- Raid Ledger's own copies of events are never read back as busy time, so a sign-up can't clash with itself.

### Sending your events (write)

Under **Send my Raid Ledger events**, turn on **Add events I sign up for**. Then pick where they go under **Put them in**:

- **A "Raid Ledger" calendar**: a dedicated calendar that Raid Ledger creates or reuses, or
- **My main calendar**.

Only one connected calendar at a time can receive your events.

Which events are included:

- Events where your sign-up is **signed up** or **tentative**. Tentative sign-ups get a "(Tentative)" title and benched sign-ups a "(Bench)" title, and both are shown as Free. A confirmed sign-up is Busy.
- A new event time moves the copy. Cancelling the event, or leaving the roster, removes the copy.
- When a rescheduling poll opens on an event, its copy is removed. A fresh copy is created once the new time is saved.

Several Raid Ledger users can end up sharing one "Raid Ledger" calendar in the same remote account. Disconnecting removes only your own copies, and the shared calendar is deleted only when nothing else still uses it.

On an event page, the **Add to calendar** menu also offers one-off Google, Outlook and `.ics` downloads. These are separate from sync.

## Subscribe Link (ICS Feed)

Under **Subscribe link**, click **Get link**. You can then **Copy link** or **Open in calendar app** (`webcal://`).

- The feed covers your events from 7 days ago to 90 days ahead, for **signed up** and **tentative** sign-ups. Cancelled events are left out. An event with an open rescheduling poll is left out until the poll resolves.
- Calendar apps refresh subscriptions on their own schedule, often hourly and sometimes once a day. Changes show up more slowly here than with a connected calendar.
- **The link is private.** Its token works like a password: anyone who has the link can read your event list.
- **Reset link** rotates the token. The old link stops working at once, so re-subscribe with the new one.
- The feed URL looks like `<your site>/api/cal/u/<token>.ics`.

## Privacy Notes

- For busy time, only busy/free blocks are read. Titles, locations and attendees are never read.
- OAuth tokens and Apple app-specific passwords are stored encrypted.
- Feed tokens are kept out of the nginx access log, and error reports redact them.
- When an account is deleted, Raid Ledger first tries to disconnect every calendar: it removes copies, deletes the dedicated calendar where that's safe, and revokes access. The account deletion never fails because a provider is slow.
- The instance serves a public `/privacy` page. If you publish your Google OAuth app, the **Calendar Sync** admin page lets you copy that **Privacy policy link** and the **Google JavaScript origin** for Google's consent-screen form.

## Next Steps

- [Events and Scheduling](Events-and-Scheduling) — sign-ups, polls and Game Time
- [Configuration Reference](Configuration-Reference) — every admin page and environment variable
- [Notifications and Reminders](Notifications-and-Reminders) — what members are told about events
