# CommandInWiFi – Web Installer

This is a minimal site that lets users flash **ESP32/ESP8266** firmware from their browser using **esp-web-tools** (Web Serial).

## Files
- `index.html` — one-click installer UI
- `manifest.json` — defines binaries per chip + flash offsets
- `esp32/` — place `bootloader.bin`, `partitions.bin`, `boot_app0.bin`, `firmware.bin`
- `esp8266/` — place single `firmware.bin` (offset 0)

## Build your binaries

### ESP32 (Arduino)
The Arduino build produces multiple `.bin` files. Typical offsets:
- `bootloader.bin` @ **0x1000** (4096)
- `partitions.bin` @ **0x8000** (32768)
- `boot_app0.bin` @ **0xE000** (57344)
- `firmware.bin` (application) @ **0x10000** (65536)

Copy the files into `esp32/` and keep the offsets in `manifest.json` as above.

> PlatformIO/IDF builds also output these; use their paths/offsets accordingly.

### ESP8266 (Arduino)
Arduino produces a single combined firmware image; flash offset is **0x00000**.  
Copy the built `firmware.bin` into `esp8266/` and keep offset `0` in `manifest.json`.

## Host with HTTPS
Web Serial requires **HTTPS** (except `localhost`). Pick one:
- **Vercel** (recommended): `vercel --prod` (drop-in since this is static)
- **GitHub Pages**: push this folder to a repo and enable Pages
- **Netlify**: drag-and-drop deploy

## Use
- Open the hosted URL in Chrome/Edge/Brave (desktop or Android)
- Click the **Install** button → select serial port → follow prompts

## Notes
- Close other apps that hold the serial port.
- On Linux, add your user to `dialout`: `sudo usermod -a -G dialout $USER && newgrp dialout`
- Ubuntu 22.04: `sudo apt remove brltty` if the device is not detected.
