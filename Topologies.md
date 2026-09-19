# Topologies

The attack's impact is validated across **three road networks** spanning the
traffic-regime space of Dhaka. Files for each topology (nodes/links/demands/paths)
live in `dhakasim/topologies/`; the active set is copied into `dhakasim/input/`.

| Topology | Type | Directory |
|----------|------|-----------|
| **Shahbagh** | Dense urban grid (110 OD pairs, 23 links) | `topologies/shahbagh_main` |
| **Shankar-Palashi** | Junction-rich arterial corridor | `topologies/shankar_palashi_updated` |
| **Straight-Line** | 4 km single-carriageway corridor with a signalised junction | `topologies/straight_line_with_light/input` |

A backup of the Shankar-Palashi input set is kept at
`dhakasim/topologies/backup_shankar_palashi/`.

## Replication behaviour differs by an order of magnitude

Forty independent seeds at the reference operating point (with and without a
3 s persistent delay):

| Topology | CV of mean speed | n for 80% power |
|---|---:|---:|
| Shahbagh (dense urban) | 2.6% | 3 |
| Shankar-Palashi | 9.1% | 12 |
| Straight-Line (corridor) | 27.3% | 12 |

The corridor carries two origin–destination pairs through one signalised
junction, so a run's aggregate speed is dominated by how the vehicle stream
phases against the signal. The dense network averages over 110 OD pairs and
23 links.

## One scalar predicts all three

Effective realised staleness `τ_eff = E[|ε|] / E[v_leader]` at the reference
point:

| Topology | τ_eff | CV of τ_eff | r (gap error vs leader speed) |
|---|---:|---:|---:|
| Shahbagh | 3.97 s | 3.3% | 0.9984 |
| Shankar-Palashi | 3.10 s | 4.0% | 0.9938 |
| Straight-Line | 2.75 s | 6.8% | 0.9921 |

Between topologies the constant differs (2.75–3.97 s of realised staleness for
the same configured 3 s): the error model integrates leader speed over the
staleness window, whereas `τ_eff` divides by its speed *now*. Where leaders
are on average decelerating (junction-dense network), realised staleness
exceeds the configured delay; where they accelerate away from a signal, it
falls short.

## Take-aways

1. **The same attack, three regimes.** Volume × mix move the gap error by a
   factor of 2.5×, yet mean leader speed collapses every cell of every
   topology onto one line — a deployment that measures its own mean leader
   speed and calibrates one geometry-specific constant can compute the gap
   error a given delay will induce, without running a simulation.
2. **Jitter-only attacks are nearly harmless** (sub-metre errors) and the
   detector's blindness to them is a safety property — see
   [Defences](Defences).
3. **Detection thresholds transfer across topologies** (0.386, 0.385, 0.389 m):
   the operating point is a property of the radar model and the strip width,
   not of the road network.
4. **Zero collisions on all three topologies** across the full 8,100-run
   campaign.
