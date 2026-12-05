# Kaleidrop

A touch-first neon voxel dropper game for Android.

Fall down a lit brick corridor, thread
the gaps in solid blocks, and graze their edges to build a multiplier — the safe
centre line scores almost nothing.

Twelve levels in one unbroken fall, each with a motion of its own: the shaft
snakes, breathes, corkscrews, strobes, and sends blocks in locked pairs.

## Build

Needs Node.js, JDK 17+ and the Android SDK (compileSdk 36). **minSdk 24.**

```bash
npm install
npm run apk:debug      # → android/app/build/outputs/apk/debug/app-debug.apk
npm run aab:release    # signed bundle for Play — needs android/keystore.properties
```

Install on a device with `adb install -r app-debug.apk`, or copy it over and open
it (allow "install from unknown sources").

Release signing reads `android/keystore.properties`, which is gitignored. Copy
`android/keystore.properties.example` and fill it in; without it, debug builds
work normally and only the release tasks stop, with a message saying what to
create. See `store/GO-LIVE.md`.

## Source layout

The whole game is one web file, `www/index.html` (HTML, CSS and JavaScript),
wrapped as an Android app with [Capacitor](https://capacitorjs.com/).
`npm run sync` copies `www/` into the Android project. Inside the file, the code
is split into modules: renderer and physics, meta (daily rewards, missions),
share card, Play Games leaderboards, AdMob ads, and the UI controller.

## Control modes

Chosen in Settings. **Touch stays live under TILT as an instant override** — a
finger on the glass takes control, and lifting it makes whatever angle you are
holding the phone the new neutral.

| Mode | Input | Notes |
|---|---|---|
| TOUCH | relative drag | Default. Complete game on its own. |
| TILT | gyro | No Android permission needed. |

Depth parallax runs off the gyro in both modes, at reduced gain when TILT is
steering so the two never fight. The neutral angle is re-levelled on every drop,
again at GO, on app resume, and whenever a finger lifts.

## Permissions

| Permission | Why | If refused |
|---|---|---|
| `VIBRATE` | Near-miss tick, crash rumble. | Silent play. |
| `INTERNET`, `ACCESS_NETWORK_STATE` | Ads and leaderboards. | Offline play, no ads. |
| `AD_ID` | Advertising identifier (Android 13+). | Non-personalised ads. |
| Motion sensors | TILT steering and depth parallax. No Android permission — the Settings button only verifies the sensor is live. | TILT unavailable, no parallax. |

Hardware is declared `required="false"`, so the app still installs without a gyro.

## Economy

Coins come from time survived, weighted by depth, plus collectible crates and
occasional multiplier runs. They buy eight ships and three boosts (shield, slow
time, double coins) in the store. Score is separate: grazes and distance, where
the distance rate climbs the further one run gets.

## Ads

Optional and opt-in: a rewarded revive after a crash, and rewarded double-coins on
the results screen. One frequency-capped interstitial between runs, never during
one, never in a session's first three runs. No banners.

Ships with Google's public **test** ad units. See `store/GO-LIVE.md` to go live.

## Leaderboards

Local top ten always. Global all-time / weekly / daily boards via Play Games
Services, entirely optional, and dormant until the board IDs are filled into
`pgs.js`. Submissions are sanity-clamped — see the cheating note in
`store/GO-LIVE.md`.

## Music

Drop `.ogg` or `.mp3` into `www/audio/` and list them in
`www/audio/manifest.json`, lowest level first. With no tracks the game falls back
to a built-in Web Audio synth that layers by level. Set `bpm` to the real tempo —
it drives the visual pulse.

## Performance and accessibility

- Render scale adjustable in-game (0.65× / 0.8× / 1×).
- Distant corridor slabs collapse to a single quad, holding bricks near 500/frame.
- Motion blur is a partial-alpha clear scaled by speed, not a post pass.
- A photosensitivity notice is shown once before the first drop, offering CALM
  mode up front. CALM caps flashing, rotation and blur, and is the default when
  the OS reports `prefers-reduced-motion`.

## Store assets

`store/` holds the Play listing copy, icon, feature graphic, screenshots, the
privacy policy, and the go-live checklist.

## Status

Version 2.5 (`versionCode 16`). The game is complete and playable. Out of the box
it uses Google's public test ad units, and the global leaderboards stay off until
you add your own Play Games board IDs. See `store/GO-LIVE.md`.

## Author

Ofir Hadad
