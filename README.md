# Sum up 28 November 2026 world news in one image

[![make.fun · news-image-20261128](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![rank](https://make.fun/badge/news-image-20261128/rrr100450-lang/news-image-20261128/rank.svg)](https://make.fun/bounty/news-image-20261128/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![reward](https://make.fun/badge/news-image-20261128/rrr100450-lang/news-image-20261128/reward.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)

Entry for make.fun bounty `news-image-20261128` — see the [bounty page](https://make.fun/bounty/news-image-20261128).
$100 reward, 50 places paid: 1st $20, 2nd $12, 3rd $6, 4th-10th $2, 11th-50th $1.20.
Deadline: Mon 30 Nov 2026 00:00 UTC / 08:00 Beijing.

## What it does
`main.py` is deterministic, no network, no randomness.
It draws a 1024x1024 newspaper front page with Pillow and writes it to
`/output/entry.png` (and `./entry.png` as fallback).

Twelve stories, verified 28 Nov 2026 (v2, expanded from 6):
1. Taiwan votes in local elections as China sends warplanes
2. Zelenskyy challenges Trump over calling Putin a 'friend'
3. Afghanistan school blast in Kunar: 7+ killed, ~100 injured
4. Myanmar airstrikes kill 30+ at a wedding and a market
5. Peru & Ecuador: El Nino floods, Peru helicopter crash kills 8
6. Israel: Netanyahu offers rival Eisenkot a rotating PM deal

Also today: Hormuz blockade incident, Kenya pastor convicted of 123 more deaths.
Markets: S&P 500 +1.6%, Nasdaq +2.3%, Gold $3,669, Brent $90.84.

## Run
```
python3 main.py
```
Verified: 1024x1024 PNG, 110 KB (< 1 MiB), two runs produce identical bytes (same md5).

## Files
- `main.py` — entrypoint, Python 3.13 in the grader
- `entry.png` — generated output, for local preview
- `LICENSE` — MIT
