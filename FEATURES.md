# 🕹️ PAC-MAN — Comprehensive Feature & Functionality Report

**Application:** PAC-MAN — by Yasin Ullah
**Type:** Endless arcade game (HTML5 Canvas) shipped as Web App, installable PWA, Android APK and portable Windows EXE
**Platforms:** Android 6.0+, Windows 10/11 (x64), all modern desktop and mobile browsers
**Dedicated to:** Muhib Ullah ❤
**Author:** Yasin Ullah

---

## 📋 Module & Feature Matrix

| 📋 Module & Features | ✨ Key Capabilities | 🔐 Reliability & Access |
|---------------------|-------------------|-------------------|
| **🏠 Main Menu & Navigation**<br>✅ Animated title screen<br>✅ Live high score + best level readout<br>✅ Mode selector (Classic / Blitz / Chill)<br>✅ Play, Resume Run, Continue, Level Select, Records, How to Play, Settings, Credits<br>✅ Dedication panel<br>✅ Silent attract-mode demo AI playing behind the menu | 🎬 Looping ghost-chase animation<br>🏆 Instant view of personal bests<br>⚡ One-tap access to every section<br>🖥️ Same menu on phone, tablet and desktop<br>♾️ Attract demo never interrupts the player | 🔐 Menu-only navigation, no external links<br>👁️ Menu actions never touch a run in progress<br>📱 Scrollable overlay on short screens<br>🧭 Resume button appears only when a valid saved run exists |
| **🎮 Game Modes**<br>✅ **Classic** — full arcade rules<br>✅ **Blitz 2M** — 120-second timer, +20 s per level, −5 s per death<br>✅ **Chill** — unlimited lives, slower ghosts, longer power pellets<br>✅ Mode remembered between sessions<br>✅ Per-mode score tagging (BLZ) | ⏱️ Live countdown badge with red alert under 15 s<br>🔊 Tick sound in the last 10 seconds<br>🧘 Chill mode removes all fail pressure<br>🎯 Clear separation of casual and competitive play | 🔐 Badges and scores disabled in Chill<br>✅ Blitz timer validated before a run can be resumed<br>📋 Mode stored with the run so resume is accurate<br>🚫 No mode switching mid-run |
| **🧩 Procedural Maze Engine**<br>✅ Handcrafted classic maze for Level 1<br>✅ Fresh symmetric maze for every level 2+<br>✅ Randomised depth-first spanning tree<br>✅ ~34% extra loop carving<br>✅ Dead-end elimination (minimum degree 2)<br>✅ Left-half mirroring for perfect symmetry<br>✅ Ghost house and side tunnels preserved<br>✅ BFS reachability verification<br>✅ Guaranteed 4 symmetric power pellets<br>✅ Dot-count safety fallback | 🗺️ Every maze is fully connected — no isolated pockets<br>🚪 No dead ends, so the player can always escape<br>🔁 Deterministic: same level = same maze<br>🎨 Unlimited layouts, never repeats in practice<br>🛡️ Falls back to the classic map if generation is poor | ✅ Reachability proven before play starts<br>✅ Unreachable corridors are sealed automatically<br>✅ Dot minimum enforced (80+)<br>📐 Fixed 28 × 31 grid with tunnel row integrity<br>🧪 Level 1 always identical for fair onboarding |
| **🌌 Level Progression**<br>✅ Endless levels, no final stage<br>✅ New maze + new theme every level<br>✅ Speed, frightened time and Elroy tuned per level<br>✅ Level clear fanfare + maze flash<br>✅ Next-fruit bonus preview<br>✅ Level number and theme name on the READY screen | 📈 Difficulty curve rises smoothly forever<br>🎨 12 named palettes rotating by hue<br>🍒 Fruit preview builds anticipation<br>⚡ Instant transition into the next maze | ✅ Level spec selected from a validated table<br>✅ Level counter can never go below 1<br>📋 Progress saved on every level clear<br>🔁 Deterministic per level for fair comparison |
| **👻 Ghost AI**<br>✅ Blinky — direct chase + Cruise Elroy<br>✅ Pinky — 4 tiles ahead ambush<br>✅ Inky — vector flanking from Blinky<br>✅ Clyde — shy at close range<br>✅ Scatter / chase phase scheduling<br>✅ Forced direction reversal on phase or pellet<br>✅ House release by dot counter + idle timer<br>✅ Tunnel slowdown<br>✅ Frightened random movement<br>✅ Eaten ghosts return as eyes | 🎯 Four genuinely different hunting styles<br>🧠 Learnable, skill-based difficulty<br>🏠 Release rules prevent camping exploits<br>🐢 Tunnels create real escape routes<br>👀 Eyes-only return trip is readable at a glance | 🔐 Per-ghost speed classes prevent unfair bursts<br>✅ All movement collision-checked against walls<br>✅ Ghosts cannot re-enter the house incorrectly<br>📋 Mode timings clamped so the loop never stalls |
| **⚡ Power Pellets & Combos**<br>✅ Four power pellets per maze<br>✅ Ghosts turn blue and reverse<br>✅ Combo scoring 200 → 400 → 800 → 1600<br>✅ Fright timer bar with warning colour<br>✅ Blue aura around Pac-Man while active<br>✅ Combo counter resets on expiry<br>✅ Level-scaled fright duration<br>✅ Difficulty and Chill multipliers | 🌊 Screen-wide tactical swing<br>💰 Huge score potential from chained ghosts<br>⏳ Visible timer removes guesswork<br>🔊 Rising pitch confirms each combo step<br>✨ Particle burst on every ghost eaten | ✅ Duration clamped to a minimum 0.8 s<br>✅ Combo capped at 4 ghosts<br>📋 Fright state cleared reliably on expiry<br>🎯 Ghosts eaten mid-fright cannot kill the player |
| **🍒 Fruit System**<br>✅ 8 fruit types (cherry → key)<br>✅ Two spawns per level (⅓ and ⅔ of dots)<br>✅ Fixed centre spawn tile<br>✅ ~9.5–10.5 s lifetime<br>✅ Blink warning before disappearing<br>✅ Value multiplier every 8-level cycle, capped at 50,000<br>✅ Recent-fruit history in the bottom bar | 🍒 Clear risk/reward detour<br>📈 Growing value rewards long runs<br>⏱️ Visual blink prevents missed pickups<br>🏅 Feeds the Sweet Tooth badge<br>🖼️ Emoji rendering, no image assets | ✅ Spawn flags prevent duplicate fruit<br>✅ Only one fruit active at a time<br>✅ Pickup requires proximity on both axes<br>📋 Fruit counts tracked per run and per career |
| **🏆 Scoring & Extra Lives**<br>✅ Dot 10 / pellet 50<br>✅ Ghost chain 200–1600<br>✅ Fruit 100–5,000+ (scaling)<br>✅ Extra life every 10,000 points (max 9)<br>✅ Floating score popups<br>✅ Live HUD update<br>✅ High score updates instantly<br>✅ NEW HIGH SCORE notification | 💯 Simple, readable scoring ladder<br>❤️ Extra lives extend good runs<br>🎉 Celebratory popup on extra life<br>📊 Instant feedback on every action<br>🔝 Best score persists across sessions | ✅ Extra lives Classic-only and capped<br>✅ Score sanity-checked on save/load<br>📋 Scores stored as numbers only<br>🛡️ Malformed score entries filtered out |
| **🕹️ Controls & Input**<br>✅ Tap-to-move (tap a direction, no pad needed)<br>✅ Touch swipe (3 sensitivity levels)<br>✅ On-screen D-pad (3 positions)<br>✅ Arrow keys + WASD<br>✅ P / Esc pause, M mute, F fullscreen, R restart<br>✅ Enter / Space contextual confirm<br>✅ USB/Bluetooth gamepad support<br>✅ Mouse-drag steering<br>✅ Auto-pause on blur, tab switch, minimise<br>✅ Responsive canvas re-scaling | 📱 Playable one-handed on a phone<br>⌨️ Full keyboard-only operation<br>🎮 Console-style gamepad play<br>🖱️ Desktop drag alternative<br>🔄 Works in portrait and landscape | ✅ Input ignored for blocked directions<br>✅ Buffered next-turn keeps controls responsive<br>✅ Swipe threshold prevents accidental turns<br>🚫 Input disabled during READY and overlays<br>⏸️ Automatic pause protects the player |
| **🧠 Smart Turn Buffering**<br>✅ Pre-registered next direction<br>✅ Instant 90° turn within a tolerance window<br>✅ Instant 180° reversal<br>✅ Wall-block handling without sticking<br>✅ Tunnel wrap-around consistency | 🎯 Precise cornering like the arcade original<br>⚡ No lost inputs at high speed<br>🧭 Reversals respond instantly<br>🌀 Seamless tunnel transitions | ✅ Turn commits only on legal tiles<br>✅ Position snapped to grid to avoid drift<br>📐 Collision tested against the live grid |
| **🖥️ HUD & Canvas Rendering**<br>✅ 1UP score, high score, level/seed label<br>✅ Remaining-life icons<br>✅ Maze-clear progress bar<br>✅ Blitz countdown badge<br>✅ Fright timer bar<br>✅ Fullscreen, mute and pause buttons<br>✅ Pre-rendered glowing maze layer<br>✅ Animated Pac-Man and ghosts<br>✅ Particles, popups, screen shake<br>✅ Tunnel duplicate sprites<br>✅ High-DPI up to 3× | 🎨 Neon arcade aesthetic<br>⚡ Smooth 60/120 Hz rendering<br>📱 Crisp on retina and AMOLED screens<br>🌈 Theme-matched palette every level<br>👀 Readable status at a glance | ✅ Delta-time clamped (max 50 ms) so lag cannot teleport entities<br>✅ Off-screen canvas cached per level<br>📋 Timers and bars updated only when values change<br>🧹 Particle pool capped at 140 |
| **🔊 Audio Engine**<br>✅ Web Audio synthesised SFX (no files)<br>✅ Alternating waka chomp<br>✅ Pellet sweep, combo-pitched ghost eat<br>✅ Fruit arpeggio, extra-life jingle<br>✅ Badge, level-clear, game-over themes<br>✅ Blitz countdown tick<br>✅ Dynamic siren (dots, fright, eyes)<br>✅ Master mute + volume + siren toggle<br>✅ Audio unlocked by first gesture | 🎵 Full arcade soundtrack from zero assets<br>📉 Siren tightens as the maze empties<br>🔇 Independent siren switch for quiet play<br>🎚️ 0–100 volume slider<br>⚡ Zero download weight | ✅ Audio init guarded against browser policy<br>✅ Auto-resume on suspended context<br>✅ Oscillators stopped after playback<br>📋 Volume persisted and clamped |
| **📊 Records, Stats & Badges**<br>✅ Top-10 score table with names<br>✅ Level or BLZ tag per entry<br>✅ Name memory for next time<br>✅ Career stats: games, time, dots, ghosts, fruits, best combo, perfect levels, best level<br>✅ 8 unlockable badges<br>✅ Badge counter (n / 8)<br>✅ Two-tap score reset | 🏅 Long-term progression and goals<br>👨‍👩‍👧 Family/friend leaderboard on one device<br>💾 Permanent across sessions<br>🔔 Toast notification on each unlock | 🔐 Badges disabled in Chill<br>✅ Name sanitised and length-limited<br>✅ Table always sorted and capped at 10<br>✅ Only finite numeric scores stored<br>📝 Reset requires deliberate confirmation |
| **📈 Career Statistics**<br>✅ Games played<br>✅ Best level<br>✅ Total play time (mm:ss)<br>✅ Lifetime dots<br>✅ Lifetime ghosts<br>✅ Best ghost combo<br>✅ Lifetime fruits<br>✅ Perfect (deathless) levels | 📊 Concrete sense of improvement<br>⏱️ Tracks actual play duration<br>🎯 Rewards mastery, not just time<br>🔄 Updates live after every run | ✅ Counters ignore Chill runs<br>✅ Values validated and defaulted on load<br>📋 Saved after every meaningful event |
| **💾 Save & Resume**<br>✅ Automatic save on pause, death, level clear, blur, unload<br>✅ Resume button with level and score<br>✅ Full maze state preserved<br>✅ Score, lives, dots, timers, fruit flags restored<br>✅ Works in all three modes<br>✅ Cleared on game over or new game | 🔁 Never lose progress when called away<br>📱 Perfect for short mobile sessions<br>⚡ One tap to continue exactly where you stopped<br>🧩 Complex state restored faithfully | 🔐 Saved data fully validated before use<br>✅ Invalid or corrupt saves discarded safely<br>✅ Lives clamped to 1–9<br>✅ Grid dimensions verified (31 × 28)<br>✅ Blitz time must be positive |
| **⏸️ Pause & Game Over Flows**<br>✅ Pause overlay with run summary<br>✅ Resume, Restart, Sound, CRT, Save & Menu<br>✅ Pause via button, key, D-pad, gamepad, blur<br>✅ Game over screen with full run breakdown<br>✅ New-high-score banner<br>✅ Name entry when qualifying<br>✅ Play Again / Main Menu | 📋 Everything important on one screen<br>🎛️ Tweak sound and CRT without leaving<br>🏁 Clear end-of-run closure<br>🌟 Celebration of personal bests | ✅ Pause only from valid play states<br>✅ Game over shown exactly once per run<br>✅ Name saved once per run<br>✅ Auto-pause on every focus loss |
| **🎚️ Settings Panel**<br>✅ Sound on/off<br>✅ Siren on/off<br>✅ Volume slider 0–100<br>✅ D-pad on/off<br>✅ D-pad position (centre/left/right)<br>✅ Swipe sensitivity (low/med/high)<br>✅ Difficulty (easy/normal/hard/turbo)<br>✅ CRT filter<br>✅ Screen shake<br>✅ Vibration<br>✅ Reset all data (two-tap) | 🎛️ Deep personalisation in one panel<br>📱 Thumb-friendly D-pad placement<br>🌙 Quiet mode for night play<br>♿ Shake/CRT off for comfort<br>🔄 Every change applied instantly | ✅ Values validated on load and defaulted if unknown<br>✅ Volume clamped 0–1<br>✅ Settings never wiped by data reset<br>📋 Saved on every change |
| **📲 Level Select & Custom Seeds**<br>✅ Grid of unlocked mazes<br>✅ 24 per page with PREV/NEXT<br>✅ Theme name + fruit icon per card<br>✅ Custom code input (12 chars)<br>✅ Random code generator<br>✅ Shareable deterministic mazes<br>✅ Continue at best level | 🔁 Replay favourite layouts<br>🧑‍🤝‍🧑 Challenge a friend with the same maze<br>🎲 Instant random challenge<br>🎨 Visual preview of each theme | ✅ Only reached levels are selectable<br>✅ Custom codes cannot unlock levels<br>✅ Code normalised to uppercase and trimmed<br>✅ Empty code auto-generates a seed |
| **🏅 Achievements (8 Badges)**<br>✅ Ghost Buster — first ghost<br>✅ Quad Chomp — 4 ghosts, one pellet<br>✅ Maze Explorer — level 3<br>✅ Endless Runner — level 5<br>✅ High Roller — 10,000 points<br>✅ Arcade Legend — 25,000 points<br>✅ Untouchable — deathless level<br>✅ Sweet Tooth — 4 fruits in one game | 🎯 Goals for every skill level<br>🔔 Toast + fanfare on unlock<br>🖼️ Grid with earned/unearned styling<br>📊 Progress counter<br>💾 Permanent once earned | 🔐 Blocked entirely in Chill mode<br>✅ Each badge unlocked at most once<br>✅ Timestamp recorded per badge<br>📋 Saved immediately on unlock |
| **🌐 Offline / PWA**<br>✅ Installable on Android, iOS and desktop<br>✅ Web app manifest with 8 icon sizes<br>✅ Service worker precache<br>✅ Stale-while-revalidate for scripts/styles<br>✅ Cache-first images (30 days, 60 entries)<br>✅ Offline fallback page<br>✅ Versioned auto-update with single reload<br>✅ Full-screen standalone launch | ✈️ Plays with no connection<br>📲 App-like icon and splash experience<br>🔄 Updates silently in the background<br>⚡ Fast repeat launches from cache<br>💾 No app-store install required | 🔐 HTTPS-scoped worker<br>✅ Version file drives cache busting<br>✅ Safe offline document fallback<br>📋 Precached asset list includes game, icons and manifest |
| **🤖 Android Build**<br>✅ Capacitor 6 wrapper (`com.yasinullah.pacman`)<br>✅ Immersive sticky full-screen patch<br>✅ Signed APK with committed keystore<br>✅ CI build on every relevant push<br>✅ Optional secret-based custom signing<br>✅ 100% offline runtime<br>✅ Works on Android 6.0 and newer (recommended) | 📦 Installable APK artifact per build<br>🔁 Same signing key enables in-place updates<br>🖥️ True full-screen, no browser chrome<br>⚡ Native launch speed<br>📴 No network access used during play | 🔐 Signed release build<br>✅ Keystore fallback and secret override<br>✅ Pinned dependency versions<br>📋 Build reproducible via GitHub Actions<br>🚀 Version code/name auto-increment per build and result published to the “latest” release |
| **💻 Windows Desktop Build**<br>✅ Electron 31 portable EXE<br>✅ Custom privileged `app://` scheme<br>✅ Sandboxed renderer, no Node integration<br>✅ Context isolation enabled<br>✅ Navigation and new-window blocking<br>✅ Full-screen, menu-free launch<br>✅ Stable origin so saves persist<br>✅ x64 portable, no installer | 🖥️ Desktop-native full-screen play<br>💼 Runs from a USB stick<br>🔒 No network access at all<br>💾 Same localStorage behaviour as the browser<br>⚡ Instant start | 🔐 Path traversal blocked (403)<br>🔐 Only `app://` navigation allowed<br>✅ MIME types mapped explicitly<br>📋 External links denied |
| **🧱 Local Data & Privacy**<br>✅ Namespaced local storage (`pmyu_`)<br>✅ 7 stored keys (settings, scores, hi, maxLevel, career, savedRun, lastName)<br>✅ No account, no cloud, no sync<br>✅ No analytics, no ads, no trackers<br>✅ No camera/mic/location/contacts | 🔒 Data never leaves the device<br>🚫 Zero network calls during play<br>👨‍👩‍👧 Safe for children<br>💾 Instant read/write, works offline<br>🧹 Full wipe available in settings | 🔐 JSON parse guarded with fallbacks<br>✅ Type and range validation on every load<br>✅ Corrupt entries replaced with defaults<br>📋 Reset flows require confirmation |
| **♿ Accessibility & Responsiveness**<br>✅ ARIA labels on all icon buttons<br>✅ Dialog roles on overlays<br>✅ `aria-live` toast announcements<br>✅ Full keyboard navigation<br>✅ Touch targets sized for thumbs<br>✅ Safe-area insets for notches<br>✅ Fluid layout to 640 px then full width<br>✅ Landscape compact D-pad<br>✅ Large pixel typography<br>✅ Motion, shake and CRT can be disabled | 📱 Comfortable on small and large phones<br>🖥️ Scales up cleanly on desktop<br>⌨️ No mouse required<br>👀 High contrast neon palette<br>🔇 Silent play supported<br>🤲 One-handed D-pad option | ✅ Focus states and labelled controls<br>✅ Reduced visual load when effects are off<br>📐 No clipped UI on notched devices<br>🔄 Re-layout on resize and rotation |
| **⚡ Performance & Reliability**<br>✅ Single-file zero-dependency game<br>✅ Off-screen maze caching<br>✅ Capped particle count<br>✅ Delta-time clamped loop<br>✅ Only-on-change DOM updates<br>✅ ResizeObserver + orientation handling<br>✅ Failure-safe resume validation<br>✅ Graceful audio fallbacks | 🚀 Instant load, no framework overhead<br>📉 Stable frame rate on low-end phones<br>🔋 Low battery impact<br>🔁 Consistent speed at 60/120 Hz<br>🛡️ No crash on corrupt save data | ✅ All storage access wrapped in try/catch<br>✅ Audio context state checked before use<br>✅ Unsupported gamepad/fullscreen handled silently<br>📋 Predictable behaviour after tab switches |

