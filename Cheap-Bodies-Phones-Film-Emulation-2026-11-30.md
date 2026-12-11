# Cheap raw bodies, phone raw, film emulation: notes of 30 Nov 2026

[Back to the README](README.md) · Companion: [Which camera next?](Which-Camera-Next-2026-11-30.md)

Companion to [Which camera next?](Which-Camera-Next-2026-11-30.md). Same rules: every fact carries its source and the date it was read; **demonstrated** means someone recorded it or the code does it, **speculative** means inference. Nothing here was tested on a camera yet.

<img src="cheap-bodies.jpg" alt="A desk with an old computer at night" width="100%">

## 1. The EUR 350 raw body: what holds and what does not

The idea: buy a cheap Canon mirrorless body and let Magic Lantern unlock raw video in every mode, as the 5D Mark III did ten years ago.

| Body | Used, MPB France | Processor | Card (Canon spec) | Magic Lantern today | Status |
|---|---|---|---|---|---|
| EOS RP | EUR 374 to 494 | DIGIC 8 | SD UHS-II | platform folder `RP.160` in the official repo; open pull request #329 (21 Nov 2026) for memory remapping; no raw video | speculative |
| EOS R | EUR 659 to 769 | DIGIC 8 | SD UHS-II | public fork records 4K lossless at a ~1.7x crop | demonstrated |
| EOS R50 | not checked | DIGIC X, APS-C | SD UHS-I | no platform folder in the official repo, nor in the R8 development branch | nothing |
| EOS R8 | EUR 1,019 to 1,099 | DIGIC X | SD UHS-II | development branch `digic-x-is-happening` (Bilal Fakhouri): 1080p30 14-bit raw recorded continuously, 6K for about one second; raw compression in progress | in development |
| EOS R6 | EUR 854 to 1,199 | DIGIC X | | raw video recorded in camera since 30 Nov 2026; two downloadable builds for firmware 1.9.0, one with sound since 9 Dec 2026 (see the table below) | installable raw builds, each tested on one camera |
| EOS R5 | EUR 1,379 to 2,109 | DIGIC X | | platform folder `R5.152` in the official repo; no public raw video | early port |

Sources: Canon Europe and Canon UK specification pages for the RP (copies of 25 Nov and 15 Aug 2026), Canon USA, UK and Europe pages for the R50 (UHS-I; one Canon Indonesia brochure of May 2026 says UHS-II, the majority of Canon pages say UHS-I). Platform folders: `gh api repos/reticulatedpines/magiclantern_simplified/contents/platform` and the same call on `bilalfakhouri/magiclantern_simplified` at ref `digic-x-is-happening`, read 30 Nov 2026. Prices: MPB France product pages, copies of 28 to 30 Nov 2026.

What holds:
- The RP has the same processor family as the EOS R, where raw video now works. The R fork is the natural starting point for a port.
- The RP's card slot is UHS-II according to Canon. An earlier note here said UHS-I, after a 2019 review; it has been corrected. The card is not the blocker it seemed.

What does not hold, today:
- Nothing is installable on the RP. The only open work is a memory-remapping pull request, a step before any raw recording.
- The RP's sensor reads out slowly (about 1/8 s in silent shutter, DPReview). Expect strong rolling shutter, and probably lower frame rates in full-width modes.
- No evidence supports full-width 4K to 6K raw on the RP. The best reasonable hope is what the EOS R does now: 4K lossless at a crop, full-width lower resolutions.
- The R50 is a different family (DIGIC X, APS-C, UHS-I) with no port started anywhere.

Data rates, computed, for orientation: a 4096x2160 frame at 10 bits is 11.1 MB, so 265 MB/s at 23.976 fps uncompressed. The EOS R fork measures 75 to 105 MiB/s for 4K lossless 10-bit depending on the scene. A 1920x1920 frame (the 5D3 5.7K 1x3 readout) at 10 bits is 4.6 MB, 110 MB/s uncompressed.

Verdict: the RP is the cheapest bet on Digic 8 raw, at about EUR 400. It is a bet on someone porting the EOS R fork, not a purchase that unlocks raw today. If the 5D Mark III already does what is needed, waiting costs nothing.

### If every body ends up recording raw: a speculation table

![Raw video status and used price, seven Canon bodies](schemas/07-raw-status-and-price.svg)

Working hypothesis: Magic Lantern-style raw video will eventually reach most Canon bodies. This table ranks the bodies that have public, active work today, by what is shown, who is working on it and what a used body costs. Columns marked "speculative" are inference, not evidence.

