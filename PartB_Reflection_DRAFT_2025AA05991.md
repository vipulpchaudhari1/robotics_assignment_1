# Part B – Individual Reflection (DRAFT for the Google Form)

**CHAUDHARI VIPUL PRAKASH · 2025AA05991**

> This is a starting draft. Part B is graded individually and the rubric penalises "similarity to AI tool solutions", so rewrite it in your own words before pasting it into the form. Add a specific incident or two from your own work, and trim or extend each answer to the form's length limit.

---

## 1. Workplace Connection
*How does this assignment relate to your current or aspirational workplace? Which robotics concept(s) did you find directly applicable to your field?*

I work on BMC firmware for liquid-cooled HPC/AI server platforms, the same kind of racks and CDUs that DC-Sentinel patrols in our simulation. My day job already involves the problems the robot is meant to solve: thermal trips, coolant-leak alarms, power capping, and deciding whether a sensor reading is real or a fault. Three concepts carried over directly.

- **Sensor models as probability distributions.** A firmware sensor policy that says "trust the reading, else alarm" is a crude beam model. Mixing a "hit" term with a `z_rand` floor is a cleaner way to stop one bad I2C/PMBus sample from tripping a node.
- **Proprioceptive vs. exteroceptive cross-checks.** The IMU-vs-encoder slip flag works like comparing a board's own telemetry with an external measurement (e.g. robot thermal camera vs. BMC inlet sensor) to catch a failing sensor.
- **Noise that grows with the action.** The odometry α-terms are the same idea as error budgets that scale with load or time.

## 2. Learning Reflection
*What practical insights did you gain about robot motion or sensing from the implementation? What was the most challenging or eye-opening part?*

- **Odometry fails gently but steadily.** Over 61.5 m it drifted only ~3 %, which is still 1.9 m, enough to blame the wrong rack. Most of the error came from the few 90° turns on the wet patch, not from the long straight runs.
- **A serpentine route can hide drift.** Back-and-forth aisles partly cancelled heading error, so the end-of-route error looked better than the mid-route error. I would not have expected that without plotting σ against distance.
- **The eye-opening part was aliasing.** I expected obstacles to be the main risk to the likelihood field. It actually tolerated a crash cart and a technician well: the scan likelihood dropped by ~35 nats, but the pose estimate did not move. The real weakness was that an identical aisle 6 m away scored *exactly* the same. A clean, symmetric facility is easy to build but hard to localise in.
- **The hardest part was making the evaluation honest.** Both scenarios had to share the same noise draw, and I had to check that the closed-form motion density and the sampler agreed (I needed the δ_trans Jacobian to make the density integrate to 1). I also had to accept that the "discarded" beam model was slightly more accurate. Its real disadvantages were cost and a lower effective sample size, not robustness.

## 3. Skill Development
*How did this activity strengthen your technical or analytical thinking skills? How would you apply these skills in a future project or work situation?*

Technically, I got better at vectorising probabilistic code in NumPy and at using a distance transform both for the likelihood field and as a fast ray-caster (sphere tracing), which gave a ~9× speed-up over fine ray marching. Analytically, I learned to turn a design claim ("the likelihood field is robust to obstruction") into a measurable test with a fixed seed, a controlled A/B scenario and a number (Δ log-likelihood, posterior σ, N_eff). I also learned to report results that contradict my expectations instead of hiding them.

At work I would apply this in three ways:

- **Sensor-fault and leak detection.** Model it as a likelihood with an explicit outlier term rather than hard thresholds, and size the thresholds from measured noise.
- **Run-time noise tables.** Treat telemetry noise the way the slip flag treats α: switch it per operating condition (load, coolant state).
- **Before rollout.** Build a small simulation with ground truth first, then a "discarded alternative" baseline, so design decisions on firmware policies are backed by data rather than intuition.
