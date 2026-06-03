# Actuation 

> **Owner:** Jake Nockles (Hardware Systems Engineer)

### Purpose

The Actuation subsystem is the physical interface between the digital control system and the human body. It receives serial commands from the Middleware and delivers precisely timed electrical pulses to the forearm muscles via a TENS device, causing the arm to move the mouse laterally.

### How It Works
1. The Arduino MCU receives a serial command (e.g. `C0D50\n`)
2. It triggers the corresponding relay for the specified duration
3. The relay connects/disconnects the TENS output channel to the electrodes on the forearm and hand
4. The electrical pulse causes the target muscle group to contract
5. The forearm movement physically moves the mouse cursor left or right and the finger movement clicks the mouse

## Hardware Components
| Component | Purpose |
|---|---|
| Arduino Uno | Microcontroller — parses commands and switches relays |
| 3× relay modules | Electronic switches for each TENS channel |
| TENS / EMS unit | Generates the electrical stimulation waveform |
| Electrode pads (×6) | Deliver current to forearm and hand muscle groups — 2 per channel |

## Wiring
```
L = Left movement electrodes
R = Right movement electrodes
C = Click movement electrodes
T = TENS units
```
<img width="526" height="532" alt="image" src="https://github.com/user-attachments/assets/dd6e3a40-a6df-4cc3-ab88-a95d3789c8d2" />


## Electrode Placement

- three electrode pairs, one per muscle group
- Target muscle groups: **forearm flexors** (cursor left) and **forearm extensors** (cursor right) and **Right index finger flexor** (Left click)
- Placement: forearm and hand only — never near the chest, heart, or head/neck

<img width="4284" height="5712" alt="IMG_0923" src="https://github.com/user-attachments/assets/ed0da63e-9f98-4e42-9309-73e12b3f1479" />


## Firmware

The Arduino firmware is in `env/ems_controller.ino`.

Key firmware behaviours:
- Parses incoming serial messages (`C<channel>D<duration>`)
- Activates the specified relay for the given duration
- Enforces a minimum cooldown between activations to prevent over-stimulation
- Hard caps pulse duration at 800ms

## Safety Checklist

> ⚠️ **Read and complete this checklist before every EMS testing session.**

- [ ] TENS intensity verified LOW before connecting to person (start at level 5)
- [ ] Max pulse duration in firmware: 800ms
- [ ] Cooldown in firmware: ≥ 500ms
- [ ] Stimulation site: forearm and hand only (extensor/flexor digitorum)
- [ ] No stimulation near heart, across chest, or near head/neck
- [ ] Second person present during first EMS session
- [ ] Participant has been briefed and has given consent

## Known Issues / Limitations

- Muscle fatigue reduces response amplitude over repeated sessions
- Response latency from MCU relay to physical movement: ~20–40ms