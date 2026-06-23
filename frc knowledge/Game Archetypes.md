# Game Archetypes

Every FRC game fits one of two archetypes — or a hybrid. Identifying the archetype in week one is the fastest path to the right subsystem list.

→ **[[Shooter Games]]** — collect and launch game pieces into a goal at height
→ **[[Pick and Place Games]]** — collect and precisely deposit game pieces on scored positions

---

## Quick Classification

```
Is the primary scoring piece launched / thrown into a goal?

YES → Shooter Game
      Gating question: can you clear the goal lip from your shooting distance?
      Meta: ground intake · flywheel · vision auto-aim · indexer · swerve · climber

NO (placed / seated / deposited onto a target) → Pick-and-Place Game
      Gating question: can you reach the highest node?
      Meta: tall elevator · wrist · piece-matched end effector · vision align · swerve · climber

BOTH → Hybrid — identify which archetype yields more pts/cycle (that one wins the meta)
```

---

## Hybrid Games

Some games have both elements. The meta emerges after the first week of regionals.

| Year | Shooter element | Placement element | Meta winner |
|------|----------------|-------------------|-------------|
| 2026 [[games/2026 Rebuilt\|Rebuilt]] | Fuel into Hub (72 in) | — | Shooter |
| 2025 [[games/2025 Reefscape\|Reefscape]] | Algae into Processor/Barge | Coral on Reef L1–L4 | Placement (L4 coral) |
| 2024 [[games/2024 Crescendo\|Crescendo]] | Notes into Speaker (78 in) | Trap in Speaker, Stage climb | Shooter (fast cyclers) |
| 2023 [[games/2023 Charged Up\|Charged Up]] | — | Cones/Cubes on grid | Placement |
| 2022 [[games/2022 Rapid React\|Rapid React]] | Cargo into Upper Hub (104 in) | — | Shooter |
| 2020 [[games/2020 Infinite Recharge\|Infinite Recharge]] | Power Cells into Power Port (98 in) | — | Shooter |
| 2019 [[games/2019 Destination Deep Space\|Deep Space]] | — | Hatches + Cargo on Rocket/Ship | Placement |
| 2018 [[games/2018 FIRST Power Up\|Power Up]] | — | Cubes on Switch/Scale | Placement |

---

## Decision Framework

Run through this when a new game drops:

```
1. CLASSIFY
   └─ Shooter, placement, or hybrid? (see above)

2. FIND THE HIGHEST-VALUE ACTION
   Shooter:   hitting the hard target (small opening, far distance)
   Placement: placing on the top node
   → Primary mechanism must do this reliably

3. FIND THE HEIGHT CONSTRAINT
   Shooter:   height of goal lip → sets minimum launch angle and distance
   Placement: height of top node − robot mechanism start height = elevator travel needed

4. CHECK CLEARANCE CONSTRAINTS
   Drive-under obstacle? (Trench 2020/2026, Stage 2024) → height limit vs. longer path tradeoff
   Bumps/ramps? (Bump 2026, Hab 2019, Charge Station 2023) → minimum ground clearance

5. SCORE THE ENDGAME
   Max endgame value > 15% of match score → build the climber
   Elevator height ≈ climb bar height → hook on carriage, free mechanism

6. CHECK ALLIANCE ROLES
   3 identical scorers vs. 2 scorers + 1 specialist → design for the role your team executes best
```

---

## Historical Subsystem ROI

| Investment | ROI | Notes |
|------------|-----|-------|
| Swerve drive | **Always high** | Required at competitive level post-2022 |
| Reaching highest scoring node | **Always high** | Decisive in every pick-and-place game |
| Vision auto-aim / alignment | **Always high** | Accuracy in shooter games; alignment in placement games |
| Endgame climber | **Always high** | Every game 2018–2026 has had 20–30+ pts in endgame |
| Ground intake | **High in shooter** | Critical for cycle speed; less relevant in pure placement |
| Buddy climb | **Situational** | When available (2019, 2025), top alliances expected it |
| Defense robot | **Situational** | Effective in ball games; less so in placement games |
| Secondary complexity task | **Usually low** | Control Panel 2020, Vault 2018 — rarely worth dedicated mechanism |

---

## See Also

- [[Shooter Games]] — full detail: geometry fundamentals, meta subsystems, cycle time targets, common mistakes
- [[Pick and Place Games]] — full detail: reach analysis, elevator sizing, precision constraints, tier 1 vs. tier 2 math
- [[Winners]] — historical championship data by game type
