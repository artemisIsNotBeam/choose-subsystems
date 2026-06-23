# 2020 — Infinite Recharge

**Season:** 2020 · **Theme:** Star Wars
**Championship:** Cancelled (COVID-19)

---

## Field Geometry

```
  [POWER PORT]  — alliance-side goal structure

       ╔══════════════╗   ← top at ~98 in (8.2 ft)
       ║  INNER PORT  ║   ← circular opening, center at ~90 in
       ║    ~13 in    ║     inset 29.25 in behind Outer Port face
       ╚══════════════╝
  ╔════════════════════════╗  ← Outer Port
  ║                        ║    bottom at ~60 in (5 ft)
  ║    ~38 in opening      ║    top at ~98 in
  ╚════════════════════════╝

  [TRENCH RUN]  — low tunnel under Power Port
  Clearance height: ~10.75 in above floor (robot must fit underneath)

  [CONTROL PANEL]  — spinning wheel, ~32 in diameter, ~90 in off floor (center)
  Mounted on field perimeter near middle of field

  [SHIELD GENERATOR]  — alliance-side climb structure
  Climbing bar height: ~60 in (5 ft) off floor — single fixed bar

  [RENDEZVOUS POINT]  — center field Power Cell collection area
```

**Game piece — Power Cell:** foam ball, 7 in diameter.

---

## Key Dimensions and Mechanical Consequences

| Dimension | Value | What it drives |
|-----------|-------|----------------|
| Outer Port bottom | 60 in (5 ft) | Minimum launch height to enter Outer Port from robot at floor |
| Outer Port opening | ~38 in wide | Easy target; forgiving horizontal tolerance |
| Inner Port center height | ~90 in | Must loft ball inside the ring at 90 in, through Outer Port |
| Inner Port diameter | ~13 in (after Outer Port opening) | Very tight — requires precise velocity and angle |
| Inner Port inset depth | 29.25 in | Ball must travel ~29 in horizontally after entering Outer Port before hitting Inner Port |
| Trench Run clearance | ~10.75 in above floor | Robot height must allow passage under Trench; critical chassis/intake design constraint |
| Control Panel height | ~90 in center, ~32 in diameter | Spinner mechanism must reach 74–106 in — requires arm or tall deploy |
| Climb bar height | ~60 in (5 ft) | Hook/winch mechanism must reach 60 in; mid-height — accessible to most robots |
| Power Cell diameter | 7 in | Intake smaller than Cargo (2022); narrower intake sufficient |
| Robot start: Trench vs. Initiation Line | 2 options | Trench start: pre-positioned under trench at <10.75 in; Initiation Line: no height limit |

---

## Inner Port Geometry — The Key Challenge

The Inner Port is what separated elite robots from average ones:

```
  Robot at field center (~20 ft from Power Port face):

  Launch angle to clear Outer Port bottom (60 in) ≈ 17°
  Launch angle to hit Inner Port center (90 in, inset 29 in) ≈ 30–35°
  Required ball arc: must enter Outer Port, then curve inward and hit 13 in circle

  From ~10 ft (close-in shot):
      Very steep angle required (≈ 50°+); high spin needed to arc into Inner Port

  From ~20 ft (optimal):
      ≈ 35° launch angle, consistent velocity; Inner Port is most accessible here
```

- Inner Port = 3 pts per ball; Outer Port = 1 pt per ball — 3× multiplier
- A robot that hit Inner Port 60% of the time outscored a perfect Outer Port robot at ~2.5 balls per cycle
- Most top teams targeted Inner Port from a **fixed shooting position** ~15–20 ft from Power Port

---

## Trench Run Geometry

```
  Robot chassis height constraint: ≤ 10.75 in ground clearance to pass through

  This affected:
  - Intake deployment: must fold up to 10.75 in under Trench ceiling
  - Chassis height: swerve modules add height vs. tank — some swerve frames couldn't fit
  - Ball pickup under Trench: balls can roll under Trench; robot collects while passing through
```

Teams that built robots specifically to transit the Trench Run gained significant ball pickup efficiency — the Trench pre-funneled Power Cells.

---

## Shield Generator Geometry

- Single bar at 60 in — accessible with a hook deployed at top of robot
- **Level (balanced) bonus** = +15 pts on top of 25 pt Hang — but requires alliance coordination
- Platform tips like a seesaw; 2 robots of different weights in different positions = imbalance
- Geometry: ~8 ft bar, multiple robots must distribute weight symmetrically

---

## Autonomous Geometry

- Starting positions: Trench (height-restricted) or Initiation Line (3 ft from alliance wall)
- Power Cells for auto: 3 on robot + Rendezvous Point balls (~5 ft from starting line)
- Auto shooting distance from Initiation Line to Power Port: ~10 ft — steep angle required
- Top auto routines: 5-ball auto (3 preloaded + 2 from Trench/Rendezvous), all into Inner Port

---

## Subsystem Decisions Driven by Geometry

| Decision | Geometry reason |
|----------|-----------------|
| Low-profile chassis (≤ 10.75 in) | Trench Run clearance; robots that couldn't fit lost a collection zone |
| Inner Port aiming | 13 in diameter target at 90 in; hood angle + flywheel speed must be precise |
| Fixed shooting position | Consistent geometry at 15–20 ft gave most reliable Inner Port accuracy |
| Retractable/foldable intake | Must stow to pass under Trench while deployed for floor pickup |
| Hook at 60 in | Climb bar is at 5 ft; hook deployment mechanism needs reach |
| Control Panel spinner | At 90 in center — needs an arm or extending mechanism most robots didn't build |

---

## Championship Result

No championship held — see [[Winners#2020 — Infinite Recharge]] for notes.
