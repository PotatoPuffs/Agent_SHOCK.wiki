# Running the System
 
> All commands assume you are on the `integration_rl_agent` branch.
> See [Installation](Installation) first if you haven't set up yet.
 
---
 
## Run Modes
 
| Mode | What it does | Hardware needed |
|---|---|---|
| `train` | Trains the PPO agent in simulation with EMS-noise curriculum. Saves to `MODEL_PATH`. | None |
| `eval` | Evaluates the saved model. Add `--baselines` for full multi-seed comparison vs Random/Heuristic. | None |
| `test_deploy` | Runs trained model against sim as a "perfect observer". Isolates EMS testing from perception. | EMS optional |
| `deploy` | Live loop: observer → agent → EMS every frame. Component combo set by `--cnn` / `--ems` flags. | Depends on flags |
| `hsv_test` | Grabs one frame and saves `hsv_debug.png` to verify HSV detection before going live. | None |
 
---
 
## CNN / EMS Flag Options (`deploy` mode)
 
`--cnn` sets the observer (where observations come from). `--ems` sets the actuator (where actions go).
 
| Flag | Option | Behaviour |
|---|---|---|
| `--cnn sim` | SimulatedCNNObserver | Random static target, no screen capture. Cursor tracked internally. |
| `--cnn hsv` | HSVBasedObserver | Real screen capture + HSV masking to locate target/crosshair. |
| `--cnn real` | RealCNNObserver | Full CNN inference from screen capture. |
| `--ems sim` | SimulatedEMSController | Prints actions, samples stochastic displacement. No hardware. |
| `--ems hsv` | HSVEMSController | Live HSV-driven EMS output. |
| `--ems real` | RealEMSController | Arduino serial — real EMS hardware. |
 
---
 
## Common Commands
 
### Train
```bash
python run.py --mode train --steps 250000
```
 
### Train with live pygame window (much slower)
```bash
python run.py --mode train --render
```
 
### Evaluate — full baselines comparison
```bash
python run.py --mode eval --baselines --seeds 5 --episodes 10
```
 
### Evaluate — basic mean reward and hits
```bash
python run.py --mode eval
```
 
### Fully simulated — no browser, no hardware
```bash
python run.py --mode deploy --cnn sim --ems sim
```
 
### Test HSV perception live with HSV EMS
```bash
python run.py --mode deploy --cnn hsv --ems hsv
```
 
### Isolate EMS testing (perfect observer)
```bash
python run.py --mode test_deploy --ems sim
python run.py --mode test_deploy --ems real
```
 
### Verify HSV detection before a live run
```bash
python run.py --mode hsv_test
```
 
### Live closed loop on a person (HSV perception + real EMS)
```bash
python run.py --mode deploy --cnn hsv --ems real
```
 
---
 
## Training the CNN (Perception)
 
Required before using `--cnn real` mode:
 
```bash
# Step 1 — collect training data (open aiming.pro in your browser first)
python perception/collect_data.py
 
# Step 2 — train the CNN
python perception/train.py
 
# Step 3 — validate accuracy
python perception/validate_localisation.py
```
 
### Live closed loop on a person (CNN perception + real EMS)
```bash
python run.py --mode deploy --cnn real --ems real
```

---
 
## Demo
 
- 🎥 **Demo videos:** https://potatopuffs.github.io/Agent_SHOCK/videos.html
- 🌐 **Portfolio:** https://potatopuffs.github.io/Agent_SHOCK
 