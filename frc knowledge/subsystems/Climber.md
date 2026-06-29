# Climber

**Index:** [[Subsystems]]
**Used in:** every FRC game 2018–2026
**Examples:** All games

---

## Why Always Build It

Every FRC game since 2018 has had a climb worth 20–30 pts at maximum. In a typical match, that's 15–25% of total alliance score. No other single mechanism has a comparable ROI for build time invested in a functional (if simple) climber.

**Default decision:** build the climber. The only exception is a robot so weight-constrained it cannot fit one, or a specialist defense robot with zero intent to climb.

---

## Climb Types by Game

| Year | Structure | Climb mechanism | Max pts |
|------|-----------|-----------------|---------|
| 2026 Rebuilt | Tower, 3 rungs (27/45/63 in) | Hook + elevator or arm | 30 (L3) |
| 2025 Reefscape | Barge, cage/chain | Elevator extends into cage | 12 (deep) |
| 2024 Crescendo | Stage, 3 chains (~48 in) | Hook on robot top, winch | 3 (onstage) |
| 2022 Rapid React | Hangar, 4 rungs (29/60/90/96 in) | Rotating multi-arm | 15 (traversal) |
| 2020 Infinite Recharge | Shield Generator, 1 bar (60 in) | Fixed hook + winch | 25 (hang) |
| 2019 Deep Space | Hab Platform (19 in) | Pneumatic stilts or arm | 12 (L3) |
| 2018 Power Up | Single rung (~82 in) | Hook on elevator top | 30 |

---

## The Elevator-as-Climber Strategy

When elevator height ≈ climb bar height, the elevator carriage can carry a hook that latches the bar. No separate mechanism needed.

```
  Elevator extends fully → hook at top clears bar
  Robot drives under bar → hook catches
  Elevator retracts (or motor holds) → robot lifts
  
  Works when:
  - 2018: Scale elevator at ~82 in, rung at ~82 in ✓
  - 2026: Elevator for scoring at ~65 in, High Rung at 63 in ✓
  - 2024: Elevator (if tall enough) reaches Stage chain at ~48 in ✓
```

This is the most weight-efficient climb solution — adds ~0.5 lb (just the hook hardware) to an existing mechanism.

**Check this first before designing a separate climber.**

---

## Hook Design

The hook is the physical interface that catches the bar.

### Passive Hook (most common)
A rigid J-shaped hook that catches the bar when the robot drives forward and retracts.

```
  ┌──── elevator carriage / arm ────┐
  │                                  │
  │   J-hook → catches rung bar      │
  │                                  │
  └──────────────────────────────────┘
  
  Robot approaches bar, hook clears bar from below, robot reverses
  slightly → hook seated on bar → elevator/arm retracts → robot lifts
```

- No actuator needed on hook itself
- Must clear bar height: hook opening must be wider than bar diameter (~1.25 in)
- Add latch mechanism (spring-loaded catch) to prevent accidental release

### Active Latch Hook
Spring-loaded jaw that opens to receive bar, snaps shut once bar is inside.

- More secure than passive hook
- Requires a release mechanism to unhook (if needed)
- Good for swinging bars (2022 Traversal)

---

## Winch Mechanism

For climbs where the elevator isn't the climbing actuator, a dedicated winch pulls the robot up.

```
  Bar (at height)
       │
       │ rope/strap
       │
  ○───winch drum───○ motor
  
  Winch drum diameter: 1–2 in typical
  Rope: Dyneema or Spectra (high strength, low stretch, lightweight)
  Motor: 1× Falcon 500 with ~15:1+ reduction for lifting force
  
  Force calculation:
  Robot weight: 120 lb
  Mechanical advantage needed: 120 lb / motor stall torque
  With 15:1 reduction on a Falcon: ~enough for fast climb in 3–5 sec
```

- **Brake mode** on motor controller: holds robot at height when not actively winding
- **Current limit:** prevent motor burnout during stall (robot at full hang)
- **Ratchet mechanism:** mechanical fallback if motor fails; robot stays up

---

## Multi-Rung Climbers (2022 Rapid React)

Traversal climb in 2022 required reaching 3 consecutive rungs at 60, 90, and 96 in. This drove complex rotating arm designs:

```
  Arms rotate outward → catch Mid Rung (60 in)
  Robot lifts off floor
  Arms extend further → catch High Rung (90 in)
  Arms release Mid → robot now on High
  Arms reach Traversal (96 in, swinging)
  Arms release High → robot on Traversal
```

- Requires two independent arm mechanisms (or very complex single arm)
- Timing is critical; swinging Traversal bar adds unpredictability
- Only necessary when Traversal vs. High point delta justifies the complexity (15 pts vs. 10 = worth it)

---

## Buddy Climb

Some games reward carrying an alliance partner on your climber (2019, 2025 Reefscape deep hang).

- Requires the structure to handle ~250 lb combined weight
- Alignment assistance needed (alliance partner robot must approach from specific direction)
- Typically a hook or platform on the climbing robot that a partner latches onto
- High-value when available: 2× endgame points for one robot's mechanism investment

---

## Endgame Timing

A climber that takes 10 seconds to execute needs to start at T-12 or earlier. A 5-second climber can wait until T-7.

- Practice climb execution until time is consistent
- Build driver alert at a specific countdown (e.g., 20 seconds left = start climb sequence)
- Partial climbs (lower rung) are better than a failed attempt at a higher rung

---

## Common Failures

| Failure | Cause | Prevention |
|---------|-------|-----------|
| Hook misses bar | Approach angle off; hook too small | Practice approach path; widen hook opening |
| Robot falls mid-climb | Motor browns out under load | Current limit; brake mode; ratchet backup |
| Can't reach bar height | Mechanism too short | Re-verify bar height early in design; include 2 in margin |
| Climber interferes with other mechanisms | Shared mechanism conflicts | Design and test climb sequence before final build |

---

## See Also

- [[subsystems/Elevator]] — frequently doubles as climb mechanism
- [[Game Archetypes]] — endgame ROI context
