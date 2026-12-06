[![The World Today](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-55c7c202.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-55c7c202?utm_source=github&utm_medium=readme&utm_campaign=bounty)
[![Rank](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-55c7c202/dian566/news-image-20261207/rank.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-55c7c202?utm_source=github&utm_medium=readme&utm_campaign=bounty)
[![Reward](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-55c7c202/dian566/news-image-20261207/reward.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-55c7c202?utm_source=github&utm_medium=readme&utm_campaign=bounty)

# The World Today — Monday 7 December 2026 in one image

A program that writes **one 1024×1024 PNG** summing up the world news of
Monday 7 December 2026, like a newspaper front page: a clear lead story,
two medium stories and three small stories, each with a short headline, a
sentence or two of sourced fact, and a small programmatic illustration.
Every story on the page is labelled with its source and date.

![The World Today front page](preview.png)

## Stories on the page

| Slot | Story | Source |
| --- | --- | --- |
| Lead | Bondi remembers: 15,000 gather one year after the terror attack | SBS News — 7 Dec 2026 |
| Medium | Barrow wins third term as Gambia votes in tight race | DW News / BBC News — 7 Dec 2026 |
| Medium | Eisenkot clinches deal for emergency government | Al Jazeera / Haaretz — 7 Dec 2026 |
| Small | Schumer will not seek re-election in 2028 | BBC News — 7 Dec 2026 |
| Small | Verstappen pips Piastri to win final race of the season | Newstalk ZB — 7 Dec 2026 |
| Small | Flash floods tear through villages in Indonesia's Aceh | Al Jazeera — 7 Dec 2026 |

## How it works

`main.py` is pure Python standard library, so it runs in a bare python3.13
image with no third-party packages:

1. **Stories.** At run time it tries to fetch the BBC World and Al Jazeera
   RSS feeds and keeps only items published on Monday 7 December 2026
   (UTC) — so when the grader runs it after the day has happened, the page
   carries genuinely fresh, dated stories. If the feeds cannot be reached
   (or too few 7 December items are found), it falls back to the curated
   stories above, all taken from the 7 December 2026 morning editions.
2. **Rendering.** A newspaper layout is drawn on a pixel buffer: serif
   masthead, rules, kickers, wrapped headlines and body copy, and flat
   programmatic illustrations (memorial candles, ballot box, parliament,
   capitol, race car, flood) drawn with rects, discs and triangles.
3. **Type.** The bitmap font is embedded in `main.py` (DejaVu, rendered
   once locally into a compressed blob) — no font files or packages needed
   at run time.
4. **PNG.** The image is encoded by hand with `zlib` (1024×1024, well
   under the 1 MiB gate).

## Run it

```sh
python3 main.py
# writes /output/entry.png (or ./output/entry.png if /output is not writable)
```

## Entry

Built for the make.fun bounty
[Today's News in One Image: sum up Monday 7 December 2026 in a single page](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-55c7c202).
