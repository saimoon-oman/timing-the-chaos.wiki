# Topologies

The attack's impact is validated across **three road networks** that span the
traffic-regime space of Dhaka:

| Topology | Type | Nodes | Links | Demands | Baseline speed | Why it matters |
|----------|------|-------|-------|---------|----------------|----------------|
| **Shahbagh** | Dense urban grid | 33 | 27 | 38 | 3.94 m/s | Highly constrained lateral space; classical dense regime |
| **Shankar-Palashi** | Arterial corridor with signalized cross-roads | 19 | 19 | 92 | 4.80 m/s | Long main corridor + crossings; higher demand |
| **Straight-Line** | 4 km single carriageway with traffic lights | 3 | 2 | 2 | 3.57 m/s | Minimal lateral freedom; stop-and-go platoons at signals |

Files for each topology (nodes/links/demands/paths) live in
`dhakasim/topologies/`. The active set is in `dhakasim/input/`; the
Shankar-Palashi input backup is kept at
`dhakasim/topologies/backup_shankar_palashi/`.

## Topology sensitivity (persistent delay, 2 s, 120 s runs)

| Metric | Shahbagh | Shankar-Palashi | Straight-Line |
|--------|----------|-----------------|---------------|
| Baseline speed (m/s) | 3.94 | 4.80 | 3.57 |
| Attacked speed (m/s) | 3.75 | 4.34 | 3.15 |
| **Speed loss** | **4.8%** | **9.6%** | **11.8%** |
| Waiting time baseline/attacked (s) | 2.73 / 2.50 | 1.45 / 3.73 | 1.88 / 6.87 |
| Persistent-delay gap error (m) | 9.32 | 8.22 | **14.97** |
| Intermittent gap error (m) | 4.19 | 3.58 | 6.84 |
| Jitter gap error (m) | 0.15 | 0.11 | 0.24 |
| Packet-drop gap error (m) | 3.65 | 3.57 | 5.19 |
| Joint gap error (m) | 3.36 | 3.20 | 5.66 |
| **TTC bias (true vs perceived)** | **−3.4 s** | **−1.9 s** | **−9.2 s** |
| Perceived TTC < 2 s (baseline → attacked) | 11.6% → 18.5% | 16.8% → 10.1% | 8.2% → 23.0% |
| Detection TPR @ 0% FPR | 94.5% | 94.0% | 94.7% |
| Collisions (all scenarios) | 0 | 0 | 0 |

> Note: the Shahbagh baseline already has a high perceived-TTC<2s rate
> (11.6%) because of dense stop-and-go traffic; the *relative* increase under
> attack is smaller, but the *absolute* violation rate is highest at
> Shankar-Palashi and Straight-Line under attack.

## Take-aways

1. **Signalized straight corridors are the most vulnerable**: 11.8% speed loss
   and 14.97 m persistent gap error, because traffic lights create tightly
   coupled platoons where every stale update lands directly in the car-follow
   loop.
2. **Jitter-only attacks are nearly harmless** (≤0.24 m) but are also the
   hardest to detect (TPR as low as 13–32% at 2 m threshold).
3. **Detection is topology-independent** (94.0–94.7% TPR @ 0% FPR): the defense
   generalizes across all three networks.