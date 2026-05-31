# Middleware 

> **Owner:** Osmond Lau (Middleware Engineer)

### Purpose

The Middleware subsystem acts as the communication bridge between the software layer (the RL agent) and the hardware layer (the EMS/TENS device). It receives high-level control commands from the Cognition subsystem and translates them into the low-level serial protocol understood by the Arduino microcontroller.

## Technologies

- **micro-ROS** — runs on the MCU, exposes ROS2 topics over USB/WiFi
- **ROS2** — used for inter-process communication on the host machine
- **Python serial interface** — sends formatted commands to the MCU
- **Arduino firmware** (`env/ems_controller.ino`) — receives and executes commands

>[!NOTE]
> change diagram based on actual serial output
> ## Data Flow
```
Cognition output:
{ channel: 0 or 1, duration_ms: 50 }
|
▼
Python serial write:
"C<channel>D<duration_ms>\n"
e.g. "C0D50\n"  →  fire left channel for 50ms
"C1D50\n"  →  fire right channel for 50ms
|
▼
Arduino MCU receives message
→ triggers relay for specified channel
→ holds for specified duration
→ releases (with cooldown)
```

## Serial Protocol

| Message | Meaning |
|---|---|
| `C0D50\n` | Fire channel 0 (left) for 50ms |
| `C1D50\n` | Fire channel 1 (right) for 50ms |

The channel maps to a physical relay, which in turn connects to one channel of the TENS unit.

## ROS2 Topics

> 🚧 _ROS2 topic names and message types to be documented as implementation is finalised._

| Topic | Direction | Type | Description |
|---|---|---|---|
| `/agent/command` | Pub (Python) | _[TBD]_ | Stimulation command from agent |
| `/mcu/status` | Sub (Python) | _[TBD]_ | Acknowledgement / status from MCU |

## MCU Firmware

The Arduino firmware (`env/ems_controller.ino`) handles:

- Serial message parsing
- Relay switching logic
- Safety limits (max pulse duration, minimum cooldown between pulses)

**Safety parameters in firmware:**

| Parameter | Value | Notes |
|---|---|---|
| Max pulse duration | 200ms | Hard-coded ceiling |
| Cooldown between pulses | ≥ 300ms (`COOLDOWN_MS`) | Do not reduce |

>[!NOTE]
>## Installation

> 🚧 _Full installation instructions to be added. Placeholder below._

1. Upload `env/ems_controller.ino` to Arduino via Arduino IDE
2. Install ROS2 (Humble or later): _[link to ROS2 install guide]_
3. Install micro-ROS: _[link to micro-ROS setup]_
4. Install Python dependencies: `pip install -r requirements.txt`
5. Identify serial port: `/dev/ttyUSB0` (Linux/Mac) or `COM3` (Windows)