# LEDMatrix_Clock8001Client
This is a modified version of the LED Matrix Clock project that integrates Clock8001 UDP time sync, DS3231 RTC, web configuration, and automatic MM:SS fallback when hours are zero.

🕒 Displays time cleanly on a 32×8 LED matrix (4x MAX7219 modules)
🌐 Web interface for configuration
📡 Syncs time via UDP (Clock8001) and optionally NTP
🧠 Optional DS3231 RTC support
🔁 IP address scrolls once on boot

# ✅ Features
Fixed-position display of HH:MM:SS (or MM:SS when hours are zero)

Receives time via UDP from Clock8001 on port 1245

Automatic fallback to MM:SS when hour is 00

Configuration via onboard web interface (SSID/password, brightness, RTC toggle, display mode)

Scrolls the IP address at boot for easy identification

Includes support for reversing the LED matrix orientation via pin

DS3231 Real-Time Clock (optional, configurable via web UI)

OTA reboot via web interface

# 🧱 Hardware Requirements
32×8 LED Matrix (4 modules using MAX7219)

ESP8266 board (e.g. NodeMCU or Wemos D1 mini)

DS3231 RTC module (optional, but supported)

Optional orientation pin (GPIO16 used for flip detection)

Recommended display available here:
https://www.aliexpress.com/item/1005006038630745.html?spm=a2g0o.productlist.main.3.2e19xSgIxSgIvR&algo_pvid=2317a5b2-14a8-43c3-b7d9-8846f9d89285&algo_exp_id=2317a5b2-14a8-43c3-b7d9-8846f9d89285-1&pdp_npi=4%40dis%21AUD%2127.59%2127.59%21%21%21129.96%21129.96%21%40210313e917294119806227360eea63%2112000035948797670%21sea%21AU%21115880849%21X&curPageLogUid=o6XdcoAv7kMW&utparam-url=scene%3Asearch%7Cquery_from%3A

> **⚠️ Power:** use a plain 5 V USB supply. One owner found that this display showed only `@5:@5` after being connected to a USB Power Delivery (PD) charger, while a regular charger worked ([issue #2](https://github.com/themusicnerd/LEDMatrix_Clock8001Client/issues/2)). The cause isn't confirmed, so avoid USB PD chargers.

# ⚡ Flashing the firmware

These steps are for an ESP8266 clock, including the recommended display. Flashing replaces the firmware that came with it.

1. Install [Python](https://www.python.org/downloads/), then install esptool:

   ```
   python -m pip install esptool
   ```

2. Download [LEDMatrix_Clock8001Client_v3.5.ino.bin](https://github.com/themusicnerd/LEDMatrix_Clock8001Client/raw/main/LEDMatrix_Clock8001Client_v3.5.ino.bin) and open a terminal in the folder it is saved in.
3. Connect the clock to your computer with a USB **data** cable. Find its port: `COM3` or similar in Windows Device Manager, `/dev/cu.*` on macOS, or `/dev/ttyUSB0` on Linux. If no port appears, try another cable, then install the driver for the board's USB serial chip.
4. Save a copy of the original firmware so you can go back. Replace `COM3` with your port here and in the next step:

   ```
   python -m esptool --chip esp8266 --port COM3 read-flash 0 ALL original-firmware.bin
   ```

5. Erase the clock and write the new firmware:

   ```
   python -m esptool --chip esp8266 --port COM3 write-flash --erase-all 0x0 LEDMatrix_Clock8001Client_v3.5.ino.bin
   ```

   If esptool can't connect, hold the board's **FLASH** or **BOOT** button (GPIO0) while plugging it in, if it has one, and try again.
6. Unplug the clock and plug it back in. Join the **MatrixClock_Config** Wi-Fi network, open `http://192.168.4.1` and enter your Wi-Fi details. The clock restarts and scrolls its IP address once it connects.

To restore the original firmware, repeat step 5 with `original-firmware.bin`.

# 🔌 UDP Format (Clock8001)
This clock listens for UDP broadcasts on port 1245. It expects packets that contain:
/clock/state,issssiHHMMSS
The last 6 characters are extracted and interpreted as HHMMSS in ASCII, or located via search if null characters are present.

# 🌐 Web Configuration
When first powered or after Wi-Fi failure, the device enters AP mode as:

SSID: MatrixClock_Config
IP:   192.168.4.1

# Configurable via web:

Wi-Fi SSID / password

Brightness (0–15)

Time offset (hh:mm:ss)

RTC on/off toggle

Display mode: HH:MM:SS or MM:SS

Date scroll (legacy, not active in fixed mode)

# 📂 Files Included
LEDMatrix_Clock8001Client.ino – Main code

- Fonts for time rendering (font1, font2)

- Web UI served from ESP8266

- RTC logic

- UDP parsing with fallback handling

- MAX7219 initialization and rendering logic

# 👷‍♂️ Credits
Originally based on a HACK Labs project.
Modified and maintained by Adrian Davis for Clock8001 integration and visual stability.
