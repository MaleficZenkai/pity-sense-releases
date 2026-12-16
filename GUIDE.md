# Pity Sense — user guide

Pity Sense watches your game window while you pull and keeps your pity, 50/50 and session
numbers on a small card in your stream. Honkai: Star Rail, Wuthering Waves, Genshin Impact and
Zenless Zone Zero, on Windows (the last two are new: see *Genshin Impact* and *Zenless Zone Zero* below).

Download the latest `PitySense-Setup-x.y.z.exe` from
[Releases](https://github.com/MaleficZenkai/pity-sense-releases/releases/latest). Once
installed, it updates itself.

## Getting started (about 3 minutes)
1. **Install and open Pity Sense.** Windows may warn that the publisher is unknown — the
   installer isn't signed yet. Choose *More info → Run anyway*.
2. **Agree to the Terms.** The first screen links the Terms of Use and the Privacy Policy
   (*Show* opens each inside the app). *I agree* goes on; *Not now — quit* closes Pity
   Sense, and it asks again next time. It asks once more only if the Terms change.
3. **Follow the four setup screens.** They open by themselves the first time:
   - **Which game do you stream?** — Star Rail, Wuthering Waves, Genshin Impact, Zenless
     Zone Zero: pick every one you stream. The one that's running is already picked. Pity Sense only looks at the picture; it never touches the game.
   - **Put it on your stream** — pick the app you stream with:
     - **OBS Studio**: *Add it for me* finds OBS on your PC, connects with OBS's own
       settings and adds the overlay to your scenes. Nothing to type. If OBS's WebSocket
       server is switched off, the screen shows the three clicks to turn it on (*Tools →
       WebSocket Server Settings → Enable WebSocket server → OK*) and carries on by itself
       the moment you do. It asks for a password only if OBS turns one down.
     - **Streamlabs**: *Add it for me* puts the overlay into your Streamlabs Desktop scenes
       with one click — open Streamlabs first. Usually that's all; if Streamlabs asks for its
       API token, the screen shows where to find it (see *Streamlabs and other streaming
       apps* below). Once it worked, the steps by hand fold away under *Show the steps by
       hand*.
     - **Other app** (XSplit, Meld, PRISM, vMix…): add a browser source with
       the link shown, 1920×1080. The screen says **✓ Pity Sense sees your overlay** the
       moment your app shows it.
   - **Where's your pity now?** — for each game you picked: *Read* your pull history from
     the game (every banner at once; *Use these and continue* uses what it found), type it
     for the banner it names (*Change* picks another), or *New account*. When you type it,
     it also asks **Is your next 5★ guaranteed?** for the character and light cone banners
     (*Yes — I lost my last 50/50*, *No, it's a 50/50* or *Not sure*).
   - **You're ready** — four lines, each green or with the one button that fixes it: your
     game (seen now, or *when you open it*), your overlay on your stream, your pity, and Twitch
     chat (optional). *Try it now* plays a pretend pull on your overlay, in the app and on your
     stream, and checks that viewers would see it. It's only a test: never counted, saved or
     said in chat, and the overlay marks it *Test*. **Start Pity Sense with Windows** is ticked
     (untick it if you'd rather not). Your viewers see the overlay in your panel's language
     (change it on the Overlay page).
4. **Open the game's pull screen once** (Star Rail: Warp; Wuthering Waves: Convene; Genshin
   Impact: Wish; Zenless Zone Zero: Signal Search), any banner. That lets Pity Sense line
   itself up with your game.

You can skip any step (*Skip setup*) and do it later from *Pity tools*. Setup is asked only
once, even if Pity Sense later moves to another port.

## If you just play
You don't need to stream to use Pity Sense. On the first setup screen, **How will you use
Pity Sense?** asks *I stream* or *I just play*. Pick **I just play** and:
- setup skips the streaming steps (your streaming app, the overlay, Twitch). It's your game,
  your pity, then **You're ready**: your game, your pity, and your game's history (optional:
  *Link it* reads the pulls you made while Pity Sense was closed; skipping it is fine).
- Live, Settings and Pity tools say nothing about OBS, the overlay or "your stream", and never
  warn about them. The Overlay page and the stream cards are gone.
- Settings starts with **How you use Pity Sense**: switch back to *I stream* there, and turn on
  the **5★ sound**, a short chime on this PC when a 5★ lands. The streaming settings are folded
  away under **Streaming (off)**, kept as you left them; its *I stream* button brings them back.
- **5★ moments**: when a 5★ lands and Pity Sense needs to know whether you won the 50/50, the
  question waits on Live (*Won the 50/50* / *Lost*) until you answer. Pity Sense also sends it as a
  Windows notification with *Won* / *Lost* while its own window isn't the one in front. Over a
  full-screen or borderless game, or with Do not disturb on (Windows 11 can turn it on by itself
  while you play), Windows doesn't pop it up: it waits in the notification centre (Windows + N).
  Answer whichever you see first; the other one then answers nothing and just opens Pity Sense.
  While you're presenting your screen it isn't sent at all. With the **5★ sound** on, the chime
  plays either way. (This hasn't been tried in a real full-screen game yet: please tell us what
  you see.) Live's **5★ moments** card turns the sound on or off and has *Try it now*.

Streaming after all? Settings → *How you use Pity Sense* → **I stream** (or, while streaming,
Settings → Advanced settings → App → **I just play** to go the other way). Nothing is lost
either way. If you used Pity Sense before this choice existed, you're on *I stream*, as before.

**Streaming, with OBS closed.** In *I stream*, Pity Sense only checks your overlay, OBS and your
scenes while your streaming app is open or you're live. With OBS (or Streamlabs) closed, Live
says **OBS is closed** (or *Your streaming app is closed*) in grey, and nothing about the overlay
is a warning. The checks start by themselves the moment you open it or go live.

## Streamlabs and other streaming apps
The overlay is a web page your streaming app shows as a **browser source**. It works in any
app that has one — OBS Studio, Streamlabs Desktop, XSplit, Meld, PRISM, vMix —
at any size: it scales itself to the size of the source, with its corner on the source's
real edge, so 1280×720 or 3840×2160 look the same as 1920×1080. 1920×1080 (or your canvas
size) is best.

**Streamlabs Desktop, one click.** Open Streamlabs Desktop, then click *Add it for me*
(setup's stream step, or *Settings → Your stream → Set up / fix in Streamlabs*). Pity
Sense adds a **Pity Sense** browser source to your game scenes, on top and full size, and
checks that Streamlabs shows it. It talks to Streamlabs on your PC only, and usually needs
nothing from you. If Streamlabs only lets apps in with its **API token**, Pity Sense asks
for it once:
1. In Streamlabs, click the **gear** (Settings) at the bottom left.
2. Open **Mobile** (**Remote Control** in older versions).
3. Under **Third Party Connections**, turn on **Allow third party connections**.
4. Copy the **API Token** and paste it into Pity Sense.

The token is kept encrypted on your PC (*Forget token* removes it). Click *Set up / fix in
Streamlabs* again any time the overlay goes missing; it fixes the source instead of adding
a second one.

**Streamlabs Desktop**, by hand (about a minute, once):
1. In the scene with your game, click **+** above **Sources**.
2. Choose **Browser Source** → **Add Source**, name it **Pity Sense** → **Add Source**.
3. Paste the link from Pity Sense (*Put it on your stream → Streamlabs*, or *Overlay →
   Copy link*) into **URL**.
4. Set **Width** to **1920** and **Height** to **1080** → **Done**.
5. Drag **Pity Sense** to the top of your Sources, above the game.

(The menu names here are Streamlabs' English ones; in another language they're in the same
place.)

**Any other app**: add a **Browser** source (some apps call it *Web page* or *Web
browser*), paste the link as its address, make it 1920×1080 and put it above your game.
Setup shows **✓ Pity Sense sees your overlay** as soon as it's up, and the side menu says
**Stream · Overlay showing**.

**The overlay file — never blank.** A browser source loads its page once. An overlay
that's already showing finds Pity Sense again by itself when Pity Sense restarts, and Pity
Sense fixes its own source in OBS Studio and Streamlabs Desktop (if you used *Add it for
me*). But a plain link added in another app stays blank if that app opened it **before**
Pity Sense was running (or while Pity Sense had to use another port because something else
took its usual one) — refresh the source once. To never need that, *Save the overlay file*
(setup's stream step, Streamlabs or Other app) saves **Pity Sense overlay.html**; add that
file instead of the link (OBS Studio: tick **Local file** and choose it; Streamlabs and other
apps: their *Local file* option if they have one, or the file's `file:///` address as the
URL). It waits for Pity Sense, finds it on whichever of its ports it's using, shows the
overlay, and finds it again if Pity Sense restarts. It never sends anything anywhere: it
only looks for Pity Sense on this PC.

## Finding your way around
**In a normal-sized window** there's a side menu on the left:
- **Live** — everything you need while pulling (below), with a live preview of your
  overlay beside your pity.
- **Pull log** — every pull Pity Sense counted, with its pictures, and what it saw.
- **My 5★s** — every 5★ Pity Sense knows, newest first, with the pity it took and its 50/50.
  Under the list is a link for a Just Chatting or BRB scene: your newest 5★s on stream.
- **Overlay** — how the overlay looks on stream (see *The Overlay screen*).
- **Settings** — about 8 rows on purpose: **Your stream** (your streaming app — only its own
  card shows: the OBS password only for OBS, Streamlabs' button only for Streamlabs, the overlay
  link for any other app — and the overlay's look), **Twitch and chat** (Connect Twitch, Auto
  Predictions, Auto clip every 5★, **Chat** — the commands and the 5★ and recap lines in one
  switch — and your **Goal**), and **5★ clips**. After you connect Twitch, a card offers to
  **Turn on the usual** in one click, and says exactly what that is. Everything most streamers
  never need is in one fold at the bottom, **Advanced settings**, closed until you open it:
  Counting (*Only count pulls during a pull session*, *Start and end pull sessions yourself*,
  *Read 5★ names*), Detection (including
  *Game capture*, below), more for your streaming app (scenes, the OBS dock), more for Twitch and
  chat (the commands and the announcements one by one, Guess the pity, voting time, a bot
  account, Channel Points, each command), the Mod page, Streamer.bot & other tools, Shortcuts,
  Backups and moving to a new PC, App (panel language, *Start Pity Sense with Windows*, *Update
  when I stop streaming*) and Help and testing (PC check, diagnostics, test versions). Its row
  says *Changed by you: N* when you changed any of them. **About** is last, with **Get help**.
- **Pity tools** — the full panel: **Fix the numbers**, **Check with the game's own history**
  and **Earlier days**, each a plain button; the setup checklist.

Under the menu, **Game · Stream · Twitch** show what Pity Sense is connected to (click for
details): *Stream* says **Overlay showing** whenever your overlay is up in any streaming
app, or *OBS connected*. A running pull session shows there too.

**In a small window or an OBS dock** Pity Sense uses a compact layout: one column, no side
menu. If Pity Sense has several notices for you (a full disk, a taken port…), they fold into
one line at the top — *3 notices · Show* — so Live stays in view; each one has the button it
mentions (*Restart*, *Check for updates*). The **gear** at the top right opens Settings (the overlay's look and the rest of the
Overlay screen, plus the panel's language); *Pity tools, pull log, all settings and help* at its bottom opens the full panel
with its own tabs (Live · Pull log · Settings) and a *Back* button. Where this guide says
*Settings → …*, that's the side menu's Settings — in the compact layout, gear → *Pity tools, pull log, all settings and help*
→ *Settings*.

## The main screen (Live)
Everything you need while pulling, at a glance:
- **Pity** — the big number, out of the banner's hard pity, with a bar that shows where
  soft pity starts, and the 50/50 / Guaranteed tag.
- **Soft pity in · Pulls ready · 5★ in next 10** — how far, how many you can pull with what
  you have, and your odds. Once you're in soft pity, the first one becomes **Next pull**: the
  chance of a 5★ on that one pull. What each number means and where the odds come from:
  [How Pity Sense works out your odds](ODDS.md).
- **Pull session** — starts by itself when your pull screen shows; *End* it when you're done,
  or let it end by itself (see *Pull sessions* below).
- **Last 10 pulls** and **Recent 5★** — with the character's or weapon's picture once
  Pity Sense has seen it on your screen.
- **Undo last change**, and the full **Pull log**.

When Pity Sense needs an answer (did that 5★ win the 50/50? count that pull?), it asks
with big one-tap buttons — at the top of Live in a normal window (a dot on *Live* in the
menu), as a sheet at the bottom in the compact layout; *Ask me later* puts the question
away.

**If the tracker doesn't start** (the part of Pity Sense that watches the game), Live says
so after about 15 seconds, with **Restart** and **Save diagnostics** — even if it never
showed any numbers. The numbers stay blank (–) until it runs.

## The Overlay screen
*Overlay* in the side menu (the gear in the compact layout):
- **Overlay look** — Glass, Minimal or Arcade; **Colour**, **Corner** and **Size**.
  Until you pick a corner, the card sits in **each game's best spot**: the top corner that
  covers least of the game's own buttons (top left in Star Rail, top right in Wuthering
  Waves). Pick one and it stays there in every game; *Use each game's best spot* goes back.
- **Show the card** (always, or only while pulling), **5★ and 4★ moments** (they land right
  beside the card, never over the game's own reveal), **Recap when you finish**, **Someone
  else's account** (pulling for a viewer: nothing is counted) and **5★ sound** — a short
  chime when a 5★ lands, off by default, with its own volume and a *Play* button. It plays
  through your PC's sound, so your stream hears it with your desktop audio. Then the
  **Viewers' language**.
- **More overlay options** (folded, under those): **Pity label** (a small "Pity" by the
  number, on by default), **Big & simple** (only the pity and the 50/50, larger),
  **Today's 5★ under the card** and the **!pity reminder**.
- In a normal window, a **preview** of the card as your viewers see it — your real
  numbers, in their language — and whether it's **on your stream now**.
- **Twitch** (connect or change it) and **Test it on stream** (a pretend pull with your
  real numbers, for a few seconds).

On Live (normal window), the preview has the three looks right under it, and *Test a
pull* / *Customize*. Hover or focus (Tab) the pity ring to see what the number means: where
soft pity starts, hard pity and how many pulls are left to it, the game's official 5★ rate
and what your next 5★ will be (50/50, 75/25 or guaranteed). After an update, a short
*What's new* note sits at the top of Live until you click *Got it*.

## About, help and the legal texts
*Settings → About* (compact layout: gear → *Pity tools, pull log, all settings and help* → *Settings*): the version,
**Get help**, and the **Terms of Use**, **Privacy Policy** and **Licences**, which open
inside the app (in English; a note says so in other languages). The Privacy Policy opens on
its short version, five points in your language; the full text is one click away.

**Get help** is the one way in for help: *Report a problem*, *Send feedback*, the *Setup
checklist*, *Check my PC*, this *User guide*, and *Ask other streamers* (the Pity Sense
Discord — public, so never post a report file there).

## Looks
Three overlay looks, each in your own colour (the Overlay screen: *Overlay look*, *Colour*):
- **Glass** — a small frosted card.
- **Minimal** — just the numbers and a tick bar over the game, no card.
- **Arcade** — a neon frame, pixel numbers and bold small words (they stay readable on a
  720p or phone stream).

**Character and weapon pictures** come from your own screen: when a 5★ (or a 4★, with
4★ names on) is revealed, Pity Sense keeps a small picture of it by name, on your PC. It
never downloads game art, and no character or weapon art comes with it. Pulls made before Pity Sense saw them show a coloured tile
instead.

## What the card shows
- **Pity** — pulls since your last 5★, out of the hard pity for that banner (90 for a
  Star Rail character warp, 80 for light cones and for Wuthering Waves).
- **50/50** — whether your next 5★ is guaranteed to be the featured one.
- **Pulls available** — read off the game's own currency counters on the banner screen.
- **Next pull · Next 10** — the chance of a 5★ on your one next pull, and somewhere in your
  next 10. Once your pulls are enough for a sure 5★ but not a sure featured one, *Next 10*
  becomes **Featured w/ pulls**: the chance the pulls you have get the featured 5★. 100% only
  when it's certain (see [How Pity Sense works out your odds](ODDS.md)).
- **Session** — pulls, 5★ and 4★ since the pull session started; a recap card can appear
  when the session ends.
- **5★ moments** — a pop-up when a 5★ lands, with the name when Pity Sense could read it.

## Pull sessions
Pity Sense counts pulls during a **pull session**. You don't have to start one: it starts by
itself when your game's pull screen shows (Warp, Convene, Wish or Signal Search), in any
language the game is set to. When you're done, click **End pull session** on Live, or just
leave it: it ends by itself after **15 quiet minutes** with no pull and no pull screen (you
can change the minutes in *Advanced settings*). Sitting on the pull screen while you talk to
chat keeps it going.

What the session does in public waits for your **first pull**: the *Guess the pity* round
and its chat line, a Twitch Prediction, the Channel Points reward, and Streamer.bot's
*Pull session started*. If you only looked at the pull screen and pulled nothing, nobody
hears about it — the session goes away by itself, with no recap.

After you click **End pull session**, a new one doesn't start while the pull screen is still
up. It starts again when you leave the pull screen for a minute and come back, or as soon as
you pull. (*Rehearse a pull session* works on the pull screen too: a session that started by
itself with nothing pulled makes way for it.)

**Worth knowing.** For those minutes after your pull screen shows, anything that looks
exactly like a pull is counted, even without you doing anything — that's what makes the first
5★ of a stream count on time. In our 442 test recordings nothing else was ever taken for a
pull. If it ever counts something that wasn't a pull, take it back with **Undo**, or *Remove*
in the pull log — or turn on *Start and end pull sessions yourself* (below).

**Prefer to start and end sessions yourself?** Turn on *Settings → Advanced settings →
Counting → Start and end pull sessions yourself*. Then click **Start pull session** before
you pull and **End pull session** after: only pulls in a session you started count, a session
never ends by itself (a long chat break doesn't stop it), and *Only count pulls during a pull
session* stays on with it. When your pull screen shows with no session running, Live offers
to start one (*On the Warp screen — start a pull session?*; *Not now* puts it away for a
while).

**The recap.** *Recap* on Live's session row opens the session's story: the pulls (and what
they're worth in Stellar Jade or Astrite), every 5★ on its own pity bar with its 50/50, how lucky
that was against the game's odds, and the 50/50 record. A 5★ still waiting for its 50/50 answer
shows as *pending* until you answer, even after the session ended. *Show on stream* plays the
same card for viewers (it also plays by itself when a session ends, unless *Recap when you
finish* is off).

**Pulls outside a session.** Nothing is lost. A pull Pity Sense sees with no session running
(for example one it saw without seeing your pull screen first, or any pull while you start
sessions yourself) **waits** on Live instead of being counted:
- One pull: **Count this pull?** — *Count it* or *Ignore*.
- Several: **21 pulls waiting (2 × 10-pull, 1 single)** — *Count all*, or *Review* to see
  them one by one (each with its banner and time) and *Count* or *Dismiss* each. *Dismiss
  all* drops them.

Each one counts on the banner you pulled it on, even if you've opened another banner since,
5★ and its 50/50 question included. Counting them starts a pull session if none is running.
A note at the bottom says what was counted, with **Undo**: it takes the whole count back in
one step — the session too — and the pulls wait again.

**The overlay is blank after starting your streaming app?** It was opened before Pity
Sense, and a plain browser source doesn't retry by itself. With OBS Studio and Streamlabs
Desktop (after *Add it for me*), Pity Sense repairs it by itself a few seconds after it
starts.
Anywhere else: refresh the source once (OBS / Streamlabs: double-click it → *Refresh cache of
current page*), or use **the overlay file** instead of the link (see *Streamlabs and other
streaming apps*), which waits for Pity Sense by itself.
Keep *Start Pity Sense with Windows* on (setup ticks it; Settings → Advanced settings → App) so it's always
running first.

**Pulling on a viewer's account?** Turn on *Someone else's account* on the Overlay screen;
Pity Sense ignores everything until you turn it off.

### A picture to post

- **Session recap:** open *Recap* on Live and click **Share image**. Pick *Wide* (1200 × 675) or *Tall* (1080 × 1920), then **Save image** or **Copy image**. What you see is the file you get.
- **Gacha Wrapped:** *My 5★s → Make my Wrapped* turns a month or a year into one picture: your pulls, 5★s, luckiest 5★ and 50/50 record. It only counts what Pity Sense knows. If it started counting inside that month or year, the picture says since when. A 50/50 still waiting for its answer shows as pending.

The pictures are made on your PC. Nothing is uploaded, and there's no game art, account or UID on them. A name only goes on if you switch it on and type one.

### A short of every 5★

**Off in this version:** Pity Sense can't yet be sure where the game sits in your stream, so it couldn't black out your UID on every frame. The switch comes back when it can. What follows describes how it works when it's on.

*Settings → 5★ clips* (off by default) makes a vertical clip of 20–30 seconds with your 5★ card on it. It uses your streaming app's **replay buffer**, so you need OBS Studio or Streamlabs Desktop on the same PC.

1. Switch it on and pick a folder.
2. If OBS's replay buffer is off, **Turn on the replay buffer for me** lists exactly what would change in OBS. Nothing changes until you click *Change it in OBS*, and *Put OBS back as it was* undoes it. OBS has to be closed and opened once afterwards. It can't be changed while OBS is streaming or recording.
3. When a 5★ lands, your streaming app saves the last minute. The clip is made after your stream and pull session are over, one at a time, so it never costs you frames. If Pity Sense asks which banner a pull was on, its clip waits for your answer; ignore the pull and there's no clip. A clip that can't be made says why in the list.

Everything on your stream is in the clip: the game, your voice, your camera, chat, alerts and music. Watch it before you post it. Pity Sense never uploads clips, and never changes or deletes your own replay files (you can delete those yourself).

## When your pity isn't known yet
Pity Sense can't see pulls you made before you installed it. Until a banner's pity is known it
shows **?** instead of a made-up 0 — and **12+** once it has counted 12 pulls there (at least
that many). It becomes known when you read the game's own history (below), type it under
*Fix the numbers* (*It's 0* for a brand-new account), or a 5★ is counted on that banner.

## Beginner banners
Genshin Impact's **Beginners' Wish** is under *Genshin Impact* below.
A new account's **Departure Warp** (Star Rail) and **Novice Convene** (Wuthering Waves) each
have their own tab and their own pity: 50 pulls, 10 at a time for 8 passes, a standard 5★
within those 50 — no 50/50. Pity Sense can't read these banners' names off the screen yet, so
if one of their 10-pulls is counted on another tab, the self-check spots it (the passes went
down by 8, not 10 — no other 10-pull costs 8) and moves it to the beginner banner. Undo takes
that back.

## The 50/50 and guarantees
Pity Sense can't see a 50/50 you lost before you installed it, so for each banner it asks
once (Get set up) whether your next 5★ is guaranteed — or fills it in from the game's own
history. Until it knows, a featured 5★ isn't called a win: the panel asks **"a 50/50
win, or were you guaranteed?"**. Any 5★'s result can be corrected later: *Last 5★ →
Change*.

## Genshin Impact
Genshin Impact is new in Pity Sense. Your history, the odds, the overlay, chat and the recap work as
they do for the other games. **Seeing pulls on screen hasn't been tried on the real game yet.** It was built
from how the game's screens are described and tested on pictures we drew. So:
- **Read your wish history** now and then (in the game: **Wish → History**, then Read it from the game in
  Pity Sense). It puts the count right, and it adds pulls that weren't seen.
- A single wish whose animation wasn't seen is **asked about**, not counted by itself.
- Your Primogems and Fates aren't read. Type your pulls under **Fix the numbers**; pulls you make are taken off.
- **Both character wishes are one banner**, because the game counts them together. So are the Chronicled Wish
  and the Lightrace Wish.
- On the Weapon Event Wish and the Chronicled Wish, pick **Your chosen 5★** on Live, the same one as in the game
  (the Epitomized Path). After a 5★, Pity Sense asks: is it yours, a featured one but not yours, or a lost one?
  When the wish ends, the game clears your choice and its Fate Points. Pick again on the new banner. If Pity Sense
  reads a new banner's featured 5★ and your choice isn't it, it does the same: the chosen one is no longer certain,
  and Live asks you to pick again (a 5★ lost to the standard ones still makes the next one featured, as in the game).
  Not a new banner? Use Undo. Pity Sense only knows a new banner by its names: when the next banner features your
  chosen weapon again (a rerun), it can't tell, and keeps the old Fate Point. So whenever a new banner starts, set
  **Your chosen 5★** to *Not chosen*, then pick again (picking the same one again changes nothing).
- The Beginners' Wish has 20 pulls and no guaranteed 5★, so nothing on it is shown as certain.

If something isn't recognised, Settings → Advanced settings → Detection → **What Pity Sense sees** (*Check it*) shows which of the Wish screen's marks
Pity Sense finds, and **Save this for a report** keeps that picture for a problem report.

## Zenless Zone Zero
Zenless Zone Zero is new in Pity Sense too, and like Genshin Impact, **seeing pulls on screen hasn't been tried on
the real game yet** (it was built and tested on pictures we drew). Your history, the odds, the overlay, chat and the
recap work as they do for the other games.
- A 10-pull is counted from its results screen, after the **Signal Search** screen.
- A single pull is always **asked about**, not counted by itself: its card looks too much like other pages in the game.
- **Read your Signal Search history** now and then (in the game: **Signal Search → Details**, then Read it from the
  game in Pity Sense). It puts the count right, and it adds pulls that weren't seen.

## Fixing a number
*Pity tools → Fix the numbers* (compact layout: gear → *Pity tools, pull log, all settings and help*) lets you set the pity, the
50/50, add or remove pulls, and **Undo**
takes back the last change. Every change is kept in a log (the Pull log tab) so you can
always see where a number came from. You can export the whole history as a spreadsheet.

## Putting back an earlier day

Settings → Advanced settings → Backups and moving to a new PC → **See earlier days**. Pity Sense keeps a copy of your numbers for each of the
last 14 days it ran. Each copy shows your pity then and now. **Use this day** first shows exactly what would
change: the pulls, 5★s, 50/50 answers and pity, per banner. Nothing changes until you confirm. A copy of
what you have now is kept, and **Undo** takes it back. Pulls you made since that day are then
offered from the game's own history, if you've set that up. A copy made while another account
profile was in use is only for that profile.

## Moving to a new PC

1. On the old PC: Settings → Advanced settings → Backups and moving to a new PC → **Save a moving file**. It holds your numbers, pull history,
   profiles and settings. It never holds your Twitch login, your OBS password, your game UID or the
   link to the game's history. You can lock it with a password. Keep that password safe: nobody can open the
   file without it, and we can't recover it. A locked file needs this version of Pity Sense or a newer one.
2. Copy the file to the new PC, and there choose Settings → Advanced settings → Backups and moving to a new PC → **Open a moving file**. You see
   what's in it before anything changes.
3. **Replace with this**. What was on that PC is kept first: **Undo**, or *Put everything back* in
   Earlier days, brings it back.
4. Connect Twitch and your streaming app again, and check the game's history once.

**A moving file every week.** Settings → Advanced settings → Backups and moving to a new PC → *A moving file every week* saves one by itself in a folder you pick
(another drive, a stick, a synced folder). It's off until you pick one. It waits while you're live or in a pull
session, keeps the newest 4, and Settings says when the last one was saved or what went wrong.

## If a test version keeps crashing

If a test version crashes three times or more in its first three days on your PC, Pity Sense stops installing
test versions by itself and says so. You can go back to the last version that ran well (if it's recent enough),
wait for the next full release, or keep getting test versions. Your numbers stay.

## Check against the game's own history
*Pity tools → Fix the numbers → Check with the game's own history…* First open the pull history
in the game (Star Rail: **Warp → Records**; Wuthering Waves: **Convene → History**; Genshin
Impact: **Wish → History**; Zenless Zone Zero: **Signal Search → Details**), any
banner. Pity Sense then shows, per banner, the game's pity and 50/50 next to its own and
offers **Use the game's numbers** if they differ (Undo takes it back).

How it works: when you open the history, the game saves the address of that page (with
a key that opens your history for about a day) in its own log and cache files. When you
click *Check*, Pity Sense reads those files to find the address and sends it to the
game's own official history server — HoYoverse's for Star Rail, Kuro Games' for Wuthering
Waves — to get the same records you see in the game (the last 6 months), the way the
well-known trackers do, without a script to paste. The address goes to that server and
nowhere else, and isn't saved or written to a log. Pity Sense never reads the game's
memory, never touches the game while it runs and never changes a game file. "31+" means
no 5★ in those 6 months, so at least that many. For Wuthering Waves it only reads the
in-game browser's own log; if the address isn't there, it tells you rather than digging
further.

Once a check has worked, Pity Sense also uses the game's history **by itself**
(*Settings → Advanced settings → Detection → Read the game's history by itself*, on). It offers what it finds, with one
exception: a pull Pity Sense counted that the game's records show never happened (see *After your stream*):
- **While you were away.** When it starts, it reads the history and offers to add the pulls
  Pity Sense never counted (made while it was closed, or on your phone): *"20 pulls made while
  Pity Sense wasn't counting — Add them?"* Each 5★ among them gets its pity and its 50/50 from
  its name. Nothing is ever counted twice: only pulls newer than the newest one Pity Sense
  counted itself (lined up with the history by what they were *and* when) — or newer than the
  history it already used — are offered; when it can't be sure, it offers nothing.
  The history's link lasts about a day, so if it has run out (or you never set this up) and
  Pity Sense was closed for a couple of hours, it asks gently instead, once you open the
  game's pull screen: *"Pulled while Pity Sense was closed?"*
- **After your stream.** About 30 minutes after your stream ends, or after a pull session if Pity
  Sense can't see your streaming app (the history takes a
  while to show new pulls), it checks quietly. If anything differs you'll see *"The game's
  history differs from Pity Sense"* with *Use the game's numbers* or *Leave it*.
  The one thing it fixes by itself: a pull it counted that the game's records show never
  happened (for example a flash it took for a pull). It only does this when it's certain: the
  records already show the pulls you made after that one, including your last, and nothing else
  differs. The dock then says *"Matched to Honkai: Star Rail's own records after your pulls:
  Character Warp, pity 62 → 61. Undo puts it back."* and **Undo** puts it back. If your last
  pull isn't in the records yet, the history may just be late, so it only offers.
- **"Also count the pulls from just before?"** Starting a pull session right after pulls
  were seen with none running asks whether to count those too. And while a pull waits for
  that answer, Live offers to start a session so the next ones count.

## Pull history files (UIGF, SRGF)
*Pity tools → Fix the numbers*: **Import a pull history file…** reads a file from another
tracker; **Save the pull history as a file** writes one.
- **Star Rail:** [UIGF v4](https://uigf.org/en/standards/uigf.html) (v4.0–v4.2, the Star Rail
  part) and the older [SRGF v1.0](https://uigf.org/en/standards/srgf.html). Saving writes UIGF
  v4 (it needs your UID, shown top left of the game's menu: Pity Sense never reads it from the
  game; a file you imported brings it along). SRGF can't hold the collaboration warps.
- **Genshin Impact:** UIGF v4 (the Genshin part) and the older UIGF v2 and v3, which most
  Genshin trackers wrote. Saving writes UIGF v4 (with your UID, as for Star Rail). Files without
  a time zone get the one UIGF gives for the UID (6… America, 7… Europe, else Asia).
- **Zenless Zone Zero:** UIGF v4 (the Zenless Zone Zero part). Saving writes UIGF v4 (with your
  UID). The standard has no number yet for the two rerun channels (Exclusive Rescreening and
  W-Engine Reverberation), and writing those pulls as the Exclusive or W-Engine Channel would add
  them to the wrong count in other apps. So they stay out of the file, and saving says how many.
  Pity Sense keeps them, and still reads files from other trackers that have them.
- **Wuthering Waves:** there is no shared format yet (UIGF doesn't cover it, and the
  WuWa trackers don't document one), so Pity Sense writes its own file, using the same fields
  as the game's record service (`cardPoolType`, `qualityLevel`, `name`, `time`,
  `resourceId`), and reads it back — as well as a saved answer of that service.
- Importing **never counts anything twice**: Star Rail, Genshin and Zenless Zone Zero pulls by their own id, WuWa pulls by
  banner, time and item. It then shows the file next to Pity Sense's numbers, like the
  history check, and changes them only if you choose *Use the game's numbers*.
- A saved file holds every record of the game's history Pity Sense has seen or imported.
  Pulls it counted that the game's history doesn't show yet aren't in it (it says how many).

## When Windows won't share the game window (Star Rail through OBS)
Some games run with higher rights than Windows' capture gets — Honkai: Star Rail often does —
and then Live says *"Honkai: Star Rail" can't be captured right now*. If OBS Studio is open
and shows your game (with its WebSocket server on — setup's *Add it for me* sees to that),
Pity Sense reads the game from OBS's capture instead, by itself: one
named for the game, else whichever capture shows the game's pull screen (a Game Capture
on *any fullscreen application*, a Display Capture…). It remembers the one it found, and
tries the game window again every few minutes.

**Game capture** (*Settings → Advanced settings → Detection*, or **Pick the capture** on that note) shows what
it's doing and lets you choose:
- **Automatic (recommended)** — finds it by itself, as above.
- Each of your OBS **Game, Window and Display Captures**, with what kind it is and, when Pity
  Sense saw it, **Shows the Warp screen** (or your game's: Convene, Wish, Signal Search). One set up for your other game says
  **Set up for the other game**; one with nothing in it says **No picture right now**.

The one in use is marked **In use**, with why: *picked by you*, *remembered from before*,
*named for the game* or *found the Warp screen*. Pick one if Pity Sense chose the wrong
capture, or ahead of time; *Automatic* hands the choice back. Running Pity Sense as
administrator (like the game) also works, without OBS: see the next section.

## Star Rail without OBS
<!-- [play-b] app/lib/elevate.js; js/elevate-panel.js; docs/SECURITY.md "Running with administrator permission" -->
Honkai: Star Rail usually runs as administrator (Genshin Impact and Zenless Zone Zero often do too), and
Windows doesn't let a normal program see a window like that. With OBS open and showing the game, Pity Sense
reads it from there (above). If you **just play**, with no OBS, Live shows a note: *Windows doesn't let Pity
Sense see Honkai: Star Rail, because the game runs as administrator*, with the button **Restart Pity Sense
with permission to see Honkai: Star Rail**.

- Click it, then **Continue**. **Windows itself asks** (its blue *User Account Control* box: *Do you want to
  allow this app to make changes?*). Pity Sense never answers or skips that box for you.
- **Yes**: Pity Sense closes and opens again with permission, in the same place, with all your numbers. The
  note goes once it sees the game.
- **No**: nothing changes, and the panel says so. Pity Sense keeps running as before; you can try again any time.
- The same button is in *Settings → While you play → Permission to see games that run as administrator*.

Windows asks **every time** Pity Sense restarts this way; it doesn't set itself up to start with permission
by itself. (An option to start with permission at sign-in is held back until Pity Sense can do it safely.)

While Pity Sense runs **with permission**, a few things are different, to keep your PC safe
(Settings says "On now"):
- **Links** (help pages, email) aren't opened by Pity Sense: they're copied, and you paste them into your browser.
- **The mod page** stays off.
- **Updates** wait: Pity Sense says when one is out, and it installs the next time you open Pity Sense normally
  (from the Start menu).
- Dragging a file from a normal window onto Pity Sense doesn't work (Windows blocks it): use the buttons instead.

Only do this on your own PC, and only if you don't use OBS: with OBS open, nothing here is needed. If Windows
asks for an administrator's password because your account isn't one, the copy that starts would belong to
that other account: Pity Sense notices, says so and closes it, and yours keeps running.

## Mini window
<!-- [play-b] app/lib/miniwin.js, mini.html -->
A small window with your **pity**, the **50/50** (or *Guaranteed*) and your **last 5★**, always on top of
your game, in the same looks as the stream card (*Classic*, *Big & simple*, *Hype*). Off by default: turn
on **Mini pity window** in *Settings → While you play*, or in the tray menu.

- **Move it**: drag it anywhere. It remembers where it was, and if that screen isn't there any more (a monitor
  unplugged), it comes back onto one that is.
- **Lock it in place**: clicks then go through it to your game. Unlock it to move it again.
- **Hide it for now**: *Settings → While you play*, the tray menu, or a shortcut you pick in *Settings →
  Shortcuts* (it has none until you do; it only hides and shows the window while it's on). It comes back the same way.
- It never takes the keyboard from your game, and it's an ordinary Pity Sense window: nothing is put into
  the game or read from it.
- It shows over games in **borderless** or **windowed** mode. In **exclusive full screen** the game can
  draw over it: if you don't see it, switch the game to borderless or windowed in its graphics settings.

## Twitch extras (optional, all off by default)
Settings → Twitch and chat → **Connect Twitch**. Pity Sense shows a short code:
1. Click **Open twitch.tv/activate** (it opens in your browser), or go to
   **twitch.tv/activate** yourself.
2. Sign in to Twitch if it asks, enter the code (**Copy** puts it on your clipboard; it may
   already be filled in), then approve Pity Sense.
3. Pity Sense notices by itself and shows **Connected as @yourname**. The code works for
   about 30 minutes; if it runs out, click Connect Twitch again for a new one. **Cancel**
   stops waiting.

Nothing to register on Twitch's developer site, and nothing to set up again if Pity Sense
moves to another port. Pity Sense keeps you signed in by itself. If you don't use it for
about a month, or you remove its access on Twitch, it calmly asks you to **Reconnect
Twitch** (same steps; your settings stay). If you connected an older version with your own
Client ID, that keeps working until Twitch ends that login; then Pity Sense asks you to
connect again the new way. **Disconnect** signs Pity Sense out.

Then you can switch on:
- **Chat commands**: `!pity`, `!odds` (the official rates), `!luck`, `!5050`, `!goal`,
  `!guess N` and `!guesses`, `!bless` (before a pull), `!lucky`, `!pitysense` (the list).
- **Chat announcements** of 5★ and session recaps.
- **Auto Predictions** ("5★ in the next 10?") — needs Affiliate or Partner.
- **Auto clips** of 5★ moments (only while live).

### Chat
Settings → **Twitch and chat** (no Affiliate needed for any of it; who chat speaks as, each command and the leaderboard's past months are in Advanced settings → Twitch and chat):
- **Chat as**: replies come from your own account, or sign in a **bot account** with the same
  short code (do it in a private window, signed in to Twitch as the bot). Make the bot a mod
  in your channel (`/mod botname`) so slow mode never holds its replies. If Twitch ends the
  bot's login, chat speaks as you until you sign it in again.
- **Guess the pity**: viewers type `!guess 74` — the pull the next 5★ lands on. One guess each
  per round; when the 5★ lands, the closest wins (a tie: the one who guessed first), shown on
  the card for a few seconds and said in chat. `!guesses` shows this month's race: it starts over on
  the 1st, by your PC's clock, and a win counts for the month its 5★ landed in. `!guesses last` is the
  month before, `!guesses all` of all time; the past months are in Settings → Advanced settings → Twitch and chat. A round opens
  with each pull session (you can switch that off) or with **Open a round**; mods can type
  `!guess open`, `!guess close` or `!guess reset`. A 10-pull whose order wasn't seen has no
  exact pity, so that round has no winner.
- **!bless**: viewers type it before a pull. A blessing is for the next pull (one or ten) that starts
  after it, one per viewer; typed while a pull is already playing, it's for the one after. If a 5★ lands,
  everyone who blessed that pull gets a Lucky Charm (`!lucky`, the recap, and the 5★ line in chat, with
  five names at most). It makes no chat lines of its own. Taking the pull back takes the Lucky Charms back.
- **Goal**: what you're pulling for, e.g. "Pearl E1 + light cone" (2 featured characters and
  1 featured light cone or weapon; a lost 50/50 doesn't count) or a number of pulls to save.
  The card shows the progress, `!goal` says it in chat, and reaching it gets its own moment.
- **The luck score** (optional, on the card): how soon this session's 5★ came, against the
  typical pity (an estimate: docs/ODDS.md).
- **Commands**: each one on or off, renamed (if Nightbot or Fossabot already answers `!pity`),
  how often it answers, and "Only live". Each shows the reply it would give right now.
  Whatever you set, viewers get at most 10 replies in 30 seconds, so chat can't be flooded.
- **For your mods**: what they can do from chat (`!won` / `!lost` / `!other`, `!setpity 42`,
  `!setpulls 160`, `!undopull`, `!session`), ready to paste in Discord. Every change a mod
  makes shows on Live and in the pull log with their name ("@Mia set pity to 42"), and
  **Undo** takes back exactly that change: pulls made since stay counted. When a 5★'s 50/50
  can't be told from its name, chat asks: "Mods: !won / !lost" (a reply to that line works too).
  Where you choose the 5★ you're after (Genshin Impact's Weapon Event Wish), the question says what each
  answer means: `!won` = the one you chose, `!other` = another featured one, `!lost` = a standard one.
  A wrong `!won` is put right by `!other`.
  One 5★ is asked about at a time, so two mods answering together never settle the next one.

**Guess the pity with Channel Points** (Twitch Affiliates and Partners): *Settings → Advanced settings → Twitch and chat → Also guess with Channel Points*. Twitch asks you for one more permission when you switch it on. Pity Sense then makes a reward called "Guess the pity" that's open while a round is. Viewers redeem it and type a number; `!guess` stays free, and one person has one guess a round either way. Points go back when a guess is too late, isn't a number in range or is a second one, and when a round is called off. They're taken 10 minutes after a round is decided. Switching this off, disconnecting Twitch and quitting Pity Sense close the reward first, take what's decided and give everything else back. If Pity Sense crashes, the PC goes off or Twitch doesn't answer, the reward stays open on Twitch until the next start: points spent meanwhile go back then, and you can pause the reward on Twitch yourself at any time.

### The mod page

Settings → Advanced settings → Mod page shows your live pity on a phone in your home, with an Undo for the last pull and the 50/50 answer. It's for someone at home with you, or your own phone. Mods somewhere else use the chat commands.

1. Click **Turn on…** and read the question. Use it only on your own network at home.
2. Type the mod's name, choose what they can do and for how long, and click **Make their link**.
3. Scan the QR code with their phone. The phone must be on the same Wi-Fi as your PC. If Windows asks about its firewall, allow private networks only.

Each link works in one browser. Everything a mod does shows their name on Live and in the pull log, with Undo. **End access** closes their page at once. The page turns off when you close Pity Sense, unless you choose "Turn on again when Pity Sense starts". While your card is hidden or frozen on stream, the page shows no numbers either.

If Windows treats your home network as public, the page stays off: in Windows Settings → Network & internet → your connection, choose Private network first.

## Languages
**Your viewers' language** — the **Overlay** screen → **Viewers' language**: the overlay, the
session recap and the chat replies in English, Español, Português (Brasil), Français,
Deutsch, 日本語, 한국어 or 简体中文.

**Your own language** — Settings → Advanced settings → App → **Panel language** (compact layout: gear →
**Panel language**): everything in this panel,
including the tracker's messages, the pull log and error advice, in the same 8 languages.
*Automatic* (the default) follows your Windows language. Two things stay in English for now:
the "What's new" notes and the occasional notice sent from the developer.

**The game in another language** works too, with nothing to install. Pulls are counted in any
game language, and the banner's title and 5★ names are read in the game's own: Japanese,
Korean, Simplified and Traditional Chinese, German, Spanish, French, Portuguese and Thai in
Honkai: Star Rail and Wuthering Waves, and Indonesian, Russian and Vietnamese in Honkai: Star Rail. Pity Sense finds the
language on the banner screen; Settings → Advanced settings → Detection → **Game text language** shows it and lets
you pick another. Names show on stream in English. What can't be read for sure is asked:
- **A featured 5★'s name:** pick it from the list (as your game writes it). It's remembered for that banner.
- **Which banner a pull was on:** the pull waits until you say. It's asked once per banner title: one answer counts
  every pull waiting on it and is remembered. Expect it on Wuthering Waves' standard, collab and Reverb
  convenes, and on every convene in Portuguese and Thai. Wrong button? **Undo**, and it asks again.

Genshin Impact and Zenless Zone Zero are read in English only so far. In another language their pulls are still counted, and Pity Sense asks what it can't read.

## Integrations (Streamer.bot, Stream Deck, custom alerts)
**Streamer.bot**, ready-made: Settings → Advanced settings → **Streamer.bot & other tools** → **Copy the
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
changed. Settings → Advanced settings → Help and testing → *Get test versions first* gives you new versions a few
days early.

New characters, weapons and banners usually arrive without an update at all: Pity Sense
fetches a small signed "game pack" about once an hour.

## Privacy — what stays on your PC, what doesn't
No account, no ads, no analytics. The full [privacy policy](https://github.com/MaleficZenkai/pity-sense-releases/blob/main/PRIVACY.md),
[terms of use](https://github.com/MaleficZenkai/pity-sense-releases/blob/main/TERMS.md) and
[third-party licences](https://github.com/MaleficZenkai/pity-sense-releases/blob/main/THIRD-PARTY-NOTICES.txt)
also come with the app (in `resources\web\legal` inside its install folder).
- **Your numbers, pull history, pull pictures and settings** are files in
  `%APPDATA%\Pity Sense`, with daily backups. Nothing about your pulls is sent anywhere.
- **Pull recordings** (Settings → Advanced settings → Detection → *Save a video of each pull*) are off by
  default and stay on your PC.
- **Sent over the internet:** the update check (GitHub, at start and every 6 hours), the
  game-pack fetch (GitHub, hourly), Twitch calls if you connected Twitch, and — only when
  you click *Check* — the game's history address to the game's own official server (once a
  check has worked, also by itself at start, around pull sessions and after a stream; *Read the game's
  history by itself* in Settings → Advanced settings → Detection turns that off).
- **Report a problem** and **Send feedback** only make a file on your PC. You see every
  part of it before it's saved (passwords, logins, the game's history link, your Windows
  user name and folders are taken out). *Include the last 3 minutes* is on by default: what
  Pity Sense read from the game, as numbers only — no pictures — so the problem can be
  replayed exactly; untick it if you like. Screenshots are off unless you tick them. The
  file reaches us only if you send it to Pity Sense support yourself, privately, by email to
  pitysensesupport@gmail.com (never post it in a public channel); nothing is ever sent by
  itself, also not after a crash.
- Your OBS password, your Streamlabs API token (only if you entered one) and your Twitch
  login are stored encrypted with Windows' per-user encryption.

## Is this safe to use with the games?
Pity Sense only *looks at* the game window, through Windows' screen capture — the same
thing OBS does to show your game on stream. It never reads the game's memory, never
injects anything into it, never sends it input, never changes a game file or setting, and
doesn't attach to it in any way. The only game files it reads are the game's own log and
cache files that hold its history link — and only once you have clicked *Check* (see above).
Nobody can promise what a game's rules will say tomorrow, so use your own judgement; if you
want certainty, ask the game's support whether capturing the game window is allowed (it's
what every streamer does).

## When something goes wrong
The status line at the top says what happened and what to do. If it keeps happening, or a
pull was counted wrong: **Report a problem** (Settings → Get help, the pull log's *Something's
wrong with this pull*, the tray menu, or the button on an error note). Say in a few words
what happened; Pity Sense adds the last 3 minutes of what it read (numbers only) so we can
replay exactly what went wrong, shows you everything in the file and saves it on your PC.
*Save and write the email* then opens your email app with a message to
pitysensesupport@gmail.com: attach the file and send it. Send it only privately like that —
never in a public channel or chat: it has your settings and your pull log. Settings → Advanced
settings → Help and testing → **Save diagnostics** makes a file with Pity Sense's version,
settings and recent logs (passwords and logins left out) if someone asks for one. Questions
are welcome on the Pity Sense Discord (Get help → *Ask other streamers*):
https://discord.gg/EgxNcPzcWs

Common ones:
- **"Windows didn't let Pity Sense capture the game"** — restart Pity Sense.
- **"The game can't be captured right now"** — open OBS Studio with a capture of the game
  and Pity Sense reads it from there (see *When Windows won't share the game window*; *Pick
  the capture* on the note), or, if the game runs as administrator, run Pity Sense as
  administrator too (or restart the game).
- **"Can't reach OBS"** — start OBS and check *Tools → WebSocket Server Settings → Enable
  WebSocket server*.
- **"OBS didn't accept the password"** — copy it again from *Show Connect Info*.
- **Pity Sense counted something that wasn't a pull** — click *Undo*, then **Report a
  problem** on that pull in the pull log: its readings are what make the next version better.
- **The overlay is blank or doesn't move** — see *The overlay is blank after starting your
  streaming app?* above; the side menu's *Stream* line says whether Pity Sense sees it.

## Uninstalling
**Before you uninstall**, with Pity Sense open (a minute; skip what you never turned on):
- **Guess the pity with Channel Points**: switch it off (*Settings → Advanced settings → Twitch and
  chat → Also guess with Channel Points*). That turns the "Guess the pity" reward off on Twitch, so
  viewers can't redeem it any more, and gives back the points of anyone still waiting. Once Pity
  Sense is gone it can't do this for you.
- **Twitch**: *Disconnect* (*Settings → Twitch and chat*) signs Pity Sense out on this PC.

**Then uninstall** it like any program: *Windows Settings → Apps → Installed apps → Pity Sense →
Uninstall*. It asks once whether to **also delete your Pity Sense data**. *No* (the default) keeps
it, so a reinstall carries on exactly where you left off.

| | What uninstalling does |
|---|---|
| The program, its shortcuts | Removed |
| **Start with Windows** | Removed (Windows won't try to start it any more) |
| **Your data**: pity, pull history, settings, pull pictures and videos, logs, in `%APPDATA%\Pity Sense` | Kept, unless you answer *Yes*. To delete it later: press *Win + R*, type `%APPDATA%`, delete the **Pity Sense** folder |
| A weekly moving file, **5★ clips**, or pictures you saved yourself | Kept (they're where you saved them, and the clips in the folder you picked for them) |
| The **overlay in OBS** (the "Pity Sense" source, and "Pity Sense: My 5★s" if you added it) | Kept: OBS's scenes are OBS's. In OBS, right-click each source → *Remove*. Streamlabs, Meld and other apps: remove the browser source the same way |
| The **OBS dock** | Kept: in OBS, *Docks → Custom Browser Docks…*, delete the **Pity Sense** row |
| The **Channel Points reward** | Stays on Twitch, turned off if you switched it off first (above). To take it off your list, delete it on Twitch: *Creator Dashboard → Viewer Rewards → Channel Points → Manage Rewards & Challenges* |
| Pity Sense's **access to your Twitch account** | Kept by Twitch until you remove it: https://www.twitch.tv/settings/connections, find Pity Sense, *Disconnect* |
| Streamer.bot actions you imported | Kept: delete them in Streamer.bot |

Nothing is changed in your games, and nothing about them needs undoing: Pity Sense never changed a
game file or setting.

## Requirements
Windows 10 or 11 (64-bit), the game in a window or borderless window, and any streaming
app with a browser source (OBS 28 or newer for the one-click overlay setup). Any screen size
and shape, including ultrawide; any browser-source size.
