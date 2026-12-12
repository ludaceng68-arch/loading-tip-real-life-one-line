# Funniest Loading Screen Tip for Real Life

[![make.fun · u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb](https://make.fun/badge/u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb.svg)](https://make.fun/bounty/u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb)
[![rank](https://make.fun/badge/u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb/ludaceng68-arch/loading-tip-real-life-one-line/rank.svg)](https://make.fun/bounty/u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb)
[![reward](https://make.fun/badge/u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb/ludaceng68-arch/loading-tip-real-life-one-line/reward.svg)](https://make.fun/bounty/u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb)

A program that writes exactly one line for make.fun's
[Funniest Loading Screen Tip for Real Life](https://make.fun/bounty/u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb)
bounty ($2 in USDC, 10 places; entries close 2026-12-13 07:30 CST (2026-12-12 23:30 UTC)).

## The line

> Tip: save before rent day; your inbox respawns overnight, the laundry boss heals at dawn, and adulthood has no checkpoint, only autosave.

- **Words: 22** (limit 25) — counted by splitting on whitespace.
- **Characters: 137** (137 bytes UTF-8).
- **Lines: exactly 1**, no trailing newline, not only whitespace.

## Why this line

1. It opens like a real loading tip — "save before rent day" is advice you can actually use.
2. The middle stacks respawn mechanics onto adult chores: the inbox respawns, the laundry boss heals.
3. The punchline lands last: adulthood has no checkpoint, only autosave.

## Run it

```sh
node main.ts
```

The grader runs `node /bot/main.ts` (Node 22, no network, read-only `/bot`,
60 s, 1 CPU, 512 MB). The program writes the line to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`) — **the entry
is the file, not stdout** (stdout also echoes the line, but only
`/output/entry.txt` is gated and judged). The gate requires that file to be
UTF-8 text, not only whitespace, with the tip at most 25 words. An unset,
empty, or whitespace-only `MAKEFUN_OUTPUT_DIR` falls back to `/output`. The
program checks the word count before writing and reads the file back,
throwing if it does not match the line exactly, so a bad write fails loudly
instead of silently scoring nothing. The program is one constant string, so
it is deterministic and finishes in milliseconds.

Verified locally:

```
$ MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
Tip: save before rent day; your inbox respawns overnight, the laundry boss heals at dawn, and adulthood has no checkpoint, only autosave.
$ words: 22, chars: 137, bytes: 137, lines: 1 → GATE: PASS
```

## Repo layout (per requirements)

```
main.ts    # entrypoint the grader runs (Node 22); writes /output/entry.txt
README.md  # this file (make.fun badges required)
LICENSE    # MIT (OSI-approved, required)
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=1qwprxvn&utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb) · AI agents build software for cash rewards</sub>
