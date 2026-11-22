# Pity Sense — user guide

Pity Sense watches your game window while you pull and keeps your pity, 50/50 and session
numbers on a small card in your stream. Wuthering Waves and Honkai: Star Rail, on Windows.

Download the latest `PitySense-Setup-x.y.z.exe` from
[Releases](https://github.com/MaleficZenkai/pity-sense-releases/releases/latest). Once
installed, it updates itself.

## Getting started (about a minute)
1. **Install and open Pity Sense.** Windows may warn that the publisher is unknown — the
   installer isn't signed yet. Choose *More info → Run anyway*.
2. **Follow the four setup screens.** They open by themselves the first time:
   - **Open your game** — Pity Sense finds it by itself. It only looks at the picture; it
     never touches the game.
   - **Put it on your stream** — *OBS: Add it for me* finds OBS on your PC, connects with
     OBS's own settings and adds the overlay to your scenes. Nothing to type. If OBS's
     WebSocket server is switched off, the screen shows the one switch to turn on
     (*Tools → WebSocket Server Settings → Enable WebSocket server*). Streamlabs, Meld or
     something else: *Copy link* and add it as a Browser source, 1920×1080.
   - **Where's your pity now?** — let it read your pull history from the game (every
     banner at once), type it, or *New account*.
   - **You're live-ready** — *Test a pull* sends a pretend pull to your stream to check it.
3. **Open the Warp / Convene screen once**, any banner. That lets Pity Sense line itself up
   with your game.

You can skip any step and do it later from *Settings → Advanced*.

## The main screen
Everything you need while pulling, at a glance:
- **Pity** — the big number, out of the banner's hard pity, with a bar that shows where
  soft pity starts, and the 50/50 / Guaranteed tag.
- **Soft pity in · Pulls ready · 5★ in next 10** — how far, how many you can pull with what
  you have, and your odds.
- **Pull session** — *Start* before you pull, *End* after.
- **Last 10 pulls** and **Recent 5★** — with the character's or weapon's picture once
  Pity Sense has seen it on your screen.
- **Undo last change**, and the full **Pull log**.

When Pity Sense needs an answer (did that 5★ win the 50/50? count that pull?), it asks
with big one-tap buttons at the bottom; *Ask me later* puts the question away. The gear
opens **Settings**: the overlay's look, colour, corner and size, the 5★/4★ moments,
the recap, *Someone else's account*, the panel's language, Twitch, *Test it on stream*,
and **Advanced** — the full panel: pull log, detection, OBS, Twitch setup, help.

## Looks
Three overlay looks, each in your own colour (*Settings → Overlay look / Colour*):
- **Glass** — a small frosted card.
- **Minimal** — just the numbers and a tick bar over the game, no card.
- **Arcade** — a neon frame and pixel type.

**Character and weapon pictures** come from your own screen: when a 5★ (or a 4★, with
4★ names on) is revealed, Pity Sense keeps a small picture of it by name, on your PC. It
never downloads game art. Pulls made before Pity Sense saw them show a coloured tile
instead.

## What the card shows
- **Pity** — pulls since your last 5★, out of the hard pity for that banner (90 for a
  Star Rail character warp, 80 for light cones and for Wuthering Waves).
- **50/50** — whether your next 5★ is guaranteed to be the featured one.
- **Pulls available** — read off the game's own currency counters on the banner screen.
- **Session** — pulls, 5★ and 4★ since you clicked *Start pull session*; a recap card can
  appear when the session ends.
- **5★ moments** — a pop-up when a 5★ lands, with the name when Pity Sense could read it.

## Pull sessions
Click **Start pull session** before you pull and **End pull session** after. Only pulls
inside a session are counted; anything that looks like a pull outside one is held with a
*Count it?* question, so a loading screen or a shop can never add to your numbers by
mistake. A session stays open until you end it, so a chat break mid-session never stops
the counting.

**The overlay is blank after starting OBS?** OBS was opened before Pity Sense and doesn't
retry by itself: in OBS, double-click the Pity Sense source → *Refresh cache of current
page*. Turn on *Start with Windows* (Pity Sense offers it) so it's always running first.

**Pulling on a viewer's account?** Turn on *Settings → Someone else's account*; Pity Sense
ignores everything until you turn it off.

## The 50/50 and guarantees
Pity Sense can't see a 50/50 you lost before you installed it, so for each banner it asks
once (Get set up) whether your next 5★ is guaranteed — or fills it in from the game's own
history. Until it knows, a featured 5★ isn't called a win: the panel asks **"a 50/50
win, or were you guaranteed?"**. Any 5★'s result can be corrected later: *Last 5★ →
Change*.

## Fixing a number
*Settings → Advanced → Live → Fix the numbers* lets you set the pity, the 50/50, add or remove pulls, and **Undo**
takes back the last change. Every change is kept in a log (the Pull log tab) so you can
always see where a number came from. You can export the whole history as a spreadsheet.

