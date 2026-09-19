# Reproducibility

## Requirements

- **JDK 21+** (Eclipse Temurin recommended)
- **Python 3.10+** with `numpy scipy pandas matplotlib seaborn statsmodels`

```bash
git clone https://github.com/saimoon-oman/timing-the-chaos.git
cd timing-the-chaos
pip install numpy scipy pandas matplotlib seaborn statsmodels
```

## A single simulation

From `dhakasim/`:

```bash
java -Djava.awt.headless=true \
  -cp "out/artifacts/DhakaSim_jar/DhakaSim.jar:libraries/commons-math3-3.6.1.jar:libraries/jmathio.jar" \
  thesisfinal.DhakaSim
```

On Windows, swap the classpath separator from `:` to `;`.

Configure the run by editing `dhakasim/input/parameter.txt`:

```
ErrorMode        On     # Off = no attack
FTMethod         4      # 4 = temporal desynchronization
AttackScenario   0      # 0=PD 1=IF 2=SS 3=JO 4=PDr 5=JM, -1 = baseline
DelayMean        3.0
DelayProbability 1.0
StripWidth       0.5
SimulationEndTime 300
RandomSeed       42
SlowVehicle      50     # fleet composition, percentages
MediumVehicle    25
FastVehicle      25
```

Switch topology by copying `node.txt`, `link.txt`, `path.txt` and `demand.txt`
from the relevant directory under `dhakasim/topologies/` into
`dhakasim/input/`:

| Topology | Directory |
|---|---|
| Shahbagh | `topologies/shahbagh_main` |
| Shankar-Palashi | `topologies/shankar_palashi_updated` |
| Straight-Line | `topologies/straight_line_with_light/input` |

Traffic volume is set by scaling the third column (veh/h) of `demand.txt`.

## Output

Each run writes to `dhakasim/statistics/`. The file that matters is
`gap_errors.csv`, the per-vehicle trace:

| Column | Meaning |
|---|---|
| `simStep` | Simulation step (1 s each) |
| `leaderId`, `followerId` | Vehicle identifiers |
| `gapError` | ε = perceived − true |
| `perceivedGap` | What the follower believes (ĝ) |
| `trueGap` | Physical gap (g) |
| `leaderSpeed`, `followerSpeed` | m s⁻¹ |

## The full campaign

```bash
python3 experiments/campaign.py --label v4 --workers 3   # ~5 h on 2 cores
python3 analysis/trace_study.py
python3 analysis/compare.py
python3 analysis/analyse.py
python3 analysis/verify.py
```

Useful flags:

| Flag | Effect |
|---|---|
| `--dry-run` | Print the design and run counts without executing |
| `--blocks volume,mix` | Run a subset of blocks |
| `--workers N` | Parallel workers (keep at or below core count) |
| `--label NAME` | Output directory under `results/` |

The runner is **resumable**. Every configuration is keyed by a SHA-1 hash of its
full parameter set; completed keys are skipped on a rerun, so an interrupted
campaign continues where it stopped.

### Built-in safeguards

Both were added after they caught real bugs:

- **Lockfile.** `results/<label>/campaign.lock` refuses to start a second
  concurrent campaign. Two processes sharing worker directories silently
  interleave their trace writes and corrupt the data.
- **Trace-integrity assertion.** Every run asserts that the parsed trace
  contains exactly the number of rows the simulator reported writing, and fails
  the run otherwise.

## How the numbers are kept honest

No figure in the paper or on the project website is typed by hand.

```
runs.csv ──▶ analyse.py ──▶ facts.json ──▶ render.py ──▶ paper sections
                                     └────▶ verify.py ──▶ VERIFICATION.md
```

The paper's section sources are **templates** containing `@fact.key@`
placeholders. `render.py` substitutes them from `facts.json`; a missing or
misspelled key **aborts the render** rather than shipping a stale number.

`verify.py` independently recomputes every headline number **directly from
`runs.csv` using its own code path**, and fails loudly on any mismatch. It
currently reports **23 of 23 checks passing**.

It also asserts a structural property: that the strip-width ablation, which
deliberately changes the road model, contributes **no baseline** to any other
statistic. That check exists because pooling it once silently deflated every
speed-loss figure in a draft.

## What is not in the repository

Raw per-vehicle traces are roughly **1.8 GB** across the full campaign and are
not tracked in git. They are regenerable from the shipped configurations — the
harness reduces each trace to summary statistics and deletes it, which is why
the campaign runs in bounded disk.

The `results/` directory (gitignored, regenerable) holds the reduced per-run
table, the keyed fact set and the verification report, which together are
enough to re-derive every number without re-running the simulator. The
12-page TDSC manuscript + supplementary PDFs are published as a
[GitHub Release](https://github.com/saimoon-oman/timing-the-chaos/releases).
