# 🕹️ PAC-MAN — by Yasin Ullah

> An endless, procedurally generated PAC-MAN arcade game that runs fully offline in the browser, as an installable app, as an Android APK, and as a portable Windows program.
>
> **Dedicated to Muhib Ullah ❤**

---

## 📑 Table of Contents

**English**
1. [What this app is](#1-what-this-app-is)
2. [Feature highlights](#2-feature-highlights)
3. [Game modes](#3-game-modes)
4. [Difficulty levels](#4-difficulty-levels)
5. [Controls](#5-controls)
6. [Scoring](#6-scoring)
7. [Mazes and levels](#7-mazes-and-levels)
8. [The four ghosts](#8-the-four-ghosts)
9. [Fruit](#9-fruit)
10. [Lives and extra lives](#10-lives-and-extra-lives)
11. [Pause, save and resume](#11-pause-save-and-resume)
12. [Records, career stats and badges](#12-records-career-stats-and-badges)
13. [Settings, explained](#13-settings-explained)
14. [Screens and HUD](#14-screens-and-hud)
15. [Sound and visual effects](#15-sound-and-visual-effects)
16. [Accessibility and responsiveness](#16-accessibility-and-responsiveness)
17. [First run, step by step](#17-first-run-step-by-step)
18. [Strategy guide](#18-strategy-guide)
19. [Technical overview](#19-technical-overview)
20. [Project structure](#20-project-structure)
21. [Run it locally](#21-run-it-locally)
22. [Builds: web, Android, Windows](#22-builds-web-android-windows)
23. [Offline mode and updates](#23-offline-mode-and-updates)
24. [Saved data and reset](#24-saved-data-and-reset)
25. [Supported devices](#25-supported-devices)
26. [Troubleshooting](#26-troubleshooting)
27. [FAQ](#27-faq)
28. [Credits and contact](#28-credits-and-contact)

**اردو**
1. [یہ ایپ کیا ہے](#ur-1)
2. [نمایاں خصوصیات](#ur-2)
3. [کھیل کے تین طریقے](#ur-3)
4. [مشکل کی سطحیں](#ur-4)
5. [کنٹرول](#ur-5)
6. [اسکور کا نظام](#ur-6)
7. [بھول بھلیاں اور لیول](#ur-7)
8. [چار بھوت](#ur-8)
9. [پھل](#ur-9)
10. [زندیں اور اضافی زندگی](#ur-10)
11. [وقفہ، محفوظ اور دوبارہ شروع](#ur-11)
12. [ریکارڈ، اعداد و شمار اور بیجز](#ur-12)
13. [سیٹنگز کی تفصیل](#ur-13)
14. [اسکرینیں اور ہیڈ اپ ڈسپلے](#ur-14)
15. [آواز اور بصری اثرات](#ur-15)
16. [رسائی اور موبائل دوستی](#ur-16)
17. [پہلی بار کھیلنے کا طریقہ](#ur-17)
18. [جیتنے کی حکمت عملی](#ur-18)
19. [تکنیکی جائزہ](#ur-19)
20. [پروجیکٹ کا ڈھانچہ](#ur-20)
21. [اپنے کمپیوٹر پر چلانا](#ur-21)
22. [ویب، اینڈرائیڈ اور ونڈوز بلڈ](#ur-22)
23. [آف لائن موڈ اور اپ ڈیٹ](#ur-23)
24. [محفوظ ڈیٹا اور ری سیٹ](#ur-24)
25. [سپورٹ شدہ ڈیوائسز](#ur-25)
26. [مسائل کا حل](#ur-26)
27. [اکثر پوچھے جانے والے سوالات](#ur-27)
28. [تعارف اور رابطہ](#ur-28)

---

# English

## 1. What this app is

**PAC-MAN — by Yasin Ullah** is a complete arcade game built as a single HTML file. It recreates the feel of the 1980 arcade classic, then goes further: after the handcrafted first maze, **every level is generated on the fly** with its own layout and its own colour theme. Mazes never run out, so the game has no final level and no ending — only your high score.

It runs in three forms from one codebase:

| Form | How it works |
|---|---|
| **Web app** | Open `index.html` in any modern browser — no install, no account, no internet needed |
| **Installable app (PWA)** | "Add to Home Screen" / "Install" on phone or desktop; launches full screen and works offline |
| **Native packages** | Signed **Android APK** (Capacitor) and portable **Windows EXE** (Electron), both 100% offline |

There is **no server, no account, no ads, no analytics and no network request** during play. Everything — settings, scores, badges, an unfinished run — is stored privately on the device.

The game is dedicated to the author's brother, **Muhib Ullah**.

---

## 2. Feature highlights

- **Endless procedural mazes** — a new, always-solvable, fully connected maze every level, generated from a numeric seed.
- **12 rotating colour themes** with matching wall, dot and pellet colours.
- **3 game modes** — Classic, Blitz 2M (2-minute timer) and Chill (no pressure).
- **4 difficulty levels** — Easy, Normal, Hard, Turbo.
- **Authentic ghost AI** — Blinky, Pinky, Inky and Clyde each with their own targeting rule, scatter/chase cycles, "Elroy" speed-up, house release timers and tunnel slowdown.
- **Power pellets with combo scoring** (200 → 400 → 800 → 1600).
- **8 fruits** with values that increase every 8 levels.
- **Extra life every 10,000 points** (Classic mode).
- **Level select** with pageable unlocked levels, plus a **custom maze code** (seed) generator.
- **Save & resume** — an unfinished run survives closing the app.
- **Top-10 high scores**, career statistics and **8 unlockable badges**.
- **Full settings panel** — sound, siren, volume, D-pad, D-pad position, swipe sensitivity, difficulty, CRT filter, shake, vibration.
- **Four input methods** — touch swipe, on-screen D-pad, keyboard, and gamepad (plus mouse drag on desktop).
- **Synthesised audio** — no audio files; every sound is generated live with the Web Audio API, including a siren that reacts to how many dots are left.
- **Responsive layout** for phones, tablets and desktops, with safe-area support for notched screens.
- **Works completely offline** after the first load (service worker precache) and auto-updates when a new version is deployed.

---

## 3. Game modes

Choose a mode on the main menu before pressing **PLAY**.

| Mode | Timer | Lives | Records & badges | Behaviour |
|---|---|---|---|---|
| **CLASSIC** | None | 3 (difficulty-based, max 9) | ✅ Counted | The full arcade experience. Every 10,000 points grants an extra life. |
| **BLITZ 2M** | 120 seconds | Effectively unlimited, but each death costs **5 seconds** | ✅ Counted (shown as `BLZ` in the table) | Race the clock. Clearing a level adds **+20 seconds**. Timer beeps in the last 10 seconds and turns red under 15 seconds. When time reaches zero the run ends. |
| **CHILL** | None | ♾️ Unlimited | ❌ Not counted (no scores, no badges, no career stats) | Ghosts move ~18% slower, power pellets last 35% longer, and death simply restarts the level. Ideal for children, learning the maze, or relaxing. |

Notes:
- The mode is remembered between sessions.
- Badges are intentionally disabled in Chill so the achievement list stays meaningful.
- Blitz and Chill show a text label instead of life icons in the bottom bar.

---

## 4. Difficulty levels

Set in **Settings → DIFFICULTY** (cycles through the four options).

| Difficulty | Ghost speed | Power-pellet duration | Starting lives |
|---|---|---|---|
| **EASY** | 0.86× | 1.4× longer | 5 |
| **NORMAL** | 1.00× | Standard | 3 |
| **HARD** | 1.08× | 0.7× | 2 |
| **TURBO** | 1.18× | 0.55× | 2 |

Difficulty affects the *whole* run and is saved with your settings. Changing it does not affect a run already in progress until the next game.

---

## 5. Controls

### Touch (phone / tablet)
- **Tap** anywhere on the side of Pac-Man you want him to turn — a quick tap is enough, no pad needed.
- **Swipe** anywhere on the maze to turn. Sensitivity is adjustable (Low 28 px, Medium 16 px, High 10 px).
- **On-screen D-pad** — tap or slide a finger across it; the centre button pauses. Can be switched off, and can sit in the centre, left or right.
- Tap **⏸** in the top bar to pause, **🔊** to mute, **⛶** for full screen.

### Keyboard (desktop)
| Key | Action |
|---|---|
| **Arrow keys** or **W A S D** | Move |
| **P** or **Esc** | Pause / resume (Esc also backs out of sub-menus) |
| **M** | Mute / unmute |
| **F** | Full screen |
| **R** | Restart (only while paused or on the Game Over screen) |
| **Enter** or **Space** | Start from the menu, play again after Game Over, resume when paused |

### Gamepad
- D-pad or left stick to move, **Start** to pause, **A / ✕** to start, resume or play again.

### Mouse
- Drag on the maze in the direction you want to go.

### Automatic behaviour
- The game **auto-pauses** when you switch tabs, minimise the window, or the app loses focus, so you never lose a life while away.
- The layout re-scales instantly on rotation or window resize.

---

## 6. Scoring

| Item | Points |
|---|---|
| Dot | **10** |
| Power pellet | **50** |
| 1st ghost (one pellet) | **200** |
| 2nd ghost in the same pellet | **400** |
| 3rd ghost | **800** |
| 4th ghost | **1600** |
| 🍒 Cherry | 100 |
| 🍓 Strawberry | 300 |
| 🍊 Orange | 500 |
| 🍎 Apple | 700 |
| 🍈 Melon | 1,000 |
| 🚀 Rocket | 2,000 |
| 🔔 Bell | 3,000 |
| 🔑 Key | 5,000 |

- Ghost combos reset as soon as the power-pellet effect ends.
- Fruit values **multiply every 8 levels** (cycle 2 = double, cycle 3 = triple…) up to a cap of **50,000**.
- Clearing a level shows the next level's fruit as a bonus preview.
- An **extra life** is awarded at every 10,000 points, up to 9 lives (Classic only).

---

## 7. Mazes and levels

- **Level 1** is the handcrafted 28 × 31 classic maze.
- **Level 2 onward** is generated fresh from the level number:
  - a symmetric lattice is carved with a randomised depth-first search,
  - extra loops are added and **every dead end is removed**, so you are never trapped,
  - the ghost house, side tunnels and Pac-Man start corridor are preserved,
  - a breadth-first search **verifies every corridor is reachable**, and unreachable pockets are sealed,
  - dots are placed on reachable corridors and four symmetric power pellets near the corners.
- The generator is **deterministic**: the same level number always produces the same maze, so a level you like can be replayed.
- **Theme colours** rotate every level through 12 named palettes (ROSE, EMBER, AMBER, LIME, EMERALD, TEAL, CYAN, SKY, AZURE, INDIGO, VIOLET, MAGENTA) and the dot colour is the complementary hue.
- **Level select** shows every unlocked maze as a card with its fruit icon and theme name, 24 per page, with PREV / NEXT paging.
- **Continue** on the main menu starts directly at your best unlocked level.
- **Custom maze code** — type up to 12 characters (or tap 🎲 for a random code) and press **GO** to play a maze built from that code. Codes are shareable: the same code gives the same maze on any device. A custom-code run does not unlock levels.
- Speed ramps up slowly with level: Pac-Man and the ghosts get faster, frightened time shortens, and Blinky's "Elroy" acceleration starts earlier.

---

## 8. The four ghosts

| Ghost | Colour | Behaviour |
|---|---|---|
| **Blinky** | 🔴 Red | Chases Pac-Man's current tile directly. Speeds up ("Cruise Elroy") when few dots remain, even during scatter. |
| **Pinky** | 🩷 Pink | Aims four tiles **ahead** of Pac-Man to cut you off. |
| **Inky** | 🩵 Cyan | Uses Blinky's position to flank you from an unexpected angle. |
| **Clyde** | 🟠 Orange | Chases from far away but becomes shy and retreats to his corner when within about 8 tiles. |

- The ghosts alternate between **scatter** (returning to their home corners) and **chase** phases; the timings change with the level.
- They reverse direction whenever the phase changes or a power pellet is eaten.
- They leave the ghost house based on dot counters and an idle timer, so camping does not keep you safe.
- **Tunnels** on the middle row wrap you around the maze and slow the ghosts down.
- Power pellets turn them blue; eat them in a row for doubled points. Eaten ghosts return to the house as a pair of eyes and come back out.

---

## 9. Fruit

- Appears **twice per level**, at one-third and two-thirds of the dots eaten.
- Sits below the ghost house for roughly **9.5–10.5 seconds**, blinking when it is about to disappear.
- The fruit for a level is fixed, and its value climbs each 8-level cycle.
- The bottom-right of the screen shows a small history of recent fruits so you can see your progress.

---

## 10. Lives and extra lives

- Starting lives depend on difficulty (5 / 3 / 2 / 2).
- The bottom-left shows remaining lives as small Pac-Man icons (Classic).
- One life is lost each time a ghost catches you; the maze keeps the dots you have already eaten.
- **Extra life at every 10,000 points**, maximum 9 (Classic only).
- In Blitz a death costs 5 seconds instead of a life; in Chill there is no life limit.

---

## 11. Pause, save and resume

- Press **⏸**, **P**, **Esc**, the D-pad centre button, or simply leave the app.
- The pause screen shows your mode, level and theme name, score, dots remaining and — in Blitz — time left.
- From there you can **Resume**, **Restart**, toggle **Sound**, toggle **CRT FX**, or **Save & Menu**.
- The current run is saved automatically when you pause, die, clear a level, leave the app, or close the tab.
- On the main menu a **▶ RESUME LVL n (score)** button appears whenever a saved run exists.
- Saved runs are validated on load (maze size, lives, level, mode timer), so corrupted data can never crash the game — it simply starts a new run.
- Starting a new game or reaching Game Over clears the saved run.

---

## 12. Records, career stats and badges

Open **RECORDS & BADGES** from the main menu. Three tabs:

**SCORES** — the top 10 runs with your name (up to 10 characters), level (or `BLZ` for Blitz) and score. If you qualify you are asked for a name at Game Over and it is remembered for next time. `RESET SCORES` requires a second confirming tap.

**STATS** — career totals that persist across sessions:

| Statistic | Meaning |
|---|---|
| Games played | Completed/started Classic and Blitz games |
| Best level | Highest level ever unlocked |
| Total play time | Accumulated time in Classic and Blitz |
| Total dots | Lifetime dots eaten |
| Total ghosts | Lifetime ghosts eaten |
| Best combo | Most ghosts eaten with a single pellet |
| Total fruits | Lifetime fruits collected |
| Perfect levels | Levels cleared without losing a life |

**BADGES** — 8 achievements, with a counter such as `3 / 8 UNLOCKED`:

| Badge | Icon | Requirement |
|---|---|---|
| Ghost Buster | 👻 | Eat your first ghost |
| Quad Chomp | ⚡ | Eat all 4 ghosts on one pellet |
| Maze Explorer | 🗺️ | Reach Level 3 |
| Endless Runner | 🌀 | Reach Level 5 |
| High Roller | 🏆 | Score 10,000+ in one game |
| Arcade Legend | 👑 | Score 25,000+ in one game |
| Untouchable | 💎 | Clear a level without dying |
| Sweet Tooth | 🍒 | Eat 4 fruits in one game |

Badges are permanent and are not earned in Chill mode.

---

## 13. Settings, explained

| Setting | Options | What it does |
|---|---|---|
| **SOUND** | ON / OFF | Master switch for all sound effects. |
| **SIREN SFX** | ON / OFF | The background ghost siren only. Turn off to keep beeps and chomps but drop the drone. |
| **VOLUME** | 0–100 slider | Overall loudness. |
| **D-PAD** | ON / OFF | Show or hide the on-screen directional pad. |
| **D-PAD POS** | CENTER / LEFT / RIGHT | Where the pad sits, handy for large phones and tablets. |
| **SWIPE** | LOW / MED / HIGH | How far a finger must travel before a swipe registers. HIGH = very light touch. |
| **DIFFICULTY** | EASY / NORMAL / HARD / TURBO | Ghost speed, frightened time and starting lives. |
| **CRT FX** | ON / OFF | Adds a retro scanline and vignette overlay. |
| **SHAKE FX** | ON / OFF | Screen shake on ghost deaths and player death. |
| **VIBRATION** | ON / OFF | Short haptic pulses on supported phones. |
| **RESET ALL DATA** | two-tap confirm | Erases scores, high score, unlocked levels, badges, career stats and any saved run. Settings are kept. |

Every setting is saved immediately and restored the next time the app opens.

---

## 14. Screens and HUD

**Top bar** — `1UP` score, `HIGH SCORE`, Blitz countdown badge (Blitz only), full-screen, mute and pause buttons.

**Thin progress line** — how much of the maze you have cleared.

**Play area** — the maze canvas. During a power pellet a blue bar appears at the top and turns red as it runs out; floating score numbers, particles and screen shake provide feedback.

**Bottom bar** — remaining lives, current level (`LVL 12`) or seed code, and recent fruit icons.

**Overlays**
- **Main menu** — title, a looping ghost chase animation, high score and best level, mode buttons, PLAY, RESUME RUN (when available), CONTINUE (best level), LEVEL SELECT, RECORDS & BADGES, HOW TO PLAY, SETTINGS, CREDITS, and the dedication. A silent AI plays the maze behind the menu as an attract screen.
- **How to play** — rules, scoring table, ghost descriptions.
- **Records** — Scores / Stats / Badges tabs.
- **Settings** — the list above.
- **Credits** — author, dedication and a note that it is a fan tribute.
- **Level select** — unlocked mazes, paging, custom seed box.
- **Pause** — run summary and quick actions.
- **Game over** — final score, "NEW HIGH SCORE" flag, run summary, name entry (if you qualify), Play Again, Main Menu.

---

## 15. Sound and visual effects

**Audio** is generated live with the Web Audio API — there are no sound files to download:
- chomping "waka-waka" that alternates pitch,
- a power-pellet sweep,
- rising ghost-eat tones that climb with each combo,
- fruit arpeggio, extra-life jingle, badge fanfare, level-clear fanfare,
- a countdown tick in the last 10 seconds of Blitz,
- a full death spiral and game-over melody,
- and a looping background siren whose pitch and speed rise as the dots run out, switching to a different tone when ghosts are frightened and a high shimmer when only eyes are returning home.

**Visuals** use a pre-rendered neon maze layer with glow, animated Pac-Man mouth, ghost bodies with wavy skirts and direction-aware eyes, tunnel duplicate sprites, floating score popups, particle bursts, white maze flash on level clear and an optional CRT filter.

---

## 16. Accessibility and responsiveness

- Every icon button has an `aria-label`; overlays are marked as dialogs and the score toast is an `aria-live` region.
- Full keyboard play is possible, including starting and restarting without a mouse.
- Layout is fluid up to 640 px wide on phones and expands on desktop; landscape phones get a compact overlay D-pad.
- Safe-area insets keep the HUD clear of notches and rounded corners.
- High-DPI screens are rendered up to 3× pixel density for crisp graphics.
- Colours and large pixel typography keep the game readable at small sizes; the volume, D-pad position, swipe sensitivity and vibration options let each player adapt it.

---

## 17. First run, step by step

1. Open the game (browser, installed app, APK or EXE).
2. The main menu appears with the attract-mode demo playing behind it.
3. Choose a mode — **CLASSIC** for the standard game, **BLITZ 2M** for a 2-minute race, **CHILL** to play without pressure.
4. Optional: open **SETTINGS** and set difficulty, sound and controls to taste.
5. Press **▶ PLAY**.
6. Wait for **READY!** — the level number and theme name are shown.
7. Eat every dot. Use the side tunnels to escape. Grab power pellets to turn the ghosts blue.
8. Collect the fruit when it appears for bonus points.
9. Clear the maze to advance; the next maze is generated instantly.
10. When the run ends, enter your name if you made the top 10, then **PLAY AGAIN** or return to the **MAIN MENU**.

---

## 18. Strategy guide

- **Plan your turn early.** Pac-Man only turns at junctions, so queue the next direction before you reach the corner.
- **Save a power pellet for an emergency.** Eating one when a ghost is about to corner you reverses the situation.
- **Chain the ghosts.** Each ghost in the same frightened window doubles the value: 200 → 400 → 800 → 1600.
- **Use the tunnels.** Ghosts slow down there, and the wrap-around breaks their pursuit.
- **Watch Blinky.** He is the only ghost that can accelerate when the maze is nearly empty; clear the last dots with an escape route in mind.
- **Learn the corners.** Each ghost retreats to its own corner during scatter — that is your breathing room.
- **Do not camp.** Ghosts leave the house on a timer as well as a dot counter.
- **Collect fruit immediately.** It disappears in about 10 seconds and its value grows each cycle.
- **In Blitz, speed beats perfection.** Clearing a level is worth +20 seconds, so finishing quickly extends the run.
- **Use level select to practise.** Replay an unlocked maze to learn its layout, since mazes are deterministic.

---

## 19. Technical overview

- **Single self-contained file** — all HTML, CSS, JavaScript, the pixel font (embedded as base64 WOFF2) and the favicon live inside `index.html`. No build step, no framework, no CDN needed to play.
- **Rendering** — HTML5 Canvas 2D. The maze walls are pre-rendered once per level into an off-screen canvas for performance; entities and effects are drawn each frame.
- **Game loop** — `requestAnimationFrame` with delta-time clamping (max 50 ms per frame) so speed stays consistent on 60 Hz and 120 Hz screens and after tab switches.
- **Maze generator** — seeded FNV-1a hash → Mulberry32 PRNG → symmetric lattice → randomised depth-first spanning tree → loop injection → dead-end elimination → mirroring → ghost-house carving → BFS reachability verification → dot and power-pellet placement.
- **Ghost AI** — four classic targeting functions with scatter/chase scheduling arrays, forced reversals, house release by dot counters, per-ghost speed classes and tunnel slowdown.
- **Audio** — Web Audio oscillators and gain envelopes; a single master gain node applies the volume setting.
- **Persistence** — `localStorage` namespaced with `pmyu_`: `settings`, `scores`, `hi`, `maxLevel`, `career`, `savedRun`, `lastName`.
- **PWA** — `manifest.json` (standalone, portrait, 8 icon sizes), `sw.js` generated with Workbox (precache + stale-while-revalidate for scripts/styles + cache-first images for 30 days + offline fallback), `pwa-register.js` registering a versioned worker from `version.json` and reloading once an update takes control.
- **Android** — Capacitor 6 (`com.yasinullah.pacman`), built in GitHub Actions with Java 17 and a committed self-signed keystore so updates install over the previous version; the app is patched for immersive full-screen.
- **Windows** — Electron 31 with a custom privileged `app://` scheme, sandboxed renderer, no Node integration, blocked navigation and no application menu; packaged as a portable EXE with electron-builder.

---

## 20. Project structure

```
.
├── index.html                  # The entire game (UI, styles, engine, audio)
├── manifest.json               # PWA manifest (name, icons, display mode)
├── sw.js                       # Workbox service worker (offline cache)
├── pwa-register.js             # Registers the service worker, handles updates
├── offline.html                # Fallback page shown when offline
├── version.json                # Cache-busting version for the worker
├── icon-*.png, favicon.ico     # App icons (72–512 px) and tab icon
├── logo.png                    # Source logo used to generate icons
├── capacitor.config.json       # Android wrapper configuration
├── package.json                # Capacitor dependency + Android scripts
├── desktop/
│   ├── main.js                 # Electron main process (secure app:// loader)
│   └── package.json            # Portable EXE build configuration
├── .github/workflows/build.yml # CI: signed APK + portable EXE
└── build pwa ... .pyw          # Utility that regenerates icons, manifest,
                                #   service worker and version.json
```

---

## 21. Run it locally

**Simplest:** double-click `index.html`. The game itself runs fine from `file://`.

**For PWA/offline testing**, serve the folder over HTTP (a service worker will not register on `file://`):

```bash
python -m http.server 8080
# then open http://localhost:8080
```

Other options: `npx serve .` or any static host (GitHub Pages, Netlify, Cloudflare Pages).

---

## 22. Builds: web, Android, Windows

**Web / PWA** — upload the repository as-is to any static host. Over HTTPS the install prompt and offline caching become available. After changing files, re-run the Python builder so `sw.js`, `version.json`, `manifest.json` and the icons are regenerated with fresh hashes; otherwise clients keep the old cached version.

**Android APK** — handled by `.github/workflows/build.yml` on every push that touches the game or config. It installs Capacitor, copies `index.html` into `www/`, adds the Android platform, patches immersive full-screen and cutout mode, auto-increments `versionCode`/`versionName`, builds and signs the APK, uploads it as an artifact, and publishes the result to the `latest` release together with the Windows EXE. To sign with your own key, set the secrets `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_PASSWORD` and `ANDROID_KEY_ALIAS`; the committed keystore is the fallback.

Locally:

```bash
npm install
npm run android:add
npm run android:sync
npx cap open android
```

**Windows EXE**

```bash
cd desktop
npm install
npm start          # run in Electron
npm run dist       # build PAC-MAN-<version>-portable.exe in desktop/dist
```

---

## 23. Offline mode and updates

- On the first visit the service worker pre-caches the game, icons and assets.
- Afterwards the game launches **without any internet connection**; if a page is somehow missing, `offline.html` is shown instead of a browser error.
- `pwa-register.js` asks `version.json` for the current version and registers `sw.js?v=<version>`.
- When a new version is published, the waiting worker is told to activate, then the page reloads once — so players always get the newest build without reinstalling.
- The Android and Windows builds are fully offline by design and never contact a server.

---

## 24. Saved data and reset

Everything is stored locally on the device under the `pmyu_` prefix:

| Key | Contents |
|---|---|
| `pmyu_settings` | Sound, volume, D-pad, swipe, difficulty, CRT, shake, vibration, mode |
| `pmyu_scores` | Top-10 score table |
| `pmyu_hi` | High score |
| `pmyu_maxLevel` | Highest unlocked level |
| `pmyu_career` | Lifetime statistics and earned badges |
| `pmyu_savedRun` | The suspended run (maze, score, lives, level, timers) |
| `pmyu_lastName` | Last name used on the score table |

- **RESET SCORES** clears the table and high score.
- **RESET ALL DATA** clears scores, high score, unlocked levels, badges, career stats and the saved run. Settings are preserved.
- Both buttons require a second tap within 3.5 seconds, so a stray tap cannot wipe anything.
- Clearing browser/site data, uninstalling the app or using a different browser/device starts fresh — there is no cloud sync.

---

## 25. Supported devices

- **Browsers:** current Chrome, Edge, Firefox and Safari (desktop and mobile), plus Chromium-based browsers.
- **Requirements:** HTML5 Canvas 2D, Web Audio, `localStorage`, and ES2020 JavaScript — met by any device from roughly 2019 onward.
- **Android:** 6.0 and newer (recommended) through the APK build.
- **Windows:** 10/11 for the portable EXE (x64).
- Any USB or Bluetooth gamepad recognised by the browser works.
- No camera, microphone, contacts, location or storage permission is requested. Only optional **vibration** and **full-screen** APIs are used.

---

## 26. Troubleshooting

| Problem | Cause and fix |
|---|---|
| No sound | Tap or click once (browsers block audio until a gesture), check **SOUND** and **VOLUME**, and make sure the device is not muted. |
| Saved run disappeared | Starting a new game, Game Over, or **RESET ALL DATA** clears it. Browser site-data clearing also removes it. |
| "NEW HIGH SCORE" but no table entry | Name entry only appears if the score makes the top 10. |
| Level select is short | Only levels you have reached are unlocked. A custom-code run never unlocks levels. |
| Same maze keeps appearing | That is by design — mazes are deterministic per level. Use a custom code for a different one. |
| Swipes feel unresponsive | Set **SWIPE** to HIGH, or use the D-pad. |
| Extra life not awarded | Extra lives are Classic-only and capped at 9. |
| Badges not unlocking | Badges are disabled in Chill mode; also some need a single run (10k/25k, 4 fruits). |
| Game pauses by itself | Auto-pause on tab switch or lost focus — intended behaviour. |
| Old version after an update | Reload once; the worker updates and reloads automatically. If it persists, clear site data. |
| Install button missing | PWA install needs HTTPS (or localhost) and a supporting browser. |
| Controls hidden on desktop | The D-pad defaults to on-screen devices only; enable **D-PAD** in settings if you want it. |
| Screen edges cut off | Use full screen (⛶) or rotate the device; safe-area padding is already applied. |

---

## 27. FAQ

**Is it really endless?** Yes. Levels keep generating after Level 1 and there is no final level.

**Can two players get the same maze?** Yes — use the same custom code. Identical codes always produce identical mazes.

**Do I need an internet connection?** No, not after the first load (web) and never at all for the APK/EXE.

**Is my data uploaded anywhere?** No. Scores and settings stay on the device; the game makes no network calls during play.

**Can I play offline on a plane?** Yes, once the game has been opened online at least once in that browser, or immediately with the installed app/APK/EXE.

**Why did my score not save?** Chill mode is not recorded, and only the top 10 are kept.

**Can I pause with the keyboard?** Yes — P or Esc.

**Does it work on a tablet?** Yes, and the D-pad can be moved left or right for comfortable thumb reach.

**Can I share a level with a friend?** Yes, share the custom code; both devices will build the same maze.

**What is the max number of lives?** 9, in Classic.

**Is there a two-player mode?** No, it is a single-player arcade game.

**Why is the game harder after Level 20?** Ghost speed keeps creeping up and frightened time is already at its minimum.

**Can I turn off the retro scanlines?** Yes — **CRT FX** in settings.

**Are the ghosts random?** Only when frightened. Otherwise each has a fixed, learnable targeting rule.

**Does it collect analytics or show ads?** No ads, no trackers, no accounts.

**Can I change the difficulty mid-run?** No, it applies from the next game.

**Will my progress move to a new phone?** Not automatically — everything is local. Complete the run's high score on the new device, or keep playing on the old one.

---

## 28. Credits and contact

<div align="center">

**Designed & developed by Yasin Ullah**

**Lovingly dedicated to his brother MUHIB ULLAH ❤**

📱 WhatsApp: **0336-1593533**

*"For the brother who always plays along — this maze is yours."*

Graphics, sound, ghost AI and the endless procedural maze engine were built from scratch with HTML5 Canvas and the Web Audio API.

A fan tribute to the 1980 arcade classic **PAC-MAN** by Namco. PAC-MAN and its characters are trademarks of their respective owners; this is a non-commercial tribute.

</div>

---

<div dir="rtl" align="right">

# اردو

> **پیک مین — یاسین اللہ کی طرف سے**
> ایک ایسا آرکیڈ کھیل جس کی بھول بھلیاں کبھی ختم نہیں ہوتیں، جو انٹرنیٹ کے بغیر بھی مکمل چلتا ہے، اور جسے ویب سائٹ، موبائل ایپ، اینڈرائیڈ اے پی کے اور ونڈوز پروگرام کی صورت میں کھیلا جا سکتا ہے۔
>
> **اپنے بھائی محب اللہ کے نام ❤**

<a id="ur-1"></a>

## اردو 1. یہ ایپ کیا ہے

**پیک مین — یاسین اللہ کی طرف سے** ایک مکمل آرکیڈ کھیل ہے جو صرف ایک ہی فائل میں بنایا گیا ہے۔ یہ 1980 کے مشہور آرکیڈ کھیل کا مزہ واپس لاتا ہے، مگر اس سے آگے بڑھ کر: پہلی بھول بھلی کے بعد **ہر نیا لیول خود بخود نیا بنتا ہے**، اپنی الگ شکل اور اپنے الگ رنگوں کے ساتھ۔ بھول بھلیاں کبھی ختم نہیں ہوتیں، اس لیے کھیل کا کوئی آخری لیول نہیں — صرف آپ کا سب سے بڑا اسکور۔

یہ ایک ہی کوڈ سے تین شکلوں میں چلتا ہے:

| شکل | طریقہ |
|---|---|
| **ویب ایپ** | کسی بھی جدید براؤزر میں کھولیں — نہ انسٹال، نہ اکاؤنٹ، نہ انٹرنیٹ |
| **انسٹال ہونے والی ایپ** | موبائل یا کمپیوٹر پر "ہوم اسکرین پر شامل کریں" — پوری اسکرین پر چلتی ہے اور آف لائن کام کرتی ہے |
| **اینڈرائیڈ اور ونڈوز** | سائن شدہ **اے پی کے** (اینڈرائیڈ) اور پورٹیبل **ایگزیکیوٹیبل** (ونڈوز)، دونوں مکمل آف لائن |

کھیلتے وقت **نہ کوئی سرور، نہ اکاؤنٹ، نہ اشتہار، نہ کوئی انٹرنیٹ رابطہ** ہوتا ہے۔ سیٹنگز، اسکور، بیجز اور ادھورا کھیل — سب کچھ صرف آپ کے اپنے ڈیوائس پر محفوظ رہتا ہے۔

یہ کھیل مصنف کے بھائی **محب اللہ** کے نام وقف ہے۔

<a id="ur-2"></a>

## اردو 2. نمایاں خصوصیات

- **کبھی نہ ختم ہونے والی بھول بھلیاں** — ہر لیول پر نیا، مکمل جڑا ہوا اور قابلِ حل بھول بھلی، ایک عددی کوڈ سے بنایا جاتا ہے۔
- **بارہ بدلتے رنگوں کے تھیم** — دیوار، ڈاٹ اور پیلٹ کے رنگ آپس میں میل کھاتے ہیں۔
- **تین طریقے** — کلاسک، بلٹز 2 منٹ (وقت کی دوڑ) اور چِل (بغیر دباؤ)۔
- **چار مشکل کی سطحیں** — آسان، نارمل، مشکل، ٹربو۔
- **اصل جیسا بھوتوں کا دماغ** — بھلنکی، پنکی، اِنکی اور کلائیڈ، ہر ایک کی اپنی چال، شکار اور آرام کے مرحلے، تیز ہونے کا اصول اور گھر سے نکلنے کے اوقات۔
- **طاقتور گولیوں سے دوگنا اسکور** (200 → 400 → 800 → 1600)۔
- **آٹھ پھل** جن کی قیمت ہر آٹھ لیول بعد بڑھتی ہے۔
- **ہر 10,000 پوائنٹس پر ایک اضافی زندگی** (کلاسک میں)۔
- **لیول منتخب کرنے کی سہولت** اور **اپنی بھول بھلی بنانے کا کوڈ**۔
- **کھیل محفوظ اور دوبارہ شروع** — ایپ بند کرنے پر بھی ادھورا کھیل بچا رہتا ہے۔
- **ٹاپ 10 اسکور**، زندگی بھر کے اعداد و شمار اور **آٹھ بیجز**۔
- **مکمل سیٹنگز** — آواز، سائرن، والیوم، ڈی پڈ، ڈی پڈ کی جگہ، سوائپ کی حساسیت، مشکل، سی آر ٹی فلٹر، ہلنا، وائبریشن۔
- **چار طرح کے کنٹرول** — انگلی سے سوائپ، اسکرین پر ڈی پڈ، کی بورڈ اور گیم پیڈ۔
- **خود بننے والی آوازیں** — کوئی آواز کی فائل نہیں؛ ہر آواز موقع پر بنتی ہے، اور سائرن بتاتا ہے کہ کتنے ڈاٹ باقی ہیں۔
- **ہر اسکرین پر درست نظر آنے والا ڈیزائن** — موبائل، ٹیبلٹ اور کمپیوٹر، نوچ والی اسکرینوں کا بھی خیال۔
- **مکمل آف لائن** — پہلی بار کھلنے کے بعد انٹرنیٹ کی ضرورت نہیں، اور نئی تبدیلی خود بخود آ جاتی ہے۔

<a id="ur-3"></a>

## اردو 3. کھیل کے تین طریقے

مین مینو پر **PLAY** دبانے سے پہلے طریقہ چنیں۔

| طریقہ | وقت | زندیں | ریکارڈ اور بیجز | طریقۂ کار |
|---|---|---|---|---|
| **کلاسک** | کوئی حد نہیں | مشکل کے مطابق 3 (زیادہ سے زیادہ 9) | ✅ شمار ہوتا ہے | اصلی آرکیڈ تجربہ۔ ہر 10,000 پوائنٹس پر اضافی زندگی۔ |
| **بلٹز 2 منٹ** | 120 سیکنڈ | زندگی کی حد نہیں، مگر ہر موت پر **5 سیکنڈ** کٹتے ہیں | ✅ شمار ہوتا ہے (ٹیبل میں `BLZ`) | وقت سے مقابلہ۔ لیول مکمل کرنے پر **20 سیکنڈ اضافے**۔ آخری 10 سیکنڈ میں ٹک کی آواز، 15 سیکنڈ سے کم پر سرخ رنگ۔ وقت ختم = کھیل ختم۔ |
| **چِل** | کوئی حد نہیں | ♾️ لامحدود | ❌ شمار نہیں ہوتا | بھوت تقریباً 18% سست، طاقتور گولی کا اثر 35% زیادہ، اور موت پر لیول دوبارہ شروع۔ بچوں، سیکھنے اور آرام کے لیے بہترین۔ |

نوٹ:
- منتخب طریقہ اگلی بار بھی یاد رہتا ہے۔
- چِل میں بیجز جان بوجھ کر بند ہیں تاکہ کامیابیوں کی قدر برقرار رہے۔
- بلٹز اور چِل میں زندیوں کی جگہ عبارت لکھی آتی ہے۔

<a id="ur-4"></a>

## اردو 4. مشکل کی سطحیں

**سیٹنگز → DIFFICULTY** میں تبدیل کریں (چاروں اختیارات میں گھومتا رہے گا)۔

| سطح | بھوتوں کی رفتار | طاقتور گولی کا دورانیہ | شروع میں زندیں |
|---|---|---|---|
| **آسان** | 0.86 گنا | 1.4 گنا زیادہ | 5 |
| **نارمل** | 1 گنا | معمول | 3 |
| **مشکل** | 1.08 گنا | 0.7 گنا | 2 |
| **ٹربو** | 1.18 گنا | 0.55 گنا | 2 |

مشکل پورے کھیل پر اثر ڈالتی ہے اور محفوظ رہتی ہے۔ کھیل کے درمیان تبدیل کرنے سے چل رہا کھیل نہیں بدلتا؛ اگلے کھیل سے لاگو ہوتی ہے۔

<a id="ur-5"></a>

## اردو 5. کنٹرول

### موبائل اور ٹیبلٹ
- بھول بھلی پر کہیں بھی **سوائپ** کریں۔ حساسیت کم (28 پکسل)، درمیانہ (16) یا زیادہ (10) رکھی جا سکتی ہے۔
- **اسکرین پر ڈی پڈ** — انگلی رکھ کر گھمائیں؛ درمیانی بٹن وقفے کے لیے ہے۔ اسے بند بھی کیا جا سکتا ہے اور درمیان، بائیں یا دائیں رکھا جا سکتا ہے۔
- اوپر کے بار میں **⏸** وقفہ، **🔊** خاموش، **⛶** پوری اسکرین۔

### کمپیوٹر (کی بورڈ)
| کلید | کام |
|---|---|
| **تیر کے نشانات** یا **W A S D** | حرکت |
| **P** یا **Esc** | وقفہ / جاری |
| **M** | آواز بند / چالو |
| **F** | پوری اسکرین |
| **R** | دوبارہ شروع (صرف وقفے یا گیم اوور پر) |
| **Enter** یا **Space** | مینو سے شروع، گیم اوور پر دوبارہ کھیل، وقفے پر جاری |

### گیم پیڈ
- ڈی پڈ یا بائیں اسٹک سے حرکت، **Start** سے وقفہ، **A** سے شروع/جاری/دوبارہ کھیل۔

### ماؤس
- بھول بھلی پر ماؤس گھسیٹ کر سمت بتائیں۔

### خود بخود سلوک
- دوسری ٹیب پر جانے، ونڈو چھوٹی کرنے یا ایپ سے باہر جانے پر کھیل **خود رک جاتا ہے**، تاکہ آپ کی زندگی ضائع نہ ہو۔
- اسکرین گھمانے یا ونڈو بدلنے پر ترتیب فوراً درست ہو جاتی ہے۔

<a id="ur-6"></a>

## اردو 6. اسکور کا نظام

| چیز | پوائنٹس |
|---|---|
| ڈاٹ | **10** |
| طاقتور گولی | **50** |
| پہلا بھوت | **200** |
| اسی گولی پر دوسرا بھوت | **400** |
| تیسرا بھوت | **800** |
| چوتھا بھوت | **1600** |
| 🍒 چیری | 100 |
| 🍓 اسٹرابیری | 300 |
| 🍊 مالٹا | 500 |
| 🍎 سیب | 700 |
| 🍈 خربوزہ | 1,000 |
| 🚀 راکٹ | 2,000 |
| 🔔 گھنٹی | 3,000 |
| 🔑 چابی | 5,000 |

- طاقتور گولی کا اثر ختم ہوتے ہی بھوتوں کا سلسلہ صفر ہو جاتا ہے۔
- پھلوں کی قیمت **ہر آٹھ لیول بعد کئی گنا** بڑھتی ہے (دوسرا دور = دوگنا، تیسرا = تین گنا…) اور زیادہ سے زیادہ **50,000** تک۔
- لیول مکمل ہونے پر اگلے لیول کا پھل بونس کے طور پر دکھایا جاتا ہے۔
- **ہر 10,000 پوائنٹس پر اضافی زندگی**، زیادہ سے زیادہ 9 (صرف کلاسک)۔

<a id="ur-7"></a>

## اردو 7. بھول بھلیاں اور لیول

- **لیول 1** ہاتھ سے بنائی گئی اصل 28 × 31 بھول بھلی ہے۔
- **لیول 2 سے آگے** لیول نمبر سے نئی بھول بھلی بنتی ہے:
  - بائیں آدھے حصے میں جالی بنائی جاتی ہے اور اس میں راستے کھودے جاتے ہیں،
  - اضافی راستے (لوپ) جوڑے جاتے ہیں اور **ہر بند گلی ختم** کی جاتی ہے، تاکہ آپ کبھی پھنس نہ جائیں،
  - بھوتوں کا گھر، دونوں طرف کی سرنگیں اور پیک مین کی شروعاتی جگہ محفوظ رکھی جاتی ہے،
  - ایک مکمل تلاش سے **یقینی بنایا جاتا ہے کہ ہر راستہ پہنچ میں ہے**، اور بند حصے بند کر دیے جاتے ہیں،
  - پھر راستوں پر ڈاٹ اور چاروں کونوں کے قریب چار طاقتور گولیاں رکھی جاتی ہیں۔
- یہ نظام **مقرر** ہے: ایک ہی لیول نمبر ہمیشہ وہی بھول بھلی بناتا ہے، اس لیے پسندیدہ لیول دوبارہ کھیلا جا سکتا ہے۔
- **رنگ** ہر لیول پر بارہ تھیموں (ROSE، EMBER، AMBER، LIME، EMERALD، TEAL، CYAN، SKY، AZURE، INDIGO، VIOLET، MAGENTA) میں بدلتے ہیں، اور ڈاٹ کا رنگ الٹا (مخالف) ہوتا ہے۔
- **لیول منتخب کریں** میں ہر کھلا لیول ایک کارڈ کی صورت میں نظر آتا ہے، ایک صفحے پر 24، آگے پیچھے کے بٹنوں کے ساتھ۔
- مینو کا **CONTINUE** بٹن سیدھا آپ کے سب سے اونچے کھلے لیول سے شروع کرتا ہے۔
- **اپنی بھول بھلی کا کوڈ** — 12 حروف تک لکھیں (یا 🎲 دبا کر کوئی کوڈ لیں) اور **GO** دبائیں۔ ایک ہی کوڈ کسی بھی ڈیوائس پر وہی بھول بھلی بناتا ہے، اس لیے دوست کو بھیجا جا سکتا ہے۔ کوڈ والا کھیل نئے لیول نہیں کھولتا۔
- لیول بڑھنے کے ساتھ رفتار آہستہ آہستہ بڑھتی ہے: پیک مین اور بھوت تیز ہوتے ہیں، طاقتور گولی کا وقت کم ہوتا ہے، اور بھلنکی کی تیزی جلد شروع ہوتی ہے۔

<a id="ur-8"></a>

## اردو 8. چار بھوت

| بھوت | رنگ | چال |
|---|---|---|
| **بھلنکی** | 🔴 سرخ | سیدھا آپ کے پیچھے آتا ہے۔ ڈاٹ کم ہونے پر اور بھی تیز ہو جاتا ہے۔ |
| **پنکی** | 🩷 گلابی | آپ سے چار خانے آگے کا رخ کرتا ہے تاکہ راستہ روکے۔ |
| **اِنکی** | 🩵 فیروزی | بھلنکی کی جگہ سے حساب لگا کر ایسی طرف سے آتا ہے جہاں آپ توقع نہ کریں۔ |
| **کلائیڈ** | 🟠 نارنجی | دور سے پیچھا کرتا ہے، مگر آٹھ خانے قریب آنے پر شرما کر اپنے کونے میں بھاگ جاتا ہے۔ |

- بھوت **شکار** اور **آرام** کے مرحلوں میں بدلتے رہتے ہیں؛ وقت لیول کے مطابق بدلتا ہے۔
- مرحلہ بدلنے یا طاقتور گولی کھانے پر وہ الٹی سمت مڑ جاتے ہیں۔
- وہ ڈاٹ کی گنتی اور وقت کے مطابق گھر سے نکلتے ہیں، اس لیے ایک جگہ چھپ کر بیٹھنا محفوظ نہیں۔
- **سرنگیں** آپ کو دوسری طرف پہنچاتی ہیں اور بھوتوں کو سست کرتی ہیں۔
- طاقتور گولی پر بھوت نیلے ہو جاتے ہیں؛ لگاتار کھانے پر پوائنٹس دوگنے ہوتے ہیں۔ کھایا گیا بھوت آنکھوں کی صورت گھر لوٹتا ہے اور پھر باہر آتا ہے۔

<a id="ur-9"></a>

## اردو 9. پھل

- ہر لیول میں **دو بار** آتا ہے: ایک تہائی اور دو تہائی ڈاٹ کھانے پر۔
- بھوتوں کے گھر کے نیچے تقریباً **9.5 سے 10.5 سیکنڈ** رہتا ہے اور غائب ہونے سے پہلے جھلملاتا ہے۔
- لیول کا پھل مقرر ہوتا ہے اور ہر آٹھ لیول کے دور میں اس کی قیمت بڑھتی ہے۔
- اسکرین کے نیچے دائیں طرف حالیہ پھلوں کی چھوٹی قطار آپ کی پیش رفت بتاتی ہے۔

<a id="ur-10"></a>

## اردو 10. زندیں اور اضافی زندگی

- شروع کی زندیں مشکل کے مطابق: 5 / 3 / 2 / 2۔
- نیچے بائیں طرف باقی زندیں چھوٹے پیک مین نشانوں کی صورت دکھائی دیتی ہیں (کلاسک)۔
- بھوت پکڑے تو ایک زندگی جاتی ہے، مگر کھائے ہوئے ڈاٹ برقرار رہتے ہیں۔
- **ہر 10,000 پوائنٹس پر اضافی زندگی**، زیادہ سے زیادہ 9 (صرف کلاسک)۔
- بلٹز میں زندگی کی جگہ 5 سیکنڈ کٹتے ہیں؛ چِل میں زندگی کی کوئی حد نہیں۔

<a id="ur-11"></a>

## اردو 11. وقفہ، محفوظ اور دوبارہ شروع

- **⏸**، **P**، **Esc**، ڈی پڈ کا درمیانی بٹن، یا ایپ سے باہر جانے پر کھیل رک جاتا ہے۔
- وقفے کی اسکرین پر طریقہ، لیول اور تھیم، اسکور، باقی ڈاٹ اور بلٹز میں باقی وقت نظر آتا ہے۔
- وہاں سے **جاری رکھیں**، **دوبارہ شروع**، **آواز**، **سی آر ٹی** یا **محفوظ کر کے مینو** منتخب کیا جا سکتا ہے۔
- کھیل خود بخود محفوظ ہوتا ہے: وقفے پر، موت پر، لیول مکمل ہونے پر، ایپ سے باہر جانے پر اور ٹیب بند کرنے پر۔
- مینو پر **▶ RESUME LVL n (اسکور)** بٹن ظاہر ہو جاتا ہے جب کوئی محفوظ کھیل موجود ہو۔
- محفوظ کھیل کھولنے سے پہلے جانچا جاتا ہے (بھول بھلی کا سائز، زندیں، لیول، وقت)، اس لیے خراب ڈیٹا کھیل کو خراب نہیں کر سکتا — بس نیا کھیل شروع ہو جاتا ہے۔
- نیا کھیل شروع کرنے یا گیم اوور پر محفوظ کھیل مٹ جاتا ہے۔

<a id="ur-12"></a>

## اردو 12. ریکارڈ، اعداد و شمار اور بیجز

مینو سے **RECORDS & BADGES** کھولیں۔ تین حصے:

**اسکور** — بہترین دس کھیل، آپ کے نام (10 حروف تک)، لیول (یا بلٹز کے لیے `BLZ`) اور اسکور کے ساتھ۔ اگر آپ فہرست میں آئیں تو گیم اوور پر نام پوچھا جاتا ہے اور اگلی بار یاد رہتا ہے۔ `RESET SCORES` کے لیے دوبارہ دبانا ضروری ہے۔

**اعداد و شمار** — زندگی بھر کے مجموعے جو محفوظ رہتے ہیں:

| شمار | مطلب |
|---|---|
| کھیلے گئے کھیل | شروع کیے گئے کلاسک اور بلٹز کھیل |
| بہترین لیول | اب تک کھلا سب سے اونچا لیول |
| کل کھیل کا وقت | کلاسک اور بلٹز میں گزارا گیا وقت |
| کل ڈاٹ | زندگی بھر کھائے گئے ڈاٹ |
| کل بھوت | زندگی بھر کھائے گئے بھوت |
| بہترین سلسلہ | ایک گولی پر سب سے زیادہ بھوت |
| کل پھل | زندگی بھر جمع کیے گئے پھل |
| بے عیب لیول | بغیر زندگی گنوائے مکمل کیے گئے لیول |

**بیجز** — آٹھ کامیابیاں، گنتی کے ساتھ جیسے `3 / 8 UNLOCKED`:

| بیج | نشان | شرط |
|---|---|---|
| بھوت باز | 👻 | پہلا بھوت کھائیں |
| چوگنا چوم | ⚡ | ایک گولی پر چاروں بھوت کھائیں |
| بھول بھلی کا کھوجی | 🗺️ | لیول 3 تک پہنچیں |
| نہ ختم ہونے والا دوڑا | 🌀 | لیول 5 تک پہنچیں |
| بڑا کھلاڑی | 🏆 | ایک کھیل میں 10,000 سے زیادہ |
| آرکیڈ لیجنڈ | 👑 | ایک کھیل میں 25,000 سے زیادہ |
| ناقابلِ شکست | 💎 | بغیر مرے لیول مکمل کریں |
| میٹھا دانت | 🍒 | ایک کھیل میں چار پھل کھائیں |

بیجز مستقل ہیں اور چِل میں نہیں ملتے۔

<a id="ur-13"></a>

## اردو 13. سیٹنگز کی تفصیل

| سیٹنگ | اختیارات | کام |
|---|---|---|
| **آواز** | آن / آف | تمام آوازوں کا مرکزی سوئچ |
| **سائرن** | آن / آف | صرف پس منظر کا سائرن بند کرتا ہے، باقی آوازیں چلتی رہتی ہیں |
| **والیوم** | 0 سے 100 | کل آواز کی سطح |
| **ڈی پڈ** | آن / آف | اسکرین پر ڈی پڈ دکھانا یا چھپانا |
| **ڈی پڈ کی جگہ** | درمیان / بائیں / دائیں | بڑے فون اور ٹیبلٹ کے لیے آسان جگہ |
| **سوائپ** | کم / درمیانہ / زیادہ | انگلی کو کتنا چلنا پڑے گا؛ زیادہ = ہلکا لمس |
| **مشکل** | آسان / نارمل / مشکل / ٹربو | بھوتوں کی رفتار، گولی کا وقت، زندیں |
| **سی آر ٹی** | آن / آف | پرانی اسکرین جیسی لکیریں اور اندھیرا |
| **ہلنا** | آن / آف | بھوت یا موت پر اسکرین کا ہلنا |
| **وائبریشن** | آن / آف | سپورٹ کرنے والے فون پر ہلکا کمپن |
| **سب ڈیٹا مٹائیں** | دو بار تصدیق | اسکور، ہائی اسکور، کھلے لیول، بیجز، اعداد و شمار اور محفوظ کھیل مٹا دیتا ہے؛ سیٹنگز بچی رہتی ہیں |

ہر سیٹنگ فوراً محفوظ ہوتی ہے اور اگلی بار خود بحال ہو جاتی ہے۔

<a id="ur-14"></a>

## اردو 14. اسکرینیں اور ہیڈ اپ ڈسپلے

**اوپر کا بار** — `1UP` اسکور، ہائی اسکور، بلٹز کا وقت، پوری اسکرین، خاموشی اور وقفہ کے بٹن۔

**پتلی لکیر** — کتنی بھول بھلی صاف ہو چکی ہے۔

**کھیل کا میدان** — بھول بھلی۔ طاقتور گولی کے دوران اوپر نیلی لکیر آتی ہے جو ختم ہونے پر سرخ ہو جاتی ہے؛ اڑتے اسکور، چھوٹے ذرات اور اسکرین کا ہلنا جواب دیتے ہیں۔

**نیچے کا بار** — باقی زندیں، موجودہ لیول (`LVL 12`) یا کوڈ، اور حالیہ پھل۔

**اسکرینیں**
- **مین مینو** — نام، بھوتوں کا دوڑتا ہوا منظر، ہائی اسکور اور بہترین لیول، طریقے، PLAY، RESUME RUN، CONTINUE، LEVEL SELECT، RECORDS، HOW TO PLAY، SETTINGS، CREDITS اور نام کا پیغام۔ پس منظر میں ایک خاموش خودکار کھیل چلتا رہتا ہے۔
- **کیسے کھیلیں** — اصول، اسکور کی فہرست، بھوتوں کی تفصیل۔
- **ریکارڈ** — اسکور / اعداد و شمار / بیجز۔
- **سیٹنگز** — اوپر دی گئی فہرست۔
- **کریڈٹس** — مصنف، نام اور خراجِ تحسین کا نوٹ۔
- **لیول منتخب کریں** — کھلے لیول، صفحے بدلنا، کوڈ لکھنے کی جگہ۔
- **وقفہ** — کھیل کا خلاصہ اور فوری کام۔
- **گیم اوور** — حتمی اسکور، "نیا ہائی اسکور"، خلاصہ، نام لکھنے کی جگہ (اگر فہرست میں آئیں)، دوبارہ کھیل، مین مینو۔

<a id="ur-15"></a>

## اردو 15. آواز اور بصری اثرات

**آوازیں** موقع پر بنتی ہیں — کوئی آواز کی فائل ڈاؤن لوڈ نہیں ہوتی:
- چبانے کی "واکا واکا" جو سروں میں بدلتی ہے،
- طاقتور گولی کی آواز،
- بھوت کھانے پر ہر بار اونچی ہوتی آواز،
- پھل، اضافی زندگی، بیج، لیول مکمل ہونے کی آوازیں،
- بلٹز کے آخری 10 سیکنڈ کی ٹک،
- موت کی مکمل آواز اور گیم اوور کی دھن،
- اور پس منظر کا سائرن جو ڈاٹ کم ہونے پر تیز ہوتا ہے، بھوت ڈرنے پر بدلتا ہے اور آنکھوں کے لوٹنے پر الگ آواز دیتا ہے۔

**بصری** — چمکتی نیون دیواریں، پیک مین کا کھلتا منہ، لہراتے دامن والے بھوت، سرنگ میں دہرائی گئی شکلیں، اڑتے پوائنٹس، ذرات، لیول مکمل ہونے پر سفید جھلک اور اختیاری سی آر ٹی فلٹر۔

<a id="ur-16"></a>

## اردو 16. رسائی اور موبائل دوستی

- ہر بٹن کا اپنا وضاحتی نام ہے، اسکرینیں ڈائیلاگ کے طور پر نشان زد ہیں، اور اسکور کی اطلاع خود پڑھی جا سکتی ہے۔
- کی بورڈ سے پورا کھیل کھیلا جا سکتا ہے، یہاں تک کہ شروع کرنا اور دوبارہ شروع کرنا بھی۔
- ترتیب موبائل پر 640 پکسل تک اور کمپیوٹر پر پوری چوڑائی میں پھیلتی ہے؛ Landscape فون پر ڈی پڈ اوپر آ جاتا ہے۔
- نوچ اور گول کونوں کے لیے محفوظ جگہ کا خیال رکھا گیا ہے۔
- تیز اسکرینوں پر تین گنا تک صفائی سے عکاسی ہوتی ہے۔
- بڑے حروف اور واضح رنگ چھوٹی اسکرین پر بھی پڑھنے میں آسان ہیں؛ والیوم، ڈی پڈ کی جگہ، سوائپ اور وائبریشن ہر کھلاڑی کے مطابق ڈھالی جا سکتی ہیں۔

<a id="ur-17"></a>

## اردو 17. پہلی بار کھیلنے کا طریقہ

1. کھیل کھولیں (براؤزر، انسٹال شدہ ایپ، اے پی کے یا ایگزیکیوٹیبل)۔
2. مین مینو آتا ہے، پیچھے خودکار کھیل چل رہا ہوتا ہے۔
3. طریقہ چنیں — **کلاسک** عام کھیل، **بلٹز 2 منٹ** وقت کی دوڑ، **چِل** بغیر دباؤ۔
4. چاہیں تو **سیٹنگز** کھول کر مشکل، آواز اور کنٹرول اپنی مرضی سے رکھیں۔
5. **▶ PLAY** دبائیں۔
6. **READY!** کا انتظار کریں — لیول نمبر اور تھیم کا نام دکھایا جاتا ہے۔
7. سارے ڈاٹ کھائیں۔ طرف کی سرنگوں سے بچیں۔ طاقتور گولی سے بھوت نیلے کریں۔
8. پھل آنے پر فوراً کھائیں۔
9. بھول بھلی صاف کریں تو اگلا لیول فوراً بن جاتا ہے۔
10. کھیل ختم ہونے پر اگر ٹاپ 10 میں آئیں تو نام لکھیں، پھر **دوبارہ کھیلیں** یا **مین مینو**۔

<a id="ur-18"></a>

## اردو 18. جیتنے کی حکمت عملی

- **موڑ پہلے سوچیں۔** پیک مین صرف چوراہوں پر مڑتا ہے، اس لیے اگلی سمت پہلے بتا دیں۔
- **طاقتور گولی بچا کر رکھیں۔** جب بھوت گھیر رہا ہو تو یہی صورتحال پلٹ دیتی ہے۔
- **بھوت لگاتار کھائیں۔** ایک ہی وقت میں 200 → 400 → 800 → 1600۔
- **سرنگ کا فائدہ لیں۔** بھوت وہاں سست ہوتے ہیں اور آپ کا پیچھا ٹوٹ جاتا ہے۔
- **بھلنکی پر نظر رکھیں۔** ڈاٹ ختم ہونے کے قریب وہ تیز ہو جاتا ہے، اس لیے آخری ڈاٹ کے لیے بھاگنے کا راستہ سوچ رکھیں۔
- **کونے یاد رکھیں۔** آرام کے مرحلے میں ہر بھوت اپنے کونے میں جاتا ہے — یہی سانس لینے کا وقت ہے۔
- **ایک جگہ نہ ٹھہریں۔** بھوت ڈاٹ کے ساتھ ساتھ وقت پر بھی گھر سے نکلتے ہیں۔
- **پھل فوراً لیں۔** تقریباً 10 سیکنڈ میں غائب ہو جاتا ہے اور ہر دور میں قیمتی ہوتا جاتا ہے۔
- **بلٹز میں رفتار اہم ہے۔** لیول مکمل کرنے پر 20 سیکنڈ ملتے ہیں، اس لیے جلدی ختم کرنا کھیل لمبا کرتا ہے۔
- **مشکل لیول کی مشق کریں۔** لیول منتخب کر کے وہی بھول بھلی دوبارہ کھیلیں، کیونکہ شکل مقرر ہوتی ہے۔

<a id="ur-19"></a>

## اردو 19. تکنیکی جائزہ

- **ایک ہی مکمل فائل** — تمام HTML، CSS، JavaScript، پکسل فونٹ اور آئیکن `index.html` کے اندر۔ کھیلنے کے لیے کوئی تنصیب، فریم ورک یا انٹرنیٹ ضروری نہیں۔
- **عکاسی (Rendering)** — HTML5 Canvas۔ دیواریں ہر لیول پر ایک بار الگ تصویر میں بنائی جاتی ہیں تاکہ کھیل ہموار رہے۔
- **کھیل کا نظام** — `requestAnimationFrame` اور وقت کا حساب، تاکہ 60 اور 120 ہرٹز اسکرینوں پر رفتار یکساں رہے۔
- **بھول بھلی بنانے کا نظام** — کوڈ سے عدد → بے ترتیب نمبر بنانے والا → جالی → راستے کھودنا → اضافی راستے → بند گلیاں ختم → آئینہ (دہراؤ) → بھوتوں کا گھر → مکمل تلاش سے جانچ → ڈاٹ اور گولیاں۔
- **بھوتوں کا دماغ** — چار مشہور چالوں کے اصول، شکار/آرام کے اوقات، الٹا مڑنا، گھر سے نکلنے کی گنتی، ہر بھوت کی اپنی رفتار اور سرنگ میں سستی۔
- **آواز** — Web Audio سے بنائی گئی آوازیں؛ ایک مرکزی والیوم۔
- **محفوظ ڈیٹا** — `localStorage` میں `pmyu_` کے ساتھ: `settings`، `scores`، `hi`، `maxLevel`، `career`، `savedRun`، `lastName`۔
- **پی ڈبلیو اے** — `manifest.json`، `sw.js` (Workbox: پہلے سے محفوظ، اسکرپٹ/اسٹائل کے لیے تازہ ترین، تصویروں کے لیے 30 دن کا ذخیرہ، آف لائن متبادل صفحہ)، `pwa-register.js` جو `version.json` سے ورژن لے کر اپ ڈیٹ کرتا ہے۔
- **اینڈرائیڈ** — Capacitor 6 (`com.yasinullah.pacman`)، GitHub Actions میں Java 17 اور شامل سائننگ کی کے ساتھ بنتا ہے، اور پوری اسکرین کے لیے تبدیل کیا جاتا ہے۔
- **ونڈوز** — Electron 31، محفوظ `app://` راستہ، سینڈ باکس، نیٹ ورک نہیں، مینو نہیں؛ پورٹیبل ایگزیکیوٹیبل۔

<a id="ur-20"></a>

## اردو 20. پروجیکٹ کا ڈھانچہ

```
.
├── index.html                  # پورا کھیل (ڈیزائن، انجن، آواز)
├── manifest.json               # ایپ کی شناخت (نام، آئیکن، اسکرین)
├── sw.js                       # آف لائن کیش کا ذمہ دار
├── pwa-register.js             # اپ ڈیٹ کی جانچ
├── offline.html                # آف لائن متبادل صفحہ
├── version.json                # ورژن (اپ ڈیٹ کے لیے)
├── icon-*.png, favicon.ico     # ایپ کے آئیکن (72–512)
├── logo.png                    # اصل لوگو
├── capacitor.config.json       # اینڈرائیڈ ایپ کی ترتیب
├── package.json                # اینڈرائیڈ پیکیج
├── desktop/
│   ├── main.js                 # الیکٹران مین فائل
│   └── package.json            # ونڈوز ایگزیکیوٹیبل کی ترتیب
├── .github/workflows/build.yml # خودکار اے پی کے اور ایگزیکیوٹیبل
└── build pwa ... .pyw          # آئیکن، مینفسٹ، سروس ورکر اور ورژن بنانے والا
```

<a id="ur-21"></a>

## اردو 21. اپنے کمپیوٹر پر چلانا

**سب سے آسان:** `index.html` پر ڈبل کلک کریں۔ کھیل خود `file://` سے چل جاتا ہے۔

**آف لائن/انسٹال کی جانچ کے لیے** فولڈر کو مقامی سرور پر چلائیں (سروس ورکر `file://` پر کام نہیں کرتا):

```bash
python -m http.server 8080
# پھر http://localhost:8080 کھولیں
```

دیگر طریقے: `npx serve .` یا کوئی بھی سٹیٹک ہوسٹنگ (GitHub Pages، Netlify، Cloudflare Pages)۔

<a id="ur-22"></a>

## اردو 22. ویب، اینڈرائیڈ اور ونڈوز بلڈ

**ویب / پی ڈبلیو اے** — پورا فولڈر کسی بھی سٹیٹک ہوسٹ پر اپ لوڈ کر دیں۔ HTTPS پر انسٹال کا بٹن اور آف لائن ذخیرہ فعال ہو جاتا ہے۔ فائلیں بدلنے کے بعد پائتھون بلڈر دوبارہ چلائیں تاکہ `sw.js`، `version.json`، `manifest.json` اور آئیکن نئے ہیش کے ساتھ بنیں؛ ورنہ صارفین کو پرانا محفوظ ورژن ملتا رہے گا۔

**اینڈرائیڈ اے پی کے** — `.github/workflows/build.yml` خود کرتا ہے: Capacitor نصب، `index.html` کو `www/` میں نقل، اینڈرائیڈ پلیٹ فارم شامل، پوری اسکرین اور کٹ آؤٹ کی تبدیلی، ورژن نمبر خودکار اضافہ، بلڈ اور سائن، اے پی کے محفوظ، اور نتیجہ `latest` ریلیز پر ونڈوز ایگزیکیوٹیبل کے ساتھ شائع۔ اپنی چابی استعمال کرنے کے لیے `ANDROID_KEYSTORE_BASE64`، `ANDROID_KEYSTORE_PASSWORD`، `ANDROID_KEY_PASSWORD` اور `ANDROID_KEY_ALIAS` رکھیں؛ شامل چابی متبادل ہے۔

مقامی طور پر:

```bash
npm install
npm run android:add
npm run android:sync
npx cap open android
```

**ونڈوز ایگزیکیوٹیبل**

```bash
cd desktop
npm install
npm start          # الیکٹران میں چلائیں
npm run dist       # desktop/dist میں پورٹیبل ایگزیکیوٹیبل بنائیں
```

<a id="ur-23"></a>

## اردو 23. آف لائن موڈ اور اپ ڈیٹ

- پہلی بار کھولنے پر سروس ورکر کھیل، آئیکن اور فائلیں محفوظ کر لیتا ہے۔
- اس کے بعد کھیل **انٹرنیٹ کے بغیر** کھلتا ہے؛ اگر کوئی صفحہ نہ ملے تو براؤزر کی خرابی کی جگہ `offline.html` دکھایا جاتا ہے۔
- `pwa-register.js` ورژن پوچھ کر نئی سروس ورکر لگاتا ہے۔
- نئی تعمیر آنے پر پرانی ورکر کو ہٹایا جاتا ہے اور صفحہ ایک بار خود لوڈ ہوتا ہے — صارف کو دوبارہ انسٹال کرنے کی ضرورت نہیں۔
- اینڈرائیڈ اور ونڈوز بلڈ شروع ہی سے مکمل آف لائن ہیں اور کسی سرور سے رابطہ نہیں کرتے۔

<a id="ur-24"></a>

## اردو 24. محفوظ ڈیٹا اور ری سیٹ

سب کچھ ڈیوائس پر `pmyu_` کے نام سے محفوظ ہوتا ہے:

| نام | کیا محفوظ ہے |
|---|---|
| `pmyu_settings` | آواز، والیوم، ڈی پڈ، سوائپ، مشکل، سی آر ٹی، ہلنا، وائبریشن، طریقہ |
| `pmyu_scores` | بہترین دس اسکور |
| `pmyu_hi` | ہائی اسکور |
| `pmyu_maxLevel` | سب سے اونچا کھلا لیول |
| `pmyu_career` | زندگی بھر کے اعداد و شمار اور بیجز |
| `pmyu_savedRun` | ادھورا کھیل (بھول بھلی، اسکور، زندیں، لیول، وقت) |
| `pmyu_lastName` | اسکور ٹیبل کا آخری نام |

- **RESET SCORES** صرف اسکور اور ہائی اسکور مٹاتا ہے۔
- **RESET ALL DATA** اسکور، ہائی اسکور، کھلے لیول، بیجز، اعداد و شمار اور محفوظ کھیل مٹا دیتا ہے۔ سیٹنگز بچی رہتی ہیں۔
- دونوں بٹنوں کے لیے 3.5 سیکنڈ کے اندر دوبارہ دبانا ضروری ہے، تاکہ غلطی سے کچھ مٹ نہ جائے۔
- براؤزر کا ڈیٹا صاف کرنے، ایپ ان انسٹال کرنے یا دوسرے ڈیوائس پر کھیلنے سے سب نیا شروع ہوتا ہے — کوئی کلاؤڈ مطابقت نہیں۔

<a id="ur-25"></a>

## اردو 25. سپورٹ شدہ ڈیوائسز

- **براؤزر:** جدید Chrome، Edge، Firefox اور Safari (کمپیوٹر اور موبائل)۔
- **ضروریات:** Canvas 2D، Web Audio، `localStorage` اور ES2020 JavaScript — تقریباً 2019 کے بعد کا کوئی بھی ڈیوائس۔
- **اینڈرائیڈ:** اے پی کے کے ذریعے 6.0 اور اس سے نئی (تجویز کردہ)۔
- **ونڈوز:** پورٹیبل ایگزیکیوٹیبل کے لیے 10/11 (x64)۔
- کوئی بھی USB یا بلوٹوتھ گیم پیڈ جو براؤزر پہچانے، کام کرے گا۔
- کیمرہ، مائیک، رابطے، مقام یا اسٹوریج کی اجازت نہیں مانگی جاتی۔ صرف اختیاری کمپن اور پوری اسکرین استعمال ہوتی ہے۔

<a id="ur-26"></a>

## اردو 26. مسائل کا حل

| مسئلہ | وجہ اور حل |
|---|---|
| آواز نہیں | ایک بار اسکرین چھوڑیں (براؤزر اشارے کے بغیر آواز نہیں دیتے)، **آواز** اور **والیوم** دیکھیں، ڈیوائس خاموش نہ ہو۔ |
| محفوظ کھیل غائب | نیا کھیل شروع کرنے، گیم اوور یا **سب ڈیٹا مٹائیں** سے مٹ جاتا ہے۔ براؤزر ڈیٹا صاف کرنے سے بھی۔ |
| "نیا ہائی اسکور" مگر ٹیبل میں نام نہیں | نام صرف ٹاپ 10 میں آنے پر پوچھا جاتا ہے۔ |
| لیول منتخب میں کم لیول | صرف پہنچے ہوئے لیول کھلتے ہیں۔ کوڈ والا کھیل لیول نہیں کھولتا۔ |
| وہی بھول بھلی بار بار | یہ جان بوجھ کر ہے — ہر لیول مقرر ہے۔ مختلف کے لیے کوڈ استعمال کریں۔ |
| سوائپ سست لگتی ہے | **سوائپ** زیادہ کریں یا ڈی پڈ استعمال کریں۔ |
| اضافی زندگی نہیں ملی | اضافی زندگی صرف کلاسک میں اور 9 تک۔ |
| بیج نہیں کھلا | چِل میں بیجز بند ہیں؛ کچھ ایک ہی کھیل میں چاہیے (10k/25k، چار پھل)۔ |
| کھیل خود رک جاتا ہے | ٹیب بدلنے یا توجہ ہٹنے پر خود وقفہ — یہی درست ہے۔ |
| اپ ڈیٹ کے بعد پرانا ورژن | ایک بار صفحہ لوڈ کریں؛ ورکر خود اپ ڈیٹ کرتا ہے۔ پھر بھی نہ ہو تو ڈیٹا صاف کریں۔ |
| انسٹال کا بٹن نہیں | انسٹال کے لیے HTTPS (یا localhost) اور سپورٹ کرنے والا براؤزر ضروری ہے۔ |
| کمپیوٹر پر ڈی پڈ نہیں | ڈی پڈ صرف ٹچ ڈیوائس پر خود چلتا ہے؛ سیٹنگز میں آن کریں۔ |
| اسکرین کے کنارے کٹ رہے | پوری اسکرین (⛶) یا اسکرین گھمائیں؛ محفوظ جگہ پہلے سے شامل ہے۔ |

<a id="ur-27"></a>

## اردو 27. اکثر پوچھے جانے والے سوالات

**کیا واقعی کبھی ختم نہیں ہوتا؟** ہاں۔ لیول 1 کے بعد بھی بنتے رہتے ہیں، کوئی آخری لیول نہیں۔

**کیا دو کھلاڑیوں کو ایک جیسی بھول بھلی مل سکتی ہے؟** ہاں — وہی کوڈ استعمال کریں۔ ایک جیسا کوڈ، ایک جیسی بھول بھلی۔

**کیا انٹرنیٹ ضروری ہے؟** نہیں۔ ویب میں پہلی بار کھلنے کے بعد نہیں، اور اے پی کے/ایگزیکیوٹیبل میں کبھی نہیں۔

**میرا ڈیٹا کہیں اپ لوڈ ہوتا ہے؟** نہیں۔ اسکور اور سیٹنگز ڈیوائس پر رہتے ہیں؛ کھیلتے وقت کوئی رابطہ نہیں ہوتا۔

**کیا ہوائی جہاز میں کھیل سکتا ہوں؟** ہاں، اگر ایک بار انٹرنیٹ سے کھلا ہو، یا انسٹال شدہ ایپ/اے پی کے/ایگزیکیوٹیبل میں فوراً۔

**میں اسکور محفوظ کیوں نہیں ہوا؟** چِل کا اسکور محفوظ نہیں ہوتا، اور صرف ٹاپ 10 رکھے جاتے ہیں۔

**کی بورڈ سے وقفہ ہو سکتا ہے؟** ہاں — P یا Esc۔

**ٹیبلٹ پر چلے گا؟** ہاں، اور ڈی پڈ بائیں یا دائیں رکھا جا سکتا ہے۔

**کیا میں لیول دوست کو بھیج سکتا ہوں؟** ہاں، کوڈ بھیجیں؛ دونوں ڈیوائس پر وہی بھول بھلی بنے گی۔

**زیادہ سے زیادہ کتنی زندیں؟** کلاسک میں 9۔

**کیا دو کھلاڑیوں کا طریقہ ہے؟** نہیں، یہ اکیلا کھلاڑی کا کھیل ہے۔

**لیول 20 کے بعد مشکل کیوں بڑھتی ہے؟** بھوتوں کی رفتار بڑھتی رہتی ہے اور ڈرنے کا وقت کم سے کم ہو چکا ہوتا ہے۔

**پرانی لکیریں بند ہو سکتی ہیں؟** ہاں — سیٹنگز میں **CRT FX**۔

**بھوت بے ترتیب چلتے ہیں؟** صرف ڈرنے کی حالت میں۔ ورنہ ہر ایک کا مقرر اصول ہے جو سیکھا جا سکتا ہے۔

**کیا اشتہار یا ٹریکنگ ہے؟** نہیں، نہ اشتہار، نہ ٹریکر، نہ اکاؤنٹ۔

**کھیل کے درمیان مشکل بدل سکتی ہے؟** نہیں، اگلے کھیل سے لاگو ہوگی۔

**نئے فون پر میری پیش رفت آئے گی؟** خود بخود نہیں — سب کچھ مقامی ہے۔ نئے ڈیوائس پر نئے سرے سے کھیلیں۔

<a id="ur-28"></a>

## اردو 28. تعارف اور رابطہ

<div align="center">

**ڈیزائن اور تخلیق: یاسین اللہ**

**اپنے بھائی محب اللہ کے نام محبت سے ❤**

📱 واٹس ایپ: **0336-1593533**

*"اس بھائی کے لیے جو ہمیشہ ساتھ کھیلتا ہے — یہ بھول بھلی تمہاری ہے۔"*

گرافکس، آوازیں، بھوتوں کا دماغ اور کبھی نہ ختم ہونے والا بھول بھلی انجن — سب HTML5 Canvas اور Web Audio سے خود بنایا گیا۔

1980 کے آرکیڈ کلاسک **PAC-MAN** (Namco) کے لیے خراجِ تحسین۔ PAC-MAN اور اس کے کردار متعلقہ مالکان کے نشانات ہیں؛ یہ غیر تجارتی خراجِ تحسین ہے۔

</div>

</div>
