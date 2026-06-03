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

validate_localisation.py loads best_cnn.pth, reports per-object accuracy:
* Crosshair pixel error (mean, median, max)
* Target pixel error (mean, median, max)


**Step 4 — Inference**

inference.py loads best_cnn.pth, inference runs continuously while game is open:
* Captures screen every ~33ms (30 FPS target)
* Preprocesses frame identically to training
* CNN forward pass → [Cx, Cy, Tx, Ty]
* Computes Δx, Δy, Euclidean distance
* Tracks previous frame movement
* Passes game_state to rl_agent_callback


***

## System Architecture 

```
╔══════════════════════════════════════════════════════════════════╗
║                    OFFLINE — Training Phase                      ║
╠══════════════════════════════════════════════════════════════════╣
║                                                                  ║
║  ┌──────────────────┐     ┌──────────────────┐                   ║
║  │  collect_data.py │────▶│  data/frames/    │                   ║
║  │                  │     │  data/labels.csv │                   ║
║  │  mss screen cap  │     └────────┬─────────┘                   ║
║  │  HSV colour mask │              │                             ║
║  │  Auto-labelling  │              ▼                             ║
║  └──────────────────┘     ┌──────────────────┐                   ║
║                           │   dataset.py     │                   ║
║                           │  Transforms      │                   ║
║                           │  DataLoaders     │                   ║
║                           │  Train/Val split │                   ║
║                           └────────┬─────────┘                   ║
║                                    │                             ║
║                                    ▼                             ║
║                            ┌──────────────────┐                  ║
║                            │    train.py      │                  ║
║                            │  MSELoss         │                  ║
║                            │  Adam optimiser  │                  ║
║                            │  Early stopping  │                  ║
║                            └────────┬─────────┘                  ║
║                                     │                            ║
║                                     ▼                            ║
║                            ┌──────────────────┐                  ║
║                            │  best_cnn.pth    │ ← saved weights  ║
║                            └──────────────────┘                  ║
╠══════════════════════════════════════════════════════════════════╣
║                    LIVE — Inference Phase                        ║
╠══════════════════════════════════════════════════════════════════╣
║                                                                  ║
║  Game Screen                                                     ║
║      │                                                           ║
║      ▼                                                           ║
║  capture_frame()     ← mss reads OS display buffer               ║
║      │                                                           ║
║      ▼                                                           ║
║  preprocess_frame()  ← resize 224×224, normalise                 ║
║      │                                                           ║
║      ▼                                                           ║
║  AgentShockCNN()     ← load best_cnn.pth weights                 ║
║  forward pass        → [Cx, Cy, Tx, Ty] normalised               ║
║      │                                                           ║
║      ▼                                                           ║
║  Δx = Tx - Cx        ← signed horizontal pixel error             ║
║  Δy = Ty - Cy        ← signed vertical pixel error               ║
║      │                                                           ║
║      ▼                                                           ║
║  game_state dict     ← positions + distances + movement history  ║
║      │                                                           ║
║      ▼                                                           ║
║  rl_agent_callback   → action (0=none, 1=low, 2=med, 3=high)     ║
║      │                                                           ║
║      ▼                                                           ║
║  micro-ROS → ESP32 → TENS relay → forearm contraction            ║
║                                                                  ║
╚══════════════════════════════════════════════════════════════════╝
```


***

## File Overview 

| File | Phase | Purpose |
|---|---|---|
| `model.py` | Both | CNN architecture — convolutional backbone + coordinate regression head |
| `dataset.py` | Offline | Loads frames from disk, applies transforms, builds train/val DataLoaders |
| `collect_data.py` | Offline | Captures game screenshots and auto-labels target/crosshair coordinates |
| `train.py` | Offline | Full training loop — loss, optimiser, checkpointing, early stopping |
| `validate_localisation.py` | Offline | Per-object accuracy report — crosshair and target separately |
| `inference.py` | Live | Real-time screen capture → CNN → game_state → RL agent callback |
| `requirements.txt` | Setup | All Python package dependencies |


***
## Step-by-Step Commands 

### Command 1 — Verify Installation

```bash
python -c "import torch, torchvision, numpy, pandas, PIL, cv2, mss, tqdm; print('All imports OK')"
```

Expected:
```
All imports OK
```

### Command 2 — Verify CNN Architecture

```bash
python model.py
```

Expected:
```
[AgentShockCNN] Flattened feature size: 50176
Total parameters: 12,951,252
Input  shape : torch.Size([4, 3, 224, 224])
Output shape : torch.Size([4, 4])
Output min   : 0.4227
Output max   : 0.5795
Shape check PASSED ✓
```

### Command 3 — Collect Training Data

Open Aiming.Pro drill #52502 in your browser before running this.

```bash
python collect_data.py
```

