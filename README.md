# LockIn — Study Timer & Digital Focus Studio

**LockIn** (`com.lockin.focus`) is a 100% offline, zero-account Android study timer and digital-wellbeing application built with **Kotlin**, **Jetpack Compose**, and **Material Design 3**—alongside a matching browser-based interactive studio demo (`web-demo/`).

All timers, app limits, feed shields, soundscapes, analytics, and study schedules run strictly on-device with **Room** and **Jetpack DataStore** (no cloud servers, no subscriptions, no telemetry).

---

## Key Features

### Focus Timers & Soundscapes
- **Timer, Pomodoro & Stopwatch Modes:** Countdown focus sprints, automatic focus/break Pomodoro cycles, and open-ended Stopwatch sessions powered by a foreground service (`FocusTimerService`) with persistent shade controls.
- **Session-Scoped App Blocks & Ultra Focus:** Apps selected inside *Start Focus Timer* or *Ultra Focus* lock strictly while a timer is running, keeping daily rules completely independent.
- **Ambient Soundscapes & Custom Chimes:** Built-in procedural focus audio (`Rain`, `Brown Noise`, `Pink Noise`, `Ocean Waves`, `Forest Wind`, `Calm Pad`, `Warm Hum`, `Alpha 10Hz`) and 6 selectable completion chimes.

### 8 On-Device Guards (Blocks & Limits)
- **App Blocker & Daily App Limits:** Real per-app foreground screen-time sync via `UsageStatsManager`, categorized app tray (*Distracting / Others / Productive*), scroll-wheel duration picker, `5m` pre-limit reminders, per-app **No. of emergency uses (0–5/day)**, snooze intervals, and **Strict Mode** lock.
- **Reels, Shorts & Spotlight Blocker:** Accessibility view-ID matching (`AppBlockerAccessibilityService`) blocks Instagram Reels, YouTube Shorts, Snapchat Spotlight, and Facebook Reels while keeping Messages/DMs and Search accessible.
- **YouTube Study Mode:** Restricts YouTube focus viewing to approved study channels while hiding home/Shorts distraction feeds.
- **Browser Study Mode & Website Blocker:** Educational allowlist mode plus domain & adult-content safety blocking across mobile browsers.
- **Night Mode:** Isolated sleep-hour app blocking schedule (`23:00–07:00` customizable) with optional sleep notification muting and Night Strict Mode.
- **Notification Blocker:** Mutes distracting alerts via `NotificationListenerService` while honoring a configurable **Essential App Allowlist** (Phone, Messages, Calendar).

### Onboarding, Daily Quote Brief & Visual Worlds
- **One-Time First-Install & Reinstall Onboarding:** Explains LockIn, restores device snapshots on reinstall, collects daily target via scroll-wheel, and walks through permissions one slide at a time (auto-advancing once granted, with *Skip* on optional permissions).
- **Daily First-Open Quote Splash:** Shows the **Tunnel Focus Aperture** logo and a daily focus quote for 5 seconds once per calendar day on first launch.
- **Insights, Achievements & Local Profile:** Daily/Weekly usage breakdowns, streaks, 10 study achievements, 6 UI languages, Study Guide, FAQ, Privacy Policy, and 4 switchable visual themes (**Living Focus Habitat** default, *Tactile Dieter Hardware*, *High-Contrast Editorial*, and *Electric Waveform Studio*).

---

## Project Structure
- `app/src/main/java/com/lockin/focus/domain/` — Focus models, rule evaluator, streak math, daily quotes (`DailyQuotes`), and share-card codec
- `app/src/main/java/com/lockin/focus/data/` — Room database (`LockInDatabase`), DAOs, DataStore (`UserPreferencesRepository`), and `UsageStatsHelper`
- `app/src/main/java/com/lockin/focus/service/` — `FocusTimerService`, `AppBlockerAccessibilityService`, `NotificationBlockerService`, `BlockOverlayActivity`, `AmbientSoundEngine`, and `ScheduleWorker`
- `app/src/main/java/com/lockin/focus/ui/` — Jetpack Compose screens, onboarding wizard, daily splash, Material 3 themes, and `LockInViewModel`
- `web-demo/` — Zero-dependency interactive Studio simulator (`index.html`, `app.js`, `styles.css`, `server.mjs`)

---

## Build & Run

### Android APK (`minSdk 26` / `targetSdk 35`, JDK 17)
```powershell
.\gradlew.bat assembleRelease --console=plain
```
Install directly over USB Debugging via ADB:
```powershell
adb install -r LockIn-release.apk
```
*(Note: Because LockIn uses `AccessibilityService` and `NotificationListenerService`, Android 13+ requires enabling **App Info → ⋮ → Allow restricted settings** once after sideloading via ADB.)*

### Interactive Web Studio Demo
```powershell
node web-demo/server.mjs
```
Then open `http://127.0.0.1:4173/`.