---

## 🎯 Complete Scoring Reference

| Item | Points | Notes |
|---|---|---|
| Dot | 10 | Tiny stall for chomp rhythm |
| Power pellet | 50 | Starts fright mode |
| 1st ghost | 200 | Per pellet |
| 2nd ghost | 400 | Same pellet |
| 3rd ghost | 800 | Same pellet |
| 4th ghost | 1,600 | Same pellet |
| 🍒 Cherry | 100 | Cycle 1 |
| 🍓 Strawberry | 300 | Cycle 1 |
| 🍊 Orange | 500 | Cycle 1 |
| 🍎 Apple | 700 | Cycle 1 |
| 🍈 Melon | 1,000 | Cycle 1 |
| 🚀 Rocket | 2,000 | Cycle 1 |
| 🔔 Bell | 3,000 | Cycle 1 |
| 🔑 Key | 5,000 | Cycle 1 |
| Extra life | — | Every 10,000 points, Classic only, max 9 |

---

## 🎛️ Mode, Difficulty & Tuning Matrix

| Setting | Values | Effect |
|---|---|---|
| Mode | Classic / Blitz 2M / Chill | Run rules and record eligibility |
| Difficulty | Easy / Normal / Hard / Turbo | Ghost speed 0.86× → 1.18×, fright 1.4× → 0.55×, lives 5 / 3 / 2 / 2 |
| Swipe | Low / Med / High | 28 px / 16 px / 10 px threshold |
| D-pad | On / Off | On-screen directional control |
| D-pad position | Centre / Left / Right | Thumb placement |
| CRT | On / Off | Scanline + vignette overlay |
| Shake | On / Off | Impact feedback |
| Vibration | On / Off | Haptic pulse |
| Sound | On / Off | All SFX |
| Siren | On / Off | Background drone only |
| Volume | 0–100 | Master level |

