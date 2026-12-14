# FSR.test — ESP32 Thin-Film Pressure Sensor Test and M1616L Pressure Pad Data Acquisition

![Platform](https://img.shields.io/badge/platform-ESP32-blue)
![Framework](https://img.shields.io/badge/framework-Arduino-teal)
![Python](https://img.shields.io/badge/python-3.7%2B-yellow)
![Status](https://img.shields.io/badge/status-active-brightgreen)

> A lightweight data-acquisition project for **ESP32 + thin-film pressure sensors (FSR)**. The firmware drives 3 FSR channels for press detection and timed audio triggers. Companion Python scripts parse serial data from the **M1616L 16×16 pressure pad** (256 sensors) and support CSV logging, grid rendering, load detection, and posture detection.

## Table of Contents

- [System Concept](#system-concept)
- [Why This Project](#why-this-project)
- [Features](#features)
- [Hardware](#hardware)
- [Software Environment](#software-environment)
- [Quick Start](#quick-start)
- [Python Scripts](#python-scripts)
- [Design Notes](#design-notes)
- [Project Structure](#project-structure)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)


## System Concept

Three pressure zones—**Seat**, **Lumbar**, and **Neck**—are monitored to distinguish sitting postures and provide feedback on ergonomic support.

![Pressure-Sensing Ergonomic Chair — three pressure zones reveal how you sit](cbdecbd47bdfba5611391c246a006a83.png)

*Three pressure zones (Seat, Lumbar, Neck) reveal sitting posture: leaning forward, partial support, and full support.*


## Why This Project

Thin-film pressure sensors (FSRs) are low-cost, flexible, and suitable for posture monitoring, plantar pressure distribution, interaction triggers, and similar scenarios. However, two typical engineering problems appear during implementation:

1. **Readout noise across multiple FSR channels**: a single `analogRead()` can fluctuate noticeably, and direct threshold comparisons easily cause false triggers.
2. **Frame parsing for pressure-pad serial data**: the M1616L outputs a continuous byte stream through its acquisition module. Stable frame synchronization and baseline calibration are required; otherwise, “object present or not” decisions are unreliable.

This project started from a personal motivation: as a student, long hours of sitting led to recurring back and neck discomfort, which made me want to explore whether a low-cost pressure-sensing setup could provide useful posture feedback. The repository therefore focuses on the practical parts that are easy to get wrong—stable multi-channel acquisition, frame parsing, baseline calibration, and simple detection logic—so that others building similar prototypes can reuse the acquisition and detection code directly.

> This is an educational and prototyping project. It is **not a medical device** and is not intended to diagnose, treat, or prevent any disease. If you have persistent back or neck problems, consult a qualified healthcare professional.


## Features

**ESP32 Firmware**

- Reads 3 FSR channels simultaneously (GPIO 32 / 33 / 35), with an independent pressed state for each channel.
- Uses **dual thresholds** (hysteresis) for pressed/unpressed detection to avoid toggling around a single threshold.
- Sends a `PLAY_AUDIO_x` trigger over serial when a channel remains **unpressed for 5 seconds**.
- Built on the Arduino framework with PlatformIO; the structure is clear and easy to extend with more sensors.

**M1616L Pressure Pad Scripts**

- Parses 256-point (16×16) pressure-pad data frames (header `AA AB AC`, 516 bytes per frame).
- Supports **single-frame snapshots** (coordinate output / grid rendering) and **continuous logging** (CSV).
- Includes **`*_once.py` sensor-validity scripts** that acquire a single frame and print parsed values or detection results, making it easy to verify wiring, frame synchronization, sensor response, orientation, and baseline sanity before continuous use.
- Includes **baseline-comparison** detection: after subtracting the baseline from the current frame, sensors whose difference exceeds the point threshold (default 100 g) are counted as “active points.”
- Posture detection supports a **dual-port mode**: it reads both the pad surface and a back-reference pad for more reliable posture decisions.


## Hardware

The table below lists the specific hardware used in this project. Product links point to the exact listings used; equivalent components should also work, provided the electrical and interface specifications match.

### Bill of Materials

| Component | Specific Part / Listing | Notes |
|---|---|---|
| MCU board | [TYPEC-USB-32E mainboard + expansion board](https://item.taobao.com/item.htm?id=672885629326) ("pre-soldered + USB cable") | Based on the ESP-WROOM-32E module with a Type-C connector and an expansion board. |
| Force sensors (×3) | [FSR with LEGO-compatible holes and 3P cable](https://item.taobao.com/item.htm?id=593296623057) | 3-pin interface; LEGO-compatible mounting holes. |
| Pressure pad (optional) | [M1616L 16×16 array thin-film pressure sensor](https://item.taobao.com/item.htm?id=904607310427) | 256 sensing points; comes with a separate acquisition module. |

### FSR Wiring

The expansion board exposes a dedicated **1.25 mm 4-pin connector** that breaks out **GND, 3.3V, and IO35**. IO35 is **input-only** on the ESP32 and has **no internal pull-up/pull-down**, so an external pull-down resistor is required.

| Sensor | ESP32 GPIO | Connection Notes |
|---|---|---|
| FSR 1 | GPIO 32 | From the 2.54 mm header on the main board. |
| FSR 2 | GPIO 33 | From the 2.54 mm header on the main board. |
| FSR 3 | GPIO 35 | Prefer the **1.25 mm 4-pin "expansion input" connector** on the expansion board. **Use an external 10 kΩ pull-down resistor.** |

> Connect the other end of each FSR to **3.3V**. The ESP32 ADC input range **must not exceed 3.3V**. Because FSR resistance decreases under pressure, the ADC reading **drops** when the sensor is pressed. This is why `unpressedThreshold` is set high (4000) and `pressedThreshold` lower (3000) in the firmware.

### M1616L Pressure Pad

The [M1616L](https://item.taobao.com/item.htm?id=904607310427) is a **16 × 16 (256-point) piezoresistive flexible membrane pressure sensor**. It operates at **3.3V–5V** with a response time under **20 ms**. In this project, the pad is connected through its **acquisition module**, which outputs a serial data stream. The Python scripts communicate with this module over **115200 8N1** and parse fixed 516-byte frames beginning with the header `AA AB AC`.

> The acquisition module may enumerate as a USB CDC or TTL-to-USB serial device. The scripts only require a valid serial port and the correct baud rate; the underlying USB chip (e.g., CP210x, CH340) must have its driver installed on the host.


## Software Environment

### Firmware

- **VSCode + PlatformIO extension** (or PlatformIO Core CLI).
- The project is preconfigured for `esp32dev` with a monitor baud rate of **115200**.
- Platform and framework versions are pinned in `platformio.ini` to avoid behavior changes caused by upstream updates.

### Python Scripts

```bash
python -m pip install pyserial
```

Requires **Python 3.7+**. If you use a virtual environment:

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate
pip install pyserial
```


## Quick Start

### 1. Flash the ESP32 Firmware

Select the `esp32dev` environment in PlatformIO, then run:

```bash
pio run -t upload
pio device monitor -b 115200
```

The serial monitor should output content similar to:

```
FSR1 Value: 4095
Sensor 1 Status: Not pressed
...
PLAY_AUDIO_1
```

**Adjustable Parameters** (at the top of `src/main.cpp`):

| Parameter | Default | Meaning |
|---|---|---|
| `unpressedThreshold` | 4000 | A reading **≥** this value is considered “unpressed” |
| `pressedThreshold` | 3000 | A reading **<** this value is considered “pressed” |
| `unpressedDuration` | 5000 ms | How long a channel must remain unpressed before `PLAY_AUDIO_x` is triggered |

The dual thresholds (3000 / 4000) leave a **1000-count hysteresis band**; readings inside this band do not change the state. Adjust these values based on your FSR model and mounting method—different sensors vary significantly in range and output curve.

### 2. Run the Pressure Pad Scripts

All scripts take a serial port via `--port` (e.g., `COM6`, `/dev/ttyUSB0`). Serial settings are fixed at **115200 8N1**.

Before running continuous acquisition, it is recommended to run one of the `*_once.py` scripts first to confirm that the pad is connected, frames are parsed correctly, and sensors respond to load.


## Python Scripts

The `*_once.py` scripts are specifically intended for **sensor validity checks**. Each script acquires one frame (or one dual-port frame for posture detection) and prints the parsed values or detection result, so you can verify wiring, frame synchronization, sensor response, pad orientation, and baseline sanity. These scripts are not designed for continuous monitoring; use `read_m1616.py` for that.

| Script | Purpose | Output | Example Command |
|---|---|---|---|
| `read_m1616.py` | Continuous reading, optional CSV logging | Live terminal values + CSV file | `python read_m1616.py --port COM3 --csv readings.csv` |
| `read_m1616_xy_once.py` | Sensor validity check: read one frame and output per-sensor `sensor_x_y` values | Per-sensor key-value pairs | `python read_m1616_xy_once.py --port COM6` |
| `read_m1616_grid_once.py` | Sensor validity check: read one frame and render a 16×16 grid to inspect spatial response | 2D numeric grid | `python read_m1616_grid_once.py --port COM6` |
| `detect_load_once.py` | Sensor validity check: single-frame load / object-presence result | `Present / Not present` + active points and total load | `python detect_load_once.py --port COM6` |
| `detect_pad_once.py` | Sensor validity check: single-frame pressure-pad detection with optional custom baseline | Same as above | `python detect_pad_once.py --port COM6` |
| `check_posture_once.py` | Sensor validity check: single-frame posture result using pad surface + back reference | Posture class | `python check_posture_once.py --pad-port COM6 --back-port COM7` |

**Detection Logic**: The script subtracts the **baseline** from the current frame point by point. Sensors whose difference exceeds `point_threshold` (default 100 g) are counted as active points. When **active points ≥ `min_active` (default 3)** and **total load of active points ≥ `total_threshold` (default 1000 g)**, the script decides “object present.”

**About the Baseline**: After changing the mounting position, pad orientation, or wiring, you **must re-capture the baseline**. `detect_pad_once.py` supports specifying a custom baseline file via a parameter. If no baseline is provided, the script uses the current frame as the baseline reference—this means the first run may not trigger detection, which is expected behavior.


## Design Notes

**Array-based multi-sensor handling instead of duplicated code.** The firmware does not write separate variables and conditional blocks for each FSR channel. Instead, it uses `pin` / `threshold` / `lastUnpressed` arrays with a loop to handle all channels uniformly. Expanding from 3 channels to 6 or 8 channels only requires changing the array length and pin list; the logic code does not need to be copied and pasted. Dual-threshold hysteresis adds minimal state management on top of the array-based structure: each sensor maintains its own “pressed/unpressed” state instead of comparing every instantaneous reading statelessly.

**Serial acquisition works on “frames,” not “lines.”** The M1616L acquisition module outputs binary frames rather than text lines. The Python side synchronizes on the header `AA AB AC`, reads a fixed 516 bytes, and parses the frame as a whole. Compared with line-by-line `readline()`, frame synchronization is more tolerant of dropped bytes and packet coalescing, and it is better suited for continuous operation in a background thread.

**Baseline detection converts “absolute readings” into “relative changes.”** Raw pressure-pad readings are affected by mounting tension, temperature drift, and individual sensor variation. Absolute thresholds are almost impossible to reuse across different installations. After subtracting the baseline, the detection logic focuses on “what changed relative to the resting state,” giving the same set of thresholds better consistency across sessions within a reasonable range.

**The once-series scripts prioritize interpretability over throughput.** They acquire a single frame and print the result directly, so you can quickly determine whether a problem is caused by wiring, frame synchronization, sensor response, orientation, or baseline settings. Once the sensor validity check passes, switch to `read_m1616.py` for continuous acquisition and logging.


## Project Structure

```
FSR.test/
├── cbdecbd47bdfba5611391c246a006a83.png   # System concept diagram: three pressure zones
├── src/
│   └── main.cpp              # ESP32 firmware: multi-channel FSR acquisition + dual thresholds + timed audio trigger
├── include/                  # PlatformIO header directory (currently empty, reserved)
├── lib/                      # PlatformIO private library directory (currently empty, reserved)
├── test/                     # PlatformIO test directory (currently empty, reserved)
├── platformio.ini            # PlatformIO project configuration (esp32dev, baud rate 115200)
├── read_m1616.py             # Continuous reading / CSV logging
├── read_m1616_xy_once.py     # Sensor validity check: single-frame coordinate output
├── read_m1616_grid_once.py   # Sensor validity check: single-frame 16×16 grid rendering
├── detect_load_once.py       # Sensor validity check: single-frame load detection
├── detect_pad_once.py        # Sensor validity check: single-frame pressure-pad detection (supports custom baseline)
└── check_posture_once.py     # Sensor validity check: posture detection (dual-port)
```

The PlatformIO `include/`, `lib/`, and `test/` directories are currently empty. They are kept to follow the standard PlatformIO project layout. If you later split the FSR acquisition logic into separate modules or add unit tests for the Python scripts, you can place them in the corresponding directories without changing the project structure.


## Troubleshooting

**Q: Flashing the firmware fails with `Could not open COMx, the port is busy`.**

Close any program that may occupy the serial port (PlatformIO Monitor, Arduino IDE Serial Monitor, XCOM, SSCOM, etc.). Then try a USB cable that is **known to support data transfer**, or use another USB port (prefer rear-panel ports on a desktop). If the COM port shows a yellow warning icon in Device Manager, uninstall the device and replug the cable so the system reinstalls the driver. If the driver is missing, install the **CP210x** or **CH340** driver according to the board’s USB-to-serial chip. If the problem persists, explicitly specify the port in `platformio.ini`:

```ini
upload_port = COM5
```

If necessary, **hold the ESP32 BOOT button** while clicking upload, and release it after `Connecting...` appears in the terminal.

**Q: The pressure-pad script reports `No valid frame received within X seconds`.**

Check the following in order: whether the port number is correct, whether the baud rate is **115200**, and whether the pressure pad and its acquisition module are powered properly. The frame header should be `AA AB AC`, and each frame should be exactly **516 bytes**. If the captured byte stream does not match this format, the problem is most likely in the physical connection or baud rate, not in the script logic.

**Q: FSR readings drift or stay near zero when untouched.**

This is commonly caused by a floating input, especially on **GPIO 35**, which has no internal pull-down. Ensure an external **10 kΩ pull-down resistor** is connected between the GPIO and GND. Also verify that the FSR’s other pin is connected to **3.3V**, not 5V.

**Q: Detection results are unstable and appear intermittently.**

The most common cause is an **outdated baseline**. Re-capture the baseline and test again. Next, check whether the active-point threshold and total-load threshold are suitable for the current mounting method—the higher the pad tension, the higher the baseline readings at rest, and active points are more likely to be buried in baseline noise.

**Q: Should I use `*_once.py` or `read_m1616.py`?**

Use the `*_once.py` scripts first when validating a new sensor, pad, wiring setup, or baseline. They acquire a single frame and print the parsed result, making it easier to isolate connection, frame-sync, orientation, and sensor-response issues. Once the validity check passes, use `read_m1616.py` for continuous acquisition or CSV logging.


## Contributing

Issues and pull requests are welcome. If you change the firmware acquisition logic, please mention the ESP32 board model and FSR model used for testing in the PR description. If you change Python detection thresholds, please include a set of measured data or before/after output comparisons so the change can be evaluated more easily.


## License

This repository does not include an explicit LICENSE file. If you plan to distribute it publicly or use it commercially, consider adding an **MIT** or **Apache-2.0** license.

## License

This repository does not include an explicit LICENSE file. If you plan to distribute it publicly or use it commercially, consider adding an **MIT** or **Apache-2.0** license.
