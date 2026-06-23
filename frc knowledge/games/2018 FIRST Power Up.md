# 2018 — FIRST Power Up

**Season:** 2018 · **Theme:** 8-bit arcade / retro gaming
**Championship winners:** [[Winners#2018 — FIRST Power Up]]

---

## Field Geometry

```
         [SCALE]  — centerfield seesaw
         Plate height when level: ~60 in (5 ft)
         Plate height when tipped: ~36 in (low side) to ~84 in (high side)
         Plate width: ~5 ft × 3 ft
         Scale total height: ~96 in (8 ft)
         
  ←──── ~27 ft ────→    ←──── ~27 ft ────→
  [ALLIANCE SWITCH]      [ALLIANCE SWITCH]
  Plate height: ~24 in (2 ft) — fixed low
  Plate width: ~4 ft × 3 ft

  [VAULT]  — per alliance, at field corners
  9 cube slots, arranged in 3 rows of 3
  Slot opening: ~13 in × 13 in at ~2–5 ft off floor

  [RUNG]  — above alliance wall, per alliance
  Height: ~82 in (6.8 ft) off floor  ← single horizontal bar
  Bar diameter: ~1.25 in
  
  [EXCHANGE ZONE]  — human player cube delivery zone at field end
  Floor level delivery through slot in field wall
```

**Game piece — Power Cube:** foam cube, ~13 in × ~13 in × ~11 in, yellow.

---

## Key Dimensions and Mechanical Consequences

| Dimension | Value | What it drives |
|-----------|-------|----------------|
| Scale plate height (level) | 60 in (5 ft) | Elevator or arm must place cube at 60 in minimum |
| Scale plate height (high side when tipped) | up to 84 in | If opponent is winning Scale, you must place higher — elevator travel must handle full range |
| Alliance Switch plate height | 24 in (2 ft) | Very accessible; short elevator or fixed-height arm works |
| Power Cube size | ~13 in cube | Intake must span ≥ 13 in; rollers on both sides of cube |
| Rung height | ~82 in (6.8 ft) | Climb hook must reach 82 in — at or above robot max height |
| Vault slot opening | ~13 in | Same width as cube; precise placement required |
| Field width | 27 ft (each half) | Scale is at center; robot must travel ~27 ft from alliance wall to Scale |

---

## Scale Geometry — The Critical Target

The Scale is the defining design challenge of 2018. Unlike the Switch:

```
  Scale plate (level): 60 in off floor
  
  To place a cube ON the plate from below:
  → Cube center must reach ≥ 60 in + cube half-height (~5.5 in) = ~65 in
  → Elevator must extend carriage + cube bottom to ~65 in

  When opponent is heavy on their side, Scale tips:
  → Your plate rises to ~66–84 in
  → Must still clear cube over the plate lip — elevator must handle 84 in max
  
  Most teams designed for ~72–80 in max extension to handle worst-case tipped Scale
```

- The Scale plate is flat — cubes must be **placed on top**, not inside a goal
- Elevator carriage must reach above plate height to release cube cleanly over the lip
- Cube can also be **thrown** onto the Scale from a distance — some teams used outtake velocity to slide cubes onto plate from below

---

## Switch vs. Scale Geometry

```
  Switch plate: 24 in  →  Short arm or low elevator  →  simple, fast
  Scale plate:  60 in  →  Full tall elevator required  →  complex, slow to build

  Alliance Switch was always controlled by one robot per alliance;
  Scale required competition from both alliances simultaneously.
  
  Match strategy: one robot on Switch, one on Scale = ideal split
```

---

## Rung Geometry

```
  Rung: single horizontal bar, ~82 in off floor, ~1.25 in diameter

  Robot must:
  1. Drive under the rung (robot top < 82 in while approaching)
  2. Deploy climbing hook above 82 in
  3. Latch onto bar
  4. Winch up — robot body clears floor

  Most common: hook welded to top of elevator carriage; elevator extends to 82+ in,
  hook catches rung, elevator motor drives winch to lift robot.
  
  Buddy climb via Levitate Power Up (Vault): one robot can "level up" for free — 
  the climbing robot gives 30 pts to an alliance partner without needing a mechanism.
```

---

## Power Cube Intake Geometry

```
  Cube dimensions: ~13 in × 13 in × 11 in

  Ground pickup:
  → Cube sits on floor; intake rollers must reach down to ~2 in off floor
  → Rollers must squeeze both sides of cube (13 in span → rollers ~14 in apart)
  → Compliant (foam/rubber) wheels grip cube surface
  → Width of intake frame: ~16–18 in to accommodate cube + tolerances

  Exchange Zone delivery (human player):
  → Slot at floor level; cubes slide through
  → Intake must be near floor and forward-facing for easy intake from slot
```

---

## Autonomous Geometry

- Auto Line: 10 ft from alliance wall — robot crosses for 5 pts
- Auto Scale placement: robot drives ~22 ft from starting line to Scale; 15 seconds total
- Starting zones: 3 robot widths along alliance wall, aligned to Switch/Scale approach paths
- Most robots: place 1–2 cubes on Switch or Scale in auto
- Scale auto was the highest-value play but required precise dead-reckoning (no AprilTags yet)

---

## Subsystem Decisions Driven by Geometry

| Decision | Geometry reason |
|----------|-----------------|
| Tall elevator (≥ 72 in travel) | Scale plate at 60 in + cube height + tipped margin requires full extension |
| Wide compliant roller intake | 13 in cube needs ~14–16 in roller span to grip reliably |
| Hook-on-elevator climb | Rung at 82 in matches max elevator extension; no separate climb needed |
| Fast auto path programming | Scale at ~22 ft from start; must place in 15 sec without sensors/vision |
| Low intake for Exchange Zone | Human player slot at floor level; intake must reach down ~2 in |

---

## Championship Result

See [[Winners#2018 — FIRST Power Up]] for the full winning and finalist alliance rosters (Houston and Detroit).
