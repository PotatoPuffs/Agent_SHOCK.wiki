# Cognition 

>**Owner:** Dyandra Prins (RL Architect), Angelyn Co (Custom Environment Builder)

### Purpose

The Cognition subsystem is the decision-making core of Agent_SHOCK. A reinforcement learning agent takes the pixel error output from Perception and outputs a stimulation command → which muscle channel to fire and for how long to move the cursor toward the target.

### Approach

The agent is trained entirely in simulation using a custom OpenAI Gym environment, then deployed against the real game. This sim-to-real strategy allows for fast, safe iteration without requiring hardware for every training run.

## Environment

The custom environment is defined in `env/aiming_env.py`.

- **Observation space:** `[pixel_error, cursor_x, target_direction]` (3 floats)
- **Action space:** `{move_left, move_right, click}` (discrete, 3 actions)

>[!NOTE]
> - **Reward function:** (change to what actual code is)
> - `-|error| / screen_width` per step (continuous penalty for being off-target)
> - `+10` on successful hit
> - `-2` on miss
> - `-5` on timeout

The target moves laterally (left/right) at random intervals, mimicking aiming.pro's lateral movement drills.

<img width="768" height="432" alt="AI Project Demo Presentation_Group 14 (1)" src="https://github.com/user-attachments/assets/f32b08bf-52b7-4c1a-9c74-34f05bbd7d42" />

## Training

Training uses **PPO (Proximal Policy Optimisation)** via Stable-Baselines3.

```bash
python scripts/train.py           # headless, ~10–20 min on CPU for 500k steps
python scripts/train.py --render  # visual mode (slower)
```

**Outputs:**
- `./models/aiming_ppo.zip` — saved policy weights
- `./training_curve.png` — reward and hit-rate plot, updated every 5k steps
- `./tb_logs/` — TensorBoard logs

> [!NOTE] 
> Reward Structure (change to what the code says)

| Event | Reward |
|---|---|
| Each step (off-target) | −\|error\| / screen width |
| Hit | +10 |
| Miss | −2 |
| Timeout | −5 |

## Key Hyperparameters

| Parameter | File | Effect |
|---|---|---|
| `step_px` | `train.py` | Cursor movement speed per action |
| `target_radius` | `train.py` | Target size (larger = easier) |
| `ent_coef` | `train.py` | Entropy bonus — encourages exploration |

## Sim-to-Real Gap

Training in simulation is faster and safer, but the real environment introduces additional challenges:

- **Latency:** screen capture + inference + serial + muscle response adds ~50–100ms
- **Non-linearity:** arm doesn't move proportionally to pulse duration
- **Fatigue:** repeated stimulation reduces muscle response over time

**Mitigation:** After initial sim training, run fine-tuning sessions against the real deployment using `model.learn()` with real observations. Pre-trained sim weights give a strong starting point.

## Deployment
> [!NOTE]
> The trained policy is loaded and run in `scripts/screen_agent.py`:
> change accordingly
```bash
python scripts/screen_agent.py --dry-run --debug   # observe without acting
python scripts/screen_agent.py --click             # agent clicks, human moves
python scripts/screen_agent.py --ems --port /dev/ttyUSB0   # full EMS deployment
```