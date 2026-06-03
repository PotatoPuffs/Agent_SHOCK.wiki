# Perception

>**Owner:** Amadee Thotawatta (Vision + Perception Engineer), Angelyn Co (Perception Calibration)

### **Purpose**

The Perception subsystem is responsible for reading the state of the game from the screen and extracting the information the RL agent needs to make decisions. 

A **Convolutional Neural Network** (CNN) acts as the "eyes" of the system — it watches the game screen in real time, detects where the crosshair and target are, and computes the error between them. That error is passed to a Reinforcement Learning (RL) agent which decides how strongly to fire an **EMS** (Electrical Muscle Stimulation) pulse through a TENS machine, physically contracting the user's forearm muscles to move the mouse towards the target.

The CNN solves a visual perception problem: given a raw screenshot of the game, determine the exact pixel position of two objects — the crosshair and the target.

**Objective:** Minimise the difference between the CNN's predicted coordinates and the true coordinates across all training frames. This is measured using Mean Squared Error (MSE).


***

## The Full Process 

**Step 1 — Collect** 

Play Aiming.Pro with collect_data.py running in background. Every 0.1 seconds:

* Screenshot captured via mss
* Red target found via HSV colour masking (OpenCV)
* Crosshair found near screen centre
* Frame saved as PNG
* Coordinates normalised and written to labels.csv

**Step 2 — Train**

`train.py` loads data from:
- `labels.csv`
- `frames/`
For each training epoch (one complete pass through the dataset):
1. DataLoader yields batches of 32 frames
2. The CNN predicts:
   ```text
   [Cx, Cy, Tx, Ty]
   ```
   Where:
   - `Cx`, `Cy` = Crosshair coordinates
   - `Tx`, `Ty` = Target coordinates
3. `MSELoss` calculates prediction error
4. `loss.backward()` computes gradients for all network weights
5. The Adam optimiser updates weights to minimise the loss
The model with the **lowest validation loss** is saved as:
```text
checkpoints/best_cnn.pth
```

**Step 3 — Validate**

validate_localisation.py loads best_cnn.pth
Reports per-object accuracy:
* Crosshair pixel error (mean, median, max)
* Target pixel error (mean, median, max)


**Step 4 — Inference**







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