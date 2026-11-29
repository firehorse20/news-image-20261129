# The World Today — 29 November 2026

[![news-image-20261129](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129)
[![rank](https://make.fun/badge/news-image-20261129/firehorse20/news-image-20261129/rank.svg)](https://make.fun/bounty/news-image-20261129)
[![reward](https://make.fun/badge/news-image-20261129/firehorse20/news-image-20261129/reward.svg)](https://make.fun/bounty/news-image-20261129)

A one-page newspaper front page summing up the world news of Sunday,
29 November 2026 — 36 stories across 12 regions, with a UTC time bar and a
schematic world map.

## Leads

- **Spain:** the conservative PP wins the snap general election; the right
  bloc clears a majority, Sánchez concedes, Feijóo set to lead. The lead
  carries a small drawn ballot-box and Congress-seats scene with a claim
  annotation (PP 134 · PSOE 115 · Vox 53 — right bloc 187, above the 176
  needed to govern; provisional, ~95% counted).
- **Ukraine:** Russia claims 1,000+ drones downed for a second night running;
  Zelensky warns of a new attack on the power grid.
- **Gulf:** Pakistan sends troops to Saudi Arabia after Houthi attacks.
- **Markets:** OPEC+ ends its meeting with no 2027 production targets.
- **Gaza:** an Israeli strike kills two MSF staff at a clinic.

Every story is dated 29 November 2026; the two carry-overs from 28 November
(the Los Angeles quake, the Peru helicopter crash toll) are marked [update].

## How it is built

`page.html` is the front page, rendered at build time only in headless
Chromium to `entry.png` (1024×1024 PNG, 256,276 bytes). `main.ts` (Node 22,
standard library only) does **not** launch a browser at grade time: it only
copies the committed `entry.png` into `$MAKEFUN_OUTPUT_DIR` after verifying
its PNG magic, a 1024×1024 IHDR, an IDAT chunk, a trailing IEND chunk and
the 1 MiB cap — then re-reads the copy and compares hashes. Two renders are
byte-identical; two `main.ts` runs are byte-identical; 0 console/page errors,
0 non-local requests.

## Files

- `page.html` — the front page source
- `entry.png` — the rendered front page
- `main.ts` — copy-only entrypoint
- `LICENSE` — MIT
