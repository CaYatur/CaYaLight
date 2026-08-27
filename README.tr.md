# CaYaLight

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Platform: Windows 11](https://img.shields.io/badge/Platform-Windows%2011-0078D6)]()
[![MCU: ESP32-S2%2FS3](https://img.shields.io/badge/MCU-ESP32--S2%20%2F%20S3-E7352C)]()

**[English](README.md) | Türkçe**

WS2812/NeoPixel LED şeridini doğrudan Windows 11 **Dynamic Lighting** (HID LampArray) cihazına çeviren, minimal bir ESP32-S2/S3 firmware'i — ayrı bir uygulama, sürücü ya da CDC/seri bağlantısı yok. Şeridi **Ayarlar → Kişiselleştirme → Dynamic Lighting** üzerinden doğrudan Windows kontrol eder.

Bu, aslen [CaYaCooler](../CaYaCooler-Light) (akıllı soğutucu denetleyicisi) projesi için geliştirilen LampArray uygulamasının bağımsız, uygulamasız sürümüdür. Sadece bir LED şeridinde Dynamic Lighting istiyorsan, başka bir şeye gerek yok.

```
firmware/CaYaLight/CaYaLight.ino  -> firmware'in tamamı (tek dosya)
```

- Native **Windows 11 Dynamic Lighting** (HID LampArray) — cihaz Windows'ta **CaYaLight** olarak görünür
- **Saf HID** cihaz: hiç CDC/seri yok (CDC açık olursa Windows LampArray cihazını tanımıyor)
- Windows aktif olarak sürmediği her an dahili gökkuşağı animasyonuna döner (`autonomousMode`)
- Tek `.ino` dosyası, PC uygulaması gerekmez — tek "uygulama" Windows'un kendi Dynamic Lighting arayüzüdür

---

## 1) Donanım

| Parça | Not |
|---|---|
| ESP32-S2 veya ESP32-S3 geliştirme kartı | Native USB OTG şart — sade ESP32 (S2/S3 öneki olmayan) **desteklenmez**. |
| WS2812/NeoPixel LED şeridi | Varsayılan 30 LED, GPIO 4'e bağlı. Kendi şeridine göre firmware'deki `LED_PIN` / `LED_COUNT` değerlerini değiştir. |

Kablolama: şerit DIN → GPIO4 (DIN'e ~330Ω seri direnç önerilir), şerit GND ↔ ESP32 GND (ortak toprak şart). Şerit, kartın 5V hattının kaldırabileceğinden fazla akım çekiyorsa ayrı bir 5V kaynaktan besle, GND'yi ortak tut. DIN'de 3.3V→5V level shifter sinyal kararlılığını artırır ama kısa şeritlerde genelde gerekmez.

---

## 2) Yükleme (Arduino IDE)

1. **Boards Manager** → "esp32" by Espressif, **sürüm 3.x** (firmware, `ledcAttach` dönemi USB HID API'sini gerektirir).
2. **Library Manager** → "Adafruit NeoPixel" kur.
3. ESP32-S2/S3 kartını seç, ardından:
   - **USB Mode: USB-OTG (TinyUSB)**
   - **USB CDC On Boot: Disabled** ← şart — CDC açıkken Windows Dynamic Lighting cihazını tanımıyor.
4. `firmware/CaYaLight/CaYaLight.ino` dosyasını aç, doğru portu seç, **Yükle**.

> Daha önce bozuk HID descriptor'lı bir kart taktıysan, tekrar takmadan önce Aygıt Yöneticisi'nden cihazı kaldır — bu, Windows'un önbelleğe aldığı USB descriptor'ı temizler.

---

## 3) Kullanım

1. Kartı tak. Windows, **CaYaLight** adında yeni bir HID cihazı algılamalı.
2. **Ayarlar → Kişiselleştirme → Dynamic Lighting**'i aç. Cihaz listede görünmeli — etkinleştir.
3. Dynamic Lighting destekli her efekt (Windows'un kendi efektleri veya destekleyen oyun/uygulamaların kendi aydınlatması) artık şeridi doğrudan sürer.
4. Lambaları hiçbir şey aktif olarak yönetmediğinde firmware, şeridin karanlıkta kalmaması için dahili basit bir gökkuşağı animasyonuna döner.

PC uygulaması, sürücü, COM portu yok — Windows açısından standart bir HID LampArray cihazı.

---

## 4) Nasıl çalışıyor (referans)

- HID rapor descriptor'ı, Microsoft'un doğrulanmış LampArray örneğiyle ([ArduinoHidForWindows](https://github.com/microsoft/ArduinoHidForWindows)) bayt bayt aynı.
- **Saf uygulamalara göre önemli düzeltme:** `LampMultiUpdate` / `LampRangeUpdate` / `LampArrayControl` **Feature raporudur** (`0xB1`), Output raporu (`0x91`) değil. Windows, LampArray'in tamamını yalnızca `SET_FEATURE` / `GET_FEATURE` ile sürer — bunlar Output raporu olarak uygulanırsa Windows sürücüyü hiç bağlamaz ve cihaz Dynamic Lighting altında hiç görünmez. `_onSetFeature`/`_onGetFeature` içinde işlenir.
- `LampMultiUpdate` yerleşimi: `LampCount` (1 bayt), `LampUpdateFlags` (1 bayt), 8× `LampId` (16-bit), ardından renkler **lamba başına ardışık** `(R,G,B,I) × 8` olarak gelir — "planar" `R[8],G[8],B[8],I[8]` değil.
- `IntensityLevelCount = 1`, yani host her zaman nihai RGB değerlerini doğrudan gönderir; intensity kanalı kullanılmaz.
- `LampArrayKind = Peripheral (4)` → Dynamic Lighting arayüzünde renkli ızgara ikonu verir; değiştirmek için `sendArrayAttr()` içindeki `k` değerini güncelle.
- Cihaz kimliği (isim, VID/PID) `USB.productName()` vb. ile **`USB.begin()`'den önce** ayarlanır.

---

## Lisans

[MIT](LICENSE) © 2026 Çağan Turgut (CaYatur)

Ayrı bir Arduino kütüphanesi bağımlılığı olarak [Adafruit NeoPixel](https://github.com/adafruit/Adafruit_NeoPixel) (LGPL-3.0) kullanır.
