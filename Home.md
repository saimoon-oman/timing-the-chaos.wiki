# Home

**Timing the Chaos: Temporal Sensor Desynchronization Attacks in Non-Lane-Based Traffic Systems**

This project studies a class of **timing attacks** on vehicular sensor data in
**non-lane-based traffic** — the chaotic, lane-free driving regime common in
South Asian megacities (Dhaka, Karachi, Hanoi). In this regime, vehicles
negotiate gaps rather than follow lanes, so the *perceived gap* to the vehicle
ahead is the single most safety-critical quantity.

A malicious node on the V2V channel delays, drops, or jitters the leader's
position updates. The follower is forced to act on a stale leader position,
producing a **perceived gap error** that is amplified by the road's strip
quantization (~7×) and propagates through the car-following model into braking,
speed loss, and time-to-collision (TTC) safety violations.

## What this repository contains

| Component | Description |
|---|---|
| `dhakasim/` | Modified DhakaSim Java microsimulator with FT_METHOD 4 (temporal desync attacks) |
| `experiments/` | Full experimental campaign runner + configuration definitions |
| `analysis/` | 10 analysis scripts + all figures (statistics, TTC, defenses, topologies) |
| `defenses/` | Defense implementations: DTW detection, gap correction, delay estimator, median consensus |
| `paper/` | Submission-ready LaTeX paper (11 pages, 28 references, 3 comparison tables, 6 figures — compiles clean) |
| `presentation/` | Course presentation + full project documentation |
| `wiki/` | This wiki (source) |

## Headline results

- **Perceived gap error grows linearly with attack delay**: 3.9 m @ 1 s → 16.9 m @ 10 s (~34 road strips).
- **Perceived TTC is pessimistically biased** (mean −3.4 s at Shahbagh): drivers brake earlier than needed; under 10 s delay speed loss reaches 12%.
- **Topology sensitivity**: speed loss 4.8% (dense grid) → 11.8% (signalized straight line); persistent-delay gap error up to 15.0 m on the signalized corridor.
- **Defense stack**: detection at 94.5% TPR @ 0% FPR; causal radar-discrepancy delay estimator τ̂ enables velocity-compensated correction reducing estimation error by **33–66%** on persistent attacks (exceeding the 21–48% oracle-delay baseline); temporal-median consensus is shown to *worsen* errors (negative result).

## Getting around

- [Getting Started](Getting-Started) — build, run, reproduce
- [Threat Model](Threat-Model) — attacker model and six scenarios
- [Topologies](Topologies) — the three validated road networks
- [Experiments](Experiments) — campaign design and reproducibility
- [Results](Results) — the full result tables
- [Defenses](Defenses) — how the defense stack works and its metrics
- [Paper Summary](Paper-Summary) — paper structure and status

*Course project, CSE 6207 — Advanced Dependable and Fault-Tolerant Computer Systems, BUET MSc, 2026.*