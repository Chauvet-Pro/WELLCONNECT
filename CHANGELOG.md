# Changelog

All notable changes to this project will be documented in this file.

---

## [5.0.4] 2026-12-17 Box Firmware Update

> Replaces 5.0.3. Requires WebUI [v5.1.0](firmware/webui_v5.1.0.zip). Back up your project before updating. Works with phone app 5.0.2.

### Fixes

- **Always Starts at Power-On** *(Device)* — The box makes sure its app is set to start every time it powers on, so it can't come up with a dark screen and no Bluetooth.
- **Safe Power-Off** *(Device)* — Turning the box off with the power button now saves recent changes (settings, scenes, updates) first, so nothing is lost.

---

## [5.0.3] 2026-12-17 Box Firmware Update

> Requires WebUI [v5.1.0](firmware/webui_v5.1.0.zip). Back up your project before updating. Works with phone app 5.0.2.

> Boxes still on 5.0.1 or earlier get the Node 26 runtime with this update (about 70 MB), as with 5.0.2.

### New Features

- **Fixture Battery Polling** *(Device)* — The box checks fixture batteries itself, and the Fixtures list updates live.
- **Auto Patch on the Box** *(Device)* — Shows each Auto Patch stage on the box screen, whether started from the phone or the box, with a summary at the end.
- **Update Progress** *(App & Device)* — Firmware updates show download and install progress, and the box restarts itself when done.
- **Themes Chases** *(Device)* — Standalone Live Output adds Themes chases and color wrap.

### Improvements

- **Wi-Fi Updates** *(Device)* — More reliable network scanning, joining, and downloading.
- **Faster, Smoother Box** *(Device)* — Less background work and about 2 seconds faster to start.
- **Bluetooth** *(Device)* — The box advertises again if a phone connects but never talks to it.

### Bug Fixes

- **Full Output** *(Device)* — Now drives amber and UV; effect White is RGB white.
- **LIVE Status** *(Device)* — LIVE is reported correctly in standalone mode.
- **Restore & Revert** *(Device)* — Safer project restore and firmware revert.
- **Charger After Low Battery** *(Device)* — The box starts again when plugged in after a low-battery shutdown.
- **"Restarting..."** *(Device)* — Stays on screen through the reboot.

---

## [5.0.2] 2026-11-02 Box Firmware Update

> Requires WebUI [v5.1.0](firmware/webui_v5.1.0.zip). Back up your project before updating.

> This update installs a new runtime (Node 26) on the box, so the download is larger (about 70 MB) and the first start after updating takes a little longer. Later updates are back to the usual size.

### New Features

- **Standalone Mode** *(Device)* — Run the lights from the box without a phone: Auto Patch, a fixture list with battery levels and Identify, low-battery alerts, and Live Output (master dimmer, full output, color mixer, color presets, effects, scenes, and blackout).
- **Shows on the Box** *(Device)* — Keep up to 8 shows on the box and switch between them from the menu. Works with the current phone app.
- **Info Menu** *(Device)* — Box battery, Bluetooth signal strength, firmware version, and web address.
- **Display Settings** *(Device)* — Screen brightness, sleep timer, and burn-in protection (dims when idle).
- **Button Shortcuts** *(Device)* — Double-tap or hold the knob on the home screen to open Live Output; hold Back to return home.

### Improvements

- **Bluetooth Range & Stability** *(Device)* — Longer range and fewer dropouts. Wi-Fi now stays off except during firmware updates.
- **Firmware Updates** *(Device)* — No more hangs, and clearer error messages.
- **Smoother DMX Output** *(Device)* — Steadier timing and faster scene starts.
- **New Home & Startup Screens** *(Device)* — WELL CONNECT logo, status icons, and menu scroll arrows.

### Bug Fixes

- **Fixture Flicker** *(Device)* — Fixed fixtures blinking on and off.
- **Master Dimmer** *(App & Device)* — The master dimmer now works on a static color.
- **Always On Display** *(Device)* — The screen no longer turns off when set to Always On.

---

## [5.0.1] 2026-10-26 Box Firmware Update

> Requires WebUI [v5.1.0](firmware/webui_v5.1.0.zip). Back up your project before updating.

### Improvements

- **Auto Patch & Discovery** *(Device)* — Staged discovery with progress, more reliable patching, and stability fixes for large rigs.

### Bug Fixes

- **New Show Keeps Box Settings** *(Device)* — Starting a new show no longer clears the Bluetooth PIN, outputs, network, box name, or D-Fi settings.

---

## [5.0.0] 2026-10-07 Box Firmware Update

> Requires WebUI [v5.1.0](firmware/webui_v5.1.0.zip). Back up your project before updating.

### New Features

