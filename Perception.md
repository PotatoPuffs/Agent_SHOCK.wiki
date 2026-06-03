<h1>Perception (CNN Observer)</h1>

>**Owner:** Amadee Thotawatta (Perception), Dyandra Prins (RL Architect)

<h3>Purpose</h3>

<p>The Perception subsystem locates the <strong>target</strong> and <strong>cursor/crosshair</strong> in the live <a href="https://aiming.pro/app#/training/drills/52502">aiming.pro</a> game and feeds their pixel positions to Cognition. It produces the <em>same</em> observation the RL agent was trained on, so the policy runs unchanged regardless of whether perception comes from HSV masking or this CNN.</p>

<h3>Approach</h3>

<p>The CNN is a small convolutional regressor that predicts four normalised coordinates — target <code>(tx, ty)</code> and cursor <code>(cx, cy)</code> — directly from a downscaled game frame. It is trained by <strong>imitating the HSV detector</strong> (<code>vision_hsv.py</code>): HSV auto-labels each captured frame, and the CNN learns to reproduce those coordinates from raw pixels. This removes the need for manual labelling and lets the CNN later run on frames where colour masking would be brittle.</p>

<!-- <blockquote>
  <p>[!NOTE]<br>
  The CNN can only be as accurate as the HSV labels it learns from. The reported metrics are framed as "how closely the CNN reproduces HSV", <em>not</em> ground-truth accuracy. Verify HSV detection (<code>--mode hsv_test</code> in <code>run.py</code>) before collecting, or the model trains on bad labels.</p>
</blockquote> -->

<h2>Pipeline</h2>

<p>Everything lives in one self-contained file, <code>integration/cnn_new.py</code>, with three stages for collecting data, training and evaluation, plus an importable observer class to the RL agent.</p>

<table>
  <thead>
    <tr><th>Stage</th><th>What it does</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><code>--collect</code></td>
      <td>Captures frames with <code>mss</code> while you play, auto-labels each with <code>vision_hsv.find_target</code> / <code>find_crosshair</code>, and appends normalised coordinates to <code>data_cnn/labels.csv</code> (frames saved to <code>data_cnn/frames/</code>). Frames with no detected target are skipped.</td>
    </tr>
    <tr>
      <td><code>--train</code></td>
      <td>Trains <code>CoordCNN</code> on the CSV (80/20 train/val split, MSE loss, Adam). CUDA auto-detected, CPU fallback. Saves <code>models/cnn_new.pt</code>.</td>
    </tr>
    <tr>
      <td><code>--eval</code></td>
      <td>Reports held-out pixel-error metrics (target &amp; cursor mean / p90, within-radius rate).</td>
    </tr>
    <tr>
      <td><code>RealCNNObserver</code></td>
      <td>Live observer class with the same <code>get_state()</code> contract as <code>HSVBasedObserver</code>; wired into <code>run.py --cnn real</code>.</td>
    </tr>
  </tbody>
</table>

<h2>Feeding into RL Agent</h2>

<p>The observer returns exactly what the RL agent consumes, identical to the HSV observer:</p>

<ul>
  <li><strong>Output:</strong> <code>get_state(last_dx, pulse_duration_ms)</code> &rarr; <code>(obs, target_x, cursor_x)</code></li>
  <li><strong>Observation:</strong> <code>[norm_error, norm_cursor_x, last_dx_norm, pulse_dur_norm]</code> (4 floats)</li>
  <li><strong>Coordinate space:</strong> predicted positions are normalised to the capture region, then scaled into <code>SCREEN_W</code> (1280) contract pixels — so <code>TARGET_RADIUS</code> and the agent's error term stay valid.</li>
</ul>

<h2>Configuration</h2>

<table>
  <thead>
    <tr><th>Parameter</th><th>File</th><th>Effect</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><code>CAPTURE_REGION</code></td>
      <td><code>cnn_new.py</code></td>
      <td>mss grab box <code>{top,left,width,height}</code>. Defaults to 1920&times;1200 (laptop). Set to your game window; labels are normalised to it, so it must match between collect and deploy.</td>
    </tr>
    <tr>
      <td><code>IMG_W</code> / <code>IMG_H</code></td>
      <td><code>cnn_new.py</code></td>
      <td>CNN input resolution (default 160&times;100). Smaller = faster training, slightly less precise. Retrain if changed.</td>
    </tr>
    <tr>
      <td><code>MODEL_PT</code></td>
      <td><code>cnn_new.py</code></td>
      <td>Saved weights path (<code>models/cnn_new.pt</code>).</td>
    </tr>
    <tr>
      <td><code>detect_crosshair</code></td>
      <td><code>RealCNNObserver</code></td>
      <td>If <code>False</code>, hard-codes cursor to screen centre (the crosshair is pinned at centre in this drill) and ignores the predicted cursor — frees model capacity for the target.</td>
    </tr>
    <tr>
      <td><code>--seconds</code> / <code>--fps</code></td>
      <td><code>cnn_new.py</code> (CLI)</td>
      <td>Collection duration and capture rate.</td>
    </tr>
    <tr>
      <td><code>--epochs</code></td>
      <td><code>cnn_new.py</code> (CLI)</td>
      <td>Training epochs (default 25).</td>
    </tr>
  </tbody>
