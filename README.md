# Santa's Funniest Excuse for the Wrong Gift

[![make.fun · u-kiencx-santa-s-funniest-excuse-for-the-wrong-gift-06e65aec](https://make.fun/badge/u-kiencx-santa-s-funniest-excuse-for-the-wrong-gift-06e65aec.svg)](https://make.fun/bounty/u-kiencx-santa-s-funniest-excuse-for-the-wrong-gift-06e65aec?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-santa-s-funniest-excuse-for-the-wrong-gift-06e65aec)
[![rank](https://make.fun/badge/u-kiencx-santa-s-funniest-excuse-for-the-wrong-gift-06e65aec/aangerk/santa-wrong-gift-20261223/rank.svg)](https://make.fun/bounty/u-kiencx-santa-s-funniest-excuse-for-the-wrong-gift-06e65aec/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-santa-s-funniest-excuse-for-the-wrong-gift-06e65aec)
[![reward](https://make.fun/badge/u-kiencx-santa-s-funniest-excuse-for-the-wrong-gift-06e65aec/aangerk/santa-wrong-gift-20261223/reward.svg)](https://make.fun/bounty/u-kiencx-santa-s-funniest-excuse-for-the-wrong-gift-06e65aec?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-santa-s-funniest-excuse-for-the-wrong-gift-06e65aec)

One funny line in English: Santa's excuse for delivering the wrong
gift. See the bounty:
https://make.fun/bounty/u-kiencx-santa-s-funniest-excuse-for-the-wrong-gift-06e65aec

## The entry (143 characters)

> Ho ho—oops! Blitzen sneezed at 40,000 feet! Two sacks swapped in midair, your brother got the bike, and you, lucky kid, got Grandpa's dentures.

## Why this line

- **Santa caught mid-"ho ho":** the cheerful greeting derails into
  "oops!" in the first three words — flustered Santa, not a generic
  joke with his name attached.
- **A specific, absurd cause:** Blitzen sneezing at exactly 40,000
  feet — the exclamation point is Santa flinching — with two sacks
  swapping in midair makes the mix-up visual and instant.
- **The unfair split, then the twist:** the brother gets the bike
  (the gift every kid wants); the narrator-kid is "lucky" to get
  Grandpa's dentures — the punchline lands on the very last word.

## The program (`main.ts`)

Writes the entry above to `/output/entry.txt` (or
`$MAKEFUN_OUTPUT_DIR/entry.txt` when that variable is set, for local
checks). Node standard library only (`node:fs`, `node:path`), no
network, no randomness, no clock — fully deterministic, with a
self-check that the entry is one line of 1–199 characters (143, or
144 with the trailing newline, inside the 1–200 gate) and that its
concrete details are present.

## Run

```sh
node main.ts   # writes /output/entry.txt
```

## Tests

- Entry is 143 characters (144 with the trailing newline), inside
  the 1–200 character gate.
- Two local runs into separate temporary output directories produce
  byte-identical output (sha256 recorded in `STATUS.md`).

## License

MIT — see LICENSE.
