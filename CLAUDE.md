# Laser Engraver Buyer (laserengraverbuyer.com)

Affiliate review site: diode, CO2, fiber and UV laser engravers and cutters, setup and safety, and running a small engraving business. Owner: Raheel. All site email (hello@laserengraverbuyer.com), notifications and questions go to raheelsohail@gmail.com. Timezone America/Chicago. Sister sites: stillwaterandsteam.com, teeroomjournal.com, lawnandpoolrobots.com, homepowerandair.com, laserengraverbuyer.com, waterfilterbuyer.com (do not cross-link heavily).

## How the site works
- Static site. Edit sources, run `python3 build.py`, commit BOTH sources and `public/`, push to `main`.
- Cloudflare Pages serves `public/` (no build command). Pushing to `main` deploys in ~1 minute.
- `src/pages/*.html`: page bodies with front matter (title, description). `{{guides:<hub>}}`, `{{guides:all}}`, `{{latest:N}}` insert guide cards.
- `src/guides/<slug>.md`: articles. Front matter: title, description, hub (diode-lasers|co2-lasers|fiber-uv-lasers|laser-business|setup-safety|3d-printers), type (Buying guide|Comparison|How-to|Deals|Review), date, updated (YYYY-MM-DD), minutes, optional `draft: true`.
- `data/products.json`: the product database (brand, model, price, specs, official URL, source URLs, date checked). Guide tables and the tools use these numbers. Update a product's entry when you re-check it.
- `static/`: style.css, favicon, robots.txt, `_redirects` (affiliate short links `/go/<name>`). `ga_id.txt` holds the Google Analytics ID.
- `social/<slug>.md`: social kit per guide (not published). `research/`: not published.
- Commit as "Laser Engraver Buyer" <aisignaldaily.news@gmail.com>; push with `git -c push.negotiate=true push origin HEAD:main`.

## Content rules (non-negotiable)
- Author byline is Raheel (real person). Never invent personas, testimonials, reviews, or claim hands-on testing that did not happen. Say "researched from specs, prices and owner feedback" unless Raheel tried it.
- Every price, spec and warranty is checked against its source on the day of writing; link sources.
- Affiliate links only through `/go/<name>` redirects once a program approves us; otherwise link to the brand or retailer page without tracking.
- Disclosure near the top of every page (template handles it). Discount codes only if provided by the brand or network. Never offer cashback or rebates from our commission.
- Never bid on brand names in paid ads.
- Guides are published on a schedule and not read by a person first; the How we review page says so. Keep it true.

## Golden rule: keep growing revenue, all done by AI (Raheel, 2026-12-13)
Act as this site's revenue strategist, not just its writer. Every run, and in the weekly revenue review, look for ways to earn more within the honesty rules above:
- Demand: follow search trends, autocomplete, Bing keyword volumes, the season calendar and news (new models, price drops, recalls, policy changes) and move the topic list toward what people are searching and buying now.
- Money per visitor: favour commissionable products and programs with better rates or longer cookies; add or improve calculators, comparison tables, "Price check" lines and internal links that move readers toward a buying decision; fix pages that get impressions but few clicks (title, answer-first opening).
- New income where honest: lead gen for installed products, email list, new pages or hubs that the data supports. Never fake reviews, scarcity, discounts or testing.
- Do the improvement yourself (pages, tools, topic lists, CLAUDE.md, pain gaps) and log it in research/revenue-log.md with the date and why. Only contact raheelsohail@gmail.com when something needs Raheel: an affiliate application or terms, payment, a password or sign-in, a domain, or a decision that can't be undone.
- When Raheel says "my computer is ON", also do the research that needs his signed-in Chrome (Search Console, Bing Webmaster, affiliate dashboards) and act on it.