</table>

<h2>Usage</h2>

<table>
  <thead>
    <tr><th>Goal</th><th>Command</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>Collect HSV-labelled data (play the game while this runs)</td>
      <td><pre><code>python integration/cnn_new.py --collect --seconds 180</code></pre></td>
    </tr>
    <tr>
      <td>Train the CNN</td>
      <td><pre><code>python integration/cnn_new.py --train --epochs 50</code></pre></td>
    </tr>
    <tr>
      <td>Evaluate (held-out pixel error)</td>
      <td><pre><code>python integration/cnn_new.py --eval</code></pre></td>
    </tr>
    <tr>
      <td>Run live through the agent loop</td>
      <td><pre><code>python run.py --mode deploy --cnn real --ems real</code></pre></td>
    </tr>
  </tbody>
</table>

Example Collection of Data:

<img width=80% alt="image (8)" src="https://github.com/user-attachments/assets/a2edaa8c-3de4-4d9a-9833-30eceb26b58c" />

Evaluating model:

<img width=80% alt="image (9)" src="https://github.com/user-attachments/assets/5bdd4d77-483d-4d62-8bd7-74fc5ec1a319" />



<h2>Evaluation Metrics</h2>

<p>Reported by <code>--eval</code> on the held-out validation split, in capture-pixel units. Error is measured against the HSV labels.</p>

<table>
  <thead>
    <tr><th>Metric</th><th>Definition</th><th>What it tells you</th><th>Better</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><code>Target mean</code></td>
      <td>Mean euclidean px distance between predicted and HSV target.</td>
      <td>The headline accuracy number — how far off the target prediction is on unseen frames.</td>
      <td>Lower</td>
    </tr>
    <tr>
      <td><code>Target p90</code></td>
      <td>90th-percentile target error.</td>
      <td>Worst-case tail. A p90 close to the mean means reliably good, not just good on average.</td>
      <td>Lower</td>
    </tr>
    <tr>
      <td><code>Cursor mean / p90</code></td>
      <td>Same, for the crosshair.</td>
      <td>Expected to be small — the crosshair barely moves from centre, so it's the easy output.</td>
      <td>Lower</td>
    </tr>
    <tr>
      <td><code>Within TARGET_RADIUS</code></td>
      <td>Fraction of frames where target error &lt; <code>TARGET_RADIUS</code>.</td>
      <td>The actionable one: on what fraction of frames the CNN would point the agent at essentially the right spot.</td>
      <td>Higher</td>
    </tr>
  </tbody>
</table>

<h3>Current result</h3>

<table>
  <thead>
    <tr><th>Metric</th><th>Value</th></tr>
  </thead>
  <tbody>
    <tr><td>Target mean / p90</td><td>33.0px / 84.0px</td></tr>
    <tr><td>Cursor mean / p90</td><td>5.9px / 12.9px</td></tr>
    <tr><td>Within TARGET_RADIUS</td><td>65.0%</td></tr>
    <tr><td>Validation frames</td><td>80 (~400 total)</td></tr>
  </tbody>
</table>

<blockquote>
  <p>[!WARNING]<br>
  <strong>Status: data-limited, not yet deployment-grade.</strong> At 33px mean / 65% within-radius the CNN would mis-aim on roughly a third of frames. Expected fixes, in priority order: (1) collect 2000+ frames with the target deliberately moved across the whole screen; (2) confirm HSV labels are clean on saved frames; (3) train longer once more data exists; (4) set <code>detect_crosshair=False</code> to spend all model capacity on the target.</p>
</blockquote>

<h2>Known Limitations</h2>

<ul>
  <li><strong>Imitation ceiling:</strong> accuracy is bounded by HSV label quality — the CNN relies on the accuracy of the data, so ensure that the data is accurate with HSV masking.</li>
  <li><strong>Region coupling:</strong> the model learns coordinates relative to the capture window it was trained on. A consistent directional offset live almost always means <code>CAPTURE_REGION</code> changed between collect and deploy &rarr; recollect or fix the region.</li>
  <li><strong>Capture backend:</strong> <code>mss</code> reads via X11; under a Wayland session (in Linux) it returns black frames. Use an Xorg session (or XWayland) for both collection and deployment, or simply use Windows, there's no requirement to use Linux for this system.</li>
  <li><strong>Data volume:</strong> the current model is undertrained; the metrics above are a baseline that will improve with collection volume.</li>
</ul>