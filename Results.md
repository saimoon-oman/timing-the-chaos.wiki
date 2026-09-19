# Results

Five findings, in the order they constrain each other.

## 1. How many replications does a fleet-level claim need?

Forty independent seeds were run at the reference operating point on each
topology, with and without a 3 s persistent delay.

| Topology | CV of mean speed | n for 80 % power |
|---|---:|---:|
| Shahbagh (dense urban) | 2.6 % | 3 |
| Shankar-Palashi | 9.1 % | 12 |
| Straight-Line (corridor) | 27.3 % | 12 |

The ordering is structural. The corridor carries two origin–destination pairs
through one signalised junction, so a run's aggregate speed is dominated by how
the vehicle stream phases against the signal. The dense network averages over
110 OD pairs and 23 links.

**The consequence.** The same throughput comparison that returned **p = 0.38**
in our earlier two-replicate design is resolved at **p < 10⁻³²**, Cohen's
*d* = 4.75, at forty replicates. The effect did not change; the design did.

> A null result on a fleet-level traffic metric at n ≤ 3 is evidence about the
> experiment, not about the attack.

Perception statistics converge far faster than throughput statistics — which is
why the former replicate in this literature and the latter do not.

## 2. Traffic volume splits the attack in two

The two consequences move in **opposite** directions with demand.

| Demand | Baseline speed | Perception error | Throughput cost |
|---|---:|---:|---:|
| ×0.5 (light) | 6.17 m s⁻¹ | 11.05 m | 8.9 % |
| ×1 (moderate) | 5.85 m s⁻¹ | 11.29 m | 12.6 % |
| ×2 (heavy) | 5.21 m s⁻¹ | 10.48 m | 16.4 % |
| ×3 (saturated) | 4.69 m s⁻¹ | 9.58 m | 20.3 % |

**Perception error falls as the network congests.** This is the error model
operating directly: a stale photograph of a leader that has barely moved is very
nearly a current one. Congestion is *protective* at the level of perception.

**Throughput cost rises as the network congests.** A smaller perception error
costs more flow, because the two are separated by the network's own
nonlinearity: near capacity, a premature braking event propagates upstream
instead of being absorbed by slack.

> An adversary maximising perception corruption should attack free-flowing
> traffic; one maximising mobility damage should attack the peak. A defender
> reading only the first would protect the wrong period of the day.

## 3. Traffic mix is the stronger factor

| Mix (slow/med/fast) | Mean leader speed | Perception error |
|---|---:|---:|
| 80/15/5 (slow-dominant) | 2.15 m s⁻¹ | 8.33 m |
| 65/20/15 | 2.45 m s⁻¹ | 9.62 m |
| 50/25/25 (balanced) | 2.79 m s⁻¹ | 11.11 m |
| 20/30/50 (fast-dominant) | 4.33 m s⁻¹ | 18.12 m |

The perceived-gap error more than doubles across the sweep at a fixed 3 s delay,
while the throughput cost stays within about two percentage points — the same
decoupling as the volume result, seen from the other side.

Two consequences for deployment: the networks most exposed to perception
corruption are the **fastest-moving** ones, not the most congested; and because
heterogeneity is the defining feature of non-lane-based traffic, that exposure
is a moving target on a decadal timescale, since a fleet that motorises becomes
more vulnerable at constant attack strength.

## 4. One scalar predicts the whole grid

Volume and mix are not independent risk factors — they are two routes to one
quantity. Define the **effective staleness** realised in a cell as

```
τ_eff = E[|ε|] / E[v_leader]
```

If volume and mix act *only* through leader speed, `τ_eff` must be constant
across the grid at a fixed configured delay. It is.

| Topology | τ_eff | CV of τ_eff | r (gap error vs leader speed) |
|---|---:|---:|---:|
| Shahbagh | 3.97 s | 3.3 % | 0.9984 |
| Shankar-Palashi | 3.10 s | 4.0 % | 0.9938 |
| Straight-Line | 2.75 s | 6.8 % | 0.9921 |

Meanwhile the gap error it divides varies by a factor of 2.5 over the same
cells. The volume × mix **interaction is not significant** (F = 1.20, p = 0.29)
— the statistical signature of two factors feeding one common mediator.

**Between topologies** the constant differs (2.75–3.97 s of realised staleness
for the same configured 3 s), and the reason is instructive: the error model
integrates leader speed over the staleness window, whereas `τ_eff` divides by
its speed *now*. Where leaders are on average decelerating, as in a
junction-dense network, realised staleness exceeds the configured delay; where
they accelerate away from a signal, it falls short.

> A deployment that measures its own mean leader speed and calibrates one
> geometry-specific constant can compute the gap error a given adversarial delay
> will induce, without running a simulation.

## 5. The damage is misjudged risk, not realised risk

At the reference operating point the follower believes it is in a TTC < 2 s
situation in **20.0 %** of close-following steps when the true figure for the
same steps is **8.6 %** — a median TTC bias of **−5.09 s**.

Recomputed on the metrics prior delay studies use, over the same 2–4 s band:

| Metric | Baseline | Attacked (**true**) | Attacked (**perceived**) |
|---|---:|---:|---:|
| P(TTC < 1 s) | 4.35 % | 4.66 % | 12.67 % |
| P(DRAC > 2 m s⁻²) | 12.47 % | 7.61 % | 16.20 % |

The inversion holds on all three topologies. Prior work does not separate these
two quantities, and on our evidence the separation is where the finding lives: a
surrogate-risk increase measured on a delayed stream is a measurement of what
vehicles **believe**, while the physical encounter is getting safer at the same
time.

**Zero collisions occurred in all 8,100 runs.** This makes temporal
desynchronization a plausible stealthy denial of throughput rather than a
crash-inducing exploit — and it changes what a monitoring system should look
for. The observable is the divergence between believed and measured headway,
which no current deployment records.
