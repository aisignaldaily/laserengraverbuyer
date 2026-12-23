# Revenue log

Dated record of revenue improvements (what changed and why). Newest at the bottom.

- 2026-12-13: Golden rule added to CLAUDE.md; weekly revenue review scheduled.

## 2026-12-13: revenue review (manual, in chat)
- Demand: xTool X1 (5-laser platform, 55W CO2) shipping since Oct 29; M2 color laser; F2 Ultra UV; xTool New Year sale advertised. Jan-Mar = 'start a laser business' and beginner season.
- Google autocomplete "xtool x1": price, review, dimensions, x1 vs p3, release date.
- Money: 3 live guides; xTool (6-8%, 30-day) is the main program; apply at 8-10.
- Changed: priority topics below.

## 2026-12-13: daily run
- Published "xTool X1 vs P3" (co2-lasers): highest-ticket xTool comparison on the site, from the revenue-review priority list; xTool is the best program (6-8%, 30-day cookie). Includes cheaper OMTech/Monport alternatives so non-xTool buyers still have a click.
- Published "How much does a laser engraver cost?" (setup-safety): buying-intent topic for the Jan-Mar beginner season; every product row links the maker store; year-one cost chart; links to the finder, profit calculator and X1 vs P3.
- Database: added xTool X1 and P3; re-checked 9 products (prices, included items, stock) on Dec 13. Linked the cost guide from the beginners and ventilation guides.
- Live guides now 5; affiliate applications are due at 8-10 guides (about 2 more runs at 2/day).

## 2026-12-13 (computer on): Search Console + Bing Webmaster check
- Google: indexing report still processing; sitemap read Dec 13, 21 URLs.
- Sitemaps submitted and read on both Google and Bing. Bing: 0 impressions yet. Nothing to fix; next check at the weekly review.

- 2026-12-14: Bing demand check (computer on). Added priorities from search volumes; see CLAUDE.md 'Demand check' and topic-log.md.

## 2026-12-15: daily run
- Published "Best laser engraver for metal" (fiber-uv-lasers, hub was empty) and "Diode vs CO2 laser engraver" (co2-lasers). Both point to machines from $439 to $4,299 with maker links, and cross-link the finder, profit calculator and material tool.
- Database: 9 machines added (ComMarker B6 and B6 MOPA, OMTech 50W and MOPA 30W, xTool F1 Ultra, Creality T1, Falcon2 40W and Pro S, Bambu R1) and 13 re-checked, so the finder has more results to show.
- Small-business guide: added a stock note because Monport's GM20 page marks its versions unavailable; points to the OMTech instead.
- Live guides: 9. Affiliate applications are due at 8-10 guides, so this needs Raheel now.

