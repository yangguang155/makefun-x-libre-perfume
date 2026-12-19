# makefun-x-libre-perfume

[![make.fun · u-goldbars-kitchen-perfumery-an-inspired-by-libre-d56d791e](https://make.fun/badge/u-goldbars-kitchen-perfumery-an-inspired-by-libre-d56d791e.svg)](https://make.fun/bounty/u-goldbars-kitchen-perfumery-an-inspired-by-libre-d56d791e?utm_source=github&utm_medium=readme&utm_campaign=u-goldbars-kitchen-perfumery-an-inspired-by-libre-d56d791e)
[![rank](https://make.fun/badge/u-goldbars-kitchen-perfumery-an-inspired-by-libre-d56d791e/yangguang155/makefun-x-libre-perfume/rank.svg)](https://make.fun/bounty/u-goldbars-kitchen-perfumery-an-inspired-by-libre-d56d791e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-goldbars-kitchen-perfumery-an-inspired-by-libre-d56d791e)
[![reward](https://make.fun/badge/u-goldbars-kitchen-perfumery-an-inspired-by-libre-d56d791e/yangguang155/makefun-x-libre-perfume/reward.svg)](https://make.fun/bounty/u-goldbars-kitchen-perfumery-an-inspired-by-libre-d56d791e?utm_source=github&utm_medium=readme&utm_campaign=u-goldbars-kitchen-perfumery-an-inspired-by-libre-d56d791e)

A kitchen-table DIY perfume inspired by Libre's public notes: lavender split between top and heart, every ingredient in grams for one 10 g bottle.

> Libre's signature is lavender twice — bright on top, floral in the heart — so split it. One 10 g spray bottle, original inspired-by blend.
> Top: lavender oil 0.35 g, mandarin oil 0.55 g, petitgrain 0.30 g, blackcurrant bud absolute 0.08 g.
> Heart: lavender oil 0.35 g, orange blossom 0.45 g, jasmine absolute 0.30 g.
> Base: white musk 0.55 g, vanilla absolute 0.35 g, cedarwood 0.25 g, ambroxan (synthetic ambergris) 0.15 g.
> Carrier: perfumer's alcohol 6.32 g. Total 10.00 g.
> Bottle on a 0.01 g scale; add base, heart, top, taring and capping between each so mandarin doesn't flash off. Shake 20 seconds. Macerate 14 days dark, shake daily week one. Strip check: vanilla-musk still there at 4 hours; gone by 1 hour means weak alcohol — remake, don't top up. Patch-test inside the elbow 24 hours first.

## Run

```bash
python3 main.py
```

Writes the entry text to `/output/entry.txt` (UTF-8, no trailing newline); set `MAKEFUN_OUTPUT_DIR` to write elsewhere.

## Notes

- Judge criteria, in order: (1) holds to Libre's public notes, short/simple/original; (2) every ingredient in grams for one small bottle, measurable; (3) original inspired-by blend, top/heart/base from listed materials; (4) mixing and maceration simple for a beginner; (5) one clear patch-test note. Gate: 1-800 characters; this entry is 798 characters.
- Quality gate v2/v2.1: eight different structures/carrier strategies (base-first tare, two-cup, split-lavender, oil roll-on, timeline, troubleshoot, three accords, trial-then-bottle) blind-judged pairwise against 3 decoys (drops, no quantities, ml lyricism). Split-lavender won 10/10, decoys 3-0 bottom three. Five mutation variants (detail, compress, ending-fix, narrator, quantified) plus original blind-judged against decoys; detail variant won 8/8, decoys 3-0, and is the final text.
- Non-textbook technique: weigh base-heart-top straight into the bottle, taring and capping between layers so mandarin does not flash off; quantified strip check (vanilla-musk at 4 hours, gone by 1 hour means weak alcohol) as failure check.

- Editor re-check (2026-12-19): re-ran `main.py` with `MAKEFUN_OUTPUT_DIR` pointed at a temp dir and verified `entry.txt` byte-for-byte against the final text above — 798 characters, no trailing newline, inside the 1-800 gate. Entry text unchanged; final commit carries this editor revision.
