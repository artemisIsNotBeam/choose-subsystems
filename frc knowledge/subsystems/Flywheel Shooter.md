# Flywheel Shooter

**Index:** [[Subsystems]]
**Used in:** [[Shooter Games]]
**Examples:** [[games/2026 Rebuilt]], [[games/2024 Crescendo]], [[games/2022 Rapid React]], [[games/2020 Infinite Recharge]]

---

## When to Build One

Any game where game pieces are launched into a goal at height. Flywheel shooters are the dominant mechanism for ball and ring game pieces in FRC. Alternatives (punchers, catapults) are situationally useful but flywheels win on consistency and adjustability.

---

## Dual Flywheel — Standard Architecture

Two counter-rotating wheels (top and bottom) that squeeze the game piece and launch it. The speed differential between top and bottom controls backspin.

```
         ┌──────────────┐
  top    │  ○ motor     │  ← top wheel, faster
  wheel  │              │
         │   game piece │ → launched
         │              │
  bottom │  ○ motor     │  ← bottom wheel, slower
  wheel  └──────────────┘

  Ball exits with backspin proportional to (top speed − bottom speed)
  Backspin stabilizes flight and reduces bounce-out at goal rim
```

**Why not single flywheel?** Single flywheel requires a static backplate. The ball scrubs against the plate, wears unevenly, and you can't apply backspin. Dual flywheel is strictly better.

---

## Key Design Variables

### Wheel Diameter
- **4 in wheels:** most common; compact; standard FRC compliant wheel
- **6 in wheels:** more surface contact time → more consistent energy transfer → better accuracy
- Larger diameter = same surface speed at lower RPM = more torque at the contact point

### Wheel Spacing (gap between top and bottom)
- Gap = game piece diameter − compression
- **Compression:** squeeze the game piece 0.25–0.5 in smaller than its natural diameter
- Too little compression: ball slips, velocity inconsistent
- Too much: ball deforms, velocity inconsistent in the other direction
- Start at 0.25 in compression and tune empirically

### Wheel Material
- **Colson wheels** (hard polyurethane): durable, consistent grip, minimal wear
- **Compliant (Fairlane) wheels** (soft): more forgiving of sizing variation; good for rings
- **Stealth wheels** (semi-hard rubber): middle ground; common in FRC

---

## Hood vs. Hoodless

### Fixed Hood
Single angled surface above the exit. Ball exits at a fixed angle set by the hood geometry.

- Simple, no moving parts
- Pre-set for a specific shooting distance (or narrow range)
- Sufficient for games where robots shoot from a fixed zone

### Adjustable Hood
Servo or motor-driven hood that changes exit angle. Combined with variable wheel speed, enables shooting from any field position.

- Required for games where vision auto-aim at variable distances is key (2024 Crescendo)
- Adds mechanical complexity and a failure point
- Must be tuned and characterized at many angles

**Decision rule:** if your robot will shoot from one or two preset positions, use a fixed hood. If you need full-field shooting, invest in a variable hood.

---

## Velocity Control

Flywheel RPM must be consistent shot-to-shot. Any RPM drop between shots causes the next ball to be under-powered.

**What drops RPM:**
- Ball contact transfers energy from wheel to ball (intentional)
- Recovery time between shots depends on motor power and flywheel moment of inertia

**How to mitigate:**
- **Higher moment of inertia (heavier/larger wheels):** flywheel stores more energy; RPM sag per shot is smaller
- **Feed-forward velocity control (not just PID):** commands enough motor voltage to maintain speed, not just correct error
- **Shot delay:** don't release the next ball until RPM recovers to within ±X RPM of setpoint
- **Velocity-based shoot command:** only fire when current velocity ≥ threshold, not on timer

**RPM tolerance:** ±50 RPM on a 4000 RPM flywheel is tight. ±200 RPM is workable. Tune empirically from field shots.

---

## Motors

- **2× Falcon 500 or Kraken X60** per flywheel wheel (top + bottom = 4 motors total for dual flywheel)
- Or **1× Falcon 500 per wheel** with a 1:1 gear ratio — this is fine for most games
- Neo motors are viable but Falcon/Kraken integrate encoder + controller, reducing wiring complexity
- **Do not use CIM motors.** Too slow to recover RPM between shots.

---

## Shooter Tuning Process

1. Set hood to target angle for your primary shooting distance
2. Spin flywheels to a test RPM; shoot one ball; observe where it lands
3. Adjust RPM until ball lands on target from that distance
4. Record: distance → RPM pair
5. Repeat at 3–5 distances; build interpolation table
6. Tune compression if shots are consistently off-target laterally (wheel speed symmetry issue)

---

## Vision Integration

A shooter without vision auto-aim is limited to pre-practiced fixed positions. With vision:

1. Limelight measures horizontal angle to AprilTag on goal
2. Distance estimated from tag size or known tag height + camera angle
3. Lookup table returns (RPM, hood angle) for that distance
4. Robot auto-rotates to zero horizontal angle error
5. Fires when: RPM within threshold AND angle within threshold

See [[subsystems/Swerve Drive]] for how chassis rotation integrates with auto-aim.

---

## Common Failures

| Failure | Cause | Prevention |
|---------|-------|-----------|
| Inconsistent shot distance | RPM sag between shots | Higher-inertia wheels; shoot-when-ready gate |
| Ball jams at entry | Compression too tight; misaligned feed | Test-fit with real game pieces; add chamfer to entry |
| Wheel wear | Frequent high-compression contact | Inspect wheels weekly; Colson wheels last longer than foam |
| Hood slip | Servo stripped | Use stronger servo; add position feedback |

---

## See Also

- [[subsystems/Ground Intake]] — feeds the shooter
- [[Shooter Games]] — game-level context for why this mechanism is meta
- [[robots/Team 254 The Cheesy Poofs]], [[robots/Team 2910 Jack in the Bot]] — examples of elite shooter implementations
