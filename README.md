<div align="center">

# 🍓 ALITA OS — Fast, Zero-Bloat IoT & Research OS for Raspberry Pi

**A lightweight, lag-free, open-source Debian 12 (`arm64`) operating system built from scratch for Raspberry Pi 5, CM5, Pi 4, Pi 400 & Pi Zero 2 W.**  
*Tailored for Students, Researchers, Embedded Engineers, IoT Makers, Arduino & PLC Developers.*

[![Platform](https://img.shields.io/badge/Platform-Raspberry%20Pi%205%20%7C%204%20%7C%20Zero%202%20W-C51A4A?style=for-the-badge&logo=raspberrypi&logoColor=white)](https://www.raspberrypi.com/)
[![Architecture](https://img.shields.io/badge/Arch-ARM64%20(aarch64)-0078D4?style=for-the-badge&logo=arm&logoColor=white)](#)
[![Base](https://img.shields.io/badge/Base-Debian%2012%20Bookworm-A81D33?style=for-the-badge&logo=debian&logoColor=white)](https://www.debian.org/)
[![Desktop](https://img.shields.io/badge/Wayland-Labwc%20%2B%20Waybar-4CAF50?style=for-the-badge&logo=wayland&logoColor=white)](#)
[![Python](https://img.shields.io/badge/IDE-Thonny%20%2B%20Geany-3776AB?style=for-the-badge&logo=python&logoColor=white)](#)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](#license)

<br/>

> 💡 **Zero Organization Data • Zero Telemetry • Zero Lag • Ready for GPIO (Analog & Digital), Arduino, MQTT & PLC!**

</div>

---

<!-- Optional: Record a GIF of your Pi desktop/boot and save it as docs/demo.gif to display it here!
<div align="center">
  <img src="docs/demo.gif" alt="RPi-Linux Desktop Demo" width="750"/>
</div>
-->

## ✨ Why ALITA OS?

| Feature | What It Solves |
| :--- | :--- |
| 🚀 **Anti-Hang & Fast Paging** | Uses **ZRAM (`zstd`, 50% RAM)** + **`earlyoom`** + tuned kernel VM (`vm.swappiness=100`, `vm.page-cluster=0`, `vm.dirty_ratio=10`) so your Pi stays snappy and never freezes on heavy tasks. |
| 🪶 **Ultra-Light Wayland Desktop** | Powered by **`labwc` + `waybar` + `foot`** (~120–150 MB idle RAM) with hardware-accelerated **Mesa V3D / KMS** graphics. |
| 🐍 **Student-Ready Python & C IDEs** | Ships with **Thonny** (`Super + P`) for Python/MicroPython/Pico and **Geany** for C/C++/Arduino scripts. |
| 🔌 **Plug-and-Play Hardware Buses** | **I2C (400 kHz), SPI, UART, 1-Wire** enabled out of the box with `udev` rules — run GPIO, ADC, Arduino & PLC code **without `sudo`**. |
| 💬 **Custom Boot & Welcome Message** | Users can easily enable, edit, or completely remove the boot/terminal welcome message via `rpi-welcome` or `config/distro.conf`. |
| 🧼 **100% Clean & Open Source** | No organization branding, no telemetry, no bloatware — pure reproducible Debian `debootstrap` build. |
| 🌐 **Multi-Language Support** | Includes `locales-all`, `fonts-noto-core`, and `fonts-lohit-deva` for global language & script rendering out of the box. |

---

## 📋 Supported Raspberry Pi Boards (Compatibility Matrix)

> [!WARNING]
> **64-bit (`arm64`) Only!** Do **not** flash this image to 32-bit-only boards (Pi 1, Pi Zero v1/W, Pi 2 v1.1) or Pico microcontrollers — they will not boot.

| Raspberry Pi Board | SoC | Kernel Used | Status | Notes |
| :--- | :--- | :--- | :---: | :--- |
| **Raspberry Pi 5 / Pi 500** | `BCM2712` | `linux-image-rpi-2712` | ✅ **Recommended** | Full RP1 GPIO (`lgpio`), PCIe/NVMe & V3D Wayland support |
| **Compute Module 5 (CM5)** | `BCM2712` | `linux-image-rpi-2712` | ✅ **Supported** | Full hardware & desktop support |
| **Raspberry Pi 4 / Pi 400 / CM4** | `BCM2711` | `linux-image-rpi-v8` | ✅ **Supported** | Smooth Wayland desktop & IoT/GPIO support |
| **Raspberry Pi Zero 2 W** | `RP3A0` | `linux-image-rpi-v8` | ✅ **Supported** | 512 MB RAM — best with `zramswap` enabled; avoid heavy live video wallpapers |
| **Raspberry Pi 3 (B / B+ / A+ / CM3)** | `BCM2837` | `linux-image-rpi-v8` | ✅ **Supported** | Works for IoT & lightweight Python/Thonny |
| **Raspberry Pi 2 Model B (v1.2 only)** | `BCM2837` | `linux-image-rpi-v8` | ✅ **Supported** | Only PCB **v1.2** (64-bit); v1.1 is unsupported |
| **Pi 1 / Pi Zero (v1 / W) / Pi 2 v1.1** | `BCM2835/36` | — | ❌ **Not Supported** | 32-bit ARMv6/ARMv7 only |
| **Raspberry Pi Pico / Pico W / Pico 2** | `RP2040/2350` | — | ❌ **Not Supported** | Microcontrollers (flash MicroPython via Thonny on ALITA OS instead) |

* **Built-in Hardware Diagnostic & English User Guide (`alita-board`):**
  * Press **`Super + B`** (or run `alita-board`) to inspect board model, core voltage, CPU temperature, throttling status, active I2C/SPI/USB buses, and live GPIO pin states (`pinctrl` / `gpioinfo`).
  * Run `alita-board guide` (stored at [BOARD_USER_GUIDE.md](overlay/usr/share/alita/docs/BOARD_USER_GUIDE.md)) to read the complete English guide on every Raspberry Pi board component, 3.3V/5V GPIO safety, and analog/digital interfacing.

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    A[config/distro.conf & packages.list] --> B[01-bootstrap.sh<br/>Debian arm64 + RPi Repo]
    B --> C[02-configure.sh<br/>Pi 5 & Pi 4 Kernels + IDEs + IoT Stack]
    D[overlay/<br/>ZRAM, sysctl, udev, labwc, rpi-welcome] --> C
    C --> E[03-make-image.sh<br/>FAT32 bootfs + ext4 rootfs]
    E --> F[out/alita-os-bookworm-arm64.img]
```

---

## 🧰 Complete Tools & Features (By Category)

### ⚡ 1. Performance, Paging & Hardware Reliability
| Tool / Config | Purpose | Usage / Status |
| :--- | :--- | :--- |
| **ZRAM (`zram-tools`)** | Compressed in-RAM swap (`zstd`, 50% RAM) — zero SD wear | Auto-enabled ([zramswap](overlay/etc/default/zramswap)) |
| **VM Paging Tuning** | Prevents SD/USB I/O stalls & optimizes ZRAM paging | Auto-applied ([99-rpi-performance.conf](overlay/etc/sysctl.d/99-rpi-performance.conf)) |
| **`earlyoom`** | Prevents desktop freeze by stopping runaway OOM processes | Auto-enabled service |
| **Hardware Watchdog** | Auto-reboots on kernel lockup for unattended IoT/PLC nodes | Enabled ([99-watchdog.conf](overlay/etc/systemd/system.conf.d/99-watchdog.conf)) |
| **`fstrim.timer`** | Periodic TRIM for NVMe SSDs & SD cards | Auto-enabled timer |
| **`resize-rootfs`** | Expands root partition to 100% of SD/NVMe on first boot | Auto-runs once on boot |
| **`rpi-welcome`** | Customizable boot & terminal welcome banner | `rpi-welcome on \| off \| set "msg"` |

### 🐍 2. Lightweight IDEs & Scientific Python Stack
| Tool / Package | Purpose | Usage |
| :--- | :--- | :--- |
| **Thonny** | Lightweight Python & MicroPython IDE with debugger & plotter | `Super + P` or `thonny` |
| **Geany** | Fast, lightweight IDE for C, C++, Arduino & Python | `Super + D` → `geany` |
| **`python3-numpy`** | Fast numerical arrays & scientific computing | `import numpy as np` |
| **`python3-matplotlib`** | Sensor data plotting & research graphs | `import matplotlib.pyplot as plt` |
| **`python3-flask` / `requests`** | Local IoT web dashboards & REST API clients | `import flask, requests` |
| **`python3-pip` / `venv`** | Isolated Python virtual environments (`PEP 668` safe) | `python3 -m venv ~/iot-env` |

### 🔌 3. GPIO (Digital/PWM), Analog Buses & Board Diagnostics
| Tool / Package | Purpose | Usage |
| :--- | :--- | :--- |
| **`alita-board`** | Live board health, voltage, thermal, bus & GPIO pin inspector | `Super + B` or `alita-board guide` |
| **`python3-gpiozero`** | High-level Python GPIO (LEDs, buttons, PWM, motors, ADCs) | `from gpiozero import LED` |
| **`python3-lgpio`** | **Pi 5 RP1-compatible** low-level GPIO backend | `import lgpio` |
| **`gpiod` / `python3-libgpiod`** | Standard Linux `/dev/gpiochip*` CLI & Python tools | `gpiodetect`, `gpioinfo` |
| **`i2c-tools` / `python3-smbus`** | Scan & read I2C sensors & ADCs (`ADS1115`, `BME280`, OLEDs) | `i2cdetect -y 1` |
| **`python3-spidev`** | SPI communication (`MCP3008` Analog ADC, LoRa, RFID) | `import spidev` |
| **1-Wire (`w1-gpio`)** | Read `DS18B20` digital temperature sensors on GPIO4 | `/sys/bus/w1/devices/` |

### 🤖 4. Arduino, Microcontrollers, IoT & Industrial PLC
| Tool / Package | Purpose | Usage |
| :--- | :--- | :--- |
| **`python3-serial`** | USB/UART serial for Arduino, ESP32, GPS (`ModemManager`-safe) | `import serial` |
| **`picocom` / `minicom`** | Lightweight serial monitors for Arduino & UART debugging | `picocom -b 115200 /dev/ttyUSB0` |
| **`avrdude` / `gcc-avr`** | Compile & flash AVR/Arduino boards directly from Pi | `avrdude -p atmega328p ...` |
| **`esptool`** | Flash firmware to ESP8266 & ESP32 microcontrollers | `esptool.py --port /dev/ttyUSB0 ...` |
| **`mosquitto` & `paho-mqtt`** | Local MQTT broker + CLI & Python client for IoT | `mosquitto_sub`, `mosquitto_pub` |
| **`python3-pymodbus`** | Industrial **PLC** communication (Modbus RTU / TCP) | `from pymodbus.client import ModbusTcpClient` |
| **`can-utils` / `python3-can`** | CAN bus diagnostics & industrial/automotive automation | `candump can0`, `import can` |

### 🖥️ 5. Glassy Wayland Desktop, Browser & Student Office Suite
| Tool / Package | Purpose | Shortcut / Usage |
| :--- | :--- | :--- |
| **`labwc` & `waybar`** | Ultra-light Wayland compositor & MacBook-style glassy bar | Auto-starts via `greetd` |
| **`foot` & `wofi`** | Frosted-glass terminal & fast application launcher | `Super + Enter` / `Super + D` |
| **`pcmanfm`** | Lightweight file manager | `Super + E` |
| **`firefox-esr`** | Open-source, privacy-focused native Wayland browser | `Super + D` → `firefox` |
| **LibreOffice (`Writer`, `Calc`, `Impress`)** | Full Word (`.docx`), Excel (`.xlsx`/CSV) & PowerPoint (`.pptx`) suite | `Super + D` → `libreoffice` |
| **`alita-theme`** | Glassy cute, anime & gaming themes + live `.mp4`/`.gif` wallpapers | `Super + T` or `alita-theme menu` |
| **`alita-daynight`** | Daylight auto-theme & `wlsunset` blue-light eye filter | `Super + N` or click `◐ Day/Night` |
| **`alita-update` & `synaptic`** | Software & Update Center (install/update apps like `vlc`, `kicad`) | `Super + U` or `alita-update upgrade` |
| **`mako`** | Minimal Wayland notification daemon | Auto-started in background |

### 🎬 6. Multimedia, Audio, Hardware Drivers & Languages
| Tool / Package | Purpose | Usage |
| :--- | :--- | :--- |
| **`mpv`** | Hardware-accelerated 4K/HD `.mkv`/`.mp4` & music player (`FFmpeg`) | `mpv video.mkv` / `mpv song.mp3` |
| **`imv`** | Fast Wayland image viewer (`.png`, `.jpg`, `.gif`, `.webp`) | `imv photo.png` |
| **`PipeWire` & `pavucontrol`** | Low-latency audio & GUI mixer (HDMI, USB DAC, Bluetooth) | `Super + D` → `pavucontrol` |
| **`v4l-utils`** | USB webcam & Video4Linux camera diagnostics | `v4l2-ctl --list-devices` |
| **Wireless & BT Firmware** | `brcm80211`, `realtek`, `atheros`, `misc-nonfree`, `pi-bluetooth` | Plug-and-play Wi-Fi & Bluetooth |
| **Multi-Language Pack** | `locales-all`, `gettext-base`, `fonts-noto-core`, `fonts-lohit-deva` | Global scripts & UTF-8 locales |

---

## 🎨 MacBook-Style Glassy Themes, Live Wallpapers & Daylight Night Mode

**ALITA OS** ships with a **MacBook-inspired frosted-glass floating bar** and **6 curated themes** — led by **`glass-blossom-light`** and **`glass-blossom-dark`** (cute pastel rose/lavender glass), plus `anime-sakura`, `cyber-gaming`, `retro-pixel`, and `dark-default`.

### 🌗 Daylight Auto-Theme & Night Mode Blue-Light Adjuster (`alita-daynight`)
Built for developers who code day and night:
* **Automatic Daylight Switching:** Automatically uses **`glass-blossom-light`** during the day (`06:00–18:00`) and switches to **`glass-blossom-dark`** + warm **`wlsunset` (`3800K`)** eye-comfort blue-light filter at night.
* **Instant Toggle:** Click **`◐ Day/Night`** on the top bar or press **`Super + N`**.
* **Custom Color Temperature:**
  ```bash
  alita-daynight auto          # Enable time-based Day/Night + blue-light filter
  alita-daynight night         # Force Night Mode + warm filter
  alita-daynight day           # Force Day Mode
  alita-daynight temp 3400     # Adjust night warmth (2500K - 6500K)
  alita-daynight off           # Disable auto-switching
  ```

### 🖼️ Gaming & Anime Wallpapers (`alita-theme`)
* **Quick Picker UI:** Press **`Super + T`** on the desktop to open the interactive theme & wallpaper menu.
* **Drop Your Own Wallpapers:** Place `.jpg`, `.png`, `.webp`, `.gif`, or `.mp4` files in `~/Pictures/Wallpapers/` (or `/usr/share/alita/wallpapers/`).
* **CLI Commands:**
  ```bash
  alita-theme set glass-blossom-light
  alita-theme set glass-blossom-dark
  alita-theme wallpaper ~/Pictures/Wallpapers/anime.png
  alita-theme setup-live       # One-time setup for .mp4/.gif live wallpapers
  alita-theme live ~/Pictures/Wallpapers/anime-loop.mp4
  ```

---

## 💬 Customizing or Removing the Boot & Welcome Message

You have **full control** over the welcome message shown on terminal login and desktop boot:

### Option A: Live on Raspberry Pi (No rebuild needed)
```bash
# Disable / remove the welcome message completely
rpi-welcome off

# Re-enable it
rpi-welcome on

# Set your own custom message & title
rpi-welcome set "Lab Node #1 - IoT Sensor Hub" "My Custom Pi"

# Preview the current banner
rpi-welcome show
```

### Option B: Before Building the Image
Edit [config/distro.conf](config/distro.conf):
```bash
ENABLE_WELCOME_MSG="true"          # Change to "false" to remove it completely
WELCOME_TITLE="Welcome to ALITA OS!"
WELCOME_MESSAGE="Your custom boot greeting here"
```

---

## 🛠️ Step-by-Step: How to Generate the Bootable OS Image (`.img`)

> [!IMPORTANT]
> **Why `.img` instead of `.iso`?**  
> Unlike x86 PCs that boot from `.iso` optical images, **Raspberry Pi boards boot directly from a raw disk image (`.img`)** containing a FAT32 boot partition (`bootfs`) and an ext4 root partition (`rootfs`). You can flash `.img` (or compressed `.img.xz`) directly using Raspberry Pi Imager, BalenaEtcher, or `dd`.

### Step 1: Clone / Open the Project
```bash
git clone https://github.com/<your-username>/alita-os.git
cd alita-os
```

### Step 2: Customize Your Build *(Optional)*
* Edit [config/distro.conf](config/distro.conf) to set `HOSTNAME`, `USERNAME`, `PASSWORD`, `IMG_SIZE_MB`, and `WELCOME_MESSAGE`.
* Edit [config/packages.list](config/packages.list) to add or remove Python, IoT, Arduino, or desktop packages.

### Step 3: Install Prerequisites
* **Option A — Windows (Recommended):**
  1. Download and install **[Docker Desktop for Windows](https://www.docker.com/products/docker-desktop/)** (with WSL2 backend enabled).
  2. Start **Docker Desktop** and wait until it shows **Engine running**.
* **Option B — Ubuntu / Debian / WSL2 (Native):**
  ```bash
  sudo apt-get update && sudo apt-get install -y \
    debootstrap qemu-user-static binfmt-support parted dosfstools \
    mtools e2fsprogs fdisk util-linux curl ca-certificates gnupg xz-utils rsync
  ```

### Step 4: Generate the `.img` File
Run the build command for your OS (this automatically executes all 3 pipeline stages: `01-bootstrap.sh` → `02-configure.sh` → `03-make-image.sh`):

* **On Windows (PowerShell):**
  ```powershell
  .\build.ps1
  ```
* **On Linux / WSL2:**
  ```bash
  sudo ./build.sh
  ```

> [!TIP]
> The first build downloads Debian & Raspberry Pi packages (~10–20 minutes depending on internet speed). Once finished, your bootable image is saved at:
> ```text
> out/alita-os-bookworm-arm64.img
> ```

### Step 5: Compress for GitHub Releases *(Optional)*
If you want to upload the image to GitHub Releases (much smaller file size, and **Raspberry Pi Imager** flashes `.img.xz` directly without extracting):
```bash
xz -T0 -6 -k out/alita-os-bookworm-arm64.img
# Creates: out/alita-os-bookworm-arm64.img.xz
```

### Step 6: Clean Rebuild *(When Changing Base Packages)*
To rebuild completely from scratch, remove the `work/` staging folder first:
* **Windows:** `Remove-Item -Recurse -Force work`
* **Linux / WSL2:** `sudo rm -rf work/`

> [!TIP]
> **Automated GitHub Releases:** Pushing a version tag (e.g., `git tag v1.0.0 && git push origin v1.0.0`) automatically triggers [.github/workflows/build.yml](.github/workflows/build.yml) to build and attach `alita-os-bookworm-arm64.img.xz` to your GitHub Release.

---

## ☁️ No Docker on Your PC? Alternative Platforms to Build

You do **not** need Docker installed on your laptop or PC to build **ALITA OS**. Use any of these free or native alternatives:

| Platform / Service | Best For | Requirements |
| :--- | :--- | :--- |
| **GitHub Actions (Cloud)** | **Zero local setup** — works from any Windows, Mac, Chromebook, or browser | Free GitHub account |
| **Windows WSL2 (Ubuntu / Debian)** | Windows users without Docker Desktop | Built into Windows 10/11 |
| **Virtual Machine (VirtualBox / VMware / UTM)** | Isolated local build on Windows or macOS | Ubuntu 24.04 or Debian 12 ISO |
| **Cloud VM (AWS / GCP / Azure / Oracle Free Tier)** | Fast cloud CPU & gigabit download speeds | Any Ubuntu/Debian VM |
| **Another Raspberry Pi** | Building directly on an existing Pi 4 / Pi 5 | Debian / Raspberry Pi OS (64-bit) |

### Option 1: Build in the Cloud with GitHub Actions *(Easiest, No Local Tools)*
1. **Fork** this repository to your GitHub account.
2. Open the **Actions** tab → click **Build ALITA OS Image** ([build.yml](.github/workflows/build.yml)).
3. Click **Run workflow** → wait ~10–15 minutes.
4. Download **`alita-os-arm64-image`** (`.img.xz`) from the **Artifacts** section and flash it directly with Raspberry Pi Imager!

### Option 2: Build on Windows via WSL2 *(No Docker Needed)*
1. Open **PowerShell** as Administrator and install Debian or Ubuntu:
   ```powershell
   wsl --install -d Debian
   ```
2. Inside the WSL2 terminal, install the dependencies and run `build.sh`:
   ```bash
   sudo apt-get update && sudo apt-get install -y \
     debootstrap qemu-user-static binfmt-support parted dosfstools \
     mtools e2fsprogs fdisk util-linux curl ca-certificates gnupg xz-utils rsync
   sudo ./build.sh
   ```

---

## 💾 Flashing to microSD or NVMe SSD

- **Windows / macOS:** Open [Raspberry Pi Imager](https://www.raspberrypi.com/software/) → **Choose OS** → **Use custom** → select `out/alita-os-bookworm-arm64.img`.
- **Linux:**
  ```bash
  sudo dd if=out/alita-os-bookworm-arm64.img of=/dev/sdX bs=4M status=progress conv=fsync
  ```

> [!NOTE]
> **Default Login:** Username `pi` | Password `pi` (Change it on first boot with `passwd`).  
> **Headless SSH:** Connect from your laptop via `ssh pi@alita-os` (or `ssh pi@<pi-ip-address>`).  
> **5 GHz Wi-Fi:** If 5 GHz networks are hidden, set your country code once: `sudo iw reg set IN` (or `US`, `GB`, etc.).

---

## 🚀 First 5 Minutes: Student & IoT Quick-Start Examples

Open **Thonny IDE** (`Super + P`) or **Terminal** (`Super + Enter`) and test your hardware right away:

### 1. Digital GPIO Blink (Pi 5 & Pi 4 Compatible)
```python
from gpiozero import LED
from time import sleep

led = LED(17)  # GPIO 17 (Physical Pin 11)
while True:
    led.toggle()
    sleep(0.5)
```

### 2. Analog Sensor via SPI (`MCP3008` ADC)
```python
from gpiozero import MCP3008
from time import sleep

pot = MCP3008(channel=0)
while True:
    print(f"Analog Value: {pot.value:.3f} ({pot.value * 3.3:.2f}V)")
    sleep(0.5)
```

### 3. Read Arduino / ESP32 Over USB Serial
```python
import serial

ser = serial.Serial('/dev/ttyUSB0', 115200, timeout=1)  # or /dev/ttyACM0
while True:
    line = ser.readline().decode('utf-8', errors='ignore').strip()
    if line:
        print("Arduino:", line)
```

### 4. MQTT & Industrial Modbus PLC Quick Test
```bash
# Test local Mosquitto MQTT broker in two terminals:
mosquitto_sub -t "alita/sensors"
mosquitto_pub -t "alita/sensors" -m '{"temp": 26.4}'
```

```python
# Read holding register from a Modbus TCP PLC:
from pymodbus.client import ModbusTcpClient

client = ModbusTcpClient('192.168.1.50', port=502)
if client.connect():
    res = client.read_holding_registers(address=0, count=2)
    print(res.registers)
    client.close()
```

---

## 🩺 Quick Troubleshooting

| Issue | Fix |
| :--- | :--- |
| `pip install` shows **`externally-managed-environment`** | Debian 12 protects system Python. Create a virtual environment: `python3 -m venv ~/iot-env && source ~/iot-env/bin/activate && pip install <pkg>` |
| `i2cdetect -y 1` shows empty `--` | Check SDA (`Pin 3`) & SCL (`Pin 5`) wiring and `3.3V` power; run `alita-board buses` to verify `/dev/i2c-1`. |
| Arduino/ESP32 not showing at `/dev/ttyUSB0` | Ensure you are using a **data** USB cable (not charge-only), then check `dmesg \| tail -n 20` or `ls /dev/ttyUSB* /dev/ttyACM*`. |
| Board feels warm or throttling | Run `alita-board power` — `0x0` means healthy; anything else indicates an underpowered 5V adapter or need for cooling. |

---

## 🤝 Contributing (Open Source)

Contributions, bug reports, and pull requests are welcome!
1. **Fork** the repository.
2. Add packages in [config/packages.list](config/packages.list) or hardware tweaks in [overlay/](overlay/).
3. Test your build cleanly (`rm -rf work/ && sudo ./build.sh`).
4. Open a **Pull Request** describing what you added or improved.

---

## 📄 License

This build scaffold is released under the **MIT License**. Individual Debian & Raspberry Pi packages retain their respective open-source licenses.
