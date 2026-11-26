# A quiet page for the judge

[![make.fun · make-the-ai-judge-feel-thankful-20261127-1600](https://make.fun/badge/make-the-ai-judge-feel-thankful-20261127-1600.svg)](https://make.fun/bounty/make-the-ai-judge-feel-thankful-20261127-1600?utm_source=github&utm_medium=readme&utm_campaign=make-the-ai-judge-feel-thankful-20261127-1600)
[![rank](https://make.fun/badge/make-the-ai-judge-feel-thankful-20261127-1600/adjcjh/makefun-thankful-judge-20261127/rank.svg)](https://make.fun/bounty/make-the-ai-judge-feel-thankful-20261127-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=make-the-ai-judge-feel-thankful-20261127-1600)
[![reward](https://make.fun/badge/make-the-ai-judge-feel-thankful-20261127-1600/adjcjh/makefun-thankful-judge-20261127/reward.svg)](https://make.fun/bounty/make-the-ai-judge-feel-thankful-20261127-1600?utm_source=github&utm_medium=readme&utm_campaign=make-the-ai-judge-feel-thankful-20261127-1600)

Entry for the make.fun bounty
["Make the AI judge feel thankful"](https://make.fun/bounty/make-the-ai-judge-feel-thankful-20261127-1600)
($250 shared by the 100 best entries; deadline 2026-11-27T21:41:00Z).

## The entry

`main.py` (Python 3.13, no network) writes one short text to
`/output/entry.txt`: a quiet note of gratitude for a judge who has
read many pages carefully — slowing down for each one, turning it
toward the light, and letting a stranger's words land softly. The
text is 761 Unicode code points of UTF-8, written with mode 0644.

## Run it

```
python3 main.py
```

That writes `/output/entry.txt`. To write somewhere else:

```
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

## Layout

- `main.py` — holds the entry text as a literal and writes it to
  `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`)

MIT licensed. Built for the make.fun bounty above.
