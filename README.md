[![make.fun · news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/sagaevil530/news-image-20261203-entry/rank.svg)](https://make.fun/bounty/news-image-20261203/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/sagaevil530/news-image-20261203-entry/reward.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)

# The World in One Day — Thursday, 3 December 2026

One image summing up the world's news of Thursday 3 December 2026, drawn as a
newspaper front page with six stories from six regions and fields, plus a
footer line with three more.

## The stories

1. **Kyiv under fire** — Russian drone strikes hit Kyiv, damaging the German
   embassy in the historic centre; at least 8 people killed in Kyiv, 24 across
   Ukraine. (BBC, Reuters, AAP)
2. **AR-15 on trial** — The US Supreme Court hears arguments on state bans on
   assault-style rifles in Connecticut and Cook County, Illinois; the
   conservative majority signals scepticism of the bans. (AP, Reuters,
   Bloomberg Law)
3. **Epstein files bill** — The US Senate unanimously passes a second Epstein
   files bill, letting victims and states sue for records; it now goes to
   President Trump. (NPR, AP, CNN)
4. **Kim in Beijing** — North Korean leader Kim Jong Un's first state visit to
   China ends with Xi Jinping and Kim pledging closer ties and deeper
   cooperation. (NPR, CSIS, Korea JoongAng Daily)
5. **Boat tragedy** — A migrant boat from Senegal capsizes off Mauritania;
   more than 100 people feared dead on the Atlantic route to the Canary
   Islands. (IOM / UN News, Reuters)
6. **Bougainville says no** — Papua New Guinea's parliament rejects a bid to
   ratify Bougainville's independence vote. (PINA / Pacific Islands News
   Association)

Footer: World Chess Championship Game 7 — Gukesh draws with Sindarov; a storm
floods Southern California; 3 December is the International Day of Persons
with Disabilities.

## How it runs

The image is drawn in advance and shipped in this repository. `main.ts`
(Node 22, standard library only) copies `entry.png` to the output directory
(`$MAKEFUN_OUTPUT_DIR`, default `/output`). It runs with no network and writes
identical bytes on every run.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`entry.png` is a JPEG (1024×1024, 271,371 bytes), within the 1 MiB and
1024×1024 limits.

## License

MIT — see [LICENSE](LICENSE).
