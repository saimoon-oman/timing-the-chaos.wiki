# Threat Model

## Adversary position

The adversary occupies the vehicle-to-vehicle communication path. Three
deployment routes give this position, all documented capabilities in the C-ITS
threat literature:

- a compromised or rogue **roadside unit** relaying safety messages;
- a **store-and-forward relay** inserted into the IEEE 802.11p/DSRC or C-V2X
  channel;
- **malware or an aftermarket telematics device** intercepting messages between
  the radio stack and the perception module.

## Capabilities

For a chosen victim and time window the adversary can:

- **delay** a position update by holding it `τ` seconds before delivery;
- **drop** an update, so the receiver keeps using the most recent value it holds;
- **jitter** delivery, perturbing the receiver's estimate about its true value;
- **target selectively**, restricting the attack to particular strips or to a
  time window.

## Limitations — and why each one matters

**No physical influence.** The world evolves exactly as it would without the
attack; only the follower's picture of it is stale. This makes the attack
invisible to any monitor watching the road rather than the perception stack.

**No content modification.** Every coordinate delivered was genuinely occupied
by the sender at the timestamp it carries, so authentication, signature checking
and plausibility filters all pass unchanged.

**No access to the radar channel.** The adversary cannot reach the victim's
forward radar, so the attack compromises one of two perception channels and the
surviving channel exposes it. **This assumption is load-bearing for the entire
defence** and is stated as a limitation, not a convenience.

**No control of the traffic state.** Demand level and fleet composition are set
by the city and the time of day. An adversary who cannot select them is exposed
to all of them — and so is a defender. This is why the evaluation sweeps them.

## Why the deployed standards do not close the gap

The natural objection is that C-ITS security stacks already reject stale
messages. They do not, for three reasons.

**The tolerance is not standardised.** IEEE 1609.2 clause 5.2.4.2.2 declares a
signed PDU invalid when local receive time minus its `generationTime` exceeds
`V`, "the validity period associated with PDUs of the same type" — but `V` is
explicitly SDEE-specific and is not fixed by the standard. Replay detection
inherits the same window.

**Any plausible tolerance is already too wide.** Holding perceived-gap error to
one strip requires a staleness bound of roughly 147 ms at our measured mean
leader speed. A receiver accepting anything within the 1 s CAM generation bound
— generous by lane-based standards — leaves an order of magnitude of exploitable
room.

**Dropping defeats freshness by construction.** A freshness check can only
reject a message that arrives. When the adversary drops an update, the receiver
holds the last value it got, which was fresh on arrival, and staleness grows
silently. Mitigating drop requires a receiver-side **age-of-information** state
that C-ITS stacks do not maintain.

## Ethical considerations

This study involves no human subjects, no personal data and no live vehicular
network; all attacks execute against a microsimulator on isolated hardware. The
weakness is an under-specification in published standards rather than a defect
in any vendor's product, so there is no single party to whom coordinated
disclosure applies. We state the gap, quantify its consequence, and supply a
countermeasure that needs no message-format change, no new hardware and no
infrastructure trust.
