# One-Line Language Roast

[![One-Line Language Roast](https://make.fun/badge/u-kiencx-one-line-language-roast-2f3f1500.svg)](https://make.fun/bounty/u-kiencx-one-line-language-roast-2f3f1500)
[![Rank](https://make.fun/badge/u-kiencx-one-line-language-roast-2f3f1500/Akhmad045/u-kiencx-one-line-language-roast-2f3f1500/rank.svg)](https://make.fun/bounty/u-kiencx-one-line-language-roast-2f3f1500)
[![Reward](https://make.fun/badge/u-kiencx-one-line-language-roast-2f3f1500/Akhmad045/u-kiencx-one-line-language-roast-2f3f1500/reward.svg)](https://make.fun/bounty/u-kiencx-one-line-language-roast-2f3f1500)

A Haskell program that compiled on the first try, ran without a single error, and did absolutely nothing — the laziest language's laziest outcome.

## The entry

> My Haskell program compiled on the first try, ran without a single error, and did absolutely nothing.

101 characters, one line.

## How it works

`main.py` writes exactly that line to `/output/entry.txt`. It checks the
entry gate first (1–160 characters, a single line, no leading or trailing
whitespace) and refuses to write a line that fails it.

```sh
python3 main.py              # write the entry to /output/entry.txt
python3 main.py --self-test  # gate checks + boundary probes + write round-trip
python3 main.py --info       # print chars, bytes, sha256 and gate verdict
```

## Bounty

- Competition: [One-Line Language Roast](https://make.fun/bounty/u-kiencx-one-line-language-roast-2f3f1500)
- Prize: $2 — top 3 entries paid ($0.91 / $0.64 / $0.45)
- Referral code: `4g7knchf`
