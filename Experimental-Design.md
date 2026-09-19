# Experimental Design

The design is the methodological contribution of this version of the work.
Rather than fixing traffic conditions and sweeping the attack, we **cross the
attack against the conditions**, and we treat the replication count as a
quantity to be determined rather than assumed.

## Why

The induced gap error is proportional to delay times **leader speed**. Leader
speed is not an attack parameter — it is set by how much traffic is on the road
and what kind of vehicles it consists of. Those are quantities a city varies
across a day, an adversary cannot choose, and a defender cannot fix.

A security claim measured at one demand level with a handful of random seeds is
therefore a claim about one point of a surface whose shape is the interesting
object.

## Factors

| Factor | Levels |
|---|---|
| Topology | Shahbagh (dense urban), Shankar-Palashi (junction-rich), Straight-Line (4 km corridor) |
| Traffic volume | ×0.5, ×1, ×2, ×3 of the base OD matrix |
| Traffic mix (slow/med/fast) | 80/15/5, 65/20/15, 50/25/25, 20/30/50 |
| Attack variant | none, PD, IF, SS, JO, PDr, JM |
| Delay `μ_d` | 0.5, 1, 2, 3, 5, 7, 10 s |
| Lateral resolution `w_s` | 0.5, 1.0, 1.75, 3.5 m (ablation only) |
| Replications | 10 per cell; 40 in the convergence block |

Traffic volume scales **every entry** of the origin–destination matrix by a
constant, holding the demand *structure* fixed, so the factor is intensity
alone.

## Blocks

Full crossing of every factor with every attack parameter is neither affordable
nor informative, so the campaign is organised into blocks, each isolating one
question.

| Block | Runs | Question |
|---|---:|---|
| Replication convergence | 240 | How many seeds does a claim need? |
| Traffic volume | 840 | Does demand change the attack? |
| Traffic mix | 840 | Does fleet composition change it? |
| Delay × volume | 840 | Is the dose–response itself condition-dependent? |
| Delay × mix | 840 | Same, for composition |
| Volume × mix | 960 | Do the two factors interact? |
| Attack parameters | 330 | `p_f`, `p_d`, `σ_j` sweeps |
| Extended horizon | 60 | Does 900 s change the picture? |
| Strip-vs-lane ablation | 3,150 | Does lateral resolution amplify harm? |
| **Total** | **8,100** | |

## Measurement protocol

- Each run simulates **300 s**; the first **60 s** are discarded as network
  loading warm-up. Every statistic derived from the per-vehicle trace uses only
  post-warm-up samples.
- Every attacked cell is compared against a **matched** no-attack baseline at
  the same topology, volume, mix and horizon. A speed loss is never confounded
  with a demand change.
- Per-step time-to-collision is computed for every close-following pair from
  **both** the true and the perceived gap.
- The detector's radar channel is modelled as the minimum of `N = 3` Gaussian
  readings with per-reading standard deviation 0.3 m, matching the min-of-N
  model DhakaSim already implements. Every detection threshold is calibrated on
  **unattacked baseline runs alone** and applied unchanged to attacked runs.
- All defence statistics are computed **causally**, per vehicle, using only data
  available at or before the current step.
- Intervals are 95 % confidence intervals over replications. All p-values for
  speed comparisons are Welch two-sample tests over **run-level means**, never
  over pooled samples, so the unit of analysis is the run.

## Two safeguards, both added after they caught real bugs

**A lockfile.** `results/<label>/campaign.lock` refuses to start a second
concurrent campaign process. Two campaigns sharing worker directories silently
interleave their trace writes and corrupt the data — this happened, and was
caught only because malformed CSV rows appeared that a single-process run never
produced.

**A trace-integrity assertion.** Every run asserts that the parsed trace
contains **exactly** the number of rows the simulator reported writing, and
fails the run otherwise. Silent truncation becomes a visible failure.

A third safeguard lives in the analysis: the strip-width ablation deliberately
changes the road model, so its runs are excluded from every non-ablation
statistic. Pooling them once silently deflated every speed-loss figure in a
draft, and `verify.py` now asserts the isolation explicitly.
