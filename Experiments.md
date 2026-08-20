# Experiments

## Campaign design

The full campaign (`experiments/run_sequential.py`) executes, per topology:

- **Mode `full`**: 6 attack scenarios × (baseline + 8 delay configurations) ×
  **2 repetitions** → **132 runs** per topology (120 s simulated time each),
  with each configuration identified by `config_id` and a fixed `random_seed`.
- **Mode `long`**: 30-minute (1800 s) runs across the delay sweep (1–10 s) +
  baseline → **10 runs** per topology, for long-horizon effects.

Run A (`run_20260808_090908_sll_ttc`): 132/132 completed, 0 failures.
Run B (`run_20260808_091857_sll_long1800`): 10/10 completed.

### Why 132 runs?

Per topology, the campaign executes **132 runs across 47 configurations**:
6 attack scenarios × delay sweep (0.5–10 s) × 2 repetitions, plus
2 baseline (no-attack) runs — each with 120 s simulated time and a fixed
deterministic `random_seed` per configuration.

### ANOVA results (Shahbagh, |gap error|)

- **Scenario effect:** F = 44.4, p < 1e-6 — scenario differences are highly
  significant.
- **Delay effect:** F = 15.8, p < 1e-4.

## Reproducibility

```bash
python experiments/run_sequential.py --mode full --reps 2 --label my_run
```

- Deterministic seeds; results are written under
  `experiments/results/run_<timestamp>_<label>/`.
- Each run's `results_summary.csv` row records: `config_id`, `attack_scenario`,
  `error_mode`, `delay_mean`, `random_seed`, `repetition`, speeds (avg,
  motorized, non-motorized), waiting times, `gap_error_count`,
  `gap_error_max`, `gap_error_mean_abs`, `collision_count`, `accident_count`,
  `elapsed_seconds`, `status`.
- Timeout per run: `max(300 s, 0.4 × simulation_end + 120 s)` — required
  because 1800 s runs take up to 312 s of wall time.

## Data analysis pipeline (`analysis/notebooks/`)

| # | Script | Question it answers |
|---|--------|---------------------|
| 01 | `gap_error_analysis.py` | How does gap error grow with delay? Scenario means, paper Fig. |
| 02 | `delay_impact.py` | Delay → speed/waiting-time regressions |
| 03 | `defense_comparison.py` | Defense vs baseline gap error |
| 04 | `topology_sensitivity.py` | Cross-topology comparison (3 topologies) |
| 05 | `cf_model_interaction.py` | Car-following interaction depth |
| 06 | `baseline_comparison.py` | Attack vs no-attack behavior |
| 07 | `statistics.py` | ANOVA + Tukey HSD on gap error and delay |
| 08 | `defense_eval.py` | Defense gain per scenario (median/vcomp) |
| 09 | `detector_metrics.py` | TPR @ 0% FPR for the DTW detector |
| 09 | `tau_eval.py` | Delay-estimator accuracy (τ̂ vs true τ) |
| 10 | `threat_model_figure.py` | Reproduce the TikZ threat-model figure |

## Key statistical results

- **ANOVA** on |gap error| — scenario: F = 44.4, p < 1e-6; delay: F = 15.8,
  p < 1e-4 (verified against results_summary.csv).
- Gap-error distributions confirm **negative-mean error** (perceived gap < true
  gap) with a heavy tail on the dangerous positive side.