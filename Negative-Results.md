# Negative Results

This project reports its negative results in full, including one against its own
earlier claim.

## Strip quantization is exact arithmetic, not behaviour

### The claim we tested

Gap negotiation in a non-lane-based model resolves against strip occupancy, so
the number of discrete units by which perceived and true configurations differ
is `Δs ≈ ε / w_s`. The same physical error therefore spans
`w_lane / w_s = 3.5 / 0.5 = 7` times as many discrete units in a strip-based
model as in a lane-based one.

An earlier version of this work read that as a **behavioural** claim: that the
same delay therefore does proportionally more damage to a strip-based fleet. We
had asserted it without testing it.

### The ablation

We swept `w_s ∈ {0.5, 1.0, 1.75, 3.5}` m at otherwise identical delay,
car-following parameters, demand structure, fleet composition, topology and
seeds — 3,150 runs.

One complication forces the design: `w_s` is not only the perception quantum but
also the unit in which vehicles occupy the carriageway, so a 3.5 m lane model
fits **far fewer vehicles abreast** and congests at far lower demand. At equal
demand the coarse model is therefore a *different traffic state*. We crossed
`w_s` with demand so the cells have overlapping baseline speeds and induced
errors, and compared on that common ground.

### Result 1 — the arithmetic reading holds exactly

- The identity `Δs · w_s / |ε| = 1` holds to **1.006 ± 0.022** across every cell.
- Comparing finest and coarsest at **matched physical error**, the discrete
  offset ratio is **6.91** over 25 matched pairs, against the 7.0 the geometry
  predicts.

There is no doubt about this part.

### Result 2 — the behavioural reading does not survive

Regressing speed loss on the physical error, the baseline network speed and
`log w_s` across 228 attacked cells:

| Term | Coefficient | p |
|---|---:|---:|
| Physical error \|ε\| | +1.21 % per metre | < 0.001 |
| Baseline speed | −4.37 % per m s⁻¹ | < 0.001 |
| **log w_s** | **−0.96 ± 1.48** | **0.514** |

Adding the resolution term raises R² only from 0.325 to 0.326. Restricted to the
common support of induced error (3.0–14.3 m, where the two models are genuinely
comparable rather than extrapolated against each other), it does not change
(p = 0.567).

### A suggestive exception we are not powered to settle

Matching cells on baseline network speed yields 4 independent fine–coarse pairs,
all on Shahbagh — the other two topologies have no overlapping baseline-speed
range at all, which is itself part of the finding. On these, the throughput cost
per metre of error is *not* larger under fine discretisation. But the
perceived-versus-true TTC gap per metre of error is **1.64× larger**
(p = 0.023).

A plausible mechanism is that finer lateral resolution packs vehicles into more
close-following relationships, so a given perception error flips more pairs
across the two-second threshold. **We flag this as a hypothesis, not a result:**
4 pairs on one topology is precisely the regime our own replication analysis
warns against reading, and it would be inconsistent to treat it otherwise.

### What we therefore claim

Strip quantization is a statement about how a given perception error registers
in the model's discrete lateral state, and in that sense it is exact and large.
It is **not**, on this evidence, a multiplier on aggregate mobility damage, and
we **retract the behavioural reading**. Where geometry drives harm, it drives it
through leader speed.

Two caveats bound the negative result. Aggregate network speed is a coarse
instrument, and a metric keyed directly on discrete lateral state — gap
acceptance decisions, overtaking initiations, lateral placement errors — could
still carry an amplification that mean speed does not. And because `w_s` sets
capacity as well as resolution, no setting of this experiment makes the two
models carry identical traffic, so the comparison rests on statistical control
rather than a true matched pair. That limitation is intrinsic to varying lateral
resolution in any model of this family.

## Temporal median filtering makes things worse

A sliding-window median over the perceived gap is a natural first suggestion for
a corrupted sensor stream, and is cheap and parameter-free. On our traces it is
worse than doing nothing in **4,638 of 4,650** attacked runs, with a median
degradation of 24.7 % and a worst case of 427,841 %.

The reason is structural. A median over the last `k` samples returns a value
itself roughly `k/2` steps old. Against a **spatial** fault, where corrupted
samples are outliers around a correct central value, that cost is worth paying.
Against a **temporal** fault the samples are not outliers — every one is a
genuine past position — so the filter adds its own `k/2` steps of staleness on
top of the adversary's.

> No filter along the time axis can repair a fault whose whole effect is a
> displacement along that axis.

This rules out, by mechanism rather than by tuning, an entire family of
consensus-style remedies for a fault class they were never designed for. That
the conclusion is unchanged across the full parametric grid, rather than at one
operating point, is what lets us state it as a mechanism rather than an
observation.

## The detector is blind to jitter

33 % true positives, AUC 0.500 — chance. This is not a deficiency to engineer
away: jitter perturbs the reported value without making it stale, so there is no
staleness for a staleness detector to find. See [Defences](Defences) for why
this blind spot is what keeps the correction safe.
