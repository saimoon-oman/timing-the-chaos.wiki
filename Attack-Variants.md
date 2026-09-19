# Attack Variants

Six variants, chosen to separate the two mechanisms by which timing corrupts a
gap estimate — **accumulated staleness** and **value perturbation** — and to
span continuous through single-strike adversaries.

| ID | Variant | Parameterisation | Mechanism |
|----|---------|------------------|-----------|
| PD  | Persistent delay | `μ_d ∈ {0.5, 1, 2, 3, 5, 7, 10}` s, every update | Pure staleness |
| IF  | Intermittent faults | `p_f ∈ {0.1, 0.3, 0.5, 0.7}` | Random staleness |
| SS  | Single shot | One delay at t = 150 s | Isolated event |
| JO  | Jitter only | `σ_j ∈ {0.5, 1.0, 2.0}` m, truncated at ±5 m | Value perturbation, **no** staleness |
| PDr | Packet drop | `p_d ∈ {0.1, 0.3, 0.5, 0.7}` | Geometric staleness |
| JM  | Joint multi-sensor | `σ_j = 1.0` m, `p_f = 0.5`, `μ_d` swept | Both together |

## Why the ordering comes out as it does

At the reference operating point on Shahbagh, mean absolute gap error is:

| Variant | Mean \|ε\| |
|---|---:|
| Persistent delay | 11.29 m |
| Joint multi-sensor | ~6.2 m |
| Intermittent faults | ~5.8 m |
| Packet drop | ~5.3 m |
| Jitter only | 0.80 m |
| Single shot | 0.05 m |

This is exactly what the error model predicts. Variants that accumulate
staleness produce errors of order `v_leader · τ`. Jitter perturbs the reported
value **without making it stale**, so its error is bounded by `σ_j` rather than
by `v_leader · τ` — an order of magnitude smaller. A single event, averaged over
the whole measurement window, is smaller still.

## Packet drop is a delay attack in disguise

When an update is lost the receiver holds its last value, so staleness at time
`t` is the elapsed time since the last successful delivery. For independent drop
probability `p_d` per step the number of consecutive losses is geometric:

```
E[τ_stale] = p_d · Δt / (1 − p_d)
```

Drop is therefore a delay attack with **random, heavy-tailed** staleness rather
than a fixed one. That is why it produces a smaller mean error than persistent
delay at comparable parameters, and why it is not statistically separable from
intermittent delay.

## The jitter control condition

JO exists to isolate the mechanism. It has the timing statistics of a clean
stream and only the values move. If the attack's damage came from value
corruption rather than staleness, JO would look like the others. It does not —
and the detector's inability to see JO turns out to be a safety property rather
than a weakness. See [Defences](Defences).

## Implementation

All six are implemented as `FT_METHOD 4` in the modified DhakaSim. Two changes
to the simulator were required:

1. Every vehicle gains a fixed-capacity circular **position history** — at the
   start of each step, before any vehicle moves, the processor appends
   `(step, distance, speed, strip index)` for every vehicle and evicts the
   oldest. The buffer holds `B = 10` entries, serving a staleness of at most
   10 s.
2. The gap query dispatches to a temporal-desync routine that applies the attack
   only to the immediate leader, checks the attack window and strip-selectivity
   predicate, and computes the perceived gap from a **historical** rather than a
   current leader position.

Each invocation records `(ĝ, g, v_leader, v_follower)` to a trace file — the
per-vehicle data underlying every result.
