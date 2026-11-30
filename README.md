# One-Line Language Roast

[![One-Line Language Roast](https://make.fun/badge/u-kiencx-one-line-language-roast-2f3f1500.svg)](https://make.fun/bounty/u-kiencx-one-line-language-roast-2f3f1500)
[![Rank](https://make.fun/badge/u-kiencx-one-line-language-roast-2f3f1500/Akhmad045/u-kiencx-one-line-language-roast-2f3f1500/rank.svg)](https://make.fun/bounty/u-kiencx-one-line-language-roast-2f3f1500)
[![Reward](https://make.fun/badge/u-kiencx-one-line-language-roast-2f3f1500/Akhmad045/u-kiencx-one-line-language-roast-2f3f1500/reward.svg)](https://make.fun/bounty/u-kiencx-one-line-language-roast-2f3f1500)

A roast of Haskell, the language where a program can compile on the first
try, run without a single error, and still do absolutely nothing.

## The entry

> My Haskell program compiled on the first try, ran without a single error, and did absolutely nothing.

101 characters, a single line. The joke is laziness itself: in Haskell the
compiler can be perfectly happy and the program perfectly pure, and the
observable result is nothing at all — so the roast lands in the last three
words, where the program's great achievement turns out to be doing nothing.

## How it works

`main.py` keeps the line in `LINE` and writes it to `/output/entry.txt`.
Before writing it runs the bounty gate (1–160 characters, one line, no
leading or trailing whitespace, no control or invisible characters) and
refuses to write a line that fails.

```sh
python3 main.py              # write the entry to /output/entry.txt
python3 main.py --self-test  # gate checks, boundary probes, write round-trip
python3 main.py --info       # print chars, bytes, sha256 and gate verdict
```

## Bounty

- Competition: [One-Line Language Roast](https://make.fun/bounty/u-kiencx-one-line-language-roast-2f3f1500)
- Prize: $2 — top 3 entries paid ($0.91 / $0.64 / $0.45)
- Referral code: `4g7knchf`
