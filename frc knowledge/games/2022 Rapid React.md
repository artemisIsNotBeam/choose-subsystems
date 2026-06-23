# 2022 — Rapid React

**Season:** 2022 · **Theme:** Industrial / rapid manufacturing
**Championship winners:** [[Winners#2022 — Rapid React]]

---

## Field Geometry

```
  [UPPER HUB]  ← circular opening, center at ~104 in (8.67 ft) off floor
  [LOWER HUB]  ← outer ring, center at ~60 in (5 ft) off floor
  Both are concentric; Lower Hub surrounds Upper Hub

  Hub diameter (outer ring):  ~54 in
  Upper Hub opening diameter: ~26 in (inner target)

         ← ~54 ft field →
  [HANGAR]  (alliance-side, above alliance wall)
  Low Rung:        ~29 in (2.4 ft) off floor
  Mid Rung:        ~60 in (5.0 ft) off floor
  High Rung:       ~90 in (7.5 ft) off floor   ← fixed bar
  Traversal Rung:  ~96 in (8.0 ft) off floor   ← swinging bar

  [TARMAC]  ← robot starting area, circular arc ~8 ft from Hub center
```

**Game piece — Cargo:** foam ball, 9.5 in diameter.

---

## Key Dimensions and Mechanical Consequences

| Dimension | Value | What it drives |
|-----------|-------|----------------|
| Upper Hub center height | ~104 in (8.67 ft) | Shooter must loft ball to 104 in from variable distances |
| Upper Hub opening diameter | ~26 in | Small target; requires consistent shooter velocity and angle |
| Lower Hub center height | ~60 in (5 ft) | Fallback target; easy to hit but lower value |
| Cargo diameter | 9.5 in | Intake rollers must span ≥ 9.5 in; compliant wheels grip ball |
| Tarmac radius | ~8 ft from Hub | Auto shots from Tarmac edge ≈ 8 ft from Hub |
| Typical teleop shot distance | 10–20 ft from Hub | Determines shooter wheel speed range |
| Low Rung height | 29 in | Reachable by any robot that can extend ≈ 30 in; minimal mechanism |
| Mid Rung height | 60 in | Hook at 60 in; needs arm extending ~5 ft or starting with hook pre-deployed |
| High Rung height | 90 in | Hook must clear 90 in — at robot top; requires full extension |
| Traversal Rung | 96 in, swings | Robot must catch the swinging bar and transfer from High; dynamic challenge |

---

## Shooter Geometry

Upper Hub is the key target. The geometry changes significantly with distance:

```
  From 8 ft (Tarmac edge, close auto):
      launch angle ≈ 70° — very steep, slow ball, easy to spin into Hub
  
  From 14 ft (mid-field, typical teleop):
      launch angle ≈ 52° — standard flywheel shot
  
  From 20 ft (far field):
      launch angle ≈ 40° — flatter shot, faster wheel speed

  Upper Hub rim is 26 in diameter — small at distance.
  Backspin (on ball) reduces bounce-out; most top robots applied spin via offset wheel speeds.
```

- Most top robots shot from a **fixed "tuned zone"** rather than full variable range — less code complexity, more consistency
- A fixed-hood shooter with one or two pre-set speeds was sufficient for 1–2 distance presets
- Variable speed interpolation became common at high levels to enable anywhere-on-field shots

---

## Hangar Geometry

The Hangar is the most mechanically demanding endgame in Rapid React. The Traversal climb requires:

```
  Step 1: Hook onto Mid Rung at 60 in  → lift to clear Mid
  Step 2: Extend secondary hook to High Rung at 90 in
  Step 3: Release Mid; lift to High
  Step 4: Extend to Traversal Rung (swinging) at 96 in
  Step 5: Release High; lift to Traversal
  
  Robot must travel vertically: 0 → 60 → 90 → 96 in across 3 rungs
  Traversal is a dynamic bar — must time the grab
```

- Traversal climb was worth 15 pts (vs 10 for High, 6 for Mid) — the 5 pt delta drove enormous engineering investment
- Most Traversal solutions used **rotating arms** that could reach different heights without re-extending the whole robot

---

## Intake Geometry

- Cargo is 9.5 in diameter — larger than most game pieces
- Ground intake must fit under the bumper height (~7.5 in from floor to bumper top) while still contacting the ball
- Typical intake: 4–6 in rollers spanning ~12 in width, deployed outward from frame
- Balls fit two at a time in a 10 in conveyor path — standard 2-ball capacity

---

## Autonomous Geometry

- Tarmac divides field into inner and outer zones; robots start on the Tarmac arc
- 2 Cargo pre-loaded (1 on robot, 1 on Tarmac next to robot) for a 2-ball auto
- Shot from Tarmac edge = 8 ft from Hub center; steep angle auto shot
- Alliance 2 Cargo auto from terminal (far field): robot drives ~30 ft total in 15 seconds

---

## Subsystem Decisions Driven by Geometry

| Decision | Geometry reason |
|----------|-----------------|
| High shooter (angled up) | Upper Hub at 104 in requires lofted shot; flat shooter can't arc high enough |
| Backspin application | 26 in Upper Hub opening is small; backspin reduces bounce-outs at the rim |
| Rotating arm climber | Must reach 3 rung heights (60/90/96 in) without re-extending full robot height |
| Low-profile intake deployment | Must deploy under bumper to reach 9.5 in ball on floor |
| Shot distance preset | Consistent velocity at 1–2 distances beat variable-range systems in practice |
| Cargo color sensor | Wrong-color Cargo scores 1 pt (vs 4); top robots ejected wrong-color balls |

---

## Championship Result

See [[Winners#2022 — Rapid React]] for the full winning and finalist alliance rosters.
