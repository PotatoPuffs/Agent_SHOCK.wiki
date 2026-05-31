# Agent_SHOCK Wiki

>Welcome to the documentation hub for **Agent_SHOCK** by the Pixel Fairies. This wiki covers the full technical documentation for the project, organised by subsystem.

## Project Overview

### What is Agent_SHOCK?

Agent_SHOCK is a closed-loop human-robot hybrid system that uses reinforcement learning and electrical muscle stimulation (EMS) to control a human arm as a robotic actuator.

The system trains an RL agent to aim at moving targets in a browser-based game (aiming.pro). Rather than controlling a robotic arm or virtual cursor directly, the agent's outputs are translated into electrical pulses delivered to the human forearm via a TENS device — causing the muscles to contract and physically move the mouse.

### Motivation

Traditional cursor control interfaces rely on conscious, deliberate motor commands. Agent_SHOCK explores an alternative: can a machine *learn* to drive a human limb precisely enough to play a reflex-based game? This sits at the intersection of human-computer interaction, reinforcement learning and bioelectronics.

### System Goals

- Train an RL policy in simulation that can generalise to a real physical deployment
- Implement a safe, low-latency EMS actuation interface
- Build a perception pipeline that can identify game state from raw screen pixels
- Bridge all subsystems through a robust middleware layer

### High-Level Architecture

The system is divided into four subsystems:

1. **Perception ("The Eyes")** — reads game state from the screen
2. **Cognition ("The Brain")** — RL agent decides what action to take
3. **Middleware ("The Nervous System")** — translates decisions into hardware commands
4. **Actuation ("The Muscles")** — delivers EMS pulses to move the human arm

## Subsystem Architecture

The full data flow between subsystems in Agent_SHOCK.

### Architecture Diagram

<img width="662" height="372" alt="Screenshot 2026-05-31 at 2 27 29 pm" src="https://github.com/user-attachments/assets/5ead1286-cbd2-45b7-8143-4d8fe9e8ec68" />

### Subsystem Responsibilities

| Subsystem | Owner | Key Technologies |
|---|---|---|
| Perception | Amadee Thotawatta, Angelyn Co | OpenCV, CNN, screen capture |
| Cognition | Dyandra Prins | Stable-Baselines3, PPO, custom Gym env |
| Middleware | Osmond Lau | micro-ROS, ROS2, serial/USB |
| Actuation | Jake Nockles | Arduino, TENS, relay circuit |

### Inter-subsystem Interfaces

- **Perception → Cognition:** `(x, y)` pixel error (float tuple)
- **Cognition → Middleware:** control command `{channel: int, duration_ms: int}`
- **Middleware → Actuation:** serial message `C<0|1>D<ms>\n`
- **Actuation → Game:** physical mouse movement via EMS-driven forearm contraction


## Pages

- [Project Overview](#Project-Overview)
- [Subsystem Architecture](#Subsystem-Architecture)
- [Perception](Perception)
- [Cognition](Reinforced-Learning-Agent)
- [Middleware](Middleware)
- [Actuation](Actuation)
- [Installation](Installation)
- [Running the System](Running-the-System)
- [Team](Team)

## Quick Links

- [GitHub Repository](https://github.com/PotatoPuffs/Agent_SHOCK)
- Project Teaser Video: https://youtu.be/w6gSG5MQ9fc
- Project Portfolio Website: _[link coming soon]_
- Demo Video: _[link coming soon]_