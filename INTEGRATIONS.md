# Integrations — the events feed (v1)

Other programs on the streamer's PC (Streamer.bot, a Stream Deck plugin, custom alerts, a
script) can follow what Pity Sense sees. The feed is **read-only** and **local only**: it
never leaves the PC, and nothing a program sends to it changes Pity Sense.

- **Subscribe:** `ws://127.0.0.1:47823/events` — a WebSocket; every message is one JSON
  object. On connect you get `hello`, then the current `state` (if there is one), then
  events as they happen.
- **Poll:** `GET http://127.0.0.1:47823/api/state` — the current `state` object
  (`{"type":"state","ready":false}` until Pity Sense has one).
- If port 47823 is taken, Pity Sense uses the next free one (47824 …); `GET /api/info` on
  the port you find answers `{"app":"Pity Sense", ...}`.

**Version promise.** Every event carries `"v": 1`. Fields are only ever *added*; nothing
in v1 is renamed, removed or changes type. A new major version would come with a new `v`
and the old one kept for a long overlap.

Every event has `v`, `type` and `at` (ISO 8601 time, local clock). Every event that has
`game` also has `gameName` (e.g. `"Honkai: Star Rail"`), and every event that has `banner`
also has `bannerName` (e.g. `"Character Warp"`) — the names an alert would show.

While the streamer has frozen or hidden the stream card, every event also has `viewers`
(`"frozen"` or `"hidden"`; absent: viewers see the live card). An alert should stay quiet then:
Pity Sense itself tells viewers nothing new (docs/LIVE-CONTROL.md, "What viewers get").

## Events

### `hello`
First message on connect. `app` ("Pity Sense"), `version`.

### `state`
Sent whenever anything in it changes (never more than once per change), and to every new
subscriber.

| field | meaning |
|---|---|
| `game` | `"hsr"` or `"wuwa"` |
| `gameName` | e.g. `"Honkai: Star Rail"` |
| `banner` | banner key, e.g. `"character"`, `"lightcone"`, `"standard"`, `"weapon"` |
| `bannerName` | e.g. `"Character Warp"` |
| `pity` | pulls since the last 5★ on this banner |
| `hardPity`, `softPity` | this banner's hard pity and where soft pity starts |
| `guaranteed` | `true` if the next 5★ is guaranteed featured |
| `pityUncertain` | how many pulls the pity could be off by (0 = exact) |
| `pityKnown` | `false` while Pity Sense doesn't know the pity yet (a new user's pulls from before it was installed); `pity` then counts only the pulls it saw (added after 0.6.0-beta.3) |
| `pityText` | the pity as Pity Sense shows it: `"?"`, `"12+"` (at least), `"40–49"` or `"40"` (added after 0.6.0-beta.3) |
| `featuredName` | the featured 5★ as read off the banner, or `null` |
| `pullsAvailable` | pulls the streamer can afford, read off the game's counters, or `null` |
| `session` | `{ active, pulls, fourStars, fiveStars, won5050, lost5050 }` |
| `lifetime` | `{ pulls, fiveStars, won5050, lost5050 }` |
| `lastFiveStar` | `{ name, pity, pityText, outcome, at }` or `null` (`pity`: exact only; `pityText` as shown, e.g. `"12+"` or `"61–70"`) |
| `paused` | `true` while "pulling on someone else's account" is ticked |
| `viewers` | `"frozen"` / `"hidden"` while the streamer holds the live numbers back from viewers, else `null` (the `!pity` paste then answers "The live numbers are paused on stream for now.") |

### `session_start`
`game`, `banner`. A session that starts by itself when the pull screen shows (the usual, from
0.6.0-beta.9) sends this at its first pull, not on sight: one where nothing was pulled ends
without a word — no `session_start`, no `session_end`. Every `session_start` has its `session_end`.

