# Timing the Chaos

**Temporal Sensor Desynchronization Attacks in Non-Lane-Based Traffic Systems**

Course project for CSE 6207 — Advanced Dependable and Fault-Tolerant Computer
Systems, BUET MSc, 2026.

- **Repository:** https://github.com/saimoon-oman/timing-the-chaos
- **Project website:** https://saimoon-oman.github.io/timing-the-chaos/
- **Paper:** submitted to IEEE TDSC (12 pp. + supplementary) — PDFs in
  [Releases](https://github.com/saimoon-oman/timing-the-chaos/releases)

---

## What this project asks

Cooperative intelligent transport systems let a vehicle brake on the basis of
positions its neighbours broadcast over the air. A decade of security work has
asked whether those positions are **correct**. This project asks whether they
are **current**.

We define **temporal sensor desynchronization**: an adversary on the
vehicle-to-vehicle network path alters only the *arrival timing* of position
updates — delaying, dropping or jittering them — while every value stays
authentic and every signature verifies. Nothing is wrong with the content, so
no integrity check on content can see it.

## The error model in one line

Under a delay `τ`, the follower's V2V channel supplies the leader's position
from `τ` seconds ago while its own position is current:

```
ε(t) = ĝ(t) − g(t) = −∫[t−τ, t] v_leader(s) ds  ≈  −v_leader(t) · τ
```

Everything in this project follows from two properties of that expression: it
scales with **leader speed** rather than delay alone, and it is **negative** in
flowing traffic, so followers under-estimate their gaps and brake when they
need not.

## Start here

| Page | What it covers |
|---|---|
| [Threat Model](Threat-Model) | What the adversary can and cannot do, and why the standards do not stop it |
| [Attack Variants](Attack-Variants) | The six variants and what separates them |
| [Experimental Design](Experimental-Design) | The 8,100-run parametric campaign and why it is designed this way |
| [Results](Results) | The five findings |
| [Defences](Defences) | Detector, causal estimator, corrector, and the evasion bound |
| [Negative Results](Negative-Results) | What we could not show, including a retraction of our own claim |
| [Reproducibility](Reproducibility) | Running the campaign and verifying the numbers |
| [FAQ](FAQ) | Common questions |

## Headline numbers

| Quantity | Value |
|---|---|
| Simulation runs | 8,100 |
| Topologies | 3 |
| Gap error at a 3 s delay | 11.29 m |
| Throughput cost, moderate demand | 12.6 % |
| Perceived vs true TTC < 2 s | 20.0 % vs 8.6 % |
| Collisions, entire campaign | **0** |
| Detection at 0.1 % FPR | 99.1 % (AUC 0.992) |
| Gap error removed by correction | 67.4 % (oracle: 54.7 %) |
| Adaptive adversary confined to | 113 ms of staleness |
