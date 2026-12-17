<!-- Draft — to be reviewed by a lawyer before Pity Sense is sold. -->
# Pity Sense — Privacy Policy

*Last updated: 16 December 2026*

This policy explains what information the Pity Sense desktop app for Windows ("Pity
Sense") uses, where it goes and what you can do about it. Pity Sense is made by **David
Gripman**, an individual developer in the United States ("we", "us"). For the purposes of
data-protection law (such as the EU/UK GDPR), David Gripman is the controller of any
personal information we receive. Contact: pitysensesupport@gmail.com, or the Pity
Sense Discord, https://discord.gg/EgxNcPzcWs

## The short version

- Pity Sense has **no accounts, no telemetry, no analytics and no ads**.
- **Everything it keeps is on your PC**, in `%APPDATA%\Pity Sense`. We don't receive it.
- It connects to the internet only to: **check for updates** and **download game packs**
  (GitHub); talk to **Twitch**, if you connect Twitch; and, **once you have clicked *Check***
  for a game, send that game's own history link to **the game publisher's official server**
  (when you click, and by itself at start, around pull sessions and after your stream, unless
  you switch that off).
  During a **video test** you start yourself (a testing tool), it also plays one public **YouTube**
  video.
- **Report a problem** and **Send feedback** only make a file on your PC. You see everything
  in it before it's saved, and it reaches us only if you email it to us yourself, privately.
  Nothing is ever sent automatically, also not after a crash.
- We get information about you only if you **send it to us yourself** (a report or feedback
  file, a diagnostics file, a message on Discord).
- **We don't sell or share your personal information**, and we never will.

## 1. What Pity Sense keeps on your PC

All of this stays in your Windows user's data folder, `%APPDATA%\Pity Sense` (Tray menu →
*Open data folder*). We can't see it.

