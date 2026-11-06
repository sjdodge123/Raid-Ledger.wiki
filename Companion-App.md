# Companion App

The **Raid Ledger Companion** is a small desktop app for Windows and macOS. It sends game data that Raid Ledger can't get on its own, such as Baldur's Gate 3 saves and screenshots or LedgerLink exports from WoW: Forever, to the hubs you play in. You choose which games it reads. Source and releases: [github.com/Raid-Ledger-Plugins/rl-companion](https://github.com/Raid-Ledger-Plugins/rl-companion).

The Companion is in **beta**. The builds are unsigned test builds for now.

## Installing

1. Open your profile and go to **Integrations → My Integrations**. Find the **Raid Ledger Companion** card.
2. Click **Download**. It opens the releases page, which has a Windows `.exe` and a macOS `.dmg`.
3. Install it and open it.

Because the builds are unsigned, your system warns you the first time you open the app:

| System | What to do |
|---|---|
| Windows ("Windows protected your PC") | Choose **More info**, then **Run anyway**. |
| macOS | Right-click the app and choose **Open** the first time. |

Hub pages point members here too. A Baldur's Gate 3 hub shows an **Upload your saves automatically** card, and a WoW: Forever guild hub shows **Upload your LedgerLink exports automatically**.

## Linking a Computer

The app never asks for your Raid Ledger password. You link it to your account with a short code, the same way you sign in a TV app:

1. In the Companion, choose **Link this computer**. It shows an 8-letter code (`XXXX-XXXX`).
2. In your browser, sign in to Raid Ledger and open `/link`. The **Link a computer** card asks for the **Code shown on your computer**. Enter it and click **Continue**. If the app opened the page for you, the code is already filled in, but nothing is approved until you click.
3. The **Link this computer to your account?** card shows:
   - **Device name**: you can change it (1–64 characters).
   - **System**, **Requested** and **From**: the computer's OS, when the request was made, and its network. A network that doesn't match yours is shown as a warning.
4. Click **Approve** or **Deny**. When you approve, the app finishes linking within a few seconds.
5. In the Companion, turn on the games you want it to read.

**Only approve a code you started on your own computer just now.** Never approve a code someone sent you. The page shows this warning every time.

A linked computer **can** upload game data to your account. It **cannot** sign in as you, see your messages or change settings.

Codes expire after 10 minutes. If a code fails, the page says why:

| Message | Meaning |
|---|---|
| That code isn't valid or has expired. | Start again in the app to get a new code. |
| Too many tries. | Wait a few minutes and try again. |
| You have 10 linked devices. | Each account can link up to 10 computers. Remove one first. |

## What It Uploads

Each upload type is a separate setting in the app. Nothing is sent for a game you haven't turned on.

| Data | Game | Where it shows up |
|---|---|---|
| **Save summaries**: party members, levels and classes, area, difficulty, a save thumbnail | Baldur's Gate 3 | The BG3 hub widgets **Where we are**, **Party** and **Session history** |
| **Screenshots** (converted to WebP, up to 1 MiB) | Baldur's Gate 3 | The **Gallery** of the hub you pick in the app |
| **LedgerLink exports**: character, guild roster, raid pulls | WoW: Forever | Your character page and the guild hub. See [WoW: Forever Characters and LedgerLink](WoW-Forever-Characters-and-LedgerLink) |

### Consent and Privacy

- **Opt-in per game.** Uploads are off until you turn a game on in the app.
- **BG3 saves.** Before the first upload, the app shows a local preview of exactly what it will send. It shows the preview again whenever the upload format changes. Only a summary of each save is sent. Your raw save files, world position, file paths, OS username and hardware IDs stay on your computer. Your save name is sent because you wrote it, so leave personal text out of it.
- **BG3 screenshots.** The app sends only screenshots taken after you turned the feature on. It never uploads your older screenshots. You have to be a member of the hub you send them to. If the hub has screenshots hidden, they're stored but not shown.
- **LedgerLink.** The app sends only the export string the addon already shows you, which is the same text you could paste yourself. Raid Ledger imports it right away, with no preview step. Pasting by hand still shows a preview (see the WoW page).

## Limits

Raid Ledger limits how fast linked computers can link and upload. The defaults are below. Admins can change them with environment variables (see [Configuration Reference](Configuration-Reference)).

| Limit | Default | Env var |
|---|---|---|
| Linked computers per account | 10 | — |
| Link code lifetime | 10 minutes | — |
| Link starts per IP | 10 / minute | `COMPANION_LINK_RATE_START_PER_MIN` |
| Pending links per network | 5 | `COMPANION_LINK_MAX_PENDING_PER_IP` |
| Uploads (messages) | 30 / minute per computer, 60 / minute per user | `COMPANION_INGEST_RATE_MESSAGES_PER_DEVICE_PER_MIN`, `COMPANION_INGEST_RATE_MESSAGES_PER_USER_PER_MIN` |
| Uploads (images) | 20 / minute per computer, 40 / minute per user | `COMPANION_INGEST_RATE_BLOBS_PER_DEVICE_PER_MIN`, `COMPANION_INGEST_RATE_BLOBS_PER_USER_PER_MIN` |
| BG3 screenshots | 20 per hour per user, across all hubs | — |

The per-user limits are shared by all of your computers, so linking more computers doesn't raise them. If you hit a limit, the app keeps the item queued and tries again later. If a hub's Gallery is full, the hub refuses new screenshots.

## Managing and Removing Computers

Your linked computers are listed on the **Raid Ledger Companion** card under **My Integrations**. The **Manage devices** link on `/link` also opens it. Each row shows the computer's name, when it was last seen, and a status:

- **Active**: the computer can upload game data.
- **Removed**: the computer can no longer upload. The row is dimmed and has no actions.

To change a name, click **Rename**. To revoke a computer, click **Remove** and confirm. It stops uploading immediately and has to be linked again to reconnect. Remove any computer you no longer use or don't recognise.

To link another computer, open **Install on another computer** below the list.

## For Developers

The app also has a local developer interface for testing. It is for operators and developers only and isn't meant for community use.

## Next Steps

- [WoW: Forever Characters and LedgerLink](WoW-Forever-Characters-and-LedgerLink): the addon and what imports show
- [Plugin System](Plugin-System): the plugins that read Companion uploads
- [Troubleshooting](Troubleshooting): common problems
