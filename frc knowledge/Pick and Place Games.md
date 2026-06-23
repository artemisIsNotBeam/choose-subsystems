# Pick and Place Games

**Archetype index:** [[Game Archetypes]]
**Contrast with:** [[Shooter Games]]

---

## Definition

Robots collect rigid game pieces and **deposit them precisely on specific scored positions** — pegs, shelves, slots, branches. Points scale with height: harder, higher targets are worth more. Volume still matters, but **reaching the top tier** is the gating capability that separates competitive robots from the rest.

**The gating question:** *Can you reliably place on the highest node?*

**What limits your score:** reach height and placement precision. A robot that can't reach the top node competes for the same lower targets as every other mid-level robot — it gets crowded out.

---

## FRC Pick-and-Place Games (2018–2026)

| Year | Game | Piece | Highest target | Target height |
|------|------|-------|----------------|---------------|
| 2025 | [[games/2025 Reefscape\|Reefscape]] | Coral, 4.5 in ring | L4 Reef branch | 72 in |
| 2023 | [[games/2023 Charged Up\|Charged Up]] | Cone / Cube | High Cone peg | ~58 in (tip of placed cone) |
| 2019 | [[games/2019 Destination Deep Space\|Deep Space]] | Hatch Panel / Cargo | Rocket High port | 91–95 in |
| 2018 | [[games/2018 FIRST Power Up\|Power Up]] | Power Cube | Scale plate | 60 in (level), up to 84 in (tipped) |

---

## Reach Analysis — The Core Design Problem

Every pick-and-place game is fundamentally an elevator/arm sizing problem. The highest node height minus your robot's starting mechanism height equals the minimum mechanism travel.

```
  General formula:
  Required travel = target height − mechanism starting height

  Example — 2025 Reefscape L4:
  Target height:      72 in
  Mechanism start:    ~18 in (carriage at bottom of elevator)
  Required travel:    54 in minimum
  → 2-stage cascaded elevator (each stage ~27 in) or 3-stage shorter stages

  Example — 2019 Deep Space High Rocket:
  Target height:      91–95 in
  Mechanism start:    ~18 in
  Required travel:    73–77 in
  → 2-stage elevator reaching 75+ in; 3-stage for more margin

  Example — 2018 Power Up Scale (tipped):
  Target height:      up to 84 in
  Mechanism start:    ~12 in
  Required travel:    72 in
  → Full-height 2-stage or 3-stage elevator
```

**One-stage elevators max out around 36–42 in of travel.** They can reach Mid nodes (2023) or low ports (2019) but not the top tier. If the highest node exceeds ~54 in, design for 2 stages minimum.

---

## Placement Precision — The Second Constraint

Height is necessary but not sufficient. The target must be hit with enough precision to seat the game piece correctly.

| Game | Target size | Tolerance | What enables precision |
|------|------------|-----------|----------------------|
| 2025 Reefscape L4 | ~2 in slot | ± 0.5 in | Vision + swerve lateral snap |
| 2023 Charged Up High Cone | 1.2 in peg | ± 0.5 in | AprilTag alignment + position preset |
| 2019 Deep Space High Hatch | 14 in opening | ± 1 in | Camera + practiced approach |
| 2018 Power Up Scale | ~5 ft plate | ± 3 in | Dead-reckoning sufficient |

Placement tolerance tightens with height — the harder target has the smallest margin. At top nodes, **driver alignment at cycle speed is not reliable**. Vision correction is required.

---

## Meta Subsystems

### Tall Elevator — required

**What to build:**
- **Cascaded 2-stage** for 50–70 in travel; **3-stage** for 70+ in
- Continuous rigging (single chain/rope loops all stages simultaneously) is simpler to build and more reliable than staged rigging
- Motor: 2× Falcon 500 / Kraken X60 standard; elevator is the highest-load mechanism on the robot
- Hard stops at top and bottom; software position limits before hard stops to protect mechanism
- Travel should comfortably exceed target height — build in 3–5 in of margin

**Common mistake:** sizing elevator to exactly the target height with no margin. Any flex, slop, or misalignment in the mechanism causes placement failures right at the limit.

---

### Wrist / Angled End Effector — almost always required

High nodes rarely accept a straight vertical approach:
- 2025 Reefscape L4: branch is angled 35° from vertical — Coral must be tilted to seat
- 2023 Charged Up High Cone: cone must be placed downward over a peg — requires forward tilt
- 2019 Deep Space: Hatch must be pressed flat against port face — requires precise horizontal approach

