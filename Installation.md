# Installation
 
## Which branch?
 
The project code lives on the `integration_rl_agent` branch — **not** `main`.
 
```bash
git clone -b integration_rl_agent https://github.com/PotatoPuffs/Agent_SHOCK.git
cd Agent_SHOCK
```
 
---
 
## Prerequisites
 
- Python 3.9+
- pip
- Arduino IDE (for firmware upload — actuation/hardware modes only)
- A TENS/EMS device with two independently switchable channels *(optional — use `--mode simulated` to run without hardware)*
---
 
## Python Dependencies
 
```bash
pip install -r requirements.txt
```
 
---
 
## Arduino Firmware *(hardware modes only)*
 
1. Open Arduino IDE
2. Open `hardware/ems_controller.ino`
3. Select your board and port
4. Upload
---
 
## Find Your Serial Port
 
**macOS:**
```bash
ls /dev/cu.*
```
Look for something like `/dev/cu.usbmodem101`
 
**Windows:** Check Device Manager → Ports (e.g. `COM3`, `COM10`)
 
**Linux:**
```bash
ls /dev/tty*
```
Look for `/dev/ttyACM0` or `/dev/ttyUSB0`
 
Update the port in `hardware/ems_controller.py`:
```python
SERIAL_PORT = "/dev/cu.usbmodem101"  # macOS example
SERIAL_PORT = "COM10"                 # Windows example
```
 
---
 
## Verify Installation
 
```bash
python -c "import torch, torchvision, numpy, pandas, PIL, cv2, mss, tqdm; print('All imports OK')"
```
 
Expected:
```
All imports OK
```
 