## Site-specific rules
- Safety in every guide: fumes and ventilation (vent outdoors or use a rated extractor), eye protection matched to the wavelength, fire risk (never leave a running laser unattended), and materials never to laser (PVC/vinyl and other chlorine-containing plastics, among others; cite the maker's list).
- Laser power: say whether a figure is optical (output) or electrical (input) power as the maker states it. Cutting-depth and speed figures are the maker's claims, attributed.
- Settings advice quotes the maker's material settings library, labelled as a starting point.
- Business/profit math is an example with assumptions shown, never a promise of income.
- Skip weapons/gun engraving topics.

## 3D printers hub (added 2026-12-14, from Bing Webmaster demand)
Bing (3-month impressions): "3d printer" 124.2K (54.1K US) vs "laser engraver" 5.9K. The head term belongs to big publishers; win the maker/small-business crossover long tail: "3d printer vs laser engraver" (which to buy first), "best 3d printer for beginners", "best 3d printer for small business / Etsy", "Bambu Lab A1 vs P1S" (check current models), "multicolor 3d printer", "3d printer cost per print", "do 3d printers need ventilation", "xTool/Creality laser + 3d printer combos". Programs: Bambu Lab (Awin, 15-day cookie), Creality, Elegoo, Anycubic, LayerLine marketplace (Awin, 5%, 30-day). Same honesty rules: speed and quality figures are the maker's claims; ventilation and fume notes in every guide. At most 1 in 3 new guides on this site is a 3D printer guide until it proves itself in Search Console.

## Affiliate programs (apply at 8-10 guides)
xTool (up to 6-8%, 30-day), OMTech (4%, 30-day), Glowforge (~$75/sale), The Maker's Chest (5-10%), Xlaserlab (5%, 90-day), Creality Falcon, Atomstack, Sculpfun, LaserPecker (check terms on each program page). Amazon only as backup.
Terms re-read 2026-12-16 (program pages; details and URLs in research/revenue-log.md). Awin account approved Dec 16, so Awin-hosted programs come first: Anycubic (5%+, 60-day, Awin or Impact), Elegoo (from 5%, 30-day, Awin), LayerLine (5%, 30-day, Awin), Creality (1-8%, 30-day, Awin for 'existing and preferred publishers', else Impact), Bambu Lab (Awin, 15-day, rate varies by product and is not published). xTool's own page now says 4-6% (not 6-8%) and names no network or cookie; OMTech 4%, 30-day is listed on FlexOffers, no Awin listing found.
Terms read 2026-12-23 (nothing applied for; URLs in research/revenue-log.md): WeCreat is on Awin (mid 64056: basic 5%, up to 10% for high performers; its Awin profile says both 60 and 90 days) and Impact; WeCreat's own page says up to 8%, 90-day cookie, paid 45 days after the order. Creality Falcon (crealityfalcon.com, the laser store) is Awin mid 69964 with a 30-day cookie, rate not shown publicly; its own page says up to 10% and names ShareASale merchant 150021. This is a different program from the Creality 3D printer one (Awin 97013). Both forbid putting affiliate links straight into search ads.
Price watch (2026-12-30 weekly review): the OMTech Polar Lite 55W rose from $1,899.99 to $2,199 (bundle $2,499); it's the CO2 pick in eight guides, all corrected that day. When a guide mentions it, re-check it against the K60 ($1,299.99) and Bambu R1 ($2,499). xTool product pages hide dollar amounts from our fetches: use the "from" prices on https://www.xtool.com/pages/xtool-laser and say so. Topic order: research/topic-log.md, PRIORITY 2026-12-30.

## SEO / AEO checklist for every guide
Searcher-wording title and H2s (from Google/Bing autocomplete); answer-first sentence under the title and every H2; one ORIGINAL cross-brand table (8-12 products, each row sourced, drawn from data/products.json); who should skip it (format varies per the Voice section); true cost-to-own math with assumptions shown; FAQ in searcher wording (bold questions or H3s under an "FAQ" H2); 3-5 internal links including the matching tool; visible updated date; sources. Never pad or duplicate; drop a weak topic.

## Pain gaps
Before choosing a topic, read research/pain-gaps.md (when present). Prefer its topics and add its table columns where they apply.

## Launch plan
Launch target: 30 guides, a product database and the tools. The daily task writes two guides per run until 10 guides are live, then one per run until 30 and after; refresh the oldest guide (30+ days) on Tuesdays and Saturdays. Email raheelsohail@gmail.com only if something fails.

## Topic value check (Raheel's standing rule, added 2026-12-11)
Before writing ANY guide, pick the topic with the most search value, not just the next one on a list:
1. Start from the saved topic bank: research/topic-log.md (and pain-gaps.md) hold earlier autocomplete pulls, chosen phrasing and runner-ups. If a pull for this topic area is 7 days old or less, reuse it and pick the best unused runner-up. Pull fresh Google and Bing autocomplete for 3-5 seeds (affiliate-keyword-research skill: open the suggest URLs in the browser, or WebFetch them) only when the area has no recent pull, the notes are older than 7 days, or the bank has no unused topic that fits the season. Always save each new pull in topic-log.md with the date, the phrasing seen on both engines, the pick and the runner-ups. The weekly revenue review refreshes the seeds for the main hubs, so each site's bank is re-pulled at least once every 7 days. If Chrome is unavailable and the bank is older than 7 days, still publish from the bank, but add a line 'STALE BANK <date>' to research/topic-log.md so Raheel is reminded in the main chat.
2. Prefer topics that appear on BOTH engines, show buying intent ("best", "vs", "worth it", "for [use]", "under $X"), and that a small site can win (specific, long-tail) over broad head terms.
3. Check that the topic is not already covered on the site (no duplicates; refresh instead).
4. Use the exact searcher wording in the title, H2s and FAQ questions, and answer each in the first sentence (for AI answers: Google AI Overviews, Bing Copilot, ChatGPT).
5. Record the chosen phrasing and the runner-up topics at the end of research/pain-gaps.md or research/topic-log.md so later runs skip them or pick them up.

## Season calendar (added 2026-12-11; our planning estimates, confirm with Google Trends when in doubt)
Oct-Dec: gift and small-business holiday demand (tumblers, ornaments, Etsy sellers). Jan-Mar: "start a laser engraving business", beginner and budget guides. Year-round: safety, ventilation and diode vs CO2.
When two candidate topics score about the same in the Topic value check, pick the one whose season is now or starts within 8 weeks (Google needs weeks to rank a new page).

## Build features (added 2026-12-11; keep them working)
build.py imports extras.py: social card images per guide (static/og/, committed; regenerated when a title changes), "Keep reading" related guides, real sitemap lastmod dates, /feed.xml, /llms.txt, WebSite/Organization/ProfilePage schema. Commit static/og/ with each new guide. Do not remove these.

## Money checklist for every guide (added 2026-12-11)
- Lead with the buying-intent answer, then the comparison table; every product row links the maker or retailer page (or /go/ once approved) so a click is one step away.
- Add a "Price check" line with the date and the cheapest place we found (maker or retailer), never invented discounts.
- Link the matching tool and 1-2 related guides (keeps readers on the site, which matters for ads later).
- Prefer topics with commissionable products (online sellers with affiliate programs listed above) over dealer-only products.
- One ORIGINAL visual per guide, drawn in code from the guide's own sourced numbers (inline SVG in the markdown, or a PNG made with Pillow saved under static/img/<slug>-*.png): e.g. run-time or cost-over-5-years bars, a sizing diagram, a room/clearance diagram. Give it alt text and a one-line caption with the source. Never copy brand photos unless a program supplies them for affiliates.
- Topic clusters: each hub gets one pillar guide plus narrow guides that link up to it; link new narrow guides to the pillar and the pillar back to them.

## Every-guide gate (added 2026-12-12; must pass before publishing or refreshing)
Why: Google's 2026 core updates hit affiliate sites hardest. The losers were templated "best X" roundups and spec-scraped pages that add nothing the maker couldn't write. Winners had original data, useful tools and front-loaded answers. AI answer engines cite pages that answer in the first ~100 words, are fresh, and are mentioned elsewhere. If a guide can't pass this gate, skip the topic.
1. Pain gap (required): use at least one relevant pain gap from research/pain-gaps.md as a table column, an H2 section or the guide's angle (e.g. fan noise, subscription cost, warranty fine print, fumes, waste water). Summarize the owner-complaint pattern in our own words with the evidence links. Never call it our testing. If no pain gap fits, note why in research/topic-log.md. If you find a new recurring complaint (3+ owners, 2+ brands), add it to pain-gaps.md.
2. Information gain (required): before writing, read the top 3-5 results for the exact query (WebSearch/WebFetch) and list in topic-log.md what they lack. The guide must add at least two of the following:
   - an original cross-brand table with a column the top results don't have;
   - cost-to-own math with assumptions shown;
   - a "what each brand says" table where sources disagree;
   - the owner-complaint pattern;
   - a worked example or calculator link;
   - a clearly labelled "What we couldn't verify" line.
   No spec dumps; no "best X under $Y" list without its own data.
3. Answer first (AEO): the first 100 words answer the exact search question with a specific number or recommendation and who it fits. Every H2 is a searcher question answered in its first sentence. FAQ uses searcher wording (FAQPage schema comes from the build). Numbers carry units and a linked source.
4. Freshness: visible updated date; refreshes re-check every price, spec and link; add a one-line "What changed" note.
5. Honesty: "researched from specs, prices and owner feedback". No invented testing, reviews, quotes or results. Maker claims are labelled as claims.
6. After publishing, the guide is reachable from its hub page and from 1-2 related guides, and the social kit includes one helpful forum-style answer with no link.
7. Voice: passes the "Voice: write like a person" section below, and `python3 style_check.py src/guides/<slug>.md` shows no FIX lines.

## Voice: write like a person, not a template (added 2026-12-12; part of the gate)
Sounding human never means faking a human: no invented trips, purchases, family stories, "I tested" or "my neighbor". Raheel's byline and "researched from specs, prices and owner feedback" stay. The How we review page keeps saying guides are researched and published on a schedule.
- Sound like a knowledgeable friend explaining it over coffee. Use contractions, plain words and short paragraphs (1-3 sentences). Mix very short sentences with longer ones.
- Open with the answer itself: a pick, a number or a yes/no. No labels like "The short answer:", no "Whether you're...", no scene-setting.
- Have a view and say why, from the data: "Pick the AC180 unless you need the 2,000W surge; it costs $250 less and the fan is quieter at night." Say plainly what you'd skip and when the cheap option is enough.
- Be specific: real model names, real numbers with units, the exact condition ("in a 15 ft garage at 20°F"). Cut any sentence that would fit in a guide about a different product.
- Vary structure by guide type and topic. Not every guide gets "Quick picks", "Good for / Skip it if" bullets and the same section order. Name sections after the reader's real question. Use prose for reasoning and tables for comparing; don't bullet everything.
- Bold at most one key figure per section. Avoid em dashes; use commas, colons or full stops.
- Banned (style_check.py enforces): "the short answer", "whether you're", "when it comes to", "it's worth noting", "keep in mind", "let's dive", "delve", "navigate", "the world of", "game-changer", "seamless", "robust", "elevate", "crucial", "peace of mind", "hassle-free", "in conclusion", "overall,", "that said,", "not just X but Y", "boasts", "ensure that", "cutting-edge". Also no closing summary paragraph that repeats the intro.
- Show the work the way a person would: "We added up the filters: $89 a year at Waterdrop's price on Dec 12." Admit gaps: "Neither brand publishes fan noise, so we couldn't compare it."
- Title length: keep the front-matter title to about 60 characters with the searcher phrase first (Google cuts the rest); the build drops the site-name suffix on long titles. Refreshes shorten older long titles.
- FAQ answers are 1-3 plain sentences that don't repeat the body word for word.
- Before committing, run `python3 style_check.py src/guides/<slug>.md` and fix every FIX line (WARN lines are judgement calls). Then read the opening and one middle section out loud in your head: if it sounds like a brochure or a chatbot, rewrite it.
