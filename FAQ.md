# FAQ

### Is this a real attack, or just a simulation artefact?

The attack primitive — delaying or dropping packets on a path you already
control — needs no novel technique and is assumed available throughout the C-ITS
threat literature. What this project contributes is the *measurement* of what
that primitive does to a fleet in non-lane-based geometry, and a defence.
Everything here is simulation; see [Limitations](#what-are-the-main-limitations).

### Why does the attack cause no collisions? Isn't that a weak result?

It is a *precise* result rather than a weak one. The induced error is negative
in flowing traffic, so followers **under**-estimate their gaps and drive more
conservatively. The physical encounter gets safer while the follower's belief
about it gets worse. That identifies the attack as a stealthy denial of
throughput rather than a crash-inducing exploit, and it tells a defender what to
monitor: not collisions or true headways, but the divergence between believed
and measured headway.

### Doesn't IEEE 1609.2 already reject stale messages?

It specifies the check but leaves the acceptance window `V` to the application.
ETSI EN 302 637-2 specifies no receiver-side window at all. And no freshness
policy of any width can reject an update that was **dropped** rather than
delayed — the receiver simply keeps holding a value that was fresh when it
arrived. See [Threat Model](Threat-Model).

### Why non-lane-based traffic specifically?

Two reasons. Dense South Asian, South-East Asian and African urban traffic is
heterogeneous and non-lane-disciplined, so microsimulators of it discretise the
road into 0.5 m lateral strips rather than 3.5 m lanes — and essentially every
security study of C-ITS timing evaluates on lane-based geometry. Second, the
strips make the perception error register in seven times as many discrete units.

But note that we **tested and partly retracted** the behavioural reading of that
second point — see [Negative Results](Negative-Results).

### How does the causal estimator beat an oracle that knows the true delay?

Because the target of estimation is **displacement, not time**. The residual
measures how far the leader actually moved during the staleness window, whereas
the oracle delay must be combined with a constant-velocity assumption that fails
whenever leader speed changed during that window. In stop-and-go traffic it
changes constantly.

### The detector can't see jitter. Isn't that a hole?

It is the opposite. Jitter perturbs the reported value without making it stale,
so there is nothing for a staleness detector to find — and, crucially, nothing
for a staleness *corrector* to compensate. An ungated correction on jitter
injects an offset of its own and makes things worse. The blind spot is precisely
what stops the corrector firing where firing would hurt.

### Why 10 replications per cell, and 40 in one block?

Because we measured what was needed rather than assuming it. Seed-to-seed
variation differs by an order of magnitude between the dense network (CV 2.6 %)
and the signalised corridor (CV 27.3 %), and the smallest replication count that
detects the attack in ≥80 % of subsamples is 3 on one and 12 on the other. Our
own earlier two-replicate design returned p = 0.38 on an effect that resolves at
p < 10⁻³² with forty. See [Results](Results).

### What are the main limitations?

- **Simulation only.** DhakaSim's car-following behaviour is a model, so
  absolute magnitudes are model-consistent rather than field-validated.
- **The radar is assumed intact.** This is the load-bearing assumption of the
  defence. Against an adversary who can also degrade the radar, the correction
  loses its self-calibration and the evasion bound lapses.
- **Lateral resolution cannot be varied independently of capacity**, so the
  strip ablation rests on statistical control rather than a true matched pair.
- **Demand is scaled, not re-estimated** — a real peak also redistributes trips.
- **Effective staleness saturates** at the 10-step position buffer, so configured
  delays above ~7 s under-deliver.

### Can I reuse the code?

Yes — the novel work here (attack implementation, experiment framework, analysis
pipeline, defences, documentation) is MIT-licensed. **DhakaSim itself is
third-party academic software and is not covered by that license**; it retains
its original terms.

### Where is the paper?

Submitted to IEEE Transactions on Dependable and Secure Computing (TDSC).
The 12-page manuscript + supplementary PDFs are published as a
[GitHub Release](https://github.com/saimoon-oman/timing-the-chaos/releases).
The repository ships the campaign code, the analysis pipeline and the
verification report, which together re-derive every number.

### How do I cite this?

See `CITATION.cff` in the repository root — GitHub renders a "Cite this
repository" button from it.
