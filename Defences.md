# Defences

The threat model supplies its own defence. An adversary confined to the network
path cannot touch the forward radar, so the residual between radar range and the
V2V-derived gap is a direct signature of staleness — available on board, from a
sensor the vehicle already carries.

## Stage 1 — Detection from the radar residual

The detector is one line. With residual `r(t) = g_r(t) − ĝ(t)`, threshold `θ`
and motion gate `v_min`:

```
a(t) = 1[ |v_leader(t)| > v_min ] · 1[ r(t) > θ ]
```

Deliberately minimal, because no elaborate machinery is needed once the right
quantity is examined. The motion gate suppresses the regime in which the attack
is both unobservable and harmless.

The residual is **signed** rather than absolute for a physical reason: the error
is negative in flowing traffic, so a stale V2V gap reads *short* against radar.
Taking the absolute value would fold in the radar's own negative min-of-N bias
and inflate the false-alarm rate.

### Results

| Variant | TPR at 0.1 % FPR | AUC |
|---|---:|---:|
| Persistent delay | 99.1 % | 0.992 |
| Intermittent faults | 99.2 % | 0.993 |
| Packet drop | 98.0 % | 0.980 |
| Single shot | 98.5 % | 0.985 |
| Joint multi-sensor | 69.5 % | 0.771 |
| **Jitter only** | **33.0 %** | **0.500** |

Thresholds calibrated on one topology's baseline runs land within a few
centimetres of each other across all three (0.386, 0.385, 0.389 m) — the
operating point is a property of the radar model and the strip width, not of the
road network.

## Stage 2 — Causal delay estimation

The same residual yields the delay:

```
τ̂(t) = ( g_r(t) − ĝ(t) ) / v_leader( t − τ̂(t−1) )
```

Stabilised by a trailing median over a 30-step window and exponential smoothing
with `α = 0.2`, clamped to `[0, 15]` s, discarding samples with leader speed
below 0.5 m s⁻¹. **Every operation is causal.**

### The ephemeral-pair problem

Accuracy is bounded by a structural feature of non-lane-based traffic. Across
7,594 leader–follower series on an unattacked Shahbagh run, the median series
lifetime is **4 s** and **89.6 %** of series are shorter than the 30-step
estimator window. Continuous lateral negotiation dissolves following
relationships far faster than lane discipline does, so *any* windowed temporal
estimator in this geometry works on truncated evidence.

This is a constraint the geometry imposes on the defence, symmetric to the one
it imposes on the attack.

## Stage 3 — Detector-gated velocity compensation

The correction inverts the error model, applied only to samples the detector
flags:

```
ĝ_corr(t) = ĝ(t) + v_leader(t − τ̂) · τ̂
```

On unattacked baseline runs the gate fires on **0.01 %** of samples and leaves a
residual mean error of **0.000 m** — the corrector is inert when no attack is
present, which matters because a defence that degrades the unattacked case is
not deployable.

| Candidate | Gap-error reduction, persistent delay |
|---|---:|
| Sliding-window median (k = 5) | **−20 %** (worse than nothing) |
| Fixed `τ̂ = 1` s | 26.1 % |
| Oracle, told the true delay | 54.7 % |
| **Causal `τ̂` + detector gate** | **67.4 %** |

### Two results worth stating plainly

**The estimator beats the oracle.** Not a fluke. The residual measures the
leader's *realised displacement*, whereas the oracle delay must be combined with
a constant-velocity assumption that fails whenever leader speed changed during
the staleness window. The target of estimation is displacement, not time. The
causal stack exceeds the oracle bound in 99.4 % of runs.

**Blindness to jitter is a safety property.** The detector cannot see pure
jitter because jitter has no staleness to find. That is exactly why the
corrector never fires there — on variants with no staleness to compensate, an
ungated correction injects an offset of its own, while the detector gate
suppresses it. The failure mode of the first stage is the safety property of the
second.

## Robustness across the grid

The stack is not fragile to the conditions that so strongly modulate the attack.
Gap-error reduction moves only from 73.4 % at light demand to 68.5 % at
saturated demand, and from 77.8 % at the slow-dominant mix to 64.1 % at the
fast-dominant one — a far narrower band than the attack itself spans over the
same cells. Both attack and correction are proportional to leader speed, so
their ratio is not.

## The evasion bound

A detector evaluated only against a static adversary proves little. Suppose the
adversary knows the threshold and chooses `τ` to stay silent. Staying below the
alarm requires `v_leader · τ ≤ θ`, hence:

```
τ ≤ τ_max(v_leader) = θ / v_leader     and     |ε| ≤ θ
```

The induced gap error of an evading adversary is bounded by the alarm threshold
itself, **independently of the delay it chooses and of the traffic state**.

Evaluated on the measured leader-speed distribution (mean 3.40 m s⁻¹, median
2.22, 10th–90th percentile 1.41–8.28, over 128,581 moving samples):

| At | Confined to |
|---|---|
| Mean leader speed | 113 ms of staleness |
| 90th-percentile speed | 47 ms |
| 10th-percentile speed | 274 ms |
| Induced error | ≤ 0.386 m = 0.77 strips |
| As a fraction of the unmitigated effect | **4.8 %** |

The detector therefore converts an unbounded attack into a bounded one, with the
bound set by a parameter the **defender** chooses rather than anything the
adversary controls. It also lands close to the tolerance budget the geometry
implies independently — one strip of error at mean leader speed is 147 ms of
staleness, against the 113 ms the detector enforces.

## Cost

No additional hardware, no infrastructure trust, no message-format change: a
forward radar the vehicle already carries and a position history the V2V stack
already needs, at a cost per pair per step of one subtraction, one comparison, a
30-sample running median and an exponential update.
