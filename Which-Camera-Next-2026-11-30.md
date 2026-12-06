# Which camera next? Hypotheses, prices, Magic Lantern unlocks (30 Nov 2026)

[Back to the README](README.md) · Companion: [Cheap raw bodies, phone raw, film emulation](Cheap-Bodies-Phones-Film-Emulation-2026-11-30.md)

This section is a standalone summary for readers who shoot raw on a Canon 5D Mark III with Magic Lantern and wonder what to buy next. Every price is a used price on the date given, with its source. Statuses: **demonstrated** (someone recorded it, or the code does it), **announced** (a developer says it works on their bench, no public build), **speculative** (inference). Probabilities are personal estimates over twelve months, not facts.

<img src="which-camera-next.jpg" alt="A room where a chair stands at the wrong scale" width="100%">

## What changed this week

On 30 Nov 2026 at 00:51 (forum time), forum member mynamesriz posted in the "Canon EOS R / RP" thread (https://www.magiclantern.fm/forum/index.php?topic=22770.msg249196) a public fork that records raw video on the EOS R, the first usable raw video on a DIGIC 8 body: https://github.com/rizmarino/magiclantern-eosr (GPL-2.0, pre-release `eosr-v5.26`, firmware 1.8.0). Tested on one body with two cards. It records MLV 10/12/14-bit with audio and pre-record, and lossless raw up to 4K through Canon's own CRX encoder (clips need a PC converter before MLV App). Tested clean: 4104x2168 lossless 10-bit 23.98p, 3840x2160 10-bit up to 29.97p, extended 4K readouts up to 4320x2430 at 23.98p, and a full-sensor-width 2256x1268 mode up to 14-bit 29.97p. The author has kept working in the open since. The fork's documentation on branch `main` (commit 1d6b89b, 5 Dec 2026, read 6 Dec 2026) lists as camera-verified on his body, so **demonstrated** on one camera: an open gate 3840x2560 (3:2) mode and a 4320x2168 wide mode, both lossless 10-bit at 23.98p; a rear-screen view that shows the whole 3:2 or wide frame instead of a 16:9 crop of it; and lossless raw at Canon's own 100 and 119.88 fps, at 2304x786 with Canon's row skipping, or taller at 2304x1106 (about 89 fps) and 2304x1290 (about 78 fps). High frame rate clips lose frames once the buffer fills: the author's tests keep 99 percent of frames at 100 fps and 75 to 96 percent at 119.88 fps on clips of 8 to 13 s. These features exist in the source only: the latest downloadable build is still `eosr-v5.26` (29 Nov 2026), so trying them means building the fork yourself. Not available: dual ISO, a free FPS override, full-sensor-width 4K (every 4K mode stays at the ~1.7x crop). The author keeps it as a separate fork outside the official project and asks that its bugs be reported to him, not to the core developers.

Compared with a 5D3 in 5.7K 1x3, the EOS R gives up field of view: its 4K modes read a 1.7x crop window, so a 35 mm lens frames like a 60 mm, while the 5D3 1x3 mode covers the full sensor width. In exchange the EOS R reads 4K pixel for pixel (no desqueeze), keeps dual pixel AF while recording and has a usable live view. The extended 4K modes run only at 23.98p in 10-bit lossless with overlays off; pre-record clips have no audio; many clips lose one to three frames at the start; lossless clips must go through the fork's converter before MLV App can read them.

## Status and price per body (used, 30 Nov 2026)

| Body | MPB France used range | Magic Lantern status | Max raw shown | Status |
|---|---|---|---|---|
| 5D Mark III (reference) | EUR 264 to 524 | mature, active work | 5.7K 1x3 anamorphic, 3.5K crop | demonstrated |
| EOS R | EUR 659 to 769 | public fork, one tester | 4320x2430 lossless 10-bit 23.98p (1.7x crop); in the source after the `eosr-v5.26` build, 3840x2560 open gate at 23.98p and 2304x786 lossless at 119.88 fps | demonstrated |
| EOS RP | EUR 374 to 494 | nothing installable; RP MMU work in PR #329 (21 Nov 2026) | none | speculative |
| EOS R8 | EUR 1,019 to 1,099 (33 units, page copy of 29 Nov) | prototype; no public way to enable it | 2008x664 shown on video (6 Nov 2026); code reads 6192x3496 1:1 in 4K UHD mode (13 Nov 2026) | announced |
| 6D Mark II | EUR 394 to 639 | raw module in the official dev tree; reported stable on Discord (29 Nov 2026); no release date | not verified | announced |
| 7D Mark II | EUR 319 to 569 | raw working on the lead developer's bench, unreleased; CF benchmark above 200 MB/s | not verified | announced |
| 5D Mark IV | EUR 489 to 919 | UI port only, unstable | none | speculative |
| 200D | EUR 264 to 369 | official, raw works but quirky, SD about 60 MB/s | not verified | demonstrated, fragile |
| Blackmagic Pocket 6K EF | EUR 774 to 1,039 | native BRAW | 6144x3456 | native |
| Sigma fp | EUR 834 to 1,119 | native CinemaDNG | full frame (resolutions not re-checked) | native |

Price sources, all read on 30 Nov 2026: MPB France product pages (https://www.mpb.com/fr-fr/produit/canon-eos-r and the matching pages for each body). Asking prices on Leboncoin the same night: EOS R EUR 650 to 800, EOS RP EUR 420 to 680, EOS R8 EUR 980 to 1,150, 6D Mark II EUR 350 to 700 (https://www.leboncoin.fr/recherche?text=canon%20eos%20r%20boitier%20nu and equivalents).

## Hypotheses, ranked by value for money

1. **Raw on a modern body today: EOS R (EUR 659 to 769).** 4K lossless raw at a 1.7x crop, audio, dual pixel AF while recording, EF lenses through an adapter. Risks: one tester, an unofficial fork, rare crashes documented by the author, no 1x3 mode, no full-width 4K, no free FPS override (high frame rate raw only through Canon's 100 and 119.88 fps mode, with dropped frames, and not yet in a downloadable build). Verdict: a good companion to a 5D3, not a replacement.
2. **A feature film in raw without depending on a fork: keep the 5D3 and add a Pocket 6K EF (EUR 774 to 1,039).** Native 6K BRAW, EF mount, no hacking. Super 35 rather than full frame. Verdict: the honest benchmark; for a shoot that must not fail, native raw at the same price beats any experimental body.
3. **The biggest bet: EOS R8 (EUR 1,019 to 1,099).** Nothing installable yet. The code already reads the sensor 1:1 at 6192 px wide in 4K UHD mode, which would make it the first true successor to the 5D3 if a public way to enable Magic Lantern appears. Canon signs its firmware updates, and any boot method can be closed by an update. Verdict: buy it only if you would use an R8 without Magic Lantern.
4. **Cheapest full frame with official raw coming: 6D Mark II (EUR 394 to 639).** Single UHS-I SD slot, no 4K in stock firmware, real raw figures unpublished. Verdict: likely below the 5D3 for raw. Not a priority.
5. **A cheap, rugged B camera: 7D Mark II (EUR 319 to 569).** Fastest card writes in the Magic Lantern family and the full module set in the dev tree, raw not yet released, APS-C. Verdict: worth it once the release ships, not before.

## Biggest possible unlocks (speculative where marked)

| Rank | Body | Unlock | Evidence | Chance of an installable build within 12 months (estimate) |
|---|---|---|---|---|
| 1 | EOS R8 | full-sensor 6K raw | `src/raw.c`, branch `digic-x-is-happening` of bilalfakhouri/magiclantern_simplified (13 Nov 2026); demo video (6 Nov 2026) | 25% for a public build, 10% for reliable full-width 6K |
| 2 | EOS R | 4K lossless raw | public fork and test notes (29 to 30 Nov 2026) | 60% for a fork stable across bodies; 15% for wider than the 1.7x crop |
| 3 | EOS M6 Mark II | APS-C 32 MP raw on DIGIC 8 | official status update, 26 Oct 2026: "almost, but not quite, works for raw video"; MLV App now identifies the body and carries its colour matrices (commit "Canon EOS M6 Mark II added", 3 Dec 2026, demonstrated in the code, not yet in a release: the latest is 1.16); menu work continues in the main repository (issue #336, 3 Dec 2026, sub-menus open with the Info key) | 35% |
| 4 | 7D Mark II | 14-bit raw with crop modes on CF above 200 MB/s | official dev tree module list; forum, 26 Oct 2026 | 50% |
| 5 | 6D Mark II | first official full-frame raw on DIGIC 7 | forum, 27 and 29 Nov 2026 (Discord report, unverified) | 70% |
| 6 | 5D Mark IV | 4K full-frame raw | none for raw; UI port in progress | 10% |

Sources for the EOS M6 Mark II row, read 3 Dec 2026: https://github.com/ilia3101/MLV-App/commit/84acdbe075 (file `src/mlv/camid/camera_id.c`) and https://github.com/reticulatedpines/magiclantern_simplified/issues/336.

![Chance of an installable raw build within 12 months, six Canon bodies](schemas/10-unlock-chances.svg)

## Second pass, same night: R vs RP, R5, Pocket 6K, heat

### EOS R or EOS RP, assuming Magic Lantern raw reaches both

The EOS R today, because it is the only one of the two with raw video you can install. Correction (30 Nov 2026, evening): an earlier version of this section said the RP has a UHS-I slot, after the DPReview review of 2 April 2019. Canon's own specification pages say "1x SD/SDHC/SDXC and UHS-II" (https://www.canon-europe.com/cameras/eos-rp/specifications/ and https://www.canon.co.uk/cameras/eos-rp/specifications/, page copies of 25 Nov and 15 Aug 2026). The manufacturer page wins, so the card is no longer what separates the two. The RP's real write speed in camera has not been measured by anyone I could find. On the R the fork's author measures 150 to 180 MiB/s on a V90 card, and 4K lossless 10-bit needs 75 to 105 MiB/s depending on the scene.

What still separates them: the RP's sensor readout is very slow (about 1/8 s in silent shutter, DPReview), which means strong rolling shutter and probably caps the frame rate of any full-width raw mode; nothing is installable on the RP yet (one open pull request, #329, 21 Nov 2026, makes memory remapping work, a step before any raw work); and the RP uses the small LP-E17 battery. Both bodies are DIGIC 8, so the EOS R fork is the closest starting point for an RP port. Hypothesis, not demonstrated: an RP port could reach EOS R-like modes (4K lossless at a crop, full-width 1080p to 2.3K), with more rolling shutter. Full-width 4K to 6K raw on an RP is not supported by any evidence today.

| | EOS R | EOS RP |
|---|---|---|
| Used, MPB France | EUR 659 to 769 | EUR 374 to 494 |
| Sensor | 30 MP | 26 MP |
| Card | SD UHS-II | SD UHS-II (Canon spec; corrected 30 Nov, was UHS-I) |
| Stock 4K crop | about 1.7x | 1.6 to 1.76x depending on the review |
| Sensor readout | faster | very slow, about 1/8 s in silent shutter (DPReview): strong rolling shutter |
| Battery | LP-E6N (same as the 5D3) | LP-E17, 250 shots CIPA |
| Clean HDMI | 4K 4:2:2 8 or 10-bit, "external monitor only without information display" (Canon spec) | not re-checked |
| Magic Lantern raw | works today (fork) | nothing installable |

The RP is still a good light stills body and a streaming camera (full-width 1080p with dual pixel AF), with raw video as a bonus if it comes.

### Bodies without 4K

6D Mark II: no 4K except time-lapse, dual pixel AF in live view, no sensor stabilisation, digital IS only (Canon Europe spec). 7D Mark II: the Canon spec page no longer loads; no 4K, dual pixel AF, no sensor stabilisation, from memory and not re-checked.

### EOS R5 against a Blackmagic Pocket 6K (manufacturer specs)

| | Pocket 6K Pro (G2 same, without ND) | EOS R5 |
|---|---|---|
| Sensor | Super 35, 23.1 x 13 mm | full frame, 36 x 24 mm |
| Internal raw | Blackmagic RAW 6144x3456 up to 50 fps | 12-bit RAW 8192x4320 up to 29.97 fps, full width |
| Slow motion | 2.8K up to 120 fps in BRAW | 4K up to 120 fps, H.265 10-bit, no sound |
| Anamorphic | 6:5 mode, 3728x3104 | none |
| Video AF | no tracking AF in the spec, a focus button | Dual Pixel CMOS AF II with eye detection |
| Sensor stabilisation | none in the spec | up to 8 stops |
| ND filters | built in on the Pro (2, 4, 6 stops) | none |
| Clip length | no limit in the spec | 29 min 59 s |
| Media | CFast, SD UHS-II, USB-C SSD | CFexpress, SD |
| Stills | frame from the video sensor, about 21 MP | 45 MP, 20 fps, 14-bit raw |
| Mount | EF | RF, EF via adapter |
| Software | DaVinci Resolve Studio licence included | |
| Used, MPB France | G2 EUR 979 to 1,189; Pro EUR 1,249 to 1,609; original 6K EF EUR 774 to 1,039 (page copies of 18 to 25 Nov) | EUR 1,379 to 2,109 (78 units, page copy of 28 Nov) |

R5 heat, from Canon's own documents: 8K RAW records about 20 minutes at 23 C from a cold start, about 45 minutes with "Auto power off temp: High" (firmware 1.6 or later, the body and card get very hot); after a cut-out, 10 minutes of rest give about 3 minutes of recording, 20 minutes give about 8. 4K 30p full width is not heat-limited. EOS R8: about 30 minutes of 4K 59.94p without heat limit at 23 C, no heat limit in other modes, clips up to 2 hours (Canon Europe spec).

### If I had to pick one, Pareto

The EOS R at about EUR 700: Magic Lantern raw today, full-frame stills, dual pixel AF, clean HDMI for streaming, the 5D3's battery, UHS-II. What it lacks (sensor stabilisation, full-width 4K, 8K) costs about EUR 1,000 more with an R5, which is the poor trade. The 5D3 keeps the full-width 1x3. Two things would change the pick: Magic Lantern raw becoming installable on the R8, which then moves ahead at about EUR 1,050; or a shoot that needs stabilisation and native raw, for which renting an R5 makes more sense than buying one.

## Not verified

Real raw resolution, frame rate and card speed on the 6D Mark II and 7D Mark II; in-camera card speed on the R8; the boot method used for the R8 demonstration; eBay prices; R5 recording heat in real conditions; clean HDMI on the RP; EOS Webcam Utility support for the R and RP. Manufacturer specs in the second pass come from Canon Europe and Blackmagic Design pages read the same night.

---

State checked on 6 December 2026. Text under [CC BY-NC-ND 4.0](LICENSE.md).

[Back to the README](README.md) · Companion: [Cheap raw bodies, phone raw, film emulation](Cheap-Bodies-Phones-Film-Emulation-2026-11-30.md)

By [Ismaël Joffroy Chandoutis](https://ismaeljoffroychandoutis.com).
