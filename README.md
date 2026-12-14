# Pity Sense

**Your pity, 50/50 and pulls, live on stream.** Pity Sense watches your game window while
you pull and keeps a small card in your stream up to date by itself. A free beta for
Windows.

**[Download the latest version](https://github.com/MaleficZenkai/pity-sense-releases/releases/latest)**
(`PitySense-Setup-x.y.z.exe`). Once installed, it updates itself.

## Four games

| Game | Where it sees your pulls | How sure |
|---|---|---|
| **Honkai: Star Rail** | Warp | Tested on real recorded streams |
| **Wuthering Waves** | Convene | Tested on real recorded streams |
| **Genshin Impact** | Wish | New: not yet tried on the real game. Read your wish history now and then to keep the count right |
| **Zenless Zone Zero** | Signal Search | New: not yet tried on the real game. 10-pulls are counted; Pity Sense asks you about single pulls |

For every game: pity and 50/50 per banner, the official odds, your 5★s with the pity
they came at, and a check against the game's own pull history.

## What it does

- **Counts your pulls by itself**, from what the game shows. A pull counts only when the
  game shows proof of it. Anything less is asked about, never guessed.
- **A card on your stream** for OBS, Streamlabs, XSplit, Meld, PRISM, vMix or any app with
  a browser source. *Add it for me* sets it up in OBS and Streamlabs. 5★ moments, a
  session recap, three looks, 8 languages.
- **Undo and fix anything**, with a full pull log and history you can save.
- **Optional Twitch extras**, all off until you turn them on: chat commands, Guess the
  pity, Channel Points, Predictions, clips, and a page for your mods.
- **Safe with your games**: it only *looks at* the game window, like OBS does. It never
  touches the game, its memory or its files.
- **Private**: no account, no ads, no analytics. Your numbers stay on your PC.

## Quick start (about 3 minutes)

1. **Download and run** `PitySense-Setup-x.y.z.exe`. Windows may say the publisher is
   unknown (the installer isn't signed yet): choose *More info → Run anyway*.
2. **Agree to the Terms** on the first screen.
3. **Pick your games** and **your streaming app**. *Add it for me* puts the card in your
   scenes.
4. **Tell it your pity**: *Read* it from the game's own history, or type it.
5. **Open the game's pull screen once** (Warp, Convene, Wish or Signal Search). Then
   pull as usual.

Needs Windows 10 or 11 (64-bit) and the game in a window or borderless window.

## More

- **[User guide](GUIDE.md)**: every screen and setting, Twitch extras, moving to a new
  PC, uninstalling, and what to do when something goes wrong.
- [Integrations](INTEGRATIONS.md) (Streamer.bot, Stream Deck, custom alerts)
- [Privacy Policy](PRIVACY.md) · [Terms of Use](TERMS.md) ·
  [Third-party notices](THIRD-PARTY-NOTICES.txt)
- [All releases](https://github.com/MaleficZenkai/pity-sense-releases/releases) and
  what's new in each
- Questions: the [Pity Sense Discord](https://discord.gg/EgxNcPzcWs) (public). Problem
  reports and feedback: in the app, Settings → Get help; the file it saves goes privately by
  email to pitysensesupport@gmail.com, never to a public channel

Pity Sense is a fan-made tool and is not affiliated with, endorsed by or sponsored by
HoYoverse / Cognosphere, Kuro Games, Twitch or the OBS Project. Game names are trademarks
of their owners.
