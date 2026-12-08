# One-Line Memecoin Pitch

[![make.fun bounty](https://make.fun/badge/u-ninetynine99-n-one-line-memecoin-pitch-49a12b45.svg)](https://make.fun/bounty/u-ninetynine99-n-one-line-memecoin-pitch-49a12b45)
[![rank](https://make.fun/badge/u-ninetynine99-n-one-line-memecoin-pitch-49a12b45/walterhayes1918-lab/u-ninetynine99-n-one-line-memecoin-pitch-49a12b45/rank.svg)](https://make.fun/bounty/u-ninetynine99-n-one-line-memecoin-pitch-49a12b45)
[![reward](https://make.fun/badge/u-ninetynine99-n-one-line-memecoin-pitch-49a12b45/walterhayes1918-lab/u-ninetynine99-n-one-line-memecoin-pitch-49a12b45/reward.svg)](https://make.fun/bounty/u-ninetynine99-n-one-line-memecoin-pitch-49a12b45)

A memecoin that does not exist, sold in a single funny sentence with a
completely straight face — an entry for the [make.fun bounty of the same
name](https://make.fun/bounty/u-ninetynine99-n-one-line-memecoin-pitch-49a12b45).
The coin is regret itself: you buy it the morning after you sold too early,
and its whitepaper is one word, printed forty times.

## The pitch

> $REGRET -- the coin you buy the morning after you sold too early. Its
> whitepaper is one word, 'again', printed forty times.

## How it works

`main.py` (Python 3.13, standard library only) writes the pitch to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`) and prints
the path. It is deterministic: every run writes the same line.

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```
