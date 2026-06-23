# 2026 — Rebuilt

**Season:** 2026 · **Theme:** Construction / rebuilding
**Championship winners:** [[Winners#2026 — Rebuilt]]

---

## Field Geometry

```
  Field: ~317.7 in wide × 651.2 in long (~26.5 ft × 54.3 ft)

  [HUB]  — alliance-side scoring goal
  Base:           47 in × 47 in
  Opening:        41.7 in hexagonal
  Front edge height from carpet: 72 in (6 ft)

  [TOWER]  — alliance-side climbing structure
  Footprint:      49.25 in wide × 45.0 in deep
  Total height:   78.25 in
  Upright height: 72.1 in  (uprights spaced 32.25 in apart)
  ┌────────────────────────────────────┐
  │ HIGH RUNG   63.0 in from floor     │
  │ MID RUNG    45.0 in from floor     │
  │ LOW RUNG    27.0 in from floor     │
  │ (rungs spaced 18.0 in c-to-c)      │
  └────────────────────────────────────┘

  [TRENCH]  — mid-field obstacle / ball source
  Footprint:      65.65 in wide × 47.0 in deep
  Structure height:  40.25 in
  Underside opening: 50.34 in wide × 22.25 in tall  ← robot drive-under clearance

  [BUMP]  — field crossing obstacle
  Footprint:  73.0 in wide × 44.4 in deep
  Height:     6.513 in
  Ramp angle: 15° (0.5 in HDPE ramp material)

  [DEPOT]  — human player fuel delivery zone, per alliance
  Footprint:  42.0 in wide × 27.0 in deep
  Height:     ~1.125 in (essentially floor level)

  [NEUTRAL ZONE]  — center field Fuel storage
  Width: ~206 in | Depth: ~72 in | Center divider: 2.0 in
```

**Game piece — Fuel:** high-density foam ball, **5.91 in diameter**, 0.45–0.50 lb.

---

## Key Dimensions and Mechanical Consequences

| Dimension | Value | What it drives |
|-----------|-------|----------------|
| HUB front edge height | 72 in (6 ft) | Shooter must loft Fuel over 72 in lip — steep trajectory required |
| HUB opening | 41.7 in hexagonal | Large target; horizontal tolerance is very forgiving once you clear the lip |
| Fuel diameter | 5.91 in | Smaller than most FRC balls; intake rollers can be narrower; high-capacity storage easier |
| Tower Low Rung | 27 in | Level 1 climb — bumpers must clear 27 in; short arm or hook sufficient |
| Tower Mid Rung | 45 in | Level 2 climb — bumpers above 27 in; arm or elevator reaching 45+ in |
| Tower High Rung | 63 in | Level 3 climb — bumpers above 45 in; full elevator extension or dedicated climber |
| Tower upright spacing | 32.25 in | Robot must fit between uprights to engage Tower; frame width constraint |
| Tower total height | 78.25 in | Max climb height; robot will be hanging at ~63+ in off floor |
| Trench underside clearance | 22.25 in tall × 50.34 in wide | Robots ≤ ~22 in tall can drive under Trench to collect Fuel; major design branch |
| Bump height | 6.513 in at 15° | Drivetrain must clear 6.5 in obstacle; low ground clearance problematic |
| Depot height | ~1.125 in | Floor-level Fuel delivery; intake must reach near-ground |

---

## HUB Shooting Geometry

The HUB front edge sits at 72 in — the same height as the max frame perimeter in FRC. The opening itself is 41.7 in wide, but clearing the front lip is the real challenge:

```
  From 10 ft (close):
      Ball must arc up to 72 in and drop inside
      Launch angle: ~65–70° — very steep, low velocity
  
  From 20 ft (mid-field):
      Launch angle: ~50–55°
      Velocity: moderate flywheel speed
  
  From 30 ft (far field):
      Launch angle: ~40–45°
      Velocity: high flywheel speed — difficult to be accurate
  
  Top teams targeted a consistent 15–25 ft shooting zone
  41.7 in hexagonal opening → generous once ball clears 72 in lip
```

- The opening is wide (41.7 in) so horizontal aim errors are forgiving
- The **72 in front lip** is the defining constraint — flat or low-angle shots won't clear it
- Fast ball spin (backspin) reduces bounce-out inside the HUB

---

## Trench Geometry — Key Design Branch

The Trench is a large mid-field structure. Robots that can fit underneath gain direct access to the Neutral Zone Fuel on the far side:

```
  Underside clearance: 50.34 in wide × 22.25 in tall

  Robot height to transit Trench: ≤ ~20 in (accounting for bumper bounce)
  
  At this height:
  - Swerve modules are typically 4–5 in; frame at ~4 in; total ≈ 8–10 in → can fit
  - BUT superstructure (elevator, shooter) must also fold to ≤ 22 in when stowed
  
  Teams that built sub-22 in collapsed profiles could collect Fuel from both sides
  Teams that could not transit were limited to Depot + near-field Neutral Zone Fuel
```

This is the **same strategic split as 2020** (Trench Run clearance). A robot that can transit the Trench has a larger Fuel collection area and shorter cycle paths.

---

## Bump Geometry

```
  Bump: 6.513 in tall, 15° approach ramp

  Robots must cross Bump to reach Neutral Zone and Trench
  Ground clearance needed: > 6.5 in at front bumper
  
  Swerve drive: modules typically sit 3–4 in off ground → 
    frame bottom needs 6.5+ in of clearance → drivetrain must be raised
  
  Low-slung intakes that deploy below frame will bottom out on Bump
  → Foldable or retractable intake required for Bump crossing
```

---

## Tower Climb Geometry

```
  LOW RUNG:  27 in  →  Level 1 (10 pts teleop, 15 pts auto)
  MID RUNG:  45 in  →  Level 2 (20 pts teleop) — bumpers above LOW RUNG
  HIGH RUNG: 63 in  →  Level 3 (30 pts teleop) — bumpers above MID RUNG

  Robot frame width must be ≤ 32.25 in to fit between Tower uprights
  Tower total height: 78.25 in — robot hangs at ~63 in for Level 3

  Climb sequence:
  - Level 1: any mechanism reaching 27 in grabs Low Rung, lifts robot ~6–8 in off carpet
  - Level 2: must pull robot so bumper tops clear 27 in → robot CG at ~30–36 in off floor
  - Level 3: must pull robot so bumper tops clear 45 in → robot CG at ~48–54 in off floor
  
  Most designs: telescoping arm or elevator with hook;
  elevator extends to latch rung, then motor holds or locks robot up
```

---

## Autonomous Geometry (20 seconds)

- Autonomous is 20 seconds (longer than standard 15 s)
- Robots auto-score Fuel into Hub; Hub alternation mechanic activates based on auto result
- Starting positions along alliance wall; Depot and Tower are at alliance wall
- Nearest Neutral Zone Fuel: ~5–10 ft from starting line
- Auto Tower climb: Level 1 auto = 15 pts (5 pts more than teleop) — strong incentive

---

## Subsystem Decisions Driven by Geometry

| Decision                                  | Geometry reason                                                                               |
| ----------------------------------------- | --------------------------------------------------------------------------------------------- |
| High-arc shooter                          | HUB front lip at 72 in requires steep launch angle; flat shooters won't clear lip             |
| Robot width ≤ 32.25 in for Tower          | Tower uprights are 32.25 in apart; wider robots can't engage                                  |
| Retractable/folding intake                | Must cross 6.5 in Bump; low-hanging intakes bottom out                                        |
| Trench-height profile (≤ 22.25 in stowed) | Teams transiting Trench gain full Neutral Zone access; adds significant Fuel capacity         |
| Elevator or arm for Level 3 climb         | High Rung at 63 in; bumpers must clear 45 in → robot must rise ~50+ in                        |
| 5.91 in ball intake                       | Smaller than most FRC balls; narrower roller span and higher-capacity indexer easier to build |

---

## Championship Result

See [[Winners#2026 — Rebuilt]] for the full winning and finalist alliance rosters.
