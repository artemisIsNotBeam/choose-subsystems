# 2024 — Crescendo

**Season:** 2024 · **Theme:** Music / concert
**Championship winners:** [[Winners#2024 — Crescendo]]

---

## Field Geometry

```
  [SPEAKER]                     [AMP]
  opening at ~6.5 ft high       ~2 ft tall goal on wall
  3 ft wide x 1.5 ft tall

        ← 54 ft field ← ← ← ← ←
  ALLIANCE                              ALLIANCE
  WALL                                  WALL
    |  ← ~26 ft →  [STAGE]  ← ~26 ft → |
                  /    |    \
              leg    leg    leg          ← legs at ~5.5 ft tall
           chains hang at ~4 ft off floor

  [TRAP] ← inside Speaker, ~6 ft high, opening ~1 ft wide
```

**Game piece — Notes:** foam ring, ~14 in outer diameter, ~2 in thick, ~1.5 in tall cross-section.

---

## Key Dimensions and Mechanical Consequences

| Dimension | Value | What it drives |
|-----------|-------|----------------|
| Speaker opening center height | ~78 in (6.5 ft) | Shooter must loft Notes up into opening; low-angle shots don't work at close range |
| Speaker opening width | ~36 in | Generous width; horizontal aim tolerance is forgiving |
| Speaker opening height | ~18 in | Vertical aim window is tight; shooter angle/speed must be consistent |
| Optimal shot distance | 4–8 m from Speaker face | Determines shooter wheel speed and angle; most top teams shot from 4–6 m |
| Amp height | ~24 in (2 ft) | Very low; simple outtake or drop scores; no lift mechanism required |
| Stage chain height | ~48 in (4 ft) | Chain hang requires hook reaching 4 ft; hook on elevator or dedicated arm |
| Trap opening height | ~72 in (6 ft) | Requires elevator or arm extension to reach; same height as Speaker opening |
| Note OD | 14 in | Wide intake rollers (≥ 14 in span) allow reliable pickup; intake width is design constraint |
| Note thickness | 2 in cross-section | Easy to compress; compliant roller intakes handle it well |
| Subwoofer (close Speaker zone) | ~4 ft from Speaker | Close-range shots need steeper angle; many robots had a preset "subwoofer shot" position |

---

## Shooter Geometry

The Speaker is the primary high-value target. Shot geometry drives almost every shooter design decision:

```
  Speaker opening center ≈ 78 in high

  From 4 m (≈ 13 ft):    launch angle ≈ 55° up, high velocity
  From 6 m (≈ 20 ft):    launch angle ≈ 45°, medium velocity
  From subwoofer:          launch angle ≈ 65°+, slower velocity

  Top teams used interpolated lookup tables (distance → angle + speed)
  triggered by Limelight distance estimate from AprilTags on Speaker.
```

- **Dual flywheel** was standard: top/bottom wheels at different speeds to control Note spin and trajectory
- Fixed hood angle + variable wheel speed was sufficient for 1–2 range zones; variable hood gave flexibility across full field
- Note spin (backspin) stabilized trajectory and improved accuracy

---

## Stage Geometry

```
  Stage footprint: triangle, ~10 ft per side
  Chain hang points: 3 chains, one per Stage leg gap
  Chain height: ~48 in off floor
  Robot must swing/hook onto chain

  Trap: inside front face of Speaker, ~72 in high
        opening: ~12 in x 12 in
```

- **Chain climb:** hook (passive or active latch) catches the chain at 48 in; robot winches up. Most robots used a dedicated hook mounted at robot top, reaching 48–54 in.
- **Trap:** requires scoring a Note inside the Speaker opening during endgame. The geometry matches the regular shot height, so robots that could aim at 72 in while stationary at the Speaker scored the Trap.
- Robots that couldn't reach 72 in reliably skipped the Trap; it was worth 5 pts but mechanically demanding.

---

## Field Traversal Geometry

- Field is 54 × 26.9 ft; Stage in center creates a choke point
- Speaker is in the alliance corner — robots cycle from center field back to alliance wall
- Typical cycle path: ~25–30 ft round trip (Note pickup at center → Speaker)
- Under-Stage area is traversable (legs are spaced, chains hang in gaps) — fast robots could cut through Stage rather than around it
- Wing Notes (pre-placed center field) are ~20 ft from Speaker; fast pickup robots targeted these in auto

---

## Autonomous Geometry

- 3 starting positions span the alliance wall; robots typically align with specific Notes
- Wing Notes: 3 Notes placed in a line at center field, spaced ~5 ft apart
- Stage Notes: 3 Notes between Stage and alliance wall
- A 4-piece auto required collecting 1 preload + 3 Wing Notes and shooting all 4 into Speaker — robot needed to cover ~25 ft in 15 seconds while aiming

---

## Subsystem Decisions Driven by Geometry

| Decision | Geometry reason |
|----------|-----------------|
| Flywheel shooter | Must reach Speaker opening at 78 in from variable distances |
| Wide ground intake (≥14 in) | Note is 14 in diameter; intake must span full width to grab reliably |
| Auto-aim (vision to Speaker) | Shot angle and speed depend on distance; driver cannot manually tune at cycle speed |
| Low Amp outtake | Amp is only 24 in high; a simple roller dump was sufficient, no lift needed |
| Hook at ~54 in | Chain hangs at 48 in; hook must clear chain height while robot is driving underneath |
| Elevator for Trap | Trap opening at 72 in matches max robot extension; same mechanism as climbing often reused |

---

## Championship Result

See [[Winners#2024 — Crescendo]] for the full winning and finalist alliance rosters.