---

## 🏆 System Highlights

| 🌟 Category | 🎯 Key Achievements |
|------------|-------------------|
| **♾️ Endless Content** | Procedurally generated, always-solvable mazes with no final level and 12 rotating colour themes |
| **🧠 Authentic AI** | Four distinct ghost personalities with scatter/chase scheduling, Elroy acceleration, house release rules and tunnel slowdown |
| **📱 Cross-Platform** | One codebase delivers web, PWA, signed Android APK and portable Windows EXE |
| **📴 Offline First** | Fully playable with no connection, no server and no account in every distribution format |
| **🔒 Privacy** | Zero network calls, zero ads, zero trackers; all data stays on the device |
| **🎨 Presentation** | Neon canvas rendering, synthesised audio, particle effects, screen shake and optional CRT filter |
| **🏅 Progression** | Top-10 leaderboard, eight badges, eight career statistics and per-level unlocking |
| **🎮 Control Flexibility** | Swipe, D-pad, keyboard, mouse drag and gamepad, with automatic pause protection |
| **💾 Resilience** | Validated save/resume, corrupt-data fallbacks and clamped timers |
| **♿ Accessibility** | Labelled controls, keyboard-only play, adjustable motion, sound and control placement |

---

## 🗂️ File Inventory

| File | Purpose |
|---|---|
| `index.html` | Complete game: layout, styling, engine, AI, audio, UI |
| `manifest.json` | PWA identity, icons, display mode, orientation |
| `sw.js` | Workbox service worker: precache, runtime caching, offline fallback |
| `pwa-register.js` | Versioned worker registration and update reload |
| `offline.html` | Offline fallback document |
| `version.json` | Cache-busting version number |
| `icon-72 … icon-512.png` | App icons for every required size |
| `favicon.ico` | Browser tab icon |
| `logo.png` | Master logo used to generate icons |
| `capacitor.config.json` | Android wrapper configuration |
| `package.json` | Capacitor dependencies and Android scripts |
| `desktop/main.js` | Electron entry point with secure `app://` protocol |
| `desktop/package.json` | Portable Windows build configuration |
| `.github/workflows/build.yml` | CI pipeline for signed APK and portable EXE |
| `build pwa … .pyw` | Asset builder: icons, manifest, service worker, version |
| `README.md` | Bilingual (English + Urdu) full documentation |
| `CLIENT-README.md` | Plain-Urdu, non-technical client handbook |
| `FEATURES.md` | This comprehensive feature report |

---

### 👨‍💻 Created By

<div align="center">

**Yasin Ullah**
📱 WhatsApp: 0336-1593533

*Dedicated to Muhib Ullah ❤*

*Building playful, offline-first experiences for Pakistan and beyond*

</div>
