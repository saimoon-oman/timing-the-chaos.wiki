# Paper Summary

**Timing the Chaos: Temporal Sensor Desynchronization Attacks in
Non-Lane-Based Traffic Systems** — Saimoon Al Farshi Oman and A. B. M. Alim
Al Islam (BUET). Submitted to **IEEE Transactions on Dependable and Secure
Computing (TDSC)**: a **12-page manuscript + supplementary material**. The
PDFs are published as a [GitHub Release](https://github.com/saimoon-oman/timing-the-chaos/releases)
on this repository (manuscript sources are local-only and not tracked in git).

## Structure

| Section | Content |
|---------|---------|
| Abstract | Freshness gap in C-ITS security; six attack variants; 8,100-run campaign; four findings; radar defence; SUMO replication |
| I. Introduction | Non-lane-based traffic, gap-centric driving, timing as a security property |
| II. Related Work | CAV security, ITS attacks, V2X spoofing; gap: timing desync in non-lane-based regimes |
| III. System & Threat Model | V2V + radar architecture; network-level adversary; IEEE 1609.2 / ETSI gap analysis |
| IV. Attack Design | Six variants; FT_METHOD 4 fault injection; position-history buffer |
| V. Methodology | Block campaign design; replication analysis; measurement protocol |
| VI. Evaluation | Volume/mix collapse (r = 0.9984); TTC bias (−5.09 s); throughput cost; 0 collisions |
| VII. Defences | Radar-residual detector (99.1% @ 0.1% FPR); causal estimator; gated correction (67.4%); median negative result; evasion bound (113 ms) |
| VIII. Discussion | Retraction of strip behavioural reading; limitations; SUMO cross-validation |
| IX. Conclusion | Timing as a security-relevant property; four findings |
| Appendix / Supplementary | Ablation details; verification report (23/23 checks) |

## Headline numbers (all rendered from the facts pipeline, independently verified)

- 3 s delay → **11.29 m** perceived-gap displacement (reference cell)
- Gap error collapses onto mean leader speed at **r = 0.9984**
- TTC bias **−5.09 s**; perceived vs true sub-2-s rate **20.0% vs 8.6%**
- **0 collisions in 8,100 runs** (+ 330 SUMO replication runs, R² = 0.996)
- Detection **99.1% TPR @ 0.1% FPR (AUC 0.992)**; correction removes **67.4%**
  (oracle bound 54.7%); adaptive adversary bounded to **113 ms** staleness
- Median filtering worsens error in **4,638 of 4,650** attacked runs

## Status

- [x] Experimental campaign complete (8,100 runs + 330 SUMO)
- [x] Full analysis + figures (facts pipeline, 23/23 verification checks pass)
- [x] Manuscript complete (12 pages + supplementary)
- [x] Submitted to IEEE TDSC
