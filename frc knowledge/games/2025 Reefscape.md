# 2025 — Reefscape

**Season:** 2025 · **Theme:** Underwater reef ecosystem
**Championship winners:** [[Winners#2025 — Reefscape]]

---

## Field Geometry

```
         [BARGE]        ← hangs at ~6.5 ft (shallow) / ~5 ft (deep cage)
           |||

    [PROCESSOR]          ← ground level, ~1 ft tall opening

         [REEF]          ← central hexagon, ~5 ft diameter across flats
        /  |  \
      L4  L3  L2         ← branch heights off floor:
                              L1 trough:  ~1.5 ft
                              L2 branch:  ~2.6 ft
                              L3 branch:  ~3.9 ft
                              L4 branch:  ~6.0 ft  ← hardest, highest value

[CORAL STATION]          ← angled chute at ~3.5 ft, robot-side opening ~1 ft wide
```

**Game piece — Coral:** rigid plastic ring, ~4.5 in outer diameter, ~1.5 in thick.
**Game piece — Algae:** foam ball, ~16 in diameter.

---

## Key Dimensions and Mechanical Consequences

| Dimension | Value | What it drives |
|-----------|-------|----------------|
| L4 branch height | ~72 in (6 ft) | Elevator must extend to ≥ 6 ft above floor; 2-stage minimum |
| L4 branch angle | 35° from vertical | Wrist or angled end effector required; straight-up drop won't work |
| L2/L3 branch heights | 31 / 47 in | Reachable with shorter 1-stage elevators; lower teams target these |
| Reef branch width | ~2 in slot | Coral must be placed precisely; loose tolerances = drops |
| Coral ring OD | ~4.5 in | End effector must grip inside bore or clamp outside; no room for large structure |
| Algae diameter | 16 in | Wide roller intake or claw; robot perimeter constraint applies |
| Barge deep hang height | ~60 in to cage bar | Robot must climb ~5 ft; most teams used their elevator as the climber |
| Processor opening | ~12 in × 12 in at ~12 in height | Low-profile outtake; simple drop or conveyor |
| Coral Station chute angle | ~55° from floor | Coral slides down at speed; intake must catch and control it |
| Field width (alliance side) | ~26 ft | Reef is centered; robots travel ~10–15 ft per cycle in open teleop |

---

## Reach Analysis

- **Targeting L4:** elevator carriage must reach 72 in. At FRC max robot height (≈ 72 in inside frame, bumpers excluded), this means the end effector starts near floor and extends full travel. Standard 2-stage cascaded elevator was minimum; 3-stage gave more margin.
- **Targeting L2/L3 only:** a 1-stage or short 2-stage elevator sufficed (~48 in travel). Simpler but capped scoring potential.
- **Deep hang:** robots that used their elevator as the climber saved significant weight and complexity — the elevator extended down to latch, then retracted to lift.

---

## Scoring Geometry

| Target | Height | Cycle path | Distance from human player |
|--------|--------|------------|---------------------------|
| L4 Coral | 72 in | Coral Station → drive to reef face → raise → place | ~15–20 ft |
| L3 Coral | 47 in | Same path, less extension | ~15–20 ft |
| Processor (Algae) | 12 in | Collect from reef or floor → drive to alliance wall | ~20 ft |
| Barge Net (Algae) | ~8 ft above floor | Toss/launch from center field | shot from ~10 ft away |

---

## Autonomous Geometry

- Pre-load Coral starts at L4 height in human player station equivalent (robot preloaded)
- Starting positions: 3 zones across alliance wall, each ~5 ft wide
- Reef faces are ~8–10 ft from starting line; 1–2 second drive to first scoring position
- Most robots targeted a specific reef face and branch in auto; vision targeting (AprilTags on reef) was essential for L4 accuracy

---

## Subsystem Decisions Driven by Geometry

| Decision | Geometry reason |
|----------|-----------------|
| 2-stage cascaded elevator minimum | L4 at 72 in requires full-height extension |
| Angled wrist on end effector | L4 branch at 35° requires tilt to seat Coral correctly |
| Swerve required | Must approach specific reef faces from precise angles; tank drive can't realign quickly enough |
| Elevator-as-climber design | Barge hang height ≈ elevator full extension; no need for separate mechanism |
| Vision alignment (Limelight) | L4 branch is 2 in wide at 6 ft; driver cannot manually align reliably at speed |

---

## Championship Result

See [[Winners#2025 — Reefscape]] for the full winning and finalist alliance rosters.
