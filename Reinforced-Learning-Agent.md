# Cognition 

>**Owner:** Dyandra Prins (RL Architect), Angelyn Co (Custom Environment Builder)

### Purpose

The Cognition subsystem is the decision-making core of Agent_SHOCK. A reinforcement learning agent takes the pixel error output from Perception and outputs a stimulation command → which muscle channel to fire and for how long to move the cursor toward the target.

### Approach

The agent is trained entirely in simulation using a custom OpenAI Gym environment, then deployed against the real game. This sim-to-real strategy allows for fast, safe iteration without requiring hardware for every training run.

## Environment

The custom environment is defined in `env/aiming_env.py`.

- **Observation space:** `[norm_error, norm_cursor_x, last_dx_norm, pulse_dur_norm]` (4 floats)
- **Action space:** `{left, right, click}` (discrete, 3 actions)

>[!NOTE]
> - **Reward function:**
> - `-pixel-error/screen_width` per step (continuous/proportional penalty for being off-target)
> - `+10` on successful hit
> - `-2` on miss
> - `-5` on timeout

The target moves laterally (left/right) at random intervals, mimicking [aiming.pro's](https://aiming.pro/app#/training/drills/52502) lateral movement drills. Kepp in mind that the simulator moves the cursor, whereas the real aiming.pro game, the cursor is stionary in the middle of the screen as the user moves towards the target, making it seem like the target is moving (relevant for pixel reference).

<img width="768" height="432" alt="AI Project Demo Presentation_Group 14 (1)" src="https://github.com/user-attachments/assets/f32b08bf-52b7-4c1a-9c74-34f05bbd7d42" />

## Training

Training uses **PPO (Proximal Policy Optimisation)** via Stable-Baselines3.

```bash
python scripts/train.py           # headless, ~5-10 min on CPU for 250k steps
python scripts/train.py --render  # visual mode (much much slower)
```

**Outputs:**
- `./models/aiming_ppo.zip` — saved policy weights (can change the name in global variable)
- `./tb_logs/` — TensorBoard logs

**Reward Structure** (set in AimingEnv.step() function)

| Event | Reward |
|---|---|
| Each step (off-target) | −\|error\| / screen width |
| Hit | +10 |
| Miss | −2 |
| Timeout | −5 |

## Key Hyperparameters

<table>
  <thead>
    <tr>
      <th>Parameter</th>
      <th>File</th>
      <th>Effect</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>MEAN_PEAK</code> / <code>MEAN_TROUGH</code></td>
      <td><code>aiming_env.py</code></td>
      <td>Average cursor displacement per right / left pulse (px). Uses data collected from sampling average left and right movements generated from the EMS controller to provide inconsistent movements as would be reflected in the real run through.</td>
    </tr>
    <tr>
      <td><code>STD_PEAK</code> / <code>STD_TROUGH</code></td>
      <td><code>aiming_env.py</code></td>
      <td>Std-dev of right / left displacement (see above).</td>
    </tr>
    <tr>
      <td><code>P_NO_RESP</code></td>
      <td><code>aiming_env.py</code></td>
      <td>Probability a pulse produces zero movement (fatigue / poor contact).</td>
    </tr>
    <tr>
      <td><code>std_scale</code></td>
      <td><code>aiming_env.py</code> (ramped by <code>CurriculumCallback</code> in <code>run.py</code>)</td>
      <td>Multiplier on the std terms, ramped 0→1 over training. The curriculum knob: agent learns deterministically first, then under full randomised noise.</td>
    </tr>
    <tr>
      <td><code>TARGET_RADIUS</code></td>
      <td><code>interfacing.py</code></td>
      <td>Hit threshold in px (also <code>target_radius</code> arg to <code>AimingEnv</code>). Larger = easier to score a hit but should match the aiming.pro game target size as much as possible.</td>
    </tr>
    <tr>
      <td><code>SCREEN_W</code></td>
      <td><code>interfacing.py</code></td>
      <td>Playfield width; normalisation base for the observation.</td>
    </tr>
    <tr>
      <td><code>max_steps</code></td>
      <td><code>run.py</code> (<code>train()</code> / eval)</td>
      <td>Steps per episode before truncation. Episode length / horizon.</td>
    </tr>
    <tr>
      <td><code>learning_rate</code></td>
      <td><code>run.py</code> (PPO)</td>
      <td>Optimiser step size. Too high = unstable, too low = slow convergence.</td>
    </tr>
    <tr>
      <td><code>ent_coef</code></td>
      <td><code>run.py</code> (PPO)</td>
      <td>Entropy bonus — encourages exploration, discourages premature collapse to one action.</td>
    </tr>
    <tr>
      <td><code>clip_range</code></td>
      <td><code>run.py</code> (PPO)</td>
      <td>PPO trust-region clip. Caps how far the policy moves per update; stability lever.</td>
    </tr>
    <tr>
      <td><code>--steps</code></td>
      <td><code>run.py</code> (CLI)</td>
      <td>Total training timesteps; also affects the curriculum ramp timescale.</td>
    </tr>
  </tbody>
</table>

## Deployment
There are a couple different modes you can run the RL Agent in depending on if you want to full end-to-end with real CNN and EMS connected, or all simulations based. I've written down the different modes here with explanations as to what the parameters do:
<h3>Run Modes</h3>
<table>
  <thead>
    <tr><th>Mode</th><th>What it does</th><th>Hardware needed</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><code>train</code></td>
      <td>Trains the PPO agent in <code>AimingEnv</code> (pure sim, with the EMS-noise curriculum). Saves to <code>MODEL_PATH</code>.</td>
      <td>None</td>
    </tr>
    <tr>
      <td><code>eval</code></td>
      <td>Evaluates the saved model. With <code>--baselines</code>, runs the headless multi-seed evaluation + Random/Heuristic comparison (<code>evaluate_full</code>); otherwise a simple evaluation showing mean hits and reward (<code>evaluate</code>).</td>
      <td>None</td>
    </tr>
    <tr>
      <td><code>test_deploy</code></td>
      <td>Runs the trained model against <code>AimingEnv</code> as a "perfect observer", driving a sim or real EMS. Isolates EMS testing from perception.</td>
      <td>EMS optional</td>
    </tr>
    <tr>
      <td><code>deploy</code></td>
      <td>The live loop: observer &rarr; agent &rarr; EMS, every frame. Component combo set by <code>--cnn</code> / <code>--ems</code>.</td>
      <td>Depends on flags</td>
    </tr>
    <tr>
      <td><code>hsv_test</code></td>
      <td>Grabs one frame and saves an annotated <code>hsv_debug.png</code> to verify HSV detection / capture region before going live.</td>
      <td>None</td>
    </tr>
  </tbody>
</table>

<h3>CNN/EMS Flag Options (<code>deploy</code> mode)</h3>
<p><code>--cnn</code> picks the observer (where the observation comes from); <code>--ems</code> picks the actuator (where the action goes).</p>

<table>
  <thead>
    <tr><th>Flag</th><th>Option</th><th>Behaviour</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><code>--cnn sim</code></td>
      <td><code>SimulatedCNNObserver</code></td>
      <td>Random static target, no screen capture. Cursor tracked internally from sim EMS displacements.</td>
    </tr>
    <tr>
      <td><code>--cnn hsv</code></td>
      <td><code>HSVBasedObserver</code></td>
      <td>Real screen capture + HSV masking to locate target/crosshair. Interim stand-in for the CNN.</td>
    </tr>
    <tr>
      <td><code>--cnn real</code></td>
      <td><code>RealCNNObserver</code></td>
      <td>CNN Agent (screen capture), semi-successfully implementation, CNN works, but it could be better.</td>
    </tr>
    <tr>
      <td><code>--ems sim</code></td>
      <td><code>SimulatedEMSController</code></td>
      <td>Prints actions, samples stochastic displacement, feeds it back as <code>last_dx</code>. No hardware.</td>
    </tr>
    <tr>
      <td><code>--ems hsv</code></td>
      <td><code>HSVEMSController</code></td>
      <td>Live HSV-driven EMS output path.</td>
    </tr>
    <tr>
      <td><code>--ems real</code></td>
      <td><code>RealEMSController</code></td>
      <td>Arduino serial over <code>ARDUINO_PORT</code>, with command deduplication (only re-sends on action change).</td>
    </tr>
  </tbody>
</table>

<h3>Common CLI Calls</h3>
<table>
  <thead>
    <tr><th>Goal</th><th>Command</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>Train</td>
      <td><pre><code>python run.py --mode train --steps 250000</code></pre></td>
    </tr>
    <tr>
      <td>Train with live pygame window (much slower)</td>
      <td><pre><code>python run.py --mode train --render</code></pre></td>
    </tr>
    <tr>
      <td>Evaluate (headless, with random and optimal/heuristic baselines)</td>
      <td><pre><code>python run.py --mode eval --baselines --seeds 5 --episodes 10</code></pre></td>
    </tr>
    <tr>
      <td>Evaluate (basic, simple mean reward and hits per episode)</td>
      <td><pre><code>python run.py --mode eval</code></pre></td>
    </tr>
    <tr>
      <td>Fully simulated deploy — no browser, no hardware</td>
      <td><pre><code>python run.py --mode deploy --cnn sim --ems sim</code></pre></td>
    </tr>
    <tr>
      <td>Test HSV perception live, either hsv or real EMS</td>
      <td><pre><code>python run.py --mode deploy --cnn hsv --ems hsv</code></pre></td>
    </tr>
    <tr>
      <td>Isolate EMS testing (perfect observer)</td>
      <td><pre><code>python run.py --mode test_deploy --ems sim
python run.py --mode test_deploy --ems real</code></pre></td>
    </tr>
    <tr>
      <td>Verify HSV detection before a live run</td>
      <td><pre><code>python run.py --mode hsv_test</code></pre></td>
    </tr>
    <tr>
      <td>Live closed loop on a person, using HSV as CNN was not implemented</td>
      <td><pre><code>python run.py --mode deploy --cnn hsv --ems real</code></pre></td>
    </tr>
  </tbody>
</table>

<h2>Evaluation Metrics</h2>

<p>Reported by <code>evaluate_full</code> as mean &plusmn; std across seeds. Columns in the output table: PPO (trained) vs the Random floor and Heuristic reference.</p>

<table>
  <thead>
    <tr><th>Metric</th><th>Definition</th><th>What it tells you</th><th>Better</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><code>Reward/ep</code></td>
      <td>Total shaped reward per episode.</td>
      <td>Sanity check / training-progress signal only.</td>
      <td>Higher</td>
    </tr>
    <tr>
      <td><code>Hits/ep</code></td>
      <td>Successful clicks per episode.</td>
      <td>Raw task throughput. Tight std across seeds = consistency.</td>
      <td>Higher</td>
    </tr>
    <tr>
      <td><code>Accuracy</code></td>
      <td>hits / total clicks.</td>
      <td>Precision the raw hit-count hides. 1.00 = every click lands; low values mean speculative clicking.</td>
      <td>Higher</td>
    </tr>
    <tr>
      <td><code>Clicks/hit</code></td>
      <td>Total clicks &divide; hits (inverse of accuracy).</td>
      <td>How many clicks it takes to score one hit. 1.00 = no wasted clicks.</td>
      <td>Lower</td>
    </tr>
    <tr>
      <td><code>Pulses/hit</code></td>
      <td>Total EMS pulses (moves + clicks) &divide; hits.</td>
      <td>The EMS-specific cost metric — every pulse is a real shock, so fewer per hit is gentler and more efficient.</td>
      <td>Lower</td>
    </tr>
    <tr>
      <td><code>ClickErr px</code></td>
      <td>Mean distance (px) from target centre <strong>at the instant of clicking</strong>.</td>
      <td>Quality of aim — how well-centred it was when it fired, not how it travelled.</td>
      <td>Lower</td>
    </tr>
    <tr>
      <td><code>Steps/hit</code></td>
      <td>Mean sim steps from a target spawning to it being hit.</td>
      <td>Time-to-hit efficiency. (For Random this is noisy — few hits means few, erratic samples and a large std.)</td>
      <td>Lower</td>
    </tr>
  </tbody>
</table>
<p align="center"><img width="954" height="268" alt="image" src="https://github.com/user-attachments/assets/3c4a90e1-3883-4b84-9e41-a0c658a42ac5" /><br><em>Example of Evaluation</em></p>
<em>Example of Evaluation</em>


## Sim-to-Real Gap

Training in simulation is faster and safer, but the real environment introduces additional challenges:

- **Latency:** screen capture + inference + serial + muscle response adds ~50–100ms
- **Fatigue:** repeated stimulation reduces muscle response over time

Keep these in mind if you're trying out this system!