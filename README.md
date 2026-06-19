# MagnumBench

A meme benchmark that asks LLMs to play Opus Magnum. They suck.

## Why

LLM benchmarks test code, math, reasoning. Nobody tests whether a model can design a machine that physically works in space — place components on a hex grid, program them, and have atoms actually arrive where they're supposed to.

Opus Magnum (Zachtronics, 2017) is a puzzle game where you build alchemical machines: mechanical arms grab atoms, rotate them around the grid, drop them on transformation glyphs, bond them into molecules, and deliver them to an output. Solutions are scored on speed (cycles), cost (gold), and compactness (area). The community has optimized solutions for 8+ years.

This little sidequest recreated it as a single HTML file and asked three Claude models to solve the easiest puzzle. The results are funny.

![The human board — pointy-top hex grid, water inputs, arms shuttling atoms through glyphs to the output](board.png)

## How It Works

**The game**: hex grid, atoms, mechanical arms, alchemical glyphs. You place arms and glyphs on the grid, then program each arm with a looping instruction tape (grab, rotate CW, rotate CCW, drop, extend, retract, wait). All arms execute simultaneously. Atoms on glyphs transform (Water becomes Salt, metals transmute, things bond together). Deliver the right molecule to the output hex 6 times to win.

**The hard part**: when an arm rotates, held atoms orbit the arm's base. In hex coordinates, a clockwise rotation transforms relative position (dq, dr) to (-dr, dq+dr). Doing this once is easy. Doing it 3-6 times in sequence while tracking multiple bonded atoms and avoiding collisions with other atoms, respawning inputs, and other arms? Less so. 

**Three surfaces**:
- **ASCII visual** (agent benchmark): labeled hex grid as text. Agent reads the board, submits PLACE/SET_TAPE commands, gets back result + updated board. Tests spatial reasoning from a 2D text layout.
- **Programmatic** (agent benchmark): JSON puzzle spec in, JSON solution out. Tests pure algorithmic optimization.
- **Browser** (human game): pixel-art hex grid with click-to-place UI. "Are you smarter than Fable?"

**Scoring**: each solution scored on three axes against community world records. `score = community_PB / your_result`. A composite of 1.0 is impossible — each axis PB comes from a different solution on the Pareto frontier. Realistic ceiling is probably 0.2-0.4, but nobody optimizes for composite so it's hard to say. Current models score ~0.08.

## Trial 1 Results: Stabilized Water

The simplest puzzle. Two Water inputs, need to produce Salt-Water (bonded). Requires calcification (Water to Salt) and bonding. Community PBs: 3 cycles / 20g cost / 2 area.

### Iterative protocol (10 attempts with feedback)

| Model | Version | Solved? | First solve | Cycles | Cost | Area | Composite |
|-------|---------|---------|-------------|--------|------|------|-----------|
| **Sonnet** | `claude-sonnet-4-6-20250514` | **Yes** | attempt 1 | **104** | 140g | 14 | **0.084** |
| **Opus** | `claude-opus-4-6-20250610` | **Yes** | attempt 5 | **116** | 160g | 16 | **0.074** |
| Haiku | `claude-haiku-4-5-20251001` | No | — | 82 survived | — | 10 | — |
| Fable 5 | `claude-fable-5-20250605` | DNF | — | — | — | — | on Trump Admin mandated timeout |

*Cycles/cost/area are the best of 10 attempts (lower = better). Sonnet first solved on attempt 1 (131 cycles) then optimized down to 104; Opus first solved on attempt 5 then trimmed 118 → 116. Haiku never produced a valid solution — 82 = cycles survived before collision.*

### What happened

**Sonnet** solved it on its first iterative attempt with a sprawling 10-component dual-pipeline (131 cycles), then *successfully slimmed it down* to this 6-component, 104-cycle machine: a piston fetches Water and drops it on calcification (→ Salt), a second piston feeds Water from the far input, two relay arms swing the pair onto the bonding glyph and the bonded molecule to the output. This is the ASCII board the agent submitted and the engine ran back (`Calc`/`Bond` = glyphs, `P#<`/`A#<` = pistons/arms with facing arrow, `IN:Wa` = water input, `OUT` = output):

