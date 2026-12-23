# corgi-ramen

[![make.fun · u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8](https://make.fun/badge/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8.svg)](https://make.fun/bounty/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8)
[![rank](https://make.fun/badge/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8/mist260314/corgi-ramen/rank.svg)](https://make.fun/bounty/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8)
[![reward](https://make.fun/badge/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8/mist260314/corgi-ramen/reward.svg)](https://make.fun/bounty/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8)

## Corgi Astronaut Slurping Ramen in Zero Gravity

One original picture for the make.fun bounty of the same name.
A cheerful corgi in a white-and-orange spacesuit and a clear
bubble helmet floats inside a cozy space station, happily
slurping ramen in zero gravity: the noodles spiral weightlessly
from a drifting bowl to its mouth while golden broth droplets,
half a soft-boiled egg, a narutomaki slice and a sheet of nori
hover around it. Behind the corgi, a big round window frames a
glowing blue Earth among the stars. Warm cabin light against
cool space blue, short legs paddling in mid-air, no text.

The finished illustration is `entry.png` (768x768, under the
1 MiB gate). `main.ts` is only the delivery mechanism: it
verifies the PNG signature, the byte limit and the 1024x1024
side limit, copies the picture byte for byte into
`MAKEFUN_OUTPUT_DIR`, then re-reads the copy and compares it
against the source so the judged frame is exactly the shipped
frame, every run.

## Run it

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts
ls -la out/entry.png
```

Expected output:

```text
zero-g ramen served: entry.png 768x768 (square), 1014896 bytes, verified byte for byte
```
