# Kaleidrop — going live with ads

The app is wired end to end and builds with the AdMob SDK linked. It currently
serves **Google's public test ads**, which always fill, so you can verify the whole
flow on a real phone today without an AdMob account. Below is everything between
that and real money, in order.

---

## 1. AdMob account and ad units

1. Sign up at **admob.google.com** (free). Add an app → Android → "Kaleidrop".
   If it is not on Play yet, choose *not listed yet*; link it after launch.
2. Create **two ad units**:
   - Rewarded → name it `kaleidrop-rewarded`
   - Interstitial → name it `kaleidrop-interstitial`
   (Skip the banner unit. This game has no banner and should not have one — a
   portrait playfield has nowhere to put it, and banner eCPM is a rounding error
   next to rewarded.)
3. Copy your **App ID** (`ca-app-pub-…~…`) and both **unit IDs** (`…/…`).

## 2. Paste the IDs into two places

**`www/index.html`** — find the `LIVE` block near the ads module and fill it in,
then set `USE_TEST = false`:

```js
var USE_TEST = false;                       // <- was true
var LIVE = {
  appId:        'ca-app-pub-YOURS~YOURS',
  rewarded:     'ca-app-pub-YOURS/YOURS',
  interstitial: 'ca-app-pub-YOURS/YOURS',
  banner:       'ca-app-pub-YOURS/YOURS'    // unused, leave as-is
};
```

**`android/app/src/main/AndroidManifest.xml`** — replace the test app id:

```xml
<meta-data
    android:name="com.google.android.gms.ads.APPLICATION_ID"
    android:value="ca-app-pub-YOURS~YOURS" />
```

The app id must match in both files or the SDK refuses to start.

> **Never tap your own live ads**, not even once, not to "check it works". It is
> the fastest way to get an AdMob account permanently banned, and bans are rarely
> reversed. To test on your own phone after going live, register it as a test
> device in AdMob → Settings → Test devices, using the device ID printed in
> logcat the first time the SDK runs.

## 3. Privacy policy — required, no exceptions

Play rejects any app that shows ads without a reachable privacy policy URL, and
AdMob requires one too. `PRIVACY.md` in this folder is a complete, accurate draft
for this app. Host it anywhere public (GitHub Pages is free) and paste the URL
into Play Console → Policy → App content → Privacy policy.

Fill in the two `[…]` placeholders before publishing it.

## 4. Play Console — App content declarations

- **Ads:** Yes, this app contains ads.
- **Data safety:** the app itself collects nothing, but the ads SDK does. Declare:
  - *Device or other IDs* — **collected**, shared with third parties, used for
    Advertising/marketing. Not user-deletable. (This is the advertising ID.)
  - *App activity → App interactions* — collected for Advertising and Analytics.
  - Everything else: **no**. Kaleidrop stores scores, coins and ships in local
    device storage only, never transmits them, and has no account, login,
    location, contacts, photos, or messaging.
  - Data is encrypted in transit: **yes** (the SDK uses HTTPS).
- **Content rating:** complete the IARC questionnaire. Answer *yes* to "contains
  advertising". Expect Everyone / PEGI 3.
- **Target audience:** if you tick any age band under 13, Google Play's Families
  policy applies and you must use a families-certified ad SDK with `tagForChildDirectedTreatment`
  set. **Do not target under-13 unless you intend to do that work.** Set 13+ and
  this is a non-issue.

## 5. GDPR / UMP consent message

In EEA + UK, AdMob serves **nothing** until a consent form has been shown. The
code already calls the UMP SDK (`requestConsentInfo` → `showConsentForm`) on
startup and exposes a re-consent button in Settings → Ads & privacy. But you must
still **create the message**: AdMob → Privacy & messaging → GDPR → create message,
publish it. Until you publish it, `isConsentFormAvailable` comes back false and
European users see no ads at all.

Do the same for the **US states** message while you are there.

## 6. app-ads.txt

Once the app is live on Play with a developer website set:

1. Get your line from AdMob → Apps → app-ads.txt. It looks like:
   `google.com, pub-0000000000000000, DIRECT, f08c47fec0942fa0`
2. Host it at `https://yourdomain.com/app-ads.txt` — must be the exact domain in
   your Play listing's developer website field.

Without it you still earn, but you lose access to a meaningful share of
programmatic demand, so eCPM suffers.

## 7. Release build

Debug APKs cannot be uploaded to Play. You need a signed release **AAB**:

```bash
# one-off: create a keystore and KEEP IT SAFE FOREVER.
# Lose it and you can never update this app again under the same listing.
keytool -genkey -v -keystore kaleidrop-release.jks \
        -keyalg RSA -keysize 2048 -validity 10000 -alias kaleidrop
```

Create `android/keystore.properties` (never commit it):

```properties
storeFile=/absolute/path/to/kaleidrop-release.jks
storePassword=…
keyAlias=kaleidrop
keyPassword=…
```

`android/app/build.gradle` already reads this file (see below). Then:

```bash
npx cap sync android
cd android && ./gradlew bundleRelease
# -> android/app/build/outputs/bundle/release/app-release.aab
```

Turn on **Play App Signing** when you first upload; Google then holds the real
signing key and your upload key can be reset if lost.

## 8. Bump the version every upload

`android/app/build.gradle` — `versionCode` must strictly increase or Play rejects
the upload. Currently at **16** (`versionName "2.5"`).

---

## What to expect, honestly

Small-scale ad revenue is small. The money follows installs, and installs follow
the store listing (ASO) and luck far more than the ad setup.

The ad code here is not the lever. One game with 10,000 daily sessions earns more
than ten games with 100. Spend your effort on the listing, the first-run
experience, and giving people a reason to come back — the rewarded-ad revive and
the coin economy are already the strongest retention hooks in the build.

