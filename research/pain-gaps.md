# Laser Engraver Buyer: pain gaps (researched 2026-12-11)

Method: owner complaints that recur across several brands, from maker forums (LightBurn forum, Glowforge community, Bambu Lab forum), hobby forums and pro reviews. Summarized in our own words; links are the evidence. Never present these as our testing.

## 1. Fumes and ventilation at home (biggest gap)
- Evidence: owners in apartments report stopping laser use because they can't extract fumes (Hacker News thread https://news.ycombinator.com/item?id=39141816); window venting can expose neighbours in apartments and row houses (Bambu Lab forum https://forum.bambulab.com/t/anybody-here-who-actually-owns-the-laser/172506); neighbour complaints about smell even when vented out the roof (LightBurn forum https://forum.lightburnsoftware.com/t/air-smoke-removal/67461); a brand's own purifier reported to move no air in its enclosure (OzBargain https://www.ozbargain.com.au/node/899792); Glowforge owners in apartments note smell and fan noise (https://community.glowforge.com/t/apartment-and-gf-advice/90087). At least 5 sources, 4+ brands.
- Why underserved: brand pages say "Class 1 / enclosed / home use" and sell filters as add-ons; few guides compare real venting options, filter costs and apartment suitability side by side.
- What we do: guides "Can you use a laser engraver in an apartment?", "Do laser engravers need ventilation?", "Laser fume extractor vs venting out a window"; finder filter "inside the home → enclosed only" (done); database fields: enclosed, filter add-on price (Glowforge Craft filter $399, Air Filter $1,295 checked 2026-12-11).

## 2. Diode power and cutting-depth claims vs reality
- Evidence: owner measured a "24W" diode at about 14.5W of effective output (https://forum.lightburnsoftware.com/t/recent-24-watt-diode-laser-engraver-seems-to-be-putting-out-14-5-watts-on-materials-test/111805); a 130W-input "20W" machine claimed 12 mm wood but struggled with 5 mm ply (https://forum.lightburnsoftware.com/t/how-do-the-new-diode-laser-machines-perform-in-reality/87482); owners told a 20W diode cannot cut thin metal despite expectations (https://forum.lightburnsoftware.com/t/atomastack-laser-20-watt-it-doesnt-cut-as-much-as-it-should/165187); experienced users moving from 20W diode to CO2 for cutting (https://forum.lightburnsoftware.com/t/cutting-with-diode-laser/117627); xTool itself publishes an explainer on output-power marketing tricks (https://www.xtool.com/blogs/xtool-academy/laser-cutter-deceptions-values); Creality notes "40W" diode machines are often ~40W input / 20-22W optical (https://www.crealityfalcon.com/blogs/laser-academy/laser-engraving-depth).
- Why underserved: listings mix electrical and optical watts; few comparisons normalize them.
- What we do: database field power_note (optical vs input as stated); guide "What does laser engraver wattage really mean? (optical vs input power)"; label every cutting depth "maker's claim".

## 3. Software lock-in and LightBurn "compatibility"
- Evidence: multiple LightBurn forum threads report partial or broken xTool support (P2/P2S, S1, F1, D1 Pro): https://forum.lightburnsoftware.com/t/xtool-p2s-lightburn-compatibility/156417/13, https://forum.lightburnsoftware.com/t/ive-given-up-on-lightburn-on-the-p2/135550?page=2, https://forum.lightburnsoftware.com/t/newbie-can-not-get-xtool-f1-working-with-lightburn/176404, https://forum.lightburnsoftware.com/t/xtool-d1-pro-and-lightburn-capatablity/94015?page=2. Glowforge runs only through its cloud app; a reviewer couldn't use the machine during internet outages (Make: https://makezine.com/article/maker-news/review-glowforge-pro-laser-cutter); owners debate the Premium subscription ($14.99/month launch, $50/month regular at the time) (https://community.glowforge.com/t/new-discussion-thread-stay-tuned/73532).
- Why underserved: "LightBurn compatible" is printed on boxes; buyers learn the limits after purchase.
- What we do: database field software; guide "LightBurn vs xTool Creative Space" and "Does Glowforge need internet or a subscription?"; finder note on software.

## 4. Hidden costs beyond the machine
- Evidence: OMTech's own shop-cost breakdown lists air assist upgrade $100-$300, exhaust/fume extractor $150-$500 (required in enclosed spaces) and LightBurn $60-$80 (https://omtech.com/blogs/business-ideas/cost-breakdown-what-it-really-takes-to-run-a-laser-engraving-shop); Creality lists CO2 lens replacements $80-$150 (https://www.crealityfalcon.com/blogs/laser-academy/laser-engraving-cost); Glowforge filters $399 / $1,295 on its own store.
- What we do: "true cost to own" sections in every guide; add accessory costs to the profit calculator defaults note; guide "How much does a laser engraver really cost? (all the add-ons)".

## 5. Bare metal and tumblers confusion
- Evidence: diode owners expecting metal cutting (thread in gap 2); Creality's FAQ says its blue diodes mostly mark coated metal and need the IR module for precious metals (https://www.crealityfalcon.com/collections/laser-engravers).
- What we do: finder routes bare metal to fiber/MOPA or diode + IR (done); guides "best laser engraver for tumblers", "best laser engraver for metal".

## 6. Rotary distortion on tumblers (slipping and taper) (added 2026-12-12)
- Evidence: round logo comes out oval on some mugs with a roller rotary on a Ruida machine, blamed on slipping (https://forum.lightburnsoftware.com/t/why-does-my-engraver-sometimes-distort-my-image-on-tumblers-but-other-times-look-great/63891); egg-shaped logo on a tapered tumbler with xTool D1 + RA2 Pro (https://forum.lightburnsoftware.com/t/xtool-d1-ra2-pro-roller-and-tumbler-distortion/69087); ovals on a tapered tumbler with a K40 + HM rotary (https://forum.lightburnsoftware.com/t/rotary-issue-tapered-tumbler-causing-output-of-ovals-instead-of-circles/10722). 3+ owners, 3 brands. Creality Rotary Kit Pro reviews on Creality's page report fit problems with Falcon2 Pro and A1.
- Why underserved: only xTool's buyer guide mentions taper compensation; roundups leave rotary price and fit out.
- What we do: "tumbler-ready cost" and height-clearance columns (done in best-laser-engraver-for-tumblers); future database field `rotary` (added 2026-12-12) and `max_height_mm`.

## 1b. Filter life and cost (adds to gap 1, 2026-12-12)
- Glowforge owners report small filters lasting 25-30 h cutting wood and replacement prompts after a month (https://community.glowforge.com/t/filter-longevity/69707); Snapmaker owner reports smell escaping the purifier after 30 min of plywood (https://forum.snapmaker.com/t/unhappy-with-air-purifier/33649); Bambu H2D owners report acrylic odor lingering with window venting (https://forum.bambulab.com/t/laser-fume-extraction/170642). Used in do-laser-engravers-need-ventilation (3-year cost chart).

## 3b. LightBurn lock-in on new xTool flagships (added 2026-12-13, adds to gap 3)
- LightBurn's official forum (Oct 21, 2026): LightBurn 2.2 supports F1, F1 Ultra, P2, P2S, preliminary F2 series; "P3 and X1 are not supported yet" (https://forum.lightburnsoftware.com/t/xtool-compatibility-update/193347). xTool's own FAQs confirm Studio-only for X1 (https://support.xtool.com/article/3924) and P3 (https://support.xtool.com/article/2553). A P3 owner comment on Tom's Hardware calls it "locked into freemium software" (https://www.tomshardware.com/maker-stem/xtool-p3-review).
- Used in xtool-x1-vs-p3 and how-much-does-a-laser-engraver-cost (LightBurn column / software costs).

## 1c. Inline fan noise and odor on big enclosed CO2 machines (added 2026-12-13, adds to gap 1)
- P3 hands-on reviewer: inline fan whine "borderline unbearable", wears hearing protection; smoke drifts back if the hose isn't sealed (https://sawsonskates.com/xtool-p3-laser-cutter-review/). P3 owner (Tom's Hardware comments): still had to vent outside for odor, purifier filters costly and short-lived. X1 review: feeder smoke curtains not airtight (https://www.notebookcheck.net/xTool-X1-review-When-55-W-of-CO%E2%82%82-power-meets-high-speed-galvo-and-UV-lasers.1449036.0.html). Noise is a candidate database field (maker dB where published: P3 <=65 dB alone, <=68 dB with fan + purifier).

## Topic log (chosen / runner-up)
- From 2026-12-12 the log continues in research/topic-log.md.
- Tools built 2026-12-11: laser engraver finder, engraving business profit calculator. Next tool: "What can each laser engrave or cut?".
- 2026-12-11 (daily run): built tool 3 "What can a laser engrave or cut?" (/what-can-a-laser-engrave/), so all three tools are live. Guide: "Best laser engraver for beginners" (slug best-laser-engraver-for-beginners, hub diode-lasers). Why: it was first in the Dec 9 autocomplete list for "best laser engraver for" (project research doc), it has buying intent, and the Jan-Mar beginner season starts within 8 weeks. This run's live Google/Bing autocomplete calls were blocked (WebFetch permission and the network allowlist), so it relied on the Dec 9 autocomplete record. Pain-gap angles used: enclosure, optical vs input power, software lock-in, hidden costs.
  Runner-ups for the next runs: "do laser engravers need ventilation" / "laser engraver for apartment" (pain gap 1), "how much does a laser engraver cost" (gap 4), "best laser engraver for tumblers" (gap 5, still in the gift season), "diode vs CO2 laser engraver", "best laser engraver for small business" (Jan-Mar business season).

## 7. Laser tube / laser source covered for less time than the machine (added 2026-12-14)
- Evidence: OMTech: machines 2 years, tubes and power supplies 1 year (YL/EFR/SPT) or 6 months (other models) (https://help.omtechlaser.com/hc/en-us/articles/32395574971033); Monport GM20: 2 years, 1 year laser source (https://monportlaser.com/products/gm20-fiber-laser-machine); Glowforge business owner lost nine machines to tube failures 2019-2020, replacements carried no separate warranty, ~$1,000 out-of-warranty quote (https://community.glowforge.com/t/a-warning-for-those-considering-a-gf-based-business/71201); new Monport 40W tube fading after ~2 h (https://forum.lightburnsoftware.com/t/i-heard-a-small-pop/91783). 3+ owners/sources, 3 brands.
- Why underserved: product pages headline "2-year warranty"; roundups never mention tube coverage.
- What we do: warranty chart and table column in best-laser-engraver-for-small-business; candidate database field warranty_note (added for OMTech, Monport GM20).

## 8. Engraved stainless steel that rusts later (added 2026-12-15)
- Evidence: Tykma fiber owner, rust spots on annealed 300-series after dishwasher + caustic cleaner (https://sawmillcreek.org/goto/post?id=2762798); fiber-marked high-carbon stainless knife rusts at the mark when wet (https://www.bladeforums.com/threads/fiber-laser-marking-fail-newbie-question.1735640); Snapmaker 10W diode mark on 304 spotted after salt soak (https://forum.snapmaker.com/t/marking-ss-with-10w-laser/25577); xTool support confirms engraving destroys the passivation layer (https://support.xtool.com/article/2793). 3 owners, 2+ brands.
- Why underserved: metal roundups and product pages never mention it.
- What we do: H2 in best-laser-engraver-for-metal. Future guide idea: "how to passivate laser engraved stainless steel".

## 9. Frozen coolant cracking CO2 tubes in unheated garages (added 2026-12-15)
- Evidence: two tubes lost in a UK garage (https://forum.lightburnsoftware.com/t/laser-coolant-freezing-and-breaking-tube/126161); 60W tube cracked at mirror end (https://forum.lightburnsoftware.com/t/tube-cracked-in-freezing-uk-temps/85052?page=2); tube lost when space heater failed (https://forum.lightburnsoftware.com/t/running-a-co2-laser-in-the-winter-freezing-temperatures/157136). 3 owners; brands mostly not named. OMTech K60 operating range 5-35 C.
- What we do: H2 in diode-vs-co2-laser-engraver; "What cools it" table column. Seasonal guide idea (now to Feb): "CO2 laser in a cold garage".

## 10. Non-comparable metal depth claims (added 2026-12-15, adds to gap 2)
- OMTech 30W 0.08 mm, Monport 0.08-0.10 mm per pass, vs SCULPFUN G20 1.5 mm / G60 3 mm and xTool F2 Ultra 1-2 mm relief. Hackster reviewer could not cut 1.5 mm stainless on F2 Ultra (claimed 2 mm). Used in best-laser-engraver-for-metal (chart).

## 11. Enclosed lasers: little headroom and weak built-in fans (added 2026-12-16)
- Evidence: Falcon A1 owners must remove the bottom panel for items over about 5 mm on the honeycomb, then fumes escape; fan underpowered and stops soon after a job (https://forum.creality.com/t/falcon-a1-10w-feeling-a-bit-ripped-off/45537); A1 reviewer needed powered extraction (https://grouchyfarmer.com/2025/06/05/laser-engravers-creality-falcon-a1-review/); Tom's Hardware lists a weak exhaust fan on the A1 Pro (https://www.tomshardware.com/maker-stem/creality-falcon-a1-pro-20-watt-review); A1C head jammed on a bowl rim (https://3dprinting.com/reviews/hands-on-review-creality-falcon-a1c-enclosed-laser-engraver/). Mostly Creality; xTool contradicts itself on the M2 (100 mm sales page vs 26 mm FAQ https://support.xtool.com/article/3324).
- Related: adding a riser turns the P2S (https://support.xtool.com/article/904) and Bambu R1 (https://makers101.com/bambu-lab-r1/) into Class 4 machines.
- Why underserved: "best enclosed" roundups print bed size, never object height or class with a riser.
- What we do: height and class columns in best-enclosed-laser-engraver; database fields max_height_mm, height_note, safety_class.

## 12. Selling is harder than making (added 2026-12-16)
- Evidence: LightBurn forum owners: Etsy "a waste", signs take too long (https://forum.lightburnsoftware.com/t/selling-your-work-who-does-it/103253); 16 laser vendors across 3 shows, sales "just OK" (https://forum.lightburnsoftware.com/t/some-tips-on-craft-shows/186696); no steady customers (https://forum.lightburnsoftware.com/t/im-shifting-my-focus-from-trying-to-sell-to-enjoying-the-craft/184810). 5+ owners.
- Why underserved: brand idea lists quote $55-$160 an hour without design or message time, and skip Etsy's original-design rule and CPSC children's rules.
- What we do: "minutes you can spend" column in what-can-you-make-with-a-laser-engraver-to-sell. Ideas: "can you sell laser cut items on Etsy", "laser engraving pricing guide".

## 13. Plywood that won't cut through in spots (added 2026-12-17)
- Evidence: 50W CO2 owner, WBP-glue 4 mm birch dropped from 10 to 2 mm/s and caught fire (https://forum.lightburnsoftware.com/t/new-batch-of-ply-wont-cut-whats-wrong-with-the-material/153130); 60W CO2 owner, 1/4 in ply attached in patches after two passes (https://forum.lightburnsoftware.com/t/issues-cutting-1-4-plywood-with-60watt/46686); Glowforge (https://community.glowforge.com/t/problems-cutting-plywood/96590); Snapmaker (https://forum.snapmaker.com/t/laser-cant-cut-2-2mm-plywood/12662); several owners in https://forum.lightburnsoftware.com/t/is-this-plywood-unsuitable-for-laser/187366?page=2. 5+ owners, 3+ brands.
- Why underserved: roundups quote a thickness and never mention glue type, knots or grade.
- What we do: H2 in best-laser-engraver-for-wood. Guide idea: "best plywood for laser cutting" (cheap, commissionable materials; check autocomplete).

## 2b. Sales-page thickness vs the same maker's settings page (added 2026-12-17, adds to gap 2)
- Falcon A1 Pro 10 mm "one pass" vs two passes; Falcon CR 10W 12 mm vs 6 mm; xTool M2 10W 8 mm single pass vs two in FAQ 3324; WeCreat Vision 3 mm at 15 vs 7 vs 8 mm/s. Owner/reviewer: CNX A1 Pro 10 mm not through after 7 passes; Snapmaker 10W 8 mm "a lie". Links in best-laser-engraver-for-wood. Database field wood_cut_settings added.

## 14. Bundled or cheap laser glasses nobody can trust (added 2026-12-18)
- Evidence: Make: writer measured a bundled pair (2.5W 450 nm diode) below OD 2 (https://makezine.com/article/digital-fabrication/laser-cutting-digital-fabrication/laser-eye-safety-in-digital-fabrication-protecting-your-vision/); J Tech says every cheap imported pair failed (seller, interested party; https://jtechphotonics.com/?p=1117); Falcon 10W owner doubts an Amazon "OD 6+" label (https://forum.lightburnsoftware.com/t/paranoid-about-these-goggles/95756); Gweike fiber owners unsure about boxed glasses (https://forum.lightburnsoftware.com/t/gweike-included-green-safety-glasses/162974); Ortur/Neje owners distrust bundled pairs (https://forum.lightburnsoftware.com/t/laser-protective-glasses/18813). 4+ owners, 3+ brands.
- Conflict: xTool IR goggles 190-460 nm (support article 631) vs 316-450 nm (Ultimate 3D Printing Store body text); xTool's blue diodes run 445 +/-15 or 455 nm. xTool bundled OD 4+ vs OD 6+ now recommended for 20W and up (article 1443).
- What we do: label-coverage chart and table in laser-engraver-safety; database key safety_glasses.

## 15. Fires when the owner steps away, mostly acrylic (added 2026-12-18)
- Evidence: OMTech 100W (https://forum.lightburnsoftware.com/t/so-this-happened-small-fire/132582); Glowforge x3 (https://community.glowforge.com/t/fire-damaged-glowforge-another-cautionary-tale-of-impatience/89351, https://community.glowforge.com/t/machine-caught-fire-please-help/87491, https://community.glowforge.com/t/glowforge-just-caught-on-fire-glowforge-is-destroyed/34934); 10W diode on MPCNC, hole in MDF, no flames (https://forum.v1e.com/t/laser-danger/34447).
- Why underserved: laser brands recommend CO2 extinguishers (5B:C, no Class A rating); OSHA says CO2 isn't recommended for Class A fires; MIT calls ABC standard.
- What we do: extinguisher table in laser-engraver-safety. Use ABC (or ABC + CO2) advice in every guide.

## 16. Bought the wrong laser type (added 2026-12-19)
- Evidence: diode on clear or mirrored acrylic: Two Trees 40W (https://forum.lightburnsoftware.com/t/acrylic-cutting-help/139743), AtomStack X20 Pro (https://forum.lightburnsoftware.com/t/problem-in-cutting-acrylic/88651), Algo Delta 22W (https://forum.lightburnsoftware.com/t/acrylic-cutting/121719), Bambu 40W module (https://forum.bambulab.com/t/laser-cutting-acrylic-fail/192293). Diode on bare metal: 30W, brass and aluminum (https://forum.lightburnsoftware.com/t/laser-engrave-metal-30w-diode-laser/159315). Fiber on wood: JPT MOPA 60W, no mark or fire on plywood (https://forum.lightburnsoftware.com/t/can-a-jpt-mopa-60w-mark-wood/142948). 6 owners, 5+ brands.
- Why underserved: seller pages list what a machine can do and leave out what it can't; OMTech and Monport fiber pages list no unsuitable materials.
- What we do: "what it can't do" column and H2 in types-of-laser-engravers; finder already routes clear acrylic and bare metal.

## 7b. Stated source life isn't comparable (added 2026-12-19, adds to gap 7)
- K60 600-2,000 h by power level vs P2S 6,000-8,000 h vs K40+ 3,500 h (reseller); fiber 100,000 h; no maker figure found for diode or UV on the product pages read. 7 of 13 pages don't state any. Database field source_life added.

## 17. UV lasers on glass and tumblers: a focus window owners can't hit (added 2026-12-20)
- Evidence: Omni 1 + R5 rotary, tapered glass, letters fine on one side and malformed on the other, cracks at slow speed (https://forum.lightburnsoftware.com/t/omni-uv-laser-with-r5-rotary-poor-edge-engraving-need-advice/186134); 10W UV, skipped letters and marks on the far side of the glass (https://forum.lightburnsoftware.com/t/glass-engraving-problem-uv-10w/166844); JPT 5W UV fill engraving the card under the crystal (https://forum.lightburnsoftware.com/t/5w-uv-engraving-inside-glass-doesnt-fill/187645); Hackster F2 Ultra UV glass "very mixed", rotary failed when tilt "even slightly off" (https://www.hackster.io/news/the-maker-s-toolbox-xtool-f2-ultra-uv-laser-machine-8ebaaea81825); Tom's raised the Omni X head 2-3 mm above auto-focus for a shot glass (https://www.tomshardware.com/maker-stem/commarker-omni-x-review).
- Why underserved: UV roundups sell "glass and crystal" as the headline use and never mention focus tolerance or test-blank waste.
- What we do: H2 in best-uv-laser-engraver; steer tumbler volume to diode/fiber with rotary.

## 3c. 3D crystal engraving is locked to the maker's software (added 2026-12-20, adds to gap 3)
- ComMarker Studio required for 3D subsurface (Maker's Chest Omni X/XE pages); Monport SapphireMark, Windows-only, required for 3D (monportlaser.com UV product page); F2 Ultra UV xTool Studio only (Hackster); XLaserlab E3 Edone, "partial LightBurn" (Wellbots). Used as a table column in best-uv-laser-engraver.

## 18. "Leather" that nobody can identify: chrome-tanned, PU or PVC (added 2026-12-22)
- Evidence: Glowforge owners asking whether craft-store leather is safe (https://community.glowforge.com/t/is-artminds-leather-safe-to-use-in-our-laser/60695), whether faux leather can be cut (https://community.glowforge.com/t/can-you-laser-cut-with-faux-leather-or-similar-material/82743) and whether chrome-tanned is safe, with split answers (https://community.glowforge.com/t/chrome-tanned-leather-safe-on-our-laser-or-not/81956); LightBurn forum patch-settings request for a 12W laser with the material unstated (https://forum.lightburnsoftware.com/t/leather-patch-engraving-settings/129758). Three laser patch-sheet listings read 2026-12-22 don't name the polymer: Stahls, Lone Star Adhesive, World Emblem; xTool's precut patches do say PU. Makers disagree on chrome-tanned: Creality says avoid, Trotec says no chromium (VI) leather, xTool and Epilog don't mention it. 8+ owners, 4+ machine brands.
- Why underserved: "best laser for leather" pages list machines and skip what the leather is made of; patch sellers rarely state PU vs PVC.
- What we do: guide best-laser-engraver-for-leather (done); add "faux leather: PU only, ask for the SDS" and "chrome-tanned: makers disagree" to the what-can-a-laser-engrave tool's leather entries at the next tool update.

## 19. Settings don't transfer between LaserGRBL and LightBurn (added 2026-12-23)
- Evidence (3 owners, AtomStack A5 and two other GRBL diodes, 2021-2025): better images and faster burns in LaserGRBL than LightBurn on an AtomStack A5 (https://forum.lightburnsoftware.com/t/why-am-i-getting-better-results-on-lasergrbl-instead-of-lightburn-why-is-this/42333); only 100% power works in LightBurn vs 25% in LaserGRBL, explained by speed above the firmware limit plus variable power mode (https://forum.lightburnsoftware.com/t/power-settings-are-not-the-same-as-grbl/48260/11); 10W diode needs 3 extra passes for 3 mm ply in LightBurn with the same settings, unresolved (https://forum.lightburnsoftware.com/t/lightburn-lasergbrl/186292). LightBurn's GRBL guide: match $30 to S-Value Max, enable $32=1 (https://docs.lightburnsoftware.com/2.1/Guides/GRBLConfiguration/).
- Why underserved: comparison pages list features and never mention that switching programs resets your settings library.
- What we do: section in lightburn-vs-lasergrbl; any settings advice labelled a starting point with "run a fresh test grid".

## 20. Acrylic colors a diode won't cut: white, blue, mirrored, clear (added 2026-12-27)
- Evidence: Elegoo Phecda 20W owner, white etched but wouldn't cut (https://forum.lightburnsoftware.com/t/will-it-cut-elegoo-phecda-20w-blue-laser/148147); xTool D1 Pro 20W owner, mirrored 3 mm melted (https://forum.lightburnsoftware.com/t/cutting-3mm-mirrored-acrylic-with-20w-diode-laser/105325); Bambu H2 40W owner, acrylic burned and cracked (https://forum.bambulab.com/t/laser-cutting-acrylic-fail/192293); 5W owner couldn't mark clear (https://forum.lightburnsoftware.com/t/using-5w-diode-laser-for-engraving-cutting-2-3-mm-acrylic/54149); 10W owner, extra passes no deeper on black (https://forum.lightburnsoftware.com/t/deep-engraving-acrylic-with-a-10w-diode/189432). 5 owners, 4 brands.
- Makers: xTool article 555 says clear, white and blue can't be cut by a blue diode; Creality's Falcon2 table cuts red/yellow/green transparent in 2-3 passes. Sales pages say "acrylic" without the color limit (AtomStack, Falcon2 Pro).
- What we do: guide can-a-diode-laser-cut-acrylic (color table, claims vs settings); possible database field acrylic_cut ("black/opaque only" vs "any incl. clear") for the finder.

## 21. Soft add-on enclosures: weak stock fans and leaks (added 2026-12-28)
- Evidence: Creality Protective Cover buyer on Creality's page: "the fan doesn't pull smoke very well", another says the frame joints don't hold (https://crealityfalcon.com/collections/falcon2-pro-laser-engraver-and-cutter/products/protective-cover-for-laser-engraver); Falcon owner on Creality's forum, Dec 4, 2026: air "very poor" after 3 min of wood engraving at full fan speed (https://forum.creality.com/t/falcon-10w-laser-engraver-enclosure/54979); Ortur Enclosure 2.0 owner smells burnt rubber a day later, little suction at the front (https://forum.lightburnsoftware.com/t/clearing-out-the-exhaust-fumes/98475); Snapmaker owners: stock fan can't push a 4 m hose, enclosure leaks too much for a weak fan (https://forum.snapmaker.com/t/exhaust-is-nog-strong-enough/27769). 4+ owners, 4 brands.
- Why underserved: listicles quote fan RPM, never CFM; none says the tent is not Class 1 or that windows have no OD rating.
- What we do: cheap-laser-engraver-enclosure (fit column, fan-in-box column, inline fan cost in the setup math); database "enclosures" list with fan_included, class1_claim, window_od.

## 22. Camera overlay doesn't match where the laser burns (added 2026-12-29)
- Evidence: Atomstack Swift 7W + add-on camera, marks "noticeably misaligned" away from one corner after calibration (https://forum.lightburnsoftware.com/t/title-camera-alignment-inaccurate-across-workspace-despite-successful-calibration-atomstack-swift-7w-longer-usb-camera/194034, Nov 2026); OMTech 80W + Ruida, engraving "several millimeters below" the overlay (https://forum.lightburnsoftware.com/t/camera-overlay-does-not-match-actual-engraving-omtech-80w-ruida-lightburn-2-1-03/191507, Jul 2026); Two Trees TTS-55 "off by a substantial amount" (https://forum.lightburnsoftware.com/t/two-trees-tts-55-laser-doesnt-align-after-camera-calibration-and-alignment/103277); Glowforge Pro calibration reports offline (https://community.glowforge.com/t/glowforge-pro-operates-and-is-online-but-says-offline-during-camera-calibration/119970). 4 owners, 4 brands.
- Why underserved: makers sell the camera as the easy feature; none publishes corner-to-corner placement accuracy (TOOCAA's "<0.5 mm at center" is the only figure seen).
- What we do: section in easiest-laser-engraver-to-use; future database field `camera_accuracy_mm` when a maker publishes one; fix tips (recalibrate at material thickness, absolute coordinates, test mark).
