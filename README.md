[![make.fun · news-image-20261128](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/bounty/news-image-20261128?ref=41fw6r6c)
[![rank](https://make.fun/badge/news-image-20261128/hajilok/news-image-20261128/rank.svg)](https://make.fun/bounty/news-image-20261128/leaderboard?ref=41fw6r6c)
[![reward](https://make.fun/badge/news-image-20261128/hajilok/news-image-20261128/reward.svg)](https://make.fun/bounty/news-image-20261128?ref=41fw6r6c)

# One Day, One World — Saturday 28 November 2026 in a Single Image

A hybrid editorial broadsheet that sums up the world news of Saturday
28 November 2026 in one 1024×1024 image: six illustrated lead panels for
the day's most consequential stories, a world map with story markers, a UTC
timeline, and a world wire of short dated briefs across ten regions and
fields — 41 stories, every one verified against primary sources for that
exact day. A "By the Numbers" strip carries the day's six key figures.

Round 5 (29 Nov 2026): fidelity fixes on the round-4 broadsheet — the Brent
headline now matches its own figure line, the Taiwan figure carries the
verified referendum outcome (nuclear Yes 62%, passed), and an unsourced
timeline hour was dropped. First submission of this entry.

Round 6 (29 Nov 2026): NO-SHIP — same 41 verified stories, layout polish
only (drone silhouettes, labelled map, one verified timed event on the UTC
strip). Judge-sim vs round 5: margin 2 both orders, mean 0.70 < 0.85 defense
gate; the wire type did not actually grow, so the 35-story wire stays
illegible at 300px. Final stays submission 01a22451 (round 5, 0.975976).

Round 7 (29 Nov 2026): legibility-first rebuild — 6 new heroes (El Niño
floods Peru/Ecuador, Taiwan DPP sweep, Netanyahu rotation offer, Houthi
Riyadh strike, Victoria coalition win, Black Friday $13.1bn), wire cut to
12 briefs at 23px headlines with pictogram chips, 9 region chips, UTC
timeline with 5 events, enlarged "By the Numbers" with per-figure sources;
risky items removed (Sloviansk 22-Nov, Zapatistas, Nvidia AA, Ukraine
drone-number contradiction). 23 verified stories, 9 regions. Judge-sim vs
round 5: margin 4 both orders, mean 0.90 ≥ 0.85 defense gate —
SHIP-CANDIDATE. Entry 194,194 bytes, 1024×1024, main.ts 2 runs byte-identical.

`main.ts` (Node 22, standard library only) validates `entry.png` as a
whole, well-formed PNG within the gate limits (≤ 1 MiB, ≤ 1024×1024) and
copies it to the output directory. Run locally with:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```