Expected:
```
[collect] Auto-collecting for 120s at 10fps
Switch to your Aiming.Pro browser tab NOW — collection starts in 3s

  Frame 0198 | target=( 980, 476)  crosshair=( 960, 545) | skipped=22

[collect] Done!
  Labelled frames saved : 198
  Frames skipped        : 22  (no red target detected)
  CSV path              : data/labels.csv
  Frames directory      : data/frames/
```

Tips:
- You have 3 seconds to click on your browser window after running
- Run this command multiple times — each session appends to the same CSV
- Aim for 3000–5000 total labelled frames across all sessions
- If skipped frames are very high (>50%), the game window may not be focused
- Play naturally and move the mouse to create varied crosshair/target positions


### Command 4 — Train the CNN

```bash
python train.py
```

Expected:
```
[AimingProDataset] Loaded 786 labelled frames from 'data/labels.csv'
[build_dataloaders] Train: 669 frames | Val: 117 frames | Batch size: 32
[AgentShockCNN] Flattened feature size: 50176
[train] Model parameters: 12,951,252
[train] Training device: cpu

Epoch 1/50
  Train Loss : 0.135058 | Val Loss : 0.014156 | Pixel Error : 105.14px | LR : 1.00e-03
  ✓ Saved best model → checkpoints/best_cnn.pth

Epoch 2/50
  Train Loss : 0.011053 | Val Loss : 0.002964 | Pixel Error : 37.31px | LR : 1.00e-03
  ✓ Saved best model → checkpoints/best_cnn.pth


### Command 5 — Validate Localisation Accuracy

```bash
python validate_localisation.py
```

Expected:
```
============================================================
  CNN LOCALISATION ACCURACY REPORT
============================================================

── Euclidean Pixel Error (straight-line distance) ──────────
  Crosshair │ Mean: 4.3px   Median: 2.1px   Max: 13.6px
  Target    │ Mean: 152.7px  Median: 76.0px  Max: 538.0px

── Horizontal Error (x-axis) ────────────────────────────────
  Crosshair │ Mean: 4.2px   Median: 2.0px
  Target    │ Mean: 100.8px  Median: 48.1px

── Vertical Error (y-axis) ──────────────────────────────────
  Crosshair │ Mean: 0.7px   Median: 0.5px
  Target    │ Mean: 78.9px  Median: 10.6px

── Frames Where Prediction Lands Within Threshold ───────────
  Threshold       Crosshair       Target
  ------------------------------------
  ≤ 10       px       100.0%         4.0%
  ≤ 20       px       100.0%        13.0%
  ≤ 30       px       100.0%        22.2%
  ≤ 50       px       100.0%        36.2%
============================================================
```

Decision — is the model ready?

| Target Mean Error | Action |
|---|---|
| > 80px | Not ready — check label quality in labels.csv, then retrain |
| 30–80px | Borderline — collect more data and retrain |
| 10–30px | Acceptable — proceed to inference |
| < 10px | Excellent — proceed to inference |


### Command 6 — Run Live Inference

Only run this once validation shows acceptable accuracy.

```bash
python inference.py
```

Expected:
```
[AgentShockCNN] Flattened feature size: 50176
[load_model] Loaded checkpoint from epoch 27 | val_loss=0.002858 | pixel_error=32.42px
[inference] Starting live loop at 30 FPS target | Device: cpu
Press Ctrl+C to stop.

[Frame 00030] Δx=  +22.0px  Δy=  -24.6px  Latency=131.4ms  FPS≈7.6
[Frame 00060] Δx=  +45.3px  Δy=  -39.0px  Latency=127.6ms  FPS≈7.8
[Frame 00090] Δx=  +23.5px  Δy=  -23.0px  Latency=125.7ms  FPS≈8.0
```

Reading the output:

| Value | Example | Meaning |
|---|---|---|
| `Δx = +22.0px` | Positive | Target is 22px to the RIGHT of crosshair |
| `Δx = -41.0px` | Negative | Target is 41px to the LEFT of crosshair |
| `Δx ≈ 0px` | Near zero | Crosshair is on target — no EMS needed |
| `Latency = 131ms` | CPU-bound | Time for one full capture→preprocess→CNN cycle |
| `FPS ≈ 7.6` | CPU-bound | GPU would push this to 30–60 FPS |

Press Ctrl+C to stop.




## Components

### Screen Capture

The subsystem captures a defined region of the screen at runtime. The capture region is configurable and must be aligned to the browser game window.

- Tool: `mss` or `pyautogui` screenshot
- Configurable via `CAPTURE_REGION` in `screen_agent.py`

<img width="384" height="216" alt="AI Project Demo Presentation_Group 14" src="https://github.com/user-attachments/assets/ed4e68fc-4964-463b-801c-97045906d0fc" />

