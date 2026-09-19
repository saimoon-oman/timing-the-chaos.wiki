# Experiments

## Campaign design

The full campaign (`experiments/campaign.py`) crosses the attack against
traffic conditions in **blocks**, each isolating one question — **8,100 runs**
in total. See [Experimental Design](Experimental-Design) for the rationale and
the per-block run counts.

```bash
python experiments/campaign.py --label v4 --workers 3   # ~5 h on 2 cores
python experiments/campaign.py --dry-run                # print design + counts only
python experiments/campaign.py --blocks volume,mix      # a subset of blocks
```

The runner is **resumable**: every configuration is keyed by a SHA-1 hash of
its full parameter set, so completed keys are skipped on rerun. A lockfile
(`results/<label>/campaign.lock`) refuses a second concurrent campaign, and
every run asserts trace integrity (parsed rows equal simulator-reported rows).

A **330-run replication in SUMO** (`sumo_experiments/`) reproduces the sign,
ordering, and leader-speed collapse (R² = 0.996).

### Earlier single-topology runner

`experiments/run_sequential.py` (with `experiments/configs/`) runs
per-topology sweeps — 6 attack scenarios × delay configurations × repetitions
(120 s runs) plus 30-minute long runs — writing `results_summary.csv` per
timestamped folder under `experiments/results/`. It remains available for
quick single-topology checks:

```bash
python experiments/run_sequential.py --mode full --reps 2 --label my_run
```

## Measurement protocol

- Each run simulates **300 s**; the first **60 s** are discarded as network
  loading warm-up.
- Every attacked cell is compared against a **matched** no-attack baseline at
  the same topology, volume, mix, and horizon.
- Per-step time-to-collision is computed for every close-following pair from
  **both** the true and the perceived gap.
- The detector's radar channel is the minimum of N = 3 Gaussian readings
  (σ = 0.3 m); thresholds are calibrated on **unattacked baseline runs alone**.
- All defence statistics are **causal** (per vehicle, present/past data only).
- Speed comparisons use Welch two-sample tests over **run-level means**.

## Data analysis pipeline (`analysis/notebooks/`)

| # | Script | Question it answers |
|---|--------|---------------------|
| 01 | `01_gap_error_analysis.py` | Gap error vs delay; scenario means |
| 02 | `02_delay_impact.py` | Delay → speed/waiting-time regressions |
| 03 | `03_defense_comparison.py` | Defence vs baseline gap error |
| 04 | `04_topology_sensitivity.py` | Cross-topology comparison |
| 05 | `05_cf_model_interaction.py` | Car-following interaction depth |
| 06 | `06_baseline_comparison.py` | Attack vs no-attack behaviour |
| 07 | `07_statistics.py` | ANOVA + Tukey HSD |
| 08 | `08_defense_eval.py` | Defence gain per scenario |
| 09 | `09_tau_eval.py` / `09_detector_metrics.py` | Estimator accuracy (τ̂ vs true τ); detector TPR/FPR |
| 10 | `10_threat_model_figure.py` | Threat-model figure |
| 11 | `11_detector_eval.py` | Detector evaluation |
| 12–13 | `12_defense_stack.py` / `13_defense_figures.py` | Defence stack + figures |
| 14 | `14_sumo_compare.py` | SUMO cross-validation comparison |

Figures land in `analysis/figures/`.

## Key statistical results

- Reference cell (Shahbagh, 3 s persistent delay): mean |ε| = **11.29 m**
  (22.6 strips); perceived vs true TTC<2 s: **20.0% vs 8.6%**.
- Volume × mix interaction is **not significant** (F = 1.20, p = 0.29) — two
  factors feeding one mediator (leader speed, r = 0.9984).
- Convergence block: an effect that returned p = 0.38 at two replicates
  resolves at **p < 10⁻³²**, Cohen's d = 4.75, at forty replicates.
- Defence verification: **23 of 23** independent recomputation checks pass.
