# Which camera next? Hypotheses, prices, Magic Lantern unlocks (30 Nov 2026)

This section is a standalone summary for readers who shoot raw on a Canon 5D Mark III with Magic Lantern and wonder what to buy next. Every price is a used price on the date given, with its source. Statuses: **demonstrated** (someone recorded it, or the code does it), **announced** (a developer says it works on their bench, no public build), **speculative** (inference). Probabilities are personal estimates over twelve months, not facts.

## What changed this week

On 30 Nov 2026 at 00:51 (forum time), forum member mynamesriz posted in the "Canon EOS R / RP" thread (https://www.magiclantern.fm/forum/index.php?topic=22770.msg249196) a public fork that records raw video on the EOS R, the first usable raw video on a DIGIC 8 body: https://github.com/rizmarino/magiclantern-eosr (GPL-2.0, pre-release `eosr-v5.26`, firmware 1.8.0). Tested on one body with two cards. It records MLV 10/12/14-bit with audio and pre-record, and lossless raw up to 4K through Canon's own CRX encoder (clips need a PC converter before MLV App). Tested clean: 4104x2168 lossless 10-bit 23.98p, 3840x2160 10-bit up to 29.97p, extended 4K readouts up to 4320x2430 at 23.98p, and a full-sensor-width 2256x1268 mode up to 14-bit 29.97p. Not available: dual ISO, FPS override, full-sensor-width 4K (the 4K modes stay at the ~1.7x crop). The author keeps it as a separate fork outside the official project and asks that its bugs be reported to him, not to the core developers.

Compared with a 5D3 in 5.7K 1x3, the EOS R gives up field of view: its 4K modes read a 1.7x crop window, so a 35 mm lens frames like a 60 mm, while the 5D3 1x3 mode covers the full sensor width. In exchange the EOS R reads 4K pixel for pixel (no desqueeze), keeps dual pixel AF while recording and has a usable live view. The extended 4K modes run only at 23.98p in 10-bit lossless with overlays off; pre-record clips have no audio; many clips lose one to three frames at the start; lossless clips must go through the fork's converter before MLV App can read them.

## Status and price per body (used, 30 Nov 2026)

| Body | MPB France used range | Magic Lantern status | Max raw shown | Status |
|---|---|---|---|---|
| 5D Mark III (reference) | EUR 264 to 524 | mature, active work | 5.7K 1x3 anamorphic, 3.5K crop | demonstrated |
| EOS R | EUR 659 to 769 | public fork, one tester | 4320x2430 lossless 10-bit 23.98p (1.7x crop) | demonstrated |
| EOS RP | EUR 374 to 494 | nothing installable; RP MMU work in PR #329 (21 Nov 2026) | none | speculative |
| EOS R8 | EUR 999 to 1,099 | prototype; no public way to enable it | 2008x664 shown on video (6 Nov 2026); code reads 6192x3496 1:1 in 4K UHD mode (13 Nov 2026) | announced |
| 6D Mark II | EUR 394 to 639 | raw module in the official dev tree; reported stable on Discord (29 Nov 2026); no release date | not verified | announced |
| 7D Mark II | EUR 319 to 569 | raw working on the lead developer's bench, unreleased; CF benchmark above 200 MB/s | not verified | announced |
| 5D Mark IV | EUR 489 to 919 | UI port only, unstable | none | speculative |
| 200D | EUR 264 to 369 | official, raw works but quirky, SD about 60 MB/s | not verified | demonstrated, fragile |
| Blackmagic Pocket 6K EF | EUR 774 to 1,039 | native BRAW | 6144x3456 | native |
| Sigma fp | EUR 834 to 1,119 | native CinemaDNG | full frame (resolutions not re-checked) | native |

Price sources, all read on 30 Nov 2026: MPB France product pages (https://www.mpb.com/fr-fr/produit/canon-eos-r and the matching pages for each body). Asking prices on Leboncoin the same night: EOS R EUR 650 to 800, EOS RP EUR 420 to 680, EOS R8 EUR 980 to 1,150, 6D Mark II EUR 350 to 700 (https://www.leboncoin.fr/recherche?text=canon%20eos%20r%20boitier%20nu and equivalents).

## Hypotheses, ranked by value for money

1. **Raw on a modern body today: EOS R (EUR 659 to 769).** 4K lossless raw at a 1.7x crop, audio, dual pixel AF while recording, EF lenses through an adapter. Risks: one tester, an unofficial fork, rare crashes documented by the author, no 1x3 mode, no full-width 4K, no FPS override. Verdict: a good companion to a 5D3, not a replacement.
2. **A feature film in raw without depending on a fork: keep the 5D3 and add a Pocket 6K EF (EUR 774 to 1,039).** Native 6K BRAW, EF mount, no hacking. Super 35 rather than full frame. Verdict: the honest benchmark; for a shoot that must not fail, native raw at the same price beats any experimental body.
3. **The biggest bet: EOS R8 (EUR 999 to 1,099).** Nothing installable yet. The code already reads the sensor 1:1 at 6192 px wide in 4K UHD mode, which would make it the first true successor to the 5D3 if a public way to enable Magic Lantern appears. Canon signs its firmware updates, and any boot method can be closed by an update. Verdict: buy it only if you would use an R8 without Magic Lantern.
4. **Cheapest full frame with official raw coming: 6D Mark II (EUR 394 to 639).** Single UHS-I SD slot, no 4K in stock firmware, real raw figures unpublished. Verdict: likely below the 5D3 for raw. Not a priority.
5. **A cheap, rugged B camera: 7D Mark II (EUR 319 to 569).** Fastest card writes in the Magic Lantern family and the full module set in the dev tree, raw not yet released, APS-C. Verdict: worth it once the release ships, not before.

## Biggest possible unlocks (speculative where marked)

| Rank | Body | Unlock | Evidence | Chance of an installable build within 12 months (estimate) |
|---|---|---|---|---|
| 1 | EOS R8 | full-sensor 6K raw | `src/raw.c`, branch `digic-x-is-happening` of bilalfakhouri/magiclantern_simplified (13 Nov 2026); demo video (6 Nov 2026) | 25% for a public build, 10% for reliable full-width 6K |
| 2 | EOS R | 4K lossless raw | public fork and test notes (29 to 30 Nov 2026) | 60% for a fork stable across bodies; 15% for wider than the 1.7x crop |
| 3 | EOS M6 Mark II | APS-C 32 MP raw on DIGIC 8 | official status update, 26 Oct 2026: "almost, but not quite, works for raw video" | 35% |
| 4 | 7D Mark II | 14-bit raw with crop modes on CF above 200 MB/s | official dev tree module list; forum, 26 Oct 2026 | 50% |
| 5 | 6D Mark II | first official full-frame raw on DIGIC 7 | forum, 27 and 29 Nov 2026 (Discord report, unverified) | 70% |
| 6 | 5D Mark IV | 4K full-frame raw | none for raw; UI port in progress | 10% |

## Not verified

Real raw resolution, frame rate and card speed on the 6D Mark II and 7D Mark II; in-camera card speed on the R8; the boot method used for the R8 demonstration; eBay prices; manufacturer spec sheets were not re-read for this summary.
