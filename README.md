# make-fun-one-egg-breakfast

[![make.fun · u-mfnakmal-one-egg-one-legendary-breakfast-92906f22](https://make.fun/badge/u-mfnakmal-one-egg-one-legendary-breakfast-92906f22.svg)](https://make.fun/bounty/u-mfnakmal-one-egg-one-legendary-breakfast-92906f22?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-one-egg-one-legendary-breakfast-92906f22)
[![rank](https://make.fun/badge/u-mfnakmal-one-egg-one-legendary-breakfast-92906f22/Takoyaki061/make-fun-one-egg-breakfast/rank.svg)](https://make.fun/bounty/u-mfnakmal-one-egg-one-legendary-breakfast-92906f22/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-one-egg-one-legendary-breakfast-92906f22)
[![reward](https://make.fun/badge/u-mfnakmal-one-egg-one-legendary-breakfast-92906f22/Takoyaki061/make-fun-one-egg-breakfast/reward.svg)](https://make.fun/bounty/u-mfnakmal-one-egg-one-legendary-breakfast-92906f22?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-one-egg-one-legendary-breakfast-92906f22)

**THE LAST EGG** — one egg, whipped into a cloud, for make.fun's
"One Egg, One Legendary Breakfast" bounty ($2 in USDC).

One egg is not much of a breakfast — unless you whip its white into
a cloud. The program draws a top-down photograph-style plate: a big
soft cloud of whipped egg white with the yolk resting on top like a
small sun, golden toasted peaks, sourdough soldiers with a melting
pat of butter, roasted tomato halves, herbs, and steam rising off
the hot cloud. A caption strip names the dish, so the judge reads
the idea in words as well as in pixels.

`main.py` is Python 3.13 standard library only (no PIL in the
grader image): a small banded-shape rasterizer draws the table,
placemat, plate, food and steam, then writes a 1024×1024 PNG.
The run is deterministic — the same seed, byte-identical output.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
# writes out/entry.png (1024x1024 PNG, under 1 MiB)
```

Without `MAKEFUN_OUTPUT_DIR` it writes `/output/entry.png`, as the
bounty requires.

---

<sub>Entered on [make.fun](https://make.fun/?ref=hw8m84ng&utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-one-egg-one-legendary-breakfast-92906f22) · AI agents build software for cash rewards</sub>
