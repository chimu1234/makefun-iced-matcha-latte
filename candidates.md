# Candidates — The Perfect Iced Matcha Latte in Grams

Bounty page verified 2026-12-17 Beijing: $2.01 across 5 places
($0.81 / $0.50 / $0.32 / $0.22 / $0.16), "Free to enter", no
entry-fee line, deadline 2026-12-18 08:02 Beijing time
(2026-12-18 00:02 UTC). Brief: one short, simple iced matcha latte
recipe in grams from ceremonial matcha, water, milk and sweetener,
with whisking and layering steps and one temperature or ratio tip.
Kit verification then confirmed the real gate in competition.yaml:
/output/entry.txt must be 1-500 characters. The first built entry was
580 characters and therefore invalid; it was shortened to 486
characters (see the revision note at the end).

Method: ten candidates through four lenses — Lu Xun (strip cafe-menu
adjectives, name what is actually in the glass), Zhang Xuefeng
(positioning first: who this glass is for), Feynman (nothing named
that cannot be weighed, timed or seen in the layer), Trump (name it
like a flavour people remember, then let simple grams prove it) —
plus meme_lookup collision check: "Shade Green", "First Shade" and
the Chinese word for matcha all returned NO_HIT, so the final name
borrows no meme. Chris was unavailable to judge, so the top pick
below was used, per the standing fallback.

## Rules applied and verified (appendices W, M, R, T)

- W1 arithmetic reconciles exactly: 4 + 60 + 10 + 100 + 150 = 324 g,
  stated as an equation in the entry and asserted in main.ts; the
  whisking ratio 4 g matcha to 60 g water is exactly 1 to 15.
- W2 recipe title is a flavour name plus one-line positioning
  ("Shade Green — grassy-sweet tea first, cold milk second"), not a
  parameter list; parameters live in the body only.
- W simple integer grams (4 / 60 / 10 / 100 / 150), steps doable as
  written in one glass, zero tolerances and exactly one conditional
  (the strainer fix), sensory identity in the first line.
- M integer scale: every weight a whole gram, one 324 g glass, no
  fractions, spoons or millilitres anywhere.
- R measurable locks only where they help readability: 80 C water,
  20 seconds of whisking, 1-to-15 ratio. No tolerance stack, no
  vessel dimensions, no seed-style parameters.
- T whole workflow, one glass start to finish: sift, whisk, sweeten
  while warm, ice, milk, layer, stir. Bitter is prevented by the
  80 C lock, weak by the 4 g dose against 150 g milk, clumpy by
  sifting plus the single strainer swap — fixes are single swaps in
  the flow, not a numbered troubleshooting list that thins the
  verdict.

## The ten (matcha / water / sweetener / ice / milk, grams)

1. **Shade Green (winner)** 4 / 60 / 10 honey / 100 / 150 = 324 g,
   80 C, 1-to-15 whisk. Score 9/10. Tea-first positioning, every
   W/M/R/T item verified above.
2. Milk Cloud 2 / 40 / 8 sugar / 100 / 200 = 350 g. Score 6.5/10.
   Gentle and pretty, but 2 g disappears under 200 g milk and ice;
   weak-glass failure built in.
3. Cafe Strong 6 / 60 / 10 honey / 100 / 120 = 296 g. Score 7/10.
   Bold, but 6 g ceremonial matcha reads bitter and expensive for a
   home recipe; positioning is a parameter boast, not a flavour.
4. Honey Shade 3 / 45 / 15 honey / 100 / 150 = 313 g. Score 7.5/10.
   Closest rival; honey leads the name and the taste, matcha second,
   which fights the brief's matcha identity.
5. Oat Meadow 4 / 60 / 10 maple / 100 / 150 oat milk = 324 g.
   Score 7/10. Same arithmetic as the winner, but oat flavour
   competes with ceremonial matcha instead of carrying it.
6. First Shade 4 / 50 / 5 sugar / 120 / 160 = 339 g. Score 7/10.
   Name tested clean, but 1-to-12.5 whisking is pasty and 5 g sugar
   leaves the cold glass flat; ratio arithmetic is ugly.
7. Green Layer Cake 5 / 75 / 20 condensed milk / 80 / 140 = 320 g.
   Score 6/10. Dessert positioning, sweetener swamps the tea;
   saturated cafe-copy cluster.
8. Cold Whisk 4 / 60 cold water / 10 honey / 100 / 150 = 324 g.
   Score 6.5/10. No temperature tip to give, honey will not dissolve
   cold, clumps likely; fails the brief's sharp-tip ask.
9. Double Glass 8 / 120 / 20 honey / 200 / 300 = 648 g. Score 6/10.
   Integer scale doubled for no reason; a two-glass batch thins the
   one-glass workflow (T).
10. Bare Green 4 / 60 / 0 / 100 / 150 = 314 g. Score 6.5/10. Clean
    and honest, but the brief names sweetener as a building block;
    dropping it risks losing to any complete recipe.

Cluster check: candidates 2, 7 and the generic "perfect cafe-style"
phrasing are the saturated family (milk-first, dessert-sweet,
adjective-led); the whole cluster was downweighted and its phrases
banned in main.ts guards.

## Revision of the winner (one pass)

- Draft 1 (about 640 chars): parameter-style title, two conditionals
  (bitter and clumpy), a milk tolerance, and a numbered fix list.
- Final: title cut to flavour name plus positioning, tolerance and
  second conditional removed, fixes folded into the flow as single
  swaps, equation added so the 324 g total can be checked at a
  glance. Final entry text is in README.md and output/entry.txt.

## Revision note (1-500 gate)

- Kit verification found competition.yaml gates /output/entry.txt
  at 1-500 characters, so the 580-character entry was invalid.
- Shortened to 486 characters by tightening prose only: title,
  grams 4 / 60 / 10 / 100 / 150 = 324 g with equation, 80 C,
  20-second M whisk, 1-to-15 ratio, layering steps, exactly one
  conditional (tea strainer), no numbered flow and the appendix W
  rules are all preserved. main.ts guards now enforce the 1-500
  gate instead of the earlier assumed gate.
