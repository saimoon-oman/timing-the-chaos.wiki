# Getting Started

## Requirements

- **JDK 21+** (Eclipse Adoptium Temurin recommended)
- **Python 3.10+** with `numpy`, `scipy`, `pandas`, `matplotlib`, `seaborn`
- **LaTeX distribution** (only if you want to compile the paper)

## Build the simulator

```bash
cd dhakasim
build.bat
```

This compiles the Java sources into `dhakasim/out/` and produces a JAR.

## Run a simulation

```bash
run.bat
```

Runs DhakaSim with the active configuration in `dhakasim/input/parameter.txt`.

### Enable an attack

Edit `dhakasim/input/parameter.txt`:

```
ErrorMode On
FTMethod 4
AttackScenario 0     # 0..5, see Threat-Model
DelayMean 3.0        # seconds
```

Then run `run.bat` again. Simulation output (vehicle trajectories, gap
statistics) is written to `dhakasim/statistics/`.

## Reproduce the full campaign

```bash
python experiments/run_sequential.py --help
python experiments/run_sequential.py --mode full --reps 2 --label my_run
```

Each run gets its own timestamped folder under `experiments/results/`
(`run_<timestamp>_<label>/`) containing `results_summary.csv` and per-run
statistics.

## Run the analysis

```bash
# Gap error vs delay + scenario means + ANOVA
python analysis/notebooks/01_gap_error_analysis.py --results <run>/results_summary.csv
python analysis/notebooks/07_statistics.py --results <run>/results_summary.csv --gapdir <run> --outdir analysis/figures

# Defense evaluation + delay estimator + detector metrics
python analysis/notebooks/08_defense_eval.py --gapdir <run> --outdir analysis/figures
python analysis/notebooks/09_tau_eval.py --gapdir <run> --outdir analysis/figures
python analysis/notebooks/09_detector_metrics.py <run>

# Paper figures (01/02) and topology comparison
python analysis/notebooks/01_gap_error_analysis.py --results <run>/results_summary.csv --outdir analysis/figures
python analysis/notebooks/04_topology_sensitivity.py ...
```

## Compile the paper

```bash
cd paper
pdflatex main
bibtex main
pdflatex main
pdflatex main
```

Expected: **11 pages, no overfull boxes, no undefined references**.

## Switch topology

Topologies live in `dhakasim/topologies/`. To switch, copy the topology's
`node`, `link`, `demand`, **and `path.txt`** files into `dhakasim/input/`
(**all four files — `path.txt` is easy to forget and crashes the simulator with
a division-by-zero**). A backup of the default (Shankar-Palashi) input set is
kept at `dhakasim/topologies/backup_shankar_palashi/`.