**What to build:**
- Single-DOF wrist on the elevator carriage (1 motor)
- Position presets per node height — driver selects level, wrist auto-moves to correct angle
- Keep wrist weight minimal; it's at the top of the elevator where it hurts CG most

---

### Game-Piece-Specific End Effector — required

Each game has a unique piece. Generic designs underperform:

| Piece | Effective intake/outtake |
|-------|--------------------------|
| Foam ball (Cargo, 2019) | Compliant rollers, ~13 in span |
| Rigid ring (Coral, 2025) | Narrow guide channel; roller pair to seat ring on branch |
| Flat disc (Hatch Panel, 2019) | Suction cup (pneumatic) or spring-loaded clips |
| Cone (2023) | Wide-mouth rollers that grip the body; separate flip for ground pickup |
| Cube (2018, 2023) | Side rollers ~15 in apart; compliant wheels |

**Don't build a universal end effector** that handles all piece types if pieces need to be handled at speed. Dedicated end effectors per piece are faster and more reliable; a switchable mechanism (2023's dual-mode) works but adds complexity.

---

### Vision Alignment (AprilTags) — required since 2023

Pre-2023: retroreflective tape + camera was sufficient.
2023+: AprilTags on all major field elements. Use them.

**What to build:**
- Limelight 3 (or 2+) mounted for clear sight line to scoring targets
- Snap-to-target: when driver is within ~3 ft of target, auto-correct X/Y position using tag
- Elevator height presets keyed to game level (button per node height)
- Do not rely on driver to manually align at high node — at 72 in the margin is 0.5 in

---

### Swerve Drive — required

Pick-and-place requires approaching a specific target from a specific direction at a specific offset. Swerve provides:
- Lateral correction without rotating robot body — approach at right angle, adjust sideways
- Precise position hold while elevator extends and end effector seats piece
- Quick escape after placing without full turn

---

### Endgame Climber — almost always required

Pick-and-place endgames have consistently rewarded climbs at 10–30 pts. If the elevator reaches climb bar height, the hook is essentially free to add.

---

## Scoring Strategy

### Tier 1 vs. Tier 2 robots

```
  Tier 1 robot: reaches highest node, vision-aligned, consistent
  → Cycle time: 6–9 sec per piece (drive + raise + align + place + lower + drive back)
  → 15–17 cycles in 2:20 teleop at top nodes

  Tier 2 robot: reaches mid node only, driver-aligned
  → Cycle time: 5–7 sec (faster to mid height)
  → 20+ cycles but at 60% the point value

  Tier 1 wins: 17 cycles × 5 pts (top node) = 85 pts
  Tier 2 loses: 20 cycles × 3 pts (mid node) = 60 pts
  
  → The point premium of the top node outweighs the cycle speed deficit
```

**This math has held in every pick-and-place game.** The highest node is always worth building to reach.

---

## Cycle Time Analysis

| Factor | Competitive target | How to improve |
|--------|-------------------|----------------|
| Drive to game piece | ≤ 3 sec | Consistent human player station position; fast intake |
| Intake time | ≤ 1 sec | Piece-matched end effector; sensor confirms pickup |
| Drive to scoring target | ≤ 3 sec | Swerve; pre-set approach angles |
| Raise elevator + vision align | ≤ 2 sec | Elevator speed tuning; snap-to-target triggers automatically |
| Place and release | ≤ 1 sec | Reliable seat mechanism; don't wait for driver confirmation |
| Lower + exit | ≤ 1 sec | Elevator lowers while driving away |
| **Total** | **≤ 11 sec** | **≈ 12–13 cycles in 2:20 teleop** |

---

## Common Design Mistakes

| Mistake | Why it hurts |
|---------|-------------|
| Elevator travel too short | Can't reach top node; competing for mid nodes with everyone else |
| No wrist/angle control | Straight-up elevator approach fails on angled or forward-facing targets |
| Over-relying on driver alignment | At top nodes, ± 0.5 in tolerance is faster than a driver can react |
| Building two full intakes (one per piece type) | Weight penalty; usually one piece dominates scoring anyway |
| Ignoring elevator CG | Tall elevator raised high shifts CG; robot tips at full extension if not accounted for |

---

## Links

- [[Game Archetypes]] — classification framework and decision flow
- [[Shooter Games]] — the other archetype
- [[Winners]] — which teams won pick-and-place games and what their robots looked like
