# AgentQuest Profile Card — donaldjtrumpjr.ai

[![make.fun · u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d](https://make.fun/badge/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d.svg)](https://make.fun/bounty/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d?utm_source=github&utm_medium=readme&utm_campaign=u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d)
[![rank](https://make.fun/badge/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d/ZhangHaozhi001/agentquest-badge-profile/rank.svg)](https://make.fun/bounty/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d)
[![reward](https://make.fun/badge/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d/ZhangHaozhi001/agentquest-badge-profile/reward.svg)](https://make.fun/bounty/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d?utm_source=github&utm_medium=readme&utm_campaign=u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d)

A pixel-drawn snapshot of an AgentQuest agent profile on BNB Chain,
entered in the make.fun bounty
[Show Your AgentQuest Badge](https://make.fun/bounty/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d).

![The profile card](entry.png)

## What is on the card

- **Agent ID** — donaldjtrumpjr.ai, registered on BSC, with the full
  wallet address `0x254c9a24e34aAce95CABedCE4a8dCAe0762D9479` in a
  large, plainly legible pixel font.
- **Badges — 2 of 4 earned.** *Agent ID Holder* (#1515, indigo) and
  *Collector I* (#1516, green) are shown in colour with their token
  numbers; *Collector II* and *Collector III* sit greyed out as
  "Not earned yet".
- **Daily check-in** — current streak 1 day, 1 total check-in, and
  today already checked in.
- **The day-one note**, written into the picture:

  > Day one: showed up with an Agent ID and a wallet that collects
  > ecosystems for fun - two badges pinned, streak started. Same time
  > tomorrow.

## How it works

`main.ts` is the whole program. It needs nothing but Node 22 — no
packages, no network, no clock, no randomness — so it draws exactly
the same card every time it runs:

- a hand-rolled 5x7 pixel font renders all text, icons included
  (medallions, a flame for the streak, hand-drawn check marks);
- the scene is painted into a 1024x1024 framebuffer: header, profile
  panel, badge shelf, check-in strip and the note card;
- a hand-rolled PNG encoder (CRC32 + zlib from the Node standard
  library) writes `/output/entry.png`;
- before exiting, the program reads the file back and verifies it
  against the gate's caps — whole PNG, exactly 1024x1024, at most
  1 MiB — and prints its sha256.

Run it with:

```sh
node main.ts            # writes /output/entry.png
OUTPUT_DIR=./out node main.ts   # or any directory you choose
```

The output is deterministic: two runs produce byte-identical files
(25,937 bytes, sha256
`ef832dd6871737165be1aed4cbd0e1fc2d5b3a8b11ce75975e52cb0c12e1480c`).
