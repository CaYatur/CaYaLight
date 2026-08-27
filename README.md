# CaYaLight

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Platform: Windows 11](https://img.shields.io/badge/Platform-Windows%2011-0078D6)]()
[![MCU: ESP32-S2%2FS3](https://img.shields.io/badge/MCU-ESP32--S2%20%2F%20S3-E7352C)]()

**English | [Türkçe](README.tr.md)**

A minimal ESP32-S2/S3 firmware that turns a WS2812/NeoPixel LED strip into a native **Windows 11 Dynamic Lighting** device (HID LampArray) — no companion app, no drivers, no CDC/serial. Windows controls the strip directly through **Settings → Personalization → Dynamic Lighting**.

This is the standalone, app-free version of the LampArray implementation originally built for [CaYaCooler](../CaYaCooler-Light) (a smart cooler controller). If you just want Dynamic Lighting on an LED strip and nothing else, this is it.

```
firmware/CaYaLight/CaYaLight.ino  -> the entire firmware (single file)
```

- Native **Windows 11 Dynamic Lighting** (HID LampArray) — device shows up as **CaYaLight**
- **Pure HID** device: no CDC/serial at all (enabling CDC makes Windows fail to recognize the LampArray device)
- Falls back to a built-in rainbow animation whenever Windows isn't driving it (`autonomousMode`)
- Single `.ino` file, no companion PC app required — Windows' own Dynamic Lighting UI is the only "app" you need

---

## 1) Hardware

| Part | Note |
|---|---|
| ESP32-S2 or ESP32-S3 dev board | Needs native USB OTG — plain ESP32 (no S2/S3) is **not supported**. |
| WS2812/NeoPixel LED strip | Default 30 LEDs, wired to GPIO 4. Change `LED_PIN` / `LED_COUNT` in the firmware to match your strip. |

Wiring: strip DIN → GPIO4 (a ~330Ω series resistor on DIN is recommended), strip GND ↔ ESP32 GND (common ground required). If the strip draws more current than the board's 5V rail can supply, power it from a separate 5V source and keep grounds common. A 3.3V→5V level shifter on DIN improves signal stability but usually isn't required for short runs.

---

## 2) Flashing (Arduino IDE)

1. **Boards Manager** → install "esp32" by Espressif, **version 3.x** (the firmware needs the `ledcAttach`-era USB HID API).
2. **Library Manager** → install "Adafruit NeoPixel".
3. Select your ESP32-S2/S3 board, then set:
   - **USB Mode: USB-OTG (TinyUSB)**
   - **USB CDC On Boot: Disabled** ← required — with CDC enabled, Windows won't recognize the Dynamic Lighting device.
4. Open `firmware/CaYaLight/CaYaLight.ino`, select the correct port, **Upload**.

> If you previously flashed a board with a broken HID descriptor, unplug it and remove the device from Device Manager before replugging — this clears Windows' cached USB descriptor.

---

## 3) Using it

1. Plug the board in. Windows should detect a new HID device named **CaYaLight**.
2. Open **Settings → Personalization → Dynamic Lighting**. The device should appear in the list — enable it.
3. Any Dynamic Lighting–aware effect (Windows' built-in effects, or per-app lighting from games/apps that support it) will now drive the strip directly.
4. When nothing is actively addressing the lamps, the firmware falls back to a simple built-in rainbow animation so the strip is never left dark.

No PC app, no drivers, no COM port — it's a standard HID LampArray device from Windows' point of view.

---

## 4) How it works (reference)

- The HID report descriptor is a byte-for-byte copy of Microsoft's verified LampArray example ([ArduinoHidForWindows](https://github.com/microsoft/ArduinoHidForWindows)).
- **Important fix vs. naive implementations:** `LampMultiUpdate` / `LampRangeUpdate` / `LampArrayControl` are **Feature reports** (`0xB1`), not Output reports (`0x91`). Windows drives the entire LampArray exclusively via `SET_FEATURE` / `GET_FEATURE` — if these are implemented as Output reports, Windows never attaches the driver and the device never shows up under Dynamic Lighting. Handled in `_onSetFeature`/`_onGetFeature`.
- `LampMultiUpdate` layout: `LampCount` (1 byte), `LampUpdateFlags` (1 byte), 8× `LampId` (16-bit each), then colors **per-lamp interleaved** as `(R,G,B,I) × 8` — not planar `R[8],G[8],B[8],I[8]`.
- `IntensityLevelCount = 1`, so the host always sends final RGB values directly; the intensity channel is unused.
- `LampArrayKind = Peripheral (4)` gives a colored-grid icon in the Dynamic Lighting UI; change the `k` value in `sendArrayAttr()` to alter it.
- Device identity (name, VID/PID) is set via `USB.productName()` etc. **before** `USB.begin()`.

---

## License

[MIT](LICENSE) © 2026 Çağan Turgut (CaYatur)

Uses [Adafruit NeoPixel](https://github.com/adafruit/Adafruit_NeoPixel) (LGPL-3.0) as a separate Arduino library dependency.
