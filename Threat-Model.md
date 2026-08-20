# Threat Model

## System under attack

- **Vehicles** broadcast position updates over a **V2V channel** (IEEE 802.11p/DSRC or C-V2X).
- **Sensors**: the *leader* relies on GPS/position updates; the *follower* also has a **radar** (line-of-sight) channel.
- **Attack surface**: the V2V channel only. The attacker has **network-level access** — it can *delay*, *drop*, or *jitter* position updates. The radar channel stays fresh (cannot be tampered with remotely).

## The core effect

The follower acts on a stale leader position. If the leader is at true position
$x(t)$ but the follower receives $x(t - \tau)$, the **perceived gap error** is

$$\varepsilon(t) \approx -v_{\text{leader}}(t) \cdot \tau$$

i.e., a *negative* error proportional to the leader's speed times the delay:
the follower thinks the gap is **smaller** than it is and brakes prematurely.
With positive errors (e.g., a delayed *away*-moving leader), the follower
believes the gap is larger than reality — a **dangerous** direction.

### Amplification by strip quantization

The road is discretized into **0.5 m strips**. A perceived gap error of
16.9 m (10 s delay) spans **~34 strips**, versus a road width of only ~4.8
lanes-equivalents — the error dwarfs the lateral maneuvering space and forces
the follower into the adjacent strip, cascading into braking.

## Propagation chain

```
stale position x(t-τ)  →  gap error ε(t)  →  strip quantization (~7×)
  →  Gipps car-following model  →  braking / speed loss  →  TTC safety bias
```

## Six attack scenarios

| ID | Scenario | Description | Effect |
|----|----------|-------------|--------|
| 0 | **Persistent delay (PD)** | Constant 1–10 s delay on all updates | Linear gap error growth; largest impact |
| 1 | **Intermittent faults (IF)** | 50% duty-cycle faults/omissions | Half-duty impact; still significant |
| 2 | **Single-shot (SS)** | One delayed update then resync | Transient; recovery matters |
| 3 | **Jitter-only (JO)** | Timing jitter, no bias | Small mean error; detector shows weakest TPR |
| 4 | **Packet drop (PDr)** | 25% of updates dropped | Stale-gap persistence; similar to small delay |
| 5 | **Joint multi-sensor (JM)** | Combined delay + jitter across sensors | Worst-case realism; matches persistent-delay order |

## Implementation (FT_METHOD 4)

DhakaSim parameter file (`dhakasim/input/parameter.txt`):

```
ErrorMode On
FTMethod 4
AttackScenario <0..5>
DelayMean <seconds>
```

The attack is applied at the **network layer** of the simulation: the leader's
update arrives at the follower with a manipulated timestamp, and the follower's
sensor-fusion produces the corrupted perceived gap.

## TTC under attack

The **true TTC** (computed on real positions) and the **perceived TTC**
(computed on stale positions) diverge: perceived TTC is on average
**3.4 s lower** at Shahbagh (pessimistic bias), and the *perceived*
TTC < 2 s violation rate grows from 11.6% (baseline) to 18.5% under persistent
delay — even though the *true* safety situation is unchanged. The gap
*overestimation* (perceived > true) rate is ~9.3% across topologies and
configurations.