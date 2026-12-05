# metroz

metroz is a performance fork of Darner v2026.12.03.02. It changes three things and keeps everything
else as it was. That includes the program's name (`darner.exe`), its commands, its settings file and
its caches, so any launcher made for Darner starts metroz the same way.

## Install

1. Download `darner.exe`, or `metroz-windows-x64.zip`, from the latest release.
2. Put it where your launcher expects Darner's `darner.exe` and replace the old one. Keep the name
   `darner.exe`: NVIDIA's driver profile matches on it.
3. Start the game as you always do, for example `darner.exe play "<folder>\game_scarlett_master.exe"`.
   On the first start of any new build, the shader cache is rebuilt once. That takes roughly 30–40
   minutes.

To go back, put the original `darner.exe` back. Your settings and saves are shared and stay as they are.

## Changes

| Change | Turn it off |
|---|---|
| The launcher turns on four of Darner's own faster paths that were off by default: `DARNER_SUBMIT_SPLIT=2`, `DARNER_PRESENT_SENT=1`, `DARNER_ASK_FAST=1` and `DARNER_ASK_LINE=1`. | `--set NAME=0` |
| On hybrid CPUs (Intel 12th–14th gen), one performance core is kept for Darner's busiest thread, the single submitting thread, which runs pinned there. | `--set DARNER_SUBMIT_PCORE=0` |
| The ULTRA preset keeps under 7 GB of video memory instead of 6 GB, and F1 offers "7 GB". On 8 GB cards, 6 GB left about 2.5 GB of video memory unused while textures were read from PC memory over PCIe. Smaller cards are unaffected, and a limit you saved in F1 still wins. | F1, video memory limit, or `--set DARNER_VRAM_BUDGET_MB=6144` |

The play log's first line says `fork=metroz`.

## Measured

The test rig was an RTX 4070 Laptop GPU (8 GB) with an i9-14900HX and 32 GB of RAM, on the ULTRA
preset with DLSS frame generation 2x. Every run used the same save and the same scripted controller
input, and the builds alternated.

| Build | fps (game frames, median of runs) | Runs |
|---|---|---|
| Darner v2026.12.03.02 | 21.20 | 3 |
| metroz, first two changes | 22.59 (+6.6%) | 5 |
| metroz, all three | 24.61 (+16%) | 2 |

In the best segment, walking, fps went from 22.6 to 27.3 (+21%). Card time per frame went from 37.0 to
32.8 ms. 1% lows did not change in any consistent way. The gains on other hardware will differ, and
the biggest one is expected on 8 GB cards.

## Building

```
cargo build --release --locked -p darner     # target\release\darner.exe
```

The branch `upstream-darner` is the unmodified original. metroz is licensed GPL-3.0, like Darner;
see `LICENSE` and `CREDITS.md`.
