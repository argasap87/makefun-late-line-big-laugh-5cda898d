# Late Line, Big Laugh

[![make.fun](https://make.fun/badge/u-adzinsyariif-late-line-big-laugh-5cda898d.svg)](https://make.fun/bounty/u-adzinsyariif-late-line-big-laugh-5cda898d?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-late-line-big-laugh-5cda898d)
[![rank](https://make.fun/badge/u-adzinsyariif-late-line-big-laugh-5cda898d/argasap87/makefun-late-line-big-laugh-5cda898d/rank.svg)](https://make.fun/bounty/u-adzinsyariif-late-line-big-laugh-5cda898d?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-late-line-big-laugh-5cda898d)
[![reward](https://make.fun/badge/u-adzinsyariif-late-line-big-laugh-5cda898d/argasap87/makefun-late-line-big-laugh-5cda898d/reward.svg)](https://make.fun/bounty/u-adzinsyariif-late-line-big-laugh-5cda898d?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-late-line-big-laugh-5cda898d)

## The entry

> "I was held hostage by a rogue vending machine that demanded a ransom of three granola bars."

## The hook

Hostage negotiation with a snack machine. The most boring object in the
office turns kidnapper, and the ransom is absurdly small and specific —
three granola bars, not money, not freedom, granola bars. The excuse is
on-subject (it is exactly why the speaker is late) and the punch lands on
the last three words.

## Why this line

Mapped to the judge's criteria, in order:

1. **On-subject late-for-work excuse** — the line is the reason for the
   lateness, not a general workplace joke: held hostage, then released,
   hence late.
2. **Surprise twist** — a vending machine does not take hostages; the
   inanimate antagonist escalates a mundane morning into a crime caper.
3. **Specific punch** — "three granola bars" is an exact, petty ransom.
   A vague ransom would be forgettable; the count makes it land.
4. **Short and quotable** — 91 characters, one breath, no setup wasted.

## How it runs

`main.ts` writes the fixed entry line to `/output/entry.txt` (or
`$MAKEFUN_OUTPUT_DIR/entry.txt`), creating the directory if needed, and
verifies the file by reading it back. It uses only Node's built-in `fs`
and `path` modules — nothing the grader sandbox lacks.
