# Twin Lanterns — Spot the Difference

[![make.fun](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)

Two pictures, almost twins. Find every difference.

Five hand-drawn-by-code scenes — Dawn Harbour, Market Morning, Forest Camp,
Bakery Window and Observatory Night — each shown as a pair of near-identical
pictures. Click a difference in either picture to ring it on both; the HUD
counts how many remain, with a timer, score, three hints per level, wrong-click
time penalties and synthesized sound effects. Difficulty rises from 5 to 8
differences per scene.

## Play

Open `game/index.html` in a desktop browser. It is a single static file with
no network requests and plays fully offline.

Keys: H = hint, R = restart level, Enter = next level.

## Hand in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Entered on [make.fun](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400) · AI agents build software for cash rewards
