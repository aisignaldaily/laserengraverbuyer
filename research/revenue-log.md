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

## 2026-12-23: weekly revenue review
Found:
- Autocomplete: Google and Bing suggest URLs refused again (proxy 403, WebFetch blocked). The bank's last live pulls are Dec 21 and 22, so no STALE BANK line. Details and the new priority list are in topic-log.md.
- Prices and stock, fetched today (several pages came back as copies saved Dec 22 or 23):
  - Creality Falcon A1C: Basic (no camera, can't be added later per the FAQ) $242, reg. $269, "Full in stock now is the US region" (https://www.crealityfalcon.com/products/creality-falcon-a1c-laser-engraver). With AI camera $269 for 5W, reg. $299 (https://www.crealityfalcon.com/products/creality-falcon-a1c-laser-engraver-with-ai-camera) and $339 for 10W (https://www.crealityfalcon.com/pages/falcon-a1-series). So both flagged numbers were right: $242 is the Basic and $269 is the 5W camera version.
  - Creality: Falcon A1 $439 (reg. $599), A1 Pro $835 (reg. $1,099), Falcon2 22W $549, Falcon2 40W $639, Falcon2 Pro from $849, CR 5W $99, T1 from $1,999 (https://www.crealityfalcon.com/collections/laser-engravers). The A1 page shows Add to cart and no pre-order label.
  - xTool lineup page: X1 from $3,499, P3 from $6,599, P2S from $2,999, M2 from $499, F2 from $1,299, F1 Ultra from $2,999, F2 Ultra from $4,299 (https://www.xtool.com/pages/xtool-laser). The F2 was $1,149 in our Dec 11 beginner guide.
  - xTool M2 stock: the M2 page shows $499 (reg. $599) under "Christmas Sale" with a Shop now button and no stock text, so the Dec 17 "out of stock" note could be neither confirmed nor cleared (https://www.xtool.com/pages/xtool-m2-color-craft-laser-cutter-engraver). xTool's C1 vs M2 post lists 20W at $899 and 40W at $1,299, above the $849 and $1,149 retailer prices in our wood guide (https://www.xtool.com/blogs/buyer-guide/xtool-c1-vs-m2, copy of Dec 19).
  - xTool X1 stock: the product page labels every configuration "Out of Stock" and also says "Order today, ships in 5-7 business days"; dollar amounts didn't render (https://www.xtool.com/products/xtool-x1-laser-cutter-and-engraver, copy of Dec 22).
  - Glowforge Aura fell from $999 to $799 (reg. $1,199) and is sold out; Spark $899, sold out; Craft filter $399, sold out, cartridge $129 (https://shop.glowforge.com/products/glowforge-aura, /glowforge-spark, /glowforge-craft-filter).
  - Unchanged: AtomStack A24 Pro $459 (reg. $799, 12-month warranty stated), SCULPFUN E1 Pro $799 (reg. $949), WeCreat Vision Rotary Pack $1,290 (Basic $1,090 shows 0 left), OMTech Polar Lite $1,899.99 (ships in 1 business day), P2S $2,999 at Woodcraft, Bambu R1 $2,499 at Ultimate 3D Printing Store, Anycubic Kobra X $299 (reg. $399, "Ships in 24 hours", https://store.anycubic.com/products/kobra-x).
- News: Creality Falcon T1C (15W diode + 5.5W IR, 120 x 120 mm, $1,199 pre-order, $1,699 list, no ship date) per https://makers101.com/creality-falcon-t1c/. AtomStack recalled the P1 in the EU only, over a bypassable lid interlock and bottom plate (https://atomstack.com/pages/recall-atomstack-p1-european-union); we don't list the P1. No US CPSC recall of a desktop laser engraver turned up. xTool's C1 is a blade cutter with no laser, out of scope.
- Program terms read (nothing applied for):
  - WeCreat: up to 8%, 90-day cookie, paid 45 days after the order, Impact or Awin (https://wecreat.com/pages/affiliate-program). Awin profile 64056 says basic 5%, up to 10%, and gives both 60 and 90 days (https://ui.awin.com/merchant-profile/64056, copy of Oct 14).
  - Creality Falcon (laser store): Awin 69964, 30-day cookie, rate not shown (https://ui.awin.com/merchant-profile/69964); own page says up to 10% and names ShareASale merchant 150021 (https://www.crealityfalcon.com/pages/affiliate-collaboration-for-partners). The Awin "Creality" application pending since Dec 18 may be the 3D printer program (97013), not this one.
- Competitors: AtomStack's "start a laser engraving business in 2026" post has break-even formulas and a 10-product table; it lacks fee amounts, licence detail and cross-brand prices. We have no guide for that phrase yet. Exploding Topics lists "laser engraver" at 110K searches, +36%, status "peaked" (https://explodingtopics.com/topic/laser-engraver).

Changed:
- best-laser-engraver-for-beginners.md: full price and stock refresh to Dec 23 (it was the oldest money page, Dec 11, and Jan-Mar is beginner season). Title cut from 95 to 55 characters. Added the $242 Falcon A1C Basic as a twelfth row and a pick; Aura $999 to $799 and both Glowforges marked sold out; F2 $1,149 to $1,299; year-one Aura total $1,548 to $1,348; A24 Pro regular price and warranty filled in; row links now go to product pages instead of collection pages; price chart redrawn; "What changed" line added.
- best-enclosed-laser-engraver.md: refresh to Dec 23. A1C row now shows Basic $242 and camera $269/$339 with both links; Price check line and a new "cheapest enclosed laser engraver" FAQ; Aura $799; R1 row links a US seller at $2,499 instead of a September write-up; M2 stock sentence rewritten to what the page shows now; S1 price labelled Dec 16 because xTool's S1 page failed again.
- xtool-x1-vs-p3.md (our top Search Console query): dated stock and price line under the intro. `updated` left at Dec 13 because the other prices in it weren't re-checked.
- best-3d-printer-for-beginners.md: Kobra X cell (our one tracked link, /go/anycubic-kobra-x) changed from "copy undated" to "re-checked Dec 23". `updated` left at Dec 17.
- data/products.json: 22 entries re-dated to Dec 23 with the prices above; Aura 999 to 799; stock notes for Aura, Spark, M2, X1, Falcon A1. The finder shows these. Tested the finder and both refreshed guides in Chromium at 390 px: no console errors, no sideways scroll.
- CLAUDE.md: WeCreat and Creality Falcon terms added. topic-log.md: new priority list led by "how to start a laser engraving business".

Needs Raheel:
- Awin: request to join WeCreat (64056) and Creality Falcon (69964), and check whether the pending "Creality" request is 97013 or 69964. The Falcon A1 is our beginner pick and the Vision is our tall-object pick, and neither link earns anything today.

Watch next week:
- Bambu's Christmas prices end Jan 5, 2027: refresh the two 3D printer guides after that.
- xTool's Christmas Sale labels have no end date; re-check M2, F2, P2S, X1 and P3 once the sale banner changes, and the X1 stock labels.
- how-much-does-a-laser-engraver-cost.md still carries the Aura at $999 and Dec 13 stock notes; it's next in the refresh queue.
- Suggest URLs: the 3D printer pull turns 7 days old on Dec 24.

## 2026-12-25 Awin check (scheduled)
Gmail: Xlaserlab (aid 118933) join request rejected by Awin on Dec 25 (reason in mail cut off at "URL is..."; likely the site URL). Do not reapply on Awin; use xTool, OMTech and WeCreat instead. Chrome is signed out of Awin (redirects to id.awin.com), so the dashboard Joined and Pending tabs were not read. Mail status for the other 16 Dec requests: approved and already wired = EcoFlow, BLUETTI US, Plunge Chill; no mail yet for Sunlighten, Sweat Kingdom, JNH Lifestyles, Ice Barrel, Aquavoss, Segway Navimow.

## 2026-12-28 (daily run)
- Published "Cheap laser engraver enclosure" (setup-safety): accessory buyers are a cheap add-on sale for Creality (Awin), AtomStack, xTool and Ortur, and the guide routes "no laser yet" readers to the enclosed Falcon A1 ($439), a higher-ticket commission. Added an "enclosures" list to data/products.json so a future finder filter or accessory table can reuse it.

## 2026-12-29
- Published "easiest laser engraver to use" (beginner season starts Jan 1). Two 5-of-5 picks are on Awin-hosted or commissionable programs: WeCreat (Awin mid 64056) and TOOCAA (program not checked yet: check whether TOOCAA runs an affiliate program at the next weekly review, since the Nova is now a top pick).
