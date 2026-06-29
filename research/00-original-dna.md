# STEP 0 — The Original's DNA

Captured before any external research, so the sequel can replicate format + grade theses.

## (a) Skeleton
- **Overview** — hype framing (Optimus/Figure/1X/PI/Skild raises), "fully autonomous humanoids may be much farther away than expected."
- **1. Fundamentals** — robots = perception + planning + control; Moravec's paradox; goal = full autonomy + broad generalization ("read/write API to physical reality").
- **2. Progress**
  - 2.1 Hardware (NOT the bottleneck; form-factor → data flywheel argument; humanoids; DOF/torque/cost trade-offs)
  - 2.2 Software: 2.2.1 Perception (SLAM #1 early → #2 monocular → #3 deep-learning SLAM; "not the blocker"); 2.2.2 Planning (path + task planning; "relatively solved" via VLMs); 2.2.3 Control (the hard part: #1 classical → #2 deep RL → #3 simulation → #4 end-to-end → #5 teleop+imitation → #6 robotic transformers/VLA+ACT → #7 cross-embodiment/π0)
  - 2.3 Generalization (objects/env/reasoning/hardware generalize; **manipulation does not**; "no generalization to new manipulation skills, no indication of such skills forming at current data scales")
- **3. Future**
  - 3.1 Constraints (7 DL constraints; compute/params/energy/optimization/architecture all lifted → **DATA binds**)
  - 3.2 Data Scale (BC-Z/RT-1/ACT/π0 dataset table; "100s of trillions of tokens"; 5-finger ≫ graspers; Sora doesn't grasp physics)
  - 3.3 Data Collection (internet video = weak/pretraining-only; simulation = can't deliver true generalization; **real-world teleop = only path**)
  - 3.4 Winning Strategy (labor arbitrage; high-variance data; consumers LAST; industrial first; capital-intensive → incumbents; **Tesla wins; Figure & 1X bought by big-tech; "never bet against Elon"**)
- **4. Reflections** — 4.1 Secrecy (true SOTA unknowable; PI = public lower bound); 4.2 Nature's Engineering (converging on re-engineering the brain).
- **Resources** — per-topic folders (paper PDF + `.ipynb`), full paper bibliography.

## (b) Theses as falsifiable claims (the grading spine)
- **T1** Moravec holds: planning ~solved (VLMs); dexterous manipulation is THE wall.
- **T2** Architecture solved-enough (VLA + Action Chunking); **data not architecture** is the gap.
- **T3** Data is the binding constraint; scale needed ≈ **100s of trillions of tokens**; harder than LLMs; 5-finger ≫ graspers.
- **T4** Internet video = weak signal for manipulation (wrong angles, no matching proprioception); pretraining-only.
- **T5** Simulation can't deliver true generalization (sim-to-real gap; world models don't grasp physics — cf. Sora).
- **T6** Real-world teleop = only viable data path → forces revenue-generating high-variance deployments (flywheel); industrial first.
- **T7** Consumers are the LAST use case.
- **T8** Hardware isn't the bottleneck; a **stable** humanoid form factor is required to compound the flywheel.
- **T9** No generalization to NEW manipulation skills; "no indication of such skills forming at current data scales."
- **T10** Timelines 5–10+ yrs, capital-intensive; favors incumbents with captive revenue. **Tesla/Optimus wins; Figure & 1X likely bought by big-tech.**
- **T11** Industry secrecy → true SOTA unknowable; public frontier (PI) is a lower bound.

## (c) Methodology
First-principles "breakthrough narrative": each subsystem advances as **prior limitation → innovation → unlock → new limitation**, chronological + causal. GitHub callouts (`[!IMPORTANT]`, `[!NOTE]`) + "Capabilities & Limitations" boxes per subsystem. Demo-skeptical (demo ≠ reproduced). Quantitative grounding (dataset/episode/token counts). Per topic: paper PDF + `.ipynb` (cell 1 `# Explanation` = intuition; cell 2 `# Notes` = paper quotes + annotations + `images/notes/` screenshots).

## (d) Forward predictions w/ implied timeline
- 5–10+ years to sufficient generalization data (NOT 2–3 yrs as he first guessed).
- Consumers last; industrial/commercial first.
- Capital-intensive → big-tech buys Figure & 1X stakes.
- Tesla wins via 20-yr robotics organizational DNA + captive Tesla revenue.
- Cross-embodiment (π0) promising but won't scale to 5-finger at current data.
- World models / sim won't close the gap near-term.

## (e) Flagged unknowns / secrecy
- True SOTA unknowable (most robotics R&D proprietary; PI = public lower bound).
- Skild's "emergent capabilities" unverifiable (no public release).
- How perception/locomotion integrate end-to-end with control = unknown.
- Exact tokens-to-generalization = "impossible to predict."

## Original dataset table (to UPDATE in sequel)
| Model | Scale |
|---|---|
| BC-Z | 25,877 demos / 125 hrs / 100 tasks / 9 skills / 7 operators |
| RT-1 | 130k episodes / 700 tasks / 13 robots / 17 months |
| ACT | 50 demos/task, 6 tasks, ~120k timesteps total |
| π0 | 903M timesteps / 68 tasks → author est. ~250B tokens @250 tok/step |

Window for sequel evidence: **Dec 2024 → June 2026 only.**
