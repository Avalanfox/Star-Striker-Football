# Star Striker

Arcade 6-a-side football for Android and iOS: Quick Match, Star World Cup and Star Club World Cup (16-team knockouts), Manager Mode, Referee Mode, Penalties, 2 Players on one phone, and Online. It plays upright or sideways.

---

## What's in this folder

| Path | What it is |
|---|---|
| `src/game.html` | **The whole game.** This is the only file you edit to change the game. |
| `src/fonts/` | The game's fonts (Teko and Barlow). Free for commercial use under the SIL Open Font License; the licence files are included. |
| `src/peerjs.min.js` | Library for online play. |
| `build.js` | Turns `src/` into the app files (`www/`) and a single test file (`dist/star-striker.html`). |
| `scripts/set-version.js` | Changes the version number everywhere at once. |
| `android/` | Android Studio project (for Google Play). |
| `ios/` | Xcode project (for the App Store; needs a Mac). |
| `resources/` | Master app icon and splash screen. All sizes are already in the projects. |
| `store-assets/app-store/` | 10 screenshots at 1290×2796, the size Apple asks for. |
| `store-assets/google-play/` | 8 screenshots (Google Play's maximum) at 1080×1920. Google Play rejects images taller than 2:1, so it needs this separate set. |
| `store-assets/feature-graphic-1024x500.png` | Google Play's "feature graphic" (the cover banner). Required. |
| `store-assets/play-store-icon-512.png` | Google Play's 512×512 icon. |
| `STORE-LISTING.md` | App name, descriptions and keywords, ready to paste. |
| `PRIVACY-POLICY.md` | Privacy policy. Both stores need a public link to one. |

Your developer name is set near the top of the `<script>` in `src/game.html`:
```js
const STUDIO='Avalanche';   // shown as "made by Avalanche" on the loading screen, the menu footer and Settings
```
Then make sure the app ID and name are what you want (see "One-time setup" step 4).

---

## One-time setup on your computer

1. Install **Node.js 24** or newer: https://nodejs.org (choose "LTS").
2. Install **Android Studio**: https://developer.android.com/studio (it downloads the Android SDK itself the first time you open it).
3. **For iPhone only:** a Mac with **Xcode** from the Mac App Store. No Mac? Cloud build services such as Codemagic or Ionic Appflow can build the iOS app for you.
4. Open a terminal in this folder and run:
   ```
   npm install
   npm run sync
   ```
5. **App ID:** it is set to `com.avalanche.starstriker` everywhere already. It can never change after your first upload. If you ever need a different one before then, change it in:
   - `capacitor.config.json` (`appId`)
   - `android/app/build.gradle` (`namespace` and `applicationId`)
   - the folder path `android/app/src/main/java/com/avalanche/starstriker/` and the `package` line at the top of `MainActivity.java` inside it
   - Xcode: App target → Signing & Capabilities → Bundle Identifier
6. Search both stores for "Star Striker". If someone already uses the name, rename it in `capacitor.config.json`, `android/app/src/main/res/values/strings.xml` and Xcode (Display Name).

---

## Publishing on Google Play (Android), step by step

1. **Create a developer account** at https://play.google.com/console. It's a one-time $25 fee, and Google verifies your identity, which can take a few days.
2. **Open the project:** run `npm run sync`, then open the `android` folder in Android Studio (File → Open). Wait for "Gradle sync" to finish.
3. **Test on your phone:** turn on Developer options and USB debugging on your Android phone, plug it in, pick it at the top of Android Studio, and press the green ▶.
4. **Make the release file:** Build → Generate Signed App Bundle or APK → **Android App Bundle** → Create new keystore. Fill it in and choose a strong password. **Back up the `.jks` keystore file and password somewhere safe.** You need them for every future update. Finish with the **release** build. The `.aab` file appears in `android/app/release/`.
5. In Play Console: **Create app** → name "Star Striker: Football", type Game, Free.
6. **Store listing:** paste the text from `STORE-LISTING.md` and upload:
   - App icon: `store-assets/play-store-icon-512.png`
   - Feature graphic: `store-assets/feature-graphic-1024x500.png`
   - Phone screenshots: everything in `store-assets/google-play/`
7. **App content** section:
   - Privacy policy: the link to your published `PRIVACY-POLICY.md` page
   - Ads: No
   - Content rating questionnaire: a sports game with no violence, gambling, or chat → expect "Everyone" / PEGI 3
   - Target audience: 13+ is simplest. If you pick under 13, Google's Families rules apply.
   - Data safety: answers are in `PRIVACY-POLICY.md`
8. **Testing:** new personal accounts must run a **closed test with at least 12 testers for 14 days** before they can publish to everyone (check Play Console for the current numbers). Testing → Closed testing → create a release → upload the `.aab` → add your testers' emails.
9. After the test period: **Production** → Create release → upload the `.aab` → Send for review. Reviews usually take from a few hours to a few days.

## Publishing on the App Store (iPhone), step by step

1. **Join the Apple Developer Program** at https://developer.apple.com/programs ($99/year).
2. On the Mac: copy this folder, then run `npm install` and `npm run sync`, then `npx cap open ios` (Xcode opens).
3. In Xcode, click **App** (blue icon, top left) → **Signing & Capabilities** → tick "Automatically manage signing" → pick your Team → set your Bundle Identifier.
4. **Test on your iPhone:** plug it in, choose it at the top, and press ▶. The first time, approve the developer on the phone: Settings → General → VPN & Device Management.
5. At https://appstoreconnect.apple.com → My Apps → **+ New App** (iOS, your bundle ID, name "Star Striker: Football").
6. Back in Xcode: choose **Any iOS Device** at the top → **Product → Archive** → when it finishes, **Distribute App → App Store Connect → Upload**.
7. In App Store Connect:
   - Screenshots: everything in `store-assets/app-store/`
   - Description, keywords and subtitle: `STORE-LISTING.md`
   - Privacy Policy URL: your published privacy page
   - App Privacy: "Data Not Collected"
   - Age rating questionnaire: answer "None" to everything → 4+
   - Pick the build you uploaded → **Add for Review** → Submit. Reviews usually take 1–3 days.

---

## Making an update (any time you change the game)

1. **Edit** `src/game.html`. To try your change quickly, run `node build.js` and open `dist/star-striker.html` in a browser.
2. **Set the new version** (one command updates the game, Android and iOS):
   ```
   npm run version -- 1.0.1
   ```
   Use 1.0.**1** for fixes, 1.**1**.0 for new features, **2**.0.0 for big changes.
3. **Copy the game into the apps:**
   ```
   npm run sync
   ```
4. **Android:** in Android Studio → Build → Generate Signed App Bundle → use the **same keystore** as last time → upload the new `.aab` in Play Console → Production → Create new release → add a short "What's new" → Send for review.
5. **iPhone:** in Xcode → Product → Archive → Distribute App → Upload. In App Store Connect → click **+** next to "iOS App" to add the new version, write "What's new", pick the build → Submit.

Players get the update automatically. Their records, cup progress and team edits are kept.

### "Will it ever need updates?"
Not for the game itself: there are no servers to run (except online mode, see below), no accounts, no content that expires. **But both stores require occasional updates:**
- **Google Play** requires apps to target a recent Android version. Roughly once a year Google raises the minimum, and apps that don't update stop showing to new users. Fix: open the project, update Capacitor (`npm install @capacitor/core@latest @capacitor/cli@latest @capacitor/android@latest @capacitor/ios@latest`, plus the three plugins), `npm run sync`, bump the version, rebuild and upload. About 30 minutes, once a year.
- **Apple** occasionally requires apps to be rebuilt with a newer Xcode. Same process.

### Online mode server
Online play uses the free public PeerJS server to connect two phones. It's fine to start with, but nobody guarantees it. For a published game, run your own: on any small server with HTTPS, `npm i peer` then `npx peerjs --port 9000`. Then set it in `src/game.html`:
```js
const PEER_OPTS=window.SS_PEER_OPTS||{host:'peer.yourdomain.com',port:443,secure:true};
```
Players on strict networks (school, office) also need a TURN server, which you add in `PEER_OPTS.config.iceServers`.

---

## Notes
- All teams and players are fictional. Players can rename them in **Teams**. Don't use real player names in your screenshots or store text.
- **Play styles** (Rapid, Power Shot, Finesse, Trickster, Playmaker, Anticipate, Deflector) are set by the original player names in `PS_BY_NAME` in `src/game.html`.
- **Tuning (measured):** pass completion about 97%. Your tackles win the ball 95–98% of the time when you're within lunging range of the man on the ball (the lunge homes in on him; a skill move can still dodge it). Shots on target about 50% in real play (99% for star finishers in open play, about 85% for defenders).
- **Controls:** drag on the left to move (push to the edge to sprint; a wedge on the joystick ring shows your direction), red = shoot or tackle (it glows when you're in shooting range), blue = pass or switch, gold = skill move or press. Buttons ripple when tapped and pop when their job changes. Tap any teammate on the pitch to switch to him.
- **Defending AI:** computer defenders no longer barge into the man on the ball. They jockey goal-side and poke at the ball. A good poke wins it cleanly or knocks it loose; a missed one leaves the defender stumbling, and he steps aside so you go past. Measured with a dribbler running straight at a defender on Easy: defender wins about 1 in 4, more on Normal and Hard (`aiPoke()` in `src/game.html`).
- **Optional test build:** if you put this folder on GitHub, `.github/workflows/android-build.yml` builds a test APK on every push (Actions tab → latest run → Artifacts).

## Progression (what keeps players coming back)
- **Levels and coins:** every match pays XP and coins (more for wins, goals and clean sheets; x1.4 on Hard). Levelling up adds bonus coins.
- **Daily challenges:** 3 new each day (`CHAL` in `src/game.html`), plus a login streak bonus (25 coins a day, up to 175).
- **Locker:** kit designs, balls and pitches (`LOCKER` in `src/game.html`; change prices there).
- **Trophies:** 18 achievements, 100 coins each (`ACH`).
- All progress is saved on the phone (`ss_prof` in local storage). Updates keep it.

## Quality checks run on this version
- 32-point end-to-end test of every mode (including online over a real connection), all passing.
- Random "button-mashing" soak test: 36 full matches, over 300,000 frames, in every mode and difficulty. No crashes, no stuck ball, nobody leaving the pitch, every match finishes.
- Same gameplay at 30, 60 and 120 frames per second (slow phones run the physics in smaller steps).
- Menus checked on iPhone SE, iPhone 13, Pixel 7, Galaxy S9+ and iPad Mini, upright and sideways: nothing cut off or off-screen.
- Android: the phone's "font size" setting can't break the layout (text zoom is locked to 100%). Notches and camera holes are handled by Capacitor's safe-area support.
- iPhone: the page doesn't rubber-band when you swipe.
- New players start on Easy, and the game suggests Normal after their first wins.

## Themes and music
- **Settings → Theme:** Dark (default) or Bright. The bright theme is the `body.light` block in the CSS of `src/game.html`; change its colours there.
- **Settings → Music:** the menu music is an original loop generated live in code (`MUSIC`, `MCH` chords, `MLD` melody in `src/game.html`). There are no audio files, so there are no licensing worries. It fades out when a match starts and back in on the menus.
- **Settings → Sound effects:** kicks, whistles and the crowd, separate from the music.

## Version 1.0.0: cups, real players, voice
- **32 teams:** 16 clubs and 16 nations (`DEFAULT_TEAMS` in `src/game.html`). New teams were added at the end of the list, so saved team edits keep pointing at the right teams.
- **Two cups:** *Star World Cup* (nations) and *Star Club World Cup* (clubs), each saved separately (`ss_cup_nat` / `ss_cup_club`). The names avoid FIFA's "World Cup" trademarks on purpose. The bracket is drawn by `buildBracket()`; the trophy lift is `celebrate()`.
- **Player look:** Settings → Players: *Real* (top-down footballers with running legs, arms, kit and hair) or *Classic* discs. Drawn by `drawFig()`.
- **Commentary voice:** off by default (captions always show); players can turn it on in Settings → Commentary voice. Saves from older versions are switched off once (`SET.mig2`). In the Android/iOS app it uses `@capacitor-community/text-to-speech` (the phone's own voice engine); in a browser it uses the Web Speech API. That plugin is officially built for Capacitor 8. If Android Studio ever shows a build error that mentions `text-to-speech`, run `npm uninstall @capacitor-community/text-to-speech && npm run sync`. The game keeps working, just without the spoken voice on Android.
- **Referee Mode lobby poster:** the "New: Referee mode" card, controlled by `SHOW_SOON` near the top of the script (set it to `false` to hide the card; the mode stays in the menu). It advertises a mode that is already in the game, so it doesn't break Apple's "coming soon" rule.
- **Slow phones:** the game measures its own frame rate during a match and switches to a lower drawing resolution automatically if it can't keep up.

## Manager Mode
- Pick a club; it joins a league with 7 other clubs, 7 matchdays (`mgrNewSeason()` in `src/game.html`). Progress is saved in `ss_mgr`.
- Before each match: **Shape** (1-2-2 attack, 2-1-2 balanced, 3-1-1 defend; `FORMS`), **Mentality** and **Pressing**. These really change how the team plays: where players stand, how often they shoot, how many chase the ball.
- During the match the players play on their own. The touchline bar changes tactics live, **Shout** (twice a match) gives a short speed boost, and **1x/2x/3x** speeds the match up. The opponent changes its tactics too when it's losing or winning late on.
- **Quick sim** plays the match instantly. The board sets a target based on the club's strength; winning the league earns the "Gaffer of the year" trophy and a trophy lift.

## Animations and look
- **Kicks:** every pass and shot has a wind-up, strike and follow-through; the other arm goes out for balance, and hard shots leave a white swoosh behind the boot. About one player in five is left-footed.
- **Slide tackles:** lead leg out, trailing leg bent, a hand down behind; grass and dirt spray from the boot and a scuff mark fades on the turf.
- **Keepers** dive full stretch towards the ball, gloves first, whether they save it or not.
- **Goals:** the net bulges where the ball hit and wobbles back; the scorer spreads his arms and wheels away.
- **Ball height:** hard shots and long balls rise off the grass (the ball grows and its shadow drops away), then bounce.
- **Replays** now show the kicks, slides and dives too, and players run in replays instead of gliding.
- **Resolution:** drawn at up to 2.5x the screen's pixels; if a phone averages under about 51 fps it steps down to 2x, then 1.5x, after about two seconds. The camera glide is timed by the clock, so it moves at the same speed on 60 Hz and 120 Hz screens.
- **Lobby:** floodlight beams sweep the stadium, camera flashes pop in the crowd and dust drifts in the light (`menuFx()`).
- **Loading screen:** floodlight beams, pitch markings and a logo that springs in.

## Close camera
- The pitch is drawn zoomed in and fills the screen, and the camera follows the ball (`camApply()` / `camZoom()` in `src/game.html`): about 580 units of pitch width fill a portrait screen, and about 470 units of pitch height fill a landscape one. The pitch runs under the touch buttons; the camera keeps the ball and the goals in the clear area between them. In landscape the grass carries on to the screen edges (and around iPhone notches), so there's no blank band beside the pitch.
- Small arrows in the team colour at the edge of the screen point to your own players who are out of view. Settings → Camera → *Full* shows the whole pitch instead.
- The camera stays fixed (whole pitch) for two players on one device, penalties and Manager Mode in landscape, where the tactics panels need the sides.

## Commentary and readability
- When the voice is on, commentary lines are spoken one at a time and the caption shows exactly the line being spoken. Big moments (goals, half time, full time, referee calls) interrupt; ordinary lines wait their turn and stale ones are dropped. Lines now include the score ("That puts Sky City in front", "Full time: …").
- In a browser on iPhone, speech is unlocked by the first tap (Safari requires this).
- Every player has a name tag (shirt number + surname, in the team colour). Settings → Name tags → *Key* shows names only for the man on the ball and the one you control.
- Players, tags, numbers and the ball are drawn at a fixed size on screen, so they stay readable on small phones.
- The ball has a soft glow and, when nobody has it, a pulsing gold ring, so it's always easy to find.
- Players are drawn as top-down footballers with shaded shirts and collars, shorts, socks, boots, swinging arms and several hair styles (`drawFig()`).
- When your goalkeeper has the ball he holds it until you choose (about 5 seconds, then he throws it himself). Two buttons: **THROW** (blue) rolls it out to a teammate, **KICK** (red) boots it upfield. (The old DROP button is gone; its place is now GK RUSH, below.)

## Referee Mode
- You don't control a player: the match plays itself, and every time a real challenge happens the game freezes, shows the replay and the facts (ball first or not, from behind or the side, speed, last man), and you choose **Play on**, **Foul** (it becomes **Penalty** inside the box), **Yellow** or **Red**. Keys 1–4 work on a keyboard.
- Each challenge has one right answer, decided by `refJudge()` in `src/game.html`. Near misses (Foul vs Yellow) score part marks. About 9 calls a match.
- Red cards really send the player off (a team never drops below 3 outfield players). Fouls give free kicks, fouls in the box give penalties.
- At full time you get a grade from A to D, XP and coins, and an A earns the "Respect the ref" trophy.

## Weather
- About 1 match in 3 is played in rain or snow (just the look and the commentary; the ball behaves the same). Settings → Weather → *Clear* turns it off.

## Final polish (this release)
- **Penalties** are now shown from behind the taker, like a TV shot: floodlit stadium, crowd, LED boards, photographers, a goal net that bulges and sways, and jointed players with faces, hair, kits, names and numbers. The taker walks back, runs up, plants and strikes; the keeper sets, guesses and dives (full stretch, parries, catches). The ball can go in off the post, hit the post and stay out, or fly over. After each kick: wheeling celebrations, hands on head, a keeper lying beaten or pumping his fist.
- **Goals in matches:** the ball is caught by the net, the scorer is followed by the camera, team-mates run to him and the other side trudge back before the GOAL banner.
- **Trophy ceremony:** winning a cup or a manager league title plays a night ceremony: the captain lifts the trophy, team-mates jump around him, fireworks, ticker tape, CHAMPIONS on the boards. Tap Continue (or Android Back) to skip.
- **Team shape** (Settings → Team shape, and in the pause menu during a match): *Organised* keeps players in their positions, *Balanced* is the default, *Free* lets them roam and press. It applies to the teams you control in every mode except Manager and Referee, where the manager's own tactics are used.
- **Bigger pitch:** the close camera is zoomed in further, so players and the ball are larger on a phone.
- **Commentator voice picker** (Settings, when the voice is on): the game ranks the phone's voices and puts the most natural ones (neural, "Enhanced", "Premium", "Natural") first with a ★. Excited lines are spoken a little faster and higher, and every line varies slightly, so it sounds less robotic. The game does not copy any real commentator's voice: that would need their permission. For a truly human voice you would need recorded lines from a voice actor; on most phones, downloading an "Enhanced/Premium" voice (iPhone: Settings → Accessibility → Spoken Content → Voices; Android: Settings → Text-to-speech → Google voices) makes a big difference.
- **New app icon and splash screen:** a lit match ball on a floodlit pitch. Master images are in `resources/`; every Android density and the iOS catalogue are already filled in.
- iOS `Info.plist` now declares `ITSAppUsesNonExemptEncryption = false`, so App Store Connect stops asking the export-compliance question on every upload.

## Landscape and smoothness update
- **Smooth camera:** the match camera now glides (a damped spring) instead of jumping when the ball nears the edge of the screen. Sudden camera jumps went from ~265 per 3 matches in landscape to 0, and the ball still never leaves the screen.
- **Turning the phone mid-match:** the joystick now moves to its proper spot when you rotate (before, it could be left off-screen in landscape).
- **Notched phones in landscape:** the pitch is fitted between the notch and the screen edge, so Manager Mode's tactics panels no longer cover the goals.
- **Full time screen in landscape:** two columns (result on the left, stats and buttons on the right) so the buttons are visible without scrolling; pop-up tips move to the top in landscape.
- **Penalties in landscape:** two-player shootouts now fill the screen (they were drawn tiny); the scoreboard shows surnames so nothing is cut off.
- **Referee Mode:** the commentary caption hides while the decision panel is open.
- **Android:** the bottom 200 dp of the left and right screen edges are excluded from the system back gesture, so a thumb sliding in from the edge onto the joystick or buttons no longer pops up the pause menu.
- **Less lag:** the game renders at up to 2x pixel density (was 2.5x; ~36% fewer pixels per frame, no visible difference on a phone), still steps down to 1.5x automatically on slow phones (now also during the trophy ceremony), and turns off the film-grain overlay during play.

## GK Rush
- When an opponent has the ball in your half, the gold button switches from **PRESS** to **GK RUSH** (glove icon). Further up the pitch it stays PRESS, so there are still only three buttons.
- Tap it and your keeper charges off his line at the ball carrier, out of his box if he needs to. He still plays as a keeper:
  - **inside his box** he dives at the striker's feet and gathers the ball in his hands;
  - **outside his box** he can't use his hands, so he smothers it and boots it clear upfield towards the wing.
- A skilful dribbler (or one doing a skill move) can still go round him, and then the goal is open, so pick your moment.
- After a rush he sprints back into his goal. The button needs about 6 seconds to recharge (the dark sweep on the button shows it).
- CPU keepers rush too, when a striker is clean through with no defender left.
