<div align="center">

# 🦝 Bruce Headless — ESP32 WROOM-32 Edition

### Flipper Zero'nun açık kaynak kardeşi, artık ekransız ESP32 WROOM-32 kartlarında da çalışıyor! 🔥

[![Platform](https://img.shields.io/badge/platform-ESP32%20WROOM--32-blue?style=for-the-badge&logo=espressif)](https://github.com/pr3y/Bruce)
[![License](https://img.shields.io/badge/license-GPL--3.0-green?style=for-the-badge)](LICENSE)
[![Based on](https://img.shields.io/badge/based%20on-pr3y%2FBruce-purple?style=for-the-badge)](https://github.com/pr3y/Bruce)
[![WebUI](https://img.shields.io/badge/control-WebUI%20%2B%20Serial-orange?style=for-the-badge)](#)

**[English](#-english) | [Türkçe](#-türkçe)**

</div>

---

## 🇬🇧 English

### 🎯 What is this?

This is a **headless port of [Bruce](https://github.com/pr3y/Bruce)** — the beloved open-source multi-tool firmware (think *Flipper Zero, but ESP32*) — built specifically for **plain ESP32 WROOM-32** boards that have **no screen and no buttons**.

No display? No problem. 🖥️➡️🌐 Everything is controlled through a **web browser**, including a **live mirrored virtual screen** that shows exactly what a physical display would show — streamed straight to your browser in real time.

### ✨ Features

| 📡 Category | ⚙️ What you get |
|---|---|
| 📶 **WiFi** | Scan, Deauth, Evil Portal, Beacon Spam, WiFi Pass Recovery |
| 🔵 **Bluetooth (BLE)** | BLE scanning & spam tools |
| 📻 **RF (Sub-GHz)** | CC1101 / NRF24 support — capture & replay |
| 🔴 **Infrared** | IR transmit support |
| 💾 **Storage** | SD card support (shared SPI bus) |
| 🖥️ **Virtual Screen** | Live mirrored UI in your browser — no physical display needed |
| ⌨️ **Virtual D-Pad** | Full navigation via the WebUI, no physical buttons required |

### 🚀 Quick Start (No compiling needed!)

```bash
# 1. Install esptool
pip install esptool

# 2. Flash the prebuilt firmware
python -m esptool --chip esp32 --port COMx --baud 460800 write_flash 0x0 releases/Bruce-esp-wroom32-headless.bin
```

Then connect over serial (115200 baud) and run:

```
wifi add YOUR_SSID YOUR_PASSWORD
wifi on
webui
```

Grab the board's IP (check your router's client list), open `http://<IP>` in your browser 🎉

| 🔑 Field | Value |
|---|---|
| Username | `admin` |
| Password | `bruce` |

> 💡 Head to the **Navigator** tab in the WebUI for the full mirrored virtual screen experience + clickable D-pad!

### 🔌 Pin Map

| Module | Pins |
|---|---|
| CC1101 / NRF24 (shared SPI) | `SCK=18` `MISO=19` `MOSI=23` `CS=15` |
| NRF24 CE | `GPIO 4` |
| I2C (Grove) | `SDA=21` `SCL=22` |
| SD Card | `CS=12` (shares SPI bus) |
| IR TX | `GPIO 2` |
| UART / GPS / BadUSB | `RX=3` `TX=1` |

### 🛠️ Build From Source

```bash
git clone https://github.com/pr3y/Bruce.git
cd Bruce
# copy boards/esp-wroom32-headless/ from this repo into Bruce/boards/
python -m platformio run -e esp-wroom32-headless
```

### ⚠️ Known Limitations

- ❌ No physical screen/buttons — WebUI & serial only
- ⏱️ `webui` must be started manually after every boot
- 📡 Routers with combined 2.4/5GHz SSIDs (band steering) may block connection — use a phone hotspot as a workaround

### 🙏 Credits

- Original firmware 🦝 [pr3y/Bruce](https://github.com/pr3y/Bruce)
- Headless WROOM port assembled with help from **Claude (Anthropic)** 🤖

---

## 🇹🇷 Türkçe

### 🎯 Bu Ne?

Bu, sevilen açık kaynak çok amaçlı firmware **[Bruce](https://github.com/pr3y/Bruce)**'un (*Flipper Zero'nun ESP32 versiyonu* diyebiliriz) **ekransız, butonsuz klasik ESP32 WROOM-32** kartları için hazırlanmış **headless (ekransız) portu**.

Ekran yok mu? Sorun değil. 🖥️➡️🌐 Her şey **web tarayıcısı** üzerinden kontrol ediliyor — fiziksel bir ekranın göstereceği her şeyi **canlı olarak yansıtan sanal ekran** dahil!

### ✨ Özellikler

| 📡 Kategori | ⚙️ Neler Var |
|---|---|
| 📶 **WiFi** | Tarama, Deauth, Evil Portal, Beacon Spam, WiFi Şifre Kurtarma |
| 🔵 **Bluetooth (BLE)** | BLE tarama ve spam araçları |
| 📻 **RF (Sub-GHz)** | CC1101 / NRF24 desteği — yakalama ve tekrar oynatma |
| 🔴 **Kızılötesi** | IR gönderim desteği |
| 💾 **Depolama** | SD kart desteği (paylaşımlı SPI hattı) |
| 🖥️ **Sanal Ekran** | Tarayıcında canlı yansıyan arayüz — fiziksel ekran gerekmez |
| ⌨️ **Sanal D-Pad** | WebUI üzerinden tam gezinme, fiziksel buton gerekmez |

### 🚀 Hızlı Kurulum (Derleme gerekmez!)

```bash
# 1. esptool'u kur
pip install esptool

# 2. Hazır firmware'i yükle
python -m esptool --chip esp32 --port COMx --baud 460800 write_flash 0x0 releases/Bruce-esp-wroom32-headless.bin
```

Sonra seri porttan (115200 baud) bağlan ve çalıştır:

```
wifi add WIFI_ADIN WIFI_SIFREN
wifi on
webui
```

Kartın IP adresini bul (router'ının bağlı cihazlar listesinden), tarayıcıdan `http://<IP>` adresini aç 🎉

| 🔑 Alan | Değer |
|---|---|
| Kullanıcı adı | `admin` |
| Şifre | `bruce` |

> 💡 Tam sanal ekran deneyimi + tıklanabilir D-pad için WebUI'deki **Navigator** sekmesine git!

### 🔌 Pin Haritası

| Modül | Pinler |
|---|---|
| CC1101 / NRF24 (paylaşımlı SPI) | `SCK=18` `MISO=19` `MOSI=23` `CS=15` |
| NRF24 CE | `GPIO 4` |
| I2C (Grove) | `SDA=21` `SCL=22` |
| SD Kart | `CS=12` (SPI hattını paylaşır) |
| IR TX | `GPIO 2` |
| UART / GPS / BadUSB | `RX=3` `TX=1` |

### 🛠️ Kaynaktan Derleme

```bash
git clone https://github.com/pr3y/Bruce.git
cd Bruce
# bu repodaki boards/esp-wroom32-headless/ klasörünü Bruce/boards/ içine kopyala
python -m platformio run -e esp-wroom32-headless
```

### ⚠️ Bilinen Sınırlamalar

- ❌ Fiziksel ekran/buton yok — sadece WebUI ve seri port
- ⏱️ Her açılışta `webui` komutu elle çalıştırılmalı
- 📡 2.4/5GHz birleşik yayın yapan modemler bağlantıyı engelleyebilir — çözüm için telefon hotspot'u kullan

### 🙏 Teşekkürler

- Orijinal firmware 🦝 [pr3y/Bruce](https://github.com/pr3y/Bruce)
- Bu headless WROOM portu **Claude (Anthropic)** yardımıyla hazırlanmıştır 🤖

---

<div align="center">

### ⭐ Faydalı bulduysan yıldız bırakmayı unutma! / If you found this useful, consider leaving a star!

</div>
