# Hook Setup

Hookbot integrates with [Claude Code hooks](https://docs.anthropic.com/en/docs/claude-code) to react to your coding activity in real time.

## How It Works

When you code with Claude Code, each tool use and task event is intercepted by `hookbot-hook.js`. The hook forwards these events to either the Rust management server (Server Mode) or directly to the ESP32 (Direct Mode). The device then updates its avatar animation, LED color, plays a sound, and optionally moves servos.

## Installation

### 1. Copy Hook Files

Copy these two files to your Claude Code hooks directory (or reference them from your Claude Code settings):

- `hooks/hookbot-hook.js`
- `hooks/hookbot-config.json`

### 2. Configure

Edit `hookbot-config.json`:

```json
{
  "host": "http://hookbot.local",
  "mode": "server"
}
```

**Per-project override:** Create a `.hookbot` file in any project root to override settings for that workspace:

```json
{
  "host": "http://hookbot.local",
  "device_id": "specific-device-uuid"
}
```

## Modes

### Server Mode (`"mode": "server"`)

Events are sent to the Rust management server. The server:

- Records every tool use in the SQLite database
- Awards XP and checks achievement unlock conditions
- Tracks coding sessions and streaks
- Forwards state changes to the ESP32
- Powers the analytics dashboard

**Best for:** Full gamification, analytics, multi-device setups.

### Direct Mode (`"mode": "direct"`)

Events are sent straight to the ESP32 device over HTTP. No server required. The hook maps events to avatar states locally:

| Claude Code Event | Avatar State |
|-------------------|-------------|
| `PreToolUse` / `UserPromptSubmit` | `thinking` |
| `PostToolUse` (success) | `success` |
| `Stop` | `idle` |
| `TaskCompleted` | `success` |

**Best for:** Simple single-device setups without analytics.

## XP Awards

XP is awarded in Server Mode for each event type:

| Event | XP | When |
|-------|----|------|
| `PreToolUse` | +5 | Claude starts using a tool |
| `PostToolUse` | +10 | Tool use completes |
| `UserPromptSubmit` | +3 | You send a message |
| `TaskCompleted` | +25 | Claude finishes a task |
| `Stop` | +2 | Session ends |

## Achievements

17 badges unlock automatically based on your activity:

| Badge | Condition |
|-------|-----------|
| First Hook | First event received |
| Century | 100 total tool calls |
| Night Owl | Coding between midnight and 4 AM |
| Early Bird | Coding between 4 and 6 AM |
| Speed Demon | 10 tools used in 5 minutes |
| Streak 7 | 7-day coding streak |
| Streak 30 | 30-day coding streak |
| Shape Shifter | Triggered all 6 avatar states |

Additional badges are unlocked through XP milestones and specific tool usage patterns. See the Store page in the dashboard for purchasable rewards.

## Coding Streaks

A coding streak increments each day you receive at least one hook event. Streaks are tracked per device and displayed on the OLED idle screen and the dashboard. Missing a day resets your current streak, but your longest streak is always preserved.

## Troubleshooting

**Events not reaching the server:** Check that `host` in `hookbot-config.json` points to the correct server address and that the Rust server is running (`cargo run` in `server/`).

**Device not reacting:** Verify the device is online via the Discovery page in the dashboard, and that its IP address matches what the server has registered.

**Direct mode not working:** Confirm the ESP32 is on the same network and that `host` is set to the device's IP address (e.g. `http://192.168.1.100`).

---

See also: [[Architecture]] | [[API Reference]] | [[Firmware Guide]]