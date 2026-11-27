# png-squeeze

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/2084001581/png-squeeze/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/2084001581/png-squeeze/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

A lossless PNG optimiser for 1280×720 RGBA screenshots. It decodes each image with its own decoder, tries every lossless form (palette, grey, grey+alpha, RGB, RGBA, tRNS-key), scores per-row filter strategies and re-encodes the winner with block-split zlib — every pixel decodes exactly, including a fully transparent pixel's colour. Practice set: 711,158 / 1,000,000, 8/8 pixel-exact, +290,759 over the house baseline.

## How it works

`main.ts` (Node 22, built-ins only, written from the PNG specification) analyses each image — opaque? grey? at most 256 distinct colours? a usable transparent key? — then builds every lossless form that can hold it, tries fixed filters, fewest-distinct-byte-pairs and brute-force filterings per row, scores each by zlib level 9, and keeps the smallest stream (plain zlib or block-split zlib with tables restarting every 45/90/180 rows). Output is exactly IHDR, PLTE?, tRNS?, one IDAT, IEND, bit depth 8, no interlace, correct CRCs.

## Run it

```sh
MAKEFUN_INPUT_DIR=in MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
