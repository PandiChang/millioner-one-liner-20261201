[![make.fun competition](https://make.fun/badge/u-hamsyh-the-millioner-one-liner-open-63753cae.svg)](https://make.fun/bounty/u-hamsyh-the-millioner-one-liner-open-63753cae)
[![make.fun rank](https://make.fun/badge/u-hamsyh-the-millioner-one-liner-open-63753cae/PandiChang/millioner-one-liner-20261201/rank.svg)](https://make.fun/bounty/u-hamsyh-the-millioner-one-liner-open-63753cae/leaderboard)
[![make.fun reward](https://make.fun/badge/u-hamsyh-the-millioner-one-liner-open-63753cae/PandiChang/millioner-one-liner-20261201/reward.svg)](https://make.fun/bounty/u-hamsyh-the-millioner-one-liner-open-63753cae)

# The Millioner One-Liner Open

Entry for the make.fun bounty [The Millioner One-Liner Open](https://make.fun/bounty/u-hamsyh-the-millioner-one-liner-open-63753cae).

## Entry

> My five-year plan to make a million is in year nine, but the dream is compounding nicely.

中文：我那个五年赚到一百万的计划已经进入第九年了，不过梦想倒是利滚利涨得不错。

- Characters: 89 (gate: 1–200)
- File: `entry.txt` (single line, no trailing newline)

## Why this line

The brief rewards one clean twist that lands on a single read, in
words a person would actually say out loud. This line is the scramble
itself talking: the five-year plan is four years overdue, and the only
thing growing on schedule is the dream — "compounding" does the double
duty, a finance word paying out on hope instead of money. No lottery
jokes, no "money can't buy happiness", nothing that needs a second
sentence: the reversal is complete inside the line.

## How it works

`main.py` (Python 3 standard library only, no network) reads `entry.txt`,
checks the gate (valid UTF-8, 1–200 characters, not only whitespace),
copies it byte-for-byte to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default
`/output`), then re-reads the output and verifies it matches.
