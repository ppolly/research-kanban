# Intervention prior (research-kanban)

Loaded by Architect (Design) and the Explore agent. When a card's claim is "improve KPI X on network N," the intervention is **ranked by feasibility × expected effect in N's context**, not by theoretical interest. Exotic levers are down-ranked unless a precondition is demonstrated.

## Principle

The right lever depends on network type. A tool that works on a freeway is irrelevant on a surface grid, and vice versa. Default to the broadly-applicable, empirically-reliable lever; reach for a conditional lever only after demonstrating its precondition holds in the target subnetwork.

## Network context

- **Dense signalized grid** (Manhattan-like; high circuity, signal-phase variance — matches the B2-NYC twin findings).
- **Arterial corridor** (signalized, more linear).
- **Freeway / motorway** (uninterrupted flow, ramps).

State the context before ranking. LiveSUMO's primary target is the dense signalized grid.

## Ranking — dense signalized grid

To raise **average speed / cut delay** (the common LiveSUMO goal), in priority order:

| Rank | Intervention | Feasibility | Expected effect (evidence) |
| ---- | ------------ | ----------- | -------------------------- |
| 1 | **Signal retiming / coordination / adaptive control (ASCT)** | High — software/timing change, reversible, broadly applicable | Default lever. FHWA: ASCT improves travel time >10% on average, 50%+ where timing is stale; SCOOT ~12% delay reduction vs fixed-time; SCATS 7–32% travel-time improvement |
| 2 | **Cordon / congestion pricing** | High effect, policy-level (study as a scenario, not a sim knob) | NYC CBD 2025: average speed +15% (8.2→9.7 mph), >20% in afternoon peak; relief-zone delays −25% |
| 3 | **Turn-movement restrictions at key intersections** | Medium — targeted, low cost | Localized; removes conflict points and clears blocking turns |
| 4 | **Transit signal priority** | Medium — for transit KPIs | ~20% bus-speed gain (UTOPIA/Turin) with little disbenefit to other traffic |
| 5 | **Inflow metering / gating at grid entry** | Medium — controls demand into the core | Smooths oversaturation; shifts queues to less critical edges |
| 6 | **Lane closure / road diet / link removal (Braess exploitation)** | **Conditional** — only where a Braess link is demonstrated in the subnetwork | Bounded and usually modest. Real Manhattan cases exist (Times/Herald Sq pedestrianization) but realized gains came in under the ~40% projected; for linear latencies the theory bound on the avoided worsening is 4/3 |
| — | Ramp metering | **N/A** in a surface grid | Freeway tool |
| — | Variable speed limits / speed harmonization | **N/A** in a surface grid | Freeway tool |

Other KPIs (same context): **queue / waiting time** → signal offset optimization, metering. **Throughput** → signal optimization + metering (note pricing reduces demand, so define "throughput" carefully). **Emissions** → cut stop-and-go via signal smoothing; pricing (NYC: −22% PM2.5 in the relief zone, Cornell/Nature). **Safety**, if tracked → pricing reduced citywide fatalities ~19.8%.

## Ranking — freeway / corridor (if LiveSUMO extends)

Top levers: ramp metering, variable speed limits / speed harmonization, managed/HOV lanes. Signal control is N/A. Lane additions invite induced demand (the forward Braess direction) — treat capacity expansion as a hypothesis to test, not an assumed improvement.

## Gating rules

1. **Default for speed/delay on a dense signalized grid is signal control.** Propose it first unless evidence says otherwise.
2. **Link removal / lane closure requires a precondition card.** Before an experiment closes a link to raise speed, a prior `done` card must demonstrate a Braess / over-provision condition in the target subnetwork (a user-equilibrium vs system-optimum gap attributable to that link). Without it, Referee rejects the design on Feasibility — this is the "closing lanes to raise speed in Manhattan" case.
3. **Match lever to network type.** Never propose a freeway tool (ramp metering, VSL) on a surface grid, or signal control on a freeway.
4. **Feasibility tiebreak.** When expected effects are comparable, prefer the reversible, lower-cost, faster-to-deploy intervention.
5. **Theory vs application are different cards.** A Braess/PoA *theory* card (when/where the paradox exists, certified boundaries, PoA bounds) is legitimate and not subject to rule 2. An *applied* "improve KPI" card is. Tag them `theory` vs `applied` so the rubric applies correctly.

## How agents use this

- **Architect** — for a KPI card: state the network context; enumerate candidate interventions filtered to that context; rank by feasibility × expected effect using this file; pick and justify the choice against the ranking; if proposing link removal, cite the precondition card or add one as a dependency. Put the expected effect (direction + rough magnitude) and feasibility class into `done_when`.
- **Referee** — reject any design whose intervention is infeasible for the network or assumes an undemonstrated precondition, regardless of the other scores.
- **Explore** — when seeding intervention experiments for a KPI, produce a ranked shortlist (feasibility × effect), lead with the realistic levers, and flag low-feasibility ones with the reason. Never seed an exotic intervention as a phase-1 card for a practical KPI goal.

## Sources

FHWA ASCT (EDC-1; R&T Eval 17-007); Caltrans/CUPR ASCT summaries (SCOOT, SCATS, UTOPIA magnitudes); NBER WP 33584 and RPA/TomTom/Geotab analyses of NYC CBD tolling (2025); Cornell/Nature PM2.5 study; Braess (1968) and the 4/3 price-of-anarchy bound (Roughgarden–Tardos). Update magnitudes as newer evaluations land.
