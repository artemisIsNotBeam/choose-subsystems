# 2023 — Charged Up

**Season:** 2023 · **Theme:** Electrical / space
**Championship winners:** [[Winners#2023 — Charged Up]]

---

## Field Geometry

```
  GRID (alliance-side, 3 rows × 9 columns):

  Row   Height    Target type
  ────────────────────────────────────────────────────
  High  54 in     Cone pegs (columns 1,3,4,6,7,9)
                  Cube shelves (columns 2,5,8)
  Mid   34 in     Cone pegs (same columns)
                  Cube shelves
  Low    0 in     Hybrid nodes (cone or cube, floor)

  ↑ heights measured to top of peg / shelf surface

  [CHARGE STATION]
  Platform dimensions: ~8 ft × 4 ft
  Raised height:       ~1 ft off floor when balanced
  Max tilt:            ±15° (triggers Docked vs Not Docked)
```

**Game piece — Cone:** 12.5 in tall orange cone; must be placed upright over a peg.
**Game piece — Cube:** 9.5 in foam cube; placed on a flat shelf.

---

## Key Dimensions and Mechanical Consequences

| Dimension | Value | What it drives |
|-----------|-------|----------------|
| High Cone peg height | 46 in to peg base + cone tip reaches ~58 in | Arm/elevator must place cone tip at ≥ 58 in |
| High Cube shelf height | 35.5 in to shelf surface | Lower bar than cone; cube can be dropped |
| Mid Cone peg height | 34 in to peg base + cone ~46 in | Reachable with shorter arms; mid was a fallback target |
| Grid depth (front to back) | ~4 ft from alliance wall | Robot drives into Community; end effector reaches 2–4 ft out |
| Peg diameter | ~1.2 in | Cone hole must align precisely; ± ~0.5 in tolerance |
| Cube shelf width | ~21 in | Generous; cube drop-off is relatively easy |
| Charge Station height | ~12 in elevated | Robot must drive up a ramp; low ground clearance robots got stuck |
| Charge Station length | ~8 ft | 2–3 robots can fit; important for end-of-match partner coordination |
| Double Substation shelf | 37.5 in off floor | Human player slides game pieces; robot intake must meet at that height |

---

## Reach Analysis

High Cone node is the most demanding target:
- Peg is at 46 in, cone tip (when placed) reaches ~58 in
- Robot max height limit (≤ 4 ft 6 in = 54 in in frame, extending allowed)
- Arm or elevator must reach ~58 in **horizontally displaced** from robot body (not straight up)
- Most high-scoring robots used an arm that extended outward over the grid, not just straight up — the grid is up to 4 ft in front of the robot

```
  Robot at grid edge → arm extends ~24–36 in outward
                     → raises to 58 in height at tip
                     → places cone on 1.2 in peg

  Arm pivot at robot top (~48 in) + 20 in arm = 58 in reach at tip (with angle)
  Elevator at 30 in + 28 in extension = 58 in straight-up reach
```

The combination of **height + horizontal reach** made 4-bar linkages and compound elevator+arm designs common. Pure straight-up elevators struggled to reach the peg horizontally.

---

## Double Substation Geometry

- Shelf at 37.5 in; game pieces slide down a chute
- Robot intake must approach from inside the Community zone, reach up ~37.5 in
- Many robots used their same arm/elevator at a mid-height to collect from the shelf
- Cone is delivered tip-down and must be flipped or re-oriented by the intake

---

## Charge Station Geometry

```
  Platform: 8 ft long × 4 ft wide
  Ramp angle when one robot on it: ~15°
  Balanced position: level ±15° (triggers Engaged)

  Strategy: 2 robots balancing = 20 pts (Engaged × 2)
            1 robot Engaged + 1 Docked = 10 + 6 = 16 pts
            3 robots all Engaged = very difficult without precise coordination
```

- Robot must drive up the ramp (~3 in lip at base) — low-clearance robots needed careful chassis design
- Auto Engage (during Sandstorm) worth 12 pts and required gyro-based leveling PID
- Alliance coordination: 2 robots on a platform that tilts requires knowing weights and positions

---

## Autonomous Geometry

- Community (grid scoring zone): ~14 ft from alliance wall
- Auto period: 15 seconds — robots score 1–2 game pieces and optionally engage Charge Station
- Starting position sets which grid column a robot targets; 3 standard starting zones aligned to specific nodes
- Auto game piece placement was critical: High node auto = 6 pts; Mid = 4 pts; Low = 3 pts

---

## Subsystem Decisions Driven by Geometry

| Decision | Geometry reason |
|----------|-----------------|
| Arm + wrist (not pure elevator) | High Cone at 58 in requires both height and horizontal reach over grid |
| Dual game piece handling | Cones vs. cubes are different shapes; different end effectors or wide-tolerance rollers |
| Charge Station PID | Platform tilts dynamically; gyro feedback loop needed to hold balanced within ±15° |
| Vision alignment to grid | Peg is 1.2 in diameter; driver alignment at speed not reliable; AprilTag targeting used |
| Ground cone intake | Cones on ground are tip-up or tip-sideways; requires tip-over or specialized intake geometry |
| Swerve for grid alignment | Robot must dock precisely at each of 9 column positions; swerve lateral motion is critical |

---

## Championship Result

See [[Winners#2023 — Charged Up]] for the full winning and finalist alliance rosters.
