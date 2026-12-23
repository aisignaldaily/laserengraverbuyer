---
title: LightBurn vs LaserGRBL: Is the $99 Upgrade Worth It?
description: Start on free LaserGRBL if you own a GRBL diode laser and a Windows PC; pay $99 for LightBurn Core once you design your own files, cut and engrave in one job, or use a Mac. Which machines run each, real 5-year costs, and why settings don't carry over, checked December 23, 2026.
hub: setup-safety
type: Comparison
date: 2026-12-23
updated: 2026-12-23
minutes: 8
---
**Use free LaserGRBL if you have a GRBL diode laser, a Windows PC and you mostly burn photos or files someone else designed. Pay $99 for LightBurn Core when you start drawing your own designs, want cut and engrave layers in one job, or own a Mac.** That's the whole decision for most people with a Creality Falcon, Ortur, AtomStack or SCULPFUN.

Two things settle it before features do. LaserGRBL only runs on Windows. And neither program drives an xTool, a Glowforge or a Ruida CO2 for free: xTool and Glowforge want their own apps, and Ruida needs LightBurn Pro at $199.

Researched from specs, prices and owner feedback; we haven't run either program on our own machines. Prices checked December 23, 2026.

## What's the difference between LightBurn and LaserGRBL?

LaserGRBL is a free, open-source Windows program that sends jobs to GRBL lasers; LightBurn is a paid design-and-control program that runs on Windows and macOS and drives many controller types. LaserGRBL's own site says it works with "any engraver based on Grbl v0.9 and Grbl v1.1" ([lasergrbl.com](https://lasergrbl.com/)), and its code is GPLv3 on [GitHub](https://github.com/ro31337/LaserGRBL).

