# Kaleidrop — Google Play store listing

> **The one thing to understand about Play ASO:** there is **no keyword field**.
> iOS has a 100-character keyword box — Play does not.
> Everything Play indexes comes from three places, in this order of
> weight: **app title (30 chars) → short description (80) → full description (4000)**.
> Your title is the single heaviest ranking signal you control. "Kaleidrop" on its
> own indexes for the word "Kaleidrop" and nothing else, which nobody searches for.

---

## App title — 30 char limit

```
Kaleidrop: Neon Tunnel Dash
```
27/30. Brand first (so it still reads as a name), then the two phrases people
actually type: **neon** and **tunnel**. "Dash" picks up the endless-runner crowd.

Alternates if you want to chase a different query:
- `Kaleidrop: Neon Tunnel Rush` (27) — "rush" skews arcade
- `Kaleidrop — Falling Tunnel` (26) — "falling" is lower volume, lower competition

## Short description — 80 char limit

```
Fall down a neon tunnel. Dodge blocks, graze the edges, beat your high score.
```
76/80. This is the text under the icon in search results, so it has to sell **and**
index. Verbs first; it carries *neon tunnel*, *dodge*, *high score*.

## Full description — 4000 char limit

Target phrases, each used 3–5 times naturally: *neon tunnel*, *dodge blocks*,
*endless falling*, *one-handed*, *reflex*, *high score*, *arcade*. Do not stuff —
Play actively suppresses it.

```
Fall. Thread the gaps. Graze the edges — the safe line scores nothing.

Kaleidrop is a one-handed arcade dropper. You are falling down a neon tunnel that
twists, breathes and closes in around you, and every block coming up has exactly
one way through. Find it. Dodge it wrong and the run is over.

ONE THUMB, ONE HAND
Drag anywhere on the glass. The ship follows your finger's movement, not its
position, so you never cover the gap you are aiming at. It is a true one-handed
arcade game — play it standing on a bus. Tilt steering is there if you prefer it,
and a touch always takes over instantly.

GRAZING IS THE GAME
Threading the middle of a gap is safe, slow and worth almost nothing. Shave the
edge of a block instead and your multiplier climbs, your speed climbs with it, and
your high score climbs fastest of all. The best runs look like mistakes.

DISTANCE PAYS TOO
This is endless falling with a memory: every cube you fall scores, and the rate
climbs the further a single run gets — up to four times over. Two short greedy
runs will not beat one long clean one, so endurance builds a high score that
reflex alone cannot.

TWELVE NEON TUNNELS, TWELVE BEHAVIOURS
One unbroken fall through twelve levels, each with a motion of its own to read and
dodge. The shaft snakes sideways. The walls breathe in and out. The blocks rotate,
arrive in pairs, or beat with the music. The lights strobe. The whole tunnel
corkscrews. Cross a stone aperture and the colour, the obstacles and the
soundtrack all change — your speed and multiplier carry straight through. Pure
reflex by level ten.

EIGHT SHIPS TO EARN
Time played is worth coins, and coins buy ships in the store. Ember burns hot.
Toxic writhes harder. Chrome is polished and barely ripples. Dart is drawn out to
a needle. Prism never settles on a colour twice. Every one banks and rolls as you
drag, so you see its flank, its belly, its nose.

BOOSTS WHEN YOU NEED THEM
A shield that survives one crash — and is only spent if it actually saves you.
Slow Time, for five seconds at 40% speed when the neon tunnel closes in. Double
Coins for the run that finally goes right.

PLAYS ANYWHERE, OFFLINE
Play offline whenever you like — your coins, ships and personal bests live on your
device. Sign in to Google Play Games if you want on the global boards: all-time,
this week and today, with everyone else chasing the same tunnels. That part is
entirely optional and the game never asks twice.

KIND TO YOUR EYES
Calm mode caps the flashing, rotation and blur, and switches itself on if your
phone asks for reduced motion. Render scale is adjustable if your phone runs hot.

Free to play. Ads are optional and always opt-in: watch one to carry on after a
crash, or to double a run's coins. That is your choice, every time. No ad has ever
interrupted a run in progress and none ever will.

Twelve tunnels. One thumb. How far can you fall?
```


## Graphics (all generated, in this folder)

| Asset | Spec | File |
|---|---|---|
| App icon | 512×512 PNG, 32-bit | `icon-512.png` |
| Feature graphic | 1024×500 PNG | `feature-graphic-1024x500.png` |
| Phone screenshots | 1080×1920, 2–8 of them | `screenshots/01..06` |

**Screenshot order matters more than the pictures do.** Play shows the first 2–3
without scrolling, and most people never scroll. Current order: menu (brand),
gameplay shallow, gameplay deep, store, levels, leaderboard. Put your two
strongest *gameplay* shots at 1 and 2 if conversion is weak — the menu sells the
name, the tunnel sells the game.

Add a short caption band to each screenshot before you upload. Play does not add
one for you, and captioned screenshots convert measurably better: "ONE THUMB.
TWELVE TUNNELS.", "GRAZE THE EDGE. DOUBLE THE SCORE.", "EARN EIGHT SHIPS."

## Categorisation

- **Category:** Games → Arcade (Action is more crowded; Arcade matches the genre)
- **Tags (pick 5):** Arcade, Casual, Endless runner, Reflex, Offline
- **Content rating:** complete the IARC questionnaire — this will come out
  Everyone / PEGI 3. Declare that the app contains ads.

## After launch — what actually moves the needle

1. **Store listing experiments** (Play Console → Grow → Store presence). Free
   A/B testing. Test the **icon** and **feature graphic** first; they move
   conversion far more than description wording.
2. **Localise.** Each locale is separately indexed, so a translated listing is
   the cheapest install growth there is. Start with es, pt-BR, ru, de, fr, id, tr.
   Translate the title and short description carefully; machine-translate the
   long one if you must.
3. **Watch the search terms report** (Play Console → Acquisition). It tells you
   the queries that actually found you. Feed the winners back into the title and
   short description, and drop the phrases that never appear.
4. **Ratings prompt.** Nothing raises conversion like going from 3.9 to 4.5.
   Ask after a *good* run — a new best score — never after a crash.
5. Retitle no more than once every few weeks and change one thing at a time,
   otherwise you cannot tell what worked.