- **Auto Patch** *(App & Device)* — Finds compatible fixtures and sets each one's mode and DMX address for individual control.
- **Battery Monitor** *(App & Device)* — Battery levels and low-battery alerts in the Scenes view. Long-press a fixture to identify it.
- **New Scene Effects** *(App & Device)*
  - **Pairs Fade** — Alternating fixtures fade between two colors. Adjustable duration and fade time.
  - **Generic Dimmer** — Brightness effect for dimmer-only and single-color fixtures.
- **Scene Crossfade (X-Fade)** *(App & Device)* — Fade smoothly between scenes, up to 30 seconds.

### Improvements

- **Project Import & Restore** *(Device)* — Imports apply DMX addresses and modes; restores bring back fixture links.
- **Fixture Info Menu** *(Device)* — View linked fixture details under Linking.
- **Radio Reset** *(App & Device)* — Reset the wireless radio from the app or box Settings.
- **Faster Scene Starts** *(Device)* — Up to 1.5 seconds faster.
- **Smoother DMX Output** *(Device)* — No more stutter while the box is busy.
- **Battery Fixtures** *(Device)* — More reliable responses from fixtures like WELL FIT X.
- **App Sync on Startup** *(App & Device)* — More reliable right after power-on.

### Bug Fixes

- **Large Rigs** *(Device)* — Fixed out-of-memory crashes with many fixtures.

---

## [4.1.10] 2026-03-30 Box Firmware Update

### New Features

- **Custom Chase Effect** *(App)* — Design custom chase sequences with multiple color positions, speed, spread, and direction controls.
- **Auto Program Effect** *(App)* — Automated lighting effects with less manual setup. Blue glow indicates active fixtures.
- **Favorite Colors** *(App)* — Save up to 12 colors for quick access from the color picker. Saved per project.
- **Freedom Profiles** *(App)* — Added Freedom series fixture profile support.
- **Scene Recording & Playback** *(App & Device)* — Record live DMX at 44 fps with Normal, Loop, and Delay modes. Manage recordings from app, device menu, or Web UI. Recorded scenes are clearly marked and non-editable in the app.
- **REST API** *(Device)* — Local API server on port 3002 for scenes, dimmer, status, and recorded scene control. Off by default; local network only.
- **Web UI** *(Device)* — Redesigned browser-based control panel with scene control, firmware updates, API docs, and time zone settings. Auto-detects product branding.
- **sACN Improvements** *(Device)* — Improved sending/receiving with 40 Hz rate limiting and hot reconfiguration.
- **Facebook Community & Spain Contact** *(App)* — Direct link to the Facebook User Group and Spain contact info in Help.

### Improvements

- **Bluetooth Stability** *(App & Device)* — Device auto-configures connection parameters on first boot. App fixes stale commands on reconnect, duplicate listeners, and Bluetooth queue flooding during color picking.
- **Smarter Profile Selection** *(App)* — WDMX/D-Fi toggle auto-matches the selected profile type.
- **Group Deletion Protection** *(App)* — Can't delete groups used in saved scenes. New options menu for groups.
- **Scene Naming** *(App)* — Limited to 20 characters with auto-focus and cleaner UI.
- **Scene Start Throttle** *(App)* — Cooldown prevents accidental double-taps.
- **Faster Pop-Ups & Better Android Keyboard** *(App)* — Instant modals; proper keyboard resize on Android.
- **Fixture Shape Glow Effects** *(App)* — All shapes support white/blue glow halos.
- **Branding Update** *(App)* — "WELL CONNECT" renamed to "CONNECT Box" throughout.
- **On-Screen Display** *(Device)* — Home screen shows current scene; factory reset renamed "Delete Data & Restart"; recording status indicators added.
- **Network & Connectivity** *(Device)* — Fixed subnet mask alias bug, added Art-Net broadcast IP config, async DMX alias setup.
- **Reliability** *(Device)* — Improved shutdown handling, Art-Net stability, and general crash resilience.
- **Settings Migration & Time Sync** *(Device)* — Auto-migrates settings on update; clock syncs over network.
- **Updated Fixture Library** *(App & Device)* — Profiles updated to v2.2.7.

### Bug Fixes

- **Amber & UV Channel Data** *(App)* — All seven color channels (RGBWAUD) now saved correctly.
- **Scene Recording Sync** *(App)* — Local recordings protected during CONNECT Box sync.
- **YouTube Tutorials & Offline Banner** *(App)* — Video playback and banner sizing fixed.
- **Scene Start Timing & Auto Program Blocking** *(App)* — Scheduling and mode-lock bugs resolved.
- **Recorder Settings** *(Device)* — Duration/mode changes now apply correctly.
- **Scene Playback Display** *(Device)* — OLED now shows the correct playing scene.
- **Network & Boot Fixes** *(Device)* — Alias reconfiguration and DMX boot blocking resolved.
- **General Crash Fixes** *(Device)* — Multiple stability issues resolved.

### Platform & Compatibility *(App)*

- Android 15+ support (16KB memory pages), locked dependency versions, updated iOS & Android builds.

### Easter Egg *(Device)*

- A hidden mini-game in the Web UI. Can you find it?
