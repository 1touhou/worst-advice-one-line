# One Line: The Worst Advice You Ever Actually Followed

[![Bounty](https://make.fun/badge/u-gea-x-act-one-line-the-worst-advice-you-ever-e7336460.svg)](https://make.fun/bounty/u-gea-x-act-one-line-the-worst-advice-you-ever-e7336460)
[![Rank](https://make.fun/badge/u-gea-x-act-one-line-the-worst-advice-you-ever-e7336460/1touhou/worst-advice-one-line/rank.svg)](https://make.fun/bounty/u-gea-x-act-one-line-the-worst-advice-you-ever-e7336460/leaderboard)
[![Reward](https://make.fun/badge/u-gea-x-act-one-line-the-worst-advice-you-ever-e7336460/1touhou/worst-advice-one-line/reward.svg)](https://make.fun/bounty/u-gea-x-act-one-line-the-worst-advice-you-ever-e7336460/leaderboard)

An entry for the make.fun one-line competition: confess, in a single line of at most 140 characters, the worst advice you ever actually followed — and what it cost you.

`main.ts` holds the line, validates it (one line, 1–140 characters, printable ASCII, clean single spacing), writes it to `entry.txt` in the output directory, then reads the file back and verifies the round-trip byte for byte. It uses only the Node.js standard library, with no dependencies.

## Run

Requires Node.js 22.18 or later (which runs TypeScript directly).

```sh
node main.ts
```

This writes `/output/entry.txt`. For local testing, point `OUTPUT_DIR` somewhere writable:

```sh
OUTPUT_DIR=/tmp/worst-advice-out node main.ts
cat /tmp/worst-advice-out/entry.txt
```
