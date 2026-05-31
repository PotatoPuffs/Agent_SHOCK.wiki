# Perception

>**Owner:** Amadee Thotawatta (Vision + Perception Engineer), Angelyn Co (Perception Support + Calibration)

### **Purpose**

The Perception subsystem is responsible for reading the state of the game from the screen and extracting the information the RL agent needs to make decisions. Specifically, it must identify the location of the target and the current cursor position, then output the pixel error between them.

### Outputs

- `(x, y)` pixel error — the distance between the cursor/crosshair and the target centre

## Components

### Screen Capture

The subsystem captures a defined region of the screen at runtime. The capture region is configurable and must be aligned to the browser game window.

- Tool: `mss` or `pyautogui` screenshot
- Configurable via `CAPTURE_REGION` in `screen_agent.py`

<img width="384" height="216" alt="AI Project Demo Presentation_Group 14" src="https://github.com/user-attachments/assets/ed4e68fc-4964-463b-801c-97045906d0fc" />

### Target Detection (CV Pipeline)

A computer vision pipeline processes each captured frame to locate the target:

- Converts frame to HSV colour space
- Applies colour thresholding to isolate target blob
- Uses blob detection or contour finding to extract target centre coordinates
- Debug mode (`--debug` flag) opens a CV window showing what the detector sees

<img width="768" height="432" alt="AI Project Demo Presentation_Group 14 (1)" src="https://github.com/user-attachments/assets/924ac94a-8647-4abd-8d1c-14c219ab9292" />

### CNN Inference

> 🚧 _CNN model integration in progress. Details to be added._

A convolutional neural network (CNN) is used to identify the target and crosshair with greater robustness than pure colour thresholding, particularly under varying game visual conditions.

- Model architecture: _[to be specified]_
- Input: cropped frame region
- Output: target bounding box or (x, y) centre

### Calibration

> 🚧 _Calibration pipeline in progress. Details to be added._

A calibration step maps screen pixel coordinates to the physical cursor space, accounting for display scaling and game window position.

## Tuning

| Parameter | Location | Effect |
|---|---|---|
| `CAPTURE_REGION` | `screen_agent.py` | Defines which part of screen to capture |
| HSV range in `detect_target_x` | `screen_agent.py` | Adjust if targets aren't detected correctly |

## Known Issues / Limitations

- Detection performance degrades if the game window is partially obscured
- HSV thresholds may need re-tuning if the game's visual theme changes
- Latency from screen capture adds ~10–30ms to the control loop