### `pull`
A pull (single or 10) was counted. `pulls` (1 or 10), `fourStars`, `fiveStars`, `exact`
(every card read; `false` when some were unreadable), `source` (`"detector"` or
`"manual"`), `pityBefore`, `pity` (after), `game`, `banner`. Where the pity isn't known exactly
(pulls from before Pity Sense, or a 10-pull whose order wasn't seen), `pityBefore` and `pity`
count only what Pity Sense saw: show `pityBeforeText` and `pityText` instead (`"10+"`, `"40–49"`,
`"?"`, or the number when it's exact). `pityKnown`: `false` while the pity after isn't known
exactly. (`pityText`, `pityBeforeText`, `pityKnown` added after 0.6.0-beta.8.)

### `five_star`
One per 5★ in a pull. `name` (or `null` if it couldn't be read), `pity` (the pity it
landed at, or `null` if it isn't known exactly), `pityText` (the pity as Pity Sense shows it:
`"74"`, `"12+"` when it's only at least that, `"61–70"` when it's a range; `null` if unknown), `outcome`: `"pending"` (50/50 not decided yet),
`"won"`, `"lost"`, `"guaranteed"`, `"featured"` (banners with no 50/50), `"standard"`.
Plus `game`, `banner`.

### `fifty_fifty`
A 50/50 was decided: `won` (bool), `name`, `byName` (`true` when Pity Sense settled it
from the name it read, `false` when the streamer answered). Plus `game`, `banner`.

### `session_end`
`pulls`, `fourStars`, `fiveStars`, `won5050`, `lost5050`, `averagePity` (or `null`),
`game`, and `banners`: one entry per banner pulled on
(`{ banner, bannerName, pulls, fourStars, fiveStars, won5050, lost5050 }`).

### `guess_open`
(added in v1, after 0.6.0-beta.6) A round of Guess the pity takes guesses: opened by the streamer or a mod, with the pull session (at its first pull
when it started by itself), or again after a 5★. `guesses` (already in, when a closed round opens again), `from` and
`hardPity` (the lowest and highest pull a guess can name), `command` (what viewers type, e.g. `"!guess"`), `game`, `banner`.

### `guess_close`
No new guesses. The round goes on until the 5★. `guesses`, `game`, `banner`.

### `guess_end`
The round is over. `reason`: `"won"`, `"unknown_pity"` (a 5★ came, but not at a pity that's
known exactly) or `"session_over"`. When won: `winner` (the viewer's Twitch name), `guess`, `pity`,
`exact`, `monthWins` (the winner's wins this month, this one included); else `null`, `null`, `null`,
`false`, `0`. `guesses`, `game`, `banner`. If the 5★ is taken back later, Pity Sense takes the win
back on its leaderboard; the feed doesn't send that.

### `goal_progress`
The streamer's goal moved, either way. `title`, `kind` (`"copies"` or `"save"`), `have`, `need`, `percent`, `done`, `game`.

### `goal_done`
The goal was reached. The same fields. Sent once, and again only if it was undone in between.

## Examples

### Streamer.bot (ready-made)
One action, pasted once — no WebSocket client to set up, no JSON to handle:

1. In Pity Sense: **Settings → Streamer.bot & other tools → Copy the Streamer.bot code**
   (or take [`streamerbot/PitySense.cs`](streamerbot/PitySense.cs) from this page).
2. In Streamer.bot: **Actions** → right-click → **Add**, name it `Pity Sense`.
3. In that action: **Sub-Actions** → right-click → **Core → C# → Execute C# Code**. Paste
   the code over what's there, tick **Precompile on application start**, then
   **Save and Compile**.
4. On any of your actions: **Triggers** → right-click → **Custom → Pity Sense**.

| trigger | arguments for your sub-actions |
|---|---|
| 5★ pulled | `%name%` `%pity%` `%pityText%` `%outcome%` `%bannerName%` `%gameName%` |
| 50/50 won · 50/50 lost | `%name%` `%bannerName%` `%gameName%` `%byName%` |
| Pull counted | `%pulls%` `%fourStars%` `%fiveStars%` `%pityBefore%` `%pity%` `%pityText%` `%pityBeforeText%` `%pityKnown%` `%bannerName%` |
| Soft pity reached | `%pity%` `%softPity%` `%hardPity%` `%guaranteed%` `%bannerName%` |
| Pity changed | `%pity%` `%pityText%` `%pityKnown%` `%hardPity%` `%softPity%` `%guaranteed%` `%pullsAvailable%` `%bannerName%` |
| Pull session started · ended | ended: `%pulls%` `%fourStars%` `%fiveStars%` `%won5050%` `%lost5050%` `%averagePity%` |
| Guess the pity opened · closed | `%guesses%` `%bannerName%`, opened also: `%from%` `%hardPity%` `%command%` |
| Guess the pity won | `%winner%` `%guess%` `%pity%` `%exact%` `%guesses%` `%monthWins%` `%bannerName%` |
| Guess the pity: no winner | `%reason%` `%guesses%` `%bannerName%` |
| Goal moved · Goal complete | `%title%` `%have%` `%need%` `%kind%` `%gameName%`, moved also: `%percent%` |
| Connected · Disconnected | `%version%` |

A pity (`%pity%`, `%pityBefore%`, `~pitySensePity~`) is a number when Pity Sense knows it exactly, and otherwise the text
it shows: `12+` (at least: pulls from before Pity Sense), `40–49` (a range) or `?` — never `0` for one it doesn't know
(before 0.6.0-beta.9 the action turned those into `0` or the bare lower number: paste the code again).

The triggers for Guess the pity and the goal came after 0.6.0-beta.6. If you pasted the code before that, paste it again;
your own actions keep their triggers.

Every trigger also has `%pitySenseEvent%` and `%pitySenseJson%` (the event as sent). Global
variables for text sources and chat messages: `~pitySensePity~`, `~pitySenseHardPity~`,
`~pitySenseGuaranteed~`, `~pitySenseBanner~`, `~pitySensePullsAvailable~`,
`~pitySenseLastFiveStar~` and more (the list is at the top of the code). The action finds
Pity Sense's port by itself, reconnects when Pity Sense restarts, and only listens.

### Streamer.bot chat commands: `!pity` and `!last5` (one paste)
For streamers whose chat bot is Streamer.bot. Nothing to build by hand: one import code.

1. In Pity Sense: **Settings → Streamer.bot & other tools → Chat commands → Copy the import code**
   (or take [`streamerbot/PitySense-chat.sb`](streamerbot/PitySense-chat.sb) from this page).
2. In Streamer.bot: **Import** (top bar) → paste into **Import String** → **Import**.

That adds one action, **Pity Sense chat commands** (group *Pity Sense*), and two commands,
`!pity` and `!last5`, switched on, 5 s between answers and 20 s per viewer:

- `!pity` → `Character Warp (Honkai: Star Rail): 61/90 pity. Next 5★ is guaranteed featured.`
  ("about 61/90" when the pity could be a few pulls off; "Soft pity!" once it starts)
- `!last5` → `Last 5★: Acheron at 74 pity, won the 50/50.`

The action reads `GET http://127.0.0.1:<port>/api/state` (the numbers the overlay already shows;
nothing private) only when someone types a command, finds Pity Sense's port by itself, and never
sends anything to Pity Sense. The reply goes to Twitch chat and into `%pitySenseReply%`, so a
YouTube or Kick message sub-action of your own can send it there too (and tick *YouTube Message*
under the commands' *Source(s)*). The words are at the top of the C# code (*WORDS*).

Pity Sense's own chat commands (Settings → Twitch → Chat commands) answer `!pity` too: keep one
of the two on, not both.

**How the import code is made.** `tools/streamerbot-export.js` builds it from
[`streamerbot/PitySenseChat.cs`](streamerbot/PitySenseChat.cs) in Streamer.bot's own export
format, read from real Streamer.bot 1.0.x exports: `base64("SBAE" + gzip(JSON))`, export
version 24; the C# goes in an *Execute C# Code* sub-action (type 99999, the code base64 in
`byteCode`), triggered by two command triggers (type 401). Its ids are fixed, so importing it
again replaces it instead of adding a second copy. `node tools/streamerbot-export.js --check`
(and `tests/streamerbot-chat.test.js`) fail if the code and the import code drift apart.

**Node.js**
```js
const ws = new WebSocket("ws://127.0.0.1:47823/events");
ws.onmessage = (m) => {
  const e = JSON.parse(m.data);
  if (e.type === "five_star") console.log(`5★ ${e.name ?? "?"} at pity ${e.pity}`);
  if (e.type === "state") console.log(`${e.bannerName}: ${e.pity}/${e.hardPity}`);
};
```

**Python**
```python
import json, websockets, asyncio   # pip install websockets
async def main():
    async with websockets.connect("ws://127.0.0.1:47823/events") as ws:
        async for raw in ws:
            e = json.loads(raw)
            if e["type"] == "pull": print(e["pulls"], "pulls, pity now", e["pity"])
asyncio.run(main())
```

**Stream Deck / anything that polls:** `curl http://127.0.0.1:47823/api/state`.

## What the feed is not
It is not a way to change Pity Sense (set pity, count a pull): those stay with the
streamer in the panel. Messages sent to `/events` are ignored. A website open in a
browser can't subscribe (its origin is refused); programs on the PC can.
