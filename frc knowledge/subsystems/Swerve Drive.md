# Swerve Drive

**Index:** [[Subsystems]]
**Used in:** every competitive FRC robot post-2022

---

## Why Always Swerve

Swerve (holonomic) drive allows the robot to translate in any direction while independently controlling rotation. This enables:
- **Auto-aim:** chassis rotates to face goal while driver translates freely
- **Lateral correction:** approach scoring targets from the exact right angle; adjust sideways without re-orienting
- **Defense evasion:** strafe away from contact without slowing down
- **Cycle efficiency:** no time lost turning to face the next target

The performance gap between a swerve robot and a tank drive robot in a modern FRC game is large enough that tank drive is not competitive at regional or above. Build swerve.

---

## Module Options

### SDS MK4i (most common)
- **Bevel-gear drive:** low profile, robust
- **Drive ratio options:** L1 (13.5 ft/s), L2 (16.3 ft/s), L3 (18.0 ft/s), L4 (19.3 ft/s)
- Motor: Falcon 500 or Kraken X60 for drive; Falcon 500 or NEO for steer
- **Recommended:** L2 or L3 ratio for most games; L4 for open-field games where speed matters

### REV MAXSwerve
- Integrated design; less assembly time
- Compatible with NEO motors
- Good option for teams already using REV ecosystem

### West Coast Products (WCP) SwerveX
- Higher quality machining
- Similar performance to MK4i

### Kraken X60 + MK4i
- Kraken X60 provides more power density and integrated torque-current control
- Increasingly standard at top teams as of 2024–2025

---

## Module Layout

Standard layout: 4 modules, one per corner.

```
  ┌────────────────────────────────┐
  │  ○ module        ○ module      │
  │                                │
  │         robot frame            │
  │                                │
  │  ○ module        ○ module      │
  └────────────────────────────────┘
  
  Wheelbase and track width: typically 24–28 in square
  Wider base = more tipping resistance (important for tall elevators)
  Larger wheelbase = more stable at speed, worse at tight turns
```

---

## CAN Bus and Electrical

Each swerve module uses 2 motors (drive + steer) and 1 absolute encoder (CANCoder or through-bore).

- **4 modules × 2 motors = 8 motor controllers** on CAN bus
- Plus PDH, RoboRIO, Pigeon IMU, Limelight → CAN bus is crowded
- Use CAN loop topology (daisy-chain), not star wiring
- Kraken X60 with Phoenix 6: higher CAN bandwidth efficiency than Falcon 500 + Talon FX

**Total motor count for a full competitive robot:**
- 8 drive/steer motors
- 2–4 elevator motors
- 2 shooter motors
- 1–2 intake motors
- 1 climber motor
- = 14–17 motors total; all on CAN

---

## Odometry and Localization

Swerve odometry tracks robot position on field using module states (velocity + heading) integrated over time.

- **Basic odometry:** `SwerveDriveOdometry` in WPILib; accurate over short distances; drifts over time
- **Pose estimation:** `SwerveDrivePoseEstimator` + vision corrections from AprilTags; resets accumulated error each time a tag is seen
- **IMU (Pigeon 2 or NavX):** required for field-oriented drive; also fuses with odometry

Good pose estimation is required for:
- Auto routines (path following using PathPlanner or Choreo)
- Vision-based alignment to scoring targets
- Driver-assist snap-to-heading features

---

## Field-Oriented Drive

All competitive swerve robots use field-oriented drive: joystick forward always means field-forward (toward opponent alliance wall), regardless of which way the robot is pointing.

- Requires gyro (Pigeon 2 or NavX) for heading reference
- Driver learning curve is much lower than robot-oriented drive
- **Zero heading button:** resets field orientation to current robot heading (recovery from IMU drift)

---

## Common Tuning Steps

1. **Steer PID:** each module steers independently; tune P gain until fast, no oscillation
2. **Drive velocity:** tune feedforward (kS, kV) from measured free-speed voltage vs. velocity
3. **Odometry calibration:** drive straight 10 ft; measure actual vs. expected
4. **PathPlanner / Choreo:** tune holonomic drive controller (translation PID + rotation PID) until paths follow accurately

---

## Common Failures

| Failure | Cause | Prevention |
|---------|-------|-----------|
| Module skids sideways | Steer encoder offset wrong at boot | Zero all modules to forward; verify CANCoder offsets |
| Oscillation in auto paths | Translation/rotation PID too aggressive | Reduce P gains; increase D |
| IMU drift | Gyro recalibration in match | Pigeon 2 has better drift resistance than NavX; mount rigidly |
| CAN bus drops | Too many devices; bad termination | Verify 120 Ω terminator at each end of chain; use Phoenix 6 |
| Module seizes | Bevel gear debris or worn bearing | Inspect and grease modules before each event |

---

## See Also

- [[subsystems/Flywheel Shooter]] — auto-aim depends on chassis rotation from swerve
- [[subsystems/Elevator]] — wide swerve base needed to counteract tall elevator CG
- [[Game Archetypes]] — why swerve is meta in both archetypes
