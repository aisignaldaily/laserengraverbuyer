---
title: LightBurn vs xTool Studio: Is LightBurn Worth $99?
description: Stick with free xTool Studio if you only own one xTool laser; buy LightBurn ($99 Core, $199 Pro, one-time) once you run a second brand. Which machines LightBurn really supports, what you lose on xTool, and 5-year software costs, checked December 21, 2026.
hub: setup-safety
type: Comparison
date: 2026-12-21
updated: 2026-12-23
minutes: 9
---
**If you own one xTool laser, keep using xTool Studio. It's free, and it's the only software that runs every xTool feature.** LightBurn starts paying off when you own a second machine from another brand, or a diode or CO2 laser that isn't an xTool. Then $99 (Core) or $199 (Pro), paid once, runs everything from one file.

Two xTool machines decide it for you. The P3 and X1 don't work with LightBurn at all yet, and on the P2S, LightBurn loses the camera and autofocus that you paid for.

Researched from specs, prices and owner feedback; we haven't run either program on our own machines. Prices checked December 21, 2026.

*What changed (December 23, 2026): corrected the systems row. LightBurn 2.x runs on Windows and macOS only; Linux support ended after version 1.7. Added a link to our [LightBurn vs LaserGRBL](/guides/lightburn-vs-lasergrbl/) comparison for diode owners.*

## What's the difference between LightBurn and xTool Studio?

