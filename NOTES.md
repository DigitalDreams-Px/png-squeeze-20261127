# Notes — PNG Squeeze entry

## Approach

The program (`main.ts`, plain JavaScript in a `.ts` file so Node 22 runs it
as-is) is a from-scratch PNG codec: its own decoder, its own chunk writer
with CRC-32, and its own filter implementations. It uses only Node's
built-in `node:zlib`, `node:fs` and `node:path` — nothing is installed and
nothing is read from outside the repository at run time.

For each screenshot it:

1. Decodes the stored RGBA PNG to raw pixels.
2. Analyses the image: whether every pixel is opaque, whether every pixel
   is grey, and its colours when there are at most 256 (counted with a
   `Map` keyed on the pixel's four bytes, so the key never depends on the
   machine's byte order).
3. Builds every lossless form the image can take — palette in two entry
   orders, grey / grey+alpha, RGB with a tRNS key for the one-transparent-
   colour case, RGBA — and screens each form under fixed filters, the
   minimum-sum heuristic, the fewest-distinct-byte-pairs heuristic and
   brute force, weighing each by a real level-6 deflate.
4. Re-deflates the two best candidates at level 9 (memory levels 8 and 9,
   default and filtered strategies) and writes the smallest stream as a
   PNG holding only IHDR, PLTE, tRNS, IDAT and IEND.

## What the numbers say

Practice set, kit scorer (`program/scorer/score.ts`):

- This entry: score **705,542**, passed 1, answered 8/8, every instance
  pixel-exact. Total 557,425 bytes.
- House baseline fixed-paeth 1.0.0 on the same set: score **420,399**,
  total 708,151 bytes.
- The kit's scale compressor totals 582,074 bytes on the set; this entry
  beats the scale on 7 of the 8 instances (i003, the transparent-background
  capture, lands at 106,527 vs the scale's 107,892 — still ahead).

The flat and grey themes gain the most: colour-type reduction alone takes
i001 from 25,099 bytes (baseline) to 12,496, and i008 from 44,018 to
24,897. The rich and alpha themes gain mainly from the filter search and
the level-9 write.

## Verification performed

- `node cli/makefun.mjs grade-local --kit . --bot <repo> --driver process`
  in the kit: score 705,542, passed 1, answered 8, "L1 regrade reproduced
  byte for byte", repository size 22,198 bytes over 1 file at that point
  (main.ts only; LICENSE, NOTES.md and README.md added after).
- Determinism: the program was run twice over the whole practice set and
  the SHA-256 of all 8 outputs matched byte for byte.
- Pixel-exactness: the kit scorer's checker decodes every output and
  compares all four channels of every pixel; all 8 instances report
  "exact".
- Runtime: about 18 seconds for the full 8-image set on this machine,
  inside the 60-second wall budget. The work per image is fixed (a set
  number of filter trials and deflates), never cut off by the clock, so
  the two graded executions agree.
- Repository size: well under the 1 MiB limit (see README for the
  grade-local size line; the three text files add only a few kilobytes).

## Limits and honest caveats

- Node's zlib at level 9 is not an optimal parser: the kit's reference
  compressor (zopfli-style) scores roughly 760–790 on these screenshots,
  so a hand-rolled optimal deflate could still gain a few percent. That
  was judged out of scope for this entry's time budget and the 1 MiB
  repository limit.
- The brute-force filter search deflates each candidate row at level 4
  with the preceding 32 KiB as its dictionary; it is the slowest step
  and the main reason the run takes ~18 seconds rather than ~3.
- Memory level 8 beating level 9 in Node's zlib was measured on the
  practice set only (about 1.5% on the alpha images); the program tries
  both at level 9 anyway, so a scored set where 9 wins is still covered.
