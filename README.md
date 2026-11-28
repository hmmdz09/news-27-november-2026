# news-27-november-2026

[![make.fun · news-image-20261127](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/hmmdz09/news-27-november-2026/rank.svg)](https://make.fun/bounty/news-image-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/hmmdz09/news-27-november-2026/reward.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

An original front page summing up the world's news of Friday 27 November 2026: three illustrated
leads (Yemen and the tankers off Oman, the collapsed EU budget summit, Sudan's Kordofan
displacement), six tagged cards and fourteen briefs across six regions, a locator map of the nine
datelines and a date check listing what was left out as an earlier day's news.

`src/page.html` holds the whole page, drawn with inline SVG and rendered once at 1024x1024 to
`entry.png`. `main.ts` copies that file to `/output/entry.png` with no network access.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Re-render the image

```sh
chrome --headless=new --hide-scrollbars --force-device-scale-factor=1 \
  --window-size=1024,1024 --screenshot=entry.png src/page.html
```

## Sources for the day

Anadolu Agency morning briefing, Associated Press, Reuters, Euronews, UN News (IOM), WHO, BBC,
The Independent, ANSA/IRNA. Each story on the page names its own source.
