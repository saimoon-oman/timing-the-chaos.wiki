# Defenses

The defense stack targets the attack chain at three points: **detect** the
desync, **estimate** the delay, and **correct** the perceived gap.

## 1. Strip-aware DTW detection (`defenses/strip_aware_dtw.py`)

Dynamic Time Warping aligns the radar-observed trajectory with the V2V-reported
trajectory; a large warping path distance on a 0.5 m strip scale indicates
desynchronization.

- **Operating point**: 0.5 m threshold → **94.5% TPR @ 0% FPR** (Shahbagh);
  94.0% (Shankar-Palashi); 94.7% (Straight-Line).
- Per-scenario TPR @ 2 m: persistent 96.0%, intermittent 94.9%, single-shot
  98.9%, **jitter 13.4%**, packet-drop 94.3%, joint 31.7%.
- **Negative result**: jitter-only attacks are nearly undetectable by
  deviation-based detectors (they are also nearly harmless, ≤0.24 m mean error
  — a favorable trade-off).

## 2. Velocity-compensated gap correction (`defenses/gap_estimator.py`)

Correct the perceived gap using the estimated leader velocity and the estimated
delay:

```
ĝ(t) = g_perceived(t) + v_leader(t) · τ̂(t)
```

- `defenses/tau_estimator.py` implements a **causal radar-discrepancy delay
  estimator** (τ̂) — it observes the divergence between the radar channel and
  the delayed V2V stream and estimates τ online, without oracle knowledge.
- **Effect** (estimation-error reduction vs uncorrected):
  - Persistent: **33–66%** (exceeds the 21–48% reduction of an *oracle*-delay
    baseline — the estimator is better than knowing τ in advance, because it
    also adapts to residual dynamics);
  - Intermittent: 44%;
  - Packet drop: 41%.

## 3. Temporal median consensus (`defenses/temporal_median.py`) — negative result

A natural "fault-tolerant" fusion idea is to take the temporal median of recent
position reports to reject outliers.

**Result on real data: the median *increases* the estimation error.** Delayed
reports are not outliers — they are *old but valid* samples; the median of a
stale series is still stale. This negative result is documented in the paper
and rules out naive fusion for temporal-desync attacks.

## Defense architecture summary

```
radar (fresh) ─────────────┐
                           ├─> DTW detector (1) ── alarm
V2V (possibly stale) ──────┤
                           └─> τ̂ estimator (2) ──> velocity-compensated
                                                     gap correction ĝ(t)
temporal median (3) ─────── rejected (negative result)
```