# Roadmap

## Current Version: v0.2.0

The following features are already built:

- ESP32 firmware: animated OLED avatar (6 states, 8 accessories, face params), LED, buzzer, servo support, task list overlay, notification badges, WiFi/mDNS, NVS config, HTTP OTA
- Rust management server: 25+ API routes, SQLite, device poller, mDNS discovery, OTA deploy, diagnostics
- React frontend: 11 pages (dashboard, device detail with 5 tabs, avatar editor, animation editor, OTA, discovery, integrations, settings, logs, diagnostics, store)
- Hook system: Claude Code integration with server/direct routing modes
- Docker Compose deployment

---

## Phase 1: Polish & Stability

- [x] Servo control UI
- [x] LED color editor — Per-state RGB color picker in the personality tab, push to device
- [x] Custom animation playback on device
- [x] Notification persistence — Store notification sources/webhook configs in SQLite
- [x] Auto-discovery on startup — Server scans mDNS on boot and registers new devices automatically
- [x] Connection resilience — Exponential backoff on poller failures, WiFi reconnect improvements
- [x] Status log pruning — Configurable retention period, auto-cleanup old entries
- [x] Error toasts in frontend

## Phase 2: Gamification & Analytics

- [x] XP & Leveling system — Earn XP per tool use, completed task, successful build
- [x] Usage tracking database — Tables for tool_uses, sessions, and achievements
- [x] Activity feed — Real-time log of hook events with tool icons and timestamps
- [x] Analytics dashboard — Charts for tools per day, active hours, state distribution
- [x] Streak tracker — Daily coding streak counter
- [x] Achievement badges — 17 badges including Night Owl, Speed Demon, Century, and more
- [x] Leaderboard — Compare XP and streaks across devices
- [x] OLED level display — Show current level and XP bar on idle screen

## Phase 3: Sensors & Automation

- [x] Sensor framework — GPIO input abstraction: digital, analog, I2C
- [x] Sensor config UI — Frontend page to configure sensors
- [x] Trigger engine — IF-THIS-THEN-THAT rules stored in SQLite
- [x] Rule editor UI — Visual rule builder with live preview
- [x] Sensor data logging — Time-series graphs on frontend
- [x] Physical button support — Configurable GPIO button actions
- [x] Presence detection — PIR/ultrasonic sensor: sleep avatar when away
- [x] Ambient light — Auto-adjust LED brightness based on room light

## Phase 3.5: Community Plugin Store & Asset Sharing

- [x] Community plugin registry — SQLite-backed catalog for user-submitted plugins
- [x] Plugin publishing, installation tracking, and ratings
- [x] Shared asset library — Community-uploaded avatars, animations, screensavers
- [ ] Plugin sandboxing — Run plugins in isolated contexts with permission scoping
- [x] Verified publishers — Badge system for trusted community authors

## Phase 4: Multi-Device & Collaboration

- [x] Per-project device routing — `.hookbot` config maps workspaces to specific devices
- [x] Device groups — Tag devices, send commands to groups
- [ ] Device-to-device communication — One bot triggers another
- [ ] Multi-user support — User accounts, per-user device assignments, auth tokens
- [ ] Remote access — Tunnel/proxy for controlling hookbots outside LAN
- [ ] Mobile app — React Native companion app

## Phase 5: AI & Intelligence

- [x] Claude API integration — Status summaries, witty status messages
- [x] Context-aware reactions — Analyze tool patterns for refactoring, searching, etc.
- [ ] Voice control — I2S microphone + wake word detection
- [ ] Text-to-speech — I2S DAC speaker
- [x] Smart notifications — AI decides priority during deep work
- [ ] Mood learning — Adapt personality based on user responses
- [x] Meeting awareness — Calendar integration, quiet during meetings

## Phase 6: Hardware V2

- [ ] Larger display — 1.3 or 2.4 inch OLED/LCD
- [ ] E-ink sidebar — Persistent stats display
- [ ] RGB LED matrix — 8x8 or ring for ambient patterns
- [ ] Custom PCB — Integrated ESP32-S3 board
- [ ] 3D printed enclosure — Desk-friendly housing with articulated head/arms
- [ ] Haptic feedback — Vibration motor for subtle alerts
- [ ] NFC tag — Tap phone to pair or trigger actions

---

See also: [[Home]] | [[Architecture]] | [[Hook Setup]]