| | LaserGRBL | LightBurn Core | LightBurn Pro |
|---|---|---|---|
| Price | Free (donations asked) | [$99 once](https://lightburnsoftware.com/collections/lightburn) | [$199 once](https://lightburnsoftware.com/collections/lightburn) |
| Updates | Free | 1 year, then $40/yr optional | 1 year, then $40/yr optional |
| Computers | Windows only | Windows 10/11, macOS 12+ ([LightBurn docs](https://docs.lightburnsoftware.com/2.1/GetStarted/InstallLightBurn/)) | Same |
| Controllers | GRBL 0.9 and 1.1 | GCode (GRBL and similar) | Adds Ruida, galvo (EZCad, BSL) and other DSP boards |
| Design tools | Image tracing and dithering; no text or shape tools | Full: text, shapes, offsets, node editing | Same |
| Layers | One setting per job | Per-layer speed and power | Same |
| Material test grid | No | Yes | Yes |
| Camera | No | Yes | Yes |
| Taper warp for tumblers | Not listed | Yes | Yes |
| Trial | Not needed | 30 days ([Creality FAQ](https://www.crealityfalcon.com/pages/faqs)) | 30 days |

The design gap is the big one. LaserGRBL can't add text, which [All3DP's comparison](https://all3dp.com/2/lasergrbl-vs-lightburn-differences/) lists along with no shape filling and no layering. In practice you design in Inkscape or Canva, export, then load the file. LightBurn does the design and the burn in one window.

## Will LaserGRBL work with my laser?

Only if the board runs GRBL. Most open-frame and budget enclosed diode lasers do; xTool, Glowforge and Ruida machines don't. We checked what each maker lists today:

| Machine | Price today | Free app in the box | LaserGRBL? | LightBurn licence |
|---|---|---|---|---|
| [Ortur Laser Master 3 (10W)](https://ortur.net/products/ortur-laser-master-3-engraver-cutter-machine) | $299.99 | Ortur app | Yes, listed by Ortur | Core $99 |
| [Creality Falcon A1 (10W)](https://www.crealityfalcon.com/products/falcon-a1-10w-enclosed-laser-engraver-and-cutter) | $439 | Falcon Design Space | Yes, listed by Creality | Core $99 |
| [AtomStack A24 Pro (24W)](https://atomstack.com/products/atomstack-a24-pro) | $459 | AtomStack Studio | Yes, on AtomStack's [software page](https://atomstack.com/pages/software-guide) | Core $99 ([sold by AtomStack](https://atomstack.com/products/lightburn-software-gcode-license-key-for-most-diode-laser-engravers-machines-on-the-market)) |
| [Creality Falcon2 22W](https://www.crealityfalcon.com/collections/laser-engravers) | $549 | Falcon Design Space | Yes, listed by Creality | Core $99 |
| [Creality Falcon2 40W](https://www.crealityfalcon.com/collections/laser-engravers) | $639 | Falcon Design Space | Yes, listed by Creality | Core $99 |
| [SCULPFUN E1 Pro (21W)](https://www.sculpfun.com/products/sculpfun-e1-pro-enclosed-dual-laser-engraving-machine) | $799 | [Sculpfun Space](https://www.sculpfun.com/pages/software) | Yes, "Windows Only" per SCULPFUN | Core $99 |
| [Creality Falcon A1 Pro (20W)](https://www.crealityfalcon.com/collections/laser-engravers) | $835 | Falcon Design Space | Yes, listed by Creality | Core $99 |
| [xTool M2](https://www.xtool.com/pages/xtool-m2-color-craft-laser-cutter-engraver) | from $499 | xTool Studio | No | Not supported ([see our xTool guide](/guides/lightburn-vs-xtool-studio/)) |
| Ruida CO2 (most OMTech, Monport tube lasers) | varies | RDWorks | No (not GRBL) | Pro $199 ([LightBurn laser types](https://docs.lightburnsoftware.com/2.1/Explainers/LaserTypes/)) |

Look at the last two rows. LaserGRBL's own site lists xTool under compatible engravers and carries xTool referral links, but its [own xTool page](https://lasergrbl.com/why-xtool/) says xTool machines don't run standard GRBL firmware. Don't buy an xTool expecting LaserGRBL to drive it.

Notice too that every GRBL machine above ships with a free maker app. Sculpfun Space, AtomStack Studio and Falcon Design Space all run on macOS and phones, so the real question for a Mac owner is "maker app or LightBurn," not "LaserGRBL or LightBurn."

![Grid showing which laser software runs on Windows, macOS, Linux and phones: LaserGRBL Windows only; LightBurn 2.x Windows and macOS; LightBurn 1.7 legacy also Linux; Sculpfun Space, AtomStack Studio and xTool Studio on Windows, macOS and phones](/img/lightburn-vs-lasergrbl-os.png)

*Which program runs where, as each maker states it on December 23, 2026. Sources: LaserGRBL, LightBurn install docs, SCULPFUN, AtomStack and xTool software pages.*

## Does LightBurn work on Linux?

Not the current version. LightBurn [announced in July 2024](https://forum.lightburnsoftware.com/t/linux-support-to-end-after-v1-7/144605/1) that Linux support would end after 1.7, and its 2.1 install page lists only Windows 10/11 and macOS 12+. Linux users can keep running 1.7 under a licence that covers it. LaserGRBL is no better here: it's Windows only.

## What does each cost over 5 years?

LaserGRBL costs **$0**, and LightBurn Core costs $99 to $259 over five years depending on whether you pay for updates. Here's the math from LightBurn's [store page](https://lightburnsoftware.com/collections/lightburn) today:

- LaserGRBL: $0. The author asks for a donation if you use it commercially.
- LightBurn Core, no renewals: $99. That's about $20 a year over five years, and the version you bought keeps working.
- LightBurn Core with every update: $99 + 4 × $40 = $259.
- LightBurn Pro: $199, or $359 with every update. Core to Pro later is $100, so starting on Core costs nothing extra.

Worked example: you sell engraved cutting boards from a Falcon2 22W. LaserGRBL can run the job, but you'd design the logo and text in another program and run one setting per file. LightBurn's material test grid, per-layer power and the [taper warp tool for tumblers](https://all3dp.com/2/lasergrbl-vs-lightburn-differences/) cut down the test burns. At $99, you need to save a few ruined boards to break even. If you engrave a couple of photos a month for gifts, you never will, so stay free.

**Price check (December 23, 2026):** LightBurn Core $99 and Pro $199 on [LightBurn's store](https://lightburnsoftware.com/collections/lightburn). AtomStack sells the same Core licence for $99 and advertises $30 off with its own code when bought with a machine, per its [licence page](https://atomstack.com/products/lightburn-software-gcode-license-key-for-most-diode-laser-engravers-machines-on-the-market). LaserGRBL is free from [lasergrbl.com](https://lasergrbl.com/). We have no discount codes of our own.

## Why do my results change when I switch from LaserGRBL to LightBurn?

Because the two programs send power differently, so the same speed and power numbers don't give the same burn. We found the same complaint from at least three owners on LightBurn's own forum, years apart:

- An AtomStack A5 20W owner got better images and faster burns in LaserGRBL than in LightBurn ([2021 thread](https://forum.lightburnsoftware.com/t/why-am-i-getting-better-results-on-lasergrbl-instead-of-lightburn-why-is-this/42333)).
- Another owner could only engrave at 100% power in LightBurn but ran 25% in LaserGRBL ([2021 thread](https://forum.lightburnsoftware.com/t/power-settings-are-not-the-same-as-grbl/48260/11)). The reply: the requested speed was above the machine's limit, and LightBurn's variable power mode scales power down as the head slows.
- A 10W diode owner needed three extra passes to cut 3 mm plywood in LightBurn with the same settings ([Dec 2025 thread](https://forum.lightburnsoftware.com/t/lightburn-lasergbrl/186292)). Nobody found the cause.

Two settings explain most of it. LightBurn's [GRBL guide](https://docs.lightburnsoftware.com/2.1/Guides/GRBLConfiguration/) says the machine's `$30` value must match LightBurn's S-Value Max (default 1000), and that `$32=1` (laser mode) should be on for GRBL 1.1f and later. Check those first, then run a fresh material test instead of copying old numbers. Treat any settings table as a starting point, whichever program you use.

## Who should skip LightBurn?

Skip it if you burn photos and downloaded files a few times a month on Windows. LaserGRBL's image dithering is what it's best at, and your maker's free app fills the design gap. Skip it too if your laser is an xTool or Glowforge: LightBurn either can't run it or runs it worse than the free app.

Skip LaserGRBL if you're on a Mac or Linux, if you sell work and need repeatable layered jobs, or if you have a Ruida CO2. None of those are its job.

## Does the software change laser safety?

No. Neither program makes an open-frame diode safe to watch without glasses rated for its wavelength (around 455 nm for blue diodes like the [Falcon A1](https://www.crealityfalcon.com/products/falcon-a1-10w-enclosed-laser-engraver-and-cutter)). Stay in the room while it runs; LaserGRBL's pause and LightBurn's stop button don't help if you're not there to press them. Vent smoke outdoors or through a rated extractor ([our ventilation guide](/guides/do-laser-engravers-need-ventilation/)), and never laser PVC or vinyl, which release hydrogen chloride. Our [laser engraver safety guide](/guides/laser-engraver-safety/) has the full list.

## What we couldn't verify

- LaserGRBL's current version number. Its site links to "latest" on GitHub without a number or date, and we couldn't open the release page today.
- How long LightBurn's trial lasts now. Creality's FAQ and All3DP say 30 days; LightBurn's own licence page links to a trial without a length.
- Whether every AtomStack model runs LaserGRBL. AtomStack's software page lists it for its lasers in general, not model by model.

## FAQ

**Is LaserGRBL free?**
Yes. It's open-source under GPLv3 with no paid tier; the author asks for donations from commercial users.

**Is LightBurn better than LaserGRBL?**
For design and layered jobs, yes. For simple photo engraving on a GRBL diode, many owners get results just as good from LaserGRBL once settings are dialed in.

**Can I use LaserGRBL on a Mac?**
Not natively; it's Windows only. Mac owners either run Windows in a virtual machine, use their maker's free app (Sculpfun Space, AtomStack Studio) or buy LightBurn.

**Does LaserGRBL work with xTool?**
No. xTool lasers don't run standard GRBL firmware, so they use xTool Studio, and some models also work with LightBurn.

**Is LightBurn a subscription?**
No. Core ($99) and Pro ($199) are perpetual licences with a year of updates; after that, updates are $40 a year and optional.

**Which LightBurn licence do I need for a diode laser?**
Core, at $99. Diode lasers from Creality, Ortur, AtomStack and SCULPFUN use GCode controllers, which Core covers.

Not sure which laser fits your software? Our [laser engraver finder](/laser-engraver-finder/) lists the software each machine runs, and [the beginner picks](/guides/best-laser-engraver-for-beginners/) and [full cost guide](/guides/how-much-does-a-laser-engraver-cost/) cover what to budget beyond the machine.

## Sources

- Software, December 23, 2026: [LaserGRBL](https://lasergrbl.com/), [LaserGRBL on xTool](https://lasergrbl.com/why-xtool/), [LaserGRBL source (GPLv3)](https://github.com/ro31337/LaserGRBL), [LightBurn store](https://lightburnsoftware.com/collections/lightburn), [LightBurn licence comparison](https://lightburnsoftware.com/pages/which-version-of-lightburn-is-right-for-you), [LightBurn install requirements](https://docs.lightburnsoftware.com/2.1/GetStarted/InstallLightBurn/), [LightBurn laser types](https://docs.lightburnsoftware.com/2.1/Explainers/LaserTypes/), [LightBurn GRBL configuration](https://docs.lightburnsoftware.com/2.1/Guides/GRBLConfiguration/), [LightBurn Linux announcement](https://forum.lightburnsoftware.com/t/linux-support-to-end-after-v1-7/144605/1), [Sculpfun Space](https://www.sculpfun.com/pages/software), [AtomStack software guide](https://atomstack.com/pages/software-guide)
- Machines, December 23, 2026: [Ortur LM3](https://ortur.net/products/ortur-laser-master-3-engraver-cutter-machine), [Creality Falcon A1](https://www.crealityfalcon.com/products/falcon-a1-10w-enclosed-laser-engraver-and-cutter), [Creality laser engravers](https://www.crealityfalcon.com/collections/laser-engravers), [Creality FAQ](https://www.crealityfalcon.com/pages/faqs), [AtomStack A24 Pro](https://atomstack.com/products/atomstack-a24-pro), [AtomStack LightBurn licence](https://atomstack.com/products/lightburn-software-gcode-license-key-for-most-diode-laser-engravers-machines-on-the-market), [SCULPFUN E1 Pro](https://www.sculpfun.com/products/sculpfun-e1-pro-enclosed-dual-laser-engraving-machine), [xTool M2](https://www.xtool.com/pages/xtool-m2-color-craft-laser-cutter-engraver)
- Other comparisons we read: [All3DP](https://all3dp.com/2/lasergrbl-vs-lightburn-differences/), [CNCSourced](https://www.cncsourced.com/software/lightburn-vs-lasergrbl/), [Thunder Laser](https://www.thunderlaser.com/laser-blogs/lasergrbl-vs-lightburn.html)
- Owner reports: [AtomStack A5 results](https://forum.lightburnsoftware.com/t/why-am-i-getting-better-results-on-lasergrbl-instead-of-lightburn-why-is-this/42333), [power settings](https://forum.lightburnsoftware.com/t/power-settings-are-not-the-same-as-grbl/48260/11), [10W diode plywood cut](https://forum.lightburnsoftware.com/t/lightburn-lasergbrl/186292), [Carbide 3D community](https://community.carbide3d.com/t/lightburn-vs-lasergrbl/65219)
