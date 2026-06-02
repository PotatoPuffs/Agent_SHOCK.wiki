# Middleware 

> **Owner:** Osmond Lau (Middleware Engineer)

### Purpose

The Middleware subsystem acts as the communication bridge between the software layer (the RL agent) and the hardware layer (the EMS/TENS device). It receives high-level control commands from the Cognition subsystem and translates them into the low-level serial protocol understood by the Arduino microcontroller.

## Technologies

- **Python** — sends serial commands to the Arduino
- **PySerial** — Python library for serial communication over USB
- **pynput** — Python library for keyboard input (spacebar toggle)
- **Arduino firmware** (`env/sketch_zap.ino`) — receives commands and switches relays
- **PlatformIO** - Allows  for VSCode to connect to the arduino board.

## Python Dependencies

Install via pip:

`pip install pyserial`

`pip install pynput`


Or together:

`pip install pyserial pynput`


>[!NOTE]
> Change the ino file to be your main.cpp!!

---
## Data Flow

```
Cognition output:
{ action: 'L', 'R', 'C', or 'N' }
|
▼
Python serial write (serial_test.py):
Single character over USB at 9600 baud
e.g. 'L' → fire left channel
'R' → fire right channel
'C' → click
'N' → neutral / stop all
|
▼
Arduino MCU receives character
→ switches corresponding relay pin HIGH
→ all other relay pins set LOW first
```
---

## Serial Protocol

| Command | Pin | Meaning          |
|---------|-----|------------------|
| `L`     | 4   | Left channel ON  |
| `R`     | 6   | Right channel ON |
| `C`     | 5   | Click channel ON |
| `N`     | —   | All channels OFF |

- Baud rate: `9600`
- Each command is a single ASCII character, no newline required
- Sending any command first sets all pins LOW before activating the target pin

## MCU Firmware

The Arduino firmware (`env/sketch_zap.ino`) handles:

- Reading incoming serial bytes
- Switching relay pins based on received command
- Ensuring all other relays are off before firing a new channel

**Pin mapping:**

| Pin | Channel |
|-----|---------|
| 4   | Left    |
| 5   | Click   |
| 6   | Right   |

## Python Middleware

`tens_comms/src/serial_test.py` handles:

- Opening the serial connection to the Arduino
- Cycling through L → R → C in a timed loop
- Spacebar to toggle the loop on/off
- Sending N on exit to ensure all relays are off

**Timing parameters:**

| Parameter        | Default | Description                        |
|------------------|---------|------------------------------------|
| `FIRE_INTERVAL`  | 0.5s    | Gap between each firing            |
| `PULSE_DURATION` | 0.1s    | How long each relay stays on       |

## Installation

1. Upload `env/sketch_zap.ino` to Arduino via Arduino IDE
2. Install Python dependencies:

Baud Rate: 115200

The channel maps to a physical relay, which in turn connects to one channel of the TENS unit.

## MCU Firmware

The Arduino firmware (`env/ems_controller.ino`) handles:

- Serial message parsing
- Relay switching logic
- Safety limits (max pulse duration, minimum cooldown between pulses)

**Safety parameters in firmware:**

| Parameter | Value | Notes |
|---|---|---|
| Max pulse duration | 200ms | Hard-coded ceiling |
| Cooldown between pulses | 500ms (`COOLDOWN_MS`) | Do not reduce |

>[!NOTE]
>## Installation
0. Once you have the tens_comm project folder pasted in your desired location, launch VSCode and import project in PlatformIO.
1. Identify your serial port — on Windows this will be `COM3`, `COM9`, etc. Check Device Manager under Ports (COM & LPT)
2. Update `PORT` in `serial_test.py` to match your port
3. Run the middleware script: 

   `python src/serial_test.py`

## Expected outcomes.
` Press **spacebar** to start/stop the firing loop, **Q** to quit`