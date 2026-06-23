# Shooter Games

**Archetype index:** [[Game Archetypes]]
**Contrast with:** [[Pick and Place Games]]

---

## Definition

Robots collect game pieces (balls, foam rings) from the floor or human players and **launch them into a goal at height**. Points come from volume — how many pieces you score per match cycle. The goal has a raised lip or opening that requires a lofted trajectory; flat or ground-level shots don't work.

**The gating question:** *Can you reliably clear the goal lip from your preferred shooting distance?*

**What limits your score:** cycle time and shooter accuracy. A robot that misses 30% of shots scores less than a slower robot that misses 5%.

---

## FRC Shooter Games (2018–2026)

| Year | Game | Piece | Goal height | Key geometry |
|------|------|-------|-------------|--------------|
| 2026 | [[games/2026 Rebuilt\|Rebuilt]] | Fuel, 5.91 in ball | 72 in lip | Hub 41.7 in opening; Trench 22.25 in clearance |
| 2024 | [[games/2024 Crescendo\|Crescendo]] | Note, 14 in ring | 78 in | Speaker 36 in wide × 18 in tall opening |
| 2022 | [[games/2022 Rapid React\|Rapid React]] | Cargo, 9.5 in ball | 104 in (Upper Hub center) | 26 in opening; Lower Hub fallback at 60 in |
| 2020 | [[games/2020 Infinite Recharge\|Infinite Recharge]] | Power Cell, 7 in ball | 98 in (Outer Port top) | Inner Port 13 in, inset 29.25 in; Trench 10.75 in clearance |

---

## Shooter Geometry Fundamentals

Goal height is the single most important number. It determines the minimum launch angle from every shooting distance.

```
  Shooting distance vs. launch angle (approximate):

  10 ft from goal:   65–70° (very steep; close-range lobbing)
  15 ft from goal:   55–60° (standard mid-range)
  20 ft from goal:   45–50° (most consistent zone for most designs)
  30 ft from goal:   38–42° (flat trajectory; needs high wheel speed)

  → Optimal shooting zone: 15–25 ft in most games
  → Beyond 25 ft: accuracy drops sharply; only elite robots shoot from far
```

The goal opening size determines horizontal tolerance. A 41.7 in opening (2026 Hub) is very forgiving. A 26 in opening at 104 in high (2022 Upper Hub) is demanding — the target is small and far away.

**Ball spin matters.** Backspin stabilizes the ball in flight and reduces bounce-out on the goal rim. Dual-flywheel shooters (top and bottom wheels at different speeds) apply spin natively.

---

## Meta Subsystems

### Ground Intake — required

Human player station delivery is too slow for competitive cycle times. Floor pickup is mandatory.

**What to build:**
- Rollers spanning game piece diameter + 2–3 in margin (e.g. 9.5 in Cargo → 12 in roller span)
- Compliant (foam or rubber) wheels for grip without hard contact
- Deploys out from frame perimeter on a pivot or 4-bar linkage
- Folds back to within frame for protection and Trench/obstacle clearance

**Critical dimension:** intake width must reach the full game piece; too narrow and the ball deflects instead of intaking.

---

### Flywheel Shooter — required

**What to build:**
- **Dual flywheel** (top + bottom) with independently controlled motor speeds — standard since 2022
- Top and bottom wheel speed difference applies spin; adjust the differential to tune trajectory
- Fixed-hood designs (single preset angle) are simpler and more reliable for 1–2 distance zones
- Variable-hood designs allow shooting from anywhere on the field but add mechanical complexity
- Shooter wheel diameter: 4 in (common) to 6 in; larger wheels = more surface contact and consistency

**Velocity consistency is everything.** Variation in flywheel speed = variation in shot distance. Use current-based velocity control, not open-loop.

---

### Vision Auto-Aim — required

At competitive cycle speeds, drivers cannot manually adjust shooter angle and speed per shot. The robot must do it.

**What to build:**
- Limelight 3 or equivalent AprilTag camera mounted facing the goal
- On-target check before firing — only shoot when aligned
- **Interpolated lookup table:** distance → (wheel speed, hood angle) presets measured empirically
- Drive-while-aiming: robot translates toward goal while turret or chassis auto-rotates to target

---

### High-Capacity Indexer — required

Stopping to intake one piece at a time loses time. A staged indexer keeps the shooter fed.

**What to build:**
- Conveyor or belt from intake exit to shooter entrance
- 2-ball minimum capacity; 3+ for larger balls (2020, 2022)
- Beam-break sensors at intake entry and shooter entrance to control staging and prevent double-feed
- Reverse capability to eject wrong-color or jammed pieces

---

### Swerve Drive — required

- Constant lateral repositioning during cycles; evasion from defense robots
- Field-oriented drive allows auto-aim to rotate chassis while driver moves freely
- Auto-aim during driver control is only practical with swerve

---

### Endgame Climber — almost always required

Every shooter game has had a climb worth 15–30 pts. Build it.

- If elevator/arm height ≈ climb bar height: hook on elevator carriage, no separate mechanism needed
- If no elevator: dedicated hook + winch on a telescoping tube
- Passive latch (spring-loaded) on hook reduces motor load during hang

---

## Cycle Time Analysis

Cycle time = (drive to piece) + (intake time) + (drive to goal) + (aim time) + (shoot time)

| Factor | Competitive target | How to improve |
|--------|-------------------|----------------|
| Drive to piece | ≤ 3 sec | Ground intake on optimal path; auto-collect from nearby zone |
| Intake time | ≤ 0.5 sec | Fast roller speed; wide intake span |
| Drive to goal | ≤ 3 sec | Swerve; practice consistent shooting position |
| Aim time | ≤ 0.5 sec | Vision auto-aim; snap-to-target |
| Shoot time | ≤ 0.3 sec | Pre-spin flywheels; don't wait for full spool |
| **Total** | **≤ 7 sec** | **≈ 15–17 cycles in 2:20 teleop** |

At 15 cycles and 2 pts/piece (Upper Hub equivalent), that's 30+ pts per robot — why fast cycling wins.

---

## Common Design Mistakes

| Mistake | Why it hurts |
|---------|-------------|
| Shooting from too far out | Accuracy drops sharply past 25 ft; teams often regress to closer zones under pressure |
| Fixed-speed shooter without vision | Different starting positions = different distances = missed shots at competition |
| Single-ball indexer | Robot stops every cycle to intake; loses 1–2 sec per cycle vs. staged indexer |
| No intake eject | Wrong-color balls (2022) or jammed pieces kill scoring runs |
| Over-building hopper capacity | 3+ ball capacity adds weight with diminishing cycle time return |

---

## Links

- [[Game Archetypes]] — classification framework and decision flow
- [[Pick and Place Games]] — the other archetype
- [[Winners]] — which teams won shooter games and what their robots looked like
