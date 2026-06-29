# FRC Robot Design Knowledge Base

This is an Obsidian vault for FRC (FIRST Robotics Competition) robot design strategy. The primary goal is rapid, informed subsystem selection when a new game is announced each January.

## Project Goal

When a new FRC game drops, help the team quickly:
1. Analyze the game for scoring priorities and meta
2. Identify which subsystems are worth building vs. skipping
3. Reference what winning robots have looked like in similar past games
4. Make informed early-season design decisions before CAD begins

## Files in This Vault

- **Winners.md** — Championship-winning and finalist alliance rosters by year, with dynasty and strategy notes
- **Game Archetypes.md** — Classification framework and decision flow; links to the two archetype detail files
- **Shooter Games.md** — Shooter archetype in depth: goal geometry, flywheel design, cycle time targets, common mistakes
- **Pick and Place Games.md** — Placement archetype in depth: elevator sizing math, precision constraints, tier 1 vs. tier 2 scoring analysis
- **games/** — Per-game geometry files (field dimensions, heights, clearances, reach analysis)
- **Subsystems.md** — Index of mechanism deep-dives (elevator, shooter, intake, end effector, climber, swerve)
- **Robots.md** — Index of notable team/robot highlights (1323, 254, 4414, 2910, 1690, 6328, 148)

## How to Help with Subsystem Decisions

**Start with Game Archetypes.md.** It contains a classification framework: identify whether the new game is a shooter game, a pick-and-place game, or a hybrid — then the meta subsystems for that archetype follow directly.

Quick rules that apply to every game:
- **Swerve drive** — always. No exceptions at competitive level post-2022.
- **Reach the highest node** — in placement games, the top target has been decisive every year. If you can't reach it, you're competing for scraps.
- **Clear the goal lip** — in shooter games, the geometry of the goal (height of front edge) determines your minimum launch angle. Design around that first.
- **Build the endgame climber** — every game since 2018 has had 20–30+ pts in endgame. It's almost always worth it.
- **Reliability > ceiling** — a mechanism that works 90% of the time outperforms one that works 50% with a higher theoretical maximum.
- **Auto period ROI is highest** — autonomous points are disproportionately valuable in seeding and ranking point accumulation.

## Reading Winners.md for Strategy

Use the championship data to identify:
- **Dynasty teams** (appear across multiple years) — their design philosophy is worth studying
- **Archetype patterns** — what robot types dominate shooter games vs. placement games vs. defense-heavy metas
- **Alliance composition** — what roles get selected (scorer + scorer + defender, or all-scorer, etc.)
- **Breakout teams** — new teams that appear in finals often signal an emerging design innovation