Rewarded ads typically carry $10–30 eCPM against a banner's $0.20–1. That is why
this app has no banner and two rewarded placements.

---

## Release signing — already wired up

`android/app/build.gradle` now reads signing credentials from
`android/keystore.properties`, which is gitignored. You only need to create the
keystore and that one file:

```bash
keytool -genkey -v -keystore kaleidrop-release.jks \
        -keyalg RSA -keysize 2048 -validity 10000 -alias kaleidrop

cp android/keystore.properties.example android/keystore.properties
# then edit it: absolute storeFile path, and the two passwords you just set
```

Then:

```bash
npm run aab:release     # -> android/app/build/outputs/bundle/release/app-release.aab
npm run apk:release     # a signed APK, for sideloading to your own testers
```

The setup was verified end to end with a temporary keystore: `bundleRelease` and
`assembleRelease` both produced correctly signed artifacts (v1 + v2 signature
schemes — v3 needs minSdk 28 and this app has minSdk 24, which Play accepts, and Play
App Signing re-signs on their side anyway). That temporary keystore was deleted;
nothing signing-related is committed.

**Without `keystore.properties`, debug builds work exactly as before** and only the
release tasks fail, with a message telling you what to create. That is deliberate —
an unsigned AAB that Play rejects after upload is a worse failure than one Gradle
refuses to build.

### Keep the keystore safe

Play identifies your app by its signing key, not its name. Lose the keystore and
you cannot ship another update to that listing, ever. Back it up somewhere you will
still have in five years, and turn on **Play App Signing** at your first upload —
Google then holds the real key, and the one you just made becomes an *upload* key
that Google can reset for you if it is lost.

---

## Global leaderboards — Play Games Services

The code is wired and compiles. Three boards are submitted to on every qualifying
run: **all-time, weekly and daily**. You need to create them and paste in the IDs.

### 1. Set up Play Games Services

Play Console → your app → **Grow → Play Games Services → Setup and management**.

1. **Configuration** → create a new Play Games Services project.
2. **Credentials** → add an **Android** credential. It needs an OAuth client in
   Google Cloud tied to your app's package name and signing certificate SHA-1.
   Use the SHA-1 from **Play App Signing** (Play Console → Test and release →
   Setup → App signing), not your local upload key, or sign-in fails in production.
3. **Leaderboards** → create three:
   | Name | Suggested ID name | Sort |
   |---|---|---|
   | Kaleidrop — All Time | `leaderboard_alltime` | Higher is better |
   | Kaleidrop — This Week | `leaderboard_weekly` | Higher is better |
   | Kaleidrop — Today | `leaderboard_daily` | Higher is better |

   > **Sort order is permanent.** It cannot be changed once published. Higher is
   > better is what this game wants.

   Play Games has no built-in weekly/daily reset, so "weekly" and "daily" here are
   separate boards whose *display* you reset by creating a new one each season, or
   simply leave as additional all-time boards. If you want true rolling windows
   you need a backend — see the note at the bottom.
4. **Testers** → add your own Google account, or sign-in will be refused before
   the app is published.
5. Publish the Play Games Services project.

### 2. Paste the IDs

`www/index.html`, in the PGS module near the top:

```js
var BOARDS={
  all:  'CgkI...',     // <- the three IDs from Play Console
  week: 'CgkI...',
  day:  'CgkI...'
};
```

Until these are filled in, `configured()` is false, the Ranks screen shows
"GLOBAL LEADERBOARD — OFF / Not configured in this build", and nothing is
submitted. That is deliberate — a half-configured build should not pretend.

### 3. Add the PGS project id to the Android resources

Play Console gives you a **project ID** (a number). Create
`android/app/src/main/res/values/games-ids.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="game_services_project_id" translatable="false">YOUR_PROJECT_ID</string>
</resources>
```

and add inside `<application>` in `AndroidManifest.xml`:

```xml
<meta-data android:name="com.google.android.gms.games.APP_ID"
           android:value="@string/game_services_project_id" />
```

### 4. minSdk went 22 → 24

Play Games Services v2 requires API 24, so `android/variables.gradle` was raised.
This drops Android 5.0–6.0 devices. Play Console's release dashboard will show you
the exact reach cost; in practice it is a fraction of a percent.

### 5. Data Safety and privacy policy

Both need updating — done in `PRIVACY.md` already, and the listing's "never
uploaded" line has been rewritten. In the Data Safety form, **add**:

- *Personal info → Name* — collected and shared, for Advertising or App
  functionality. (The Play Games display name shown on the board.)
- *App activity → In-app actions / other* — the submitted score.

Mark leaderboard data as **optional** for the user, because it genuinely is.

### On cheating — read this before launch

Scores are computed in JavaScript inside the WebView. Anyone can unzip the APK,
edit `assets/public/index.html`, and submit any number. Play Games does not stop
this, and no client-side measure can.

What is in place:

- **Submit-time clamping.** A run is only submitted if it lasted at least 3 seconds
  and scored no more than 8,000 points per second. For reference, the greediest
  simulated full clear managed roughly 4,600/s over 123 seconds, so honest play has
  plenty of headroom while fabricated numbers are refused.
- **Three boards rather than one**, so a bogus score does not sit on the only board
  forever.

If the game gets popular enough for cheating to matter, the real answers are the
**Play Integrity API** (reject modified or sideloaded installs) and moving scoring
authority to a server. Neither is worth building before there are players.

### If you later want true rolling weekly/daily boards

Play Games leaderboards are all-time by nature. Real rolling windows, or one board
shared with a future iOS build, both need your own backend (Firebase or Supabase).
Play Games and Apple Game Center are separate silos and can never be merged.