| Body | Used, MPB France | Raw today | Who is working on it | Speculative outcome |
|---|---|---|---|---|
| 5D Mark III | EUR 264 to 524 | **demonstrated**: up to 5.7K in 1x3 modes | ozcancelik (crop_mor3), Bilal Fakhouri's ported modes | already there; the reference the others are measured against |
| EOS RP | EUR 374 to 494 | none: pull request #329 (21 Nov 2026) is a step before any recording | coon42 | at best what the EOS R does: 4K at a crop, slow sensor readout |
| 5D Mark IV | EUR 489 to 919 (60 listed) | none: base port for firmware 1.3.3 only; the ROM dumper is refused on the current firmware 1.4.0 (issue #309) | Corebee_ (user interface only) | the hardware looks right: for its internal DCI 4K (4096x2160, up to 29.97p, Motion JPEG about 500 Mbps, 4:2:2 8-bit) the body already reads a 1:1 centre area of the sensor without pixel binning (1.64x crop horizontally, 1.74x as Canon states it), so a 4K raw crop like the EOS R's is the natural first target. The open question is the card: under Canon's firmware, continuous writes measure about 112 MB/s on the fastest CF cards and about 79 MB/s on SD (UHS-I only), against about 265 MB/s for uncompressed 10-bit 4K at 24p, so lossless compression (the EOS R runs at roughly 75 to 105 MiB/s) looks necessary; but the 7D Mark II, another DIGIC 6 body with a CF slot, "already does > 200 MByte/s in benchmark" under Magic Lantern, so the real ceiling is unknown. No raw work on this body yet: the base port did not boot reliably in September ("higher risk than average", names_are_hard), and DIGIC 6 raw waits on the official developers' EDMAC rework, in progress in October 2026. Only bodies still on firmware 1.3.3 can be ported today |
| EOS R | EUR 659 to 769 | **demonstrated**: 4K lossless 10-bit at about 1.7x crop, up to 4320x2430, and in the source after the downloadable build a 3840x2560 open gate (3:2) at 23.98p and lossless raw at 100 and 119.88 fps (2304x786, some frames dropped); that build is still `eosr-v5.26` of 29 Nov 2026 | Riz (rizmarino) | already there; raw or 10-bit 4:2:2 over HDMI is in the author's backlog (forum, 2 Dec 2026), not shown |
| EOS R6 | EUR 854 to 1,199 | **demonstrated, one camera per build**: 12-bit Canon CRX (the camera's lossy C-RAW encoder) written as .CRM files that DaVinci Resolve opens as Canon RAW; frames from 3840x2160 up to 5496x1920 and 4352x2448, crop 1.00x to 1.43x; 23.98p and 25p continuous at about 65 to 75 MB/s on the card in slot 2; firmware 1.9.0 only. simoneluconi's build adds sound and 50p or 59.94p into a buffer of about 2 GB, about 30 seconds on a V60 card (v0.3.0, 9 Dec 2026) | AndrewPoison (Magic Lantern port for firmware 1.9.0, October 2026), LucianParaian (raw recorder; downloadable since 1 Dec 2026 from the Google Drive folder linked in the forum topic, with a user guide and the full source, then on GitHub as `magiclantern-r6-raw` on 9 Dec; R6 Mark I only, R5 not supported; the author advises a spare card first), simoneluconi (his R6 build with open gate HEVC took over Lucian's recorder in v0.3.0; v0.3.2 of 11 Dec 2026 on GitHub) | the closest to a full-width raw body today: near full sensor width, in-body stabilisation, the 5D Mark III's battery family, sound now in one build; still to be confirmed by other owners |
| EOS R8 | EUR 1,019 to 1,099 | **in development**: 1080p30 14-bit continuous at about 80 MB/s; 6K for about one second until compression works. Andrew Reid (EOSHD forum, read 3 Dec 2026): on DIGIC X bodies his build now installs with no firmware update, a file on the SD card and one button press; he expects to release a 6K mod for the R8 "next week"; no release and no price in his R8 forum thread as of 11 Dec 2026 | Bilal Fakhouri; Andrew Reid (EOSHD) | the strongest bet: two active developers, 6K expected once compression works |
| EOS R5 | EUR 1,379 to 2,109 | custom code runs (Andrew Reid: 3D rendering, film emulation app); no raw shown. Same SD card install as the R8 (28 Nov 2026); raw and XPAN modes announced for the R5, R6 and R8 "when the features are ready and tested" | Andrew Reid | Bilal expects the R8 compression to be "probably same" as on the R5 |

Sources: Magic Lantern forum, topic "Canon EOS R5 / R6" (topic 24827): AndrewPoison, 12 Oct 2026; LucianParaian, "RAW video for the original EOS R6", 30 Nov 2026, and his reply of 1 Dec 2026, read 3 Dec 2026; topic "Canon EOS R / RP", mynamesriz, 2 Dec 2026; the fork's `docs/eos-r/4k-frame-height.md` and `docs/eos-r/raw-video.md` at commit 1d6b89b (5 Dec 2026), read 6 Dec 2026; topics "Crop Mor3" (3 Dec 2026) and "SAF/KizData Focus Pixel Tables" (2 and 10 Dec 2026, the latter from a cached copy of 11 Dec), ozcancelik; R6 builds: https://github.com/simoneluconi/magiclantern-eosr (release notes of v0.3.0 to v0.3.2, 9 to 11 Dec 2026) and https://github.com/LucianParaian/magiclantern-r6-raw, read 11 Dec 2026. Bilal Fakhouri on r/canon, about 16 Nov 2026 (copy of 26 Nov), and his video "Canon R8 runs Magic Lantern and records RAW video!" (6 Nov 2026); Andrew Reid, "Raw video coming to the Canon EOS R8", EOSHD, 20 Nov 2026, and the EOSHD forum topic "A little something I've been working on for EOS R8..."; Magic Lantern forum, 5D Mark IV topic, messages of 4 Mar and 7 May 2026 by names_are_hard ("The problem for this cam is dev time, not hardware"); `gh api` on the official repository and on Bilal's branch, 30 Nov 2026. 5D Mark IV video and cards: Canon Central and North Africa specification page (copy of 13 Nov 2026), Canon U.S.A. article "Video Features in the EOS 5D Mark IV" (25 Aug 2016), Imaging Resource technical review (crop measured horizontally), Camera Memory Speed in-camera tests of 139 cards (26 Jan 2017); Magic Lantern forum, topic 26814, status update by names_are_hard and reply by Walter Schulz, 26 Oct 2026; 5D Mark IV topic, message of 3 Sep 2026. Prices: MPB France product pages, read or copied 26 to 30 Nov 2026.

Reading: the 5D Mark IV has the right hardware and no raw work of its own yet. The lead developer says so himself: dev time, not hardware; the prerequisite for DIGIC 6 (the EDMAC rework) is being done by the official team, which makes it a credible long bet, about a year out, behind the R8. In the same price range the 5D Mark III already records raw, and the active developers work on DIGIC 8 and DIGIC X, not DIGIC 6. Anyone buying one as a bet should look for a body still on firmware 1.3.3. Ranked as bets, updated 11 Dec 2026: the R6 moves first, because its raw video records in camera at close to full sensor width, from two downloadable builds, one of them with sound, while the R8 has no installable build yet; R8 second; then the RP at about EUR 400. Each R6 build has been tested on its author's camera only: wait for reports from other owners before buying on it.

### Live streaming: 5D Mark IV, EOS R, EOS R8

![Streaming from the 5D Mark IV, EOS R and EOS R8](schemas/08-streaming-outputs.svg)

Two ways to stream from these bodies: clean HDMI into a capture device (then OBS or a hardware switcher), or USB straight into the computer.

| Body | Clean HDMI output (Canon spec) | USB streaming |
|---|---|---|
| 5D Mark IV | Full HD only, uncompressed YCbCr 4:2:2, 8-bit; no 4K over HDMI although it records 4K internally | EOS Webcam Utility (Canon software); not a standard UVC webcam |
| EOS R | 4K UHD up to 29.97p, uncompressed YCbCr 4:2:2, 8-bit or 10-bit; Full HD 4:2:2 8-bit up to 59.94p; mini HDMI (Type C) | EOS Webcam Utility; not a standard UVC webcam |
| EOS R8 | 4K UHD up to 59.94p, uncompressed YCbCr 4:2:0 8-bit, or 4:2:2 10-bit with Canon Log 3 or HDR PQ; micro HDMI (Type D) | **standard UVC webcam** over USB-C (USB 3.2 Gen 2): plug and play, no Canon software needed; EOS Webcam Utility also supported |

Sources: Canon Central and North Africa specification page for the 5D Mark IV; Canon Europe specification pages for the EOS R (copy of 27 Nov 2026) and the EOS R8 (copy of 14 Nov 2026); Canon U.S.A. and Canon Europe EOS Webcam Utility compatibility lists, read 30 Nov 2026 (the R8 carries the "USB/UVC connection available" note; the EOS R and 5D Mark IV do not).

For any of them: disable auto power off and run from mains power (dummy battery), as Canon's own clean HDMI guide says, or the body switches off mid-stream.

Reading: the 5D Mark IV is not the easier streaming body. Over HDMI it stops at 8-bit Full HD, where the EOS R gives 10-bit 4K. Over USB the two are equal, both tied to Canon's software. The R8 is the simplest: a plain UVC webcam over USB, and 10-bit 4K at up to 60p over HDMI.

## 2. Raw video on phones, and what ozcancelik built

Phone raw video comes in three containers: MotionCam's `.mcraw`, Apple ProRes RAW, and MLV, which one iPhone app records (CinemaKit, see the correction below; this line said until 3 Dec 2026 that no phone app records MLV):
- **MotionCam Pro** (Mirsad Makalic): raw video on Android, and on iPhone since 2026 (App Store, USD 29.99, iOS 18+; https://motioncamapp.com/, read 30 Nov 2026). The early Android app was open source (DIYPhotography, 3 Dec 2021); the current Pro app is a paid app.
- **RAW Cam** (Lead the way, Zagreb): iPhone, open-gate CinemaDNG and `.mcraw` (CineD, 20 Jul 2026). One App Store reviewer reports that MLV App shows a black frame on its files while MotionCam Tools works.
- **MLV App** reads `.mcraw` as well as MLV (Epic Tutorials guide, 3 Jul 2026).

ozcancelik (Özcan Çelik), GitHub inventory read on 30 Nov 2026 (`gh api users/ozcancelik/repos`):

| Repo | What it does | License | Activity | Good | Weak or risky |
|---|---|---|---|---|---|
| [CineFS](https://github.com/ozcancelik/CineFS) | Mounts MLV, MotionCam `.mcraw` and (experimental) `.braw` as virtual CinemaDNG folders for Resolve, Premiere, After Effects. macOS (built-in NFS client, no macFUSE) and Windows (WinFsp) | Apache-2.0 | created 18 Nov 2026, v0.2.0 on 22 Nov, v0.3.0 on 1 Dec 2026 (player: frame export to PNG or TIFF, selectable log output in DaVinci Intermediate, Canon Log 3, S-Log3 or LogC3, slow-motion conform) | LJ92 frames passed through without decoding; dual ISO, hot pixels and vertical stripes repaired per clip; focus-pixel maps; the only tool that mounts MLV and phone raw in one app; signed macOS build | v0.x, twelve days old; `.braw` colour approximate by the author's own note; unsigned Windows build |
| [crop_mor3](https://github.com/ozcancelik/crop_mor3) | Port of Bilal Fakhouri's EOS M crop modes to the 5D Mark III: 1:1 up to 3.5K, 1x3 up to 5.7K, 3x3 up to 60p; rewritten `mlv_play`; smaller LJ92 lossless files through its own Huffman tables | GPL-2.0 | created 25 Nov 2026; v0.5.0 on 10 Dec 2026: live view of the recorded width in 2.3K, 3.1K and 3.5K, fixes for the `Err 70` at the end of a take in those modes and for the freeze of the 1x3 modes in 25p, a Huffman table that adapts during the take (experimental) | live view of what is recorded in every mode (3.5K shows about 93% of the width, 5.4K about 93% of the height); smaller lossless files at 12-bit (author: -15 to -25%, and about -5% more with the adaptive table on one moving clip) | the author's own warning: register values found with an AI model, "not independently verified", tested only on his bodies, on an overclocked SD card; CF cards and long takes not tested |
| research, EOS M (forum, 1 to 10 Dec 2026) | Focus pixels removed in camera before lossless compression: the camera's own focus-pixel tables found in RAM. The image processor's own defect correction, fed with his table, cleans 720p, 2.5K and 1280p on every frame at no CPU cost (10 Dec); the other modes keep a CPU fix, which records 3x3 738p clean at up to 57 fps | | not released | removes a post-production step on EOS M-family bodies | the hardware path does not start on modes wider than 2592 or in 1x3 and 3x3, where the author is stuck; EOS M only |
| other repos | Turkish speech recognition and text-to-speech in the browser, web forms | | | not raw video | |

Correction of 3 Dec 2026: the phone app exists, outside his public repositories. **CinemaKit** (App Store, developer Ozcan Celik, version 1.1.0 of 30 Oct 2026) records MLV, CinemaDNG or its own CKRAW format from the iPhone's Bayer sensor data, 8, 10 or 12-bit, lossless compression on MLV and CinemaDNG (the default since 1.1.0), open gate modes up to 4K, with a built-in MLV player, a grading panel, gyro data for Gyroflow and Wi-Fi offload. Seven-day free trial with clips limited to seven seconds, then a one-time purchase; an Android version and a free browser companion, CinemaKit Studio, exist too. Its player is documented for MLV takes recorded by CinemaKit; whether it opens a Canon MLV from a 5D Mark III is not stated.

Other raw recorders on a recent iPhone, read the same day: Apple's Final Cut Camera 2.0 (free) and Blackmagic Camera (free) record Apple ProRes RAW on the iPhone 17 Pro and Pro Max, to an external SSD only; RAW Cam records `.mcraw` (see above); srRAW (CinemaDNG) lists the iPhone 15 Pro and 16 Pro only, and an App Store review of April 2026 says it does not run on the 17 Pro Max.

Sources: App Store pages of CinemaKit, RAW Cam and srRAW, cinemakit.app, Apple Newsroom (9 Sep 2025) and Apple Support "About Apple ProRes on iPhone" (10 Nov 2026), read 3 Dec 2026.

### Recording formats on an iPhone, model by model (read 3 Dec 2026)

What one minute weighs on an iPhone 17 Pro Max, 4K or full sensor, 30 fps:

![One minute on an iPhone 17 Pro Max, by recording format](schemas/09-iphone-formats.svg)


| Format | One minute | On a 2 TB SSD | White balance and ISO after the shot | Where it records | Source |
|---|---|---|---|---|---|
| HEVC, 4K | more than 175 MB | about 190 h | no | internal | Apple |
| ProRes 422 HQ, 4K | more than 6.6 GB | about 5 h | no | internal at 4K30, external SSD at 4K60 and 4K120 | Apple |
| ProRes RAW, Open Gate | more than 10 GB | about 3 h 20 | yes | external SSD only | Apple |
| ProRes RAW HQ, Open Gate | more than 15 GB | about 2 h 13 | yes | external SSD only | Apple |
| MLV lossless, Open Gate (CinemaKit) | about 17 GB, calculated | about 1 h 55 | yes | internal or SSD | calculation |
| CinemaDNG 12-bit, uncompressed | about 34.5 GB, calculated | about 58 min | yes | internal or SSD | calculation |
| CKRAW (CinemaKit) | not published | | yes | internal or SSD | |

Apple figures: Final Cut Camera user guide, "Set the video format", read 3 Dec 2026. CinemaDNG: 4224 x 3024 photosites x 12 bits x 30 fps. MLV lossless: about half of that, from CinemaKit's own statement that lossless compression roughly halves file size. Neither is a measurement. CKRAW plays only in CinemaKit and CinemaKit Studio, so keep MLV as the original.

Which iPhone records what:

| iPhone | ProRes | ProRes RAW | Third-party raw | Port |
|---|---|---|---|---|
| 12 Pro | no | no | RAW Cam, with limits (user report) | Lightning, USB 2 |
| 13 Pro, 14 Pro | internal 4K30 (1080p30 on 128 GB) | no | RAW Cam | Lightning, USB 2 |
| 15 Pro | internal 4K30, SSD 4K60 | no | RAW Cam, srRAW | USB-C, 10 Gb/s |
| 16 Pro | internal 4K30, SSD 4K120 | no | RAW Cam, srRAW | USB-C, 10 Gb/s |
| 17 Pro, 17 Pro Max | internal 4K30, SSD 4K120 | SSD, Open Gate up to 60 fps, 17:9 up to 120 fps | CinemaKit (model not named), RAW Cam | USB-C, 10 Gb/s |
| 18 Pro, 18 Pro Max | as the 17 Pro | as the 17 Pro | not documented | USB-C, 10 Gb/s |
| non-Pro, 13 to 17, Air, 16e, 17e | no | no | RAW Cam from the iPhone 13, freezes reported on base models; CinemaKit lists no models | USB 2 (Lightning before the 15) |

Sources: Apple Support "About Apple ProRes on iPhone" (10 Nov 2026), Final Cut Camera user guide, CineD on RAW Cam (20 Jul 2026), App Store pages, read 3 Dec 2026.

Reading: third-party apps read the sensor themselves, so they get around two of Apple's limits. A non-Pro iPhone has no ProRes at all, yet RAW Cam records raw on it. A Pro needs an SSD for ProRes RAW, yet CinemaKit records MLV to internal storage. The limit then becomes storage. By calculation, MLV lossless at 1080p, 12-bit, 24 fps is about 2.2 GB a minute (37 MB/s): it fits internal storage, and possibly an SSD on a USB 2 port. Open Gate does not. Whether a given model holds the frame rate without dropped frames is not published by any of these apps, and only a test answers it.

### Beyond Canon: Panasonic, Sony and Sigma (read 3 to 11 Dec 2026)

The same kind of card-loaded code now runs on other brands. Magic Lumix (Panasonic) and Alfa Mod (Sony) come from one developer, Andrew Reid (EOSHD), who keeps the Magic Lumix code closed (forum, 7 Dec); the GH7 unlocker comes from a second developer, kajeagentspi, and its code is public; the Sigma fp L mod comes from a third, gueipul, and the tools for the original Sigma fp (fpSup) from a fourth, bei, whose lossless and gyroscope code the fp L mod reuses with permission. Nothing below was tested here.

| Body | What is shown | How it installs | Status |
|---|---|---|---|
| Panasonic S9 (Magic Lumix) | released 10 Dec 2026: 6K XPAN in 10-bit at 24 to 30p (free version) and 48p (paid); full-frame 3K 120p with audio in 10-bit H.265, 2.35:1, read with 3x3 binning rather than downsampled from 6K (paid). Not released: full-frame 3K raw, 10-bit or 12-bit, lossless compression to SD (shown 24 Nov) | a USB installer for macOS 15 or later (Apple Silicon) or Windows 10/11 (beta), S9 firmware 2.1, in two modes. The safe mode writes nothing to the firmware: the code stays in RAM and survives the on/off switch because the S9 keeps its RAM alive in sleep; pulling the battery returns the camera to stock, and the USB step is then needed again. The Pro mode makes a small change to the firmware so that the camera loads Magic Lumix from the SD card by itself, even after a battery pull; with the card out, the camera behaves as stock | **demonstrated** by the author; version 0.4.2 is in the hands of its first users, who confirm that it installs (10 Dec). Two reports from that first day: 3K 120p files that one user reads as Full HD, where the author answers that the mode is full-frame 3K and only the on-screen icons are wrong; and the free XPAN 24p recording a 3:2 open gate (5952x3968) instead of 5952x2320. A bug with continuous autofocus set to Mode 2 is being fixed. 3K raw and a mode that turns off sharpening and noise reduction are **announced** within one to two weeks. Price: USD 79.99 once for the Pro version, or the USD 30 Patreon tier. The author warns that code that writes to firmware carries a bricking risk, which applies to the Pro mode |
| Panasonic S5 II, G9 II, GX80, GM5 | the hack boots (S5 II shown in early December, G9 II on 6 Dec; GX80 and GM5 announced 9 to 19 Nov) | not released | no features released. All **announced**: the S9 features on the S5 II next, with more camera features on both after Christmas; 500 fps on the G9 II, in progress (10 Dec); work on the GX80 without a date; the first S5 and the S1H in early 2027 (9 Dec); the GH5 considered as a target (6 Dec) |
| Panasonic GH7 (gh7-unlocker) | in the published code: stabilisation that links body and lens (Sync IS) with Olympus and OM System lenses; faster video autofocus with non-Panasonic lenses, from 1,168 ms to 450 ms for a long focus pull on the Olympus 40-150 mm f/2.8 PRO, as measured by the author; new recording modes, 5.1K 3:2 (5088x3392) and 5.4K 16:9 (5376x3024) up to 59.94p, both 10-bit 4:2:0 H.265, added next to the stock modes, and five 4:3 open gate modes (3.3K, 4K and 5.8K, at 48p or 60p). No raw | a Python 3 script over USB (camera in service mode), run from macOS, Linux, Windows or Android (Termux); it patches RAM only and writes nothing to flash, EEPROM or NVRAM; the patches survive the on/off switch, and pulling the battery returns the camera to stock. Firmware 1.8 only, and the script now refuses any other camera or version | code published 5 Dec 2026 under MIT and largely rewritten on 11 Dec, the first Panasonic tool here whose source is public. Stabilisation and autofocus: **demonstrated** by the author on his GH7 with two Olympus lenses. Recording modes: in the code, no footage published, and off by default because, with all 15 installed, the stock 5.7K 60p could not be stopped once recording (a battery pull recovers the camera). No release. The optional autofocus model shipped with it is under CC BY-NC-SA 4.0 |
| Sony a1 (Alfa Mod) | the launcher runs (29 Nov) | an app installs a launcher over USB; it survives power cycles, and pulling the battery returns the camera to stock | no features yet; a7 IV, a7 III, a7S II and RX10 IV announced next |
| Sigma fp (fpSup) | five CinemaDNG formats added next to UHD and FHD: OG2K 2000x1334 3:2 (3x3 binning) and S16 2096x1238 (1:1 window, about 2.9x crop), both 23.98 to 100 fps; OG3K 3008x2000 3:2 (2x2 binning) up to 100 fps; OG3.5K 3456x2304 and OG4K 3840x2560 (full 1:1 readout, scaled in the camera) up to 29.97p. Lossless CinemaDNG with the camera's own hardware codec, which stock video never uses (a 3K 12-bit frame of 9.1 MB becomes about 3.2 MB); gyroscope data in every frame, read in Resolve by a modified Gyroflow plugin; raw monitoring with clipping and a flipped screen | `AutoRun.txt` and an `fpSup` folder on the SD card, built in the browser by picking tools (fpSup-Merge); the camera runs the script at power-on without asking, the tools load into memory and nothing is written to flash. To remove: put back the menu settings the tools added, delete the files, power off | test builds (Res-Custom v0.1.2test, Lossless v0.2.0test); firmware 5.02 only, not the fp L. **Demonstrated** by the author and by owners on the EOSHD forum: OG2K and S16 on a holiday shoot (30 Oct), OG3K 12-bit lossless to a V60 SD card and OG3.5K 12-bit to a V90 card (21 Nov). Uncompressed data rates at 12-bit 24p, from the author: OG2K 98 MB/s, S16 95, OG3K 219, OG3.5K 287, OG4K 354, against 94 MB/s measured on a UHS-II SD card and 390 on an external SSD; without lossless, OG3K and above need the SSD. Credits: the first open gate on the fp to Vitaly Li (FP3K), the S16, OG3.5K and OG4K formats to Jose Antonio Hurtado (El Cacharrista). No licence file at the root of the repository; the Gyroflow plugin is GPL-3.0 |
| Sigma fp L (TIPSYTIGER FPL CineMod v5.0) | Open Gate 3:2 at 3152x2110, full sensor width and height, 10 or 12-bit CinemaDNG; 4:3 2.8K, 1:1 2K and 6:5 2.5K; full-width 16:9, 21:9, 2:1, 1.85:1 and 2.39:1; 1.5x anamorphic cards for 3:2, 4:3, 1:1 and 6:5 with a desqueezed preview on the screen and HDMI; lossless CinemaDNG in 10 and 12-bit, which Resolve opens as normal CinemaDNG; gyroscope data for Gyroflow written beside the DNGs of every clip; a frame rate menu with 24, 25 and 48 fps and an open gate step-print at 8 and 6 fps, the shutter angle following the frame rate (release v5.0 of 8 Dec 2026) | two files on the SD card (`AutoRun.txt`, `FPX.BIN`), one card per format; the patch lives in RAM and nothing is flashed. The power switch is only a warm restart, which made v4.0 freeze at the second power-on; v5.0 writes every change back to stock at power-off, and removing the files returns the camera to stock | **demonstrated** on the author's camera; firmware 3.02 only, not the standard fp; the author's code is under MIT, the cards under GPL-3.0 because the lossless recorder, the gyroscope recorder and the power-off restore are ports of bei's fpSup. Lossless files are 35 to 50 percent smaller than uncompressed according to the author, so 12-bit at 24 or 25p fits on an SD card (tested in 6:5); 48 fps needs an SSD or 10-bit lossless on SD, and in 4:3, 12-bit lossless stops after a few seconds (v5.0 notes); above about 265 MB/s the camera stops the take |

Sources: EOSHD, "Mighty Panasonic S9 gets full frame 48fps in XPAN 6K mode with Magic Lumix hack" (19 Nov 2026, updated 24 Nov); EOSHD forum topics "Magic Lumix - Panasonic S9 and GX80 officially hacked" (pages 16 and 17 read again 5 Dec 2026, page 17 read again 6 Dec 2026, pages 18 and 19 read 7 Dec 2026, pages 19 and 20 read 11 Dec 2026), "Canon and Sony hacks - progress update" (28 Nov 2026) and "Sony a1 hack - Alfa Mod - it's working!" (29 Nov 2026), all read 3 Dec 2026. Install methods and risk levels: Andrew Reid, EOSHD article of 4 Dec 2026 on how safe camera hacks are, read 7 Dec 2026. Magic Lumix release: the Patreon posts of 8, 9 and 10 Dec 2026 (https://www.patreon.com/MagicLumix/posts/its-here-magic-177804577) and the store page (https://www.eoshd.com/shop/magic-lumix-pro-for-panasonic-s9-by-eoshd), copies of 10 Dec read 11 Dec 2026. GH7: https://github.com/kajeagentspi/gh7-unlocker, README, GUIDE and commit bf857a5 (11 Dec 2026) read 11 Dec 2026, first reported by 43rumors, "Panasonic GH7 power unlocked through hacking" (7 Dec 2026). Sigma fp L: https://github.com/gueipul/sigma-fp-l-opengate-cinemod, releases v3.0 (1 Dec 2026), v4.0 (6 Dec 2026) and v5.0 (8 Dec 2026), README read 6 Dec 2026, release notes read 9 Dec 2026, and the EOSHD forum topic "SIGMA fp L Open Gate 3:2, 4:3, 1:1 & 6:5 CinemaDNG Mod (TIPSYTIGER FPL CineMod v3.0)" (2 Dec 2026). Sigma fp: https://github.com/ijigen/fpSup (README read 9 Dec 2026) and its site https://ijigen.github.io/fpSup/ (guides for Res-Custom, Lossless and Gyro2, read 9 Dec 2026); EOSHD forum topic "fpSup Hacks for Sigma FP" (https://www.eoshd.com/comments/topic/90637-fpsup-hacks-for-sigma-fp/, 25 Oct to 9 Dec 2026, three pages read 9 Dec 2026).

Reading: for this repository, the point is the install method. Running new features from the card or from RAM, without flashing them into the firmware, is what made Magic Lantern safe to try on a 5D Mark III, and it now reaches DIGIC X Canons, Panasonic, Sony and both Sigma fp bodies. The methods are not equally light. The S9 in its safe mode, the GH7 tool and the two Sigma tools change nothing in the firmware; the fp runs a script from the card at power-on by design, so the Sigma tools need no setting changed either. Magic Lantern flips one setting (the bootflag) so that the camera runs the card at power-on, and the Magic Lumix author writes that cameras which do not run code at boot by themselves, Sony among them, need a small firmware change of the same kind. The Pro mode of the S9 makes that change by choice, to spare its owner the USB step after each battery pull. He ranks that kind of change about ten times riskier than the RAM-only method, and a custom firmware that flashes whole features riskier still (his own estimates, 0.1, 1 and 2 to 10 percent or more; article of 4 Dec). The two Sigma bodies are the only ones here whose files already fit the chain of this repository: they write CinemaDNG, lossless included, which DaVinci Resolve opens, and both now record gyroscope data that Gyroflow reads for stabilisation in post. The S9 raw will not fit that chain as it stands. Its author has chosen his own format, a 10-bit compressed raw with his own packing, rather than MLV or CinemaDNG, and says a Mac and PC app will unpack it, with OFX plugins for Resolve to avoid transcoding; CinemaDNG in camera "might be possible" (all **announced**, 6 and 7 Dec). The version released on 10 Dec has no raw. Until that app ships, no tool in the chain of this repository reads S9 raw. The GH7 tool records H.265 only, so it changes framing and frame rates, not the grading chain.

## 3. Film emulation: which open repository to build on

Read on 30 Nov 2026 with `gh api` (stars, last push, license). Measured: nothing yet. Every quality statement below comes from the projects' own documentation.

| Project | Approach | Host | License | Activity | Notes |
|---|---|---|---|---|---|
| [spektrafilm](https://github.com/andreavolpato/spektrafilm) (formerly agx-emulsion) | spectral model from manufacturer datasheets: exposure, development, print, scan | Python reference; Vulkan port in vkdt; LUT bridge in ART; OFX plugin by a third party | GPL-3.0 | 2,489 stars, v0.3.3 (6 Jun 2026), last push 14 Jul 2026 | the reference model the others build on |
| [Film-Juicer](https://github.com/oldandangry/Film-Juicer) | spektrafilm as a Resolve OFX plugin, 81 wavelengths, grain and diffusion per stage | Resolve, Windows and Linux, NVIDIA CUDA only | GPL-3.0 | v1.1.1 (25 Sep 2026), push 30 Nov 2026, 1 fork | does not run on a Mac |
| [spectral_film_lut](https://github.com/JanLohse/spectral_film_lut) | spectral pipeline from datasheets, exported as LUT files | Python GUI, any host that reads LUTs | MIT | 138 stars, v0.19.2 (25 Nov 2026) | runs on a Mac; a LUT cannot carry grain, halation or exposure-dependent behaviour |
| [Filmulator](https://github.com/CarVac/filmulator-gui) | simulates development of the latent image, stills raw editor | standalone | not stated on GitHub | 780 stars, push 29 Nov 2026 | stills tool, not a video pipeline |
| [utility-dctls](https://github.com/thatcherfreeman/utility-dctls) | creative and utility DCTLs for Resolve | Resolve | MIT | 453 stars, push 28 Oct 2026 | building blocks, not a film model |
| [M-Film](https://github.com/rizmarino/mfilm-canon-film-simulation-eosr) | in-camera film-camera interface for Magic Lantern bodies, 68 stocks | Canon + Magic Lantern | GPL-2.0 | created 28 Nov 2026 | stills workflow on the camera, by the EOS R fork author |
| [t3mujinpack](https://github.com/t3mujinpack/t3mujinpack) | darktable presets | darktable | not stated | 1,100 stars, last push 2 Apr 2025 | stills, inactive since 2025 |

Avoid: a repository titled "Colourlab AI Suite Full Version Download" appears in GitHub search for film emulation. It presents itself as a free download of a commercial product, which is the usual pattern of malware repositories. Not opened.

Recommendation for an MLV → CinemaDNG → Resolve pipeline on a Mac: build on **spektrafilm** as the model, and use **spectral_film_lut** to export LUTs for Resolve now. Reason: spektrafilm is the most used spectral model, other projects already port it (vkdt, OFX, ART), and it is the source of truth for the look; spectral_film_lut runs on macOS today. Inverse case: on a Windows or Linux machine with an NVIDIA card, **Film-Juicer** gives the full model inside Resolve, grain and halation included, and is better than any LUT.

Benchmark still to run, on the same 5D3 MLV clip: spektrafilm (Python) vs spectral_film_lut LUT vs Film-Juicer (Windows tower): render time per frame, and a side-by-side on skin, highlights and greens. Not run yet: it needs installing Python packages.

## Open questions

The RP's real card write speed; whether the R5 and R6 platform folders contain any video work; the license of MotionCam's current `.mcraw` tools; the macOS support of the third-party spektrafilm OFX plugin.

---

State checked on 11 December 2026. Text under [CC BY-NC-ND 4.0](LICENSE.md).

[Back to the README](README.md) · Companion: [Which camera next?](Which-Camera-Next-2026-11-30.md)

By [Ismaël Joffroy Chandoutis](https://ismaeljoffroychandoutis.com).