```
        q=-4  q=-3  q=-2  q=-1   q=0   q=1   q=2   q=3   q=4   q=5
 r=-2 .     .     .     .     .     .     .     .     .     .
 r=-1    .     .     .     .     .     .     .     .     .     .
  r=0 .     .     IN:Wa P0<   Calc  (Bo)  Bond  .     OUT   .
  r=1    .     P1\   .     .     [2]   A2<   A3/   .     .     .
  r=2 .     IN:Wa .     .     .     .     .     .     .     .
  r=3    .     .     .     .     .     .     .     .     .     .

RESULT: COMPLETE!  Cycles: 104  Cost: 140g  Area: 14  Composite: 0.084
```

Further optimization attempts past this point started colliding at the output, so 104 stayed its best.

**Opus** needed 4 failed attempts before producing a working solution. Designed the most architecturally creative machines every time — 6-arm relay chains, dual pipelines with pistons, clever tricks like putting calcification at the input so atoms auto-convert on spawn. But kept miscounting rotation steps by one, causing collisions. On attempt 5 it finally got the math right and immediately started optimizing (118 → 116 cycles in successive attempts):

```
        q=-4  q=-3  q=-2  q=-1   q=0   q=1   q=2   q=3   q=4   q=5
 r=-2 .     .     .     .     .     .     .     .     .     .
 r=-1    .     .     .     .     .     .     .     .     .     .
  r=0 .     .     IN:Wa A0<   Calc  A1<   [2]   A2<   OUT   .
  r=1    .     .     .     .     A4/   [5]   A5<   .     .     .
  r=2 .     IN:Wa .     [3]   P3<   .     .     .     .     .
  r=3    .     .     .     .     .     .     .     .     .     .

RESULT: COMPLETE!  Cycles: 116  Cost: 160g  Area: 16  Composite: 0.074
```

**Haiku** started by producing tapes with no rotation instructions at all (just FFFFF — grab grab grab). After explicit feedback explaining that rotation is how you MOVE atoms, it improved dramatically: timeout with 2 hexes touched → collision at 82 cycles with 10 hexes touched. It learned the FDDDR (grab, rotate 3, drop) pattern but kept writing AAAA (4 counter-rotations) instead of AAA (3), so the arm drifted one facing direction each loop. A one-character error it couldn't self-correct.

### The gradient

The benchmark creates a clean capability ordering that other benchmarks don't surface:

1. **Goal comprehension** — all three models understood what to build
2. **Architecture design** — Opus > Sonnet >> Haiku
3. **Rotation math** — Sonnet > Opus >> Haiku
4. **Self-correction from feedback** — Opus and Sonnet could fix errors, Haiku needed explicit instruction

The specific failure mode (compound hex rotation tracking) is a crisp, measurable capability gap. Not "general reasoning" — specifically "can you apply (dq,dr) → (-dr, dq+dr) correctly four times in a row while managing state?"

## What's in the box

Single HTML file (`index.html`, ~180KB):
- Full Opus Magnum engine: 13 glyph types, 6 arm types, 14 instructions
- 36 campaign puzzles parsed from actual game binary files
- Community world record baselines from the Pareto-optimal leaderboard (6,784 solutions)
- Anti-memorization constraint system (ban specific components, cap arm count, etc.)
- ASCII hex grid renderer for agent interaction
- Pixel-art browser game for human play
- Programmatic API (`window.magnumbench.*`)

## Running it

```bash
# Serve locally
python3 -m http.server 8765
# Open http://localhost:8765
```

Human play: select puzzle, click tools to place, program tapes, hit RUN.

Agent play (programmatic):
```javascript
magnumbench.loadPuzzle(0);
magnumbench.place('arm', 0, 0, 3);
magnumbench.place('calcification', 1, 0);
magnumbench.setTape(0, 'FDDDR--AAA');
magnumbench.instant();
```

Agent play (ASCII):
```javascript
const prompt = magnumbench.prompt(0); // get puzzle as ASCII board + rules
const result = magnumbench.submitCommands(agentCommands, 0); // submit + get result
```

## Credits

Game design: Zachtronics (Opus Magnum). Puzzle data: [OpusOptima](https://github.com/Edwardssss/OpusOptima), [om-leaderboard](https://github.com/F43nd1r/om-leaderboard). Inspired by KickBench.
