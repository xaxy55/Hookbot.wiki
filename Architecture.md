# Architecture

## System Overview

Hookbot consists of four major components that communicate over HTTP on a local network:

- **Claude Code hook script** (`hooks/hookbot-hook.js`) — Intercepts Claude Code lifecycle events and forwards them to the server or directly to the device.
- **Rust management server** (`server/`) — Central hub built with Axum and SQLite. Handles device management, XP/gamification, analytics, OTA, and proxies commands to devices.
- **ESP32 firmware** (`firmware/`) — Runs on the microcontroller. Drives the OLED/LCD avatar, WS2812B LED, buzzer, and servos. Exposes a local HTTP API.
- **React web dashboard** (`web/`) — Browser-based UI with 11 pages for managing devices, editing avatars, deploying firmware, and viewing analytics.

An optional **iOS app** (`ios/`) also communicates with the server over the REST API.

## Component Architecture

### Firmware (`firmware/src/`)

| File | Purpose |
|------|---------|
| `main.cpp` | Entry point, task scheduler |
| `server.cpp` | WiFi setup and HTTP API |
| `avatar.cpp` | Face rendering and animation |
| `display.cpp` | OLED/LCD driver (SSD1306 / LovyanGFX) |
| `ble_prov.cpp` | BLE WiFi provisioning |
| `led.cpp` | WS2812B LED control |
| `sound.cpp` | Buzzer melodies per state |
| `servo.cpp` | PWM servo control |
| `config.h` | Pin definitions and compile flags |

### Server (`server/src/`)

| File | Purpose |
|------|---------|
| `main.rs` | Axum router, CORS, startup |
| `routes/devices.rs` | Device CRUD, state proxy |
| `routes/hook.rs` | Ingests Claude Code events |
| `routes/gamification.rs` | XP, achievements, streaks |
| `routes/ota.rs` | Firmware upload and OTA deploy |
| `routes/store.rs` | XP item shop |
| `db.rs` | SQLite schema and migrations |
| `models.rs` | Shared data types |
| `poller.rs` | Periodic device health checks |

### Web UI (`web/src/`)

| Page | Description |
|------|-------------|
| Dashboard | XP stats, activity feed, device health overview |
| Device Detail | 5-tab view: Status, Avatar, Personality, Servos, Config |
| Avatar Editor | Customize face parameters and accessories |
| Animation Editor | Keyframe-based animation builder |
| OTA | Upload and deploy firmware binaries |
| Discovery | mDNS scan for devices on the network |
| Integrations | Webhook templates (Slack, Discord, GitHub Actions) |
| Settings | Server config, log retention |
| Logs | Live event log |
| Diagnostics | Server + device health checks |
| Store | Browse and purchase XP items |

## Data Flow

When you code with Claude Code, the following sequence occurs:

1. Claude Code fires a hook event (`PreToolUse`, `PostToolUse`, `TaskCompleted`, etc.)
2. `hookbot-hook.js` receives the event.
3. In **Server Mode**: the hook POSTs to `/api/hook` on the Rust server.
   - The server records the tool use in SQLite.
   - It awards XP and checks achievement conditions.
   - It updates the coding session and streak.
   - It forwards a state change to the ESP32 (`POST /state`).
   - It pushes XP and task data to the device.
4. In **Direct Mode**: the hook maps the event directly to a device state and POSTs to the ESP32.
5. The ESP32 firmware updates the avatar animation, LED color, plays a sound, and moves servos.

## WiFi Provisioning Flow

On first boot (no saved credentials), the device enters BLE provisioning mode:

1. Device boots and checks NVS flash for saved WiFi networks.
2. If none are found, it starts BLE and advertises as `DeskBot-XXYY`.
3. A phone connects via BLE and writes `SSID\nPASSWORD` to the provisioning characteristic.
4. The device saves credentials to flash and reboots.
5. On successful WiFi connection, BLE is stopped to free resources.
6. If WiFi is lost later, BLE provisioning restarts automatically.

The device stores up to 6 WiFi networks.

## Avatar State Machine

The firmware tracks one of six states at any time:

| State | Trigger | Behavior |
|-------|---------|----------|
| `IDLE` | Default / Stop event | Blinking eyes, breathing animation |
| `THINKING` | PreToolUse / UserPromptSubmit | Eyes moving, processing animation |
| `SUCCESS` | TaskCompleted / build pass | Celebration animation |
| `ERROR` | Build fail / error | Shaking, red LED |
| `WAITING` | User input needed | Escalating beeps |
| `TASKCHECK` | Task list update | Checklist overlay |

`SUCCESS` and `ERROR` auto-return to `IDLE` after 3 seconds.

## XP & Leveling System

XP is earned per Claude Code event and accumulates across sessions.

| Event | XP |
|-------|----|
| PreToolUse | +5 |
| PostToolUse | +10 |
| UserPromptSubmit | +3 |
| TaskCompleted | +25 |
| Stop | +2 |

**Level formula:** `XP threshold for level N = 100 * N * (N+1) / 2`

Example milestones: L1 = 100 XP (Apprentice), L3 = 600 XP (Coder), L10 = 5,500 XP (Engineer), L20 = 21,000 XP (Wizard), L50 = 127,500 XP (Mythic).

## Database Schema

The SQLite database (managed by the Rust server) contains these tables:

| Table | Description |
|-------|-------------|
| `devices` | Registered device IDs, names, hostnames, IP addresses |
| `device_config` | Per-device settings (brightness, sound, server URL, etc.) |
| `tool_uses` | Log of every hook event with tool name, XP, and timestamp |
| `sessions` | Coding sessions (start, end, tools used, states triggered) |
| `xp_ledger` | Append-only XP award log with reason |
| `achievements` | Earned badges per device |
| `streaks` | Current and longest coding streaks per device |
| `ota_jobs` | OTA deployment records |
| `status_log` | Periodic device health snapshots |
| `store_purchases` | Items purchased with XP per device |
| `firmware` | Uploaded firmware binaries (version, checksum, filename) |

---

See also: [[API Reference]] | [[Firmware Guide]] | [[Hook Setup]]