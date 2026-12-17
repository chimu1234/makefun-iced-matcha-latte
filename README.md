# Shade Green — grassy-sweet tea first, cold milk second

[![Bounty](https://make.fun/badge/u-anhtan7d123-the-perfect-iced-matcha-latte-in-grams-115b8fd0.svg)](https://make.fun/bounty/u-anhtan7d123-the-perfect-iced-matcha-latte-in-grams-115b8fd0)
[![Rank](https://make.fun/badge/u-anhtan7d123-the-perfect-iced-matcha-latte-in-grams-115b8fd0/chimu1234/makefun-iced-matcha-latte/rank.svg)](https://make.fun/bounty/u-anhtan7d123-the-perfect-iced-matcha-latte-in-grams-115b8fd0)
[![Reward](https://make.fun/badge/u-anhtan7d123-the-perfect-iced-matcha-latte-in-grams-115b8fd0/chimu1234/makefun-iced-matcha-latte/reward.svg)](https://make.fun/bounty/u-anhtan7d123-the-perfect-iced-matcha-latte-in-grams-115b8fd0)

Bounty: https://make.fun/bounty/u-anhtan7d123-the-perfect-iced-matcha-latte-in-grams-115b8fd0

> Shade Green — grassy-sweet tea first, cold milk second
> Sift 4 g ceremonial matcha; add 60 g water at 80 C, never boiling, whisk in a fast M for 20 seconds until foamy, stir in 10 g honey while warm.
> Fill a tall glass with 100 g ice and 150 g cold whole milk, then pour the matcha slowly over ice so green sits on white. Stir once.
> Total 324 g (4 + 60 + 10 + 100 + 150). Tip: 1 part matcha to 15 parts water; hotter turns bitter, thinner turns weak. If clumps remain, use a tea strainer.

## The idea

A flavour name and one positioning line carry the title — tea first,
milk second — while the body stays a plain home recipe in whole
grams. Four grams of ceremonial matcha is enough to hold its own
against 150 g of cold milk and 100 g of ice, whisked at exactly
1 part matcha to 15 parts water at 80 C so it foams instead of
turning bitter. Honey goes in while the matcha is warm, the only
moment it dissolves cleanly. The layer is the proof: green poured
slowly over ice sits on white until the single stir. Every gram is
stated as an equation, 4 + 60 + 10 + 100 + 150 = 324 g, so the
whole glass can be checked at a glance. One conditional only — a
tea strainer if clumps survive — because sifting, the temperature
lock and the dose already prevent the other failures.

## Facts

| Item | Value |
|---|---|
| Bounty | [The Perfect Iced Matcha Latte in Grams](https://make.fun/bounty/u-anhtan7d123-the-perfect-iced-matcha-latte-in-grams-115b8fd0) |
| Entry | 486 characters (1-500 gate), four lines, one 324 g glass |
| Entry fee | None — free to enter |
| Prizes | $2.01 across 5 places ($0.81 / $0.50 / $0.32 / $0.22 / $0.16) |
| Deadline | 2026-12-18 08:02 Beijing time |

## How it runs

`main.ts` is a dependency-free Node program. It builds the recipe
from its whole-gram weights, checks it against its guards (grams
summing to exactly 324 g, the 1-to-15 whisking ratio, a title with
no parameters in it, every brief item present, steps in followable
order, zero tolerances and exactly one conditional fix, the bitter
and weak failures prevented by the 80 C lock and the 4 g dose, and
none of the saturated cafe-copy phrases), then writes it to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (or `/output/entry.txt`) and reads
it back to confirm the bytes match. A read-only output directory
exits cleanly with code 0. The output is deterministic: every run
writes the same 486 characters.

## Files

- `main.ts` — the entry program and its guards
- `candidates.md` — ten candidate recipes, scored and revised
- `LICENSE` — MIT
