# Elevator

**Index:** [[Subsystems]]
**Used in:** [[Pick and Place Games]]
**Examples:** [[games/2025 Reefscape]], [[games/2023 Charged Up]], [[games/2019 Destination Deep Space]], [[games/2018 FIRST Power Up]]

---

## When to Build One

Any pick-and-place game where the highest scoring target exceeds ~30 in. Below that, a fixed-height arm is simpler. Above 30 in, an elevator is almost always the right choice over a long rotating arm (better weight distribution, less torque on pivot).

---

## Stage Count

Determine required travel first, then choose stages:

```
Required travel = target height − carriage starting height

Single stage:    ~30–40 in travel   (mid nodes only)
2-stage cascade: ~55–70 in travel   (most games' top nodes)
3-stage cascade: ~75–100 in travel  (Deep Space High Rocket at 95 in)

Rule of thumb: each stage contributes (elevator frame height − carriage height) of travel
  e.g. 30 in frame → ~26 in travel per stage
  2-stage → ~52 in; 3-stage → ~78 in
```

**Design with 3–5 in margin above the target.** Mechanism flex, chain stretch, and CG shift all reduce effective reach at full extension.

---

## Rigging Types

### Cascaded (most common)
Each stage is driven by a separate chain/rope/strap. Stages move sequentially — first stage extends fully before second stage starts.

- Simpler to build; more predictable motion
- Easy to tune each stage independently
- Most common in competitive FRC

### Continuous (cascade-style but all stages move together)
Single chain or rope routed through all stages simultaneously. All stages extend at the same rate.

- Faster to full extension (all stages move at once)
- More complex rigging; single point of failure
- Used by 254, 6328, and other top teams

### Cascade vs. Continuous
| | Cascaded | Continuous |
|--|----------|------------|
| Speed | Slower (sequential) | Faster (simultaneous) |
| Build complexity | Lower | Higher |
| Failure mode | One stage fails independently | Rope break = full failure |
| Tuning | Per-stage independently | Whole system at once |

---

## Carriage and Stages

- **Stages:** typically aluminum box tube (2×1 or 1×1 in) nested inside each other
- **Bearings:** HDPE or nylon slide bearings, or V-groove rollers on angle stock
- **Inline rollers** on each stage keep stages aligned as they extend

**Stage separation:** stages should have ~1–2 in of overlap at full extension to prevent binding. Too little overlap → stage can cock and jam.

---

## Motors and Gearing

- **2× Falcon 500 / Kraken X60** is standard for a 2-stage elevator
- More stages or heavier carriage → 2 motors minimum; consider 3
- **Gear ratio:** 4:1 to 8:1 typical; lower ratio = faster, higher = more torque for holding position
- **Hold current:** elevator must hold position against gravity at full extension; motion magic or position PID required

**Do not use a single motor.** If it browns out under load, the carriage falls. Two motors share the load and provide redundancy.

---

## CG and Stability

CG rises as elevator extends. At full extension with a game piece, top-heavy instability is real:

```
  Approximate CG shift:
  Carriage mass × (extension height − robot CG height) / total robot mass
  
  A 5 lb carriage at 70 in extension on a 120 lb robot:
  shifts CG up by 5 × (70 − 20) / 120 ≈ 2 in
  
  On a 28 in wide robot: tipping threshold ≈ 14 in from center
  CG shift of 2 in leaves 12 in of lateral margin — acceptable
  But if robot accelerates hard at full extension, dynamic CG shifts further
```

- Keep carriage and game piece as light as possible
- Don't extend to full height while accelerating; slow down before raising
- Wider robot base = more tipping resistance

---

## Limit Switches and Software

- **Hard stop at bottom:** physical stop + limit switch; prevents carriage from crashing into frame
- **Hard stop at top:** prevents over-extension; software limit first, physical as backup
- **Position presets:** one button per game node height (L1, L2, L3, L4); driver doesn't manually adjust
- **Motion Magic (CTRE) or ProfiledPIDController (WPILib):** trapezoidal motion profile; smooth acceleration and deceleration prevents oscillation at setpoint

---

## Common Failures

| Failure | Cause | Prevention |
|---------|-------|-----------|
| Chain skips | Insufficient chain tension; worn sprockets | Tensioner; replace chain before season |
| Stage binds at extension | Misaligned slides; too little overlap | Check alignment on flat surface; maintain 1–2 in overlap |
| Carriage falls under power cut | No braking; brownout | Lock motor (brake mode); current limit |
| CG tip at full extension | Heavy carriage; fast acceleration | Slow auto-raise; limit drive speed above certain height |

---

## See Also

- [[subsystems/End Effector]] — what mounts on the carriage
- [[Pick and Place Games]] — where elevator travel math comes from
- [[robots/Team 1323 MadTown Robotics]], [[robots/Team 254 The Cheesy Poofs]] — examples of well-executed elevator designs
