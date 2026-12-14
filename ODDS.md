# How Pity Sense works out your odds

Pity Sense shows a few chances on the Live screen and on the overlay. This page explains
what each one means, where the numbers come from, and why a pity of 85 is so rare even
though one pull at 80 is only about a coin flip.

## What each number means

**Pity** is how many pulls you've made since your last 5★. At pity 80, your *next* pull is
pull number 81.

| On screen | What it is |
|---|---|
| **Next pull** | The chance that your **one** next pull is a 5★. Only that pull, nothing else. |
| **5★ in next 10** (overlay: *Next 10*) | The chance of **at least one** 5★ somewhere in your next 10 pulls. |
| **Featured w/ pulls** (overlay) | The chance that the pulls you have right now get you the **featured** 5★ (the banner's character or weapon). It counts the 50/50 (or 75/25) and your guarantee. It is **not** the 50/50 itself. The overlay shows it once your pulls are enough for a sure 5★ but not for a sure featured one. |
| **Pulls ready** | How many pulls you can make with what you have. It's a count, not a chance. |

**How we round:**
- **100%** appears only when it really is certain: your hard pity falls inside the pulls being
  counted. Pity Sense never rounds 99.99% up to 100%.
- **>99.9%** means it's almost certain, but not promised.
- Small chances keep a decimal, so the base rate shows as **0.6%** or **0.8%**, not "<1%".

**If your pity is a range** (for example *70–79*, after a 10-pull where Pity Sense couldn't
see the order): each pity in the range is weighted by how likely it is, and the chances
blend them. Something only counts as certain if it's certain for every pity in the range.

## Where the numbers come from

Some numbers are **official**. The games print them on their banner details screens:

| Banner | Base 5★ rate | Average rate (incl. pity) | 5★ guaranteed by | Featured |
|---|---|---|---|---|
| HSR Character Event Warp | 0.6% | 1.6% | pull 90 | 50%; if you lose, the next 5★ is the featured one |
| HSR Light Cone Event Warp | 0.8% | 1.87% | pull 80 | 75%; if you lose, the next 5★ is the featured one |
| HSR Stellar Warp (standard) | 0.6% | 1.6% | pull 90 | any 5★ character or light cone |
| WuWa Featured Resonator Convene | 0.8% | 1.8% | pull 80 | 50%; if you lose, the next 5★ is the featured one |
| WuWa Featured Weapon Convene | 0.8% | 1.8% | pull 80 | always the featured weapon |
| WuWa standard Convenes | 0.8% | 1.8% | pull 80 | the 5★ you get (or the one you picked) |
| HSR Departure Warp (new accounts) | 0.6% | — | pull 50 | a standard 5★ character; 10-pulls only, 8 passes each |
| WuWa Novice Convene (new accounts) | 0.8% | — | pull 50 | a standard 5★ Resonator; 10-pulls only, 8 Lustrous Tides each |

Your pity and your guarantee carry over to the next banner of the same type. Sources: each
game's in-game details page, mirrored on the
[HSR Light Cone Event Warp](https://honkai-star-rail.fandom.com/wiki/Light_Cone_Event_Warp),
[HSR Stellar Warp](https://honkai-star-rail.fandom.com/wiki/Stellar_Warp),
[HSR warps (BWIKI)](https://wiki.biligame.com/sr/%E8%B7%83%E8%BF%81),
[WuWa Featured Resonator Convene](https://wutheringwaves.fandom.com/wiki/Featured_Resonator_Convene) and
[WuWa Featured Weapon Convene](https://wutheringwaves.fandom.com/wiki/Featured_Weapon_Convene) wiki pages.

The beginner banners publish no soft pity, so Pity Sense uses their base rate right up to
their 50-pull guarantee (an average of 43.3 pulls for the Departure Warp, 41.3 for the
Novice Convene); its luck numbers compare with those. Their own pity is kept apart from the
standard banner's. Sources: the in-game details pages;
[Prydwen's WuWa gacha guide](https://www.prydwen.gg/wuthering-waves/guides/gacha) (Novice
Convene: 50 convenes, a 10-pull for 8 Lustrous Tides, a 5★ Resonator within them).

### Genshin Impact

Checked on 9 December 2026 (version 7.2). "Official" is what HoYoverse itself says: in its
announcements, or on the wish's Details page in the game. The Details page can't be linked, so for its
numbers the link is a copy of its text, and says whose copy it is.

| Wish | Base 5★ rate | Average rate (incl. guarantee) | 5★ guaranteed by | Featured |
|---|---|---|---|---|
| Character Event Wish and Character Event Wish-2 (one count for both) | 0.600% | 1.600% | pull 90 | 50%; if you lose, the next 5★ is the featured one. With Capturing Radiance: 55% on average |
| Weapon Event Wish (Epitome Invocation) | 0.700% | 1.850% | pull 80 | 75%: one of the two featured weapons, each as likely. With a path charted, any 5★ that isn't your weapon makes it certain next |
| Standard Wish (Wanderlust Invocation) | 0.600% | 1.600% | pull 90 | nothing is featured |
| Chronicled Wish (and Lightrace Wish: one count for both) | 0.600% | 1.600% | pull 90 | 50% the character or weapon you chose; if not, it's certain next |
| Beginners' Wish | 0.600% | — | never | nothing is featured; 20 wishes, 10 at a time, 8 Acquaint Fate each |

Where each number is from (all read on 9 December 2026):

| What | Says it | Link |
|---|---|---|
| Both character wishes share one guarantee count; Chronicled and Lightrace Wish share one | **HoYoverse**, Version 7.2 Event Wishes Notice, Phase II | [hoyolab.com/article/47494924](https://www.hoyolab.com/article/47494924?lang=en-us) |
| Lightrace Wish: you chart a course to one boosted character or weapon; shared count | **HoYoverse**, Version Luna VIII Event Wishes Notice | [hoyolab.com/article/45647744](https://www.hoyolab.com/article/45647744) |
| Capturing Radiance: base chance 0.018%, 55.000% on average, certain after the featured character was your second 5★ three times in a row; one Fate Point on the weapon wish | **HoYoverse**, "Capturing Radiance" Mechanic: You Ask, I Answer! (updated 10 February 2025) | [hoyolab.com](https://www.hoyolab.com/article_pre/18014398241030396) |
| Chronicled Wish: 90, 50.000%, one Fate Point, back to 0 when you change your choice or the wish ends | **HoYoverse**, "Chronicled Wish" Rules & FAQ | [hoyolab.com/article/25616093](https://www.hoyolab.com/article/25616093) |
| Beginners' Wish: what its two 10-pulls promise (Noelle, then a 4★ or better). No 5★ is promised | **HoYoverse** | [hoyolab.com/article/19139](https://www.hoyolab.com/article/19139) |
| Character wish: 0.600%, 1.600%, 90, 50% | the Details page, quoted by the US Federal Trade Commission (paragraph 77) | [ftc.gov](https://www.ftc.gov/system/files/ftc_gov/pdf/cognosphere_complaint.pdf) |
| Weapon wish: 0.700%, 1.850%, 80, 75.000% | the Details page, copied by traveler.gg in 2021; the same numbers in a guide from version 7.1 that cites HoYoverse's drop-rate page | [traveler.gg](https://traveler.gg/epitome-invocation-june-9-2021/), [timesaver.gg](https://timesaver.gg/blog/genshin-pity-system-explained) |
| Standard Wish: 0.600%, 1.600%, 90. Beginners' Wish: 0.600%, no 5★ guarantee given | HoYoverse's own notices from version 1.0, copied by quwaifu.com (Chinese) | [quwaifu.com](https://www.quwaifu.com/news/view/1669) |
| Beginners' Wish: 20 wishes, 10 at a time, 20% off | community wikis | [fandom](https://genshin-impact.fandom.com/wiki/Wish), [wikiwiki.jp](https://wikiwiki.jp/genshinwiki/祈願) |

Two things HoYoverse doesn't print that we could read:
- **The Chronicled Wish's base and average rate.** Its rules give the 90 and the 50%. We use the character
  wish's 0.600% and 1.600%, the numbers community guides give for it.
- **The Lightrace Wish's own rules**, beyond the shared count and the choice. We treat it like the Chronicled Wish.

**Capturing Radiance.** The 50/50 on screen stays "50/50", as HoYoverse writes it. The chance of the featured
character uses HoYoverse's 55% average, and the panel says it's an estimate: nobody outside HoYoverse knows
how it's spread over your 5★s. One part isn't an estimate. After three lost 50/50s in a row, HoYoverse says the
next 5★ is the featured one, so Pity Sense says "Guaranteed". It only says it when all six of those 5★s are
in its list with a certain result.

**Soft pity isn't official here either.** Players' measurements
([GGanalysis](https://github.com/OneBST/GGanalysis), its Genshin Impact model):
- **Characters, Standard and Chronicled:** 0.6% up to pull 73, then about 6 points more every pull from 74 (6.6%
  at 74, 96.6% at 89). On average a 5★ every 62.3 pulls: 1.605%, the official 1.600%.
- **Weapons:** 0.7% up to pull 62, then about 7 points more every pull from 63 (7.7% at 63, 98.7% at 76). On
  average every 53.25 pulls: 1.878%. That's a little above the official 1.850% (54.1 pulls). We use the measured
  curve because it's where 5★s really land; the gap is under one pull. Players see no 5★ after pull 77, but HoYoverse
  only promises 80, so 77 to 79 show as 99%, not 100%.
- **Beginners' Wish:** no curve: 0.6% every pull, and nothing on it is ever shown as certain.

**The 5★s a lost 50/50 can give** are the Standard Wish's eight characters (Dehya, Diluc, Jean, Keqing, Mona, Qiqi,
Tighnari, Yumemizuki Mizuki) and ten weapons: [hoyobuild.com](https://hoyobuild.com/en/genshin/news/across-the-frozen-wilds-new-traveler-free-5-star)
(version 7.2) and [game8](https://game8.co/games/Genshin-Impact/archives/304803).

**"Soft pity" is a community estimate.** None of the games publishes how the 5★ chance climbs
near the end. But the published *average* rate is far above the base rate, so the chance
has to rise. Players have recorded millions of pulls and measured how it rises. Pity Sense
uses the best of those measurements, and they match the official averages:

- **HSR characters (and Stellar Warp):** 0.6% a pull up to pull 73. From pull 74 it goes up
  by about 6 points every pull (6.6% at 74, 48.6% at 81, 96.6% at 89), and 100% at 90. On
  average that's a 5★ every 62.3 pulls, the official 1.6%.
- **HSR light cones:** 0.8% up to pull 65. From pull 66 it goes up by about 7 points every pull
  (7.8% at 66, 98.8% at 79), and 100% at 80. Average 53.4 pulls, the official 1.87%.

  Source: the analyst OneBST's model, built from about 15 million warps
  ([video](https://www.bilibili.com/video/BV1nt421w7FE/),
  [GGanalysis](https://github.com/OneBST/GGanalysis)).
- **WuWa (every convene with an 80 pity):** 0.8% up to pull 65. Then it climbs in three
  stages: about 4 points a pull from 66, 8 points a pull from 71, and 10 points a pull from 76.
  That's 4.8% at 66, 20.8% at 70, 60.8% at 75 and 90.8% at 78. Average 54.1 pulls (1.85%;
  Kuro rounds it to "1.8%").

  Source: OneBST's analysis of about 15 million WuWa Tracker pulls
  ([article](https://www.bilibili.com/opus/936615544201674759)).
  That data has no 5★ landing on pull 80, so pull 79 is practically always a 5★. Kuro only
  promises pull 80, though, so Pity Sense shows pull 79 as 99%, not 100%.

**The 50/50 is the official 50%.** HSR has nothing like Genshin's "Capturing Radiance". The
same 15-million-warp study did find that in HSR a non-guaranteed 5★ was the featured one
about 56% of the time (light cones about 78%), not 50% (75%). HoYoverse has never confirmed
this, so Pity Sense uses the official 50% and 75%. That means its HSR "featured" chances are
a little cautious, not too hopeful.

## Why high pity is rare, even though one pull at 80 is only ~49%

"Next pull" is about **one** pull. But to reach pity 85, you have to miss **every** pull from
74 to 85 in a row, and each of those pulls has a good chance of hitting. The misses multiply:
missing at 51%, then 45%, then 39% and so on gets unlikely very fast. Most players get their
5★ between pull 74 and pull 80.

**Chance you've had your 5★ by pull X (from pity 0):**

| By pull | HSR character | | By pull | HSR light cone | WuWa |
|---|---|---|---|---|---|
| 50 | 26% | | 50 | 33% | 33% |
| 73 | 36% | | 65 | 41% | 41% |
| 75 | 47% | | 68 | 64% | 55% |
| 76 | 57% | | 70 | 83% | 70% |
| 78 | 78% | | 72 | 95% | 87% |
| 80 | 92% | | 74 | 99.3% | 97% |
| 82 | 98.1% | | 76 | 99.95% | 99.6% |
| 85 | 99.93% | | 78 | >99.99% | 99.99% |
| 90 | 100% | | 80 | 100% | 100% |

So in HSR, only about **1 in 50** 5★s comes after pull 82, and only about **1 in 1,500**
comes after pull 85. Pity 86–90 happens, but it's very rare.

**And the chance of the very next pull at each pity (HSR character):**

| Your pity | 73 | 74 | 76 | 78 | 80 | 82 | 83 | 85 | 88 | 89 |
|---|---|---|---|---|---|---|---|---|---|---|
| Next pull | 6.6% | 12.6% | 24.6% | 36.6% | **48.6%** | 60.6% | **66.6%** | 78.6% | 96.6% | 100% |

These are odds, not promises (except hard pity). Every number above the base rate is an
estimate from community data, and it's never shown as more certain than it is.

## Zenless Zone Zero

Read on 9 December 2026 (game version 3.4). An S-Rank is this game's 5★.

**Where HoYoverse publishes what.** The rates are only in the game itself (Signal Search → Details) and on
miHoYo's own [probability page](https://webstatic.mihoyo.com/static/mihoyo-nap-official-gacha-probability-fe/index.html?lang=zh-cn#/),
which we could open but not read as text. So the numbers below are the game's own, **read from
community pages that copy them**, two independent ones each. The rules (which channels share a count, the reruns' first
S-Rank, the Bangboo you choose) are read from HoYoverse's own notices.

| Channel | Base S-Rank rate | Average rate (incl. guarantee) | S-Rank by | Featured |
|---|---|---|---|---|
| Exclusive Channel (Agents) | 0.6% | 1.6% | search 90 | 50%; if you lose, the next S-Rank is the featured one |
| W-Engine Channel | 1.0% | 2.0% | search 80 | 75%; if you lose, the next S-Rank is the featured one |
| Stable Channel | 0.6% | 1.6% | search 90 | nothing featured: a standard Agent or W-Engine |
| Bangboo Channel | 1.0% | 2.0% | search 80 | always the Bangboo you chose; Boopons only |
| Exclusive Rescreening (Agent reruns) | *0.6%* | *1.6%* | *search 90* | the first S-Rank of each rerun is the one you chose; after that *50%* |
| W-Engine Reverberation (W-Engine reruns) | *1.0%* | *2.0%* | *search 80* | the first S-Rank of each rerun is the one you chose; after that *75%* |

*In italics: not in any official text we could read.* HoYoverse's rerun notices say that the "standard guarantee rules"
apply after the first S-Rank, without numbers. 90 and 80 are on BWIKI; the rates and the 50% / 75% are the usual channel's.
Pity Sense says so on Live, next to the numbers.

| What | Source | Read |
|---|---|---|
| Exclusive Channel: 0.600%, 1.600%, 90, 50% | in-game Details, copied by [Icy Veins](https://www.icy-veins.com/zenless-zone-zero/exclusive-channel) and the [Japanese wiki](https://wikiwiki.jp/zenless/%E5%A4%89%E8%AA%BF) | 9 Dec 2026 |
| W-Engine Channel: 1.000%, 2.000%, 80, 75% | in-game Details, copied by [Icy Veins](https://www.icy-veins.com/zenless-zone-zero/w-engine-channel) and the [Japanese wiki](https://wikiwiki.jp/zenless/%E5%A4%89%E8%AA%BF) | 9 Dec 2026 |
| Stable Channel: 0.600%, 1.600%, 90 | in-game Details, copied by [Icy Veins](https://www.icy-veins.com/zenless-zone-zero/stable-channel) and the [Japanese wiki](https://wikiwiki.jp/zenless/%E5%A4%89%E8%AA%BF) | 9 Dec 2026 |
| Stable Channel: the first S-Rank is an Agent, within 50, once; a chosen S-Rank Agent after 300; 8 tapes for each of the first five ×10 | **HoYoverse**: [HoYoLAB notice](https://www.hoyolab.com/article/30552246) | 9 Dec 2026 |
| Bangboo Channel: 1.000%, 2.000%, 80 | in-game Details, copied by [Icy Veins](https://icy-veins.com/zenless-zone-zero/bangboo-channel) and the [Japanese wiki](https://wikiwiki.jp/zenless/%E5%A4%89%E8%AA%BF) | 9 Dec 2026 |
| Bangboo Channel: the S-Rank is always the one you selected, changing it keeps the count, the count is its own | **HoYoverse**: [HoYoLAB notice](https://www.hoyolab.com/article/30552245) | 9 Dec 2026 |
| One count for all Exclusive Channels, one for all W-Engine Channels, each apart from every other type | **HoYoverse**: [1.0 notice](https://www.hoyolab.com/article/30552250), [2.3 notice](https://www.hoyolab.com/article/41722228) | 9 Dec 2026 |
| The same for the Star Rail crossover (Robin now, Kafka from 1 Jan 2027): ordinary Exclusive and W-Engine Channels | the [3.4 notice](https://www.hoyolab.com/article/47607045) wouldn't open as text for us; described by [GenshinBuilds](https://genshin-builds.com/en/zenless/blog/zzz-3-4-banners-sunbringer-robin-pull-guide) for Robin's. Kafka's has no notice yet | 9 Dec 2026 |
| Reruns: their counts stay on that channel and are apart from all others; the first S-Rank of each rerun is the one selected, once, not carried over; that guarantee and the standard one don't affect each other; the first ×10 costs 8 tapes | **miHoYo**: the game's own [TapTap notice for 2.5](https://www.taptap.cn/moment/762268383575018556) ([the same on the official site](https://zenless.hoyoverse.com/en-us/news/162207)) | 9 Dec 2026 |
| Reruns: 90 and 80 | [BWIKI](https://wiki.biligame.com/zzz/%E8%B0%83%E9%A2%91) (community) | 9 Dec 2026 |
| Since 3.1 (29 Jul 2026) a lost 50/50 or 75/25 gives one of six S-Ranks you picked | HoYoverse's 3.1 notice, retold by [Animon](https://www.animonlifeofficial.com/zenless-zone-zero-info/d961uj6qv15gy4qtgnd0bnw7ja0kl5) and [senseos.gg](https://senseos.gg/guides/zenless-zone-zero/zenless-zone-zero-signal-customization/) | 9 Dec 2026 |
| Which S-Ranks can be picked: the six standard ones, plus Yanagi, Caesar and Zhu Yuan and their W-Engines | the 3.1 special program, written down by [BWIKI](https://wiki.biligame.com/zzz/%E7%BB%9D%E5%8C%BA%E9%9B%B63.1%E7%89%88%E6%9C%AC%E5%89%8D%E7%9E%BB%E7%9B%B4%E6%92%AD%E6%80%BB%E7%BB%93) (community). We found no later additions | 9 Dec 2026 |
| Names of Agents and W-Engines | the game's own text, from [Enka's data](https://github.com/EnkaNetwork/API-docs/tree/master/store/zzz) (5 Dec 2026). Bangboo: [zzz-build](https://www.zzz-build.com/bangboo) (community) | 9 Dec 2026 |
| The record service's channel numbers: 1, 2, 3, 5, 102, 103 | not documented by HoYoverse; the same in [Starward](https://github.com/Scighost/Starward), [HoYo.Gacha](https://github.com/lgou2w/HoYo.Gacha) and [ZZZ-Gacha](https://github.com/shangyuan0818/ZZZ-Gacha) | 9 Dec 2026 |

**"Soft pity" is an estimate here too, and a weaker one than Star Rail's.** HoYoverse doesn't publish how the chance climbs.
Pity Sense uses the curves of OneBST's [GGanalysis](https://github.com/OneBST/GGanalysis/blob/main/GGanalysis/games/zenless_zone_zero/gacha_model.py),
which says itself that they were worked out in the game's test phase, not measured on millions of recorded searches:

- **Agents (and the Stable Channel):** 0.6% up to search 73, then about 6 points more each search (6.6% at 74, 96.6% at 89), 100% at
  90. Average 62.3 searches, which is 1.605%: the published 1.6%.
- **W-Engines and Bangboo:** 1% up to search 64, then about 6 points more each search (7% at 65, 91% at 79), 100% at 80. Average 49.9
  searches, which is 2.004%: the published 2%.

**What Pity Sense can't know, and what it does then:**

- **A lost 50/50 that looks like a won one.** If Yanagi, Caesar or Zhu Yuan (or their W-Engine) comes, she may be the featured one
  or one of your six. The name alone settles nothing: right after a lost one it can only be the featured one; otherwise you're
  asked, or it's left open. Before 29 July 2026 there was nothing to pick, so then it was the featured one.
- **When a rerun starts again.** The first S-Rank of each rerun is certain and doesn't use up your guarantee. Pity Sense can't see
  a new rerun begin, so on the two rerun channels a featured S-Rank is never called a won 50/50 by itself, and after a certain one
  it says "not known" instead of "not guaranteed". If you haven't had this rerun's first one yet, tick Guaranteed.
- **The Stable Channel's first 50.** A new account gets its first S-Rank there within 50 searches. Pity Sense shows 90: it can only be
  sooner than it says. The chosen Agent at 300 isn't counted.
- **The 20% off.** A ×10 that cost 8 tapes is still 10 searches.

**Seeing the pulls on screen is new for this game and hasn't been tried on the real game.** There's no capture of its screens yet;
the reader was made and tested on pictures we drew ourselves (`tests/fixtures/zzz`). The marks it knows the Signal Search
screen by are from those drawings, so the real screen will most likely not be recognised until real ones are sent as a pack update.
It's made to miss rather than to guess: nothing counts without that screen, a colour flash is never a pull, one card on its own is
asked about, and ten results count only when all ten rank marks are read. Names, Polychromes and tapes aren't read. **The game's own
history puts the count right.**