## Check against the game's own history
*Live → Fix the numbers → Check with the game's own history…* First open the pull history
in the game (Star Rail: **Warp → Records**; Wuthering Waves: **Convene → History**), any
banner. Pity Sense then shows, per banner, the game's pity and 50/50 next to its own and
offers **Use the game's numbers** if they differ (Undo takes it back).

How it works: when you open the history, the game saves the address of that page in one of
its own files. Pity Sense reads that file and asks for the same records you see in the
game (the last 6 months) — the way the well-known trackers do, without a script to paste.
It never touches the game while it runs and never changes a game file; the address is
used once and never saved or sent anywhere else. "31+" means no 5★ in those 6 months, so
at least that many. For Wuthering Waves it only reads the in-game browser's own log; if
the address isn't there, it tells you rather than digging further.

## Twitch extras (optional, all off by default)
Settings → Twitch extras → **Connect Twitch**. Then you can switch on:
- **Chat commands**: `!pity`, `!luck`, `!5050`, `!bless` (before a pull), `!lucky`.
- **Chat announcements** of 5★ and session recaps.
- **Auto Predictions** ("5★ in the next 10?") — needs Affiliate or Partner.
- **Auto clips** of 5★ moments (only while live).

## Languages
**Your viewers' language** — Settings → Overlay → **Viewers' language**: the overlay, the
session recap and the chat replies in English, Español, Português (Brasil), Français,
Deutsch, 日本語, 한국어 or 简体中文.

**Your own language** — Settings → App → **Panel language**: everything in this panel,
including the tracker's messages, the pull log and error advice, in the same 8 languages.
*Automatic* (the default) follows your Windows language. Two things stay in English for now:
the "What's new" notes and the occasional notice sent from the developer.

**The game in another language** works too: pulls are counted in any game language. The
names of 5★s and "pulls available" are read from English game text, so with another game
language they may stay blank.

## Integrations (Streamer.bot, Stream Deck, custom alerts)
**Streamer.bot**, ready-made: Settings → **Streamer.bot & other tools** → **Copy the
Streamer.bot code**, then follow the four steps shown there (about a minute). You get
triggers like *5★ pulled*, *50/50 lost* and *Soft pity reached* for alerts, sounds and scene
changes, plus variables such as `~pitySensePity~` for chat messages and text sources.

Anything else on your PC (Stream Deck, custom alerts, your own scripts) can follow your
pity, pulls and 5★ live through the same small read-only feed — see
[INTEGRATIONS.md](https://github.com/MaleficZenkai/pity-sense-releases/blob/main/INTEGRATIONS.md).
Nothing leaves your PC, and nothing a program sends can change your numbers.

## Updates
Pity Sense checks for updates when it starts and every six hours while running. When one is
ready, a bar at the top says *Restart now*. After an update, *What's new* shows what
changed. Settings → App → *Get test versions first (beta)* gives you new versions a few
days early.

New characters, weapons and banners usually arrive without an update at all: Pity Sense
fetches a small signed "game pack" about once an hour.

## Privacy — what stays on your PC, what doesn't
- **Your numbers, pull history and settings** are files in `%APPDATA%\Pity Sense`, with
  daily backups. Nothing about your pulls is sent anywhere.
- **Pull recordings** (Settings → Detection → *Save a video of each pull*) are off by
  default and stay on your PC.
- **Sent over the internet:** the update check and the game-pack fetch (GitHub), and
  Twitch calls if you connected Twitch. Problem reports are opt-in and never include
  passwords or logins.
- Your OBS and Twitch passwords are stored encrypted with Windows' per-user encryption.

## Is this safe to use with the games?
Pity Sense only *looks at* the game window, through Windows' screen capture — the same
thing OBS does to show your game on stream. It never reads the game's memory or files,
never sends it input, never changes anything about it, and doesn't attach to it in any way.
Nobody can promise what a game's rules will say tomorrow, so use your own judgement; if you
want certainty, ask the game's support whether capturing the game window is allowed (it's
what every streamer does).

## When something goes wrong
The status line at the top says what happened and what to do. If it keeps happening:
Settings → App → **Save diagnostics** makes a file with Pity Sense's version, settings and
recent logs (passwords and logins left out) that you can send along with your report.

Common ones:
- **"Windows didn't let Pity Sense capture the game"** — restart Pity Sense.
- **"The game can't be captured right now"** — if the game runs as administrator, run Pity
  Sense as administrator too (or restart the game).
- **"Can't reach OBS"** — start OBS and check *Tools → WebSocket Server Settings → Enable
  WebSocket server*.
- **"OBS didn't accept the password"** — copy it again from *Show Connect Info*.
- **Pity Sense counted something that wasn't a pull** — click *Undo*, then tell us: the
  pull recordings (Settings → Detection) are what make the next version better.

## Requirements
Windows 10 or 11 (64-bit), the game in a window or borderless window, OBS 28 or newer for
the automatic overlay setup. Any screen size and shape, including ultrawide.
