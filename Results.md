# Results

All numbers below come from the completed campaign
(`experiments/results/run_20260808_090908_sll_ttc` = 132 runs, and
`run_20260808_091857_sll_long1800` = 10 long runs) and are the same numbers
quoted in the paper.

## Gap error vs attack delay (Shahbagh topology, v3-TTC campaign, 120 s runs)

| Delay (s) | Mean |gap error| (m) |
|-----------|-----------------|
| 1 | 3.91 |
| 3 | 7.96 |
| 5 | 10.15 |
| 7 | 15.06 (max 15.39) |
| 10 | 16.90 |

- Baseline (no attack): **0.00 m** — the error is entirely attack-induced.
- 16.9 m @ 10 s = **~34 road strips** (0.5 m strips) vs a road width of ~4.8
  lanes-equivalents → the error is **~7× the lateral maneuvering space**.
- The relationship is approximately **linear in delay**, as predicted by
  ε(t) ≈ −v_leader · τ.

## 30-minute (1800 s) long runs

| Topology | Baseline speed | Attacked speed | Loss |
|----------|----------------|----------------|------|
| Shahbagh | 2.65 m/s | 1.98 m/s | 25.4% |
| Shankar-Palashi | 2.60 m/s | 2.51 m/s | 3.8% |
| Straight-Line | 0.95 m/s | 0.81 m/s | 15.5% |

Long-run gap errors: **1.53–6.76 m** (Shahbagh), **1.47–7.79 m**
(Shankar-Palashi), **1.67–7.97 m** (Straight-Line), rising with delay.

## Scenario impact (per-scenario mean |gap error|, 2 s delay)

| Scenario | Shahbagh | Shankar-Palashi | Straight-Line |
|----------|----------|-----------------|---------------|
| 0 Persistent delay | 9.32 | 8.22 | 14.97 |
| 1 Intermittent | 4.19 | 3.58 | 6.84 |
| 2 Single-shot | 0.15 | 0.11 | 0.24 |
| 3 Jitter-only | 0.83 | 0.83 | 0.83 |
| 4 Packet drop | 3.65 | 3.57 | 5.19 |
| 5 Joint | 3.36 | 3.20 | 5.66 |

(Jitter-only = 0.83 m in all topologies — a pure sensor-desync fingerprint.)

## Speed and waiting time (2 s persistent delay)

| Topology | Speed loss | Waiting time baseline → attacked |
|----------|-----------|----------------------------------|
| Shahbagh | 4.8% | 2.73 → 2.50 s |
| Shankar-Palashi | 9.6% | 1.45 → 3.73 s |
| Straight-Line | 11.8% | 1.88 → 6.87 s |

## TTC safety analysis

| Topology | TTC bias (true − perceived) | Perceived TTC < 2 s (base → attacked) | Gap overestimation rate |
|----------|-----------------------------|----------------------------------------|--------------------------|
| Shahbagh | −3.4 s | 11.6% → 18.5% | ~9.3% |
| Shankar-Palashi | −1.9 s | 16.8% → 10.1% | ~9.3% |
| Straight-Line | −9.2 s | 8.2% → 23.0% | ~9.3% |

A negative bias means the perceived TTC is *lower* than the true TTC: drivers
see a more dangerous situation than exists. A ~9.3% of samples are *over*
estimated — the dangerous direction (follower believes the gap is bigger than
reality).

## Detection metrics (DTW detector, 0% FPR operating point)

| Threshold | Shahbagh | Shankar-Palashi | Straight-Line |
|-----------|----------|-----------------|---------------|
| 0.5 m | 94.5% | 94.0% | 94.7% |

Per-scenario TPR @ 2 m threshold (Straight-Line): persistent 96.0%,
intermittent 94.9%, single-shot 98.9%, **jitter 13.4%**, packet-drop 94.3%,
joint 31.7% — jitter-only attacks are hard to detect (they also do little
harm).

## Collisions

**0 collisions** across all 3 topologies × all scenarios — consistent with the
non-lane-based regime where vehicles stop rather than crash; the harm manifests
as throughput loss, premature braking, and TTC-safety degradation rather than
hard crashes.

## Defense effectiveness

| Attack type | Estimation-error reduction (causal τ̂ vs oracle baseline) |
|-------------|------------------------------------------------------------|
| Persistent | 33–66% (oracle baseline: 21–48%) |
| Intermittent | 44% |
| Packet drop | 41% |
| Temporal median consensus | **−** (increases error; rejected) |

See [Defenses](Defenses) for details.