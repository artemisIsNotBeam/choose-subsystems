# End Effector

**Index:** [[Subsystems]]
**Used in:** [[Pick and Place Games]]
**Mounted on:** [[subsystems/Elevator]] carriage
**Examples:** [[games/2025 Reefscape]], [[games/2023 Charged Up]], [[games/2019 Destination Deep Space]]

---

## Definition

The end effector is the mechanism at the top of the elevator that grips, holds, and releases game pieces. It is the interface between the robot and the scoring target. Every pick-and-place game has a unique game piece, and the end effector must be designed around that piece's geometry.

---

## Piece-to-Mechanism Matching

| Game | Piece | Shape | Effective mechanism |
|------|-------|-------|---------------------|
| 2025 Reefscape | Coral | Rigid ring, 4.5 in OD | Narrow guide channel + roller pair to press onto branch |
| 2023 Charged Up | Cone | 12.5 in tall cone, tip-up/tip-down | Wide-mouth rollers; funnel entry; flip for ground pickup |
| 2023 Charged Up | Cube | 9.5 in foam cube | Side rollers ~12 in apart; compliant wheels |
| 2019 Deep Space | Hatch Panel | 19 in flat disc, two bump tabs | Suction cup (pneumatic) or spring clips |
| 2019 Deep Space | Cargo | 13 in foam ball | Roller intake inside rocket port; same as ground intake |
| 2018 Power Up | Power Cube | 13 in foam cube | Side rollers; wide-mouth funnel |

**Do not design a universal end effector** unless the two pieces are geometrically similar. A mechanism that "handles both" almost always handles both worse than dedicated mechanisms handle each.

---

## Mechanism Types

### Roller Intake (for cubes, balls, rings)
Two counter-rotating rollers that grip the piece on opposing faces. Most versatile for soft game pieces.

```
  ○ roller ←─── piece ───→ roller ○
  
  Intake: both rollers spin inward (piece pulled in)
  Hold:   rollers stop or hold current (passive grip)
  Eject:  both rollers spin outward
```

- Works for cubes (2018, 2023), balls (2019 Cargo), and rings (2025 Coral with modifications)
- Roller span = piece width + small compression
- Compliant wheels recommended for forgiving grip

### Suction Cup (for flat panels)
Pneumatic suction cup grips flat disc-shaped pieces (2019 Hatch Panels).

```
  Cylinder extends → suction cup contacts panel face
  Vacuum engages → panel held
  Cylinder retracts → panel pulled to robot
  
  To release: vacuum off + small positive pressure burst
```

- Reliable and fast for flat pieces
- Requires compressor + solenoid
- Sensitive to panel face cleanliness; debris breaks suction
- Backup: spring-loaded clips as secondary grip

### Spring Clip / Latch (for panels with tabs)
Passive clips that snap over the Hatch Panel bumps. Piece locks in; robot pushes to release.

- No pneumatics needed
- Release requires pressing against the port (placement force releases the clip)
- Simpler than suction; less failure modes

### Fork / Prong (for game pieces with holes)
Rigid prongs or a fork geometry that slides into a hole or around a feature.

- Precise alignment required on approach
- Works well for rings or pieces with defined geometry (Coral)
- Simple to build; no moving parts

---

## Wrist Integration

Most high-node targets require the end effector to approach at a specific angle. The wrist is a single-DOF rotation on the elevator carriage that sets this angle.

```
  Elevator carriage
  │
  └── wrist pivot ── (motor or servo) ── end effector
  
  Preset angles per node height:
  - Floor intake position: wrist forward / down
  - Low node: slight tilt
  - High node: specific angle matching target geometry
```

**Key design point:** the wrist pivot should be close to the CG of the end effector + game piece. A heavy end effector with a distant pivot requires large motor torque to hold position and creates large inertia.

- **Motor:** NEO 550 or Falcon 500 with high reduction (20:1+) for holding torque
- **Encoder:** absolute encoder (CANCoder or through-bore encoder) for position repeatability
- **Presets:** button per height; driver does not manually control wrist angle at speed

---

## Weight Budget

The end effector sits at the highest point of the elevator — its weight has the maximum CG impact.

```
  CG shift per pound at full extension:
  At 70 in height, robot CG at 12 in → moment arm = 58 in
  1 lb at 70 in shifts robot CG by: 1 × 58 / 120 (robot mass) ≈ 0.5 in

  Every pound saved on the end effector is worth ~3× the CG impact of a pound saved elsewhere
```

- Aluminum plate over steel; polycarbonate over aluminum where strength allows
- Minimize hardware count; combine functions where possible
- Target: end effector + game piece ≤ 3 lb

---

## Sensor Integration

- **Beam-break at entry:** confirms game piece is held; prevents raising elevator with no piece
- **Current spike on roller motor:** alternative piece-detection (motor stalls when piece loads)
- **Limit switch on suction:** confirms suction cup has sealed
- **Color sensor (2022, 2023):** game-piece type detection where multiple piece types exist

---

## Common Failures

| Failure | Cause | Prevention |
|---------|-------|-----------|
| Piece drops at high node | Grip insufficient; vibration during raise | Tighten roller compression; add piece retention latch |
| Suction fails at speed | Panel face dirty or moving | Add mechanical backup clip; slow approach |
| Wrist oscillates at setpoint | PID too aggressive; low-inertia system | Reduce D gain; add motion profile |
| End effector too heavy | Over-built structure | Target < 3 lb; use polycarbonate |

---

## See Also

- [[subsystems/Elevator]] — what the end effector mounts on
- [[subsystems/Ground Intake]] — delivers game pieces to the end effector path
- [[Pick and Place Games]] — placement precision requirements that drive end effector design
