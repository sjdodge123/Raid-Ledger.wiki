# WoW: Forever Characters and LedgerLink

WoW: Forever characters aren't on the Blizzard Armory, so Raid Ledger can't look them up the way it does for other WoW versions. You get their data in with **LedgerLink**, a small in-game addon. It writes your character, guild roster and raid pulls into an **export string**. You paste that string into Raid Ledger, or the [Companion App](Companion-App) uploads it for you.

Addon source: [github.com/sjdodge123/ledger-link](https://github.com/sjdodge123/ledger-link).

## Installing LedgerLink

1. Install LedgerLink from CurseForge or GitHub into your Forever client's AddOns folder (`World of Warcraft/_forever_/Interface/AddOns/LedgerLink`).
2. Make sure it's ticked in the in-game AddOns list.
3. In game, export with `/rl export char`, `/rl export guild` or `/rl export raid`, then copy the string with Ctrl+C. LedgerLink can also export automatically when you log out. The addon's own settings live in its repo.

## Importing an Export String

### Pasting in the browser

You can paste in either of two places:

- **New character:** open **Add Character**, pick WoW: Forever, and click **Import LedgerLink character**. The other option is **or add manually**.
- **Existing character:** on the character's page, click **Import string**. Only the character's owner sees this button.

In the dialog:

1. Paste into **Export string**. The dialog reads each part of the string as you paste (for example *Character · RL1* or *Guild · page 2 of 3*) and shows its size against the 256 KB limit.
2. Click **Check string**. A preview shows what will change. If a part has nothing new, the preview says so ("Already imported…" or "This export is older than the data already imported…").
3. Click **Import**. Then choose **Import another** or **Done**.

One paste can hold a character string, a guild export (up to 8 pages, in any order) and a raid string together. All of them must come from the same character within 10 minutes. If one part fails, nothing is imported.

### Automatic upload with the Companion

Link the [Companion App](Companion-App) on the PC you play on and turn on WoW: Forever in the app. It then uploads each export when you log out. The paste dialog shows a **Make this automatic —** link until you've linked a computer.

Companion uploads are imported right away, with no preview step. An upload that's the same as, or older than, what's stored changes nothing.

### Common errors

| Error | Fix |
|---|---|
| Not an import string | The text doesn't start with `!RL1!`. Copy the whole string from the addon window. |
| String looks cut off | Part of the string is missing. Copy it again from the addon window with Ctrl+A, Ctrl+C. |
| Too many imports — try again later. | There's an hourly import limit per user. Wait and retry. |
| Hardcore characters can't be added from an import yet. | You can't create Hardcore characters from an import yet, either by pasting or with the Companion. |

### Realm rulesets (admins)

To create a new character automatically, Raid Ledger needs to know the realm's ruleset (Normal, PvP, Roleplaying or Hardcore). If the export doesn't say, Raid Ledger uses the **Realm rulesets** list on the **Blizzard API** card under **Admin → Settings → Integrations**. Add one row per Forever realm. A Hardcore entry there is never used to create a character.

## The Contract (v1)

The export string format belongs to Raid Ledger. It's documented in `packages/contract/ledgerlink/v1/CONTRACT.md` in the Raid Ledger repo. Version 1 strings start with `!RL1!` followed by the section (`char`, `guild` or `raid`). The data is compressed and base64-encoded.

- Raid Ledger rejects a string with any unknown field, so new fields are released on the server first.
- The guild export never carries officer notes. A member's public note is included only if that player opted in.
- A change that would break existing strings gets a new version folder (`v2/`). For a while afterwards the server accepts both versions.

## Character Sheets

A WoW: Forever character page shows the data from its last import. The source line under **Equipment** reads *via addon · date*.

| Section | What it shows |
|---|---|
| **Equipment** | Each equipped item and its item level. Click an item for details. |
| **Talents** | The Forever talent tree, three sub-trees side by side. |
| **Quests** | **In progress** (quest log with objectives) and **Completed dungeon quests**, grouped per instance. |
| **Saved instances** | Raid and dungeon lockouts: name, difficulty, bosses killed out of total, and *Resets in …*. Expired lockouts drop off. |
| **Professions** | Professions and skill. The owner enters these by hand; LedgerLink doesn't export them yet. |
| **Your guild recommends** | Addons your guild officers suggest. |

A character with no import yet shows a hint instead: *WoW: Forever gear isn't on the Blizzard Armory yet…* (the Talents section shows the same kind of hint).

### What's read-only

Gear, talents, quests and saved instances come only from LedgerLink. You can't edit them by hand on the website. To update them, export again in game and re-import, or let the Companion upload. A newer import replaces what's shown; an older or identical one changes nothing.

An admin can remove a character imported from LedgerLink with **Unlink character** on its page. This deletes the character and all of its imported data, and frees the in-game character so its rightful owner can re-import it. It can't be undone.

## WoW: Forever Guild Hubs

A guild export fills the guild hub's roster. The person importing must be on that roster. A newer snapshot replaces an older one, and an older snapshot is ignored. The Overview can show these Forever widgets: Class breakdown, Level progression, Role breakdown, Dungeon quests, Recent dings, Guild professions, Who's saved, Last seen, Gear readiness, Raid progress and Ready for next run. Each widget hides itself until it has data.

### Raids tab

The **Raids** tab shows **Role composition & bench** for the next raid. Guild editors also see a **Schedule for guild** link. The raid schedule and attendance are on the hub's Events tab.

**Progression** and **Loot** tabs are planned but **not available yet**.

## Next Steps

- [Companion App](Companion-App): automatic uploads
- [Roster Management](Roster-Management): characters and rosters
- [Events and Scheduling](Events-and-Scheduling): scheduling guild raids
- [Plugin System](Plugin-System): the World of Warcraft (Blizzard) plugin
