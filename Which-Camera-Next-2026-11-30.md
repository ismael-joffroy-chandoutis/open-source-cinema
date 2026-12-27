# Which camera next? Hypotheses, prices, Magic Lantern unlocks (30 Nov 2026)

[Back to the README](README.md) · Companion: [Cheap raw bodies, phone raw, film emulation](Cheap-Bodies-Phones-Film-Emulation-2026-11-30.md)

This section is a standalone summary for readers who shoot raw on a Canon 5D Mark III with Magic Lantern and wonder what to buy next. Every price is a used price on the date given, with its source. Statuses: **demonstrated** (someone recorded it, or the code does it), **announced** (a developer says it works on their bench, no public build), **speculative** (inference). Probabilities are personal estimates over twelve months, not facts.

<img src="which-camera-next.jpg" alt="A room where a chair stands at the wrong scale" width="100%">

## What changed this week

On 30 Nov 2026 at 00:51 (forum time), forum member mynamesriz posted in the "Canon EOS R / RP" thread (https://www.magiclantern.fm/forum/index.php?topic=22770.msg249196) a public fork that records raw video on the EOS R, the first downloadable build that records raw video on a DIGIC 8 body (unreleased builds had already recorded raw on the M50 and the M6 Mark II, which have downloadable builds of their own since December, see below): https://github.com/rizmarino/magiclantern-eosr (GPL-2.0, pre-release `eosr-v5.26`, firmware 1.8.0). Tested on one body with two cards. It records MLV 10/12/14-bit with audio and pre-record, and lossless raw up to 4K through Canon's own CRX encoder (clips that the official MLV App cannot read, see below). Tested clean: 4104x2168 lossless 10-bit 23.98p, 3840x2160 10-bit up to 29.97p, extended 4K readouts up to 4320x2430 at 23.98p, and a full-sensor-width 2256x1268 mode up to 14-bit 29.97p.

The author has kept working in the open since. The fork's documentation on branch `main` (commit f46302a, 16 Dec 2026, read 16 Dec 2026) lists as camera-verified on his body, so **demonstrated** on one camera: an open gate 3840x2560 (3:2) mode and a 4320x2168 wide mode, both lossless 10-bit at 23.98p; a live view that shows the whole 3:2 frame instead of a 16:9 crop of it, on the rear screen and, since version 5.96 (8 Dec 2026), in the EVF too (1096x720 with black bars left and right, following the eye sensor while recording, checked in the Open gate and Tall modes; the mode has to be started with the eye away from the EVF), while the wide frame is shown whole on the rear screen only; and lossless raw at high frame rates.

That last mode uses Canon's own 100 and 119.88 fps readout, at 2304x786, or taller at 2304x1106 (89.18 fps) and 2304x1290 (77.70 fps). Since version 5.103 (15 Dec 2026) it can record the raw clip alone, without the 720p H.264 clip that Canon's firmware used to write at the same time. The whole card speed then goes to raw, and Canon's limit of 7 min 29 s per clip no longer applies. The author's tests on a V90 card (PNY X-Pro 90) show the difference: at 119.88 fps in 10-bit, five clips of 1 min to 2 min 21 s keep 99.8 to 99.9 percent of their frames, and the two taller sizes keep 99.9 percent on clips of up to 66 s; with Canon's clip running alongside, a 12 s take in 12-bit keeps 77 percent. A detailed scene in 12-bit at 119.88 fps still exceeds what the card can write and keeps 94 percent. The limits: no sound, no autofocus, raw that starts 2.5 to 3 s after the button is pressed, and taller sizes that are NTSC only and must be chosen before the first high frame rate take after power-on. At the default 2304x786 each pixel combines about five sensor pixels, according to the author's noise test, and the picture has to be stretched vertically by 5/3 in post.

Since version 5.119 (18 Dec 2026) the fork also has a Fast readout option for 4K at 23.98p. Canon's 4K readout carries the dual pixel AF data with each sensor line; with that data switched off, each line is read faster, so the frame is read faster and rolling shutter drops by about 12 percent. The author measured it on the sensor during recorded lossless clips on his camera, in every frame that offers it: 31.2 ms down to 27.0 ms for each frame in 3840x2160, 34.9 to 30.5 ms in the 16:9 frame (4104x2312), 37.0 to 32.2 ms in the 3840x2560 open gate and 38.9 to 33.8 ms in the Tall frame (4104x2648), with no extra dropped frames. Measured on the picture, the slant of fast pans drops by 12.6 percent (https://github.com/rizmarino/magiclantern-eosr, docs/eos-r/raw-video.md, commit 3442dbb, 19 Dec 2026, read 20 Dec 2026): **demonstrated** on one camera. The cost is autofocus: without its data Canon's AF cannot work, so the option is active only with the lens on manual focus, and it is not offered in the Wide modes. A shorter line froze the camera in the author's tests, so this is the fastest readout the fork offers.

![Time to read one frame on the EOS R fork, with Canon's normal 4K line and with Fast readout](schemas/14-eos-r-fast-readout-dec-2026.svg)

These features exist in the source only: the latest downloadable build is still `eosr-v5.26` (29 Nov 2026), so trying them means building the fork yourself. Not available: dual ISO, a free FPS override, full-sensor-width 4K (every 4K mode stays at the ~1.7x crop). The author keeps it as a separate fork outside the official project and asks that its bugs be reported to him, not to the core developers.

Compared with a 5D3 in 5.7K 1x3, the EOS R gives up field of view: its 4K modes read a 1.7x crop window, so a 35 mm lens frames like a 60 mm, while the 5D3 1x3 mode covers the full sensor width. In exchange the EOS R reads 4K pixel for pixel (no desqueeze), keeps dual pixel AF while recording and has a usable live view. The extended 4K modes run only at 23.98p in 10-bit lossless. Since versions 5.121 to 5.124 (19 and 20 Dec 2026), Magic Lantern's zebras, peaking and histograms work in them too, but in every raw mode they now pause while a clip records and come back after it: in the author's test, a Tall clip recorded with them drawing kept 182 of its 364 frames, and with the pause a Tall clip kept 379 of 380 frames and a 16:9 clip 222 of 222 (commit messages of v5.122 and v5.123, and docs/eos-r/known-limitations.md at commit b875acc, 20 Dec 2026, which lists the change as camera-tested). Pre-record clips have no audio, and many clips lose one to three frames at the start.

Lossless clips show as pink and green static in the official MLV App, because it does not decode Canon's CRX compression. Since 24 Dec 2026 there are two ways around this on Windows, both downloadable. The author's converter, `crx2mlv`, now has a window where clips or a whole card can be dropped; it writes ordinary uncompressed MLV files, two to six times larger, at about 30 frames per second in 4K on a Ryzen 5 5600X (https://github.com/rizmarino/magiclantern-eosr/releases/tag/crx2mlv-win-v1.0). His own build of MLV App opens the lossless clips directly, with slower playback: about 7 frames per second at 3840x2160 on a 4-core laptop processor (https://github.com/rizmarino/MLV-App/releases/tag/eosr-crx-build1). He checked every frame of four camera clips against the converter, and DNG export gives identical pixels; ProRes and H.264 export are not tested yet. **Demonstrated** by the author, both release pages read 25 Dec 2026. It is not an official MLV App release, and he says he will propose the change to that project. On macOS and Linux the route is still the Python converter in the fork's source, which the author has tested on Linux only.

## Canon RF bodies for raw, Log and streaming (read 8 Dec 2026)

A second question came up while ranking successors: for vlog, streaming, photo and most video, does a 5D3 owner need raw at all? Canon's own Canon Log 3 in 10-bit 4:2:2 H.265 writes about 21 MB/s in 4K 25p (170 Mbit/s, IPB) on the R8, R6, R6 Mark II, R7 and R5, against about 145 MB/s for 5D3 raw and 325 MB/s for the R5's 8K raw. Where Magic Lantern still matters on the RF mount is raw on SD cards in bodies that Canon sells without raw.

![Data rate each recording mode needs, against what each card guarantees, 8 Dec 2026](schemas/13-data-rates-and-cards-dec-2026.svg)

| Body | Used, MPB France (date read) | Sensor-shift IS | Canon Log, internal 10-bit | H.265 4K 25p | Raw | Magic Lantern, 8 Dec 2026 | What Magic Lantern could add (speculative) |
|---|---|---|---|---|---|---|---|
| R100 | EUR 339 to 379 (7 Dec) | no | no, 8-bit | no | no | the loader does not run autoexec.bin in two dozen builds (charpapa, Discord, 23 Nov) | nothing near-term |
| R50 | EUR 549 to 604 (7 Dec) | no | no; 10-bit only in HDR PQ | 170 Mbit/s in HDR PQ only | no | no access, "maybe locked" (W. Schulz, 12 Nov) | nothing near-term |
| R50 V | EUR 534 to 544 (7 Dec) | no | C-Log 3, 4:2:2 | 135 Mbit/s (XF-HEVC S) | no | no ROM dump (27 Nov) | nothing near-term |
| RP | EUR 434 to 509 (25 Nov) | no | no, 8-bit | no (H.264, 4K 25p) | no | announced: CRX branch (sombree, 15 Nov); DIGIC 8 code expected to carry over (names_are_hard, 3 Dec) | cropped raw, as on the EOS R |
| EOS R | EUR 589 to 794 (29 Nov) | no | C-Log 1, 8-bit internal (10-bit over HDMI) | no (H.264) | no | **installable fork**: 4K lossless 10-bit at a 1.7x crop (rizmarino) | raw of 3K to 4K compressed on SD (150 to 180 MiB/s, fork author); not the crop, not IS |
| R10 | EUR 754 to 804 (7 Dec) | no | no; 10-bit only in HDR PQ | 170 Mbit/s in HDR PQ | no | access methods closed by a Canon firmware update (W. Schulz, 19 Oct) | nothing near-term |
| R6 | EUR 854 to 1,219 (3 Dec) | yes | C-Log 1 and 3, 4:2:2 | 170 Mbit/s | no | **installable unofficial build**: open gate 4096x2736 or 3840x2880 HEVC 10-bit 4:2:2, true 24.00p, desqueeze, Canon RAW (.CRM, lossy CRX) with sound up to 5496x3656, the whole sensor, and gyroscope data for Gyroflow (simoneluconi, v0.5.13, 26 Dec) | raw confirmed by other owners, and longer 50p takes |
| R8 | EUR 999 to 1,099 (3 Dec) | no | C-Log 3, 4:2:2 | 170 Mbit/s | no | 6K 14-bit raw on the bench, about 220 MB/s to SD (Bilal, 8 Nov and 6 Dec); no public way to enable Magic Lantern on DIGIC X second generation | the largest prospect: raw of 2.5K to 4K on SD (SpikeReid's target, 21 Nov), if access goes public |
| R7 | EUR 1,009 to 1,139 (7 Dec) | yes | C-Log 3, 4:2:2 | 170 Mbit/s | no | "we cannot offer a way to make it happen" (W. Schulz, 27 Nov) | nothing near-term |
| R6 Mark II | EUR 1,019 to 1,569 (7 Dec) | yes | C-Log 3, 4:2:2 | 170 Mbit/s | 6K over HDMI to an Atomos Ninja V+ (Canon spec) | "a difficult target" (names_are_hard, 17 Nov), no public access | nothing near-term |
| R5 | EUR 1,379 to 2,049 (7 Dec) | yes | C-Log 1 and 3, 4:2:2 | 170 Mbit/s | 8K 12-bit on CFexpress B, 2,600 Mbit/s | easy access, no second-generation lock (W. Schulz, 30 Nov); a basic build runs for one owner, code not published (1 Dec) | little for raw, already native |
| R5 C | EUR 1,819 to 2,129 (7 Dec) | no (electronic IS) | C-Log 3 | up to 540 Mbit/s | Cinema RAW Light 12-bit on CFexpress B | open gate asked about, nothing done (27 Nov) | open gate |
| R6 Mark III, R5 Mark II | EUR 2,529 to 2,609 and 3,389 to 3,699 (7 Dec) | yes | C-Log 3 | not read | 7K (R6 III, CFexpress only) and 8K | no confirmed access method (29 Oct, R5 Mark II) | none needed for raw |

Sources: Log, bit depth, bitrates, card types and IS from the canon.fr specification pages, read 8 Dec 2026 (R6 from Canon UK and Canon North Africa pages, same official text). Magic Lantern status from the Discord history above and the forum. The 1.7x crop of the EOS R and the RP's 4K crop come from Magic Lantern testing, not from Canon.

### Cards: what they cost and what they guarantee

New prices found on 8 Dec 2026 (lowest offer, retailer or comparison site in brackets):

| Card | Write speed announced | 256 GB | 512 GB |
|---|---|---|---|
| SanDisk Extreme Pro SD UHS-I, V30 | 140 MB/s | from EUR 72.99 (idealo) | from EUR 155.33 (idealo) |
| Kingston Canvas React Plus SD UHS-II, V60 | 150 MB/s | from EUR 139.99 (idealo, 3 Dec data) | from EUR 259 (idealo) |
| SanDisk Extreme Pro SD UHS-II, V90 | 300 MB/s | from EUR 363.99 (idealo) | from EUR 452.99 (idealo) |
| Angelbird AV Pro SD MK2 UHS-II, V90 | 260 MB/s sustained | EUR 453.68 (TRM) | from EUR 599 (leDénicheur) |
| SanDisk Extreme Pro CFexpress B | 1,400 MB/s | EUR 369.90 (MN Photo) | from EUR 399.90 (leDénicheur, MN Photo) |

Two points follow. A V30 card (30 MB/s guaranteed) is enough for Canon Log 3 in 4K 25p, a V60 for 4K 50p: these cost three to five times less per gigabyte than V90 or CFexpress. And at equal capacity a fast V90 SD card now costs as much as a CFexpress B card, or more, for a fraction of the speed: Magic Lantern raw on SD does not save money on cards. The saving is elsewhere: a used body at about EUR 1,000 instead of EUR 1,400 to 2,000, and less data to store (raw of 3K to 4K at about 220 MB/s against 325 MB/s for 8K). The V90 class only guarantees 90 MB/s; raw at 145 to 220 MB/s needs a card that sustains more, to be checked on each body.

### EOSHD, 25 Dec 2026

Andrew Reid's Canon work now has a name, Magic Llama. On 16 Dec 2026 he renamed the EOSHD forum thread on his R8 work "Magic Llama for Canon - EOS R5, R8, 1D C official topic" (https://www.eoshd.com/comments/topic/90641-a-little-something-ive-been-working-on-for-eos-r8/, two pages, read 16 Dec 2026) and wrote that progress on the R5, R8 and 1D C will be posted there, with the G7 X Mark II, the EOS M and the IXUS compacts with a CCD sensor also on his list. He gives no feature, no date and no price, and there is no file to download: **announced**. The thread also shows a film emulation app and GPU rendering demos on the R5. What he has released so far is for Panasonic: "Magic Lumix" has been on sale for the S9 since 10 Dec 2026, closed source, with a paid one-off license. A post of 15 Dec 2026 in its thread says that the EOS R5 and R8 are "nearly ready" for a Canon version, without a date or a list of features (https://www.eoshd.com/comments/topic/90652-magic-lumix-panasonic-s9-s5-ii-gx80-officially-hacked/, page 25, read 16 Dec 2026). For the R8 that means two possible routes: Bilal Fakhouri's, open and inside Magic Lantern, and Andrew Reid's, likely paid. The second has no public commitment behind it: on 26 Dec he wrote that he is considering custom work for a small, invited group of professionals instead of low-priced public downloads, and on 27 Dec he confirmed that Magic Lumix continues, without mentioning the Canon version (same thread, pages 33 and 34, read 27 Dec 2026). On the 1D C, for which no firmware update file is available to the public, so that the usual route through a modified update is closed, his bootflag unlocker app (one click sets the flag that lets the camera start code from the card) worked on 16 Dec 2026. On 24 Dec he reported the first working 5K recording on it: Motion JPEG from 98 percent of the sensor width, in a narrow 3:1 frame, with no dropped frames, a correct live view and a rolling shutter he measures at 24 ms. He is aiming next for 5120x2032 (2.5:1) and thinks the sensor too slow for 5K in 16:9 or 3:2. This is compressed video, not raw, and he has published neither a clip nor a file: **announced**. He expects the much cheaper 1D X to be the same camera inside, which nobody has tested yet: **speculative**. The EOS R50 V, which he floated on 18 Dec as a possible internal raw "pocket cinema camera", reached him on 23 Dec, with no work shown on it so far: **speculative** too, and the Magic Lantern side had no ROM dump of it on 27 Nov 2026. He confirmed on 25 Dec that he will publish his Canon unlock tool, without its source code and without a date (EOSHD forum, "Canon and Sony hacks - progress update", https://www.eoshd.com/comments/topic/90671-canon-and-sony-hacks-progress-update/, posts of 16 to 25 Dec 2026, read 25 Dec 2026).

## The whole Discord history, 2020 to 6 Dec 2026 (read 7 Dec 2026)

I went back over the Magic Lantern Discord from its first messages (January 2020) to 6 Dec 2026 with 42 keyword searches, one per body and per key term (5d3, 6d2, 7d2, 80d, 200d, m50, m6ii, digic 8, digic x, crx, uhs-ii, mlv_lite, crop_rec and others), plus the full read of 24 Nov to 6 Dec described below: 19,293 distinct messages. Limit: Discord search does not run two-character terms, so "r8", "rp" or "r6" alone were searched as "eos r8", "eos rp", "eos r6"; messages that name a body only in that short form, or name no body, are missed. This is not a read of every message on the server.

![Used price and raw status, fifteen Canon bodies, 25 Dec 2026](schemas/12-price-vs-raw-status-dec-2026.svg)

What it changes, each point corrected in the sections below:

- **EOS M6 Mark II (EUR 434 to 634 used, 16 bodies, MPB France, read 7 Dec 2026, https://www.mpb.com/fr-fr/produit/canon-eos-m6-ii).** The most advanced DIGIC 8 body in the official tree: the lead developer reports raw recording (1 Dec 2026) and 50 fps raw (4 Dec 2026); velvet_fog recorded 3480x1480 12-bit continuously on a UHS-II card (28 Sep 2026); W. Schulz benchmarks its card interface at about 225 MB/s (21 Sep 2026). The official project has released nothing, but Bilal Fakhouri published a raw build for it on 24 Dec 2026 (next section).
- **7D Mark II.** Raw is recorded, not only announced: 1832x1032 14-bit at 23.976 fps and 3616x1312 10-bit in 5x (NAVY, 4 and 8 Nov 2026). Still no build.
- **5D Mark III.** About 145 MB/s with CF and SD written together, about 80 MB/s on SD alone (W. Schulz, since January 2024). No other body under EUR 500 records more today.
- **200D.** SD about 80 MB/s and 1920x818 14-bit for 15 minutes, on the official build; 1x3 readout (horizontal binning, line skipping), which W. Schulz says does not match the 5D3's 3x3 binning (21 Nov 2026).
- **EOS RP, M50 Mark II, 5D Mark IV.** Code or porting work, no raw shown.

## What the Magic Lantern Discord adds (24 Nov to 6 Dec 2026)

Most of the development talk has moved from the forum to the project's Discord server (the forum moderators say so themselves, 4 and 5 Dec 2026). I read every message posted there between 24 Nov and 6 Dec 2026 (about 3,900 across all public channels and the per-camera threads that show up in search), plus every message mentioning the M50 since the server opened (about 2,300). Discord messages are not linkable without an account, so each claim below names its author and date. Everything here is one person on one camera unless said otherwise.

![Raw data rates reported between 24 Nov and 6 Dec 2026, against the UHS-I SD ceiling](schemas/11-raw-data-rates-dec-2026.svg)

### Canon EOS M50, M50 Mark II and M6 Mark II

The M50 is the cheapest DIGIC 8 body (EUR 194 to 344 used at MPB France on 6 Dec 2026, https://www.mpb.com/fr-fr/produit/canon-eos-m50), with the same sensor generation and the same CRX hardware encoder as the EOS R.

- **Raw builds you can download.** On 24 Dec 2026 Bilal Fakhouri published raw video builds for the M50 (firmware 1.1.0) and the M6 Mark II (firmware 1.1.1): https://github.com/bilalfakhouri/magiclantern_simplified/releases/tag/digic8-m50-m6ii-raw-video, read 25 Dec 2026. They record uncompressed MLV in 14, 12 or 10-bit with sound, through Canon's own recording path (48 kHz, 16-bit stereo on the M50). They also fix the random crash that DIGIC 8 bodies had long suffered from: Magic Lantern printed a warning on the stack of a Canon task that had almost no room left. He calls both cameras "very stable" and says he filled a card without a crash: **demonstrated** by the author, no report from another owner found yet. The release gives no list of sizes and frame rates, and there is no lossless compression, so the card sets the limit. On the M50 that means about 84 MB/s (see below), while 1080p at 24 fps needs about 87 MB/s in 14-bit and, by calculation, 62 MB/s in 10-bit.
- **An earlier M50 build.** nlantz79 put experimental M50 builds online on 11 Dec 2026, marked as pre-release: https://github.com/nlantz79/magiclantern_simplified/releases/tag/m50-progress-2026-12-06, read 25 Dec 2026. The notes give the only tested sizes published for this body: 10-bit 2096x900 at 23.96 fps, about 61.5 MB/s, and 12-bit 2096x648 at 24 fps, both without a dropped frame. A second build compresses a single frozen frame without loss through Canon's CRX encoder, to 41 percent of its size; recording that way is not working yet.
- **Official state.** The official tree has an `M50.110` platform (firmware 1.1.0): menus, overlays, ROM backup, no raw, no build on the download page. The official FAQ still lists the M50, M50 Mark II, M6 Mark II and M200 as "not ported by ML team yet" (https://wiki.magiclantern.fm/faq). The lead developer's next DIGIC 8 target is the M6 Mark II (EDMAC copy working on it, Discord, 1 Dec 2026), not the M50. On the same server he reports that the M6 Mark II records raw video (1 Dec 2026) and that 50 fps raw works on it (4 Dec 2026); the official project has released nothing for either body.
- **Where that code comes from.** Bilal Fakhouri's branch `M50_rawvideo` added mlv_lite raw on the M50 (31 Aug 2025), then 10 and 12-bit (10 Aug 2026), then a repeated-frame fix (27 Aug 2026) and sound (14 Dec 2026): https://github.com/bilalfakhouri/magiclantern_simplified/commits/M50_rawvideo, read 16 Dec 2026. The branch behind the release, `digic-8-area`, carries the same work over to the M6 Mark II, sound included (commits of 24 Dec 2026). The 10/12-bit method serves every DIGIC 8 body (forum topic 27436). None of this is in the official project, whose lead developer asks people not to build random branches (forum topic 23296, 15 Aug 2026).
- **Canon's CRX encoder, driven from Magic Lantern.** On 26 Nov 2026 actually_i_fly encoded a frame through the M50's hardware CRX encoder from Magic Lantern code. His numbers: the M50's SD interface tops out at about 84 MB/s whatever the card; 1080p 24 fps 14-bit uncompressed weighs about 87 MB/s and does not record for long; through CRX lossless the same stream drops to about 35 MB/s, at 2 to 3 ms per frame. The encoder is new hardware, absent from the original EOS M, and does not use EDMAC. He has a private reference book of the M50 internals and has not published code.
- **4K on the M50.** Adlerkampf reports 4K 24 fps 12-bit recording through CRX at 10 to 20 ms per frame, C-RAW 50 to 80 percent smaller than lossless, and SD writes of about 140 MB/s by clocking the card interface about 40 percent above the UHS-I specification, with a stated risk of corrupting the card (Discord, 27 Nov 2026). The repository he linked that day, github.com/Adlerkampf/MagicLanternM50, returned "not found" on 6 Dec 2026. Nothing installable.
- **M50 Mark II.** Same sensor, minor board redesign, different firmware (W. Schulz, Discord, 28 Nov 2026); M50 code does not run on it (official issue #228, 26 Sep 2025). Marc Zipper is trying to get dual pixel AF in 4K through Canon Basic scripts and temporary memory patches; on 29 Nov 2026 the AF mode switched but focus did not work. Speculative. One member boots Canon's firmware on the Mark II through autoexec.bin with two-way UART logging (matescb, Discord, 18 Jul 2026), an early porting step with no raw.

| | EOS M | EOS M50 | EOS M50 Mark II | EOS R | 5D Mark III |
|---|---|---|---|---|---|
| Processor | DIGIC 5 | DIGIC 8 | DIGIC 8 | DIGIC 8 | DIGIC 5+ |
| Sensor | APS-C 18 MP | APS-C 24 MP | APS-C 24 MP | full frame 30 MP | full frame 22 MP |
| Card | SD | SD UHS-I | SD UHS-I | SD UHS-II | CF + SD |
| Card ceiling for raw | about 40 MB/s, more with SD overclocking (not re-checked) | about 84 MB/s (measured, see above) | not measured | 150 to 180 MiB/s (fork author) | about 80 MB/s SD, more on CF |
| Magic Lantern raw | official, mature (crop modes) | unofficial builds, uncompressed 10/12/14-bit with sound (24 Dec 2026) | none | public fork | official, mature |
| Used, MPB France | not re-checked | EUR 194 to 344 (6 Dec) | EUR 329 to 429 (6 Dec) | EUR 659 to 769 (30 Nov) | EUR 264 to 524 (30 Nov) |

My reading: the M50 is now the cheapest DIGIC 8 body with raw video you can install, at EUR 194 to 344. Its slow card interface keeps it around 2K in 10-bit until CRX compression works during recording. The M6 Mark II costs about twice as much and has the faster card interface, so it has more room for wide uncompressed raw. The builds have been tested by their authors only: wait for other owners' reports before buying a body for them. Avoid the M50 Mark II for Magic Lantern.

### Other bodies

- **80D.** alesi6643 reports 14-bit lossless through Canon's encoder at 2000x1082, 48 to 63 MB/s depending on ISO, and 2096x1130 at about 58 MB/s, plus a 5x crop at 4192x1168 (Discord, 4 Dec 2026). He shares no build, and the lead developer will set aside DIGIC 6 raw code until his own fix for all DIGIC 6 bodies lands (same day). Announced.
- **7D Mark II.** NAVY records raw with an experimental build on firmware 1.1.2: 1832x1032 14-bit at 23.976 fps, two 30-second clips (Discord, 4 Nov 2026), then native 5x at 3616x1312 10-bit and 24.00 fps (8 Nov 2026). He also spreads compression across the body's two DIGIC 6 chips and plays back 5K raw in camera at 24 to 26 fps (Discord, 30 Nov and 1 Dec 2026). heder measures an 8 MB copy at about 380 MB/s through the second chip, against about 200 MB/s on the main one (forum, 4 Dec 2026). Demonstrated on one developer's body, unreleased.
- **EOS R6.** A downloadable unofficial build for firmware 1.9.0 (https://github.com/simoneluconi/magiclantern-eosr, GPL-2.0, release v0.5.13 of 26 Dec 2026, read 27 Dec): open gate 4096x2736 (3:2) or 3840x2880 (4:3) in HEVC 10-bit 4:2:2 with Canon Log, true 24.00p, anamorphic desqueeze, shutter angle, and since v0.3.0 (9 Dec 2026) Canon RAW movies (.CRM, Canon's lossy CRX encoder) with sound, built on LucianParaian's R6 raw recorder (https://github.com/LucianParaian/magiclantern-r6-raw, GPL-2.0). Frame sizes run from 3840x2160 to 5496x3656, which is the whole 3:2 sensor and needs both the "5.5K 3:2 open gate" raw format and the open gate module turned on; 5496x2904 covers the full width in 17:9. These two largest sizes, in the source since 20 Dec, record at 23.98p and 25p only and need about 150 MB/s: the author's takes of 60 seconds at 25p held on a fast UHS-II card. At the default 4352x2448, 23.98p and 25p need about 65 MB/s and run on; 50p and 59.94p fill a buffer of about 2 GB, about 30 seconds on a V60 card. Premiere Pro opens the files as Cinema RAW Light. Since v0.4.0 (13 Dec 2026) an experimental module saves the gyroscope, the accelerometer and the focal length beside each clip, 1,000 samples a second, for stabilisation in Gyroflow 1.7 or later; the author tested it on 4K UHD and open gate 3:2 clips with the camera's stabilisers off, and the guide does not mention raw clips. Version 0.5.12 fixed a fault present in all earlier ones, where the Magic Lantern menu could stop opening after long use and many mode changes. Version 0.5.13, the same day, shows on the screen that a raw take is recording, with its time, and gives the raw frame size and rate in the menu; the author rechecked raw takes of 10 to 20 seconds at 23.98p, 25p and 4K 50p, and in 5496x3656, without a lost frame. Demonstrated by its author on one camera, "don't use it yet for work that matters" (release notes). Other owners use the build and report faults: the faint horizontal lines in open gate were removed in v0.3.2, the viewfinder freeze of v0.4.0 is solved according to the owner who reported it (22 Dec), and the freeze when the open gate module is used in automatic exposure is gone in v0.5.13 according to the owner who reported it (27 Dec). Still open: changing the sharpness setting freezes the recording screen in v0.5.12 and v0.5.13, by one owner's report (GitHub issues 7 and 9, read 26 Dec 2026, and 17 and 19, read 27 Dec). Another owner reports 65 minutes of continuous open gate 4K at 29.97p, in the compressed format, on a modified copy of v0.5.12 (issue 18, 26 Dec). None of them has published a raw clip there. LucianParaian's own build (release 1.41 of 9 Dec 2026) records sound, 50p and 59.94p too, and its files open in DaVinci Resolve as Canon RAW. simoneluconi reports dropped frames at 59.94p with Movie Servo AF on; LucianParaian answers that his own build holds 59.94p with Servo AF, face and eye detection on until the buffer fills (forum, R5 / R6 topic, 10 Dec 2026, cached copy of 11 Dec).
- **EOS 1300D (Rebel T6).** shadowlab published a port for firmware 1.1.0 that continues critix's work (https://github.com/shadowlab/magiclantern_1300D, GPL-2.0, automatic builds, latest 10 Dec 2026, README read 11 Dec 2026): 10-bit raw video with mlv_lite, continuous at 960x408 and 29.97 fps; 14-bit or 1280-wide modes stop after a few seconds, the cards tested writing 17 to 22 MB/s; a 3x3 720p crop_rec mode at 40 fps; dual ISO for photos and raw video; silent DNG pictures; a card benchmark offered at first start that greys out the raw settings the card cannot sustain. Demonstrated on the author's single camera; firmware 1.2.0 not supported (forum, 1300D topic, 10 Dec 2026, cached copy of 11 Dec).
- **EOS R8.** Bilal Fakhouri published his DIGIC X branch with uncompressed raw on 7 Nov 2026 and waits for a UHS-II card before pushing the CRX code, wants sound and a reliable CRX decoder first, and measures about 220 MB/s of uncompressed raw writes (Discord, 30 Nov and 6 Dec 2026). There is still no public way to enable Magic Lantern on DIGIC X second-generation bodies (R8, R6 Mark II).
- **5D Mark III.** Crop Mor3 (ozcancelik): a tester on firmware 1.1.3 reports that the 1x1 modes record but the 1x3 modes crash shortly after start-up (forum, 5 Dec 2026). Version 0.5.0 (10 Dec 2026) fixed a freeze of the 1x3 modes in 25p, without saying whether it was the same fault; the author now lists firmware 1.1.3 and 1.2.3 as both verified on real cameras. Version 0.6.0 (25 Dec 2026, https://github.com/ozcancelik/crop_mor3/releases/tag/v0.6.0, read 26 Dec 2026) adds a taller full-width 5.7K at 24p, 5760x2268 after desqueeze, and an optional MJPEG .MOV recording with sound in that mode, at half the horizontal detail of the raw clip. Both are demonstrated by the author, on an SD card with an overclocked bus. Lead developer: the 5D3 writes "a little more than 80" MB/s to SD when configured correctly (Discord, 4 Dec 2026). With CF and SD written together it records up to about 145 MB/s (W. Schulz, Discord, repeated since 4 Jan 2024).
- **5D Mark IV.** At least five owners posted about porting work in 2026 (Alextricity, corebee, Merlin Pinpin and Thomas J Wilson on Discord, one more on the forum asking for a boot-flag tool on 4 Dec 2026), several with language models; corebee stopped in Sep 2026 after learning the project's policy on such code. Nothing recorded.

### Infrastructure and cards

The lead developer moved lossless (LJ92) compression into the core and reworks EDMAC "so I can add in Digic 8 support" (Discord, 26 Nov 2026; branch `edmac_cleanup`). On 3 Dec 2026 he found that mlv_lite holds a resource lock longer than needed, a likely cause of hard locks on modern bodies. The qemu emulator now lives in its own repository (https://github.com/reticulatedpines/qemu-eos). Card warning: recent SanDisk 128 GB cards (CID revisions 8.6 and 8.7, made 2025 and 2026) stop the 6D and 70D from starting when the Magic Lantern boot flag is set; the bootloader waits forever for the card (forum and Discord, 5 and 6 Dec 2026). Older cards and other brands are not affected so far.

### What the Discord changes in this page

The forum gave announcements; the Discord gives numbers, and they are mostly card numbers. On every UHS-I body (M50, 80D, 6D Mark II, 200D) raw width is set by the SD ceiling of 60 to 85 MB/s, and the bodies that get past it do so mostly through Canon's own encoders (CRX on DIGIC 8, the CR2 encoder on DIGIC 6 and 7), and on the 200D and M50 also by running the SD interface above its rated clock, not through faster cards. That makes the 5D3 on CF still the widest cheap full-frame raw. Above it, raw wider than 4K needs a UHS-II slot and CRX: the EOS R6 now records it at 5496 pixels wide (see above), and the EOS R and R8 are the other Canon bodies where it is a real prospect.

## Status and price per body (used, 30 Nov 2026)

| Body | MPB France used range | Magic Lantern status | Max raw shown | Status |
|---|---|---|---|---|
| 5D Mark III (reference) | EUR 264 to 524 | mature, active work | 5.7K 1x3 anamorphic, 3.5K crop | demonstrated |
| EOS R | EUR 659 to 769 | public fork, one tester | 4320x2430 lossless 10-bit 23.98p (1.7x crop); in the source after the `eosr-v5.26` build, 3840x2560 open gate at 23.98p, 2304x786 lossless at 119.88 fps and 2304x1290 at 77.70 fps | demonstrated |
| EOS RP | EUR 374 to 494 | nothing installable; RP MMU work in PR #329 (21 Nov 2026); a raw branch with CRX lossless and lossy, 10/12/14-bit (sombree, `raw_vidx_RP`, 15 Nov 2026), no result shown | none | announced |
| EOS R8 | EUR 1,019 to 1,099 (33 units, page copy of 29 Nov) | prototype; no public way to enable it | 2008x664 shown on video (6 Nov 2026); code reads 6192x3496 1:1 in 4K UHD mode (13 Nov 2026) | announced |
| EOS R6 | EUR 854 to 1,219 (3 Dec 2026) | two unofficial builds to download, firmware 1.9.0 only (simoneluconi, v0.5.13, 26 Dec 2026; LucianParaian, 1.41, 9 Dec 2026) | 5496x3656 (whole sensor) and 5496x2904 at 25p, 12-bit lossy CRX with sound, 60-second takes at about 150 MB/s (simoneluconi) | demonstrated, one camera per build |
| 6D Mark II | EUR 394 to 639 | official build boots and shows the menu only; a community build adds raw video (charlie-schomp, v137, 28 Nov 2026, downloadable zip, firmware 1.1.1, tested on one camera) | 2048x856 12-bit lossless at 59.94p, about 58 MB/s; 1:1 crop up to 3072 wide (author's README) | demonstrated, one camera |
| 7D Mark II | EUR 319 to 569 | raw working on the lead developer's bench, unreleased; a community developer compresses frames on the second DIGIC 6 (Discord, 30 Nov 2026) | recorded: 1832x1032 14-bit 23.976p and 3616x1312 10-bit in 5x (NAVY, Discord, 4 and 8 Nov 2026); 4096x2200 12-bit lossless passed a test, not a recording (30 Nov 2026) | demonstrated, unreleased |
| 5D Mark IV | EUR 489 to 919 | UI port only, unstable | none | speculative |
| 200D | EUR 264 to 369 | official, raw works but quirky, SD about 80 MB/s (lead developer, Discord, 21 Nov 2026); lead developer: no new build in 2026, a release in 2027 (Discord, 1 Dec 2026) | 1920x818 14-bit at 23.98p for 15 minutes (forum topic 27316, 7 Sep 2025) | demonstrated, fragile |
| EOS M50 | EUR 194 to 344 (MPB France, 6 Dec 2026) | official tree: menus only, no raw; unofficial raw builds to download, by nlantz79 (11 Dec 2026) and by Bilal Fakhouri, with sound (24 Dec 2026) | 2096x900 10-bit at 23.96 fps, uncompressed, about 61.5 MB/s (nlantz79) | demonstrated by each author |
| EOS M6 Mark II | EUR 434 to 634 (MPB France, 7 Dec 2026) | official port in progress, unreleased; unofficial raw build to download, with sound (Bilal Fakhouri, 24 Dec 2026) | 3480x1480 12-bit continuous (velvet_fog, Discord, 28 Sep 2026); no sizes given for the released build | demonstrated by the author |
| EOS M50 Mark II | EUR 329 to 429 (MPB France, 6 Dec 2026) | early port by one member (boot and UART logging, 18 Jul 2026); different firmware from the M50 | none | speculative |
| Blackmagic Pocket 6K EF | EUR 774 to 1,039 | native BRAW | 6144x3456 | native |
| Sigma fp | EUR 834 to 1,119 | native CinemaDNG; fpSup, loaded from the SD card on firmware 5.02, adds open gate formats, lossless CinemaDNG and gyroscope data (test builds, see [Cheap raw bodies](Cheap-Bodies-Phones-Film-Emulation-2026-11-30.md)) | with fpSup: 3008x2000 3:2 up to 100 fps (2x2 binning), 3456x2304 and 3840x2560 3:2 up to 29.97p; 12-bit 3008x2000 lossless recorded to a V60 SD card by an owner (EOSHD forum, 21 Nov 2026; author's guides read 9 Dec 2026) | native; open gate demonstrated |

Price sources, all read on 30 Nov 2026: MPB France product pages (https://www.mpb.com/fr-fr/produit/canon-eos-r and the matching pages for each body). Asking prices on Leboncoin the same night: EOS R EUR 650 to 800, EOS RP EUR 420 to 680, EOS R8 EUR 980 to 1,150, 6D Mark II EUR 350 to 700 (https://www.leboncoin.fr/recherche?text=canon%20eos%20r%20boitier%20nu and equivalents).

## Hypotheses, ranked by value for money

1. **Raw on a modern body today: EOS R (EUR 659 to 769).** 4K lossless raw at a 1.7x crop, audio, dual pixel AF while recording, EF lenses through an adapter. Risks: one tester, an unofficial fork, rare crashes documented by the author, no 1x3 mode, no full-width 4K, no free FPS override (high frame rate raw only through Canon's 100 and 119.88 fps mode, silent and without autofocus, and not yet in a downloadable build). Verdict: a good companion to a 5D3, not a replacement.
2. **A feature film in raw without depending on a fork: keep the 5D3 and add a Pocket 6K EF (EUR 774 to 1,039).** Native 6K BRAW, EF mount, no hacking. Super 35 rather than full frame. Verdict: the honest benchmark; for a shoot that must not fail, native raw at the same price beats any experimental body.
3. **The biggest bet: EOS R8 (EUR 1,019 to 1,099).** Nothing installable yet. The code already reads the sensor 1:1 at 6192 px wide in 4K UHD mode, which would make it the first true successor to the 5D3 if a public way to enable Magic Lantern appears. Canon signs its firmware updates, and any boot method can be closed by an update. Verdict: buy it only if you would use an R8 without Magic Lantern.
4. **Cheapest full frame with raw today: 6D Mark II (EUR 394 to 639).** Correction (6 Dec 2026): an earlier version said its raw figures were unpublished. A community build now records 2048x856 12-bit lossless at 59.94p at about 58 MB/s, tested by its author on one camera (https://github.com/charlie-schomp/ML-Canon6DmkII, v137, 28 Nov 2026). Single UHS-I SD slot, no 4K in stock firmware, nothing wider than 2048 outside the 1:1 crop. Verdict: still below the 5D3 for raw width, now usable for a 2K film on a budget.
5. **A cheap, rugged B camera: 7D Mark II (EUR 319 to 569).** Fastest card writes in the Magic Lantern family and the full module set in the dev tree, raw not yet released, APS-C. Verdict: worth it once the release ships, not before.

## Biggest possible unlocks (speculative where marked)

The M6 Mark II stays in this table for reference but is no longer a bet: it was given 50 percent on 7 Dec 2026, and an installable build came out on 24 Dec.

| Rank | Body | Unlock | Evidence | Chance of an installable build within 12 months (estimate) |
|---|---|---|---|---|
| 1 | EOS R8 | full-sensor 6K raw | `src/raw.c`, branch `digic-x-is-happening` of bilalfakhouri/magiclantern_simplified (13 Nov 2026); demo video (6 Nov 2026) | 25% for a public build, 10% for reliable full-width 6K |
| 2 | EOS R | 4K lossless raw | public fork and test notes (29 to 30 Nov 2026) | 60% for a fork stable across bodies; 15% for wider than the 1.7x crop |
| 3 | EOS M6 Mark II | APS-C 32 MP raw on DIGIC 8 | unofficial build with uncompressed 10/12/14-bit raw and sound (Bilal Fakhouri, 24 Dec 2026); in the official project, raw recording on the lead developer's camera (Discord, 1 Dec 2026), at 50 fps too (4 Dec 2026), unreleased; a community member reports lossless and lossy raw in an unpublished build (27 Oct 2026); MLV App identifies the body and carries its colour matrices in its source (commit of 3 Dec 2026), not yet in a release: the latest is 1.16 | done: installable since 24 Dec 2026 |
| 4 | 7D Mark II | 14-bit raw with crop modes on CF above 200 MB/s | official dev tree module list; forum, 26 Oct 2026 | 50% |
| 5 | 6D Mark II | full-frame raw on DIGIC 7 | community build v137 records 2K lossless (28 Nov 2026); official build menus only | 70% for an official build; the community build is already installable |
| 6 | 5D Mark IV | 4K full-frame raw | none for raw; UI port in progress | 10% |

Sources for the EOS M6 Mark II row: https://github.com/bilalfakhouri/magiclantern_simplified/releases/tag/digic8-m50-m6ii-raw-video, read 25 Dec 2026; https://github.com/ilia3101/MLV-App/commit/84acdbe075 (file `src/mlv/camid/camera_id.c`), read 3 Dec 2026.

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

The EOS R at about EUR 700: Magic Lantern raw today, full-frame stills, dual pixel AF, clean HDMI for streaming, the 5D3's battery, UHS-II. What it lacks (sensor stabilisation, full-width 4K, 8K) costs about EUR 1,000 more with an R5, which is the poor trade. The R6 sits in between, from EUR 854: it has the stabilisation, and an experimental build records raw from its whole sensor, tested by its author on one camera. The 5D3 keeps the full-width 1x3. Two things would change the pick: Magic Lantern raw becoming installable on the R8, which then moves ahead at about EUR 1,050; or a shoot that needs stabilisation and native raw, for which renting an R5 makes more sense than buying one.

## Not verified

Raw recording on the 7D Mark II outside one developer's bench; the 6D Mark II figures (author's README, not tested by me); which sizes and frame rates the 24 Dec builds hold on the M50 and the M6 Mark II; in-camera card speed on the R8; the boot method used for the R8 demonstration; eBay prices; R5 recording heat in real conditions; clean HDMI on the RP; EOS Webcam Utility support for the R and RP. Manufacturer specs in the second pass come from Canon Europe and Blackmagic Design pages read the same night.

---

State checked on 27 December 2026. Text under [CC BY-NC-ND 4.0](LICENSE.md).

[Back to the README](README.md) · Companion: [Cheap raw bodies, phone raw, film emulation](Cheap-Bodies-Phones-Film-Emulation-2026-11-30.md)

By [Ismaël Joffroy Chandoutis](https://ismaeljoffroychandoutis.com).