| What | Why | How long |
|---|---|---|
| **Your numbers**: pity, 50/50 and guarantees, the featured 5★ you said you chose and when, session stats, pulls available, the pull log (the last 40 pulls), settings (with the language your game's text is in, and small pictures of the banner titles you were asked about, with the banner you said each is), learned digit shapes (`store\`) | The tracker's job | Until you delete them; 14 daily backups (`store\backups\`) |
| **Pull history** (`history\`): a record of every change to your numbers | So every number can be explained, undone and exported | Until you delete it |
| **Game history records** you read with *Check* or import from a UIGF/SRGF file (each pull's item, banner and time), and the **UID** only if the imported file has one or you type it in for an export | So imports and checks never count a pull twice, and so you can export your history | Until you delete them |
| **Account profiles** (for example *Main* and *Alt*, per game): each profile's own numbers and game history records, and the profile name you type. Each profile is tied to its game account by a **scrambled tag** (a salted hash) of the account's player ID from the game's history; the ID itself is never kept for this, and the salt is a random number made on your PC (`accountSalt` in `app-settings.json`), so the tag means nothing anywhere else | So each account's pulls stay in its own profile and another account's history is never mixed in | Until you delete the profile, or untie it (the tag and that account's history records go) |
| **Learned server clocks** (Wuthering Waves): for each game server, its time zone and when it was last confirmed, worked out from your own pulls | So pulls from the game's history line up with the pulls you watched | With your numbers |
| **Your streaming scene's layout**, if you use the overlay's camera and game placement: the canvas size, where your camera and the game sit as fractions of it, and the camera source's name (for example "Webcam"), read from OBS Studio or Streamlabs Desktop (never changed there) | So the overlay card stays clear of your camera and the vertical layout fits your scene | With your settings |
| **Keyboard shortcuts**: whether they are on and which keys you chose for each action (`hotkeys` in `app-settings.json`), and the *hide* and *freeze* state, if you left either on | So the shortcuts and the stream controls work, and still hold after a restart | Until you change or delete them |
| **Which of your newest pulls are already counted**, per banner (their order, rarity and time) | So pulls from the game's history go in at the right place and never twice | With your numbers |
| **Restore points** (`store\restore-points\`): a full copy of your numbers and settings, made before you put back an earlier day or move in another PC's numbers | So *Undo* can bring everything back | The last 5 restores and 3 moves |
| **Scenes you chose for the overlay**: the names of your OBS Studio or Streamlabs Desktop scenes you ticked or unticked (`overlayScenes` in `app-settings.json`) | So the overlay and its warnings follow your choice | Until you change or delete them |
| **Small pictures of your 5★ (and 4★) items**, cut from your own game capture at the reveal (from this version on, from a picture whose UID parts are already blacked out) | Shown in the panel, the 5★ moment and the recap | With your numbers |
| **Pull pictures** (`captures\`): a few 960×540 screenshots of the game window per pull, with your UID blacked out (none is saved when Pity Sense can't tell where the game is in your capture; pictures saved by earlier versions are blacked out once, or deleted if that can't be done) | Shown in the pull log, so you can check a pull | 30 days, at most 300 MB |
| **Banner pictures** (`banners-to-learn\`), only when you click *Save this banner for Pity Sense to learn* (shown when Pity Sense couldn't read a banner's featured name): one 1280×720 picture of the banner screen open in your game, with the bottom edge of the game's picture, where the games print your UID, blacked out before it is saved (it isn't saved when Pity Sense can't tell where the game is in your capture) | So you can send it to us with a report, if you want to, to help Pity Sense learn that banner. It is never sent by itself | The newest 40 |
| **Video tests** (`video-tests\`), only if you start one yourself, from the command line (`--video-test`) or with a request file in `video-tests\requests\` (a tool for testing detection on a public pull video): what the test saw (pulls, stars, names read, 50/50s, times in the video), the video's id, title, length and picture size, and the request files and their outcome. No picture of the video is kept. Nothing from a test is counted, shown on stream or sent anywhere | To test detection on other players' public videos | Until you delete them |
| **Pull videos** (`clips\`), only if you switch on *Save a video of each pull* (off by default), every frame with your UID blacked out (videos saved by earlier versions are deleted once) | To check and improve detection | Newest 60, at most 2 GB, 30 days |
| **5★ clips**, only if you switch on *Make a short of every 5★* (off by default): vertical videos in the folder you pick, made from your streaming app's own replay files. **Not made in this version:** the switch is off, because Pity Sense can't yet be sure where the game is in your stream, so it couldn't black out your UID on every frame. Clips made by earlier versions stay in your folder. They hold whatever was on your stream: the game and its sound, your voice, your camera, chat, alerts and music. The list of the latest ones (`five-clips.json`: the 5★, the replay's and the clip's place) and your choices (the folders, length, framing, and the OBS settings as they were before you let Pity Sense change them: `fiveClips` in `app-settings.json`) | So you have a clip of each 5★ to post yourself, if you want to | The videos are yours: Pity Sense never deletes or uploads them. The list: the latest 20 |
| **Logs** (`logs\`): what the app and the detector did, with passwords, tokens and history links cut out | To find problems | Daily logs 14 days; `app.log` rolled over at 2 MB |
| **Crash dumps** (`Crashpad\`), if the app crashes | To find the cause, if you send one | 10 newest. Never uploaded |
| **Whether Pity Sense closed normally** (`run.json`), and if it didn't, the time, the version and that run's last log lines (`last-crash.json`) | So the next start can ask whether you want to report it | Until the next start, or until you answer |
| **Problem reports and feedback you made** (`reports\`): the files described in section 4 | So you can attach them to an email to us | 20 newest |
| **The OBS WebSocket password, the Streamlabs Desktop API token (only if you enter one — usually none is needed) and the Twitch login (an access token and a refresh token)**, encrypted with Windows' per-user encryption (DPAPI) | To reconnect without asking again; the refresh token lets Pity Sense renew the login before it runs out | Until you disconnect (*Forget password*, *Forget token*), or until Twitch ends the login (a refresh token stops working after about 30 days unused, or when you remove access on Twitch). If they can't be encrypted, they aren't saved at all |
| **Your Twitch account name and ID** (not the token) | To show who is connected and use the Twitch features | Until you disconnect |
| **Guess the pity, your goal and your mods' changes**, if you turn chat commands on: the Twitch names of viewers who guess and win, their guesses and wins (the leaderboard and the last 60 wins), your goal, and the names of mods who changed a number with what they changed (the last 50) | The chat game, the leaderboard, and *Undo* for mods' changes | Until you reset or delete them; also in the daily backups |
| **The monthly race** of Guess the pity: each month's winners (Twitch name, wins, exact guesses and the time of the newest win) | This month's leaderboard and the winners of past months | This month and last month: everyone who won. Older months: the 10 best, for 2 years. *Reset* on the leaderboard deletes all of it |
| **Channel Points guesses**, only if you switch on *Also guess with Channel Points*: the reward's ID, and the ID of each redemption until its points were taken or refunded; if the reward couldn't be closed when you disconnected Twitch, its ID and that account's ID | So nobody's points are taken twice or lost | About an hour after Twitch has settled it; the last two until the reward is closed |
| **A bot account's Twitch login**, only if you connect one so chat replies come from it: its name and ID, and its tokens, encrypted like your own login | To speak in your chat as that account | Until you disconnect it or Twitch |
| **Names of Twitch viewers who used `!bless`** (the Lucky Charm), if you turn chat commands on: who blessed the next pull and the last 3 blessed pulls, and how many 5★s each viewer has blessed (at most 1,000 viewers) | The chat feature and the recap, and so a pull you remove takes its credits with it | With your numbers; each `!bless` is also in the pull history |
| **The mod page**, only if you turn it on: for each mod you make a link for (at most 12), the name you type, what they may do, when their access ends, when they last opened it, a scrambled copy (a hash) of their link and the public key of the browser that opened it; the last 100 things that happened (a name, what, and when), in `mod-links.json`. Also this PC's address on your home network and whether the page comes back after a restart (`modPage` in `app-settings.json`), and the page's own secret key, encrypted with DPAPI | So only the browsers you let in can open it, and you can see who did what | A mod: until their access ends (12 hours, 7 days or 30 days) or you end it. The list of what happened: until newer ones push it out or you delete the file. The key: until you end everyone's access (a new one replaces it) or delete the settings. If the key can't be encrypted, links work only until Pity Sense closes, and none of this is saved except the address |
| **The weekly moving file**, only if you turn it on: the folder you picked, when the last file was saved and its name, and its password, if you set one, encrypted with DPAPI (`weekly` in `app-settings.json`) | To save the file each week | Until you delete the settings; the password until you take it off. If it can't be encrypted, a password can't be set |
| **How Pity Sense ran** (`crash-guard.json`): for the last 8 versions, when each run started (at most 60 runs), how long it lasted, whether it crashed, and the place in our own code if a crash named one | So a test version that keeps crashing on this PC is paused: no test version installs itself until you say so, or a fix or a full release is out | Until newer versions and runs replace it, or you delete it. It never leaves your PC, except as the crash note below |
| **Your tester ID**: 8 random letters and digits made on this PC the first time a report or *Get help* needs it (`testerId` in `app-settings.json`). It isn't made from anything about you or your PC | So the reports you send can be told apart and we can reply about them; *Get help* shows it | Until you delete the settings (a new one is made then) |
| **Whether Pity Sense asked how your first stream went**, and whether you answered or said no thanks (`survey` in `app-settings.json`) | So it asks only once | Until you delete the settings |
| **Your crash note code's secret key**, only if you turn on *Add a crash note to my problem reports*, encrypted with DPAPI | To sign the crash note (section 4) | Deleted when you turn it off |
| **The overlay file** (`overlay\Pity Sense overlay.html`), which your streaming app shows | So the overlay keeps working even if Pity Sense starts after your streaming app | Rewritten when it changes |
| **OBS docks you paired** (*Add as OBS dock*): a scrambled copy (a hash) of each dock's key, at most 4 | So Pity Sense inside OBS stays signed in | 180 days, or until you choose *Remove the OBS docks* |
| The Wuthering Waves folder, if you choose it for the history check; window size and place; update channel; the app's local address | App settings (`app-settings.json`) | Until you delete them |
| Downloaded game packs (`packs.json`), a key that lets a newer start of Pity Sense close the old one (`handover.key`), which copy of Pity Sense is running (`pitysense.lock`, `start.ack`), and the updater's own files (including a random installation number, `.updaterId`, used for staged roll-outs) | Running and updating the app | Replaced as they change |

**Moving to a new PC.** If you click to save a moving file, Pity Sense puts your numbers, pull
history, settings, 5★ pictures, the goal, the Guess the pity leaderboard with its monthly race,
and who used `!bless` (viewers' Twitch names) into one file, where you choose. It never contains
logins, passwords, tokens, history links, your UID, or who may open the mod page. You can lock it
with a password: the file is then encrypted (AES-256) and can't be opened without it. That
password isn't saved anywhere, so we can't get it back for you. Without a password the file isn't
encrypted. It goes nowhere unless you copy it yourself.

**A moving file every week** is off until you turn it on and pick a folder. Pity Sense then saves
the same file there about once a week and keeps the newest 4 of this PC; older ones of its own are
deleted. If that folder is synced (OneDrive, Dropbox, Google Drive) or on another computer, that
service or computer gets the file too, under its own policy. Set a password if you don't want them
to be able to read it. Files saved before you set one stay as they are.

Pity Sense captures **only the game window you pick** (video only, never your microphone or
camera), or the OBS capture or capture card that shows the game — and, only during a video test you start yourself, the one window you name for it (a browser or video player, never a game's or launcher's window) or the hidden YouTube player Pity Sense opens for that test (below). To find the game, it looks at the titles of the windows open on your PC and, when OBS
is connected, the program names OBS lists for them; to find your streaming app, it looks at
which programs are running and which streaming apps are installed. None of these lists is
saved or sent anywhere. Pictures of the game can show what the game shows — for
example your in-game name or UID — and they stay on your PC like everything else here.

The Overlay page's preview of your scene is one small picture of your game capture that OBS Studio
hands to the panel when the page opens or when you ask (never while you stream or record). It is
only drawn on the panel's screen: it isn't saved, sent anywhere or written to the logs. The
5★ Windows notification and the keyboard shortcuts use only Pity Sense's own numbers; the
notification asks Windows whether notifications are allowed right now and shows nothing more
than "5★ at 75 — won the 50/50?" with its buttons, and nothing about it is stored. The shortcuts
react only to their own keys while they are on, and never record what you type.

<!-- [play-b] app/lib/elevate.js, app/lib/miniwin.js; docs/SECURITY.md "Running with administrator permission" -->
**Permission to see games that run as administrator** (only if you ask for it). If Windows won't let Pity
Sense see your game because the game runs as administrator, Pity Sense can restart itself with the same
permission. Windows asks you first, every time, with its own prompt; Pity Sense never answers it for you.
While it runs that way (or if Windows doesn't say whether it does) it doesn't open links (it copies them for
you), keeps the mod page off and doesn't install updates. It never sets itself up to start with that
permission later: each time, it's your choice and Windows' prompt. The **mini pity
window**, if you turn it on, is an ordinary Pity Sense window over your game showing your own numbers; it
remembers where you put it in Pity Sense's settings, and it never reads or changes the game.

## 2. What leaves your PC, and when

### Update checks — GitHub
At start and then every 6 hours (every hour if you get test versions), Pity Sense asks the public release page on GitHub
(`github.com/MaleficZenkai/pity-sense-releases`) whether there is a newer version, and
downloads it if there is. GitHub (owned by Microsoft) receives what any download sends: your
**IP address**, the request itself (which shows the installed version and update channel)
and standard technical details. The updater component (electron-updater) may also send the
random installation number described above; it isn't linked to you or your accounts.
GitHub's privacy statement applies.

### Game packs — GitHub
About once an hour, Pity Sense downloads a small signed file of game data (new
characters, banners and screen labels) from `raw.githubusercontent.com`. GitHub receives
your IP address and standard technical details; nothing else is sent. Pity Sense compares
your PC's clock with the time in GitHub's answers, to tell you if it's wrong; that sends
nothing more.

### Twitch — only if you connect it
If you click *Connect Twitch*, Pity Sense asks Twitch (`id.twitch.tv`) for a short code,
and you approve it on Twitch's own page (twitch.tv/activate) in your browser. Pity Sense then talks
to Twitch (`id.twitch.tv`, `api.twitch.tv`, `irc-ws.chat.twitch.tv`) using your login
tokens: to check the login (about once an hour) and renew it before it runs out, read your channel's chat and post messages (for the chat
commands and announcements you switch on), and to start and end Predictions and make clips
(if you switch those on). Chat messages are read only to spot commands; they aren't saved,
except the names, guesses and changes in section 1. If you connect a **bot account**, the same
is done with its login, only to check and renew it and to post messages in your chat. If you
switch on *Also guess with Channel Points*, Pity Sense asks you on Twitch for one more permission
(managing Channel Points rewards) and, while it is on, makes and looks after its own reward, reads who
redeemed it and the number they typed every few seconds, and tells Twitch to take or refund the points. If you
set a command to *Only live*, Pity Sense also asks Twitch whether you are live, every 2 minutes
(more often for a few minutes after your stream starts). Disconnecting stops all of it; you can also remove
Pity Sense's access at https://www.twitch.tv/settings/connections. Twitch's privacy notice
applies.

### The game's own history — once you have clicked *Check*
When you open the pull history inside the game, the game saves that page's address (the
"history link") in its own log or cache files. The link includes a key, made by the game,
that opens **your** pull history for about a day. When you click *Check*, and from then on by
itself for that game, to see whether pulls are missing, Pity Sense does the steps below. By itself
means: when Pity Sense starts (and when your passes show that pulls were made while it was closed),
when a pull session starts (by itself when your pull screen shows, even if you only glance at it
and pull nothing, or when you start one), when you put an earlier day back, and about 30 minutes after your
stream ends (or after a pull session, if it can't see your stream). Settings → Advanced settings →
Detection → *Read the game's history by itself* switches all of that off; then it happens only when
you click *Check*.
Pity Sense:

1. reads those files of the game to find the link, and nothing else of the game;
2. sends the link's details to **the publisher's official history server only**: the same
   request the game's history page makes, one at a time;
3. uses the records that come back (item, rarity, time) to work out your pity and 50/50,
   and shows them next to Pity Sense's own numbers. After a pull session or your stream, if the
   records show for certain that a pull Pity Sense counted never happened, it takes that pull out
   by itself and says so (Undo puts it back); anything less certain is only offered to you.

The files it reads and the server it asks, game by game:

- **Honkai: Star Rail**: `Player.log` and the in-game browser's cache. HoYoverse's
  `public-operation-hkrpg-sg.hoyoverse.com` or `public-operation-hkrpg.mihoyo.com`.
- **Genshin Impact**: `output_log.txt` (in `AppData\LocalLow\miHoYo\Genshin Impact`, or `原神` for
  the Chinese version), which says where the game is installed, and there the in-game browser's
  cache file (`data_2` in `webCaches`). HoYoverse's `public-operation-hk4e-sg.hoyoverse.com` or
  `public-operation-hk4e.mihoyo.com`.
- **Zenless Zone Zero**: `Player.log` (in `AppData\LocalLow\miHoYo\ZenlessZoneZero`, or `绝区零` for
  the Chinese version), and the in-game browser's cache file, found the same way. HoYoverse's
  `public-operation-nap-sg.hoyoverse.com` or `public-operation-nap.mihoyo.com`.
- **Wuthering Waves**: the in-game browser's `debug.log`, found through the folder you chose,
  Windows' list of programs that ran, or the usual install folders. Kuro Games'
  `gmserver-api.aki-game2.net` or `gmserver-api.aki-game2.com`.

The link is **never saved, never written to a log and never sent anywhere else**, and the
records that come back are kept only on your PC (section 1). Your numbers change only when you
say so. The publisher learns that your
history was requested, as it does when you open it in the game; the publisher's own
privacy policy applies (you can find it in the game's settings or on its website).

### OBS — on your PC
Pity Sense connects to OBS's WebSocket server on your PC (or at another address, if an earlier
version or the OBS edition saved one), with
the password OBS shows. If you click *Add it for me*, it reads that address and password
from OBS's own settings file on your PC. While Pity Sense runs, it also follows OBS this way
(with the login you saved, or the one in OBS's settings file): which scene is on and whether you
are streaming, to warn you when the overlay is missing. It changes your scenes only when you
click. Nothing goes over the internet.

### Streamlabs Desktop — on your PC
If you click *Add it for me* for Streamlabs Desktop, Pity Sense talks to Streamlabs on your
PC only (its local connection, or `127.0.0.1`), to add or reload its overlay. If Streamlabs
asks for its API token, you paste it once; it's kept encrypted as described in section 1. It
follows the scene and whether you are streaming, as with OBS. Nothing goes over the internet.

### Meld Studio — on your PC
If Meld Studio is running, Pity Sense talks to it on your PC only (`127.0.0.1`): to see whether
you are streaming and, when you click, to help place the overlay. Nothing goes over the internet.

### Other programs on your PC
Pity Sense runs a small server that only this PC can reach (`127.0.0.1`). Your streaming
app loads the overlay from it, and programs such as Streamer.bot can follow your pity and
pulls through a read-only feed. It carries numbers, your goal, and the Twitch name and guess of
whoever wins Guess the pity, never passwords or logins.

### The mod page — on your home network, only if you turn it on
*Settings → Advanced settings → Mod page* shows your live numbers on the phone or computer of a mod you made a link
for. It is off until you turn it on. While it's on, Pity Sense can also be reached by other devices
on the **same home network**, at one address that serves this page and nothing else. It turns away
devices outside your home network as far as it can tell from their address, and it doesn't open on
a network Windows calls public. A router that forwards the port, a VPN or a proxy can make a device
elsewhere look local; without a link you made, that device gets nothing but the page itself, and
everything after that is encrypted. It turns itself off
when Pity Sense closes, unless you choose that it comes back.

A mod sees what your overlay shows (game, banner, pity, the next 5★, the session, the 50/50 record,
pulls on hand, the last 5★) and their own name. If you allow it, they can take back the last pull
and answer a 50/50; you see their name, with *Undo*. The numbers and presses are encrypted between
the mod's browser and your PC. Nothing goes over the internet or to us. A device's network address
is used to answer it and to limit how often it may ask, and isn't saved. The mod's browser keeps
its own key and the language chosen until the mod clears that page's data.

### YouTube — only during a video test you start
A video test started with a link (a request file or `--url`) plays that one public YouTube video in a
hidden, muted Pity Sense window that is never shown: Pity Sense opens `www.youtube.com` for it (and
Google's cookie-consent page, if YouTube shows one; YouTube's own page may load other sites inside it, such as its
ads). YouTube, Google and those sites receive what any visit sends:
your IP address, the video asked for and what their page reports, and they may show ads before the
video. The window uses a fresh session kept only in memory, so it carries none of your own YouTube or
Google sign-ins or cookies, and everything from it is wiped when the test ends. Nothing is downloaded,
and nothing from the test goes to us. YouTube's terms and Google's privacy policy apply.

### Links you click
Links in the app (the user guide, Twitch, GitHub, OBS) open in your own web browser, under
that website's policies. While Pity Sense runs with administrator permission, it copies the link
instead, for you to paste into your browser.

## 3. What we never do

- No telemetry, analytics, tracking, fingerprinting or ads.
- No accounts and no sign-up.
- No sending your numbers, pictures, recordings, logs or crash dumps anywhere by
  themselves. Report a problem and Send feedback make a file; you decide whether it goes
  anywhere. (The old automatic problem reports are switched off and can't be sent in this
  version. If we ever add a way for Pity Sense to send a report for you, it will only send
  when you click, after showing you the file, and this policy will say so first.)
- No selling, renting or sharing of personal information, and no use of it for
  advertising.

## 4. What we receive — only what you send us

**Banner pictures.** A picture you saved with *Save this banner for Pity Sense to learn* reaches us only if you attach it
to an email or report yourself. It shows the banner screen of your game (the banner's art, names and your currency), with
the bottom edge blacked out where the games print your UID. Check it before you send it.

**Diagnostics file.** *Settings → Advanced settings → Help and testing → Save diagnostics* makes a file on your PC. It is
created only when you click, and it reaches us only if you send it. It contains: the
versions of Pity Sense and its parts; your Windows version, processor count, memory size
and language; the update state; the app's settings and the tracker's settings; the
tracker's health (capture, speed, detector); how much of the PC Pity Sense used; the sizes
of the files in the data folder; and the last few hundred lines of the logs. Before it is
written, passwords, tokens, cookies, history links and anything that looks like a secret
are removed, the Twitch account is reduced to "connected: yes/no", and your Windows user
name is taken out of folder paths. It contains no pictures, videos or crash dumps. Recent
log lines can mention recent pulls and numbers. You can open the file and read it before
you send it.

**Problem reports and feedback.** *Report a problem* (in *Get help*, under About in Settings;
also in the pull log's *Something's wrong with this pull*, the tracker's error notes, the tray
menu, and the question Pity Sense asks after it closed unexpectedly) and *Send feedback* (in
*Get help*) make one file on your PC, in the `reports` folder. Before it is saved, Pity Sense
shows you every part of it and the full text of each text part; when you save it, it shows
the file in its folder and opens your own email app with a new message to
pitysensesupport@gmail.com, so you can attach the file and send it. Pity Sense doesn't attach
or send anything itself: the file reaches us only if you send that email. Problem reports saved by earlier
versions keep only their text: their pictures and videos are taken out once. A problem report contains:

- what you typed (what happened, what you expected) and, if you give it, your Discord name;
- your *tester ID* (section 1), so we can tell your reports apart and reply about them;
- the version and build of Pity Sense, your Windows version, language and the panel's size;
- the pull you picked, if any (when it was, the banner, the cards and the pity before and
  after), and what the tracker was doing (game, banner, capture shape, speed, its health
  messages and its last few pull-log lines);
- the same things as a diagnostics file (see above: settings, the update state and the last
  few hundred lines of the logs);
- a short timeline of when the tracker worked, stopped, or the PC slept, and whether the PC's
  clock is right;
- after an unexpected close: when it happened, the version, and that run's last log lines;
- checks of your setup: the *PC check* (for example whether OBS is installed and its version,
  free disk space, graphics acceleration), the capture's health (its size, speed, freezes and
  restarts, no pictures), which streaming app, scene and source show the overlay and how it is
  placed, and, if you add it, your answers to the beta testers' *Verify on a real PC* list;
- **only if you turned on** *Add a crash note to my problem reports* (Settings → Advanced
  settings → Help and testing, test versions only, off by default), a *crash note*: for the last 4 versions that ran here, the day
  each first ran and, for its first 72 hours, how many runs there were and how they ended, whole
  hours in all, and places in our own code; plus a random *crash note code*, the same in each of
  your notes until you turn it off. It has no name, folder, log line or time of day. We use it to see
  whether a test version crashes for many testers; if you give us your crash note code, we also
  know which notes are yours;
- **unless you untick it** (it's ticked when the dialog opens), *the last 3 minutes*: what
  the tracker read from the game, as numbers only (no pictures or sound), and the readings
  saved with the pull you picked;
- **only if you tick it**, *screenshots*: a picture of the Pity Sense window and the last
  picture of your game, plus the pictures saved with the pull you picked. You see each one
  and can leave any of them out. **They can show whatever was on screen**, for example your
  game, your in-game name, chat or other windows. Pity Sense adds the game picture only when
  it shows the banner or results screen, blacks out your UID on it and checks it after saving,
  and hides game pictures while it takes the picture of its window, but check the pictures yourself.
  A video of a pull is never added to a report.

Feedback contains your rating, what you wrote, your Discord name if you give it, your tester
ID, and the version, build and language. After your first stream (or pull session) of 10
minutes or more, Pity Sense asks once, in the app, how it went; answering opens *Send
feedback*, and the file notes that the rating answers that question. Nothing is sent unless
you send it. The email Pity Sense opens for you has the version and your tester ID in its
subject. Before a report or feedback file is saved, passwords, the
Twitch login, game-history links, anything that looks like a key or token, your Windows user
name and the folders in your user profile are removed from it. A file you email to us goes
to our support inbox, which only the Pity Sense team reads. This version of Pity Sense never
sends a report or feedback file to Discord or points you there to post it: our Discord is
public, so don't post these files in it.

**Discord and messages.** If you ask for help on our Discord server, Discord's privacy
policy applies (https://discord.com/privacy). We see your Discord name and what you post or
send — for example a report, a diagnostics file, a pull video or a screenshot. Joining our
Discord (*Get help* → *Ask other streamers*, in About) is up to you; the app only opens
the invite in your browser.

**How we use it.** Only to help you and to fix and improve Pity Sense. Our lawful basis is
our legitimate interest in supporting the people who use Pity Sense and making it work
properly (GDPR Art. 6(1)(f)), or your consent where you give it. We keep what you send for
as long as it is useful for that, and delete it when you ask. We don't share it, except
with service providers that help us provide support (such as Discord itself, and the company that runs our support email), or if the
law requires.

## 5. Your choices and rights

- **Delete everything Pity Sense keeps**: uninstall it (Windows Settings → Apps), then
  delete the folder `%APPDATA%\Pity Sense`. Uninstalling alone keeps your numbers, so a
  reinstall can carry on.
- **Stop Twitch**: *Disconnect* in the app, and remove access at
  https://www.twitch.tv/settings/connections.
- **Never send the history link**: don't click *Check*. Until you do, it's never sent. If you have,
  switch off *Read the game's history by itself* (Settings → Advanced settings → Detection): it's then sent only when
  you click *Check*.
- **Update checks** can't be switched off in this version: they keep Pity Sense safe and
  working with game updates.

Depending on where you live (for example the EEA, the UK or California), you have rights
over personal information we hold about you: to know what it is and get a copy, to have it
corrected or deleted, to object to or restrict its use, and to complain to your
data-protection authority. Because Pity Sense keeps your information on your own PC, we
usually hold nothing about you unless you sent it to us. To use these rights, email
pitysensesupport@gmail.com (or ask on Discord). We won't treat you differently for using them.

**California (CCPA/CPRA):** in the last 12 months we have not sold or shared personal
information (as those laws define it) and we don't use sensitive personal information for
anything beyond what you send it for.

## 6. Children

Pity Sense is not directed at children under 13 (or the minimum age in your country), and
we don't knowingly collect personal information from them. If you believe a child has sent
us personal information, contact us and we will delete it.

## 7. Security

Pity Sense's local server answers only this PC and only its own pages; the mod page, if you
turn it on, answers only your home network and shows numbers only to browsers you let in. The
OBS password and Twitch token are encrypted for your Windows user; updates and game packs are checked
before they are used; logs and diagnostics have secrets removed. No software is perfectly
secure, so keep Windows and your accounts protected too.

## 8. Where information goes

We are in the United States. GitHub, Twitch, Discord and the game publishers run servers
in many countries, under their own policies. When you send us something, it may be stored
in the United States.

## 9. Changes

When Pity Sense starts handling information differently, we update this policy first and
change the date above. Big changes will also be in the app's *What's new* or on our
Discord. The current version always comes with the app.

## 10. Contact

David Gripman — email pitysensesupport@gmail.com, or the Pity Sense Discord:
https://discord.gg/EgxNcPzcWs
