# Ground Intake

**Index:** [[Subsystems]]
**Used in:** [[Shooter Games]] (required), [[Pick and Place Games]] (often)
**Examples:** All games 2018–2026

---

## When to Build One

Whenever game pieces appear on the field floor. Human player station delivery is too slow for competitive cycle times in shooter games. In placement games, ground intake allows auto collection and reduces dependence on human players.

Exception: if the game piece is a rigid panel or hatch that only comes from human players (2019 Hatches), ground intake is not applicable for that piece type.

---

## Core Geometry

```
  Frame perimeter
  ┌────────────────────────────────────┐
  │                robot               │
  │                                    │
  └───────┬──────────────────────┬─────┘
          │   deployed intake    │
          │  ○──────────────○   │   ← roller(s)
          └──────────────────────┘
                 ↓ game piece

  Key dimensions:
  - Roller span ≥ game piece diameter + 1–2 in margin
  - Roller height from floor: 0 in (touches floor) to 2 in (just above)
  - Deployment angle: 30–45° from vertical is typical
```

### Roller Span by Game Piece
| Game | Piece diameter | Minimum roller span |
|------|---------------|---------------------|
| 2026 Rebuilt | 5.91 in | ~8 in |
| 2024 Crescendo | 14 in (ring) | ~16 in |
| 2022 Rapid React | 9.5 in | ~12 in |
| 2020 Infinite Recharge | 7 in | ~9 in |
| 2023 Charged Up (cube) | 9.5 in | ~12 in |
| 2018 Power Up (cube) | 13 in | ~15 in |

---

## Roller Types

### Compliant Rollers (most common)
Soft rubber or foam over a metal hex shaft. Deforms around the game piece, providing grip across a range of contact angles.

- **Stealth wheels** (AndyMark/REV): semi-hard rubber; durable, good grip
- **Fairlane wheels** (softer foam): more compliant; better for rings and irregular shapes
- **Polycord (round belt) on hex shaft:** fast to build, easily replaceable

### Omni Wheels
Rollers oriented 90° to the main wheel. Lets game pieces slide sideways into the intake path rather than bouncing off.

- Place omni rollers at intake edges, compliant wheels in center
- The omni "funnel" guides off-center pieces toward the center
- Common for large or round pieces (balls)

---

## Deployment Mechanisms

The intake must fold within the robot frame perimeter for transport and deploy outward to collect.

### 4-Bar Linkage (most common)
Two parallel arms of equal length connected at top and bottom. Intake stays parallel to floor as it deploys — consistent contact angle with game piece regardless of deployment state.

```
  ┌─── pivot ───────── pivot ───┐  ← fixed to robot
  │                             │
  arm                         arm
  │                             │
  └─── pivot ───────── pivot ───┘  ← intake roller bar
  
  → Intake roller bar stays horizontal throughout motion
```

- Simple, reliable, predictable
- One motor or pneumatic cylinder drives both arms via linkage
- Spring-loaded to deployed position: passive deploy, motor stows

### Direct Pivot
Single pivot point; intake swings down from robot frame. Simpler than 4-bar but roller angle changes as it deploys.

- Acceptable for large pieces where exact approach angle doesn't matter
- Not ideal for rings or pieces that require a specific approach

### Pneumatic Deploy
Cylinder extends to push intake to deployed position.

- Fast deploy (< 0.1 sec)
- Limited adjustability
- Requires compressor and solenoid

---

## Motor and Speed

- **1× Falcon 500 or NEO** per roller bank is standard
- Roller surface speed: 15–25 ft/s typical; faster = more aggressive intake
- Gear down from motor; direct drive is too fast for most rollers
- **Reverse capability** required: to eject wrong-color/jammed pieces

---

## Funnel and Feed Path

The intake must connect to a storage/indexer that feeds the shooter or delivers to the end effector:

```
  [Intake rollers] → [Funnel/channel] → [Indexer] → [Shooter or end effector]
  
  Funnel: tapers wide roller span down to narrow feed channel
  Material: polycarbonate or thin aluminum sheet
  Curve angle: smooth to prevent jamming; avoid 90° turns
```

- **Beam-break sensor** at intake exit: confirms piece was collected; triggers indexer
- **Beam-break at shooter entrance:** confirms piece is staged and ready

---

## Over-the-Bumper vs. Under-the-Bumper

### Over-the-Bumper
Intake deploys over the robot's bumper, reaching the floor in front of the robot. Most common.

- Simple path from intake to interior
- Bumper must have a notch or the intake clears the bumper top

### Under-the-Bumper
Intake fits under the bumper (low clearance). Used when game pieces are small or when Trench clearance is needed (2020, 2026).

- Extremely low profile required
- Limits intake width; harder to build
- Required for 2020 Trench Run robots (10.75 in clearance)

---

## Common Failures

| Failure | Cause | Prevention |
|---------|-------|-----------|
| Piece bounces off rollers | Low roller speed; approach angle wrong | Increase speed; adjust deployment angle |
| Jams at funnel entry | Sharp corner; funnel too narrow | Add radiused transitions; widen funnel 0.5 in |
| Intake drags on floor | Spring tension too high; weight on intake | Reduce spring; add floor limit |
| Deployment fails to stow | Motor stall; linkage binds | Check linkage for interference; verify motor current limit |

---

## See Also

- [[subsystems/Flywheel Shooter]] — intake feeds into this in shooter games
- [[subsystems/End Effector]] — in placement games, intake delivers to end effector
- [[Shooter Games]] — cycle time targets that intake speed contributes to
