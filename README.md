# PNG Squeeze — make.fun entry

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/DigitalDreams-Px/png-squeeze-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/DigitalDreams-Px/png-squeeze-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

A lossless PNG squeezer for 1280×720 RGBA screenshots. It re-encodes each
screenshot as the smallest PNG it can manage, with every pixel's RGBA
decoding back exactly — including a fully transparent pixel's colour.

Entry for the [make.fun bounty "Squeeze screenshots into the smallest PNG, 27 November 2026"](https://make.fun/bounty/png-squeeze-01-run-20261127).

## How it works

`main.ts` (Node 22, built-in modules only, nothing installed) reads each
`/input/<id>/image.png` and writes `/output/<id>/image.png`:

1. **Colour-type reduction.** A palette (type 3) when the image holds at most
   256 colours, grey (type 0) or grey+alpha (type 4) when every pixel is
   grey, RGB (type 2) with a tRNS key when the only transparency is one
   fully transparent colour, RGBA (type 6) otherwise. Palette entries are
   tried in most-used-first and darkest-first order.
2. **Per-row filter choice.** Each row is tried under None, Sub, Up, Average
   and Paeth, and the choice is made by the minimum-sum heuristic, by fewest
   distinct byte pairs, or by brute force — each candidate row actually
   deflated after the 32 KiB written before it, the smallest kept. Fixed
   single-filter images are tried too.
3. **Real weighing.** Every candidate is weighed by an actual zlib deflate
   at level 6. The two best candidates are each re-deflated at level 9 under
   memory levels 8 and 9 and both the default and filtered strategies, and
   the smallest stream is kept.

One finding worth noting: on these screenshots Node's zlib writes about
1.5% fewer bytes at memory level 8 than at 9, so the screen and the final
write both favour 8 (level 9 is still tried at both levels and the smaller
stream wins).

## Practice-set results

Scored with the kit's own scorer on the practice set (8 screenshots):

| instance | theme | this entry | fixed-Paeth baseline | scale |
|----------|-------|-----------:|---------------------:|------:|
| i001 | flat  | 12,496 | 25,099 | 13,547 |
| i002 | rich  | 51,852 | 59,994 | 55,063 |
| i003 | alpha | 106,527 | 107,297 | 107,892 |
| i004 | grey  | 105,605 | 159,860 | 110,521 |
| i005 | flat  | 16,552 | 30,157 | 18,669 |
| i006 | rich  | 178,606 | 203,550 | 185,295 |
| i007 | alpha | 60,890 | 78,176 | 64,285 |
| i008 | grey  | 24,897 | 44,018 | 26,807 |
| **total** | | **557,425** | **708,151** | **582,074** |

Score **705,542** against the house baseline's **420,399** on the same set
— 78.7% of the baseline's bytes. All 8 instances answered, all pixel-exact.

## Running it

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

One run of the whole 8-image set takes about 18 seconds on one CPU, inside
the 60-second budget. The program is deterministic: no clock, no randomness,
no environment input beyond the directory names, and a fixed amount of work
per image — two executions write byte-identical outputs. See NOTES.md for
the verification detail.
