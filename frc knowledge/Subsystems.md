# Subsystems

Mechanism reference files. Each page covers design variants, critical dimensions, motor choices, and tradeoffs.

---

## Mechanisms

| File | What it covers |
|------|----------------|
| [[subsystems/Elevator]] | Cascaded vs. continuous rigging, stage count math, motor sizing, CG |
| [[subsystems/Flywheel Shooter]] | Dual flywheel design, hood types, spin control, velocity consistency |
| [[subsystems/Ground Intake]] | Roller geometry, deployment linkages, game-piece-specific considerations |
| [[subsystems/End Effector]] | Claws, suction, rollers, wrists — matching mechanism to game piece shape |
| [[subsystems/Climber]] | Bar hook types, winch sizing, multi-rung strategies |
| [[subsystems/Swerve Drive]] | Module options, CAN budget, odometry, common failure modes |

---

## Which Mechanism for Which Game Type

| Game type | Primary mechanism | Secondary |
|-----------|------------------|-----------|
| Shooter | [[subsystems/Flywheel Shooter]] + [[subsystems/Ground Intake]] | [[subsystems/Climber]] |
| Pick-and-place | [[subsystems/Elevator]] + [[subsystems/End Effector]] | [[subsystems/Climber]] |
| Either | [[subsystems/Swerve Drive]] | always |

---

## See Also

- [[Game Archetypes]] — which mechanisms are meta for each game type
- [[Robots]] — how top teams have implemented these mechanisms