LightBurn is a paid program that drives hundreds of lasers from different brands; xTool Studio is xTool's free program that drives only xTool machines. xTool Studio is the new name for xTool Creative Space (XCS). xTool's own comparison page now says XCS ["has evolved into xTool Studio"](https://www.xtool.com/blogs/buyer-guide/xtool-creative-space-vs-lightburn), though its download page still lists older machines (S1, P2, P2S, D1 Pro, M1) as running on the [XCS app](https://www.xtool.com/pages/xtool-studio-software-download).

| | LightBurn | xTool Studio |
|---|---|---|
| Price | [$99 Core or $199 Pro, one-time](https://lightburnsoftware.com/pages/which-version-of-lightburn-is-right-for-you) | Free ([Atomm/xTool](https://www.atomm.com/studio)) |
| Updates | 1 year included, then $40 a year (optional) | Free |
| Lasers it runs | GCode lasers on Core; adds Ruida, TopWisdom, Trocen, EZCad2/3 and BSL on Pro ([LightBurn docs](https://docs.lightburnsoftware.com/2.1/Explainers/LaserTypes/)) | xTool only |
| Computers | 3 seats per licence ([LightBurn FAQ](https://docs.lightburnsoftware.com/legacy/LicenseFAQ)) | Any computer with an xTool account |
| Systems | Windows 10/11, macOS 12+ (Linux only on the old 1.7, per [LightBurn](https://docs.lightburnsoftware.com/2.1/GetStarted/InstallLightBurn/)) | Windows, macOS, plus phone apps |
| Paid extras | None | AI design tools use Atomm credits |
| Camera, autofocus on xTool | Partial or missing (see below) | Full |

One thing a lot of comparison pages get wrong: LightBurn isn't a subscription. [Craftetch's XCS vs LightBurn page](https://craftetch.com/xcs-vs-lightburn/) (last updated July 2024) calls it "subscription-based." LightBurn's own page says both licences are perpetual. If you stop paying the $40, the version you have keeps working; you just don't get newer releases.

## Does LightBurn work with xTool lasers?

Some of them, and only partly. LightBurn's official forum post on [October 21, 2026](https://forum.lightburnsoftware.com/t/xtool-compatibility-update/193347) says version 2.2 improves support for the F1 and P2, adds autofocus for P2-series machines with infrared rangefinders, and gives the F2 series "preliminary" support. It also says "camera support is not currently available on machines running the latest xTool firmware." The P3 and X1 aren't supported; LightBurn says it's "exploring" them.

xTool's own P2S page says the same thing in plainer words today: LightBurn works, but the [camera and auto-focus don't](https://www.xtool.com/products/xtool-p2-55w-co2-laser-cutter). You frame the job and type in the material thickness by hand. On a $2,999 machine whose selling point is two 16 MP cameras, that's a real loss.

Here's where each popular machine stands. We built this from each maker's page, LightBurn's docs and LightBurn's forum, not from running the software.

| Machine | Free software in the box | LightBurn? | Licence you'd need | What you give up in LightBurn |
|---|---|---|---|---|
| [xTool M2](https://www.xtool.com/pages/xtool-m2-color-craft-laser-cutter-engraver) | xTool Studio | No, per [xTool's FAQ](https://support.xtool.com/article/3324) | n/a | Can't use it |
| [xTool P3](https://www.xtool.com/pages/xtool-p3-the-flagship-80w-co2-laser-cutter) | xTool Studio | No ([xTool](https://support.xtool.com/article/2553)) | n/a | Can't use it |
| [xTool X1](https://www.xtool.com/pages/xtool-x1-laser-cutter-and-engraver) | xTool Studio | No ([xTool](https://support.xtool.com/article/3924)) | n/a | Can't use it |
| [xTool P2S](https://www.xtool.com/products/xtool-p2-55w-co2-laser-cutter) | XCS / Studio | Yes | Any (xTool is listed as a GCode controller) | Camera; autofocus only via LightBurn 2.2's rangefinder support |
| [xTool F2 Ultra](https://www.xtool.com/pages/xtool-f2-ultra-60w-mopa-40w-diode-dual-laser-engraver) | xTool Studio | Preliminary (2.2) | Not stated by LightBurn | Camera; LightBurn calls it untested |
| [Glowforge Aura](https://shop.glowforge.com/products/glowforge-aura) | Glowforge web app | No (Glowforge isn't a [LightBurn controller type](https://docs.lightburnsoftware.com/2.1/Explainers/LaserTypes/)) | n/a | Can't use it |
| [Bambu Lab R1](https://blog.bambulab.com/big-job-light-work-bambu-lab-launches-r1/) | Bambu Suite | None announced ([Makers101](https://makers101.com/bambu-lab-r1/)) | n/a | Can't use it |
| [Creality Falcon2 40W](https://www.crealityfalcon.com/products/falcon2-40w-laser-engraver-cutter) | Falcon Design Space, LaserGRBL | Yes ([Creality](https://www.creality.com/products/creality-falcon2-40w)) | Core $99 | Nothing major |
| [SCULPFUN E1 Pro](https://www.sculpfun.com/products/sculpfun-e1-pro-enclosed-laser-engraving-machine) | Sculpfun Space, LaserGRBL | Yes (sold separately) | Core $99 | Nothing major |
| [OMTech K60](https://omtech.com/collections/co2-desktop-laser-engravers) (Ruida) | RDWorks | Yes | Pro $199 | Nothing; most owners switch |
| [Monport GM20](https://monportlaser.com/products/gm20-fiber-laser-machine) (BSL galvo) | BslAppSimple | Yes ("Machine + LightBurn Pro" package) | Pro $199 | Nothing; Windows-only bundled app |

The pattern is simple. Open diode lasers and Ruida CO2 machines were built for LightBurn, and their free software is the weak part. Closed ecosystems (xTool's new flagships, Glowforge, Bambu) want you in their own app, and LightBurn support is late, partial or missing.

## Is LightBurn worth it if I only have an xTool?

Usually not. On the M2, P3 and X1 it simply can't run the machine. On the P2S and F1 it can, but you trade away the camera placement and one-click autofocus that make those machines easy.

It is worth it in three cases. You already own LightBurn for another laser and don't want two programs. You're on an S1 or older D1 Pro, which LightBurn has run for a while (it added an [xTool device type for the S1](https://forum.lightburnsoftware.com/t/setting-up-xtool-s1-with-new-xtool-device-type-in-lb-1-7-and-beyond/135463/1) in version 1.7). Or you want LightBurn's design tools (offsets, node editing, cut ordering, test grids) and you're happy to design in LightBurn and send an SVG to Studio. That last one is what one F2 Ultra owner on the [LightBurn forum](https://forum.lightburnsoftware.com/t/xtool-support-lightburn/187055) describes doing.

Don't buy an xTool expecting LightBurn to arrive later. LightBurn says it's "exploring" the P3 and X1 with no date, and [Makers101](https://makers101.com/xtool-x1-software-lightburn/) confirms the X1 has no LightBurn support as of December 8.

## Should I get LightBurn Core or Pro?

Core ($99) if every laser you own uses GCode: most diode lasers (Creality Falcon, SCULPFUN, AtomStack), xTool's supported models and other GRBL machines. Pro ($199) if you have, or might buy, a Ruida CO2 like most OMTech and Monport tube machines, or a fiber or UV galvo running EZCad or BSL.

Upgrading later costs $100, so Core then Pro ends up at $199, the same as buying Pro first. That means there's no penalty for starting on Core. Buy the cheaper one and upgrade when the second machine shows up.

## What does each option cost over 5 years?

LightBurn costs **$99 to $359** over five years, depending on the licence and whether you keep paying for updates. xTool Studio costs nothing unless you pay for Atomm credits or a plan.

![Bar chart of 5-year software cost: xTool Studio $0, LightBurn Core $99 one-time or $259 with yearly updates, LightBurn Pro $199 or $359, Atomm Pro yearly $495, Glowforge Premium yearly $3,000](/img/lightburn-vs-xtool-studio-cost.png)

*5-year software cost. LightBurn and Glowforge prices from their own pages, December 21, 2026; Atomm Pro price as reported by Makers101 on November 13, 2026.*

Here's the math:

- LightBurn Core: $99 + 4 renewals x $40 = $259. Skip the renewals and it's $99.
- LightBurn Pro: $199 + 4 x $40 = $359, or $199 flat.
- xTool Studio: $0. Makers101 [reported](https://makers101.com/xtool-x1-software-lightburn/) optional Atomm plans at $9.90 a month or $99 a year for Pro, $14.90 or $129 for Max, which buy credits and cloud storage; laser control stays free. Five years of Atomm Pro would be $495.
- Glowforge Premium (for comparison): $50 a month or $600 a year at list, per [Glowforge's Premium FAQ](https://support.glowforge.com/hc/en-us/articles/4605387818267-Glowforge-Premium-Account-FAQ), with a $239 promotional year also listed. Five years at list is $3,000.

Worked example: you own a Creality Falcon2 40W and add an OMTech K60. Buy LightBurn Pro once for $199 and run both lasers from the same files on up to three computers. With the bundled apps you'd learn Falcon Design Space and RDWorks, which don't share files. For a two-brand shop, $199 is cheap next to a single wasted sheet of walnut ply.

**Price check (December 21, 2026):** LightBurn Core $99 and Pro $199 on [LightBurn's site](https://lightburnsoftware.com/pages/which-version-of-lightburn-is-right-for-you), with no discount shown; xTool Studio free. Some machines ship with LightBurn in a bundle (Monport's "Machine + LightBurn Pro" option, OMTech bundles); compare the bundle price against $199 before paying extra. We have no discount codes from LightBurn or xTool.

## Why do owners get stuck with the wrong software?

Because "LightBurn compatible" is on the box, and the limits show up after you've bought. We read LightBurn forum threads from owners of the [P2S](https://forum.lightburnsoftware.com/t/xtool-p2s-lightburn-compatibility/156417/13), [P2](https://forum.lightburnsoftware.com/t/ive-given-up-on-lightburn-on-the-p2/135550?page=2), [F1](https://forum.lightburnsoftware.com/t/newbie-can-not-get-xtool-f1-working-with-lightburn/176404) and [D1 Pro](https://forum.lightburnsoftware.com/t/xtool-d1-pro-and-lightburn-capatablity/94015?page=2). The same story repeats: the machine connects, but a feature they relied on (camera, autofocus, Wi-Fi or the second laser source) doesn't work, and they end up back in xTool's app.

Glowforge has its own version. The software runs in a browser, so a [Make: reviewer](https://makezine.com/article/maker-news/review-glowforge-pro-laser-cutter) couldn't use the machine during an internet outage. And when Glowforge priced Premium, its own community pushed back in a [long thread](https://community.glowforge.com/t/new-discussion-thread-stay-tuned/73532).

The fix is boring: decide on software before you pick the laser. If you want LightBurn, choose from the "Yes" rows above. Our [laser engraver finder](/laser-engraver-finder/) shows the software each machine runs, and if you're weighing LightBurn against the free option on a diode, see [LightBurn vs LaserGRBL](/guides/lightburn-vs-lasergrbl/).

## Who should skip LightBurn?

Skip it if you own one xTool, one Glowforge or a Bambu R1. It either can't run the machine or runs it worse than the free app. Skip it too if you only engrave photos and templates a few times a month; Falcon Design Space or xTool Studio handle that fine.

Skip xTool Studio as your main program if you run two brands, sell work in volume and or need repeatable layer settings across machines. LightBurn's three seats and one file format earn the $99 there.

## Does the software change laser safety?

No, but losing the camera means you frame by eye, so watch the first pass. The rules don't change with the program: stay in the room while it runs, vent smoke outdoors or through a rated extractor ([our ventilation guide](/guides/do-laser-engravers-need-ventilation/)), and wear glasses rated for your laser's wavelength on any open machine. Never laser PVC or vinyl; they release hydrogen chloride. Our [safety guide](/guides/laser-engraver-safety/) has the full list.

## What we couldn't verify

- Which LightBurn licence the F1 and F2 Ultra need. LightBurn lists "xTool" under GCode controllers (any licence), but its 2.2 post doesn't say, and a 2023 forum thread about the F1 never settled it. Try the free trial before you pay.
- Today's Atomm plan prices. Atomm's own Studio page says credits are needed for "certain features" but showed no plan prices when we checked, so the figures above are Makers101's from November 13.
- How long LightBurn's trial lasts. The licence page links to a trial without stating the length.

## FAQ

**Is xTool Studio free?**
Yes. The software and laser control are free; some AI design tools spend Atomm credits, which you can earn or buy.

**Is LightBurn a one-time purchase?**
Yes. Core is $99 and Pro is $199, both perpetual with one year of updates. After that, updates are $40 a year, and the old version keeps working if you don't renew.

**Does LightBurn work with the xTool P3 or X1?**
Not as of December 21, 2026. LightBurn says it's exploring support with no release date, and xTool's FAQs say both run on xTool Studio.

**Is xTool Creative Space the same as xTool Studio?**
Yes. xTool renamed XCS to xTool Studio, though older machines like the P2S and S1 still use the XCS app for now.

**Can I use LightBurn with a Glowforge?**
No. Glowforge lasers run only through Glowforge's web app. Glowforge Premium can export .lbrn files for other lasers, though.

**Which is easier for beginners, LightBurn or xTool Studio?**
xTool Studio, if you own an xTool: camera placement and material presets do most of the setup. LightBurn has more controls and takes longer to learn.

## Sources

- Software pages, December 21, 2026: [LightBurn licence comparison](https://lightburnsoftware.com/pages/which-version-of-lightburn-is-right-for-you), [LightBurn laser types](https://docs.lightburnsoftware.com/2.1/Explainers/LaserTypes/), [LightBurn licensing FAQ](https://docs.lightburnsoftware.com/legacy/LicenseFAQ), [Which licence do you need?](https://lightburnsoftware.com/pages/which-license-do-you-need), [xTool Studio download](https://www.xtool.com/pages/xtool-studio-software-download), [Atomm Studio](https://www.atomm.com/studio), [Glowforge Premium FAQ](https://support.glowforge.com/hc/en-us/articles/4605387818267-Glowforge-Premium-Account-FAQ)
- Compatibility: [LightBurn xTool compatibility update, Oct 21, 2026](https://forum.lightburnsoftware.com/t/xtool-compatibility-update/193347), [xTool P2S page](https://www.xtool.com/products/xtool-p2-55w-co2-laser-cutter), [xTool FAQ M2](https://support.xtool.com/article/3324), [xTool FAQ P3](https://support.xtool.com/article/2553), [xTool FAQ X1](https://support.xtool.com/article/3924), [Monport GM20](https://monportlaser.com/products/gm20-fiber-laser-machine), [SCULPFUN E1 Pro](https://www.sculpfun.com/products/sculpfun-e1-pro-enclosed-laser-engraving-machine), [Creality Falcon2 40W](https://www.creality.com/products/creality-falcon2-40w), [OMTech desktop CO2](https://omtech.com/collections/co2-desktop-laser-engravers)
- Other comparisons we read: [xTool's XCS vs LightBurn](https://www.xtool.com/blogs/buyer-guide/xtool-creative-space-vs-lightburn), [Atomm: LightBurn alternatives](https://www.atomm.com/blog/2827-lightburn-alternatives), [Craftetch](https://craftetch.com/xcs-vs-lightburn/), [Makers101 X1 software guide](https://makers101.com/xtool-x1-software-lightburn/)
- Owner reports: [F2 Ultra and LightBurn](https://forum.lightburnsoftware.com/t/xtool-support-lightburn/187055), [P2S](https://forum.lightburnsoftware.com/t/xtool-p2s-lightburn-compatibility/156417/13), [P2](https://forum.lightburnsoftware.com/t/ive-given-up-on-lightburn-on-the-p2/135550?page=2), [F1](https://forum.lightburnsoftware.com/t/newbie-can-not-get-xtool-f1-working-with-lightburn/176404), [D1 Pro](https://forum.lightburnsoftware.com/t/xtool-d1-pro-and-lightburn-capatablity/94015?page=2), [Make: Glowforge review](https://makezine.com/article/maker-news/review-glowforge-pro-laser-cutter)
