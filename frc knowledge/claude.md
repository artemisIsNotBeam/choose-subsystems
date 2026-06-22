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

## FRC Subsystem Reference

### Drive Train
always gonna be swerve

### Game Piece Handling
- Ground intake vs. human player station — ground intake is higher-risk but more autonomous-friendly
- Flywheel / catapult / puncher for launching
- Elevator, arm, or telescoping for placement tasks
- Wrist + end effector for precise manipulation

### Endgame
- Climb type: fixed bar, traversal, chain hooks, cage climbs
- Buddy climb (carrying alliance partners) — high RP/point value when available
- Parking fallbacks for lower-capability robots

## How to Help with Subsystem Decisions

When analyzing a new game:
- **Identify the highest-value scoring action** — that's where cycle time matters most
- **Auto period is highest ROI** — autonomous scoring is worth disproportionately more in alliance standings
- **Reliability beats capability** — a mechanism that works 90% of the time outperforms one that works 50% with higher ceiling
- **Reference Winners.md** for teams that have won with similar game structures (shooting games, placement games, traversal endgames)
- **Flag weight and CG implications** when combining multiple subsystems
- **Consider alliance roles** — robots that can play multiple roles get picked; specialists that excel at one thing also get picked; robots that do everything mediocrely don't

Think of a better systems for helping subsystem decisions.

## Reading Winners.md for Strategy

Use the championship data to identify:
- **Dynasty teams** (appear across multiple years) — their design philosophy is worth studying
- **Archetype patterns** — what robot types dominate shooter games vs. placement games vs. defense-heavy metas
- **Alliance composition** — what roles get selected (scorer + scorer + defender, or all-scorer, etc.)
- **Breakout teams** — new teams that appear in finals often signal an emerging design innovation
