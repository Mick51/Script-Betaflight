# Betaflight TX15 Configurator (EdgeTX)

A modern, touch-friendly **Betaflight Configurator Lua script** designed for **480×320 color-screen EdgeTX radios** (tuned for the **RadioMaster TX15**).

Built to bring the look, feel, and safety of the desktop **Betaflight Configurator** directly to your radio — with a live **3D quadcopter viewport**, **PID & Filter sliders**, **live Rates curve**, **mandatory confirmation modals**, and **safe radio stick navigation**.

<p align="center"> <img src="images/setup-3d.jpg" alt="Betaflight TX15 Setup 3D Dashboard" width="75%"> </p>

---

## Key Features

* **Live 3D Setup Dashboard (`Setup 3D`):**
  * Betaflight Configurator PC perspective (6° rear chase view, red rear props, green front props, cyan motors) over a full background grid.
  * Real-time miniature **Artificial Horizon**, **Heading Compass**, and **Altimeter** gauges.
  * Live **Roll / Pitch / Yaw** readout, **CPU load**, **RSSI**, **Arming status**, **Active PID/Rate profiles**, and **Board / Firmware / API / Loop time / I2C** info bar.
  * Full support for both classic **Betaflight 4.x** and calendar-versioned **Betaflight 2025.12+ / 2026.x+** firmware (`MSP_FC_VERSION`).
* **Interactive Tuning UI:**
  * **PID Sliders** (`OFF / RP / RPY` modes, Master Multiplier, Damping, Tracking, etc.) + classic PID 1 / PID 2 / Advanced tabs.
  * **Live Rates Curve** (Actual, Betaflight, KISS, Quick, Raceflight) with per-axis Roll / Pitch / Yaw editing.
  * **Filter Sliders** (Gyro & D-Term multipliers) + detailed Filter 1 / Filter 2 tabs.
  * **Profiles**, **VTX / OSD**, **System** (Motor/PWM, Battery, RX, Failsafe, GPS, GPS PID, Acc Trim, Blackbox), and **FC Tools** (FC info card, Reboot, Calibrate Accelerometer, Download VTX Tables, Read Board Info).
* **Triple Input Support (Touch + Scroll Wheel + Radio Sticks):**
  * Full touchscreen support, rotary encoder support, and optional **radio stick navigation** (`Ele`, `Ail`, `Rud` — never `Thr`).
  * Built-in **Betaflight Stick Command protection**: stick navigation automatically locks if the FC is armed, if the throttle stick is not all the way down, or if more than one stick axis is deflected at the same time.
* **Safety-First Confirmation Modals:**
  * Every parameter change, slider adjustment, save (`EEPROM`), reboot, or accelerometer calibration requires explicit user confirmation (`Old --> New`) with **`Cancel`** focused by default to prevent accidental edits.

---

## Screenshots

| Setup 3D Dashboard | PID Sliders |
| :---: | :---: |
| ![Setup 3D](images/setup-3d.jpg) | ![PID Sliders](images/pid-sliders.jpg) |

| Live Rates Curve | Filter Sliders |
| :---: | :---: |
| ![Rates](images/rates.jpg) | ![Filter Sliders](images/filter-sliders.jpg) |

| Profiles | VTX / OSD |
| :---: | :---: |
| ![Profiles](images/profiles.jpg) | ![VTX](images/vtx.jpg) |

| System / PWM | FC Tools & Firmware Info |
| :---: | :---: |
| ![System PWM](images/system-pwm.jpg) | ![FC Tools](images/tools-fc.jpg) |

---

## Requirements

* **Radio:** EdgeTX color-screen radio with **480×320** display (e.g., **RadioMaster TX15**).
* **Firmware:** EdgeTX 2.10+ / 2.11+ / 2.12+ / 3.0+.
* **Link:** ExpressLRS / Crossfire (CRSF), Ghost, or SmartPort with telemetry enabled.
* **Flight Controller:** Betaflight 4.3+ / 4.4 / 4.5 / 2025.12+ / 2026.x+.

---

## Installation & Updating

> \[!IMPORTANT\] **Delete old `.luac` files before installing or updating!** EdgeTX compiles `.lua` scripts into `.luac` bytecode files on your SD card. If you do not delete the old `.luac` files, your radio will keep running the outdated cached version instead of the new script.

1. Connect your radio to your computer in **USB Storage (SD)** mode (or remove the SD card).
2. **Delete existing compiled `.luac` files** from your SD card:
   * Delete `/SCRIPTS/TOOLS/bf.luac`
   * Delete `/SCRIPTS/BF/COMPILE/scripts_compiled.luac`
   * *(Recommended for a clean update)* Delete all `.luac` files inside `/SCRIPTS/BF/` (including subfolders like `ui/`, `MSP/`, `PAGES/`, `CONFIRM/`, `CMS/`).
3. Download the latest release ZIP and **extract it directly to the root of your SD card**, overwriting existing files (`SCRIPTS/` and `SOUNDS/`).
4. Safely eject the SD card / disconnect USB.
5. On your radio, open **`SYS` → `Tools` → `Betaflight Config`**:
   * **First launch:** The script will automatically compile the new `.lua` files into fresh `.luac` bytecode.
   * **Second launch:** Re-open `Betaflight Config` — the new UI is ready to use.

---

## Stick Navigation Controls

Stick navigation works independently of your radio mode (Mode 1–4) using logical axes (`Ele`, `Ail`, `Rud`) and **never uses Throttle (`Thr`)**.

| Context | Pitch (`Ele` Up / Down) | Roll (`Ail` Left / Right) | Yaw (`Rud` Left / Right) |
| :--- | :--- | :--- | :--- |
| **Menus & Parameters** | Move cursor up / down (auto-scroll) | **Right:** Select / Edit — **Left:** Back | Previous / Next tab |
| **Numeric Editor** | Coarse step (`+big` / `-big`) | Fine step (`-1` / `+1`, faster at full throw) | **Right:** Apply — **Left:** Cancel |
| **Choice Grids & Modals** | Select option / button | **Right:** Confirm — **Left:** Cancel | **Right:** Confirm — **Left:** Cancel |

> \[!WARNING\] **Throttle must be all the way down** for stick navigation to be active. Moving the sticks while armed or deflecting two axes simultaneously automatically locks stick navigation to prevent triggering native Betaflight stick commands.

---

## Troubleshooting

* **Script still shows the old version after updating:** Make sure you deleted `/SCRIPTS/TOOLS/bf.luac`, `/SCRIPTS/BF/COMPILE/scripts_compiled.luac`, and any old `.luac` files inside `/SCRIPTS/BF/`, then launch the tool twice.
* **`Baissez gaz (sticks bloques)` warning in the header:** Lower your throttle stick all the way down to unlock stick navigation (touchscreen and scroll wheel remain active at all times).
* **No connection / Waiting for MSP:** Ensure your drone is powered on, telemetry is active on your radio, and your ELRS / CRSF link is connected.

---

## Credits

Based on the [Betaflight TX Lua Scripts](https://github.com/betaflight/betaflight-tx-lua-scripts) project, redesigned and optimized for 480×320 touchscreen EdgeTX radios.