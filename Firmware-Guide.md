# Firmware Guide

## Supported Boards

| Board | Display | Features |
|-------|---------|----------|
| ESP32 (default) | SSD1306 128x64 OLED | Avatar, LED, buzzer, servos, BLE provisioning |
| ESP32-4848S040C | ST7701S 480x480 LCD | All above + touch UI, 4x scaled graphics |

## Building

### PlatformIO CLI

```bash
cd firmware

# OLED board (default)
pio run -e esp32

# LCD board
pio run -e esp32-4848s040c
```

### Upload

```bash
# USB
pio run -e esp32 --target upload

# OTA (after first flash)
# Use the web dashboard: OTA page → select firmware → deploy
```

## WiFi Setup

### BLE Provisioning (Recommended)

1. Flash the firmware via USB.
2. The device boots and advertises as `DeskBot-XXYY` over Bluetooth.
3. Connect with any BLE app (e.g. nRF Connect, LightBlue).
4. Find service `4fafc201-1fb5-459e-8fcc-c5c9c331914b`.
5. Write to characteristic `beb5483e-36e1-4688-b7f5-ea07361b26a8`:

```
YourSSID\nYourPassword
```

6. The device saves credentials to flash and reboots.
7. On successful WiFi connection, BLE stops automatically.

The device stores up to 6 WiFi networks. If WiFi drops, BLE provisioning restarts automatically.

### Compile-Time Credentials (Optional)

For development, create `firmware/src/secrets.h` (never committed to git):

```cpp
#define WIFI_SSID "YourSSID"
#define WIFI_PASS "YourPassword"
```

This file is auto-detected via `__has_include` at compile time.

## Pin Configuration

### OLED Board (ESP32)

| Pin | Function |
|-----|----------|
| 21 | SDA (I2C) |
| 22 | SCL (I2C) |
| 16 | WS2812B LED |
| 25 | Passive buzzer |

### LCD Board (ESP32-4848S040C)

Display and touch are driven via SPI/I2C by LovyanGFX. See `display_lcd.cpp` for full pin assignments.

## Runtime Configuration (NVS)

The device stores all runtime configuration in non-volatile storage (NVS flash). This persists across reboots and is separate from firmware:

- WiFi networks (up to 6)
- LED brightness
- Sound enabled / volume
- mDNS hostname
- Avatar preset and accessories
- Management server URL

Configuration can be changed via the web dashboard (Device Detail → Config tab) or directly via the device HTTP API (`POST /config`).

## Avatar States

| State | Trigger | Animation |
|-------|---------|-----------|
| `IDLE` | Default / Stop | Blinking eyes, breathing |
| `THINKING` | Tool use / prompt | Eyes moving, processing |
| `SUCCESS` | Task complete / build pass | Celebration |
| `ERROR` | Build fail / error | Shaking, red LED |
| `WAITING` | User input needed | Escalating beeps |
| `TASKCHECK` | Task list update | Checklist overlay |

`SUCCESS` and `ERROR` auto-return to `IDLE` after 3 seconds.

## Conditional Compilation Flags

| Flag | Effect |
|------|--------|
| `NO_DISPLAY` | Disable OLED/LCD (headless mode) |
| `NO_LED` | Disable WS2812B LED |
| `NO_SOUND` | Disable buzzer |
| `BOARD_ESP32_4848S040C` | Enable LCD board variant |

Set these in `platformio.ini` under the relevant environment's `build_flags`.

## OTA Updates

After the first USB flash, you can push firmware wirelessly:

1. Build a new firmware binary: `pio run -e esp32`
2. Open the web dashboard → OTA page.
3. Upload the `.bin` file from `firmware/.pio/build/esp32/firmware.bin`.
4. Select the target device(s) and click Deploy.
5. The server sends the binary to the device over HTTP and triggers a reboot.

Bulk OTA deployment to multiple devices is supported with a progress bar.

## Troubleshooting

**Device not found over mDNS:** Check that the device is connected to the same network as the server. Verify mDNS is not blocked by your router. You can also set a static IP in the device config.

**Avatar not animating:** Confirm the correct board environment was used for the build (`esp32` vs `esp32-4848s040c`). Check the I2C pins match the wiring.

**BLE provisioning not working:** Make sure the device is in provisioning mode (solid BLE indicator). Try clearing NVS by holding the reset button during boot (board-dependent).

---

See also: [[Architecture]] | [[API Reference]] | [[Hook Setup]]