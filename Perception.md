# Perception

>**Owner:** Amadee Thotawatta (Vision + Perception Engineer), Angelyn Co (Perception Calibration)

## Table of Contents
1. [The Full Process](#1-the-full-process)
2. [System Architecture](#2-system-architecture)
3. [File Overview](#3-file-overview)
4. [Installation and Setup](#4-installation-and-setup)
5. [Step by Step Commands](#5-step-by-step-commands)
6. [Important Parameters and Features](#6-important-parameters-and-features)


### **Purpose**

The Perception subsystem is responsible for reading the state of the game from the screen and extracting the information the RL agent needs to make decisions. 

A **Convolutional Neural Network** (CNN) acts as the "eyes" of the system — it watches the game screen in real time, detects where the crosshair and target are, and computes the error between them. That error is passed to a Reinforcement Learning (RL) agent which decides how strongly to fire an **EMS** (Electrical Muscle Stimulation) pulse through a TENS machine, physically contracting the user's forearm muscles to move the mouse towards the target.

The CNN solves a visual perception problem: given a raw screenshot of the game, determine the exact pixel position of two objects — the crosshair and the target.

**Objective:** Minimise the difference between the CNN's predicted coordinates and the true coordinates across all training frames. This is measured using Mean Squared Error (MSE).


***

## 1. The Full Process 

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

## 2. System Architecture 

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

## 3. File Overview 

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
## 4. Installation and Setup 

### Step 1 — Create a Virtual Environment

```bash
# Inside your project folder
python -m venv venv

# Activate — Windows
venv\Scripts\activate

# Activate — macOS / Linux
source venv/bin/activate
```

You will see `(venv)` at the start of your terminal prompt. Always activate before running any project commands.

### Step 2 — Install Dependencies

```bash
pip install -r requirements.txt
```

This installs:

| Package | Version | Why It Is Needed |
|---|---|---|
| `torch` | >= 2.0.0 | PyTorch — deep learning framework. Tensors, autograd, nn.Module, optimisers |
| `torchvision` | >= 0.15.0 | Image transforms used in dataset.py and inference.py |
| `numpy` | >= 1.24.0 | Array operations, colour mask arrays, coordinate arithmetic |
| `pandas` | >= 2.0.0 | Reads labels.csv into a DataFrame for the Dataset class |
| `Pillow` | >= 9.0.0 | Loads PNG frames from disk; converts mss screenshots to PIL Images |
| `opencv-python` | >= 4.7.0 | HSV colour thresholding, contour detection in collect_data.py |
| `mss` | >= 9.0.0 | Ultra-fast screen capture — reads OS display buffer directly |
| `tqdm` | >= 4.65.0 | Live progress bar during training epochs |

### Step 3 — GPU Setup (Optional but Recommended)

The default install gives the CPU-only version. If you have an NVIDIA GPU:

```bash
# Uninstall CPU version first
pip uninstall torch torchvision

# Install with CUDA 11.8
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118

# Or CUDA 12.1
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu121
```

Find the right command for your system at: https://pytorch.org/get-started/locally/

Verify GPU is detected:
```bash
python -c "import torch; print(torch.cuda.is_available()); print(torch.cuda.get_device_name(0))"
# Expected if GPU found:
# True
# NVIDIA GeForce RTX 3080
```

***
## 5. Step by Step Commands 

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
*Figure 1: collect_data.py output — 179 labelled frames saved, 5 skipped (no red target detected)*
<img width="775" height="422" alt="Collecting Data - Terminal Output" src="https://github.com/user-attachments/assets/5500aa38-1e91-4cfd-b277-7c700f0d4b17" />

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
```
*Figure 2: train.py output — 3336 frames loaded, early stopping triggered at epoch 15, best val_loss: 0.000056*
<img width="772" height="858" alt="Training CNN - Terminal Output" src="https://github.com/user-attachments/assets/399d65dd-65fb-4998-8840-71d3c7351079" />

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
*Figure 3: Validation report on 3336 frames. Crosshair localisation is strong (mean 5.4px, 100% within 20px). Target localisation is weaker (mean 258.1px) — only 23.2% of frames within 50px — indicating the model needs more training data to reliably track the target.*
<img width="911" height="532" alt="Localisation Accuracy Report - Terminal Output" src="https://github.com/user-attachments/assets/7bad150d-a1c3-4345-898d-37b167ad97dd" />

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

***

## 6. Important Parameters and Features

### Training Parameters (train.py CONFIG)

| Parameter | Default | What It Controls | Guidance |
|---|---|---|---|
| `batch_size` | 32 | Frames per weight update | Lower if GPU memory error; higher = faster but needs more memory |
| `epochs` | 50 | Max training passes | Early stopping usually triggers before this |
| `lr` | 1e-3 | Learning rate — size of each weight update step | Too high = unstable; too low = slow |
| `weight_decay` | 1e-4 | L2 regularisation — penalises large weights | Helps generalisation on small datasets |
| `patience` | 8 | Epochs without improvement before early stopping | Increase if model seems to stop too early |
| `input_h/w` | 224 | CNN input resolution | Must match across all files — do not change without retraining |

### Data Collection Parameters (collect_data.py)

| Parameter | Default | What It Controls |
|---|---|---|
| `GAME_WIDTH` | 1920 | Your screen width — adjust to match your monitor |
| `GAME_HEIGHT` | 1090 | Game viewport height (screen height minus browser chrome) |
| `GAME_TOP` | 110 | Pixels from top of screen to where game content starts |
| `fps` | 10 | Capture rate — 10fps x 120s = ~1200 raw frames per session |
| `duration_seconds` | 120 | Length of each collection session |

### Inference Parameters (inference.py)

| Parameter | Default | What It Controls |
|---|---|---|
| `FRAME_W / FRAME_H` | 1920 / 1080 | Screen resolution for denormalising coordinates |
| `target_fps` | 30 | Target inference rate — GPU needed to achieve this |
| `CAPTURE_REGION` | Full screen | Crop to game window only for better performance |

| Key | Type | Meaning |
|---|---|---|
| `cx`, `cy` | pixels | Current crosshair position |
| `tx`, `ty` | pixels | Current target position |
| `delta_x` | pixels ± | Signed horizontal distance — drives EMS direction |
| `delta_y` | pixels ± | Signed vertical distance |
| `distance` | pixels | Straight-line gap between crosshair and target |
| `target_move_x` | pixels ± | How far target moved horizontally since last frame |
| `target_move_y` | pixels ± | How far target moved vertically since last frame |
| `prev_target_direction` | +1/0/-1 | Was target moving right, still, or left |
| `prev_cursor_direction` | +1/0/-1 | Was cursor moving right, still, or left |
| `prev_action` | 0–3 | What EMS pulse level fired last frame |


***
