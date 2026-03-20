# API Reference

Base URL: `http://hookbot.local:3000` (or your server's IP address)

All endpoints return JSON. The server binds to port 3000 by default.

---

## Hook Events

### POST `/api/hook`

Receives lifecycle events from Claude Code via `hookbot-hook.js`.

**Request body:**

```json
{
  "event": "PostToolUse",
  "tool_name": "Edit",
  "tool_output": "File updated successfully",
  "project": "/home/user/my-project",
  "device_id": "optional-device-uuid",
  "tasks": [
    { "label": "Fix login bug", "status": 2 },
    { "label": "Add tests", "status": 1 }
  ],
  "active_task": 1
}
```

**Event types:** `PreToolUse`, `PostToolUse`, `UserPromptSubmit`, `TaskCompleted`, `Stop`

**Task status values:** `0` = pending, `1` = active, `2` = done, `3` = failed

---

## Devices

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/devices` | List all registered devices |
| POST | `/api/devices` | Register a new device |
| GET | `/api/devices/{id}` | Get device details |
| PUT | `/api/devices/{id}` | Update device metadata |
| DELETE | `/api/devices/{id}` | Remove a device |
| POST | `/api/devices/{id}/state` | Set avatar state |
| POST | `/api/devices/{id}/tasks` | Push task list to device |
| GET | `/api/devices/{id}/status` | Proxy to device `/status` |
| GET | `/api/devices/{id}/history` | Status log (last 100 entries) |
| GET | `/api/devices/{id}/config` | Get device config |
| PUT | `/api/devices/{id}/config` | Update device config |
| POST | `/api/devices/{id}/config/push` | Push config to device |
| GET | `/api/devices/{id}/servos` | Get servo config |
| POST | `/api/devices/{id}/servos` | Control servos |
| POST | `/api/devices/{id}/servos/config` | Configure servo pins |

### Set Avatar State

```bash
curl -X POST http://hookbot.local:3000/api/devices/{id}/state \
  -H 'Content-Type: application/json' \
  -d '{"state": "thinking"}'
```

**Valid states:** `idle`, `thinking`, `success`, `error`, `waiting`, `taskcheck`

---

## Gamification

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/gamification/stats` | XP, level, title, achievement count |
| GET | `/api/gamification/activity` | Recent tool usage feed |
| GET | `/api/gamification/analytics` | Chart data (tools/day, hourly, distribution) |
| GET | `/api/gamification/achievements` | All 17 badges with earned status |
| GET | `/api/gamification/leaderboard` | Device rankings by XP |
| GET | `/api/gamification/streaks` | Coding streak data |

### Stats Response Example

```json
{
  "device_id": "abc-123",
  "total_xp": 4250,
  "level": 8,
  "title": "Developer",
  "xp_to_next": 550,
  "xp_for_next_level": 4500,
  "achievements_earned": 7,
  "achievements_total": 17
}
```

---

## Store

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/store` | List all items (27 total) with XP prices |
| POST | `/api/store/buy` | Purchase an item with XP |
| GET | `/api/store/owned` | List owned items for a device |

### Purchase an Item

```bash
curl -X POST http://hookbot.local:3000/api/store/buy \
  -H 'Content-Type: application/json' \
  -d '{"device_id": "abc-123", "item_id": "top_hat"}'
```

---

## Firmware & OTA

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/firmware` | Upload a firmware binary |
| GET | `/api/firmware` | List uploaded firmwares |
| GET | `/api/firmware/{id}/binary` | Download a firmware binary |
| POST | `/api/firmware/build` | Trigger a PlatformIO build |
| POST | `/api/ota/deploy` | Deploy firmware OTA to a device |
| GET | `/api/ota/jobs` | List OTA deployment jobs |

---

## Notifications

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/devices/{id}/notifications` | Push a notification to a device |
| POST | `/api/notifications/webhook` | Webhook receiver (Slack/Teams format) |

---

## Discovery & Diagnostics

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/discovery` | mDNS scan for hookbot devices on the network |
| GET | `/api/diagnostics` | Server + device health checks |
| GET | `/api/health` | Server uptime |

---

## Settings & Logs

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/settings` | Get server settings |
| PUT | `/api/settings` | Update server settings |
| GET | `/api/logs/stats` | Log statistics |
| DELETE | `/api/logs/prune` | Prune old log entries |

---

## Device HTTP API (ESP32)

These endpoints run directly on the ESP32 firmware (default port 80). You can call them directly or via the server proxy at `/api/devices/{id}/status`.

| Method | Path | Description |
|--------|------|-------------|
| GET | `/status` | Device state, uptime, heap, firmware version |
| POST | `/state` | Set avatar state |
| POST | `/tasks` | Update task list on OLED |
| POST | `/xp` | Update XP bar on OLED |
| POST | `/notifications` | Show notification badge |
| GET | `/config` | Get device config (brightness, sound, etc.) |
| POST | `/config` | Update device config |
| POST | `/ota` | Receive firmware binary for OTA update |
| GET | `/servos` | Get current servo positions |
| POST | `/servos` | Set servo angles |

---

See also: [[Architecture]] | [[Hook Setup]] | [[Firmware Guide]]