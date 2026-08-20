# Paper Summary

A submission-ready LaTeX paper is included in `paper/` (IEEE conference
format). It compiles to **11 pages with no overfull boxes and no undefined
references** (28 references).

## Title

**Timing the Chaos: Temporal Sensor Desynchronization Attacks in Non-Lane-Based Traffic Systems**

## Structure

| Section | Content |
|---------|---------|
| I. Introduction | Motivation: non-lane-based traffic, gap-centric driving, timing attacks |
| II. Related Work | 28 refs (17 verified against public full texts); perception-security lineage + traffic-flow-level survey; two-gap paragraph; **3 comparison tables** — Table I positioning matrix (21 works), Table II qualitative, Table III quantitative |
| III. System & Threat Model | V2V + radar architecture; attacker with network-level access; 6 scenarios; FT_METHOD 4 |
| IV. Theoretical Analysis | Covariance propagation under timing jitter; strip-quantization amplification (~7×) |
| V. Evaluation Setup | DhakaSim; 3 topologies; 132-run campaign; metrics |
| VI. Results | Gap-error growth; ANOVA (F = 44.4, p < 1e-6); TTC bias (−3.4 s); speed loss (4.8–11.8%); **Topology Sensitivity (new)** |
| VII. Defenses | DTW detection (94.5% TPR @ 0% FPR); causal radar-discrepancy τ̂ estimator (33–66% persistent, 44% intermittent, 41% packet drop — beats oracle 21–48%); median consensus negative result |
| VIII. Discussion | Generalizability, limitations, future work (CARLA validation) |
| IX. Conclusion | Summary + contributions |

## Figures

1. **Fig. 1** — Threat model (TikZ, vector): attack-only V2V MITM, fresh radar;
   consequences box (premature braking, 12% speed loss, TTC bias).
2. **Fig. 2** — Gap error vs delay (perceived vs true, linear growth).
3. **Fig. 3** — ANOVA scenario means (Tukey HSD intervals).
4. **Fig. 4** — TTC CDF (true vs perceived, bias visible).
5. **Fig. 5** — TTC < 2 s violation rate vs delay.
6. **Fig. 6** — Topology comparison (3 topologies × 6 scenarios, grouped bars).

Tables: related-work comparison (Tables I–III: positioning matrix, qualitative,
quantitative), attack scenarios, topology sensitivity (tab:topology), defense
effectiveness, detection metrics.

## Result consistency (audit)

Every number in the paper was cross-checked live against
`results_summary.csv` before inclusion:

- "15.1 m @ 7 s" — verified (mean 15.06, max 15.39).
- "132 runs" across 47 configurations — verified (previously mis-stated as
  260/282 runs; corrected).
- "11–36% slower (25% on average)" — verified (scenario-dependent speed loss).
- Strip analysis: 16.9 m @ 10 s → ~34 strips vs 4.8 lanes-equivalent →
  ~7× — verified and corrected in the paper.
- TTC, waiting-time, and detection numbers — verified.

## Status

- [x] Experimental campaign complete (3 topologies)
- [x] Full analysis + figures
- [x] Paper content complete, 11 pages, 0 warnings
- [x] Number audit against raw CSVs
- [x] Topology-sensitivity section (Table + Figure 6)
- [x] Related-work expansion + verification (17 works, 28 refs, 3 comparison tables)
- [ ] Reviewer pass / English polish
- [ ] Final author list & affiliation
- [ ] Submission venue decision (DSN/NDSS/USENIX/TDSC shortlist)