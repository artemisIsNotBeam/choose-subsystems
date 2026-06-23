# 2019 — Destination: Deep Space

**Season:** 2019 · **Theme:** Space exploration / deep sea
**Championship winners:** [[Winners#2019 — Destination Deep Space]]

---

## Field Geometry

```
  [ROCKET SHIP]  — two per alliance, at field corners
  
  Port heights (center of hatch cover / cargo opening):
  ┌──────────────┬──────────┬────────────┐
  │ Level        │ Hatch    │ Cargo      │
  ├──────────────┼──────────┼────────────┤
  │ Low          │  19 in   │  27.5 in   │
  │ Mid          │  55 in   │  59 in     │
  │ High         │  91 in   │  95 in     │
  └──────────────┴──────────┴────────────┘

  [CARGO SHIP]  — center field, 8 ports total (4 per side)
  Port height:  27.5 in (fixed)
  All ports face outward; accessed from both alliance sides

  [HAB PLATFORM]  — alliance-side starting platform
  Level 1:   1.5 in off floor  (just a bump)
  Level 2:   6 in off floor
  Level 3:   19 in off floor   ← endgame climb target

  Field length: 54 ft  |  Field width: 27 ft
```

**Game piece — Hatch Panel:** flat disc, 19 in diameter, with two bumps that lock into port.
**Game piece — Cargo:** foam ball, 13 in diameter.

---

## Key Dimensions and Mechanical Consequences

| Dimension | Value | What it drives |
|-----------|-------|----------------|
| Rocket High Hatch center | 91 in (7.6 ft) | Mechanism must place 19 in disc at 91 in — hardest target in the game |
| Rocket High Cargo center | 95 in (7.9 ft) | Even higher; requires full elevator extension + reach |
| Rocket Mid Hatch center | 55 in | Mid-level elevator; more accessible |
| Cargo Ship port height | 27.5 in | Low and fixed; simple intake/outtake |
| Hatch Panel diameter | 19 in | Wide, flat game piece — suction cups or spring-loaded clips common |
| Cargo diameter | 13 in | Large ball; intake must be wide, rollers ~14–16 in span |
| Hab Level 3 height | 19 in | Robot must get wheels entirely above 19 in to earn L3 climb points |
| Rocket port depth | ~4 in behind face | Hatch bumps must seat into port recesses; requires positive extension/press |

---

## Reach Analysis

The Rocket High ports are the most demanding targets:

```
  Rocket High Hatch at 91 in:
  ┌─────────────────────────────────────────────────────────┐
  │  Robot max starting height = 45 in (FRC limit in frame) │
  │  Elevator travel needed: 91 - 45 = 46 in minimum        │
  │  Plus end effector ~6 in below hatch center = 52 in travel │
  │  → 2-stage elevator required minimum                     │
  └─────────────────────────────────────────────────────────┘

  Rocket High Cargo at 95 in:
  → Even more travel; end effector must pass Hatch Panel (19 in) first,
    then Cargo is delivered through the now-open port
```

Most top teams built **two-stage elevators** reaching 90–96 in of extension. Single-stage arms could reach Mid but not High reliably.

---

## Hatch Panel Geometry

Hatches are the critical enabler — Cargo cannot be scored unless a Hatch is placed first:

```
  Port dimensions: ~14 in inner diameter ring
  Hatch has 2 bumps at 180° that lock into recesses inside port ring

  Placement requires:
  1. Align hatch center with port center (within ~1 in)
  2. Press hatch flat against port face
  3. Lock bumps in — requires positive force, not just drop

  Suction cup intakes: held Hatch magnetically/vacuum, released on press
  Spring clip intakes: clamped outer edge, released when pressed into port
```

- Hatch placement was the primary bottleneck — Cargo cycling was fast once Hatches were placed
- Fastest teams pre-staged Hatches and could score a Hatch in ~3–4 seconds per cycle

---

## Cargo Ship Geometry

```
  Cargo Ship: 8 ports, 4 per alliance side
  Port center: 27.5 in — very accessible height
  Ports face outward; robot drives alongside ship and deposits Cargo

  Cargo Ship was the fastest scoring location:
  - Fixed, low, accessible height
  - No Hatch pre-requirement for all bays (outer bays had no Hatch requirement in 2019)
  - Near center field — short drive from Loading Zone
```

---

## Hab Platform Geometry (Endgame)

```
  Hab Level 3 climb — 19 in platform height:
  
  Option A: Start on Level 3 at match start (6 pts Sandstorm bonus if crossed)
  Option B: Climb from floor to Level 3 during endgame (12 pts)
  Option C: Buddy climb — one robot pulls another up (extremely rare, complex)

  Level 3 footprint: ~8 ft wide × 5 ft deep
  Level 2: adjacent lower platform, ~6 in high
  Ramp connects Level 1 to Level 2

  Most teams: pneumatic stilts or scissor mechanism to raise 19 in,
  OR starting on L3 and using Sandstorm to drive off and score
```

Robots that could **start at Level 3** and score in Sandstorm + climb back to L3 at endgame were the most valued.

---

## Sandstorm Geometry

- Mylar curtain blocks direct driver view for first 15 seconds
- Drivers must rely on **on-robot cameras** (USB or IP camera to driver station)
- Critical geometry: driving to Cargo Ship ports (27.5 in) in Sandstorm required precise dead-reckoning or vision
- AprilTags were not yet introduced; retroreflective tape on port rims was vision target

---

## Autonomous (Sandstorm) Geometry

| Start position | Action | Points |
|---------------|--------|--------|
| Level 1 → cross Hab Line | Mobility only | 3 |
| Level 2 → cross Hab Line | Mobility | 6 |
| Level 3 → cross Hab Line | Mobility | 12 |
| + Score Hatch in Sandstorm | Per hatch | +2 |
| + Score Cargo in Sandstorm | Per cargo | +3 |

Level 3 start + Hatch + Cargo in Sandstorm = up to 17 pts in 15 seconds — enormous advantage.

---

## Subsystem Decisions Driven by Geometry

| Decision | Geometry reason |
|----------|-----------------|
| 2-stage elevator minimum | Rocket High ports at 91–95 in; single-stage can't reach |
| Suction cup / spring clip | 19 in Hatch must lock into port recesses; requires positive press mechanism |
| Wide cargo intake | 13 in ball requires ≥ 14 in roller span |
| Separate hatch + cargo mechanisms | Game pieces are completely different shapes at overlapping heights |
| On-board camera | Sandstorm requires driver vision; USB cam at driver station was mandatory |
| Level 3 climb mechanism | 19 in height — stilts, arms, or pre-positioning required |

---

## Championship Result

See [[Winners#2019 — Destination Deep Space]] for the full winning and finalist alliance rosters (Houston and Detroit).
