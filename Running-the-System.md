# Running the System

> 🚧 **This page is a placeholder. Full run instructions will be added once the system is finalised.**

## Step 1 — Train the agent (simulation)

```bash
python scripts/train.py
# or with visualisation:
python scripts/train.py --render
```

Output: `./models/aiming_ppo.zip`

## Step 2 — Test against the real game (no EMS)

Open aiming.pro in your browser and keep it in the foreground.

```bash
# Observe only — no clicking
python scripts/screen_agent.py --dry-run --debug

# Agent clicks
python scripts/screen_agent.py --click
```

## Step 3 — Full EMS deployment

> ⚠️ Complete the [Safety Checklist](Actuation-EMS#safety-checklist) before this step.

```bash
python scripts/screen_agent.py --ems --port /dev/ttyUSB0
# Windows: --port COM3
```

## Demo

- 🎥 **Demo video:** https://potatopuffs.github.io/Agent_SHOCK/videos.html
- 🌐 **Live demo / portfolio:** https://potatopuffs.github.io/Agent_SHOCK/ 