## 2026-12-16: weekly revenue review
Found:
- Demand: live Google/Bing autocomplete was blocked again (WebFetch would not open suggestqueries.google.com or api.bing.com), so no fresh suggest data; used WebSearch. The 3D printers hub (Bing "3d printer" 124.2K impressions, Dec 14 check) had 1 guide and no tool. Search results for "3d printer cost per print" are maker calculators and blogs (Prusa, Snapmaker, Flashforge, Qidi, eufyMake).
- News: xTool runs Christmas and New Year sale pages. The New Year page showed savings labels only (P2S "Save $1,100", F1 Ultra "Save $600", S1 10W "Save $250") with no final prices or end date readable. The X1 product page showed "Out of Stock" beside Single CO2 and CO2 + Diode Galvo and no readable prices, and its launch offers ended Dec 6. So no xTool price could be re-checked today and no Price check line or products.json entry was changed.
- Program terms read today (nothing applied for):
  - xTool: "up to 6% (4%-6%)", cookie and network not stated on https://www.xtool.com/pages/affiliate-program. This is lower than the 6-8% we had. Awin lists an xTool DE program with a 30-day cookie (https://ui.awin.com/merchant-profile/54429); we did not find a US xTool program on Awin.
  - OMTech: 4% per sale, 30-day cookie, listed on FlexOffers (https://www.flexoffers.com/affiliate-programs/omtech-laser-affiliate-program/). No Awin listing found.
  - Bambu Lab: on Awin, 15-day cookie, "different commission rates on selected products", rate not published (https://ui.awin.com/merchant-profile/46345).
  - Creality: Impact for new partners, Awin "for existing & preferred publishers" (https://www.creality.com/pages/affiliate-program); Awin profile says 1%-8%, 30-day cookie (https://ui.awin.com/merchant-profile/97013).
  - Anycubic: starts at 5% plus bonuses, 60-day cookie, Impact or Awin (https://store.anycubic.com/pages/affiliate-program).
  - Elegoo: "5%+" on its own page, which names ShareASale and Impact (https://us.elegoo.com/pages/elegoo-affiliate-impact-awin); Awin profile says from 5%, 30-day cookie (https://ui.awin.com/merchant-profile/61127).
  - LayerLine: 5% on all sales, 30-day cookie, Awin (https://ui.awin.com/merchant-profile/127141).
  - Some of these pages came back as stored copies (Awin profiles dated late October), so confirm the terms inside the Awin dashboard before joining.
- Competitor gap: Prusa's price calculator takes a g-code file, labor, markup and machine payback but has no per-printer power presets and no sourced default prices. Ours is simpler and shows where each default comes from.

Changed:
- New tool: /3d-printer-cost-per-print-calculator/ (src/pages/3d-printer-cost-per-print-calculator.html). Inputs are all the reader's own; defaults are sourced: $17.99 per 1 kg Bambu PLA Basic at B&H (Dec 16, out of stock that day), 18.16 cents/kWh from EIA's table (August 2026 data as fetched Dec 16; the Dec 14 guide recorded 18.17 for September, so EIA's page or our copy may differ by a month), and Bambu's own average-watts figures (A1 mini 80, A1 95, P1S/X1C 105, P1P 110, X1E 185, H2D 197). Failure rate and printer lifetime start at 0 because we found no sourced figure. Why: gives the highest-demand hub a tool, and it links to the 3D printer vs laser guide and the profit calculator, which point at commissionable machines.
- Linked it from tools.html (title and description widened to cover 3D printers), the 3D printers hub page, the profit calculator and the 3D printer vs laser engraver guide (one sentence; no prices touched, so the updated date stays Dec 14).
- CLAUDE.md affiliate line: added today's terms and which programs are on Awin. topic-log.md: new priority list.
- Checked: the finder and material tool read data/products.json at build time, so the 9 machines added Dec 15 already appear there. No change needed.

Watch next week:
- Whether xTool's X1 and P3 pages show prices and stock again; then refresh X1 vs P3 with a dated Price check.
- Bambu's Christmas price list ends January 5, 2027; the 3D printer vs laser guide quotes it and needs a refresh after that date.
- Search Console: impressions for the new calculator and the 3D hub.

## 2026-12-16: daily run
- Published "What can you make with a laser engraver to sell" (laser-business) and "Best enclosed laser engraver" (diode-lasers). The first leads into the profit calculator, small-business guide and the xTool M2; the second compares 11 machines from $269 to $2,999 with store links.
- Database: 4 machines added (Creality Falcon A1C, SCULPFUN E1 Pro, WeCreat Vision, xTool S1 40W), 6 re-checked, with object height and laser class fields.
- Added links from the small-business, ventilation and beginner guides.
- WeCreat is not on the affiliate list yet; worth checking for a program.
- Live guides: 11. The site is past the 8-10 guides needed for affiliate applications (needs Raheel).
## 2026-12-17 Anycubic US approved on Awin (mid 129417)
Added /go/anycubic (store.anycubic.com home; check destination domain before first use). No Anycubic mentions on the site yet: use it in the 3D printer hub guides.

## 2026-12-17 Awin demand-vs-commission scan (Google and Bing autocomplete, 6 seeds)
Both engines agree on: 3D printer for beginners / kids / home use (Bing adds small business, multicolor, car parts), robot vacuum for pet hair / carpet / hardwood, pickleball paddles and shoes, standing desk and mattress head terms, e-bike for seniors / adults. Best fit for us: 3D printer long tail here (Anycubic approved; Bambu, Elegoo, Creality pending), then air purifiers (homepowerandair), robot vacuums as a possible lawnandpoolrobots hub, Hydragun for Stillwater. Hold: e-bikes (injury liability, crowded), mattresses (health-flavoured demand). No volumes pulled; autocomplete shows what people type, not how many.

## 2026-12-17 Amazon Associates: decision to wait (revisit in weekly review)
Amazon's rate page (stored copy Dec 16): Home Improvement, Home, Sports, Tools 3%; Kitchen 4.5%; Health and Personal Care 1%; all other 4%. Cookie 24 hours (cart items can extend it). New accounts need 3 qualifying sales in 180 days or are closed. Required line: "As an Amazon Associate I earn from qualifying purchases". Email-link and price-display rules not verified (policies page did not load). Decision: do not join until a guide gets steady clicks on a product no brand program covers and traffic makes 3 sales in 180 days realistic; Raheel does the tax and sign-in. Brand programs on Awin/CJ pay 5%+ with longer cookies.

## 2026-12-17: daily run
- Published "Best laser engraver for wood" (diode-lasers): 11 machines from $439 to $2,999, each linked to a store; includes a 10W vs 40W payback table that makes the case for the higher-ticket machine only for weekly cutters. Linked from the enclosed and diode vs CO2 guides.
- Database: added xTool M2 20W and 40W and OMTech K40+; re-checked 10 machines; new wood_cut_settings field. The finder picks these up.
- xTool's M2 page marked all wattages out of stock; All American Print Supply lists them in stock. Recheck before pushing M2 traffic.
- Live guides: 13.

## 2026-12-18 Awin approvals check and /go/ click-test
Awin dashboard 18 Dec: 8 joined, 20 pending, 1 rejected. Pending for this site: Creality, Bambu Lab, Elegoo, Layerline, Xlaserlab. Click-tested /go/anycubic: lands on store.anycubic.com. No Anycubic guide link yet; use it in the 3D printer hub.

## 2026-12-18: daily run
- Published "Laser engraver safety for beginners" (setup-safety): first guide chosen from our own Search Console queries. Eight glasses linked to stores ($25-$70), plus extinguishers and a kit-cost table that steers beginners to enclosed machines and the finder.
- Linked from the ventilation, enclosed, metal and beginner guides. New database key safety_glasses (8 pairs).
- Live guides: 14.

## 2026-12-19: daily run
- Published "Types of laser engravers: a buying guide with real prices" (setup-safety): 13 machines from $242 to $4,299, each linked to a store, with a dual machine vs two machines table. It sends readers to six narrower money guides and the finder.
- Linked from the beginner, diode vs CO2 and metal guides.
- Database: added Falcon CR 5W, ComMarker Omni XE and xTool F2 Ultra UV (the UV category had one machine); re-checked 16; new source_life field.
- Falcon A1C now has a Basic version without the AI camera at $242; the AI camera version quoted in the enclosed guide is still $269. Falcon A1 ($439) was on pre-order.
- Live guides: 15.

## 2026-12-23
- Published lightburn-vs-lasergrbl (both-engine phrase). Its machine table sends diode buyers to commissionable makers (Creality, Ortur, AtomStack, SCULPFUN, xTool), and it links the finder, beginner picks and cost guide. Added Ortur LM3 to products.json (Ortur has an affiliate program; check terms at the next review).
- Fixed a factual error in lightburn-vs-xtool-studio (LightBurn no longer supports Linux after 1.7). Why: accuracy is what keeps AI answer engines citing us.
