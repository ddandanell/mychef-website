# mychef.ae — Conversion + CTR + Keyword Optimization Blue Book
## Section: Page Blueprints — Occasions, Formats, Cuisines & Seasonal Pages

**Prepared for:** myCHEF Dubai (`https://www.mychef.ae`)  
**Date researched:** 2026-08-20  
**Scope:** Existing occasion, format, cuisine and seasonal landing pages only. No new pages proposed; no backlink/PR work; no code changes made.  
**Research method:** Live site source-code inspection (`/Users/openclaw/Movies/mychef dubai/app/src/pages`), `public/sitemap.xml`, `src/routes.tsx`, Google SERP/web-search competitor analysis, and on-page conversion audit.

---

## Executive Summary — Top 10 Findings

1. **Generic CTAs are leaking conversions.** Almost every page uses "Request a Proposal" as the primary CTA. Testing action-specific copy such as *"Get a [Occasion] Quote"* / *"Get a Tailored Quote"* and a WhatsApp prefill that asks for date, guests and venue should increase qualified inquiries.

2. **Price intent is under-served.** High-value queries (wedding catering, private party catering, BBQ catering, Indian catering) often include "cost", "per person" or "packages". Competitors like Captain Zaiqey publish per-person package tiers (e.g., AED 80–125/pp for Indian catering) [source](https://captainzaiqey.com/catering/indian/); myCHEF pages lack a hero price anchor or dedicated "Costs" H2. Adding *"From AED X/pp"* qualifiers and linking to `/dubai-catering-prices-guide` will better match these searches.

3. **Title tags miss high-intent modifiers.** Many titles are keyword + pipe + descriptor only. Competitors win clicks by combining service, location/format, price/benefit and brand (e.g., *"Luxury wedding catering in Dubai — canapés & cocktail receptions"* from The Art of Hosting [source](https://theartofhosting.me/experience/weddings/)). Recommended titles add modifiers such as *villa*, *garden*, *halal*, *cost*, *packages* and *myCHEF Dubai*.

4. **Cuisines hub H1 is a long sentence, not a keyword H1.** `/cuisines-dubai` currently uses a 30+ word H1. Replacing it with *"Catering Dubai by Cuisine"* and moving the descriptive copy to a sub-headline improves topical clarity and CTR.

5. **Trust and response-speed signals need to move above the fold.** TrustSignalStrip exists on many pages but should sit directly under the H1, and every hero should state *"Reply in ~15 minutes during business hours"* — a key differentiator against listicle and aggregator competitors.

6. **FAQ schema is strong but uneven.** Critical pages (wedding, birthday, Ramadan/iftar, Indian, halal, vegan) already have FAQPage schema; several medium-priority occasion/format pages have only 6 FAQs. Expanding to 8–10 question/answer pairs and including price/availability questions will improve rich-result eligibility and answer-first GEO rankings.

7. **Internal linking is template-driven and repetitive.** Most pages link only to `/catering-dubai` and `/locations`. A deliberate cross-link matrix — occasion → relevant format (BBQ, buffet, canapé, grazing, dessert table, mocktail bar) → price guide → related occasion — will distribute equity and keep users in the funnel.

8. **Seasonal demand windows are short and competitive.** Ramadan, Iftar, Suhoor, Eid and Diwali drive the largest constrained-window searches in the UAE. Pages should lead with *"halal"*, *"book 6–8 weeks ahead"* and WhatsApp-specific prefills (e.g., *"Iftar catering quote for [date]"*). Christmas/NYE are smaller but higher-ticket (gala/yacht/villa).

9. **Cannibalisation risk in romantic/celebration cluster.** `/romantic-dinner-dubai`, `/anniversary-catering-dubai` and `/valentines-day-catering-dubai` overlap. Differentiate by primary keyword (romantic dinner vs anniversary catering vs Valentine's private dining) and add explicit cross-links with distinct anchors.

10. **No new pages are required in this cluster.** Existing URLs already cover the core occasion, format, cuisine and seasonal intents. The biggest opportunity is on-page optimization, CTA specificity and cross-linking rather than expanding the URL set.

---

## Data Availability

| Data source | Status | Notes |
|-------------|--------|-------|
| Google Search Console | **DATA NOT AVAILABLE** | DNS/domain access not provided to agent. |
| GA4 / event data | **DATA NOT AVAILABLE** | No access provided. |
| Microsoft Clarity / heatmaps | **DATA NOT AVAILABLE** | No access provided. |
| Paid keyword tools (Ahrefs, Semrush, etc.) | **DATA NOT AVAILABLE** | Priorities inferred from SERP structure, competitor metadata and search intent. |
| Live site source code | Available | Inspected `/app/src/pages`, `routes.tsx`, `sitemap.xml`. |
| Public SERPs / competitor pages | Available | Web search and competitor URL citations included inline. |

---

## Methodology

1. Built the URL list from `/Users/openclaw/Movies/mychef dubai/app/public/sitemap.xml` and `/Users/openclaw/Movies/mychef dubai/app/src/routes.tsx`.
2. Extracted current `<title>`, `<meta name="description">`, H1, CTA and WhatsApp message from each page component (both standalone TSX files and `ServiceLandingPage` / `OccasionCateringPage` config objects).
3. Searched Google for the highest-commercial-intent keywords in each cluster and captured competitor title/description patterns and rich-result opportunities.
4. Produced page-by-page blueprints covering keyword targeting, title/meta/H1, content structure, internal links, CTAs, CRO and priority.
5. Grouped recommendations into Critical / High / Medium based on commercial value, current traffic potential and ease of implementation.

---

## Occasion Pages Blueprints

### Wedding Catering Dubai

| Field | Current / Recommended |
|-------|----------------------|
| **URL** | https://www.mychef.ae/wedding-catering-dubai |
| **Current apparent keyword target** | "wedding catering Dubai" |
| **Recommended primary keyword** | **Wedding Catering Dubai** |
| **Secondary & long-tail keywords** | wedding reception catering Dubai, villa wedding catering Dubai, garden wedding catering Dubai, halal wedding catering Dubai, wedding buffet Dubai, wedding canapés Dubai, wedding plated dinner Dubai, wedding dessert table Dubai, multicultural wedding menu Dubai, small wedding catering Dubai, wedding catering cost per person Dubai, barat walima catering Dubai |
| **Semantic terms** | reception dining, multi-course menu, canapé reception, service staff, tableware, halal sourcing, bespoke menu, bride & groom tasting, dessert table, cake cutting, family-style, plated service, villa lawn, garden marquee, outdoor kitchen setup, cleanup crew |
| **Customer questions** | How much does wedding catering cost per person in Dubai? Can you cater a villa wedding reception? Do you provide service staff and tableware? Is the food halal? Can you create a multicultural menu? Do you offer menu tastings? How far in advance should we book? Can you handle 200+ guests? Do you setup outdoor kitchens? What wedding formats do you offer? |
| **Search intent** | Commercial Investigation + Transactional |
| **Current title** | Wedding Catering Dubai \| Reception Dining |
| **Recommended title** | Wedding Catering Dubai \| Villa, Garden & Venue Receptions \| myCHEF Dubai |
| **Title reason** | Keeps primary keyword first, adds high-intent venue/format modifiers (villa, garden, venue) that competitors like The Art of Hosting use [source](https://theartofhosting.me/experience/weddings/), and differentiates from generic catering. |
| **Current meta** | Luxury wedding catering in Dubai for villa, garden, and venue receptions. Plated dinners, buffets, canapés, multi-cuisine menus, service staff, and bespoke dessert tables. |
| **Recommended meta** | Wedding catering in Dubai for villa, garden and venue receptions. Plated dinners, buffets, canapés, multi-cuisine halal menus, service staff & bespoke dessert tables. Tailored quote in ~15 mins. |
| **Meta reason** | Adds "halal" (key decision factor in Dubai), reinforces response speed, and keeps the full format list for relevance. |
| **Current H1** | Wedding Catering in Dubai |
| **Recommended H1** | **Wedding Catering Dubai: Villa, Garden & Venue Receptions** |
| **Recommended H2/H3 structure** | H2: Wedding Catering Formats We Create; H3: Plated Wedding Dinner; H3: Wedding Buffet & Live Stations; H3: Canapé & Cocktail Reception; H2: Why Couples Choose myCHEF for Wedding Catering; H2: Multicultural & Halal Wedding Menus; H2: What's Included; H2: Wedding Catering Costs; H2: Real Dubai Wedding Setups; H2: Wedding Catering FAQs; H2: Request Your Wedding Proposal |
| **Content missing** | (a) Price anchor or "From AED X/pp" near hero, (b) explicit "halal wedding catering Dubai" paragraph, (c) venue-type comparison (villa vs garden vs hotel), (d) link to `/wedding-catering-menu-planning-dubai`, (e) small/large guest count guidance, (f) barat/walima terminology for South Asian searches [source](https://captainzaiqey.com/catering/wedding/). |
| **Content to remove** | Remove any implication that chefs are employees; keep "independent licensed chefs in our network" language. |
| **Keyword placement** | "Wedding catering Dubai" in title, H1, first 100 words, one H2, and internal link anchor. Use "villa wedding catering", "garden wedding catering", "halal wedding catering" in H3s or body. Mention "barat" and "walima" once in multicultural section. |
| **Internal links IN** | From `/catering-dubai` ("wedding catering Dubai"), `/events` ("wedding"), `/luxury-dining-experiences` ("wedding reception"), `/cuisines-dubai` ("wedding menu"), `/dubai-catering-prices-guide` ("wedding catering cost"). |
| **Internal links OUT** | To `/wedding-catering-menu-planning-dubai` ("wedding menu planning Dubai"), `/dubai-catering-prices-guide` ("wedding catering cost per person"), `/catering-dubai` ("catering Dubai"), `/private-chef-dubai` ("private chef for wedding"), `/venues` or `/venue-partners` ("wedding venues"), `/gallery` ("wedding gallery"). |
| **CTA recommendations** | Hero primary: **Get a Wedding Quote**. Hero secondary: **Chat on WhatsApp**. After included-items: **Request My Wedding Proposal**. WhatsApp: `Hi myCHEF Dubai, I'd like a wedding catering quote in Dubai. Date: [date], Guests: [number], Venue: [villa/garden/venue]. (via mychef.ae/wedding-catering-dubai)` |
| **CRO changes** | (1) Move TrustSignalStrip directly under H1. (2) Add "From AED X/pp" sub-line under H1. (3) Show 3 wedding format cards with images above the fold on desktop. (4) Add a "Download wedding menu ideas" lead magnet. (5) Add sticky mobile CTA "Get Wedding Quote". (6) Expand FAQ count to 8–10 questions. |
| **Priority** | **Critical** |

---

### Birthday Catering Dubai

| Field | Current / Recommended |
|-------|----------------------|
| **URL** | https://www.mychef.ae/birthday-catering-dubai |
| **Current apparent keyword target** | "birthday catering Dubai" / "birthday party catering Dubai" |
| **Recommended primary keyword** | **Birthday Catering Dubai** |
| **Secondary & long-tail keywords** | birthday party catering Dubai, adult birthday catering Dubai, themed birthday menu Dubai, birthday buffet Dubai, birthday canapés Dubai, birthday cake Dubai, birthday catering at home Dubai, villa birthday party catering Dubai, birthday catering packages Dubai, birthday BBQ Dubai, birthday dessert table Dubai, birthday mocktail bar Dubai |
| **Semantic terms** | milestone birthday, themed menu, grazing table, custom cake, celebration dining, party platters, mocktail bar, dessert display, canapé reception, live station, surprise party, dinner party, birthday brunch |
| **Customer questions** | How much does birthday catering cost in Dubai? Can you cater a birthday party at my villa? Do you provide themed menus? Can you make a custom birthday cake? Do you cater small birthday dinners? What entertainment food stations do you offer? Is the menu allergy-aware? How far in advance should I book? |
| **Search intent** | Commercial Investigation + Transactional |
| **Current title** | Birthday Catering Dubai \| Kids & Adults |
| **Recommended title** | Birthday Catering Dubai \| Kids, Adults & Villa Parties \| myCHEF Dubai |
| **Title reason** | Keeps primary keyword and audience modifiers; adds "villa parties" to capture high-value location-intent searches. |
| **Current meta** | Birthday party catering in Dubai for kids and adults. Themed menus, custom cakes, grazing and dessert tables, mocktail bars, and full villa-party service across Dubai. |
| **Recommended meta** | Birthday catering in Dubai for kids, adults and villa parties. Themed menus, custom cakes, grazing tables, mocktail bars & full service. Get a tailored quote in ~15 mins. |
| **Meta reason** | Adds speed of response, keeps all high-intent format terms, tightens repetition. |
| **Current H1** | Birthday Party Catering in Dubai |
| **Recommended H1** | **Birthday Catering Dubai: Kids, Adults & Villa Celebrations** |
| **Recommended H2/H3 structure** | H2: Birthday Catering for Every Age; H3: Kids' Birthday Parties; H3: Adult Birthday Celebrations; H3: Milestone Birthdays; H2: Themed Menus & Custom Cakes; H2: Villa Birthday Party Setup; H2: What's Included; H2: Birthday Catering Costs; H2: Birthday Party FAQs; H2: Plan Your Birthday Catering |
| **Content missing** | (a) Distinct kids vs adult sections, (b) link to `/kids-birthday-catering-dubai` and `/birthday-catering-package-dubai`, (c) "birthday catering packages Dubai" mention, (d) milestone birthday (30th/40th/50th) copy, (e) price anchor. |
| **Content to remove** | None major; keep legal reword in chef references. |
| **Keyword placement** | "Birthday catering Dubai" in title, H1, first 100 words, and internal link anchor. Use "birthday party catering Dubai", "villa birthday party catering" in H2/H3. Mention "kids birthday" and link to dedicated page. |
| **Internal links IN** | From `/catering-dubai` ("birthday catering Dubai"), `/events` ("birthday party"), `/kids-birthday-catering-dubai` ("adult birthdays"), `/birthday-catering-package-dubai` ("birthday packages"), `/private-party-catering-dubai` ("private party"). |
| **Internal links OUT** | To `/kids-birthday-catering-dubai` ("kids birthday catering Dubai"), `/birthday-catering-package-dubai` ("birthday catering package Dubai"), `/catering-packages-dubai` ("catering packages Dubai"), `/dubai-catering-prices-guide` ("birthday catering cost"), `/private-party-catering-dubai` ("private party catering Dubai"), `/gallery` ("birthday party gallery"). |
| **CTA recommendations** | Hero primary: **Get a Birthday Quote**. Hero secondary: **Chat on WhatsApp**. After packages: **Plan My Birthday Party**. WhatsApp: `Hi myCHEF Dubai, I'd like a birthday catering quote in Dubai. Age group: [kids/adults/milestone], Guests: [number], Date: [date]. (via mychef.ae/birthday-catering-dubai)` |
| **CRO changes** | (1) Add TrustSignalStrip under H1. (2) Use image carousel of past birthday setups (without faces/identifiable people). (3) Add "Best for 10–80 guests" qualifier. (4) Add package teaser linking to `/birthday-catering-package-dubai`. (5) Add FAQ "Do you do kids' allergy-aware menus?" |
| **Priority** | **Critical** |

---

### Private Party Catering Dubai

| Field | Current / Recommended |
|-------|----------------------|
| **URL** | https://www.mychef.ae/private-party-catering-dubai |
| **Current apparent keyword target** | "private party catering Dubai" / "home catering Dubai" |
| **Recommended primary keyword** | **Private Party Catering Dubai** |
| **Secondary & long-tail keywords** | private party catering at home Dubai, villa party catering Dubai, house party catering Dubai, dinner party catering Dubai, cocktail party catering Dubai, canapé party catering Dubai, home catering Dubai, small party catering Dubai, luxury private party catering Dubai, party food Dubai, birthday party catering Dubai, engagement party catering Dubai |
| **Semantic terms** | intimate gathering, canapé reception, cocktail party, dinner party, villa party, home catering, live cooking station, grazing table, mixologist, service staff, setup & cleanup, bespoke menu, halal |
| **Customer questions** | How much does private party catering cost per person in Dubai? Can you cater in my apartment or villa? What is the minimum guest count? Do you provide bartenders and servers? Can you do a cocktail party? Do you handle setup and cleanup? How far in advance should I book? Can I customise the menu? |
| **Search intent** | Commercial Investigation + Transactional |
| **Current title** | Private Party Catering Dubai \| Home & Villa |
| **Recommended title** | Private Party Catering Dubai \| Home, Villa & Cocktail Parties \| myCHEF Dubai |
| **Title reason** | Adds "cocktail parties" modifier to capture high-value format searches; competitor cateringservicedubai.com ranks with cost-per-person content [source](https://cateringservicedubai.com/blog/how-much-does-private-party-catering-cost-per-person-in-2026/), so a price-focused test title should follow. |
| **Current meta** | Private party catering in Dubai for villas and homes — live cooking stations, canapés, cocktails, and full-service staff. Bespoke menus, flawless setup and service. |
| **Recommended meta** | Private party catering in Dubai for homes, villas & cocktail parties. Live stations, canapés, cocktails, full service staff & cleanup. Tailored quote in ~15 mins. |
| **Meta reason** | Adds "cocktail parties", reinforces speed, and includes "cleanup" as a value signal. |
| **Current H1** | Private Party Catering in Dubai |
| **Recommended H1** | **Private Party Catering Dubai: Home, Villa & Cocktail Receptions** |
| **Recommended H2/H3 structure** | H2: Private Party Formats We Cater; H3: Cocktail & Canapé Party; H3: Dinner Party at Home; H3: Villa Party Catering; H2: What's Included in Private Party Catering; H2: Menu Ideas for Private Parties; H2: Private Party Catering Costs; H2: Private Party FAQs; H2: Book Your Private Party Catering |
| **Content missing** | (a) Price anchor / cost-per-person mention, (b) explicit "private party catering cost per person Dubai" FAQ, (c) link to cost calculator, (d) apartment-specific paragraph, (e) cocktail party vs dinner party decision guide. |
| **Content to remove** | None major; ensure no employee language for chefs. |
| **Keyword placement** | "Private party catering Dubai" in title, H1, first 100 words, and internal link anchor. Use "home catering Dubai", "villa party catering Dubai", "cocktail party catering Dubai" in H2/H3. |
| **Internal links IN** | From `/catering-dubai` ("private party catering Dubai"), `/events` ("private parties"), `/birthday-catering-dubai` ("private party"), `/bachelor-party-catering-dubai`, `/bachelorette-party-catering-dubai`. |
| **Internal links OUT** | To `/catering-cost-calculator-dubai` ("catering cost calculator Dubai"), `/dubai-catering-prices-guide` ("private party catering cost per person"), `/catering-packages-dubai` ("catering packages Dubai"), `/mocktail-bar-catering-dubai` ("mocktail bar"), `/canape-catering-dubai` ("canapé catering Dubai"), `/cocktail-party-catering-dubai` ("cocktail party catering Dubai"). |
| **CTA recommendations** | Hero primary: **Get a Party Quote**. Hero secondary: **Chat on WhatsApp**. After costs: **Plan My Private Party**. WhatsApp: `Hi myCHEF Dubai, I'd like a private party catering quote in Dubai. Venue: [home/villa/apartment], Guests: [number], Date: [date]. (via mychef.ae/private-party-catering-dubai)` |
| **CRO changes** | (1) Add TrustSignalStrip under H1. (2) Add "From AED X/pp" price anchor. (3) Show format selector (cocktail/dinner/villa). (4) Add social proof line "Trusted for 500+ private events in Dubai". (5) Add sticky mobile CTA. (6) Add cost-per-person FAQ. |
| **Priority** | **Critical** |

---

### Baby Shower Catering Dubai

| Field | Current / Recommended |
|-------|----------------------|
| **URL** | https://www.mychef.ae/baby-shower-catering-dubai |
| **Current apparent keyword target** | "baby shower catering Dubai" |
| **Recommended primary keyword** | **Baby Shower Catering Dubai** |
| **Secondary & long-tail keywords** | baby shower high tea Dubai, baby shower grazing table Dubai, baby shower afternoon tea Dubai, baby shower canapés Dubai, baby shower dessert table Dubai, gender reveal catering Dubai, baby shower menu Dubai, baby shower at home Dubai, baby shower brunch Dubai, baby shower mocktails Dubai, elegant baby shower catering Dubai |
| **Semantic terms** | mum-to-be, afternoon tea, high tea, grazing table, pastel theme, finger sandwiches, scones, petit fours, mocktails, dessert display, floral styling, intimate gathering, bespoke menu, allergy-aware |
| **Customer questions** | How much does baby shower catering cost in Dubai? Can you create a high-tea menu? Do you offer grazing tables? Can you style the dessert table to a theme? Do you cater at home? Are menus pregnancy-friendly? Can you accommodate allergies? How far in advance should I book? Do you provide service staff? |
| **Search intent** | Commercial Investigation + Transactional |
| **Current title** | Baby Shower Catering Dubai \| Grazing & Tea |
| **Recommended title** | Baby Shower Catering Dubai \| High Tea, Grazing & Dessert \| myCHEF Dubai |
| **Title reason** | Adds "high tea" and "dessert" modifiers which are common baby-shower search variants; keeps primary keyword first. |
| **Current meta** | Elegant baby shower catering in Dubai — grazing tables, canapés, afternoon-tea menus, dessert displays, and mocktails styled to your theme. Bespoke menus and full service. |
| **Recommended meta** | Baby shower catering in Dubai: high tea, grazing tables, canapés, dessert displays & mocktails styled to your theme. Full setup & service. Tailored quote in ~15 mins. |
| **Meta reason** | Leads with primary keyword, lists formats, adds response speed, removes redundant "bespoke menus". |
| **Current H1** | Baby Shower Catering in Dubai |
| **Recommended H1** | **Baby Shower Catering Dubai: High Tea, Grazing & Dessert Tables** |
| **Recommended H2/H3 structure** | H2: Baby Shower Catering Styles; H3: High Tea & Afternoon Tea; H3: Grazing Tables; H3: Dessert & Mocktail Display; H2: Theme Styling & Customisation; H2: What's Included; H2: Baby Shower Catering Costs; H2: Baby Shower FAQs; H2: Plan Your Baby Shower |
| **Content missing** | (a) Link to `/afternoon-tea-catering-dubai` and `/gender-reveal` if exists, (b) "gender reveal catering Dubai" mention, (c) sample menu with pregnancy-friendly options, (d) price anchor, (e) gallery of styled setups. |
| **Content to remove** | None major. |
| **Keyword placement** | "Baby shower catering Dubai" in title, H1, first 100 words. Use "high tea", "grazing table", "dessert table" in H3s. Mention "gender reveal catering" once. |
| **Internal links IN** | From `/catering-dubai` ("baby shower catering Dubai"), `/events` ("baby shower"), `/afternoon-tea-catering-dubai` ("baby shower tea"), `/private-party-catering-dubai` ("intimate party"). |
| **Internal links OUT** | To `/afternoon-tea-catering-dubai` ("afternoon tea catering Dubai"), `/catering-packages-dubai` ("catering packages Dubai"), `/dubai-catering-prices-guide` ("baby shower catering cost"), `/gallery` ("baby shower setups"), `/mocktail-bar-catering-dubai` ("mocktail bar"). |
| **CTA recommendations** | Hero primary: **Get a Baby Shower Quote**. Hero secondary: **Chat on WhatsApp**. After styles: **Plan My Baby Shower**. WhatsApp: `Hi myCHEF Dubai, I'd like a baby shower catering quote in Dubai. Theme/style: [high tea/grazing/dessert], Guests: [number], Date: [date]. (via mychef.ae/baby-shower-catering-dubai)` |
| **CRO changes** | (1) Add TrustSignalStrip under H1. (2) Use soft, lifestyle imagery of styled tables. (3) Add "Best for 12–40 guests" qualifier. (4) Add theme selector (classic/pastel/floral/modern). (5) Add FAQ "Can you make pregnancy-safe mocktails?" |
| **Priority** | **Critical** |

---

### Engagement Catering Dubai

| Field | Current / Recommended |
|-------|----------------------|
| **URL** | https://www.mychef.ae/engagement-catering-dubai |
| **Current apparent keyword target** | "engagement party catering Dubai" |
| **Recommended primary keyword** | **Engagement Party Catering Dubai** |
| **Secondary & long-tail keywords** | engagement catering Dubai, engagement dinner party Dubai, intimate engagement catering Dubai, engagement canapés Dubai, engagement party at home Dubai, engagement menu Dubai, halal engagement catering Dubai, small engagement party Dubai, engagement buffet Dubai, engagement dessert table Dubai |
| **Semantic terms** | engagement party, canapé reception, plated dinner, intimate celebration, family gathering, ring ceremony, mehndi-adjacent, multi-course, bespoke menu, halal, dessert table, mocktails |
| **Customer questions** | How much does engagement party catering cost in Dubai? Can you cater a small engagement party at home? Do you offer canapé receptions? Can you create a multi-course dinner? Is the menu halal? How far in advance should I book? Do you provide service staff? Can you accommodate mixed dietary needs? |
| **Search intent** | Commercial Investigation + Transactional |
| **Current title** | Engagement Party Catering Dubai |
| **Recommended title** | Engagement Party Catering Dubai \| Intimate & Elegant \| myCHEF Dubai |
| **Title reason** | Adds emotional/premium modifier "Intimate & Elegant" to differentiate from generic party catering and improve CTR. |
| **Current meta** | Engagement party catering in Dubai with refined plated dinners, canape receptions, and dessert tables for intimate villa celebrations. Request a custom proposal today. |
| **Recommended meta** | Engagement party catering in Dubai: refined plated dinners, canapé receptions & dessert tables for intimate villa celebrations. Tailored quote in ~15 mins. |
| **Meta reason** | Adds speed of response, uses correct spelling "canapé", keeps premium tone. |
| **Current H1** | Engagement Party Catering in Dubai |
| **Recommended H1** | **Engagement Party Catering Dubai: Intimate & Elegant Celebrations** |
| **Recommended H2/H3 structure** | H2: Engagement Party Formats; H3: Canapé Reception; H3: Plated Engagement Dinner; H3: Family-Style Engagement Lunch; H2: Menu Ideas for Engagement Parties; H2: What's Included; H2: Engagement Catering Costs; H2: Engagement Party FAQs; H2: Plan Your Engagement Party |
| **Content missing** | (a) Price anchor, (b) link to `/wedding-catering-dubai` as next step, (c) "intimate engagement" and "small engagement party" content, (d) cultural menu options (Arabic/Indian/Western), (e) ring-ceremony setup guidance. |
| **Content to remove** | None major. |
| **Keyword placement** | "Engagement party catering Dubai" in title, H1, first 100 words. Use "engagement catering Dubai" and "engagement dinner party Dubai" in body/H2. |
| **Internal links IN** | From `/catering-dubai` ("engagement party catering Dubai"), `/wedding-catering-dubai` ("engagement"), `/private-party-catering-dubai` ("engagement party"), `/romantic-dinner-dubai` ("engagement dinner"). |
| **Internal links OUT** | To `/wedding-catering-dubai` ("wedding catering Dubai"), `/romantic-dinner-dubai` ("romantic dinner Dubai"), `/catering-packages-dubai` ("catering packages Dubai"), `/dubai-catering-prices-guide` ("engagement catering cost"), `/private-party-catering-dubai` ("private party catering Dubai"). |
| **CTA recommendations** | Hero primary: **Get an Engagement Quote**. Hero secondary: **Chat on WhatsApp**. After formats: **Plan My Engagement Party**. WhatsApp: `Hi myCHEF Dubai, I'd like an engagement party catering quote in Dubai. Guests: [number], Date: [date], Venue: [home/villa/venue]. (via mychef.ae/engagement-catering-dubai)` |
| **CRO changes** | (1) Add TrustSignalStrip under H1. (2) Add "From AED X/pp" price anchor. (3) Show elegant, romantic imagery. (4) Add "Perfect for 10–50 guests" qualifier. (5) Add FAQ "Can you cater a ring ceremony?" |
| **Priority** | **High** |

---

### Anniversary Catering Dubai

| Field | Current / Recommended |
|-------|----------------------|
| **URL** | https://www.mychef.ae/anniversary-catering-dubai |
| **Current apparent keyword target** | "anniversary dinner catering Dubai" |
| **Recommended primary keyword** | **Anniversary Dinner Catering Dubai** |
| **Secondary & long-tail keywords** | anniversary catering Dubai, anniversary private chef Dubai, romantic anniversary dinner Dubai, anniversary celebration catering Dubai, anniversary dinner at home Dubai, anniversary tasting menu Dubai, milestone anniversary catering Dubai, anniversary party catering Dubai, anniversary menu Dubai, intimate anniversary dinner Dubai |
| **Semantic terms** | milestone celebration, romantic dinner, private chef, tasting menu, multi-course, wine pairing, candlelit, bespoke menu, intimate dining, in-home dining, couple's dinner, celebration dessert, halal |
| **Customer questions** | How much does anniversary dinner catering cost in Dubai? Can a private chef cook for an anniversary at home? Do you offer tasting menus? Can you create a romantic setup? What cuisines work best for anniversaries? How far in advance should I book? Can you accommodate dietary restrictions? |
| **Search intent** | Commercial Investigation + Transactional |
| **Current title** | Anniversary Dinner Catering Dubai |
| **Recommended title** | Anniversary Dinner Catering Dubai \| Private Chef & Tasting Menu \| myCHEF Dubai |
| **Title reason** | Adds "private chef" and "tasting menu" modifiers to capture high-value romantic dining searches and clarify the service format. |
| **Current meta** | Anniversary dinner catering in Dubai with romantic private-chef dinners at home, multi-course tasting menus, and celebration desserts. Request a custom proposal today. |
| **Recommended meta** | Anniversary dinner catering in Dubai: romantic private-chef dinners at home, multi-course tasting menus & celebration desserts. Tailored quote in ~15 mins. |
| **Meta reason** | Adds response speed, keeps premium descriptors, tightens language. |
| **Current H1** | Anniversary Dinner Catering in Dubai |
| **Recommended H1** | **Anniversary Dinner Catering Dubai: Private Chef & Tasting Menus** |
| **Recommended H2/H3 structure** | H2: Anniversary Dining Formats; H3: Private Chef Dinner for Two; H3: Intimate Anniversary Party; H3: Milestone Anniversary Celebration; H2: Romantic Menu Ideas; H2: What's Included; H2: Anniversary Catering Costs; H2: Anniversary FAQs; H2: Book Your Anniversary Dinner |
| **Content missing** | (a) Price anchor, (b) explicit link to `/romantic-dinner-dubai`, (c) milestone anniversary (25th, 50th) copy, (d) wine-pairing note (non-alcoholic options for halal), (e) in-home romantic setup description. |
| **Content to remove** | None major. |
| **Keyword placement** | "Anniversary dinner catering Dubai" in title, H1, first 100 words. Use "anniversary private chef Dubai", "romantic anniversary dinner" in body. |
| **Internal links IN** | From `/catering-dubai` ("anniversary catering Dubai"), `/private-chef-dubai` ("anniversary dinner"), `/romantic-dinner-dubai` ("anniversary"), `/events` ("anniversary"). |
| **Internal links OUT** | To `/romantic-dinner-dubai` ("romantic dinner Dubai"), `/private-chef-dubai` ("private chef Dubai"), `/proposal-dinner-dubai` ("proposal dinner Dubai"), `/catering-packages-dubai` ("catering packages Dubai"), `/dubai-catering-prices-guide` ("anniversary dinner cost"). |
| **CTA recommendations** | Hero primary: **Get an Anniversary Quote**. Hero secondary: **Chat on WhatsApp**. After formats: **Plan My Anniversary Dinner**. WhatsApp: `Hi myCHEF Dubai, I'd like an anniversary dinner catering quote in Dubai. Guests: [number], Date: [date], Milestone: [if any]. (via mychef.ae/anniversary-catering-dubai)` |
| **CRO changes** | (1) Add TrustSignalStrip under H1. (2) Add romantic imagery (candlelit table). (3) Add "From AED X/pp" price anchor. (4) Add milestone badges (1st, 10th, 25th, 50th). (5) Add sticky mobile CTA. |
| **Priority** | **High** |

---

### Kids Birthday Catering Dubai

| Field | Current / Recommended |
|-------|----------------------|
| **URL** | https://www.mychef.ae/kids-birthday-catering-dubai |
| **Current apparent keyword target** | "kids birthday catering Dubai" |
| **Recommended primary keyword** | **Kids Birthday Catering Dubai** |
| **Secondary & long-tail keywords** | kids birthday party catering Dubai, kids party food Dubai, children's birthday catering Dubai, themed kids birthday menu Dubai, kids birthday BBQ Dubai, kids birthday buffet Dubai, allergy-aware kids catering Dubai, nut-free kids party food Dubai, kids birthday at home Dubai, kids birthday villa Dubai, birthday cake for kids Dubai |
| **Semantic terms** | children, themed party, fun food stations, mini burgers, pizza station, taco bar, cupcakes, cake pops, nut-free, allergy-aware, halal, interactive food, party boxes, entertainment catering, safe ingredients, supervised service |
| **Customer questions** | How much does kids birthday catering cost in Dubai? Can you make nut-free and allergy-aware menus? Do you offer themed food stations? Can you cater at home or in a villa? Do you provide birthday cakes? What age groups do you cater for? How far in advance should I book? Do you handle setup and cleanup? |
| **Search intent** | Commercial Investigation + Transactional |
| **Current title** | Kids Birthday Catering Dubai \| Party Food |
| **Recommended title** | Kids Birthday Catering Dubai \| Nut-Free & Themed Parties \| myCHEF Dubai |
| **Title reason** | Adds "nut-free" and "themed" modifiers, which are top parent concerns and high-intent search variants in Dubai. |
| **Current meta** | Kids birthday party catering in Dubai: nut-free, allergy-aware menus, fun food stations, themed treats and full setup. Request a custom party quote today. |
| **Recommended meta** | Kids birthday catering in Dubai: nut-free, allergy-aware menus, fun food stations, themed treats & full setup. Tailored quote in ~15 mins. |
| **Meta reason** | Adds speed of response, tightens wording, keeps safety signals. |
| **Current H1** | Kids Birthday Catering in Dubai |
| **Recommended H1** | **Kids Birthday Catering Dubai: Nut-Free, Themed & Fun Food Stations** |
| **Recommended H2/H3 structure** | H2: Kids Birthday Party Food We Create; H3: Themed Food Stations; H3: Allergy-Aware Menus; H3: Sweet Treats & Birthday Cake; H2: Safe Ingredients & Kitchen Practices; H2: What's Included; H2: Kids Birthday Catering Costs; H2: Kids Party FAQs; H2: Plan Your Kids Birthday Party |
| **Content missing** | (a) Price anchor, (b) explicit "allergy-aware" and "nut-free" certification detail, (c) age-group guidance (toddlers vs teens), (d) link to `/birthday-catering-dubai` for adult birthdays, (e) sample themed menu (pirate/princess/superhero). |
| **Content to remove** | None major. |
| **Keyword placement** | "Kids birthday catering Dubai" in title, H1, first 100 words. Use "kids birthday party catering Dubai", "nut-free kids party food", "allergy-aware kids catering" in H2/H3. |
| **Internal links IN** | From `/birthday-catering-dubai` ("kids birthday"), `/catering-dubai` ("kids birthday catering Dubai"), `/allergy-safe-catering-dubai` ("allergy-aware"), `/private-party-catering-dubai` ("kids party"). |
| **Internal links OUT** | To `/birthday-catering-dubai` ("birthday catering Dubai"), `/allergy-safe-catering-dubai` ("allergy-safe catering Dubai"), `/catering-packages-dubai` ("catering packages Dubai"), `/dubai-catering-prices-guide` ("kids birthday catering cost"), `/gallery` ("kids party gallery"). |
| **CTA recommendations** | Hero primary: **Get a Kids Party Quote**. Hero secondary: **Chat on WhatsApp**. After food stations: **Plan My Kids Birthday**. WhatsApp: `Hi myCHEF Dubai, I'd like a kids birthday catering quote in Dubai. Age: [age], Guests: [number], Allergies: [none/list], Date: [date]. (via mychef.ae/kids-birthday-catering-dubai)` |
| **CRO changes** | (1) Add TrustSignalStrip under H1 with "nut-free & allergy-aware" badge. (2) Use bright, child-safe imagery. (3) Add "From AED X/pp" price anchor. (4) Add allergy selector in hero. (5) Add FAQ "Are your menus completely nut-free?" |
| **Priority** | **High** |

---

### Beach Catering Dubai

| Field | Current / Recommended |
|-------|----------------------|
| **URL** | https://www.mychef.ae/beach-catering-dubai |
| **Current apparent keyword target** | "beach catering Dubai" |
| **Recommended primary keyword** | **Beach Catering Dubai** |
| **Secondary & long-tail keywords** | beach party catering Dubai, beach BBQ Dubai, seafood catering Dubai, beach picnic catering Dubai, shoreline catering Dubai, beach club catering Dubai, private beach catering Dubai, fresh seafood catering Dubai, beach grilling Dubai, beach event catering Dubai, beach canapés Dubai |
| **Semantic terms** | shoreline, fresh seafood, grilled meats, salads, beach BBQ, outdoor setup, sea breeze menu, sustainable seafood, chilled dishes, hydration station, beach club, private beach, picnic style, barefoot dining, halal |
| **Customer questions** | How much does beach catering cost in Dubai? Can you cater on a private beach? Do you offer fresh seafood? What about wind/sand protection for food? Do you provide grills and equipment? Can you cater beach clubs? How far in advance should I book? Do you handle permits? |
| **Search intent** | Commercial Investigation + Transactional |
| **Current title** | Beach Catering Dubai \| Seafood Menus |
| **Recommended title** | Beach Catering Dubai \| Seafood, BBQ & Private Beach Parties \| myCHEF Dubai |
| **Title reason** | Adds "BBQ" and "private beach parties" modifiers to capture broader beach-event searches while keeping seafood prominence. |
| **Current meta** | Beach catering in Dubai for private gatherings, beach clubs and shoreline events. Fresh seafood, grilled meats, salads and full service by the water. |
| **Recommended meta** | Beach catering in Dubai for private gatherings, beach clubs & shoreline events. Fresh seafood, BBQ, grilled meats, salads & full service by the water. Tailored quote in ~15 mins. |
| **Meta reason** | Adds BBQ and response speed, keeps fresh-seafood value proposition. |
| **Current H1** | Beach Catering in Dubai |
| **Recommended H1** | **Beach Catering Dubai: Seafood, BBQ & Private Beach Parties** |
| **Recommended H2/H3 structure** | H2: Beach Catering Formats; H3: Fresh Seafood Menu; H3: Beach BBQ & Grills; H3: Beach Club Catering; H3: Private Beach Picnic; H2: What's Included (Equipment & Setup); H2: Beach Catering Costs; H2: Beach Event FAQs; H2: Book Your Beach Catering |
| **Content missing** | (a) Price anchor, (b) permit/venue guidance note, (c) link to `/picnic-catering-dubai` and `/pool-party-catering-dubai`, (d) wind/sand protection explanation, (e) specific seafood examples (Omani lobster, hammour, prawns). |
| **Content to remove** | None major. |
| **Keyword placement** | "Beach catering Dubai" in title, H1, first 100 words. Use "beach BBQ Dubai", "private beach catering Dubai", "seafood catering Dubai" in H2/H3. |
| **Internal links IN** | From `/catering-dubai` ("beach catering Dubai"), `/events` ("beach events"), `/pool-party-catering-dubai` ("beach"), `/picnic-catering-dubai` ("beach picnic"), `/yachts` ("shoreline"). |
| **Internal links OUT** | To `/pool-party-catering-dubai` ("pool party catering Dubai"), `/picnic-catering-dubai` ("picnic catering Dubai"), `/bbq-catering-dubai` ("BBQ catering Dubai"), `/dubai-catering-prices-guide` ("beach catering cost"), `/venue-partners` ("beach venues"). |
| **CTA recommendations** | Hero primary: **Get a Beach Quote**. Hero secondary: **Chat on WhatsApp**. After formats: **Plan My Beach Event**. WhatsApp: `Hi myCHEF Dubai, I'd like a beach catering quote in Dubai. Venue: [beach club/private beach], Guests: [number], Date: [date]. (via mychef.ae/beach-catering-dubai)` |
| **CRO changes** | (1) Add TrustSignalStrip under H1. (2) Add beach lifestyle imagery. (3) Add "From AED X/pp" price anchor. (4) Add equipment icon list (grills, coolers, shade). (5) Add FAQ "Do you handle beach permits?" |
| **Priority** | **High** |

---

### Pool Party Catering Dubai

| Field | Current / Recommended |
|-------|----------------------|
| **URL** | https://www.mychef.ae/pool-party-catering-dubai |
| **Current apparent keyword target** | "pool party catering Dubai" |
| **Recommended primary keyword** | **Pool Party Catering Dubai** |
| **Secondary & long-tail keywords** | villa pool party catering Dubai, pool party food Dubai, poolside catering Dubai, pool BBQ Dubai, pool party canapés Dubai, pool party mocktails Dubai, pool party snacks Dubai, summer party catering Dubai, pool party buffet Dubai, pool party dessert table Dubai, kids pool party catering Dubai |
| **Semantic terms** | poolside, villa party, fresh & light, hydration station, BBQ, sweet treats, canapés, mocktails, chilled menu, finger food, summer party, resort-style, halal, sunscreen-friendly setup, shaded service station |
| **Customer questions** | How much does pool party catering cost in Dubai? Can you cater at my villa pool? Do you offer light, poolside menus? Can you set up a BBQ by the pool? Do you provide mocktails and drinks? How do you keep food fresh in the heat? Do you cater kids' pool parties? How far in advance should I book? |
| **Search intent** | Commercial Investigation + Transactional |
| **Current title** | Pool Party Catering Dubai \| Villa Food |
| **Recommended title** | Pool Party Catering Dubai \| Villa Poolside Food & BBQ \| myCHEF Dubai |
| **Title reason** | Adds "villa poolside" and "BBQ" modifiers to capture location + format intent; villa pool parties are high-value in Dubai. |
| **Current meta** | Pool party catering in Dubai for villas and beach clubs. Fresh, light menus, hydration stations, BBQ and sweet treats — full setup and service. |
| **Recommended meta** | Pool party catering in Dubai for villas & beach clubs. Fresh, light menus, hydration stations, BBQ, mocktails & sweet treats — full setup & service. Tailored quote in ~15 mins. |
| **Meta reason** | Adds "mocktails", reinforces speed, keeps format list. |
| **Current H1** | Pool Party Catering in Dubai |
| **Recommended H1** | **Pool Party Catering Dubai: Villa Poolside Food & BBQ** |
| **Recommended H2/H3 structure** | H2: Pool Party Catering Formats; H3: Poolside Canapés & Finger Food; H3: Pool BBQ & Grilled Skewers; H3: Hydration & Mocktail Station; H3: Sweet Treats & Dessert Table; H2: Keeping Food Fresh in Dubai Heat; H2: What's Included; H2: Pool Party Catering Costs; H2: Pool Party FAQs; H2: Book Your Pool Party Catering |
| **Content missing** | (a) Price anchor, (b) food-safety/heat explanation, (c) link to `/beach-catering-dubai` and `/mocktail-bar-catering-dubai`, (d) kids pool party section, (e) poolside equipment list. |
| **Content to remove** | None major. |
| **Keyword placement** | "Pool party catering Dubai" in title, H1, first 100 words. Use "villa pool party catering Dubai", "pool BBQ Dubai", "poolside catering Dubai" in H2/H3. |
| **Internal links IN** | From `/catering-dubai` ("pool party catering Dubai"), `/events` ("pool parties"), `/beach-catering-dubai` ("poolside"), `/villas-private-residences` ("villa pool party"), `/private-party-catering-dubai` ("villa party"). |
| **Internal links OUT** | To `/beach-catering-dubai` ("beach catering Dubai"), `/mocktail-bar-catering-dubai` ("mocktail bar Dubai"), `/bbq-catering-dubai` ("BBQ catering Dubai"), `/dubai-catering-prices-guide` ("pool party catering cost"), `/private-party-catering-dubai` ("private party catering Dubai"). |
| **CTA recommendations** | Hero primary: **Get a Pool Party Quote**. Hero secondary: **Chat on WhatsApp**. After formats: **Plan My Pool Party**. WhatsApp: `Hi myCHEF Dubai, I'd like a pool party catering quote in Dubai. Venue: [villa/beach club], Guests: [number], Date: [date]. (via mychef.ae/pool-party-catering-dubai)` |
| **CRO changes** | (1) Add TrustSignalStrip under H1. (2) Add summery, poolside imagery. (3) Add "From AED X/pp" price anchor. (4) Add "Heat-safe serving" trust badge. (5) Add FAQ "How do you keep food safe in outdoor heat?" |
| **Priority** | **High** |

---

### Desert Dining Dubai

| Field | Current / Recommended |
|-------|----------------------|
| **URL** | https://www.mychef.ae/desert-dining-dubai |
| **Current apparent keyword target** | "desert dining Dubai" / "desert camp catering Dubai" |
| **Recommended primary keyword** | **Desert Dining Dubai** |
| **Secondary & long-tail keywords** | desert camp catering Dubai, private dune dinner Dubai, Bedouin-style feast Dubai, desert BBQ Dubai, luxury desert dining Dubai, desert dinner party Dubai, desert catering Dubai, outdoor desert feast Dubai, desert safari catering Dubai, Arabic desert menu Dubai, desert dining experience Dubai |
| **Semantic terms** | dune dinner, Bedouin-style, live grill, Arabic feast, outdoor event, camp setup, sunset dining, lanterns, majlis seating, oud ambience, mezze, grilled meats, lamb ouzi, kunafa, halal, full-service camp |
| **Customer questions** | How much does desert dining catering cost in Dubai? Can you arrange a private dune dinner? Do you offer Bedouin-style feasts? What Arabic dishes do you serve? Do you provide camp setup and transport? How far in advance should I book? Can you cater large groups in the desert? Do you handle desert permits? |
| **Search intent** | Commercial Investigation + Transactional |
| **Current title** | Desert Dining Dubai \| Luxury Outdoor Feasts |
| **Recommended title** | Desert Dining Dubai \| Private Dune Dinners & Camp Feasts \| myCHEF Dubai |
| **Title reason** | Adds "private dune dinners" and "camp feasts" to match the H1 and capture specific experience-intent searches. |
| **Current meta** | Desert dining and camp catering in Dubai: private dune dinners, Bedouin-style feasts, live grills and full-service outdoor events under the stars. |
| **Recommended meta** | Desert dining & camp catering in Dubai: private dune dinners, Bedouin-style feasts, live grills & full-service outdoor events under the stars. Tailored quote in ~15 mins. |
| **Meta reason** | Adds response speed, keeps evocative experience descriptors. |
| **Current H1** | Desert Dining & Camp Catering in Dubai |
| **Recommended H1** | **Desert Dining Dubai: Private Dune Dinners & Camp Feasts** |
| **Recommended H2/H3 structure** | H2: Desert Dining Experiences We Create; H3: Private Dune Dinner for Two; H3: Bedouin-Style Group Feast; H3: Desert Camp Catering; H2: Arabic & International Desert Menus; H2: What's Included (Camp Setup, Transport, Service); H2: Desert Dining Costs; H2: Desert Dining FAQs; H2: Book Your Desert Dining Experience |
| **Content missing** | (a) Price anchor, (b) explicit permit/location guidance, (c) link to `/arabic-catering-dubai` or relevant cuisine page, (d) group size guidance, (e) transport/logistics explanation. |
| **Content to remove** | None major. |
| **Keyword placement** | "Desert dining Dubai" in title, H1, first 100 words. Use "desert camp catering Dubai", "private dune dinner Dubai", "Bedouin-style feast Dubai" in H2/H3. |
| **Internal links IN** | From `/catering-dubai` ("desert dining Dubai"), `/luxury-dining-experiences` ("desert dining"), `/events` ("desert events"), `/cuisines-dubai` ("Arabic"), `/picnic-catering-dubai` ("outdoor dining"). |
| **Internal links OUT** | To `/arabic-catering-dubai` ("Arabic catering Dubai"), `/bbq-catering-dubai` ("BBQ catering Dubai"), `/live-cooking-stations-dubai` ("live cooking stations Dubai"), `/dubai-catering-prices-guide` ("desert dining cost"), `/luxury-dining-experiences` ("luxury dining experiences Dubai"). |
| **CTA recommendations** | Hero primary: **Get a Desert Dining Quote**. Hero secondary: **Chat on WhatsApp**. After experiences: **Plan My Desert Dinner**. WhatsApp: `Hi myCHEF Dubai, I'd like a desert dining/camp catering quote in Dubai. Experience: [dune dinner/camp feast], Guests: [number], Date: [date]. (via mychef.ae/desert-dining-dubai)` |
| **CRO changes** | (1) Add TrustSignalStrip under H1. (2) Use dramatic desert imagery. (3) Add "From AED X/pp" price anchor. (4) Add experience cards with "Best for" tags. (5) Add FAQ "Do you arrange desert permits and location?" |
| **Priority** | **High** |

---

### Bachelor Party Catering Dubai

| Field | Current / Recommended |
|-------|----------------------|
| **URL** | https://www.mychef.ae/bachelor-party-catering-dubai |
| **Current apparent keyword target** | "bachelor party catering Dubai" |
| **Recommended primary keyword** | **Bachelor Party Catering Dubai** |
| **Secondary & long-tail keywords** | stag party catering Dubai, bachelor BBQ Dubai, bachelor yacht catering Dubai, bachelor villa party Dubai, grill catering bachelor party Dubai, guys night catering Dubai, meat-heavy menu Dubai, bachelor party food Dubai, live grill bachelor party Dubai |
| **Semantic terms** | stag night, grill master, premium meats, live BBQ, craft beer pairings, whisky tasting, yacht party, villa party, guys' night, hearty portions, halal options, outdoor grill, casual luxury |
| **Customer questions** | How much does bachelor party catering cost in Dubai? Can you do a live BBQ grill? Do you cater bachelor parties on yachts? What meat options do you offer? Can you include non-alcoholic pairings? How far in advance should I book? Do you cater villa parties? |
| **Search intent** | Commercial Investigation + Transactional |
| **Current title** | Bachelor Party Catering Dubai \| Grills |
| **Recommended title** | Bachelor Party Catering Dubai \| Live BBQ, Yacht & Villa \| myCHEF Dubai |
| **Title reason** | Adds venue/format modifiers to capture yacht/villa bachelor-party searches and improve CTR. |
| **Current meta** | Bachelor party catering in Dubai with live BBQ grills, premium meats, and cocktail bar service for yacht and villa parties. Request a custom proposal today. |
| **Recommended meta** | Bachelor party catering in Dubai with live BBQ grills, premium meats & yacht/villa party service. Tailored quote in ~15 mins. |
| **Meta reason** | Adds speed, keeps format/venue signals. |
| **Current H1** | Bachelor Party Catering in Dubai |
| **Recommended H1** | **Bachelor Party Catering Dubai: Live BBQ, Yacht & Villa** |
| **Recommended H2/H3 structure** | H2: Bachelor Party Catering Formats; H3: Live BBQ & Grill Station; H3: Yacht Bachelor Party; H3: Villa Bachelor Feast; H2: Premium Meats & Hearty Menus; H2: What's Included; H2: Bachelor Party Catering Costs; H2: FAQs; H2: Book Your Bachelor Party Catering |
| **Content missing** | (a) Price anchor, (b) non-alcoholic pairing options (halal context), (c) link to `/bbq-catering-dubai` and `/yachts`, (d) group size guidance. |
| **Content to remove** | Ensure no implication of alcohol service as core offering; frame as "craft mocktails/mixers" in halal context. |
| **Keyword placement** | "Bachelor party catering Dubai" in title, H1, first 100 words. Use "live BBQ", "yacht bachelor party" in H2/H3. |
| **Internal links IN** | From `/private-party-catering-dubai` ("bachelor party"), `/catering-dubai` ("bachelor party catering Dubai"), `/bbq-catering-dubai` ("bachelor BBQ"), `/yachts` ("yacht party"). |
| **Internal links OUT** | To `/bbq-catering-dubai` ("BBQ catering Dubai"), `/yachts` ("yacht catering Dubai"), `/private-party-catering-dubai` ("private party catering Dubai"), `/dubai-catering-prices-guide` ("bachelor party catering cost"), `/bar-services` ("bar services Dubai"). |
| **CTA recommendations** | Hero primary: **Get a Bachelor Party Quote**. Hero secondary: **Chat on WhatsApp**. WhatsApp: `Hi myCHEF Dubai, I'd like a bachelor party catering quote in Dubai. Venue: [yacht/villa/home], Guests: [number], Date: [date]. (via mychef.ae/bachelor-party-catering-dubai)` |
| **CRO changes** | (1) Add TrustSignalStrip. (2) Add "From AED X/pp" price anchor. (3) Show grill imagery. (4) Add FAQ "Do you serve halal meats?" |
| **Priority** | **Medium** |

---

### Bachelorette Party Catering Dubai

| Field | Current / Recommended |
|-------|----------------------|
| **URL** | https://www.mychef.ae/bachelorette-party-catering-dubai |
| **Current apparent keyword target** | "bachelorette party catering Dubai" |
| **Recommended primary keyword** | **Bachelorette Party Catering Dubai** |
| **Secondary & long-tail keywords** | hen party catering Dubai, bachelorette brunch Dubai, bachelorette villa party Dubai, bachelorette canapés Dubai, ladies night catering Dubai, bachelorette grazing table Dubai, bachelorette mocktails Dubai, bachelorette dessert table Dubai, bridal shower catering Dubai |
| **Semantic terms** | hen party, bridal shower, elegant canapés, grazing table, cocktails, mocktails, dessert spread, villa celebration, rooftop party, ladies' night, pastel styling, bespoke menu, halal |
| **Customer questions** | How much does bachelorette party catering cost in Dubai? Can you do an elegant grazing table? Do you cater villa and rooftop parties? Can you create a brunch menu? Do you offer mocktails? How far in advance should I book? Can you style the dessert table? |
| **Search intent** | Commercial Investigation + Transactional |
| **Current title** | Bachelorette Party Catering Dubai |
| **Recommended title** | Bachelorette Party Catering Dubai \| Grazing, Brunch & Spa \| myCHEF Dubai |
| **Title reason** | Adds "grazing" and "brunch" modifiers to capture high-intent format searches; "spa" signals luxury experience. |
| **Current meta** | Bachelorette party catering in Dubai with elegant canapes, grazing tables, cocktails, mocktails, and dessert spreads for villa and rooftop celebrations. Request a proposal. |
| **Recommended meta** | Bachelorette party catering in Dubai: elegant canapés, grazing tables, brunch, mocktails & dessert spreads for villa & rooftop celebrations. Tailored quote in ~15 mins. |
| **Meta reason** | Adds brunch and speed, keeps format list. |
| **Current H1** | Bachelorette Party Catering in Dubai |
| **Recommended H1** | **Bachelorette Party Catering Dubai: Grazing, Brunch & Villa Celebrations** |
| **Recommended H2/H3 structure** | H2: Bachelorette Party Catering Styles; H3: Grazing Table & Canapés; H3: Bachelorette Brunch; H3: Villa/Rooftop Dinner; H2: Mocktails & Dessert Displays; H2: What's Included; H2: Bachelorette Catering Costs; H2: FAQs; H2: Book Your Bachelorette Party |
| **Content missing** | (a) Price anchor, (b) link to `/bridal-shower` if exists and `/baby-shower-catering-dubai` (similar aesthetic), (c) brunch-specific content, (d) styling/theme guidance. |
| **Content to remove** | Avoid "cocktails" as primary; keep "mocktails" first, mention bar services only as optional add-on. |
| **Keyword placement** | "Bachelorette party catering Dubai" in title, H1, first 100 words. Use "grazing table", "bachelorette brunch" in H2/H3. |
| **Internal links IN** | From `/private-party-catering-dubai` ("bachelorette party"), `/catering-dubai` ("bachelorette party catering Dubai"), `/baby-shower-catering-dubai` ("ladies' celebration"), `/afternoon-tea-catering-dubai` ("brunch"). |
| **Internal links OUT** | To `/afternoon-tea-catering-dubai` ("afternoon tea catering Dubai"), `/grazing-table-catering-dubai` ("grazing table Dubai"), `/mocktail-bar-catering-dubai` ("mocktail bar Dubai"), `/dubai-catering-prices-guide` ("bachelorette party catering cost"), `/private-party-catering-dubai` ("private party catering Dubai"). |
| **CTA recommendations** | Hero primary: **Get a Bachelorette Quote**. Hero secondary: **Chat on WhatsApp**. WhatsApp: `Hi myCHEF Dubai, I'd like a bachelorette party catering quote in Dubai. Style: [grazing/brunch/dinner], Guests: [number], Date: [date]. (via mychef.ae/bachelorette-party-catering-dubai)` |
| **CRO changes** | (1) Add TrustSignalStrip. (2) Add feminine, elegant imagery. (3) Add "From AED X/pp" price anchor. (4) Add styling options. |
| **Priority** | **Medium** |

---

### Afternoon Tea Catering Dubai

| Field | Current / Recommended |
|-------|----------------------|
| **URL** | https://www.mychef.ae/afternoon-tea-catering-dubai |
| **Current apparent keyword target** | "afternoon tea catering Dubai" / "high tea catering Dubai" |
| **Recommended primary keyword** | **Afternoon Tea Catering Dubai** |
| **Secondary & long-tail keywords** | high tea catering Dubai, afternoon tea party Dubai, high tea at home Dubai, afternoon tea birthday Dubai, afternoon tea baby shower Dubai, afternoon tea corporate Dubai, English afternoon tea Dubai, luxury high tea Dubai, afternoon tea menu Dubai, high tea setup Dubai |
| **Semantic terms** | finger sandwiches, scones, clotted cream, jam, petit fours, cakes, pastries, loose-leaf tea, tiered stand, elegant setup, home high tea, birthday tea, bridal shower tea, corporate tea |
| **Customer questions** | How much does afternoon tea catering cost in Dubai? Can you do high tea at home? What is included in an afternoon tea menu? Do you cater birthday or baby shower tea? Can you provide tiered stands and tableware? How far in advance should I book? Is the menu halal? |
| **Search intent** | Commercial Investigation + Transactional |
| **Current title** | Afternoon Tea Catering Dubai \| High Tea |
| **Recommended title** | Afternoon Tea Catering Dubai \| High Tea at Home & Events \| myCHEF Dubai |
| **Title reason** | Adds "at home & events" to capture venue/use-case intent and differentiate from restaurant tea. |
| **Current meta** | Afternoon tea and high tea catering in Dubai for birthdays, bridal showers, corporate events and home gatherings. Elegant savoury, scones, cakes and full service. |
| **Recommended meta** | Afternoon tea & high tea catering in Dubai for home gatherings, birthdays, bridal showers & corporate events. Savoury, scones, cakes & full service. Tailored quote in ~15 mins. |
| **Meta reason** | Adds speed, reorders use cases to lead with "home gatherings" (stronger private-chef angle). |
| **Current H1** | Afternoon Tea Catering in Dubai |
| **Recommended H1** | **Afternoon Tea Catering Dubai: High Tea at Home & Events** |
| **Recommended H2/H3 structure** | H2: Afternoon Tea Formats; H3: Classic English Afternoon Tea; H3: Contemporary High Tea; H3: Birthday/Baby Shower Tea; H2: What's on the Menu; H2: What's Included; H2: Afternoon Tea Catering Costs; H2: FAQs; H2: Book Your Afternoon Tea |
| **Content missing** | (a) Price anchor, (b) explicit menu items with Arabic/tropical twists, (c) link to `/baby-shower-catering-dubai` and `/birthday-catering-dubai`, (d) dietary options (gluten-free, vegan). |
| **Content to remove** | None major. |
| **Keyword placement** | "Afternoon tea catering Dubai" and "high tea catering Dubai" in title, H1, first 100 words. Use "high tea at home Dubai" in body. |
| **Internal links IN** | From `/catering-dubai` ("afternoon tea catering Dubai"), `/baby-shower-catering-dubai` ("high tea"), `/birthday-catering-dubai` ("afternoon tea"), `/bachelorette-party-catering-dubai` ("brunch"). |
| **Internal links OUT** | To `/baby-shower-catering-dubai` ("baby shower catering Dubai"), `/birthday-catering-dubai` ("birthday catering Dubai"), `/catering-packages-dubai` ("catering packages Dubai"), `/dubai-catering-prices-guide` ("afternoon tea catering cost"), `/mocktail-bar-catering-dubai` ("mocktail bar Dubai"). |
| **CTA recommendations** | Hero primary: **Get an Afternoon Tea Quote**. Hero secondary: **Chat on WhatsApp**. WhatsApp: `Hi myCHEF Dubai, I'd like an afternoon tea/high tea catering quote in Dubai. Occasion: [occasion], Guests: [number], Date: [date]. (via mychef.ae/afternoon-tea-catering-dubai)` |
| **CRO changes** | (1) Add TrustSignalStrip. (2) Add tiered-tea imagery. (3) Add "From AED X/pp" price anchor. (4) Add menu preview cards. |
| **Priority** | **Medium** |

---

### Housewarming Catering Dubai

| Field | Current / Recommended |
|-------|----------------------|
| **URL** | https://www.mychef.ae/housewarming-catering-dubai |
| **Current apparent keyword target** | "housewarming catering Dubai" |
| **Recommended primary keyword** | **Housewarming Catering Dubai** |
| **Secondary & long-tail keywords** | housewarming party catering Dubai, new home catering Dubai, housewarming BBQ Dubai, housewarming canapés Dubai, villa housewarming catering Dubai, apartment housewarming catering Dubai, housewarming buffet Dubai, housewarming menu Dubai, informal party catering Dubai |
| **Semantic terms** | new home, welcome party, relaxed menu, canapés, BBQ buffet, grazing table, mix-and-mingle, informal, full setup, cleanup, home celebration, villa warming, apartment warming |
| **Customer questions** | How much does housewarming catering cost in Dubai? Can you cater in my new apartment or villa? Do you offer relaxed, informal menus? Can you do a BBQ? Do you provide service staff? How far in advance should I book? Can you accommodate small groups? |
| **Search intent** | Commercial Investigation + Transactional |
| **Current title** | Housewarming Catering Dubai \| New Home |
| **Recommended title** | Housewarming Catering Dubai \| New Home & Villa Parties \| myCHEF Dubai |
| **Title reason** | Adds "villa parties" to capture high-value Dubai property type and broaden relevance. |
| **Current meta** | Housewarming party catering in Dubai: relaxed, delicious menus for new homes and villas across the city. From canapés to BBQ buffets, we design and manage the experience so you can enjoy your guests. |
| **Recommended meta** | Housewarming catering in Dubai for new homes & villas. Relaxed canapés, BBQ buffets & grazing tables — full setup & service so you can enjoy your guests. Tailored quote in ~15 mins. |
| **Meta reason** | Tightens wording, adds speed, keeps value proposition. |
| **Current H1** | Housewarming Catering in Dubai |
| **Recommended H1** | **Housewarming Catering Dubai: New Home & Villa Celebrations** |
| **Recommended H2/H3 structure** | H2: Housewarming Party Formats; H3: Canapé & Drinks Reception; H3: BBQ & Buffet; H3: Grazing Table; H2: Menu Ideas for Housewarmings; H2: What's Included; H2: Housewarming Catering Costs; H2: FAQs; H2: Book Your Housewarming Catering |
| **Content missing** | (a) Price anchor, (b) link to `/private-party-catering-dubai` and `/bbq-catering-dubai`, (c) apartment-specific guidance, (d) "new home" gift/packaging angle. |
| **Content to remove** | None major. |
| **Keyword placement** | "Housewarming catering Dubai" in title, H1, first 100 words. Use "housewarming party catering Dubai", "new home catering Dubai" in body. |
| **Internal links IN** | From `/catering-dubai` ("housewarming catering Dubai"), `/private-party-catering-dubai` ("housewarming"), `/villas-private-residences` ("villa housewarming"). |
| **Internal links OUT** | To `/private-party-catering-dubai` ("private party catering Dubai"), `/bbq-catering-dubai` ("BBQ catering Dubai"), `/grazing-table-catering-dubai` ("grazing table Dubai"), `/dubai-catering-prices-guide` ("housewarming catering cost"), `/catering-packages-dubai` ("catering packages Dubai"). |
| **CTA recommendations** | Hero primary: **Get a Housewarming Quote**. Hero secondary: **Chat on WhatsApp**. WhatsApp: `Hi myCHEF Dubai, I'd like a housewarming catering quote in Dubai. Venue: [apartment/villa], Guests: [number], Date: [date]. (via mychef.ae/housewarming-catering-dubai)` |
| **CRO changes** | (1) Add TrustSignalStrip. (2) Add cozy home imagery. (3) Add "From AED X/pp" price anchor. (4) Add "Relax — we handle setup & cleanup" microcopy. |
| **Priority** | **Medium** |

---

### Graduation Catering Dubai

| Field | Current / Recommended |
|-------|----------------------|
| **URL** | https://www.mychef.ae/graduation-catering-dubai |
| **Current apparent keyword target** | "graduation party catering Dubai" |
| **Recommended primary keyword** | **Graduation Party Catering Dubai** |
| **Secondary & long-tail keywords** | graduation catering Dubai, school graduation catering Dubai, university graduation party Dubai, graduation buffet Dubai, graduation canapés Dubai, graduation BBQ Dubai, prom party catering Dubai, graduation dinner party Dubai, graduation celebration catering Dubai |
| **Semantic terms** | graduation party, school leavers, university grads, buffet, canapés, live stations, celebration dinner, milestone, halal, dietary accommodation, full service, setup, cleanup |
| **Customer questions** | How much does graduation party catering cost in Dubai? Can you cater school or university graduations? Do you offer buffet and canapés? Can you do a BBQ? How far in advance should I book? Do you provide service staff? Can you handle mixed dietary needs? |
| **Search intent** | Commercial Investigation + Transactional |
| **Current title** | Graduation Party Dining Dubai \| School & Uni |
| **Recommended title** | Graduation Party Catering Dubai \| School, Uni & Home \| myCHEF Dubai |
| **Title reason** | Keeps primary keyword, adds "home" to capture private graduation celebrations, tightens title. |
| **Current meta** | Graduation party catering in Dubai for schools, universities and private celebrations. Buffet, canapés, live stations and full event service. Request a quote. |
| **Recommended meta** | Graduation party catering in Dubai for schools, universities & private celebrations. Buffet, canapés, live stations & full event service. Tailored quote in ~15 mins. |
| **Meta reason** | Adds speed, keeps format list. |
| **Current H1** | Graduation Party Catering in Dubai |
| **Recommended H1** | **Graduation Party Catering Dubai: School, University & Home Celebrations** |
| **Recommended H2/H3 structure** | H2: Graduation Party Formats; H3: School Graduation Catering; H3: University Graduation Party; H3: Home Graduation Celebration; H2: Menu Ideas for Graduations; H2: What's Included; H2: Graduation Catering Costs; H2: FAQs; H2: Book Your Graduation Catering |
| **Content missing** | (a) Price anchor, (b) link to `/corporate` for institutional enquiries, (c) dietary/cultural menu options, (d) group-size guidance. |
| **Content to remove** | None major. |
| **Keyword placement** | "Graduation party catering Dubai" in title, H1, first 100 words. Use "school graduation catering Dubai", "university graduation party Dubai" in body. |
| **Internal links IN** | From `/catering-dubai` ("graduation catering Dubai"), `/corporate` ("school catering"), `/private-party-catering-dubai` ("graduation party"). |
| **Internal links OUT** | To `/corporate` ("corporate catering Dubai"), `/private-party-catering-dubai` ("private party catering Dubai"), `/bbq-catering-dubai` ("BBQ catering Dubai"), `/dubai-catering-prices-guide` ("graduation catering cost"), `/catering-packages-dubai` ("catering packages Dubai"). |
| **CTA recommendations** | Hero primary: **Get a Graduation Quote**. Hero secondary: **Chat on WhatsApp**. WhatsApp: `Hi myCHEF Dubai, I'd like a graduation party catering quote in Dubai. Type: [school/uni/home], Guests: [number], Date: [date]. (via mychef.ae/graduation-catering-dubai)` |
| **CRO changes** | (1) Add TrustSignalStrip. (2) Add celebratory imagery. (3) Add "From AED X/pp" price anchor. (4) Add group-size selector. |
| **Priority** | **Medium** |

---

### Farewell Catering Dubai

| Field | Current / Recommended |
|-------|----------------------|
| **URL** | https://www.mychef.ae/farewell-catering-dubai |
| **Current apparent keyword target** | "farewell party catering Dubai" / "retirement party catering Dubai" |
| **Recommended primary keyword** | **Farewell & Retirement Catering Dubai** |
| **Secondary & long-tail keywords** | farewell catering Dubai, retirement party catering Dubai, office send-off catering Dubai, goodbye party catering Dubai, leaving party catering Dubai, farewell buffet Dubai, farewell canapés Dubai, corporate farewell catering Dubai, retirement dinner Dubai, farewell lunch Dubai |
| **Semantic terms** | send-off, retirement, office farewell, goodbye gathering, buffet, canapés, live stations, celebration lunch, elegant dinner, halal, full service, dietary accommodation |
| **Customer questions** | How much does farewell catering cost in Dubai? Can you cater office send-offs? Do you offer retirement party menus? Can you do a buffet or canapés? How far in advance should I book? Do you provide service staff? Can you handle dietary restrictions? |
| **Search intent** | Commercial Investigation + Transactional |
| **Current title** | Farewell & Retirement Dining Dubai \| Send-Off |
| **Recommended title** | Farewell & Retirement Catering Dubai \| Office Send-Offs \| myCHEF Dubai |
| **Title reason** | Adds "office send-offs" to capture B2B/farewell-intent searches and clarify use case. |
| **Current meta** | Farewell and retirement party catering in Dubai for office send-offs, retirement celebrations and goodbye gatherings. Buffets, canapés, live stations and full service. |
| **Recommended meta** | Farewell & retirement party catering in Dubai for office send-offs, retirement celebrations & goodbye gatherings. Buffets, canapés, live stations & full service. Tailored quote in ~15 mins. |
| **Meta reason** | Adds speed, tightens wording. |
| **Current H1** | Farewell & Retirement Catering in Dubai |
| **Recommended H1** | **Farewell & Retirement Catering Dubai: Office Send-Offs & Celebrations** |
| **Recommended H2/H3 structure** | H2: Farewell & Retirement Formats; H3: Office Send-Off Lunch; H3: Retirement Dinner Party; H3: Goodbye Gathering at Home; H2: Menu Ideas for Farewells; H2: What's Included; H2: Farewell Catering Costs; H2: FAQs; H2: Book Your Farewell Catering |
| **Content missing** | (a) Price anchor, (b) link to `/corporate` and `/private-party-catering-dubai`, (c) dietary/cultural considerations, (d) group-size guidance. |
| **Content to remove** | None major. |
| **Keyword placement** | "Farewell & retirement catering Dubai" in title, H1, first 100 words. Use "retirement party catering Dubai", "office send-off catering Dubai" in body. |
| **Internal links IN** | From `/catering-dubai` ("farewell catering Dubai"), `/corporate` ("office send-off"), `/private-party-catering-dubai` ("goodbye party"). |
| **Internal links OUT** | To `/corporate` ("corporate catering Dubai"), `/private-party-catering-dubai` ("private party catering Dubai"), `/dubai-catering-prices-guide` ("farewell catering cost"), `/catering-packages-dubai` ("catering packages Dubai"). |
| **CTA recommendations** | Hero primary: **Get a Farewell Quote**. Hero secondary: **Chat on WhatsApp**. WhatsApp: `Hi myCHEF Dubai, I'd like a farewell/retirement catering quote in Dubai. Occasion: [send-off/retirement], Guests: [number], Date: [date]. (via mychef.ae/farewell-catering-dubai)` |
| **CRO changes** | (1) Add TrustSignalStrip. (2) Add warm, celebratory imagery. (3) Add "From AED X/pp" price anchor. (4) Add corporate vs private selector. |
| **Priority** | **Medium** |

---

### Reunion Catering Dubai

| Field | Current / Recommended |
|-------|----------------------|
| **URL** | https://www.mychef.ae/reunion-catering-dubai |
| **Current apparent keyword target** | "reunion catering Dubai" |
| **Recommended primary keyword** | **Reunion Catering Dubai** |
| **Secondary & long-tail keywords** | family reunion catering Dubai, friends reunion catering Dubai, school reunion catering Dubai, reunion party catering Dubai, reunion buffet Dubai, reunion BBQ Dubai, reunion dinner Dubai, large group catering Dubai, villa reunion catering Dubai |
| **Semantic terms** | family gathering, friends get-together, school reunion, shared menu, live station, villa service, full setup, nostalgic menu, halal, dietary accommodation, large group |
| **Customer questions** | How much does reunion catering cost in Dubai? Can you cater a large family reunion? Do you offer school reunion menus? Can you do a BBQ or buffet? How far in advance should I book? Do you provide service staff? Can you cater at a villa? |
| **Search intent** | Commercial Investigation + Transactional |
| **Current title** | Reunion Catering Dubai \| Family & Friends |
| **Recommended title** | Reunion Catering Dubai \| Family, Friends & School \| myCHEF Dubai |
| **Title reason** | Adds "school" to capture reunion-intent searches beyond family/friends. |
| **Current meta** | Reunion catering in Dubai for family gatherings, school reunions and friends get-togethers. Shared menus, live stations, villa service and full setup. Request a quote. |
| **Recommended meta** | Reunion catering in Dubai for family gatherings, school reunions & friends get-togethers. Shared menus, live stations, villa service & full setup. Tailored quote in ~15 mins. |
| **Meta reason** | Adds speed, tightens wording. |
| **Current H1** | Reunion Catering in Dubai |
| **Recommended H1** | **Reunion Catering Dubai: Family, Friends & School Reunions** |
| **Recommended H2/H3 structure** | H2: Reunion Catering Formats; H3: Family Reunion; H3: Friends Get-Together; H3: School Reunion; H2: Shared Menu Ideas; H2: What's Included; H2: Reunion Catering Costs; H2: FAQs; H2: Book Your Reunion Catering |
| **Content missing** | (a) Price anchor, (b) link to `/private-party-catering-dubai` and `/villas-private-residences`, (c) large-group logistics, (d) nostalgic/family-style menu ideas. |
| **Content to remove** | None major. |
| **Keyword placement** | "Reunion catering Dubai" in title, H1, first 100 words. Use "family reunion catering Dubai", "school reunion catering Dubai" in H2/H3. |
| **Internal links IN** | From `/catering-dubai` ("reunion catering Dubai"), `/private-party-catering-dubai` ("reunion"), `/villas-private-residences` ("villa reunion"). |
| **Internal links OUT** | To `/private-party-catering-dubai` ("private party catering Dubai"), `/villas-private-residences` ("villa catering Dubai"), `/bbq-catering-dubai` ("BBQ catering Dubai"), `/dubai-catering-prices-guide` ("reunion catering cost"), `/catering-packages-dubai` ("catering packages Dubai"). |
| **CTA recommendations** | Hero primary: **Get a Reunion Quote**. Hero secondary: **Chat on WhatsApp**. WhatsApp: `Hi myCHEF Dubai, I'd like a reunion catering quote in Dubai. Type: [family/friends/school], Guests: [number], Date: [date]. (via mychef.ae/reunion-catering-dubai)` |
| **CRO changes** | (1) Add TrustSignalStrip. (2) Add warm group imagery. (3) Add "From AED X/pp" price anchor. (4) Add reunion-type selector. |
| **Priority** | **Medium** |

---

### Father's Day Catering Dubai

| Field | Current / Recommended |
|-------|----------------------|
| **URL** | https://www.mychef.ae/fathers-day-catering-dubai |
| **Current apparent keyword target** | "Father's Day catering Dubai" |
| **Recommended primary keyword** | **Father's Day Catering Dubai** |
| **Secondary & long-tail keywords** | Father's Day brunch Dubai, Father's Day BBQ Dubai, Father's Day lunch Dubai, Father's Day private dining Dubai, Father's Day family feast Dubai, Father's Day at home Dubai, Father's Day grill Dubai, Father's Day catering packages Dubai |
| **Semantic terms** | Dad's day, family brunch, BBQ feast, grilled meats, brunch spread, home celebration, family lunch, premium cuts, relaxed dining, halal, full service, surprise meal |
| **Customer questions** | How much does Father's Day catering cost in Dubai? Can you do a Father's Day brunch at home? Do you offer BBQ menus? Can you cater a family lunch? How far in advance should I book? Do you provide service staff? |
| **Search intent** | Commercial Investigation + Transactional (seasonal) |
| **Current title** | Father's Day Catering Dubai \| Brunch & BBQ |
| **Recommended title** | Father's Day Catering Dubai \| Brunch, BBQ & Family Lunch \| myCHEF Dubai |
| **Title reason** | Adds "family lunch" to capture broader family-celebration intent. |
| **Current meta** | Father's Day catering in Dubai: brunch, BBQ, family lunches and private dining to celebrate Dad. Full setup, custom menus and service. Request a quote. |
| **Recommended meta** | Father's Day catering in Dubai: brunch, BBQ, family lunches & private dining to celebrate Dad. Full setup, custom menus & service. Tailored quote in ~15 mins. |
| **Meta reason** | Adds speed, tightens wording. |
| **Current H1** | Father's Day Catering in Dubai |
| **Recommended H1** | **Father's Day Catering Dubai: Brunch, BBQ & Family Lunch** |
| **Recommended H2/H3 structure** | H2: Father's Day Dining Options; H3: Father's Day Brunch; H3: BBQ & Grill Feast; H3: Family Lunch at Home; H2: Menu Ideas for Dad; H2: What's Included; H2: Father's Day Catering Costs; H2: FAQs; H2: Book Your Father's Day Catering |
| **Content missing** | (a) Price anchor, (b) link to `/bbq-catering-dubai` and `/family-feast-package-dubai`, (c) seasonal booking deadline note, (d) meat/premium-cut menu focus. |
| **Content to remove** | None major. |
| **Keyword placement** | "Father's Day catering Dubai" in title, H1, first 100 words. Use "Father's Day brunch Dubai", "Father's Day BBQ Dubai" in H2/H3. |
| **Internal links IN** | From `/catering-dubai` ("Father's Day catering Dubai"), `/bbq-catering-dubai` ("Father's Day BBQ"), `/family-feast-package-dubai` ("family feast"). |
| **Internal links OUT** | To `/bbq-catering-dubai` ("BBQ catering Dubai"), `/family-feast-package-dubai` ("family feast package Dubai"), `/private-chef-dubai` ("private chef Dubai"), `/dubai-catering-prices-guide` ("Father's Day catering cost"), `/catering-packages-dubai` ("catering packages Dubai"). |
| **CTA recommendations** | Hero primary: **Get a Father's Day Quote**. Hero secondary: **Chat on WhatsApp**. WhatsApp: `Hi myCHEF Dubai, I'd like a Father's Day catering quote in Dubai. Format: [brunch/BBQ/lunch], Guests: [number], Date: [date]. (via mychef.ae/fathers-day-catering-dubai)` |
| **CRO changes** | (1) Add TrustSignalStrip. (2) Add seasonal banner with booking deadline. (3) Add "From AED X/pp" price anchor. (4) Add dad-focused imagery. |
| **Priority** | **Medium** |

---

### Mother's Day Catering Dubai

| Field | Current / Recommended |
|-------|----------------------|
| **URL** | https://www.mychef.ae/mothers-day-catering-dubai |
| **Current apparent keyword target** | "Mother's Day catering Dubai" |
| **Recommended primary keyword** | **Mother's Day Catering Dubai** |
| **Secondary & long-tail keywords** | Mother's Day brunch Dubai, Mother's Day lunch Dubai, Mother's Day high tea Dubai, Mother's Day private dining Dubai, Mother's Day at home Dubai, Mother's Day catering packages Dubai, Mother's Day flowers and food Dubai, Mother's Day celebration Dubai |
| **Semantic terms** | Mum's day, elegant brunch, private lunch, high tea, flowers, bespoke menu, home celebration, sophisticated dining, halal, full service, surprise meal |
| **Customer questions** | How much does Mother's Day catering cost in Dubai? Can you do a Mother's Day brunch at home? Do you offer high tea? Can you include flowers or styling? How far in advance should I book? Do you provide service staff? |
| **Search intent** | Commercial Investigation + Transactional (seasonal) |
| **Current title** | Mother's Day Catering Dubai \| Brunch & Lunch |
| **Recommended title** | Mother's Day Catering Dubai \| Brunch, Lunch & High Tea \| myCHEF Dubai |
| **Title reason** | Adds "high tea" modifier, a top Mother's Day format in Dubai. |
| **Current meta** | Mother's Day catering in Dubai: elegant brunch, private lunch and high tea at home or venue. Spoil her with a bespoke menu, flowers and seamless service. |
| **Recommended meta** | Mother's Day catering in Dubai: elegant brunch, private lunch & high tea at home or venue. Bespoke menu, flowers & seamless service. Tailored quote in ~15 mins. |
| **Meta reason** | Adds speed, tightens wording. |
| **Current H1** | Mother's Day Catering in Dubai |
| **Recommended H1** | **Mother's Day Catering Dubai: Brunch, Lunch & High Tea** |
| **Recommended H2/H3 structure** | H2: Mother's Day Dining Options; H3: Mother's Day Brunch; H3: Private Lunch; H3: High Tea at Home; H2: Styling & Floral Add-Ons; H2: What's Included; H2: Mother's Day Catering Costs; H2: FAQs; H2: Book Your Mother's Day Catering |
| **Content missing** | (a) Price anchor, (b) link to `/afternoon-tea-catering-dubai`, (c) floral/styling add-on detail, (d) seasonal booking deadline. |
| **Content to remove** | None major. |
| **Keyword placement** | "Mother's Day catering Dubai" in title, H1, first 100 words. Use "Mother's Day brunch Dubai", "Mother's Day high tea Dubai" in H2/H3. |
| **Internal links IN** | From `/catering-dubai` ("Mother's Day catering Dubai"), `/afternoon-tea-catering-dubai` ("Mother's Day tea"), `/private-chef-dubai` ("private lunch"). |
| **Internal links OUT** | To `/afternoon-tea-catering-dubai` ("afternoon tea catering Dubai"), `/private-chef-dubai` ("private chef Dubai"), `/catering-packages-dubai` ("catering packages Dubai"), `/dubai-catering-prices-guide` ("Mother's Day catering cost"), `/family-feast-package-dubai` ("family feast package Dubai"). |
| **CTA recommendations** | Hero primary: **Get a Mother's Day Quote**. Hero secondary: **Chat on WhatsApp**. WhatsApp: `Hi myCHEF Dubai, I'd like a Mother's Day catering quote in Dubai. Format: [brunch/lunch/high tea], Guests: [number], Date: [date]. (via mychef.ae/mothers-day-catering-dubai)` |
| **CRO changes** | (1) Add TrustSignalStrip. (2) Add elegant floral imagery. (3) Add "From AED X/pp" price anchor. (4) Add seasonal booking deadline banner. |
| **Priority** | **Medium** |

---

### Valentine's Day Catering Dubai

| Field | Current / Recommended |
|-------|----------------------|
| **URL** | https://www.mychef.ae/valentines-day-catering-dubai |
| **Current apparent keyword target** | "Valentine's Day private dining Dubai" |
| **Recommended primary keyword** | **Valentine's Day Private Dining Dubai** |
| **Secondary & long-tail keywords** | Valentine's Day catering Dubai, romantic dinner Dubai, Valentine's dinner at home Dubai, Valentine's Day chef Dubai, proposal dinner Dubai, anniversary Valentine's Dubai, intimate Valentine's menu Dubai, Valentine's Day villa dining Dubai |
| **Semantic terms** | romantic dinner, candlelit, roses, bespoke menu, couple's dining, proposal, intimate, private chef, tasting menu, dessert for two, halal, full service |
| **Customer questions** | How much does Valentine's Day private dining cost in Dubai? Can a private chef cook a romantic dinner at home? Do you offer proposal dinner setups? Can you create a candlelit setting? How far in advance should I book? What cuisines do you offer? |
| **Search intent** | Commercial Investigation + Transactional (seasonal) |
| **Current title** | Valentine's Day Private Dining Dubai |
| **Recommended title** | Valentine's Day Private Dining Dubai \| Romantic Chef at Home \| myCHEF Dubai |
| **Title reason** | Adds "romantic chef at home" to capture at-home Valentine's intent and differentiate from restaurants. |
| **Current meta** | Valentine's Day private dining and romantic catering in Dubai. Candlelit dinners for two, proposals, anniversaries and intimate celebrations at home or venue. |
| **Recommended meta** | Valentine's Day private dining in Dubai: romantic chef at home, candlelit dinners for two, proposals & anniversaries. Tailored quote in ~15 mins. |
| **Meta reason** | Adds "chef at home" and speed, keeps romantic descriptors. |
| **Current H1** | Valentine's Day Private Dining in Dubai |
| **Recommended H1** | **Valentine's Day Private Dining Dubai: Romantic Chef at Home** |
| **Recommended H2/H3 structure** | H2: Valentine's Day Dining Experiences; H3: Romantic Dinner for Two; H3: Proposal Dinner Setup; H3: Intimate Celebration at Home; H2: Bespoke Valentine's Menu Ideas; H2: What's Included; H2: Valentine's Dining Costs; H2: FAQs; H2: Book Your Valentine's Dining |
| **Content missing** | (a) Price anchor, (b) link to `/proposal-dinner-dubai` and `/romantic-dinner-dubai`, (c) proposal-specific content, (d) candlelit setup details. |
| **Content to remove** | None major. |
| **Keyword placement** | "Valentine's Day private dining Dubai" in title, H1, first 100 words. Use "Valentine's Day catering Dubai", "romantic dinner Dubai" in body. |
| **Internal links IN** | From `/catering-dubai` ("Valentine's Day"), `/romantic-dinner-dubai` ("Valentine's"), `/proposal-dinner-dubai` ("proposal"), `/anniversary-catering-dubai` ("anniversary"). |
| **Internal links OUT** | To `/romantic-dinner-dubai` ("romantic dinner Dubai"), `/proposal-dinner-dubai` ("proposal dinner Dubai"), `/private-chef-dubai` ("private chef Dubai"), `/catering-packages-dubai` ("catering packages Dubai"), `/dubai-catering-prices-guide` ("Valentine's dinner cost"). |
| **CTA recommendations** | Hero primary: **Get a Valentine's Quote**. Hero secondary: **Chat on WhatsApp**. WhatsApp: `Hi myCHEF Dubai, I'd like a Valentine's Day private dining quote in Dubai. Experience: [dinner for two/proposal/anniversary], Date: [date], Guests: [number]. (via mychef.ae/valentines-day-catering-dubai)` |
| **CRO changes** | (1) Add TrustSignalStrip. (2) Add romantic imagery. (3) Add "From AED X/pp" price anchor. (4) Add seasonal booking deadline banner. (5) Add proposal package teaser. |
| **Priority** | **Medium** |

---

### Easter Catering Dubai

| Field | Current / Recommended |
|-------|----------------------|
| **URL** | https://www.mychef.ae/easter-catering-dubai |
| **Current apparent keyword target** | "Easter catering Dubai" |
| **Recommended primary keyword** | **Easter Catering Dubai** |
| **Secondary & long-tail keywords** | Easter brunch Dubai, Easter lunch Dubai, Easter roast Dubai, Easter garden party Dubai, Easter catering at home Dubai, Easter buffet Dubai, Easter family feast Dubai, Easter dessert table Dubai, Easter catering packages Dubai |
| **Semantic terms** | Easter Sunday, spring brunch, roast lamb, garden party, family feast, hot cross buns, Easter eggs, dessert table, home celebration, halal, full service, seasonal menu |
| **Customer questions** | How much does Easter catering cost in Dubai? Can you do an Easter brunch at home? Do you offer roast lunch menus? Can you cater a garden party? How far in advance should I book? Do you provide service staff? |
| **Search intent** | Commercial Investigation + Transactional (seasonal) |
| **Current title** | Easter Catering Dubai \| Brunch & Lunch |
| **Recommended title** | Easter Catering Dubai \| Brunch, Roast & Garden Party \| myCHEF Dubai |
| **Title reason** | Adds "roast" and "garden party" modifiers to capture high-intent Easter format searches. |
| **Current meta** | Easter catering in Dubai. Celebrate with a bespoke spring brunch, roast lunch or garden party menu crafted by a private chef for family and friends at home or venue. |
| **Recommended meta** | Easter catering in Dubai: bespoke spring brunch, roast lunch & garden party menus crafted by a private chef for family & friends at home or venue. Tailored quote in ~15 mins. |
| **Meta reason** | Adds speed, tightens wording. |
| **Current H1** | Easter Catering in Dubai |
| **Recommended H1** | **Easter Catering Dubai: Brunch, Roast & Garden Party** |
| **Recommended H2/H3 structure** | H2: Easter Catering Options; H3: Easter Brunch; H3: Roast Lunch; H3: Garden Party; H2: Easter Menu Ideas; H2: What's Included; H2: Easter Catering Costs; H2: FAQs; H2: Book Your Easter Catering |
| **Content missing** | (a) Price anchor, (b) link to `/family-feast-package-dubai`, (c) halal roast options, (d) Easter dessert table content. |
| **Content to remove** | None major. |
| **Keyword placement** | "Easter catering Dubai" in title, H1, first 100 words. Use "Easter brunch Dubai", "Easter roast Dubai" in H2/H3. |
| **Internal links IN** | From `/catering-dubai` ("Easter catering Dubai"), `/festive-catering-dubai` ("Easter"), `/family-feast-package-dubai` ("family feast"), `/private-chef-dubai` ("private chef"). |
| **Internal links OUT** | To `/family-feast-package-dubai` ("family feast package Dubai"), `/private-chef-dubai` ("private chef Dubai"), `/bbq-catering-dubai` ("BBQ catering Dubai"), `/dubai-catering-prices-guide` ("Easter catering cost"), `/catering-packages-dubai` ("catering packages Dubai"). |
| **CTA recommendations** | Hero primary: **Get an Easter Quote**. Hero secondary: **Chat on WhatsApp**. WhatsApp: `Hi myCHEF Dubai, I'd like an Easter catering quote in Dubai. Format: [brunch/roast/garden party], Guests: [number], Date: [date]. (via mychef.ae/easter-catering-dubai)` |
| **CRO changes** | (1) Add TrustSignalStrip. (2) Add spring/garden imagery. (3) Add "From AED X/pp" price anchor. (4) Add seasonal booking deadline banner. |
| **Priority** | **Medium** |

---

### Halloween Catering Dubai

| Field | Current / Recommended |
|-------|----------------------|
| **URL** | https://www.mychef.ae/halloween-catering-dubai |
| **Current apparent keyword target** | "Halloween catering Dubai" |
| **Recommended primary keyword** | **Halloween Catering Dubai** |
| **Secondary & long-tail keywords** | Halloween party catering Dubai, Halloween party food Dubai, spooky themed catering Dubai, kids Halloween catering Dubai, Halloween canapés Dubai, Halloween dessert table Dubai, Halloween buffet Dubai, Halloween at home Dubai, Halloween themed treats Dubai |
| **Semantic terms** | spooky, themed treats, pumpkin, trick-or-treat, costume party, kids party, eerie elegant, black & orange, themed canapés, dessert table, halal, fun food |
| **Customer questions** | How much does Halloween catering cost in Dubai? Can you do spooky themed menus? Do you cater kids' Halloween parties? Can you create a Halloween dessert table? How far in advance should I book? Do you provide themed treats? |
| **Search intent** | Commercial Investigation + Transactional (seasonal) |
| **Current title** | Halloween Dining Dubai \| Spooky Party Menus |
| **Recommended title** | Halloween Catering Dubai \| Spooky Party Menus & Treats \| myCHEF Dubai |
| **Title reason** | Standardises primary keyword to "Halloween catering Dubai" and adds "treats" for kids-party intent. |
| **Current meta** | Halloween catering in Dubai. Spooky, stylish menus for home parties, kids events and venue celebrations. Private chef service, themed treats and full setup included. |
| **Recommended meta** | Halloween catering in Dubai: spooky, stylish menus for home parties, kids events & venue celebrations. Themed treats & full setup. Tailored quote in ~15 mins. |
| **Meta reason** | Adds speed, tightens wording. |
| **Current H1** | Halloween Catering in Dubai |
| **Recommended H1** | **Halloween Catering Dubai: Spooky Party Menus & Treats** |
| **Recommended H2/H3 structure** | H2: Halloween Catering Formats; H3: Kids' Halloween Party; H3: Spooky Adult Party; H3: Halloween Dessert Table; H2: Themed Menu Ideas; H2: What's Included; H2: Halloween Catering Costs; H2: FAQs; H2: Book Your Halloween Catering |
| **Content missing** | (a) Price anchor, (b) link to `/kids-birthday-catering-dubai` for kids' party angle, (c) themed treat examples, (d) allergy-aware note for kids. |
| **Content to remove** | None major. |
| **Keyword placement** | "Halloween catering Dubai" in title, H1, first 100 words. Use "Halloween party catering Dubai", "spooky themed catering Dubai" in body. |
| **Internal links IN** | From `/catering-dubai` ("Halloween catering Dubai"), `/kids-birthday-catering-dubai` ("kids party"), `/private-party-catering-dubai` ("Halloween party"), `/festive-catering-dubai` ("Halloween"). |
| **Internal links OUT** | To `/kids-birthday-catering-dubai` ("kids birthday catering Dubai"), `/private-party-catering-dubai` ("private party catering Dubai"), `/dessert-table-catering-dubai` ("dessert table Dubai"), `/dubai-catering-prices-guide` ("Halloween catering cost"), `/catering-packages-dubai` ("catering packages Dubai"). |
| **CTA recommendations** | Hero primary: **Get a Halloween Quote**. Hero secondary: **Chat on WhatsApp**. WhatsApp: `Hi myCHEF Dubai, I'd like a Halloween catering quote in Dubai. Audience: [kids/adults/family], Guests: [number], Date: [date]. (via mychef.ae/halloween-catering-dubai)` |
| **CRO changes** | (1) Add TrustSignalStrip. (2) Add playful spooky imagery. (3) Add "From AED X/pp" price anchor. (4) Add themed menu preview. |
| **Priority** | **Medium** |

---

### Chinese New Year Catering Dubai

| Field | Current / Recommended |
|-------|----------------------|
| **URL** | https://www.mychef.ae/chinese-new-year-catering-dubai |
| **Current apparent keyword target** | "Chinese New Year catering Dubai" |
| **Recommended primary keyword** | **Chinese New Year Catering Dubai** |
| **Secondary & long-tail keywords** | Lunar New Year catering Dubai, Chinese New Year menu Dubai, dim sum catering Dubai, Peking duck Dubai, live noodle station Dubai, Chinese New Year family banquet Dubai, Spring Festival catering Dubai, Chinese catering Dubai, Asian catering Dubai |
| **Semantic terms** | Lunar New Year, Spring Festival, dim sum, Peking duck, live noodle station, family banquet, lucky dishes, red envelopes, dumplings, longevity noodles, whole fish, halal, full service |
| **Customer questions** | How much does Chinese New Year catering cost in Dubai? Can you create a Lunar New Year menu? Do you offer dim sum and Peking duck? Can you set up a live noodle station? How far in advance should I book? Do you cater family banquets? |
| **Search intent** | Commercial Investigation + Transactional (seasonal) |
| **Current title** | Chinese New Year Catering Dubai \| Feasts |
| **Recommended title** | Chinese New Year Catering Dubai \| Dim Sum, Duck & Live Noodles \| myCHEF Dubai |
| **Title reason** | Adds specific menu items (dim sum, duck, live noodles) to capture high-intent food-specific searches. |
| **Current meta** | Chinese New Year catering in Dubai: Lunar New Year menus, dim sum, Peking duck, live noodle stations and family banquets at home or venues. Request a quote. |
| **Recommended meta** | Chinese New Year catering in Dubai: Lunar New Year menus, dim sum, Peking duck, live noodle stations & family banquets at home or venues. Tailored quote in ~15 mins. |
| **Meta reason** | Adds speed, tightens wording. |
| **Current H1** | Chinese New Year Catering in Dubai |
| **Recommended H1** | **Chinese New Year Catering Dubai: Dim Sum, Duck & Live Noodles** |
| **Recommended H2/H3 structure** | H2: Chinese New Year Menus; H3: Dim Sum & Starter Spread; H3: Peking Duck & Signature Dishes; H3: Live Noodle Station; H3: Family Banquet Setup; H2: Lunar New Year Traditions on the Menu; H2: What's Included; H2: Chinese New Year Catering Costs; H2: FAQs; H2: Book Your Chinese New Year Catering |
| **Content missing** | (a) Price anchor, (b) link to `/asian-catering-dubai` and `/sushi-catering-dubai`, (c) lucky dish symbolism, (d) halal preparation note for Chinese dishes. |
| **Content to remove** | None major. |
| **Keyword placement** | "Chinese New Year catering Dubai" in title, H1, first 100 words. Use "Lunar New Year catering Dubai", "dim sum catering Dubai", "Peking duck Dubai" in H2/H3. |
| **Internal links IN** | From `/catering-dubai` ("Chinese New Year catering Dubai"), `/festive-catering-dubai` ("Chinese New Year"), `/asian-catering-dubai` ("Asian catering"), `/cuisines-dubai` ("Chinese cuisine"). |
| **Internal links OUT** | To `/asian-catering-dubai` ("Asian catering Dubai"), `/live-cooking-stations-dubai` ("live cooking stations Dubai"), `/cuisines-dubai` ("cuisines Dubai"), `/dubai-catering-prices-guide` ("Chinese New Year catering cost"), `/catering-packages-dubai` ("catering packages Dubai"). |
| **CTA recommendations** | Hero primary: **Get a CNY Quote**. Hero secondary: **Chat on WhatsApp**. WhatsApp: `Hi myCHEF Dubai, I'd like a Chinese New Year catering quote in Dubai. Dishes: [dim sum/duck/noodles/banquet], Guests: [number], Date: [date]. (via mychef.ae/chinese-new-year-catering-dubai)` |
| **CRO changes** | (1) Add TrustSignalStrip. (2) Add festive red/gold imagery. (3) Add "From AED X/pp" price anchor. (4) Add live station video/animation. |
| **Priority** | **Medium** |

---

### Holi Catering Dubai

| Field | Current / Recommended |
|-------|----------------------|
| **URL** | https://www.mychef.ae/holi-catering-dubai |
| **Current apparent keyword target** | "Holi catering Dubai" |
| **Recommended primary keyword** | **Holi Catering Dubai** |
| **Secondary & long-tail keywords** | Holi festival catering Dubai, Indian festival catering Dubai, Holi party food Dubai, chaat station Dubai, thandai Dubai, Holi buffet Dubai, Holi catering at home Dubai, Holi villa party Dubai, Indian street food Dubai, biryani catering Dubai |
| **Semantic terms** | festival of colours, Indian street food, chaat, thandai, biryani, colourful desserts, villa party, home celebration, halal, vegetarian options, full service, live station |
| **Customer questions** | How much does Holi catering cost in Dubai? Can you create an Indian festival menu? Do you offer chaat stations? Can you make thandai? Do you cater Holi villa parties? How far in advance should I book? Do you provide vegetarian options? |
| **Search intent** | Commercial Investigation + Transactional (seasonal) |
| **Current title** | Holi Catering Dubai \| Festival Feasts |
| **Recommended title** | Holi Catering Dubai \| Chaat, Thandai & Colourful Feasts \| myCHEF Dubai |
| **Title reason** | Adds specific menu items (chaat, thandai) and "colourful feasts" to capture food-specific and festive searches. |
| **Current meta** | Holi catering in Dubai: vibrant Indian festival menus, chaat stations, thandai, biryanis and colourful desserts for home, villa and corporate celebrations. |
| **Recommended meta** | Holi catering in Dubai: vibrant Indian festival menus, chaat stations, thandai, biryanis & colourful desserts for home, villa & corporate celebrations. Tailored quote in ~15 mins. |
| **Meta reason** | Adds speed, tightens wording. |
| **Current H1** | Holi Catering in Dubai |
| **Recommended H1** | **Holi Catering Dubai: Chaat, Thandai & Colourful Feasts** |
| **Recommended H2/H3 structure** | H2: Holi Festival Menus; H3: Chaat Station; H3: Thandai & Drinks; H3: Biryani & Mains; H3: Colourful Desserts; H2: Holi Party Setup; H2: What's Included; H2: Holi Catering Costs; H2: FAQs; H2: Book Your Holi Catering |
| **Content missing** | (a) Price anchor, (b) link to `/indian-catering-dubai` and `/vegetarian-catering-dubai`, (c) vegetarian/Jain options, (d) colour-safe food serving note. |
| **Content to remove** | None major. |
| **Keyword placement** | "Holi catering Dubai" in title, H1, first 100 words. Use "Holi festival catering Dubai", "chaat station Dubai", "thandai Dubai" in H2/H3. |
| **Internal links IN** | From `/catering-dubai` ("Holi catering Dubai"), `/festive-catering-dubai` ("Holi"), `/indian-catering-dubai` ("Indian catering"), `/cuisines-dubai` ("Indian cuisine"). |
| **Internal links OUT** | To `/indian-catering-dubai` ("Indian catering Dubai"), `/vegetarian-catering-dubai` ("vegetarian catering Dubai"), `/live-cooking-stations-dubai` ("live cooking stations Dubai"), `/dubai-catering-prices-guide` ("Holi catering cost"), `/catering-packages-dubai` ("catering packages Dubai"). |
| **CTA recommendations** | Hero primary: **Get a Holi Quote**. Hero secondary: **Chat on WhatsApp**. WhatsApp: `Hi myCHEF Dubai, I'd like a Holi catering quote in Dubai. Menu focus: [chaat/thandai/biryani/full feast], Guests: [number], Date: [date]. (via mychef.ae/holi-catering-dubai)` |
| **CRO changes** | (1) Add TrustSignalStrip. (2) Add vibrant colour imagery. (3) Add "From AED X/pp" price anchor. (4) Add vegetarian/Jain badge. |
| **Priority** | **Medium** |

---

### UAE National Day Catering Dubai

| Field | Current / Recommended |
|-------|----------------------|
| **URL** | https://www.mychef.ae/uae-national-day-catering-dubai |
| **Current apparent keyword target** | "UAE National Day catering Dubai" |
| **Recommended primary keyword** | **UAE National Day Catering Dubai** |
| **Secondary & long-tail keywords** | 2 December catering Dubai, UAE National Day menu Dubai, Emirati catering Dubai, National Day buffet Dubai, National Day corporate catering Dubai, National Day villa celebration Dubai, National Day BBQ Dubai, Arabic National Day menu Dubai |
| **Semantic terms** | 2 December, UAE flag, Emirati dishes, live grills, elegant buffet, corporate celebration, villa gathering, Arabic coffee, dates, lamb ouzi, majboos, halal, full service |
| **Customer questions** | How much does UAE National Day catering cost in Dubai? Can you create an Emirati menu? Do you cater corporate National Day events? Can you do a villa celebration? How far in advance should I book? Do you offer live grills? |
| **Search intent** | Commercial Investigation + Transactional (seasonal) |
| **Current title** | UAE National Day Dining Dubai \| Chef & Menu |
| **Recommended title** | UAE National Day Catering Dubai \| Emirati Menus & Live Grills \| myCHEF Dubai |
| **Title reason** | Adds "Emirati menus" and "live grills" modifiers to capture high-intent menu and format searches. |
| **Current meta** | UAE National Day catering in Dubai. Celebrate 2 December with bespoke Emirati menus, live grills and elegant buffets at home, villas, offices or venues across Dubai. |
| **Recommended meta** | UAE National Day catering in Dubai: celebrate 2 December with bespoke Emirati menus, live grills & elegant buffets at home, villas, offices or venues. Tailored quote in ~15 mins. |
| **Meta reason** | Adds speed, keeps date and format signals. |
| **Current H1** | UAE National Day Catering in Dubai |
| **Recommended H1** | **UAE National Day Catering Dubai: Emirati Menus & Live Grills** |
| **Recommended H2/H3 structure** | H2: UAE National Day Catering Options; H3: Emirati Menu; H3: Live Grill Station; H3: Elegant Buffet; H3: Corporate National Day Event; H2: 2 December Celebration Ideas; H2: What's Included; H2: National Day Catering Costs; H2: FAQs; H2: Book Your National Day Catering |
| **Content missing** | (a) Price anchor, (b) link to `/arabic-catering-dubai` and `/corporate`, (c) specific Emirati dishes, (d) corporate package note. |
| **Content to remove** | None major. |
| **Keyword placement** | "UAE National Day catering Dubai" in title, H1, first 100 words. Use "Emirati catering Dubai", "National Day buffet Dubai" in H2/H3. |
| **Internal links IN** | From `/catering-dubai` ("UAE National Day catering Dubai"), `/festive-catering-dubai` ("UAE National Day"), `/arabic-catering-dubai` ("Emirati menu"), `/corporate` ("corporate events"). |
| **Internal links OUT** | To `/arabic-catering-dubai` ("Arabic catering Dubai"), `/corporate` ("corporate catering Dubai"), `/bbq-catering-dubai` ("BBQ catering Dubai"), `/dubai-catering-prices-guide` ("National Day catering cost"), `/catering-packages-dubai` ("catering packages Dubai"). |
| **CTA recommendations** | Hero primary: **Get a National Day Quote**. Hero secondary: **Chat on WhatsApp**. WhatsApp: `Hi myCHEF Dubai, I'd like a UAE National Day catering quote in Dubai. Venue: [home/villa/office], Guests: [number], Date: [date]. (via mychef.ae/uae-national-day-catering-dubai)` |
| **CRO changes** | (1) Add TrustSignalStrip. (2) Add UAE-themed imagery. (3) Add "From AED X/pp" price anchor. (4) Add corporate enquiry shortcut. |
| **Priority** | **Medium** |

---

### Picnic Catering Dubai

| Field | Current / Recommended |
|-------|----------------------|
| **URL** | https://www.mychef.ae/picnic-catering-dubai |
| **Current apparent keyword target** | "picnic catering Dubai" |
| **Recommended primary keyword** | **Picnic Catering Dubai** |
| **Secondary & long-tail keywords** | picnic baskets Dubai, outdoor picnic catering Dubai, beach picnic Dubai, park picnic catering Dubai, desert picnic Dubai, luxury picnic Dubai, picnic boxes Dubai, grazing picnic Dubai, family picnic catering Dubai, picnic party Dubai |
| **Semantic terms** | outdoor baskets, grazing boxes, fresh sandwiches, salads, park, beach, desert, styled picnic, luxury setup, eco-friendly packaging, halal, full delivery/setup |
| **Customer questions** | How much does picnic catering cost in Dubai? Can you deliver to parks, beaches or desert? What is in a picnic basket? Do you provide blankets/setup? Can you do luxury styled picnics? How far in advance should I book? Is the food halal? |
| **Search intent** | Commercial Investigation + Transactional |
| **Current title** | Picnic Dining Dubai \| Outdoor Baskets |
| **Recommended title** | Picnic Catering Dubai \| Park, Beach & Desert Baskets \| myCHEF Dubai |
| **Title reason** | Adds location modifiers (park, beach, desert) to capture high-intent venue-specific searches. |
| **Current meta** | Picnic catering in Dubai: beautifully styled outdoor baskets, grazing boxes, fresh sandwiches and salads delivered to parks, beaches, deserts and villas. |
| **Recommended meta** | Picnic catering in Dubai: beautifully styled outdoor baskets, grazing boxes, fresh sandwiches & salads delivered to parks, beaches, deserts & villas. Tailored quote in ~15 mins. |
| **Meta reason** | Adds speed, tightens wording. |
| **Current H1** | Picnic Catering in Dubai |
| **Recommended H1** | **Picnic Catering Dubai: Park, Beach & Desert Baskets** |
| **Recommended H2/H3 structure** | H2: Picnic Catering Locations; H3: Park Picnic; H3: Beach Picnic; H3: Desert Picnic; H3: Villa Lawn Picnic; H2: What's in Our Picnic Baskets; H2: Styling & Setup; H2: Picnic Catering Costs; H2: FAQs; H2: Book Your Picnic Catering |
| **Content missing** | (a) Price anchor, (b) link to `/beach-catering-dubai` and `/desert-dining-dubai`, (c) basket content details, (d) delivery/logistics note, (e) eco-friendly packaging mention. |
| **Content to remove** | None major. |
| **Keyword placement** | "Picnic catering Dubai" in title, H1, first 100 words. Use "picnic baskets Dubai", "beach picnic Dubai", "desert picnic Dubai" in H2/H3. |
| **Internal links IN** | From `/catering-dubai` ("picnic catering Dubai"), `/beach-catering-dubai` ("beach picnic"), `/desert-dining-dubai` ("desert picnic"), `/villas-private-residences` ("villa picnic"). |
| **Internal links OUT** | To `/beach-catering-dubai` ("beach catering Dubai"), `/desert-dining-dubai` ("desert dining Dubai"), `/grazing-table-catering-dubai` ("grazing table Dubai"), `/dubai-catering-prices-guide` ("picnic catering cost"), `/catering-packages-dubai` ("catering packages Dubai"). |
| **CTA recommendations** | Hero primary: **Get a Picnic Quote**. Hero secondary: **Chat on WhatsApp**. WhatsApp: `Hi myCHEF Dubai, I'd like a picnic catering quote in Dubai. Location: [park/beach/desert/villa], Guests: [number], Date: [date]. (via mychef.ae/picnic-catering-dubai)` |
| **CRO changes** | (1) Add TrustSignalStrip. (2) Add styled picnic imagery. (3) Add "From AED X/pp" price anchor. (4) Add location selector. |
| **Priority** | **Medium** |

---

### Romantic Dinner Dubai

| Field | Current / Recommended |
|-------|----------------------|
| **URL** | https://www.mychef.ae/romantic-dinner-dubai |
| **Current apparent keyword target** | "romantic dinner Dubai" / "romantic private dinner Dubai" |
| **Recommended primary keyword** | **Romantic Dinner Dubai** |
| **Secondary & long-tail keywords** | romantic private dinner Dubai, romantic dinner at home Dubai, couple dinner Dubai, anniversary dinner Dubai, proposal dinner Dubai, candlelit dinner Dubai, intimate dinner Dubai, romantic chef Dubai, romantic dining experience Dubai, Valentine's dinner Dubai |
| **Semantic terms** | couple's dining, candlelit, intimate, private chef, bespoke menu, romance, proposal, anniversary, in-home dining, tasting menu, dessert for two, halal, discreet service |
| **Customer questions** | How much does a romantic dinner in Dubai cost? Can a private chef cook for two at home? Do you offer proposal dinner setups? Can you create a candlelit atmosphere? What cuisines do you offer? How far in advance should I book? Can you accommodate dietary restrictions? |
| **Search intent** | Commercial Investigation + Transactional |
| **Current title** | Romantic Private Dinner Dubai |
| **Recommended title** | Romantic Dinner Dubai \| Private Chef for Two \| myCHEF Dubai |
| **Title reason** | Keeps "romantic dinner Dubai" as primary keyword first, adds "private chef for two" to clarify format and capture couple-intent searches. |
| **Current meta** | Intimate romantic dinners in Dubai. Private chef, candlelit setting, bespoke menu for couples, anniversaries, and proposals. |
| **Recommended meta** | Romantic dinner in Dubai: private chef for two, candlelit setting & bespoke menu for couples, anniversaries & proposals. Tailored quote in ~15 mins. |
| **Meta reason** | Adds "private chef for two" and speed, keeps romantic descriptors. |
| **Current H1** | Romantic Dinner Dubai |
| **Recommended H1** | **Romantic Dinner Dubai: Private Chef for Two** |
| **Recommended H2/H3 structure** | H2: Romantic Dinner Experiences; H3: Anniversary Dinner; H3: Proposal Dinner; H3: Date Night at Home; H2: Bespoke Couple's Menu; H2: Candlelit Setup & Ambience; H2: What's Included; H2: Romantic Dinner Costs; H2: FAQs; H2: Book Your Romantic Dinner |
| **Content missing** | (a) Price anchor, (b) link to `/proposal-dinner-dubai` and `/anniversary-catering-dubai`, (c) date-night package link, (d) ambience/setup details. |
| **Content to remove** | None major. |
| **Keyword placement** | "Romantic dinner Dubai" in title, H1, first 100 words. Use "romantic private dinner Dubai", "romantic dinner at home Dubai" in body. |
| **Internal links IN** | From `/private-chef-dubai` ("romantic dinner"), `/anniversary-catering-dubai` ("romantic"), `/valentines-day-catering-dubai` ("Valentine's"), `/proposal-dinner-dubai` ("romantic dinner"), `/luxury-dining-experiences` ("romantic"). |
| **Internal links OUT** | To `/proposal-dinner-dubai` ("proposal dinner Dubai"), `/anniversary-catering-dubai` ("anniversary catering Dubai"), `/date-night-package-dubai` ("date night package Dubai"), `/private-chef-dubai` ("private chef Dubai"), `/dubai-catering-prices-guide` ("romantic dinner cost"), `/catering-packages-dubai` ("catering packages Dubai"). |
| **CTA recommendations** | Hero primary: **Plan My Romantic Dinner**. Hero secondary: **Chat on WhatsApp**. WhatsApp: `Hi myCHEF Dubai, I'd like a romantic dinner quote in Dubai. Occasion: [anniversary/proposal/date night], Guests: [number], Date: [date]. (via mychef.ae/romantic-dinner-dubai)` |
| **CRO changes** | (1) Add TrustSignalStrip. (2) Add romantic candlelit imagery. (3) Add "From AED X/pp" price anchor. (4) Add occasion selector. (5) Add proposal package teaser. |
| **Priority** | **Medium** |

## Format Pages Blueprints

> **Scope:** 18 format/service-style landing pages under `https://www.mychef.ae`.  
> **Goal:** lift organic CTR and conversion rate by aligning title/meta/H1 with high-intent Dubai keywords, adding price and occasion signals, tightening CTA copy, and strengthening internal linking.  
> **Method:** keyword recommendations are derived from live SERP evidence (MonChef, Chef at Home, Catering Dubai, Hafla, Tarteliere, Taste Studio, Cedar Tree, Dish, Buffestra, etc.) and myCHEF’s existing template structure.

---

### 1. BBQ Catering Dubai

- **URL:** `https://www.mychef.ae/bbq-catering-dubai`
- **Current apparent keyword target:** “BBQ catering Dubai”
- **Recommended primary keyword:** `bbq catering dubai`
- **Secondary / long-tail keywords:**  
  `live bbq station dubai`, `outdoor bbq catering dubai`, `bbq chef dubai`, `bbq party catering dubai`, `villa bbq catering dubai`, `yacht bbq dubai`, `beach bbq catering dubai`, `halal bbq catering dubai`, `bbq catering prices dubai`, `corporate bbq catering dubai`, `grilled seafood dubai`, `private bbq chef dubai`, `garden bbq dubai`, `arabic bbq catering dubai`
- **Semantic terms:** live barbecue station, charcoal grill, outdoor grill, shish kebab, lamb chops, aged steaks, gourmet burgers, skewers, garden party, villa party, beach setup, chef-manned grill, halal meats, full service crew, smoke-infused, Ramadan grill
- **Customer questions:**  
  1. Do you bring the grill and equipment to my villa?  
  2. Is the meat halal?  
  3. Can you cater a beach or yacht BBQ?  
  4. What is the minimum guest count?  
  5. Do you provide service staff and cleanup?  
  6. Can guests choose their own proteins?  
  7. How long does a live BBQ station run?  
  8. Do you offer vegetarian BBQ options?  
  9. What does BBQ catering cost per person in Dubai?  
  10. Can I combine BBQ with canapés or dessert?
- **Search intent:** Commercial / transactional — users want to book a BBQ caterer and compare live-station options.
- **Title**  
  - *Before:* `BBQ Catering Dubai | Partner Chef-Led Grills`  
  - *After:* `BBQ Catering Dubai | Live BBQ Stations & Outdoor Grills | myCHEF`  
  - *Reason:* MonChef ranks with “Live Barbecue Stations in Dubai and the UAE” [source](https://www.monchef.ae/bbq-catering/); Chef at Home uses “BBQ Chef Dubai Outdoor Catering” [source](https://chefathome-dubai.com/bbq-chef-dubai-outdoor-catering/); adding “Live BBQ Stations” captures station-intent queries while keeping the brand keyword.
- **Meta**  
  - *Before:* `Premium BBQ catering in Dubai with partner-chef-led grills, aged steaks, gourmet burgers, and grilled seafood. Villa, garden, beach, and yacht BBQ with full service.`  
  - *After:* `Book live BBQ catering in Dubai. Partner-chef-led grills, aged steaks, seafood & halal options for villas, gardens, beaches & yachts. Get a tailored quote in 15 minutes.`  
  - *Reason:* The SERP for “BBQ catering Dubai” is dominated by listicles (“30 Best Outdoor BBQ Catering Companies”) [source](https://cateringindubai.com/bbq/) and live-station pages; an active CTA and price-implying “quote” lift CTR.
- **H1**  
  - *Before:* `BBQ Catering in Dubai`  
  - *After:* `BBQ Catering & Live Barbecue Stations in Dubai`
- **Recommended H2/H3 structure:**  
  - H2: Live BBQ Catering Built Around Your Venue  
  - H2: What’s on the Grill (with H3 Beef & Lamb, H3 Seafood, H3 Poultry, H3 Vegetarian)  
  - H2: Where We Grill (Villa, Beach, Yacht, Garden, Desert)  
  - H2: How a myCHEF BBQ Station Works  
  - H2: BBQ Catering Prices & Packages  
  - H2: Dietary & Halal Options  
  - H2: FAQs
- **Content missing / content to remove:**  
  - *Missing:* explicit price anchor (e.g., “from AED 145 per person”), halal certification line, equipment/staff inclusion list, beach/yacht setup specifics, and an FAQ block.  
  - *Remove:* vague “partner-chef-led” repeated without explanation; replace with concrete “chef + grill + service crew” description.
- **Keyword placement guidance:** Primary in title, H1, first paragraph, one H2, and image alt text. Use “live BBQ station” in the first 100 words and in a subheading. Link to this page using anchor text “BBQ catering Dubai” from event pages.
- **Internal links IN and OUT:**  
  - *IN:* `/catering`, `/events`, `/villas`, `/yachts`, `/locations`, `/corporate-event-catering-dubai`, `/cuisines-dubai`  
  - *OUT:* `/catering-cost-calculator-dubai`, `/private-chef-prices-dubai`, `/inquiry`, `/yacht-catering-dubai`, `/villa-catering-dubai`, `/halal-catering-dubai`
- **CTA recommendations:**  
  - *Primary CTA text:* `Get a Tailored BBQ Quote`  
  - *Secondary CTA:* `WhatsApp a BBQ Menu`  
  - *WhatsApp prefilled message:* `Hi myCHEF Dubai, I’d like a tailored BBQ catering quote for my event. Guests: ___, Location: ___, Date: ___ (via mychef.ae/bbq-catering-dubai)`
- **CRO changes:** Add a trust strip (“Halal-first · Licensed kitchens · AED 5M liability cover”) under the hero. Show 3 package tiers (Essential, Premium, Platinum) with price qualifiers. Add a live-station image gallery. Use sticky mobile CTA with WhatsApp.
- **Priority:** Critical

---

### 2. Buffet Catering Dubai

- **URL:** `https://www.mychef.ae/buffet-catering-dubai`
- **Current apparent keyword target:** “buffet catering Dubai”
- **Recommended primary keyword:** `buffet catering dubai`
- **Secondary / long-tail keywords:**  
  `hot and cold buffet dubai`, `live buffet station dubai`, `corporate buffet catering dubai`, `wedding buffet catering dubai`, `international buffet catering dubai`, `buffet catering prices dubai`, `breakfast buffet catering dubai`, `lunch buffet catering dubai`, `dinner buffet dubai`, `large group catering dubai`, `buffet setup dubai`, `action station catering dubai`
- **Semantic terms:** hot & cold stations, live action counter, chafing dishes, carving station, salad bar, bread station, international menus, corporate lunch, wedding banquet, seated buffet, standing buffet, service staff, plateware
- **Customer questions:**  
  1. Can you do both hot and cold buffets?  
  2. Do you provide plates, cutlery, and serving staff?  
  3. What is the price per person for a buffet in Dubai?  
  4. Can you cater a buffet for 200+ guests?  
  5. Do you offer themed or cuisine-specific buffets?  
  6. Is setup and cleanup included?  
  7. Can guests with dietary restrictions be accommodated?  
  8. How far in advance do I need to book?  
  9. Can you add live cooking stations to the buffet?  
  10. Do you cater corporate lunch buffets?
- **Search intent:** Commercial — users comparing buffet caterers for large events and need pricing/scope clarity.
- **Title**  
  - *Before:* `Buffet Catering Dubai | Hot & Cold Stations`  
  - *After:* `Buffet Catering Dubai | Hot & Cold Stations + Live Counters | myCHEF`  
  - *Reason:* SERP evidence from Vanillaro and Buffestra emphasizes “hot & cold” plus “live cooking stations” [source](https://order.vanillaro.com/blog/catering-services/buffet-catering-dubai); “+ Live Counters” adds a differentiator.
- **Meta**  
  - *Before:* `Premium buffet catering in Dubai with hot and cold stations, live action counters, and international menus. Ideal for corporate events, weddings, and large gatherings.`  
  - *After:* `Premium buffet catering in Dubai with hot & cold stations, live action counters & international menus. Weddings, corporate events & large gatherings. Request a menu quote today.`  
  - *Reason:* Keep the existing keyword set but add a direct CTA and “menu quote” to nudge CTR.
- **H1**  
  - *Before:* `Buffet Catering in Dubai`  
  - *After:* `Buffet Catering in Dubai — Hot, Cold & Live-Action Stations`
- **Recommended H2/H3 structure:**  
  - H2: Buffet Catering for Any Event Size  
  - H2: Hot & Cold Station Options (H3 Carving, H3 Seafood, H3 Salads, H3 Vegetarian, H3 Dessert)  
  - H2: Live Action Counters You Can Add  
  - H2: Corporate, Wedding & Private Buffet Packages  
  - H2: Pricing Guide  
  - H2: Setup, Service & Cleanup  
  - H2: FAQs
- **Content missing / content to remove:**  
  - *Missing:* per-person price banding, sample menu PDF link, equipment inclusion list, minimum/maximum guest numbers, dietary accommodations.  
  - *Remove:* generic “international menus” claim unless supported by 3–4 named cuisines.
- **Keyword placement guidance:** “Buffet catering Dubai” in title/H1/first paragraph. Use “hot and cold buffet” and “live action counter” in H2s and body. Anchor internal links with “buffet catering Dubai” and “corporate buffet catering Dubai”.
- **Internal links IN and OUT:**  
  - *IN:* `/catering`, `/corporate-event-catering-dubai`, `/wedding-catering-dubai`, `/events`, `/catering-packages-dubai`, `/locations`  
  - *OUT:* `/live-cooking-stations-dubai`, `/catering-cost-calculator-dubai`, `/private-chef-prices-dubai`, `/inquiry`, `/cuisines-dubai`
- **CTA recommendations:**  
  - *Primary CTA text:* `Get a Buffet Quote`  
  - *Secondary CTA:* `Download Sample Buffet Menu`  
  - *WhatsApp prefilled message:* `Hi myCHEF Dubai, I’d like a buffet catering quote. Guests: ___, Event type: ___, Date: ___ (via mychef.ae/buffet-catering-dubai)`
- **CRO changes:** Add package cards (Essential / Premium / Signature) with price qualifiers. Include a “buffet calculator” prompt linking to the cost calculator. Add trust badges (halal, vetted chefs, cleanup included).
- **Priority:** Critical

---

### 3. Canapé Catering Dubai

- **URL:** `https://www.mychef.ae/canape-catering-dubai`
- **Current apparent keyword target:** “canapé catering Dubai”
- **Recommended primary keyword:** `canape catering dubai`
- **Secondary / long-tail keywords:**  
  `passed canapes dubai`, `canape reception dubai`, `luxury canapes dubai`, `canape catering prices dubai`, `finger food canapes dubai`, `wedding canapes dubai`, `corporate canapes dubai`, `cold canapes dubai`, `hot canapes dubai`, `canape catering for launches dubai`, `gourmet canapes dubai`, `vegan canapes dubai`, `halal canapes dubai`
- **Semantic terms:** passed bites, bite-sized, cocktail reception, brand launch, gallery opening, amuse-bouche, blinis, tartlets, skewers, vegetarian, vegan, grazing, elegant display
- **Customer questions:**  
  1. How many canapés per guest should I order?  
  2. Do you provide waiters to pass canapés?  
  3. Can you do hot and cold canapés?  
  4. What dietary options do you offer?  
  5. How much does canapé catering cost per person?  
  6. Can you style the display to match my event theme?  
  7. Do you cater canapés on yachts?  
  8. What is the minimum order?  
  9. Can canapés be paired with cocktails or mocktails?  
  10. How far ahead should I book?
- **Search intent:** Commercial — booking elegant bite-sized catering for receptions, launches, weddings.
- **Title**  
  - *Before:* `Canapé Catering Dubai | Passed Canapés`  
  - *After:* `Canapé Catering Dubai | Passed, Hot & Cold Canapés | myCHEF`  
  - *Reason:* Competitors MonChef and Cedar Tree use “Elegant Finger Food” and “Signature Canapé Creations” [source](https://www.monchef.ae/canape-catering/), [source](https://cedartreecatering.ae/canapes-for-all-occasions-by-cedar-tree-catering/); adding “Hot & Cold” widens SERP coverage.
- **Meta**  
  - *Before:* `Premium canapé catering in Dubai with passed canapés, styled displays, and cocktail pairings. Ideal for receptions, openings, launches, and elegant celebrations.`  
  - *After:* `Elegant canapé catering in Dubai. Passed, hot & cold bites for receptions, launches, weddings & corporate events. From AED __ per person — request a menu quote.`  
  - *Reason:* Dish calls canapés “the future of event catering” and highlights luxury canapés [source](https://dish.ae/blogs/luxury-canapes-catering/); price signal and CTA improve CTR.
- **H1**  
  - *Before:* `Canapé Catering in Dubai`  
  - *After:* `Canapé Catering in Dubai — Passed, Hot & Cold Bites`
- **Recommended H2/H3 structure:**  
  - H2: Canapés for Receptions, Launches & Celebrations  
  - H2: Our Canapé Styles (H3 Passed, H3 Stationed, H3 Hot, H3 Cold, H3 Dessert)  
  - H2: Dietary & Halal Canapé Options  
  - H2: How Many Canapés Per Guest?  
  - H2: Pricing  
  - H2: Setup & Service  
  - H2: FAQs
- **Content missing / content to remove:**  
  - *Missing:* canapé-per-guest guidance, price-per-piece or per-person, halal sourcing statement, service-staff ratio, pairing with bar services.  
  - *Remove:* repeated “styled displays” without visual proof; add an image gallery or menu list.
- **Keyword placement guidance:** Primary in title/H1/URL/first paragraph. Use “passed canapés” and “hot and cold canapés” in H2s. Anchor internal links as “canapé catering Dubai” and “passed canapés”.
- **Internal links IN and OUT:**  
  - *IN:* `/catering`, `/cocktail-party-catering-dubai`, `/events`, `/corporate-event-catering-dubai`, `/wedding-catering-dubai`, `/yachts`  
  - *OUT:* `/bar-services-dubai`, `/mocktail-bar-catering-dubai`, `/catering-cost-calculator-dubai`, `/inquiry`, `/cuisines-dubai`
- **CTA recommendations:**  
  - *Primary CTA text:* `Get a Canapé Menu Quote`  
  - *Secondary CTA:* `Build My Canapé Menu`  
  - *WhatsApp prefilled message:* `Hi myCHEF Dubai, I’d like a canapé catering quote. Event type: ___, Guests: ___, Date: ___ (via mychef.ae/canape-catering-dubai)`
- **CRO changes:** Add a “canapé calculator” (guest count × pieces). Show 3 tiered menus with price bands. Add pairing suggestions linking to cocktail/mocktail pages.
- **Priority:** Critical

---

### 4. Grazing Table Dubai

- **URL:** `https://www.mychef.ae/grazing-table-dubai`
- **Current apparent keyword target:** “grazing table Dubai”
- **Recommended primary keyword:** `grazing table dubai`
- **Secondary / long-tail keywords:**  
  `grazing platter dubai`, `grazing table catering dubai`, `cheese grazing table dubai`, `charcuterie dubai`, `grazing table prices dubai`, `luxury grazing table dubai`, `grazing table for events dubai`, `wedding grazing table dubai`, `corporate grazing platter dubai`, `artisan grazing dubai`, `grazing table delivery dubai`, `vegan grazing table dubai`
- **Semantic terms:** charcuterie, artisan cheese, cured meats, crackers, fresh fruit, nuts, honeycomb, styled spread, centerpiece, sharing platter, bridal shower, baby shower, villa party
- **Customer questions:**  
  1. How much does a grazing table cost in Dubai?  
  2. What size table do I need for my guest count?  
  3. Do you provide the table and props?  
  4. Can you make a halal or vegetarian grazing table?  
  5. How long can a grazing table stay out?  
  6. Do you deliver and set up?  
  7. Can I add desserts or sweets?  
  8. What is the minimum guest count?  
  9. Are the cheeses imported or local?  
  10. Can I customize the theme/colours?
- **Search intent:** Commercial — strong purchase intent; users compare price, size, and styling.
- **Title**  
  - *Before:* `Grazing Table Dubai | Artisan Grazing Spreads`  
  - *After:* `Grazing Table Dubai | Artisan Cheese & Charcuterie Spreads | myCHEF`  
  - *Reason:* Atelier by Tarteliere uses “Bespoke Grazing Tables & Buffets” and shows “Starting from 8,000+ AED” [source](https://boutique.tarteliere.com/bespoke-grazing-tables-buffets/); Hafla ranks with “Grazing Tables And Platters in Dubai” and price visibility [source](https://book.hafla.com/collections/grazing-table). Adding “Cheese & Charcuterie” captures the actual product search.
- **Meta**  
  - *Before:* `Artisan grazing tables in Dubai for bridal showers, baby showers, villa parties, and corporate events. Styled charcuterie spreads, full set-up and dietary options.`  
  - *After:* `Artisan grazing tables in Dubai. Cheese & charcuterie spreads styled for showers, villas, weddings & corporate events. From AED __ for __ guests. Get a quote.`  
  - *Reason:* Grazing queries are price-sensitive; Cosmopolitan Middle East lists platter prices starting from Dhs149–Dhs305 [source](https://www.cosmopolitanme.com/food/instagrammable-grazing-platters-dubai). A price qualifier lifts CTR.
- **H1**  
  - *Before:* `Grazing Tables in Dubai`  
  - *After:* `Grazing Tables & Charcuterie Spreads in Dubai`
- **Recommended H2/H3 structure:**  
  - H2: What Is a myCHEF Grazing Table?  
  - H2: What’s on the Spread (H3 Cheeses, H3 Cured Meats, H3 Accompaniments, H3 Breads & Crackers, H3 Seasonal Fruit)  
  - H2: Grazing Table Sizes & Guest Counts  
  - H2: Events We Style Grazing Tables For  
  - H2: Halal, Vegetarian & Vegan Grazing Options  
  - H2: Pricing & Setup  
  - H2: FAQs
- **Content missing / content to remove:**  
  - *Missing:* price table by guest count, table/prop rental details, halal meat sourcing, size guide, dietary variants, photo gallery.  
  - *Remove:* vague “artisan” claims without ingredient examples.
- **Keyword placement guidance:** “Grazing table Dubai” in title/H1/first paragraph/alt text. “Charcuterie Dubai” and “grazing platter Dubai” in H2s and body. Internal link anchor: “grazing table Dubai”.
- **Internal links IN and OUT:**  
  - *IN:* `/catering`, `/events`, `/baby-shower-catering-dubai`, `/bridal-shower-catering-dubai`, `/villa-catering-dubai`, `/party-catering-dubai`  
  - *OUT:* `/canape-catering-dubai`, `/dessert-table-catering-dubai`, `/catering-cost-calculator-dubai`, `/inquiry`, `/cuisines-dubai`
- **CTA recommendations:**  
  - *Primary CTA text:* `Get a Grazing Table Quote`  
  - *Secondary CTA:* `See Grazing Table Sizes`  
  - *WhatsApp prefilled message:* `Hi myCHEF Dubai, I’d like a grazing table quote. Guests: ___, Event: ___, Date: ___ (via mychef.ae/grazing-table-dubai)`
- **CRO changes:** Add a visual size selector. Show before/after setup photos. Add price banding. Use sticky WhatsApp CTA. Link to dessert table upsell.
- **Priority:** Critical

---

### 5. Live Cooking Stations Dubai

- **URL:** `https://www.mychef.ae/live-cooking-stations-dubai`
- **Current apparent keyword target:** “live cooking stations Dubai”
- **Recommended primary keyword:** `live cooking stations dubai`
- **Secondary / long-tail keywords:**  
  `live food station dubai`, `interactive cooking station dubai`, `live pasta station dubai`, `live sushi station dubai`, `live grill station dubai`, `live station catering dubai`, `live cooking station for events dubai`, `wedding live food station dubai`, `corporate live station dubai`, `live shawarma station dubai`, `live dessert station dubai`, `live carving station dubai`
- **Semantic terms:** interactive dining, made-to-order, chef counter, theatrical cooking, fresh pasta, sushi roll, carving, grill, wok station, dessert flambé, guest engagement, action station
- **Customer questions:**  
  1. What types of live cooking stations do you offer?  
  2. How many chefs/staff come per station?  
  3. Can I mix multiple live stations at one event?  
  4. What is the price per station?  
  5. Do you provide equipment and ingredients?  
  6. Are live stations suitable for outdoor events?  
  7. Can menus be customized?  
  8. How much space does a live station need?  
  9. Do you cater corporate events with live stations?  
  10. How far in advance should I book?
- **Search intent:** Commercial — users want interactive catering formats for weddings/corporate events.
- **Title**  
  - *Before:* `Live Cooking Stations Dubai | Interactive`  
  - *After:* `Live Cooking Stations Dubai | Interactive Food Stations | myCHEF`  
  - *Reason:* Cedar Tree and Baguette use “Live Station Catering Dubai” and “Live Food Stations” [source](https://cedartreecatering.ae/live-station-catering/), [source](https://baguette.ae/live-food-stations-for-outdoor-events-in-dubai/); Hafla lists 60+ interactive live food stations [source](https://book.hafla.com/collections/live-stations).
- **Meta**  
  - *Before:* `Premium live cooking stations in Dubai with partner-chef-led carving, pasta, grill, and dessert counters. Interactive, made-to-order catering for weddings and corporate events.`  
  - *After:* `Book interactive live cooking stations in Dubai. Pasta, grill, sushi, carving & dessert counters for weddings & corporate events. Get a tailored station package quote.`  
  - *Reason:* Add “interactive” and a direct quote CTA; station-specific keywords (pasta, sushi, carving) increase relevance.
- **H1**  
  - *Before:* `Live Cooking Stations in Dubai`  
  - *After:* `Live Cooking Stations in Dubai — Interactive Food Counters`
- **Recommended H2/H3 structure:**  
  - H2: Interactive Stations Guests Will Remember  
  - H2: Station Menu Ideas (H3 Pasta & Risotto, H3 Grill & Carving, H3 Sushi & Seafood, H3 Wok & Asian, H3 Dessert & Crepe)  
  - H2: Events Perfect for Live Stations  
  - H2: Space, Power & Setup Requirements  
  - H2: Live Station Pricing  
  - H2: FAQs
- **Content missing / content to remove:**  
  - *Missing:* list of specific station types, space/power requirements, station-to-guest ratio, per-station pricing.  
  - *Remove:* generic “interactive” without concrete examples.
- **Keyword placement guidance:** Primary in title/H1/first paragraph. Use each station type as H3 and in body. Anchor internal links as “live cooking stations Dubai”.
- **Internal links IN and OUT:**  
  - *IN:* `/catering`, `/events`, `/wedding-catering-dubai`, `/corporate-event-catering-dubai`, `/catering-packages-dubai`, `/private-dining-dubai`  
  - *OUT:* `/bbq-catering-dubai`, `/shawarma-station-dubai`, `/sushi-catering-dubai`, `/catering-cost-calculator-dubai`, `/inquiry`
- **CTA recommendations:**  
  - *Primary CTA text:* `Build My Live Station Package`  
  - *Secondary CTA:* `Get Station Prices`  
  - *WhatsApp prefilled message:* `Hi myCHEF Dubai, I’m interested in live cooking stations for my event. Guests: ___, Stations: ___, Date: ___ (via mychef.ae/live-cooking-stations-dubai)`
- **CRO changes:** Add a station selector/builder visual. Show video/GIF of station action. Include trust badges. Add “Most popular for weddings/corporate” labels.
- **Priority:** Critical

---

### 6. Finger Food Catering Dubai

- **URL:** `https://www.mychef.ae/finger-food-catering-dubai`
- **Current apparent keyword target:** “finger food catering Dubai”
- **Recommended primary keyword:** `finger food catering dubai`
- **Secondary / long-tail keywords:**  
  `bite size catering dubai`, `party finger food dubai`, `office finger food dubai`, `corporate finger food dubai`, `finger food platter dubai`, `finger food prices dubai`, `healthy finger food dubai`, `hot finger food dubai`, `cold finger food dubai`, `kids finger food dubai`, `birthday finger food dubai`, `sharing platters dubai`
- **Semantic terms:** bite-size, mini sliders, spring rolls, skewers, sharing platters, office party, casual celebration, mess-free, party snacks, savoury bites, mini desserts
- **Customer questions:**  
  1. What finger food options do you offer?  
  2. Do you cater small office gatherings?  
  3. Can you provide both hot and cold finger food?  
  4. How much finger food per person?  
  5. Is delivery or drop-off available?  
  6. Do you have healthy or low-calorie options?  
  7. Can finger food be made halal?  
  8. What is the minimum order?  
  9. Can I mix finger food with a buffet?  
  10. How is finger food priced?
- **Search intent:** Commercial / local — smaller events, office parties, casual celebrations.
- **Title**  
  - *Before:* `Finger Food Catering Dubai | Bite-Size Menus`  
  - *After:* `Finger Food Catering Dubai | Office & Party Bite-Size Menus | myCHEF`  
  - *Reason:* Catering Dubai’s listicle “30 Best Finger Food Catering Companies” and BM Events’ “International Finger Food Catering Service” both target office/party contexts [source](https://cateringindubai.com/finger-food/), [source](https://bmeventss.com/international-finger-food).
- **Meta**  
  - *Before:* `Premium finger food catering in Dubai for offices, corporate events, and casual celebrations. Bite-size menus, sharing platters, hot and cold options, easy service.`  
  - *After:* `Premium finger food catering in Dubai for offices, parties & corporate events. Bite-size menus, sharing platters, hot & cold options. From AED __ per person — get a quote.`  
  - *Reason:* Add a price signal and CTA; Healthy Farm Eatery notes “healthy is the new luxury” for finger food [source](https://hfe.ae/finger-food-catering-in-dubai-why-healthy-is-the-new-luxury/).
- **H1**  
  - *Before:* `Finger Food Catering in Dubai`  
  - *After:* `Finger Food Catering in Dubai — Office, Party & Event Bites`
- **Recommended H2/H3 structure:**  
  - H2: Bite-Size Catering for Every Occasion  
  - H2: Hot & Cold Finger Food Menus (H3 Sliders & Skewers, H3 Spring Rolls & Samosas, H3 Mini Desserts, H3 Healthy Bites)  
  - H2: Office & Corporate Finger Food Packages  
  - H2: Party & Celebration Sharing Platters  
  - H2: Pricing & Minimums  
  - H2: FAQs
- **Content missing / content to remove:**  
  - *Missing:* per-person portions, halal statement, dietary tags, office package tiers, drop-off option.  
  - *Remove:* broad “casual celebrations” without examples.
- **Keyword placement guidance:** Primary in title/H1/first paragraph. Use “bite size catering Dubai” and “office finger food Dubai” in H2s. Internal link anchor “finger food catering Dubai”.
- **Internal links IN and OUT:**  
  - *IN:* `/catering`, `/office-catering-dubai`, `/party-catering-dubai`, `/corporate-event-catering-dubai`, `/canape-catering-dubai`  
  - *OUT:* `/drop-off-catering-dubai`, `/catering-cost-calculator-dubai`, `/inquiry`, `/healthy-catering-dubai`
- **CTA recommendations:**  
  - *Primary CTA text:* `Get a Finger Food Quote`  
  - *Secondary CTA:* `See Office Packages`  
  - *WhatsApp prefilled message:* `Hi myCHEF Dubai, I’d like a finger food catering quote. Occasion: ___, Guests: ___, Date: ___ (via mychef.ae/finger-food-catering-dubai)`
- **CRO changes:** Add “per person” package cards. Use event-type filters (Office / Party / Corporate). Add “drop-off or served” toggle.
- **Priority:** High

---

### 7. Dessert Table Catering Dubai

- **URL:** `https://www.mychef.ae/dessert-table-catering-dubai`
- **Current apparent keyword target:** “dessert table Dubai”
- **Recommended primary keyword:** `dessert table dubai`
- **Secondary / long-tail keywords:**  
  `dessert table catering dubai`, `dessert catering dubai`, `wedding dessert table dubai`, `birthday dessert table dubai`, `patisserie dubai events`, `custom cake dubai`, `french patisserie dubai`, `baby shower dessert table dubai`, `dessert table prices dubai`, `chocolate fountain dubai`, `macaron tower dubai`, `vegan dessert table dubai`
- **Semantic terms:** bespoke dessert display, patisserie, custom cake, French tarts, macarons, cupcakes, chocolate fountain, styled sweets, dessert buffet, celebration centerpiece
- **Customer questions:**  
  1. What desserts can you include in a dessert table?  
  2. Can you match the table to my event theme/colours?  
  3. Do you provide the stand and props?  
  4. How much does a dessert table cost?  
  5. Can you make egg-free or vegan desserts?  
  6. How many desserts per guest?  
  7. Do you deliver and set up?  
  8. Can I add a custom cake?  
  9. What is the lead time?  
  10. Do you offer tasting sessions?
- **Search intent:** Commercial — event planners and hosts looking for styled dessert displays.
- **Title**  
  - *Before:* `Dessert Table Dubai | Patisserie`  
  - *After:* `Dessert Table Dubai | Wedding, Birthday & Event Patisserie | myCHEF`  
  - *Reason:* Canape.ae and Brulee target “Dessert Catering” and “Best Desserts & Pastry Stations” [source](https://canape.ae/pages/dessert-catering), [source](https://brulee.ae/desserts); adding occasions and “Patisserie” captures high-intent modifiers.
- **Meta**  
  - *Before:* `Bespoke dessert tables in Dubai for weddings, birthdays, and baby showers. Custom cakes, French patisserie, styled sweet displays with full set-up and dietary options.`  
  - *After:* `Bespoke dessert tables in Dubai for weddings, birthdays & baby showers. Custom cakes, French patisserie & styled displays. From AED __ — request a dessert menu quote.`  
  - *Reason:* Add price signal and direct CTA.
- **H1**  
  - *Before:* `Dessert Tables in Dubai`  
  - *After:* `Dessert Table Catering in Dubai — Weddings, Birthdays & Events`
- **Recommended H2/H3 structure:**  
  - H2: Styled Dessert Tables for Every Celebration  
  - H2: What’s on the Dessert Table (H3 French Patisserie, H3 Custom Cakes, H3 Macarons & Petits Fours, H3 Chocolate & Confectionery)  
  - H2: Custom Themes & Branding  
  - H2: Dietary Dessert Options  
  - H2: Pricing & Setup  
  - H2: FAQs
- **Content missing / content to remove:**  
  - *Missing:* price guide, dessert-per-guest recommendation, theme customization examples, vegan/allergy options, stand/prop details, tasting session info.  
  - *Remove:* generic “styled sweet displays” without ingredient/menu specifics.
- **Keyword placement guidance:** “Dessert table Dubai” in title/H1/first paragraph. Use “dessert table catering Dubai” and “wedding dessert table Dubai” in H2s. Alt text on dessert images.
- **Internal links IN and OUT:**  
  - *IN:* `/catering`, `/wedding-catering-dubai`, `/birthday-catering-dubai`, `/baby-shower-catering-dubai`, `/events`, `/luxury-dining-experiences`  
  - *OUT:* `/grazing-table-dubai`, `/dessert-cart-dubai`, `/catering-cost-calculator-dubai`, `/inquiry`, `/cuisines-dubai`
- **CTA recommendations:**  
  - *Primary CTA text:* `Get a Dessert Table Quote`  
  - *Secondary CTA:* `Request a Tasting`  
  - *WhatsApp prefilled message:* `Hi myCHEF Dubai, I’d like a dessert table quote. Occasion: ___, Guests: ___, Theme: ___ (via mychef.ae/dessert-table-catering-dubai)`
- **CRO changes:** Add gallery with theme filters. Show package tiers. Add “Add a custom cake” upsell. Trust strip with halal/dietary badges.
- **Priority:** High

---

### 8. Cocktail Party Catering Dubai

- **URL:** `https://www.mychef.ae/cocktail-party-catering-dubai`
- **Current apparent keyword target:** “cocktail party catering Dubai”
- **Recommended primary keyword:** `cocktail party catering dubai`
- **Secondary / long-tail keywords:**  
  `cocktail catering dubai`, `cocktail reception catering dubai`, `passed canapes and cocktails dubai`, `corporate cocktail party dubai`, `yacht cocktail party dubai`, `rooftop cocktail catering dubai`, `luxury cocktail catering dubai`, `cocktail party catering prices dubai`, `mixologist hire dubai`, `mobile cocktail bar dubai`, `signature cocktail dubai`, `birthday cocktail party dubai`
- **Semantic terms:** mixologist, signature cocktails, premium spirits, passed bites, canapés, reception, rooftop, yacht, villa, networking event, brand launch, full bar setup
- **Customer questions:**  
  1. Do you provide the alcohol, or can I supply my own?  
  2. How many bartenders do I need?  
  3. Can you create a signature cocktail?  
  4. What bar equipment and glassware is included?  
  5. Can you cater cocktail parties on yachts?  
  6. Do you offer non-alcoholic options?  
  7. What food pairs with cocktails?  
  8. How is pricing structured — per person or per hour?  
  9. What licenses do your bartenders hold?  
  10. How much setup time is needed?
- **Search intent:** Commercial — high-end event hosts seeking full-service cocktail receptions.
- **Title**  
  - *Before:* `Cocktail Party Catering Dubai | Canapés`  
  - *After:* `Cocktail Party Catering Dubai | Mixologists, Canapés & Bar | myCHEF`  
  - *Reason:* MonChef pairs canapés with cocktails and bartenders [source](https://www.monchef.ae/canape-catering/); JP Private Chef calls itself a “Full Service High End Cocktail Catering Company” [source](https://www.personalchefdubai.com/cocktail-party-catering-dubai).
- **Meta**  
  - *Before:* `Cocktail party catering in Dubai with professional mixologists, signature cocktails, and passed canapés for rooftop, yacht, villa, and corporate receptions. Full bar service.`  
  - *After:* `Cocktail party catering in Dubai with mixologists, signature cocktails, passed canapés & full bar service. Rooftop, yacht, villa & corporate receptions. Get a quote.`  
  - *Reason:* Retain keyword strength, shorten slightly, add direct CTA.
- **H1**  
  - *Before:* `Cocktail Party Catering in Dubai`  
  - *After:* `Cocktail Party Catering in Dubai — Mixologists, Canapés & Bar Service`
- **Recommended H2/H3 structure:**  
  - H2: Full-Service Cocktail Receptions  
  - H2: What’s Included (H3 Mixologists & Bartenders, H3 Premium Bar Setup, H3 Glassware & Garnishes, H3 Passed Canapés)  
  - H2: Cocktail Party Formats (Rooftop, Yacht, Villa, Corporate)  
  - H2: Signature Cocktails & Mocktails  
  - H2: Pricing Models  
  - H2: FAQs
- **Content missing / content to remove:**  
  - *Missing:* BYOB vs full-bar explanation, bartender-to-guest ratio, pricing models, alcohol licensing note, food pairing suggestions.  
  - *Remove:* repeated “full bar service” without specifics.
- **Keyword placement guidance:** Primary in title/H1/first paragraph. “Cocktail catering Dubai” and “mixologist hire Dubai” in H2s. Internal anchor “cocktail party catering Dubai”.
- **Internal links IN and OUT:**  
  - *IN:* `/catering`, `/events`, `/yachts`, `/corporate-event-catering-dubai`, `/canape-catering-dubai`, `/bar-services-dubai`  
  - *OUT:* `/bar-services-dubai`, `/mocktail-bar-catering-dubai`, `/canape-catering-dubai`, `/catering-cost-calculator-dubai`, `/inquiry`
- **CTA recommendations:**  
  - *Primary CTA text:* `Plan My Cocktail Reception`  
  - *Secondary CTA:* `Get Bar & Canapé Prices`  
  - *WhatsApp prefilled message:* `Hi myCHEF Dubai, I’d like a cocktail party catering quote. Venue type: ___, Guests: ___, Date: ___ (via mychef.ae/cocktail-party-catering-dubai)`
- **CRO changes:** Add BYOB toggle in inquiry form. Show “signature cocktail” examples. Add bar package tiers. Trust signals around licensed bartenders.
- **Priority:** High

---

### 9. Mocktail Bar Catering Dubai

- **URL:** `https://www.mychef.ae/mocktail-bar-catering-dubai`
- **Current apparent keyword target:** “mocktail bar Dubai”
- **Recommended primary keyword:** `mocktail bar catering dubai`
- **Secondary / long-tail keywords:**  
  `mocktail bar dubai`, `alcohol free bar dubai`, `non alcoholic bar catering dubai`, `ramadan mocktail bar dubai`, `corporate mocktail bar dubai`, `wedding mocktail bar dubai`, `family event mocktail dubai`, `mocktail catering prices dubai`, `virgin cocktail bar dubai`, `dry bar dubai`, `specialty mocktails dubai`, `mocktail bartender dubai`
- **Semantic terms:** alcohol-free, crafted mocktails, virgin cocktails, fresh juices, herbs, syrups, Ramadan, family events, wellness, designated drivers, halal-friendly, stylish bar
- **Customer questions:**  
  1. What mocktails do you serve?  
  2. Is everything completely alcohol-free?  
  3. Can you do a mocktail bar for Ramadan?  
  4. Do you provide the bar setup and glassware?  
  5. Can mocktails be customized?  
  6. How much does mocktail bar catering cost?  
  7. Do you cater corporate wellness events?  
  8. Can kids have mocktails?  
  9. Do you offer Arabic coffee or karak chai too?  
  10. How far in advance do I book?
- **Search intent:** Commercial — family/corporate/Ramadan events needing alcohol-free beverage service.
- **Title**  
  - *Before:* `Mocktail Bar Dubai | Alcohol-Free Craft Bar`  
  - *After:* `Mocktail Bar Catering Dubai | Alcohol-Free Craft Bar | myCHEF`  
  - *Reason:* The Catering Company frames “mocktail catering service” as event-focused [source](https://www.ordercatering.com/glossary/mocktail-catering-service-elevate-your-event-experience/); 180drinks organizes by event [source](https://180drinks.ca/mocktail-catering/).
- **Meta**  
  - *Before:* `Mocktail bar catering in Dubai with crafted alcohol-free drinks for family, corporate, and Ramadan events. Skilled bartenders, fresh menus, styled bar and full service.`  
  - *After:* `Alcohol-free mocktail bar catering in Dubai. Craft mocktails, fresh ingredients & skilled bartenders for family, corporate & Ramadan events. Get a quote.`  
  - *Reason:* Lead with “alcohol-free” and include a CTA.
- **H1**  
  - *Before:* `Mocktail Bar Catering in Dubai`  
  - *After:* `Mocktail Bar Catering in Dubai — Alcohol-Free Craft Drinks`
- **Recommended H2/H3 structure:**  
  - H2: Alcohol-Free Bars for Every Event  
  - H2: Mocktail Menu Highlights  
  - H2: Bar Setup & Service  
  - H2: Perfect For (H3 Ramadan & Iftar, H3 Family Celebrations, H3 Corporate Wellness)  
  - H2: Pricing  
  - H2: FAQs
- **Content missing / content to remove:**  
  - *Missing:* sample mocktail names, Ramadan-specific packages, pricing model, glassware/bar inclusion, pairing with canapés.  
  - *Remove:* generic “fresh menus” without examples.
- **Keyword placement guidance:** “Mocktail bar catering Dubai” in title/H1/first paragraph. “Alcohol-free bar Dubai” and “Ramadan mocktail bar Dubai” in H2s. Internal anchor “mocktail bar Dubai”.
- **Internal links IN and OUT:**  
  - *IN:* `/catering`, `/festive-catering-dubai`, `/ramadan-catering-dubai`, `/corporate-event-catering-dubai`, `/family-feast-package-dubai`  
  - *OUT:* `/bar-services-dubai`, `/cocktail-party-catering-dubai`, `/canape-catering-dubai`, `/catering-cost-calculator-dubai`, `/inquiry`
- **CTA recommendations:**  
  - *Primary CTA text:* `Get a Mocktail Bar Quote`  
  - *Secondary CTA:* `See Alcohol-Free Menu`  
  - *WhatsApp prefilled message:* `Hi myCHEF Dubai, I’d like an alcohol-free mocktail bar quote. Event: ___, Guests: ___, Date: ___ (via mychef.ae/mocktail-bar-catering-dubai)`
- **CRO changes:** Add event-type toggles. Show mocktail menu images. Highlight Ramadan suitability. Add trust badges (100% alcohol-free, halal-friendly).
- **Priority:** High

---

### 10. Brunch Catering Dubai

- **URL:** `https://www.mychef.ae/brunch-catering-dubai`
- **Current apparent keyword target:** “brunch catering Dubai” / “private breakfast chef Dubai”
- **Recommended primary keyword:** `brunch catering dubai`
- **Secondary / long-tail keywords:**  
  `private breakfast chef dubai`, `breakfast chef dubai`, `weekend brunch catering dubai`, `villa brunch dubai`, `corporate breakfast catering dubai`, `brunch party dubai`, `breakfast catering dubai`, `home brunch service dubai`, `brunch buffet dubai`, `brunch catering prices dubai`, `healthy brunch dubai`, `family brunch dubai`
- **Semantic terms:** fresh pastries, eggs benedict, artisanal coffee, avo toast, pancakes, mimosas (non-alc), weekend villa brunch, corporate morning, breakfast chef, served brunch
- **Customer questions:**  
  1. Can you provide a private chef for brunch at my villa?  
  2. What brunch dishes do you offer?  
  3. Do you serve coffee and fresh juices?  
  4. How much does brunch catering cost per person?  
  5. Can you cater corporate breakfast meetings?  
  6. Is setup and service included?  
  7. Can menus be healthy or vegan?  
  8. What is the minimum guest count?  
  9. Can you do a Friday villa brunch?  
  10. How far in advance do I book?
- **Search intent:** Commercial — villa hosts and corporate planners seeking brunch/private breakfast chef.
- **Title**  
  - *Before:* `Brunch Catering Dubai | Breakfast Chef`  
  - *After:* `Brunch Catering Dubai | Private Breakfast Chef & Villa Brunch | myCHEF`  
  - *Reason:* Time Out Dubai notes home brunch service demand [source](https://www.timeoutdubai.com/food-drink/food-news/451960-maiz-tacos-dubai-launches-home-brunch-service-and-catering); current H1 already includes “Private Breakfast Chef”.
- **Meta**  
  - *Before:* `Brunch catering and private breakfast chef service in Dubai. Weekend villa brunches, corporate mornings, fresh pastries, eggs, and artisanal coffee.`  
  - *After:* `Brunch catering & private breakfast chef service in Dubai. Weekend villa brunches, corporate mornings, fresh pastries & artisanal coffee. From AED __ — get a quote.`  
  - *Reason:* Add price signal and CTA.
- **H1**  
  - *Before:* `Brunch Catering & Private Breakfast Chef in Dubai`  
  - *After:* `Brunch Catering & Private Breakfast Chef in Dubai`
- **Recommended H2/H3 structure:**  
  - H2: Weekend Villa Brunches & Corporate Mornings  
  - H2: Brunch Menu Ideas (H3 Eggs & Breakfast Mains, H3 Pastries & Breads, H3 Coffee & Juices, H3 Healthy Bowls)  
  - H2: Private Breakfast Chef Option  
  - H2: Brunch Packages & Pricing  
  - H2: Setup & Service  
  - H2: FAQs
- **Content missing / content to remove:**  
  - *Missing:* price-per-person, sample menu, coffee/juice service details, chef-only vs full-service options, villa vs office setup.  
  - *Remove:* none significant.
- **Keyword placement guidance:** “Brunch catering Dubai” in title/H1/first paragraph. “Private breakfast chef Dubai” and “villa brunch Dubai” in H2s. Alt text on brunch images.
- **Internal links IN and OUT:**  
  - *IN:* `/catering`, `/villa-catering-dubai`, `/breakfast-catering-dubai`, `/corporate-event-catering-dubai`, `/private-chef-dubai`  
  - *OUT:* `/breakfast-catering-dubai`, `/private-chef-prices-dubai`, `/catering-cost-calculator-dubai`, `/inquiry`, `/cuisines-dubai`
- **CTA recommendations:**  
  - *Primary CTA text:* `Get a Brunch Quote`  
  - *Secondary CTA:* `Book a Private Breakfast Chef`  
  - *WhatsApp prefilled message:* `Hi myCHEF Dubai, I’d like a brunch catering / private breakfast chef quote. Guests: ___, Location: ___, Date: ___ (via mychef.ae/brunch-catering-dubai)`
- **CRO changes:** Add “Villa Brunch” and “Corporate Breakfast” package cards. Show coffee/juice add-ons. Add trust strip. Sticky WhatsApp CTA.
- **Priority:** High

---

### 11. Drop-Off Catering Dubai

- **URL:** `https://www.mychef.ae/drop-off-catering-dubai`
- **Current apparent keyword target:** “drop-off catering Dubai” / “drop-off meals Dubai”
- **Recommended primary keyword:** `drop off catering dubai`
- **Secondary / long-tail keywords:**  
  `drop off meals dubai`, `drop off lunch dubai`, `office lunch delivery dubai`, `individually packed meals dubai`, `boxed lunch catering dubai`, `drop off buffet dubai`, `corporate meal delivery dubai`, `drop off catering prices dubai`, `daily office lunch dubai`, `meal prep delivery dubai`, `labeled platters dubai`, `staff meal delivery dubai`
- **Semantic terms:** individually packed, labelled platters, buffet boxes, no on-site staff, office delivery, corporate lunch, daily programs, sealed containers, dietary labels, contactless delivery
- **Customer questions:**  
  1. Do you deliver hot or cold drop-off meals?  
  2. Can meals be individually packed and labelled?  
  3. What is the minimum order for drop-off catering?  
  4. Do you cater daily office lunches?  
  5. How is food kept fresh during delivery?  
  6. Can you handle allergies and dietary restrictions?  
  7. What cuisines are available for drop-off?  
  8. Is delivery free?  
  9. How far in advance do I order?  
  10. Can I set up a recurring corporate meal plan?
- **Search intent:** Commercial — office managers and corporates seeking simple, repeatable meal delivery.
- **Title**  
  - *Before:* `Drop-Off Meals Dubai | Office & Events`  
  - *After:* `Drop-Off Catering Dubai | Office Lunch & Event Meals Delivered | myCHEF`  
  - *Reason:* Captain Zaiqey emphasizes “packed lunch / individual box delivery” and daily office lunch programs [source](https://captainzaiqey.com/daily-office-lunch-programs-dubai/); current title uses “Drop-Off Meals” which is less searched than “drop-off catering Dubai”.
- **Meta**  
  - *Before:* `Drop-off catering in Dubai: individually packed meals, labelled platters and buffet boxes delivered to your office, villa or venue. No on-site staff needed. Request a quote today.`  
  - *After:* `Drop-off catering in Dubai. Individually packed meals, labelled platters & buffet boxes delivered to offices, villas & venues. No staff needed. Get a quote today.`  
  - *Reason:* Tighten; keep keyword and CTA.
- **H1**  
  - *Before:* `Drop-Off Catering in Dubai`  
  - *After:* `Drop-Off Catering in Dubai — Delivered Meals for Offices & Events`
- **Recommended H2/H3 structure:**  
  - H2: Drop-Off Catering Without the Fuss  
  - H2: What’s in a Drop-Off Order (H3 Individual Boxes, H3 Labelled Platters, H3 Buffet Boxes, H3 Dietary Labels)  
  - H2: Office Lunch Programs  
  - H2: Event & Villa Drop-Off  
  - H2: Pricing & Minimums  
  - H2: FAQs
- **Content missing / content to remove:**  
  - *Missing:* daily/weekly corporate program details, delivery zones, packaging sustainability, allergy protocols, online ordering workflow.  
  - *Remove:* none significant.
- **Keyword placement guidance:** “Drop off catering Dubai” in title/H1/first paragraph. “Office lunch delivery Dubai” and “boxed lunch catering Dubai” in H2s. Internal anchor “drop-off catering Dubai”.
- **Internal links IN and OUT:**  
  - *IN:* `/catering`, `/corporate-event-catering-dubai`, `/office-catering-dubai`, `/weekly-meal-prep-dubai`, `/corporate-meal-prep-dubai`  
  - *OUT:* `/catering-cost-calculator-dubai`, `/inquiry`, `/corporate-retainer-dubai`, `/cuisines-dubai`
- **CTA recommendations:**  
  - *Primary CTA text:* `Get a Drop-Off Quote`  
  - *Secondary CTA:* `Set Up a Weekly Office Plan`  
  - *WhatsApp prefilled message:* `Hi myCHEF Dubai, I’d like a drop-off catering quote. Office/venue: ___, Guests per day: ___, Frequency: ___ (via mychef.ae/drop-off-catering-dubai)`
- **CRO changes:** Add corporate “weekly plan” calculator. Show packaging images. Add delivery-zone badge. Trust signals (halal, labelled allergens).
- **Priority:** High

---

### 12. Tasting Menu Dubai

- **URL:** `https://www.mychef.ae/tasting-menu-dubai`
- **Current apparent keyword target:** “tasting menu Dubai” / “chef’s table Dubai”
- **Recommended primary keyword:** `tasting menu dubai`
- **Secondary / long-tail keywords:**  
  `chef's table dubai`, `private tasting menu dubai`, `multi course dinner dubai`, `fine dining at home dubai`, `bespoke tasting menu dubai`, `luxury tasting menu dubai`, `tasting menu prices dubai`, `private chef tasting menu dubai`, `anniversary tasting menu dubai`, `birthday tasting menu dubai`, `wine pairing dinner dubai`, `intimate dinner party dubai`
- **Semantic terms:** multi-course, chef’s table, amuse-bouche, wine pairing, bespoke menu, fine dining, private chef team, celebration dinner, culinary experience, seasonal ingredients
- **Customer questions:**  
  1. How many courses are in a tasting menu?  
  2. Can the menu be customized?  
  3. Do you provide wine or beverage pairing?  
  4. How much does a private tasting menu cost?  
  5. How many guests can a chef’s table accommodate?  
  6. Can you cater in my home or villa?  
  7. Do you cater dietary restrictions?  
  8. What cuisines are available?  
  9. Is service staff included?  
  10. How far in advance do I book?
- **Search intent:** Commercial — luxury diners seeking exclusive experiences.
- **Title**  
  - *Before:* `Tasting Menu Dubai | Chef’s Table`  
  - *After:* `Tasting Menu Dubai | Private Chef’s Table & Multi-Course Dining | myCHEF`  
  - *Reason:* FooDiva and Chef Andy Suarez target “tasting menu” and “chef’s table” [source](https://www.foodiva.net/2013/05/dining-differently-in-dubai-at-a-chefs-table/), [source](https://www.chefandysuarez.com/luxury-tasting-menu); myCHEF’s luxury page already mentions these as popular formats [source](https://www.mychef.ae/luxury-dining-experiences).
- **Meta**  
  - *Before:* `Bespoke tasting menus and chef’s table experiences in Dubai for intimate dinners, celebrations and corporate hospitality. Multi-course menus served by a private chef team.`  
  - *After:* `Bespoke tasting menus & chef’s table experiences in Dubai. Multi-course private dining for intimate dinners, celebrations & corporate hospitality. From AED __ — book now.`  
  - *Reason:* Add price signal and booking CTA.
- **H1**  
  - *Before:* `Tasting Menu & Chef’s Table in Dubai`  
  - *After:* `Tasting Menu & Chef’s Table in Dubai`
- **Recommended H2/H3 structure:**  
  - H2: Private Tasting Menus in Your Home or Venue  
  - H2: Sample Tasting Menu Format (H3 Amuse-Bouche, H3 Starter, H3 Fish, H3 Main, H3 Cheese, H3 Dessert)  
  - H2: Chef’s Table Experience  
  - H2: Wine & Beverage Pairing  
  - H2: Pricing & Guest Count  
  - H2: FAQs
- **Content missing / content to remove:**  
  - *Missing:* sample menu, price range, guest-count limits, wine-pairing options, cuisine themes, dietary customization.  
  - *Remove:* none significant.
- **Keyword placement guidance:** “Tasting menu Dubai” in title/H1/first paragraph. “Chef’s table Dubai” and “private tasting menu Dubai” in H2s. Alt text on plated dishes.
- **Internal links IN and OUT:**  
  - *IN:* `/luxury-dining-experiences`, `/private-chef-dubai`, `/proposal-dinner-dubai`, `/chefs-table-dubai`, `/anniversary-catering-dubai`  
  - *OUT:* `/private-chef-prices-dubai`, `/catering-cost-calculator-dubai`, `/inquiry`, `/wines-dubai` (if exists), `/cuisines-dubai`
- **CTA recommendations:**  
  - *Primary CTA text:* `Design My Tasting Menu`  
  - *Secondary CTA:* `Get Chef’s Table Prices`  
  - *WhatsApp prefilled message:* `Hi myCHEF Dubai, I’d like a bespoke tasting menu / chef’s table quote. Guests: ___, Occasion: ___, Date: ___ (via mychef.ae/tasting-menu-dubai)`
- **CRO changes:** Add sample menu PDF. Show price-per-person tier. Use high-end imagery. Add “perfect for proposals/anniversaries” upsell links.
- **Priority:** Medium

---

### 13. Dessert Cart Dubai

- **URL:** `https://www.mychef.ae/dessert-cart-dubai`
- **Current apparent keyword target:** “dessert cart Dubai” / “gelato cart Dubai”
- **Recommended primary keyword:** `gelato cart dubai`
- **Secondary / long-tail keywords:**  
  `dessert cart dubai`, `ice cream cart hire dubai`, `gelato cart hire dubai`, `dessert cart for events dubai`, `wedding gelato cart dubai`, `birthday dessert cart dubai`, `crepe cart dubai`, `waffle cart dubai`, `chocolate cart dubai`, `sorbet cart dubai`, `live dessert station dubai`, `kids party dessert cart dubai`
- **Semantic terms:** gelato, sorbet, crepes, waffles, ice cream cart, cart hire, scoops, toppings, live station, event dessert, kids party, sweet station
- **Customer questions:**  
  1. What desserts are served from the cart?  
  2. Do you provide the cart and staff?  
  3. How many guests can one cart serve?  
  4. Can I choose the gelato flavours?  
  5. How much does gelato cart hire cost?  
  6. Is the cart suitable for outdoor events?  
  7. Can you do branded/labeled cups?  
  8. Do you offer dairy-free or vegan options?  
  9. How long is the service period?  
  10. Can I add a crepe or waffle station?
- **Search intent:** Commercial — event planners seeking interactive dessert entertainment.
- **Title**  
  - *Before:* `Gelato & Dessert Cart Dubai | Events`  
  - *After:* `Gelato Cart Dubai | Dessert Cart Hire for Weddings & Parties | myCHEF`  
  - *Reason:* Nostalgia and Cremeria Opera rank for “gelato cart catering service” and “Gelato Cart Dubai” [source](https://nostalgia.ae/gelato-cart/), [source](https://cremeriaopera.ae/gelato-party/); Hafla lists “rent a gelato cart” [source](https://www.hafla.com/products/gelato-cart).
- **Meta**  
  - *Before:* `Dessert cart and gelato cart hire in Dubai: ice cream, sorbet, crepes, waffles and sweet treats for weddings, parties, corporate events and kids birthdays.`  
  - *After:* `Gelato & dessert cart hire in Dubai. Ice cream, sorbet, crepes, waffles & sweet treats for weddings, parties, corporate events & kids birthdays. Get a quote.`  
  - *Reason:* Lead with the higher-volume “gelato cart hire” and add CTA.
- **H1**  
  - *Before:* `Gelato & Dessert Cart in Dubai`  
  - *After:* `Gelato & Dessert Cart Hire in Dubai`
- **Recommended H2/H3 structure:**  
  - H2: Interactive Gelato & Dessert Carts  
  - H2: Cart Menu Options (H3 Gelato & Sorbet, H3 Crepes & Waffles, H3 Toppings & Sauces)  
  - H2: Events We Cater  
  - H2: Cart Setup & Service Duration  
  - H2: Pricing & Packages  
  - H2: FAQs
- **Content missing / content to remove:**  
  - *Missing:* flavour list, cart photos, service duration, guest capacity, pricing per scoop/per hour, dietary options, branded cup option.  
  - *Remove:* generic event list without specifics.
- **Keyword placement guidance:** “Gelato cart Dubai” in title/H1/first paragraph. “Dessert cart Dubai” and “gelato cart hire Dubai” in H2s. Alt text on cart images.
- **Internal links IN and OUT:**  
  - *IN:* `/catering`, `/dessert-table-catering-dubai`, `/birthday-catering-dubai`, `/kids-nutrition-chef-dubai`, `/wedding-catering-dubai`, `/events`  
  - *OUT:* `/dessert-table-catering-dubai`, `/catering-cost-calculator-dubai`, `/inquiry`, `/cuisines-dubai`
- **CTA recommendations:**  
  - *Primary CTA text:* `Get Gelato Cart Prices`  
  - *Secondary CTA:* `Book a Dessert Cart`  
  - *WhatsApp prefilled message:* `Hi myCHEF Dubai, I’d like a gelato/dessert cart quote. Event: ___, Guests: ___, Date: ___ (via mychef.ae/dessert-cart-dubai)`
- **CRO changes:** Add flavour selector visual. Show cart at event photos. Add “kids party” package. Trust strip with halal/dairy-free badges.
- **Priority:** Medium

---

### 14. Shawarma Station Dubai

- **URL:** `https://www.mychef.ae/shawarma-station-dubai`
- **Current apparent keyword target:** “live shawarma & kebab station Dubai”
- **Recommended primary keyword:** `shawarma station dubai`
- **Secondary / long-tail keywords:**  
  `live shawarma station dubai`, `kebab station dubai`, `shawarma catering dubai`, `live kebab station dubai`, `arabic bbq station dubai`, `shawarma stand dubai`, `shawarma catering for events dubai`, `meat shawarma dubai`, `chicken shawarma dubai`, `arabic live station dubai`, `middle eastern catering dubai`, `wedding shawarma station dubai`
- **Semantic terms:** freshly carved, grilled skewers, Arabic breads, tahini, garlic sauce, salads, live station, Middle Eastern, Lebanese, outdoor events, Ramadan, Iftar
- **Customer questions:**  
  1. What meats do you serve at a shawarma station?  
  2. Do you provide bread, sauces, and salads?  
  3. Can the station be set up outdoors?  
  4. How many guests can one station serve?  
  5. Is the meat halal?  
  6. Can you add kebabs and grilled meats?  
  7. How much does a live shawarma station cost?  
  8. Do you cater Ramadan and Iftar events?  
  9. Can guests customize their shawarma?  
  10. How long does the station run?
- **Search intent:** Commercial — users want an interactive Arabic/Middle Eastern station.
- **Title**  
  - *Before:* `Live Shawarma & Kebab Station Dubai`  
  - *After:* `Shawarma Station Dubai | Live Shawarma & Kebab Catering | myCHEF`  
  - *Reason:* Baguette and Catering Dubai list “Shawarma & Kebab Station” and “Live Tandoor / Shawarma stations” [source](https://baguette.ae/live-food-stations-for-outdoor-events-in-dubai/), [source](https://cateringindubai.com/live-stations/); Hafla sells a “Live Shawarma Station” [source](https://book.hafla.com/collections/live-stations).
- **Meta**  
  - *Before:* `Live shawarma and kebab station hire in Dubai: freshly carved meats, grilled skewers, Arabic breads and salads for weddings, parties and corporate events.`  
  - *After:* `Live shawarma & kebab station hire in Dubai. Freshly carved meats, grilled skewers, Arabic breads & salads for weddings, parties & corporate events. Get a quote.`  
  - *Reason:* Add CTA; keep keyword density.
- **H1**  
  - *Before:* `Live Shawarma & Kebab Station in Dubai`  
  - *After:* `Live Shawarma & Kebab Station in Dubai`
- **Recommended H2/H3 structure:**  
  - H2: Live Arabic Shawarma & Kebab Station  
  - H2: What’s on the Menu (H3 Shawarma Meats, H3 Grilled Kebabs, H3 Breads & Wraps, H3 Salads & Sauces)  
  - H2: Events Perfect for a Shawarma Station  
  - H2: Setup, Equipment & Service  
  - H2: Pricing  
  - H2: FAQs
- **Content missing / content to remove:**  
  - *Missing:* halal certification, meat options, bread/sauce details, outdoor setup requirements, station capacity, Ramadan/Iftar suitability.  
  - *Remove:* none significant.
- **Keyword placement guidance:** “Shawarma station Dubai” in title/H1/first paragraph. “Live shawarma station Dubai” and “kebab station Dubai” in H2s.
- **Internal links IN and OUT:**  
  - *IN:* `/catering`, `/live-cooking-stations-dubai`, `/arabic-catering-dubai`, `/ramadan-catering-dubai`, `/events`  
  - *OUT:* `/bbq-catering-dubai`, `/catering-cost-calculator-dubai`, `/inquiry`, `/cuisines-dubai`
- **CTA recommendations:**  
  - *Primary CTA text:* `Get Shawarma Station Prices`  
  - *Secondary CTA:* `Add to My Live Stations`  
  - *WhatsApp prefilled message:* `Hi myCHEF Dubai, I’d like a live shawarma & kebab station quote. Event: ___, Guests: ___, Date: ___ (via mychef.ae/shawarma-station-dubai)`
- **CRO changes:** Add meat-choice selector. Show station video. Add Ramadan/Iftar badge. Link to Arabic cuisine page.
- **Priority:** Medium

---

### 15. Oyster Bar Dubai

- **URL:** `https://www.mychef.ae/oyster-bar-dubai`
- **Current apparent keyword target:** “oyster & seafood bar Dubai”
- **Recommended primary keyword:** `oyster bar dubai`
- **Secondary / long-tail keywords:**  
  `seafood bar dubai`, `oyster catering dubai`, `fresh oyster bar dubai`, `shellfish platter dubai`, `oyster shucker dubai`, `mobile oyster bar dubai`, `wedding oyster bar dubai`, `corporate oyster bar dubai`, `caviar catering dubai`, `chilled seafood dubai`, `luxury seafood bar dubai`, `raw bar dubai`
- **Semantic terms:** freshly shucked oysters, chilled shellfish, caviar, seafood platter, raw bar, mobile shucker, ice display, lemon, mignonette, luxury reception
- **Customer questions:**  
  1. Are oysters fresh and imported?  
  2. Do you provide a professional shucker?  
  3. Can you set up an oyster bar at my villa or yacht?  
  4. What seafood besides oysters is available?  
  5. How is the seafood kept chilled outdoors?  
  6. How much does an oyster bar cost per person?  
  7. Can I add caviar?  
  8. Do you cater weddings and corporate events?  
  9. Are there halal seafood options?  
  10. What is the minimum guest count?
- **Search intent:** Commercial luxury — high-end events seeking premium seafood experiences.
- **Title**  
  - *Before:* `Oyster & Seafood Bar Dubai | Shellfish`  
  - *After:* `Oyster Bar Dubai | Fresh Oyster & Seafood Bar Catering | myCHEF`  
  - *Reason:* Mobile/raw bar caterers globally use “freshly shucked oyster bar” and “Raw Bar Caterer” language [source](https://roundthewayfoodtruck.com.au/oyster-bar.html), [source](https://www.aphroditeoysters.com/event-catering-services-aphrodite-oysters); lead with “Oyster Bar Dubai”.
- **Meta**  
  - *Before:* `Oyster and seafood bar in Dubai: fresh oysters, chilled shellfish, caviar and premium seafood platters for weddings, corporate events and private parties.`  
  - *After:* `Fresh oyster & seafood bar catering in Dubai. Oysters, chilled shellfish, caviar & premium platters for weddings, corporate events & private parties. Get a quote.`  
  - *Reason:* Add CTA and tighten.
- **H1**  
  - *Before:* `Oyster & Seafood Bar in Dubai`  
  - *After:* `Oyster & Seafood Bar in Dubai`
- **Recommended H2/H3 structure:**  
  - H2: Freshly Shucked Oyster & Seafood Bar  
  - H2: Seafood Menu (H3 Oysters, H3 Chilled Shellfish, H3 Caviar, H3 Accompaniments)  
  - H2: Venue Options (Villa, Yacht, Rooftop, Ballroom)  
  - H2: Service & Chilling Setup  
  - H2: Pricing & Minimums  
  - H2: FAQs
- **Content missing / content to remove:**  
  - *Missing:* origin/sourcing note, shucker credentials, chilling logistics, halal seafood statement, per-person pricing, caviar add-ons.  
  - *Remove:* none significant.
- **Keyword placement guidance:** “Oyster bar Dubai” in title/H1/first paragraph. “Seafood bar Dubai” and “fresh oyster bar Dubai” in H2s. Alt text on seafood imagery.
- **Internal links IN and OUT:**  
  - *IN:* `/catering`, `/luxury-dining-experiences`, `/yachts`, `/wedding-catering-dubai`, `/corporate-event-catering-dubai`, `/events`  
  - *OUT:* `/catering-cost-calculator-dubai`, `/inquiry`, `/cuisines-dubai`, `/canape-catering-dubai`
- **CTA recommendations:**  
  - *Primary CTA text:* `Get an Oyster Bar Quote`  
  - *Secondary CTA:* `Add Caviar Upgrade`  
  - *WhatsApp prefilled message:* `Hi myCHEF Dubai, I’d like an oyster & seafood bar quote. Guests: ___, Venue: ___, Date: ___ (via mychef.ae/oyster-bar-dubai)`
- **CRO changes:** Use luxury imagery. Show sourcing/trust badges. Add “perfect with champagne” pairing note. Include yacht/villa specific setup details.
- **Priority:** Medium

---

### 16. Coffee & Tea Service Dubai

- **URL:** `https://www.mychef.ae/coffee-tea-service-dubai`
- **Current apparent keyword target:** “coffee & tea service Dubai”
- **Recommended primary keyword:** `coffee catering dubai`
- **Secondary / long-tail keywords:**  
  `coffee and tea service dubai`, `barista catering dubai`, `coffee cart hire dubai`, `mobile coffee bar dubai`, `coffee service for events dubai`, `arabic coffee service dubai`, `karak chai dubai events`, `corporate coffee catering dubai`, `coffee station dubai`, `specialty coffee catering dubai`, `event barista dubai`, `coffee cart dubai`
- **Semantic terms:** barista, specialty coffee, Arabic coffee/gahwa, karak chai, latte art, mobile cart, corporate reception, exhibition, product launch, pastries, light bites
- **Customer questions:**  
  1. Do you provide a barista and coffee cart?  
  2. What coffee and tea options are available?  
  3. Can you do Arabic coffee and dates?  
  4. How much does coffee catering cost per hour?  
  5. Do you cater corporate events and exhibitions?  
  6. Can the cart be branded?  
  7. Do you serve pastries or light bites?  
  8. Is equipment included?  
  9. Can you do decaf or dairy-free milk?  
  10. What is the minimum booking time?
- **Search intent:** Commercial — corporate/event planners seeking coffee service.
- **Title**  
  - *Before:* `Coffee & Tea Service Dubai | Receptions`  
  - *After:* `Coffee Catering Dubai | Barista, Coffee Cart & Tea Service | myCHEF`  
  - *Reason:* O Cafe Roastery and Simply Custom Barista target “coffee catering service” and “coffee cart hire” [source](https://ocaferoastery.ae/coffee-catering-service/), [source](https://www.simplycustombarista.ae/event-coffee-services); Bella’s Carts emphasizes mobile coffee cart hire [source](https://bellascarts.com/blogs/catering-in-dubai/coffee-catering-in-dubai-a-personalised-and-interactive-experience-by-bellacarts).
- **Meta**  
  - *Before:* `Coffee and tea service in Dubai: barista-style coffee, specialty teas, pastries and light bites for corporate receptions, meetings, breakfasts and events.`  
  - *After:* `Coffee catering in Dubai. Barista-style coffee, specialty teas, Arabic gahwa, karak chai, pastries & light bites for corporate receptions, meetings & events. Get a quote.`  
  - *Reason:* Lead with higher-volume “coffee catering Dubai” and add culturally relevant Arabic coffee/karak chai.
- **H1**  
  - *Before:* `Coffee & Tea Service in Dubai`  
  - *After:* `Coffee Catering & Tea Service in Dubai`
- **Recommended H2/H3 structure:**  
  - H2: Mobile Coffee & Tea Service for Events  
  - H2: Menu (H3 Specialty Coffee, H3 Arabic Coffee & Dates, H3 Karak Chai, H3 Specialty Teas, H3 Pastries & Light Bites)  
  - H2: Coffee Cart, Station or Walk-Around Service  
  - H2: Corporate & Exhibition Packages  
  - H2: Pricing  
  - H2: FAQs
- **Content missing / content to remove:**  
  - *Missing:* cart/station options, hourly pricing, Arabic coffee/karak chai details, branding options, corporate package tiers.  
  - *Remove:* generic “receptions” without use cases.
- **Keyword placement guidance:** “Coffee catering Dubai” in title/H1/first paragraph. “Coffee cart hire Dubai” and “barista catering Dubai” in H2s.
- **Internal links IN and OUT:**  
  - *IN:* `/catering`, `/corporate-event-catering-dubai`, `/breakfast-catering-dubai`, `/brunch-catering-dubai`, `/events`  
  - *OUT:* `/breakfast-catering-dubai`, `/catering-cost-calculator-dubai`, `/inquiry`, `/cuisines-dubai`
- **CTA recommendations:**  
  - *Primary CTA text:* `Get a Coffee Service Quote`  
  - *Secondary CTA:* `Book a Barista Cart`  
  - *WhatsApp prefilled message:* `Hi myCHEF Dubai, I’d like a coffee & tea service quote. Event: ___, Guests: ___, Hours: ___, Date: ___ (via mychef.ae/coffee-tea-service-dubai)`
- **CRO changes:** Add cart vs station selector. Show menu board image. Add “Arabic coffee & dates” badge for local appeal. Corporate package card.
- **Priority:** Medium

---

### 17. Breakfast Catering Dubai

- **URL:** `https://www.mychef.ae/breakfast-catering-dubai`
- **Current apparent keyword target:** “breakfast catering Dubai”
- **Recommended primary keyword:** `breakfast catering dubai`
- **Secondary / long-tail keywords:**  
  `office breakfast catering dubai`, `hotel breakfast catering dubai`, `villa breakfast catering dubai`, `healthy breakfast catering dubai`, `continental breakfast dubai`, `hot breakfast catering dubai`, `breakfast buffet dubai`, `breakfast meeting catering dubai`, `fresh pastries dubai catering`, `breakfast boxes dubai`, `breakfast catering prices dubai`, `corporate breakfast dubai`
- **Semantic terms:** fresh pastries, hot dishes, healthy bowls, coffee, juice, delivered, fully served, continental, Arabic breakfast, eggs, avocado, morning meetings
- **Customer questions:**  
  1. What breakfast items do you offer?  
  2. Do you deliver breakfast to offices?  
  3. Can you cater breakfast at a villa or hotel?  
  4. Do you provide coffee and juice?  
  5. How early can you deliver?  
  6. Can you do healthy or low-carb breakfast?  
  7. What is the minimum order?  
  8. How much does breakfast catering cost per person?  
  9. Do you offer Arabic breakfast options?  
  10. Can you set up a breakfast buffet?
- **Search intent:** Commercial — office managers, hotels, villas seeking breakfast service.
- **Title**  
  - *Before:* `Breakfast Catering Dubai | Office & Home`  
  - *After:* `Breakfast Catering Dubai | Office, Hotel & Villa Mornings | myCHEF`  
  - *Reason:* Catering Dubai lists “20 Best Breakfast Catering Services” with cuisine focus [source](https://cateringindubai.com/breakfast/); Healthy Farm Eatery targets organic breakfast catering [source](https://hfe.ae/product/breakfast/).
- **Meta**  
  - *Before:* `Breakfast catering in Dubai for offices, villas and hotels. Fresh pastries, hot dishes, healthy bowls, coffee and juice, delivered or fully served. Request a morning menu quote.`  
  - *After:* `Breakfast catering in Dubai for offices, villas & hotels. Fresh pastries, hot dishes, healthy bowls, coffee & juice — delivered or fully served. Get a morning quote.`  
  - *Reason:* Minor tightening and stronger CTA.
- **H1**  
  - *Before:* `Breakfast Catering in Dubai`  
  - *After:* `Breakfast Catering in Dubai — Office, Hotel & Villa Mornings`
- **Recommended H2/H3 structure:**  
  - H2: Morning Catering Delivered & Served  
  - H2: Breakfast Menu (H3 Pastries & Breads, H3 Hot Dishes, H3 Healthy Bowls, H3 Coffee & Juices, H3 Arabic Breakfast)  
  - H2: Office Breakfast Packages  
  - H2: Villa & Hotel Breakfast Service  
  - H2: Pricing & Delivery  
  - H2: FAQs
- **Content missing / content to remove:**  
  - *Missing:* delivery windows, office package tiers, Arabic breakfast option, dietary tags, per-person pricing.  
  - *Remove:* none significant.
- **Keyword placement guidance:** “Breakfast catering Dubai” in title/H1/first paragraph. “Office breakfast catering Dubai” and “villa breakfast catering Dubai” in H2s.
- **Internal links IN and OUT:**  
  - *IN:* `/catering`, `/office-catering-dubai`, `/brunch-catering-dubai`, `/corporate-event-catering-dubai`, `/villa-catering-dubai`, `/locations`  
  - *OUT:* `/brunch-catering-dubai`, `/drop-off-catering-dubai`, `/coffee-tea-service-dubai`, `/catering-cost-calculator-dubai`, `/inquiry`
- **CTA recommendations:**  
  - *Primary CTA text:* `Get a Breakfast Quote`  
  - *Secondary CTA:* `See Office Breakfast Packages`  
  - *WhatsApp prefilled message:* `Hi myCHEF Dubai, I’d like a breakfast catering quote. Location: ___, Guests: ___, Date/time: ___ (via mychef.ae/breakfast-catering-dubai)`
- **CRO changes:** Add “delivered by ___ AM” trust line. Show breakfast package cards. Add coffee/tea upsell. Sticky CTA.
- **Priority:** Medium

---

### 18. Bar Services Dubai

- **URL:** `https://www.mychef.ae/bar-services-dubai`
- **Current apparent keyword target:** “premium bar services Dubai” / “hire bartenders Dubai”
- **Recommended primary keyword:** `bar services dubai`
- **Secondary / long-tail keywords:**  
  `hire bartenders dubai`, `mobile bar hire dubai`, `bartender hire dubai`, `wedding bar service dubai`, `yacht bar service dubai`, `corporate bar service dubai`, `cocktail bar dubai`, `mocktail bar dubai`, `bar catering dubai`, `event bartenders dubai`, `private bar service dubai`, `premium bar service dubai`
- **Semantic terms:** bartenders, mixologists, mobile bar, cocktail bar, mocktail bar, premium spirits, glassware, garnishes, setup, service, wedding, yacht, villa
- **Customer questions:**  
  1. Can I hire bartenders only, or do I need the full bar setup?  
  2. Do you provide alcohol, mixers, and glassware?  
  3. Can I supply my own alcohol?  
  4. How many bartenders do I need for my guest count?  
  5. What is the cost per bartender or per hour?  
  6. Do you offer mocktail bars too?  
  7. Can you cater bar service on a yacht?  
  8. Are your bartenders licensed?  
  9. Can you create a signature cocktail?  
  10. What happens with leftover alcohol?
- **Search intent:** Commercial — event hosts need bartenders and/or full bar setup.
- **Title**  
  - *Before:* `Premium Bar Services Dubai | Hire Bartenders`  
  - *After:* `Bar Services Dubai | Hire Bartenders & Mobile Bars | myCHEF`  
  - *Reason:* BarTales and global bartender-hire sites target “bar catering services” and “mobile bartenders for hire” [source](https://mybartales.com/), [source](https://twistbartendingservice.com/); lead with “Bar Services Dubai”.
- **Meta**  
  - *Before:* `Hire bartenders and mobile bar services in Dubai for weddings, yachts, villas, and corporate events. Cocktails, mocktails & premium service.`  
  - *After:* `Hire bartenders & mobile bar services in Dubai for weddings, yachts, villas & corporate events. Cocktails, mocktails & premium bar setup. Get a quote.`  
  - *Reason:* Add direct quote CTA.
- **H1**  
  - *Before:* `Premium Bar Services & Bartender Hire in Dubai`  
  - *After:* `Bar Services & Bartender Hire in Dubai`
- **Recommended H2/H3 structure:**  
  - H2: Bartenders, Mobile Bars & Full Bar Service  
  - H2: What’s Included (H3 Bartenders/Mixologists, H3 Mobile Bar Setup, H3 Glassware & Tools, H3 Mixers & Garnishes)  
  - H2: Bar Packages (Cash Bar, Open Bar, Consumption, BYOB)  
  - H2: Venues We Serve (Wedding, Yacht, Villa, Corporate)  
  - H2: Pricing Models  
  - H2: FAQs
- **Content missing / content to remove:**  
  - *Missing:* BYOB policy, bartender-to-guest ratios, licensing note, package definitions (open bar/cash bar), alcohol supply options.  
  - *Remove:* none significant.
- **Keyword placement guidance:** “Bar services Dubai” in title/H1/first paragraph. “Hire bartenders Dubai” and “mobile bar hire Dubai” in H2s. Anchor internal links “bar services Dubai”.
- **Internal links IN and OUT:**  
  - *IN:* `/catering`, `/cocktail-party-catering-dubai`, `/mocktail-bar-catering-dubai`, `/yachts`, `/wedding-catering-dubai`, `/events`  
  - *OUT:* `/cocktail-party-catering-dubai`, `/mocktail-bar-catering-dubai`, `/catering-cost-calculator-dubai`, `/inquiry`, `/cuisines-dubai`
- **CTA recommendations:**  
  - *Primary CTA text:* `Get a Bar Service Quote`  
  - *Secondary CTA:* `Hire Bartenders Only`  
  - *WhatsApp prefilled message:* `Hi myCHEF Dubai, I’d like a bar service / bartender hire quote. Event: ___, Guests: ___, Venue: ___, Date: ___ (via mychef.ae/bar-services-dubai)`
- **CRO changes:** Add package selector (BYOB vs full bar). Show bartender profiles/headshots. Add trust badges (licensed, insured). Link to cocktail and mocktail pages.
- **Priority:** Medium

---

## Cross-Page SEO/CRO Notes

1. **CTA copy standardization:** Replace generic “Request a Proposal” across all format pages with intent-matched CTAs such as “Get a Tailored Quote”, “Get [Format] Prices”, or “Build My [Format] Package”. This aligns with the sitewide Wave 3 CRO update and improves CTR both on SERP and on-page.
2. **Price signals:** Where the brand is comfortable, add “From AED __ per person” in meta descriptions and near hero CTAs. Format pages are heavily price-searched; even a starting price increases qualified clicks.
3. **Internal linking mesh:** Every format page should link to `/catering-cost-calculator-dubai`, `/inquiry`, and at least two related format/cuisine/occasion pages. Hub pages (`/catering`, `/events`, `/cuisines-dubai`, `/catering-packages-dubai`) should link to all format pages with descriptive anchors.
4. **Schema:** Add `Service` schema and, where FAQs are added, `FAQPage` schema. Critical pages (BBQ, buffet, canapés, grazing table, live cooking stations) should also include `BreadcrumbList` and `Offer` price-range markup.
5. **WhatsApp UTMs:** Ensure each WhatsApp prefilled message includes the page URL so inbound leads can be attributed by format page in GA4 / CRM.
6. **Hero title hygiene:** Continue ensuring `PageHero` titles remain plain strings (no JSX fragments) so no literal markup leaks into H1s or title tags.
7. **Next content gaps to brief separately:** format-specific landing pages for “sushi bar dubai”, “pasta station dubai”, “chocolate fountain dubai”, and “high-tea catering dubai” if search demand justifies them.
## Cuisine Pages Blueprints

**Scope:** All indexable cuisine, dietary, and cuisine-hub pages on `https://www.mychef.ae`.  
**Date:** 2026-08-20  
**Constraint:** Research and recommendations only — no code changes.

### Priority Summary

| Priority | Pages |
|----------|-------|
| **Critical** | `/indian-catering-dubai`, `/arabic-catering-dubai`, `/halal-catering-dubai`, `/vegan-catering-dubai`, `/vegetarian-catering-dubai` |
| **High** | `/cuisines-dubai` (hub), `/mediterranean-catering-dubai`, `/italian-catering-dubai`, `/asian-catering-dubai`, `/sushi-catering-dubai`, `/healthy-catering-dubai` |
| **Medium** | `/gluten-free-catering-dubai`, `/dairy-free-catering-dubai`, `/nut-free-catering-dubai`, `/keto-catering-dubai`, `/jain-catering-dubai`, `/pescatarian-catering-dubai`, `/sugar-free-catering-dubai`, `/fodmap-catering-dubai` |

---

### 1. `/cuisines-dubai` — Cuisine Hub

| Field | Detail |
|-------|--------|
| **URL** | `https://www.mychef.ae/cuisines-dubai` |
| **Priority** | **High** |
| **Current apparent keyword** | "catering by cuisine Dubai" |
| **Recommended primary keyword** | **Catering Dubai by Cuisine** |
| **Secondary & long-tail keywords** | private chef cuisine Dubai, Dubai catering cuisine list, Indian catering Dubai, Arabic catering Dubai, Mediterranean catering Dubai, Italian catering Dubai, Asian catering Dubai, sushi catering Dubai, vegan catering Dubai, halal catering Dubai, healthy catering Dubai, party catering by cuisine Dubai, wedding catering cuisine Dubai, villa catering cuisine Dubai, corporate catering cuisine Dubai |
| **Semantic terms** | cuisine-led catering, chef-matched menus, halal sourcing, regional specialities, tasting menu, family-style sharing, canapés, live station, bespoke menu, Dubai catering cuisines |
| **Customer questions** | What cuisines do you cater in Dubai? Which cuisine is best for my event? Can I mix cuisines in one menu? Do you offer halal versions of every cuisine? Which cuisine is cheapest per person? Can I get a private chef for a specific cuisine? Do you cater Indian + Arabic together? Are vegan and vegetarian cuisines available? |
| **Search intent** | Commercial Investigation (hub navigation + comparison) |

#### BEFORE / AFTER

| Element | BEFORE | AFTER |
|---------|--------|-------|
| **Title** | Catering by Cuisine Dubai \| Chefs & Menus | **Catering Dubai by Cuisine \| Italian, Arabic, Indian & More \| myCHEF** |
| **Meta** | Explore private chef and catering menus by cuisine in Dubai: Italian, Arabic, Mediterranean, Indian, Asian, sushi, BBQ, vegan, vegetarian, halal and healthy. | **Explore catering Dubai by cuisine: Indian, Arabic, Mediterranean, Italian, Asian, sushi, vegan, vegetarian, halal & healthy. Private chef + catering teams. Quote in ~15 mins.** |
| **H1** | From Italian trattoria classics and Arabic mezze to Asian tasting menus and plant-forward dishes — choose a cuisine and we’ll bring you a private chef or catering team. We reply within 15 minutes during business hours. | **Catering Dubai by Cuisine** |
| **CTA** | Request My Custom Menu | **Get My Custom Menu** |

| Field | Detail |
|-------|--------|
| **Title reason** | Current title reads as a fragment and omits the high-volume "catering Dubai" stem. "By cuisine" is the modifier searchers use; listing concrete cuisines increases scent. |
| **Meta reason** | Lead with the primary keyword and keep the menu list; add a reply-time qualifier to lift CTR. |
| **H1 reason** | Current H1 is a long sentence that dilutes the keyword. A concise H1 plus a sub-headline below preserves UX and SEO. |
| **Recommended H2/H3 structure** | H2: "Cuisines Available for Private Dining & Events in Dubai" → H3 cards for each cuisine. H2: "How Cuisine-Led Catering Works" (3-step). H2: "Why myCHEF for Multi-Cuisine Events" (halal sourcing, chef matching). H2: "Popular Cuisine Pairings" (Indian + Arabic, Mediterranean + Italian). H2: "Get a Custom Menu" with form + WhatsApp. |
| **Content missing / remove** | **Missing:** a comparison table of cuisine styles (spice level, serving style, ideal occasions), a "not sure which cuisine?" quiz/prompt, and links to all 17 sub-pages. **Remove:** repetitive generic intros that do not name cuisines in the first 100 words. |
| **Keyword placement guidance** | Place "catering Dubai by cuisine" in title, H1, first paragraph, and one H2. Use exact cuisine names in card headings and alt text. Keep keyword density natural (~1–1.5%). |
| **Internal links IN** | From `/catering-dubai` anchor "catering by cuisine"; from `/private-chef-dubai` anchor "cuisines our chefs cook"; from footer/nav "Cuisines". |
| **Internal links OUT** | To `/indian-catering-dubai` ("Indian catering Dubai"), `/arabic-catering-dubai` ("Arabic catering Dubai"), `/mediterranean-catering-dubai` ("Mediterranean catering Dubai"), `/italian-catering-dubai` ("Italian catering Dubai"), `/asian-catering-dubai` ("Asian catering Dubai"), `/sushi-catering-dubai` ("sushi catering Dubai"), `/vegan-catering-dubai` ("vegan catering Dubai"), `/halal-catering-dubai` ("halal catering Dubai"). |
| **CTA recommendations** | Primary: **Get My Custom Menu**. Secondary: **Chat on WhatsApp**. Prefilled WhatsApp: `Hi myCHEF Dubai, I'd like a custom multi-cuisine menu for an event in Dubai. Guests: [number], Date: [date], Cuisines: [names]. (via mychef.ae/cuisines-dubai)` |
| **CRO changes** | 1. Add cuisine filter cards above the fold. 2. Add "Most booked this month" badges on 3 cuisines. 3. Repeat WhatsApp CTA after cuisine grid. 4. Add TrustSignalStrip under H1. 5. Use cuisine icons/flags to speed scanning. |
| **Sources** | Competitor cuisine hub patterns inferred from `cateringindubai.com` cuisine category pages; internal site metadata supplied by myCHEF. |

---

### 2. `/indian-catering-dubai`

| Field | Detail |
|-------|--------|
| **URL** | `https://www.mychef.ae/indian-catering-dubai` |
| **Priority** | **Critical** |
| **Current apparent keyword** | "Indian catering Dubai" |
| **Recommended primary keyword** | **Indian Catering Dubai** |
| **Secondary & long-tail keywords** | Indian wedding catering Dubai, Indian party catering Dubai, biryani catering Dubai, tandoor catering Dubai, North Indian catering Dubai, South Indian catering Dubai, live chaat station Dubai, Jain catering Dubai, halal Indian catering Dubai, Indian buffet catering Dubai, Indian corporate catering Dubai, Indian catering Palm Jumeirah, Indian catering Dubai Marina, Indian private chef Dubai |
| **Semantic terms** | biryani, tandoor, chaat, dal makhani, butter chicken, paneer tikka, dosa, idli, samosa, masala, regional menus, spice levels, halal poultry, live station, thali, wedding feast |
| **Customer questions** | How much is Indian catering per person in Dubai? Do you cater North and South Indian? Can you do a live tandoor station? Is the meat halal? Do you offer Jain or no-onion/garlic menus? Can you cater a 200-person Indian wedding? Do you provide service staff and cutlery? Can I mix Indian and Arabic menus? |
| **Search intent** | Commercial Investigation + Transactional |

#### BEFORE / AFTER

| Element | BEFORE | AFTER |
|---------|--------|-------|
| **Title** | Indian Catering Dubai \| Biryani & Tandoor | **Indian Catering Dubai \| Wedding, Party & Corporate \| myCHEF** |
| **Meta** | Indian catering in Dubai for weddings, villas, and corporate events. North & South Indian menus, live tandoor and chaat stations, biryani, halal and Jain options. | **Indian catering Dubai for weddings, parties, villas & corporate events. North & South Indian menus, live tandoor, biryani, halal & Jain options. Quote in ~15 mins.** |
| **H1** | Indian Catering in Dubai | **Indian Catering Dubai** |
| **CTA** | Request a Proposal | **Get My Indian Catering Quote** |

| Field | Detail |
|-------|--------|
| **Title reason** | Competitor evidence shows listicles ranking for "Indian catering companies in Dubai" and Captain Zaiqey targets wedding/corporate/party modifiers. The current title is strong but too narrow; adding use-cases widens CTR without losing the core keyword. |
| **Meta reason** | Front-load "Indian catering Dubai" and add the high-intent event modifiers; keep biryani/tandoor/Jain proof points. |
| **H1 reason** | "Indian Catering Dubai" matches title and search query more closely than "in Dubai". |
| **Recommended H2/H3 structure** | H2: "North Indian, South Indian & Regional Menus". H3: "North Indian classics"; H3: "South Indian favourites"; H3: "Live tandoor & chaat stations". H2: "Indian Catering for Every Occasion" (wedding, corporate, villa). H2: "Halal, Jain & Dietary Options". H2: "Sample Indian Menu Ideas". H2: "Book Indian Catering in Dubai". |
| **Content missing / remove** | **Missing:** per-person price anchoring ("from AED X/pp"), sample menu PDF/download mention, regional differentiation, and real event photos. **Remove:** generic claims not specific to Indian cuisine. |
| **Keyword placement guidance** | Use "Indian catering Dubai" in title, H1, first paragraph, and one H2. Use "biryani catering Dubai" and "tandoor catering Dubai" in H3s and body. Include location modifiers (Palm Jumeirah, Dubai Marina) in a dedicated H2 or FAQ. |
| **Internal links IN** | From `/cuisines-dubai` anchor "Indian catering Dubai"; from `/wedding-catering-dubai` anchor "Indian wedding catering"; from `/corporate` anchor "Indian corporate catering". |
| **Internal links OUT** | To `/cuisines-dubai` ("all cuisines"), `/arabic-catering-dubai` ("Arabic catering Dubai"), `/jain-catering-dubai` ("Jain catering Dubai"), `/halal-catering-dubai` ("halal catering Dubai"), `/private-chef-prices-dubai` ("catering prices Dubai"). |
| **CTA recommendations** | Primary: **Get My Indian Catering Quote**. Secondary: **Chat on WhatsApp**. Prefilled WhatsApp: `Hi myCHEF Dubai, I'd like an Indian catering quote in Dubai. Event: [type], Guests: [number], Date: [date], Region/style: [North/South/mixed]. (via mychef.ae/indian-catering-dubai)` |
| **CRO changes** | 1. Add price anchor line (e.g., "From AED 120/pp for buffet-style Indian catering"). 2. Show 3 sample menu cards (Wedding, Corporate, Villa Dinner). 3. Add "Live tandoor available" badge. 4. Add TrustSignalStrip under hero. 5. Add FAQ block answering cost and halal questions. |
| **Sources** | [Catering Dubai listicle "30 Best Indian Catering Companies in Dubai"](https://cateringindubai.com/indian/); [Captain Zaiqey "Indian Catering Services in Dubai | Wedding, Corporate & Party Catering" with per-person pricing](https://captainzaiqey.com/catering/indian/). |

---

### 3. `/arabic-catering-dubai`

| Field | Detail |
|-------|--------|
| **URL** | `https://www.mychef.ae/arabic-catering-dubai` |
| **Priority** | **Critical** |
| **Current apparent keyword** | "Arabic catering Dubai" |
| **Recommended primary keyword** | **Arabic Catering Dubai** |
| **Secondary & long-tail keywords** | Arabic wedding catering Dubai, mezze catering Dubai, Lebanese catering Dubai, Emirati catering Dubai, ouzi catering Dubai, charcoal grill catering Dubai, Arabic buffet Dubai, halal Arabic catering Dubai, majlis catering Dubai, Ramadan iftar catering Dubai, Eid catering Dubai, Arabic corporate catering Dubai, Arabic catering Palm Jumeirah, Arabic private chef Dubai |
| **Semantic terms** | mezze, hummus, tabbouleh, falafel, kebab, shish taouk, lamb ouzi, kibbeh, fattoush, manakish, dates, Arabic coffee, majlis setup, charcoal grill, halal lamb, family-style |
| **Customer questions** | What is included in Arabic catering? Can you do a whole lamb ouzi? Do you cater in a majlis setup? Is everything halal? Can you mix Arabic and Indian? Do you provide Arabic coffee and dates? What is the price per person? Can you cater Eid or Iftar? |
| **Search intent** | Commercial Investigation + Transactional |

#### BEFORE / AFTER

| Element | BEFORE | AFTER |
|---------|--------|-------|
| **Title** | Arabic Catering Dubai \| Mezze, Grills & Ouzi | **Arabic Catering Dubai \| Mezze, Grills & Ouzi \| myCHEF** |
| **Meta** | Arabic catering in Dubai for weddings, majlis, and corporate events. Mezze spreads, charcoal grills, Emirati and Levantine dishes, ouzi, and halal menus throughout. | **Arabic catering Dubai for weddings, majlis & corporate events. Mezze, charcoal grills, Emirati & Levantine dishes, ouzi. Fully halal. Tailored quote in ~15 mins.** |
| **H1** | Arabic Catering in Dubai | **Arabic Catering Dubai** |
| **CTA** | Request a Proposal | **Get My Arabic Catering Quote** |

| Field | Detail |
|-------|--------|
| **Title reason** | Title is already strong and keyword-first. Keep it, but add brand pipe for consistency and CTR clarity. |
| **Meta reason** | Tighten to front-load keyword, add "fully halal" trust signal, and include reply-time CTA hook. |
| **H1 reason** | Match title/query form: "Arabic Catering Dubai". |
| **Recommended H2/H3 structure** | H2: "Arabic Catering Menus" → H3 "Mezze & cold starters", H3 "Charcoal grills & hot mains", H3 "Ouzi & showpiece dishes", H3 "Arabic sweets & coffee". H2: "Weddings, Majlis & Corporate". H2: "Halal Sourcing & Setup". H2: "Regional Styles: Emirati vs Levantine". H2: "Book Arabic Catering". |
| **Content missing / remove** | **Missing:** price anchoring, a "whole ouzi/lamb" callout (high-intent query), Ramadan/Eid seasonal tie-in, and majlis setup visuals. **Remove:** broad catering claims that do not specify Arabic dishes. |
| **Keyword placement guidance** | "Arabic catering Dubai" in title/H1/first paragraph. Use "mezze catering Dubai", "ouzi catering Dubai", "Lebanese catering Dubai", and "Emirati catering Dubai" in H3s. Include "halal" and "majlis" naturally. |
| **Internal links IN** | From `/cuisines-dubai` anchor "Arabic catering Dubai"; from `/wedding-catering-dubai` anchor "Arabic wedding catering"; from `/festive-catering-dubai` anchor "Eid catering Dubai" / "Ramadan catering Dubai". |
| **Internal links OUT** | To `/cuisines-dubai`, `/halal-catering-dubai` ("halal catering Dubai"), `/mediterranean-catering-dubai` ("Mediterranean catering Dubai"), `/private-chef-prices-dubai` ("catering prices Dubai"), `/iftar-catering-dubai` if exists. |
| **CTA recommendations** | Primary: **Get My Arabic Catering Quote**. Secondary: **Chat on WhatsApp**. Prefilled WhatsApp: `Hi myCHEF Dubai, I'd like an Arabic catering quote in Dubai. Event: [type], Guests: [number], Date: [date], Dishes: [mezze/grills/ouzi]. (via mychef.ae/arabic-catering-dubai)` |
| **CRO changes** | 1. Hero visual of a mezze/ouzi spread. 2. "Fully halal" badge. 3. Add 3 menu cards (Majlis, Wedding Feast, Corporate Lunch). 4. Add TrustSignalStrip. 5. Add seasonal banner to Ramadan/Eid pages. |
| **Sources** | Internal metadata; SERP patterns for Arabic catering emphasize mezze, grills, ouzi, and halal modifiers. |

---

### 4. `/halal-catering-dubai`

| Field | Detail |
|-------|--------|
| **URL** | `https://www.mychef.ae/halal-catering-dubai` |
| **Priority** | **Critical** |
| **Current apparent keyword** | "halal catering Dubai" |
| **Recommended primary keyword** | **Halal Catering Dubai** |
| **Secondary & long-tail keywords** | fully halal catering Dubai, halal wedding catering Dubai, halal corporate catering Dubai, halal private chef Dubai, halal buffet Dubai, halal iftar catering Dubai, halal event catering Dubai, certified halal catering Dubai, halal party catering Dubai, halal Mediterranean catering Dubai, halal Asian catering Dubai, halal catering prices Dubai |
| **Semantic terms** | halal sourcing, certified suppliers, no pork, no alcohol, Islamic dietary compliance, segregated utensils, HMA/EIAC, zabiha, mosque-friendly, family events, wedding feasts |
| **Customer questions** | Is your catering fully halal? Do you serve pork or alcohol? Are ingredients certified? Can you provide halal certificates? Do chefs follow halal prep? Can you cater a mixed-halal event? Is seafood halal? Can you do halal sushi? |
| **Search intent** | Commercial Investigation + Transactional (high trust requirement) |

#### BEFORE / AFTER

| Element | BEFORE | AFTER |
|---------|--------|-------|
| **Title** | Halal Catering Dubai \| Fully Halal Menus | **Halal Catering Dubai \| Fully Halal Weddings, Events & Corporate \| myCHEF** |
| **Meta** | Halal catering in Dubai from a fully halal kitchen — multi-cuisine menus for weddings, iftar, villa dinners, and corporate events. Request your custom quote today. | **Fully halal catering Dubai for weddings, iftar, villa dinners & corporate events. Multi-cuisine menus, certified sourcing, no pork/alcohol. Quote in ~15 mins.** |
| **H1** | Halal Catering in Dubai | **Halal Catering Dubai** |
| **CTA** | Request a Proposal | **Get My Halal Catering Quote** |

| Field | Detail |
|-------|--------|
| **Title reason** | Current title is good; adding use-cases (weddings/events/corporate) captures more high-intent queries, matching Taza Biryani's certified-halal emphasis. |
| **Meta reason** | Lead with "fully halal" proof, list use cases, and add the "no pork/alcohol" trust line searchers look for. |
| **H1 reason** | Use exact match "Halal Catering Dubai". |
| **Recommended H2/H3 structure** | H2: "What Fully Halal Catering Means". H2: "Halal Menus Across Cuisines" → H3 cards (Arabic, Indian, Mediterranean, Asian, Sushi). H2: "Weddings, Iftar & Corporate". H2: "Certification & Sourcing". H2: "Halal Catering FAQ". H2: "Book Halal Catering". |
| **Content missing / remove** | **Missing:** explicit certification/audit statement, a "no pork, no alcohol" guarantee, cross-cuisine halal matrix, and trust signals. **Remove:** vague "halal menus" without specifying sourcing standards. |
| **Keyword placement guidance** | "Halal catering Dubai" in title/H1/first paragraph and in one H2. Use "fully halal catering Dubai" and "halal wedding catering Dubai" in H3s. Add "certified halal" in body. |
| **Internal links IN** | From `/cuisines-dubai` anchor "halal catering Dubai"; from every cuisine page anchor "halal [cuisine] catering"; from `/wedding-catering-dubai` anchor "halal wedding catering". |
| **Internal links OUT** | To `/arabic-catering-dubai` ("Arabic catering Dubai"), `/indian-catering-dubai` ("Indian catering Dubai"), `/mediterranean-catering-dubai` ("Mediterranean catering Dubai"), `/sushi-catering-dubai` ("sushi catering Dubai"), `/private-chef-prices-dubai` ("catering prices Dubai"). |
| **CTA recommendations** | Primary: **Get My Halal Catering Quote**. Secondary: **Chat on WhatsApp**. Prefilled WhatsApp: `Hi myCHEF Dubai, I'd like a fully halal catering quote in Dubai. Event: [type], Guests: [number], Date: [date], Cuisine: [names]. (via mychef.ae/halal-catering-dubai)` |
| **CRO changes** | 1. Prominent "Fully Halal — No Pork, No Alcohol" badge. 2. Add supplier/certification trust line. 3. Add cuisine matrix. 4. FAQ with certification question. 5. TrustSignalStrip under hero. |
| **Sources** | [Taza Biryani halal sourcing emphasis](https://tazabguae.com/halal-iftar-catering-dubai-2026/); internal site metadata. |

---

### 5. `/vegan-catering-dubai`

| Field | Detail |
|-------|--------|
| **URL** | `https://www.mychef.ae/vegan-catering-dubai` |
| **Priority** | **Critical** |
| **Current apparent keyword** | "vegan catering Dubai" |
| **Recommended primary keyword** | **Vegan Catering Dubai** |
| **Secondary & long-tail keywords** | vegan wedding catering Dubai, vegan party catering Dubai, vegan private chef Dubai, plant-based catering Dubai, vegan buffet Dubai, vegan canapés Dubai, vegan fine dining Dubai, vegan corporate catering Dubai, vegan grazing table Dubai, vegan dessert table Dubai, vegan catering Palm Jumeirah, vegan event catering Dubai |
| **Semantic terms** | plant-based, dairy-free, egg-free, no animal products, tofu, tempeh, cashew cream, nut cheeses, seasonal vegetables, sustainable, whole-food, vegan canapés, grazing table, fine dining |
| **Customer questions** | Do you offer fully vegan catering? Is it also gluten-free? Can you make vegan canapés and desserts? How do you replace dairy and eggs? Can you cater a vegan wedding? Do you use separate prep areas? Can the menu be high-protein? What cuisines work best vegan? |
| **Search intent** | Commercial Investigation + Transactional |

#### BEFORE / AFTER

| Element | BEFORE | AFTER |
|---------|--------|-------|
| **Title** | Vegan Catering Dubai \| Plant-Based Dining | **Vegan Catering Dubai \| Plant-Based Events & Private Dining \| myCHEF** |
| **Meta** | Vegan catering in Dubai with creative plant-based fine dining, canapés, grazing tables, and dairy-free desserts for inclusive events. Request your custom quote today. | **Vegan catering Dubai for weddings, parties & corporate events. Plant-based menus, dairy-free desserts, canapés & grazing tables. Quote in ~15 mins.** |
| **H1** | Vegan Catering in Dubai | **Vegan Catering Dubai** |
| **CTA** | Request a Proposal | **Get My Vegan Catering Quote** |

| Field | Detail |
|-------|--------|
| **Title reason** | Current title omits the high-volume event context. "Plant-Based Events & Private Dining" competes with VEGO Cafe's "Premium Vegan Catering in Dubai" while adding occasion signals. |
| **Meta reason** | Front-load keyword, list proof points (dairy-free desserts, grazing tables), and add reply-time CTA. |
| **H1 reason** | Exact match "Vegan Catering Dubai". |
| **Recommended H2/H3 structure** | H2: "Fully Plant-Based Menus". H2: "Vegan Catering Styles" → H3 "Canapés & grazing tables", H3 "Buffet & family-style", H3 "Fine dining & tasting menus". H2: "Weddings, Parties & Corporate". H2: "Dairy-Free Desserts & Bakes". H2: "Cross-Contamination Controls". H2: "Book Vegan Catering". |
| **Content missing / remove** | **Missing:** protein-forward menu examples, explicit cross-contamination statement, and vegan dessert showcase. **Remove:** generic "inclusive events" language unless tied to vegan-specific concerns. |
| **Keyword placement guidance** | "Vegan catering Dubai" in title/H1/first paragraph. Use "plant-based catering Dubai" and "vegan wedding catering Dubai" in H2/H3. Add "dairy-free" and "egg-free" in body. |
| **Internal links IN** | From `/cuisines-dubai` anchor "vegan catering Dubai"; from `/vegetarian-catering-dubai` anchor "vegan catering Dubai"; from `/healthy-catering-dubai` anchor "plant-based catering". |
| **Internal links OUT** | To `/vegetarian-catering-dubai` ("vegetarian catering Dubai"), `/healthy-catering-dubai` ("healthy catering Dubai"), `/gluten-free-catering-dubai` ("gluten-free catering Dubai"), `/dairy-free-catering-dubai` ("dairy-free catering Dubai"), `/cuisines-dubai` ("all cuisines"). |
| **CTA recommendations** | Primary: **Get My Vegan Catering Quote**. Secondary: **Chat on WhatsApp**. Prefilled WhatsApp: `Hi myCHEF Dubai, I'd like a vegan catering quote in Dubai. Event: [type], Guests: [number], Date: [date], Menu style: [canapés/buffet/fine dining]. (via mychef.ae/vegan-catering-dubai)` |
| **CRO changes** | 1. Hero visual of colourful vegan grazing table. 2. "100% plant-based" badge. 3. Add 3 menu cards (Wedding, Corporate Wellness, Villa Party). 4. Add allergen-cross-contamination trust line. 5. TrustSignalStrip under hero. |
| **Sources** | [VEGO Cafe "Premium Vegan Catering in Dubai"](https://vegocafe.co/catering/); internal metadata. |

---

### 6. `/vegetarian-catering-dubai`

| Field | Detail |
|-------|--------|
| **URL** | `https://www.mychef.ae/vegetarian-catering-dubai` |
| **Priority** | **Critical** |
| **Current apparent keyword** | "vegetarian catering Dubai" |
| **Recommended primary keyword** | **Vegetarian Catering Dubai** |
| **Secondary & long-tail keywords** | vegetarian wedding catering Dubai, vegetarian party catering Dubai, Jain catering Dubai, Indian vegetarian catering Dubai, Mediterranean vegetarian catering Dubai, vegetarian buffet Dubai, vegetarian canapés Dubai, vegetarian private chef Dubai, vegetarian corporate catering Dubai, eggless catering Dubai, vegetarian catering Palm Jumeirah, vegetarian fine dining Dubai |
| **Semantic terms** | meat-free, eggless, lacto-vegetarian, plant-forward, paneer, legumes, grains, mezze, vegetable grills, dairy-based sauces, Jain-compatible, inclusive menus |
| **Customer questions** | Is your vegetarian catering eggless? Can you do Jain/no onion/garlic? Do you offer Indian vegetarian menus? Can vegetarian and non-veg guests be served together? How do you ensure no cross-contamination? Can I get a vegetarian buffet? What cuisines have the best vegetarian options? |
| **Search intent** | Commercial Investigation + Transactional |

#### BEFORE / AFTER

| Element | BEFORE | AFTER |
|---------|--------|-------|
| **Title** | Vegetarian Catering Dubai \| Global Veg | **Vegetarian Catering Dubai \| Indian, Mediterranean & Global Veg \| myCHEF** |
| **Meta** | Vegetarian catering in Dubai spanning Indian and Jain menus, Mediterranean mezze, salads, and live stations for inclusive events. Request your custom quote today. | **Vegetarian catering Dubai for weddings, parties & corporate events. Indian, Jain, Mediterranean & global veg menus. Eggless options. Quote in ~15 mins.** |
| **H1** | Vegetarian Catering in Dubai | **Vegetarian Catering Dubai** |
| **CTA** | Request a Proposal | **Get My Vegetarian Catering Quote** |

| Field | Detail |
|-------|--------|
| **Title reason** | Current "Global Veg" is weak. Add concrete cuisines and the "Global Veg" proof line to increase relevance for Indian/Mediterranean vegetarian searches. |
| **Meta reason** | Lead with keyword, mention Indian/Jain/Mediterranean proof points, and add "eggless" which is a common qualifier. |
| **H1 reason** | Exact match "Vegetarian Catering Dubai". |
| **Recommended H2/H3 structure** | H2: "Vegetarian Menus Across Cuisines" → H3 "Indian vegetarian", H3 "Mediterranean mezze", H3 "Italian vegetarian", H3 "Asian vegetarian". H2: "Jain & Eggless Options". H2: "Wedding, Party & Corporate". H2: "Live Stations & Buffets". H2: "Book Vegetarian Catering". |
| **Content missing / remove** | **Missing:** eggless callout, Jain cross-link, price anchor, and cuisine-specific vegetarian menu examples. **Remove:** generic "inclusive events" copy that does not address vegetarian concerns. |
| **Keyword placement guidance** | "Vegetarian catering Dubai" in title/H1/first paragraph. Use "Indian vegetarian catering Dubai" and "Mediterranean vegetarian catering Dubai" in H3s. Include "eggless" and "Jain" naturally. |
| **Internal links IN** | From `/cuisines-dubai` anchor "vegetarian catering Dubai"; from `/indian-catering-dubai` anchor "vegetarian Indian catering"; from `/jain-catering-dubai` anchor "vegetarian Jain catering". |
| **Internal links OUT** | To `/vegan-catering-dubai` ("vegan catering Dubai"), `/jain-catering-dubai` ("Jain catering Dubai"), `/indian-catering-dubai` ("Indian catering Dubai"), `/mediterranean-catering-dubai` ("Mediterranean catering Dubai"), `/cuisines-dubai` ("all cuisines"). |
| **CTA recommendations** | Primary: **Get My Vegetarian Catering Quote**. Secondary: **Chat on WhatsApp**. Prefilled WhatsApp: `Hi myCHEF Dubai, I'd like a vegetarian catering quote in Dubai. Event: [type], Guests: [number], Date: [date], Cuisine/style: [Indian/Mediterranean/global], Eggless: [yes/no]. (via mychef.ae/vegetarian-catering-dubai)` |
| **CRO changes** | 1. Add "Eggless & Jain-friendly" badges. 2. Cuisine tab selector. 3. Sample vegetarian buffet menu card. 4. Cross-contamination statement. 5. TrustSignalStrip under hero. |
| **Sources** | [MyGovindas vegetarian/vegan catering companies discussion](https://www.mygovindas.com/blogs/catering-companies-in-dubai); internal metadata. |

---

### 7. `/mediterranean-catering-dubai`

| Field | Detail |
|-------|--------|
| **URL** | `https://www.mychef.ae/mediterranean-catering-dubai` |
| **Priority** | **High** |
| **Current apparent keyword** | "Mediterranean catering Dubai" |
| **Recommended primary keyword** | **Mediterranean Catering Dubai** |
| **Secondary & long-tail keywords** | Greek catering Dubai, Mediterranean wedding catering Dubai, Mediterranean corporate catering Dubai, seafood catering Dubai, mezze catering Dubai, Mediterranean buffet Dubai, healthy Mediterranean catering Dubai, Mediterranean private chef Dubai, Mediterranean villa dinner Dubai, Mediterranean catering Palm Jumeirah, Lebanese catering Dubai, Spanish tapas catering Dubai |
| **Semantic terms** | mezze, Greek salad, seafood, grilled fish, olive oil, fresh herbs, hummus, tabbouleh, falafel, chargrilled, seasonal produce, sharing platters, coastal menu |
| **Customer questions** | What dishes are in a Mediterranean catering menu? Is Mediterranean catering healthy? Do you offer Greek or Lebanese styles? Can you do seafood-forward Mediterranean? Is it halal? Can I mix Mediterranean and Arabic? How much per person? |
| **Search intent** | Commercial Investigation + Transactional |

#### BEFORE / AFTER

| Element | BEFORE | AFTER |
|---------|--------|-------|
| **Title** | Mediterranean Catering Dubai \| Seafood | **Mediterranean Catering Dubai \| Greek, Lebanese & Seafood \| myCHEF** |
| **Meta** | Mediterranean catering in Dubai — fresh seafood, Greek mezze, chargrilled mains, and healthy, olive-oil-led menus for villas, summer events, and corporate dining. | **Mediterranean catering Dubai with Greek mezze, Lebanese flavours, fresh seafood & chargrilled mains. Healthy, olive-oil-led menus for villas & events. Quote in ~15 mins.** |
| **H1** | Mediterranean Catering in Dubai | **Mediterranean Catering Dubai** |
| **CTA** | Request a Proposal | **Get My Mediterranean Catering Quote** |

| Field | Detail |
|-------|--------|
| **Title reason** | Current title over-indexes on "Seafood"; broaden to Greek/Lebanese while keeping seafood in meta. |
| **Meta reason** | Front-load keyword, name sub-styles, and keep healthy/villa proof points. |
| **H1 reason** | Exact match. |
| **Recommended H2/H3 structure** | H2: "Mediterranean Catering Menus" → H3 "Greek mezze & salads", H3 "Levantine grills", H3 "Seafood & coastal dishes". H2: "Healthy, Olive-Oil-Led Dining". H2: "Villas, Weddings & Corporate". H2: "Halal Mediterranean Options". H2: "Book Mediterranean Catering". |
| **Content missing / remove** | **Missing:** Greek vs Lebanese style distinction, seafood sustainability note, and price anchor. **Remove:** generic healthy claims without concrete Mediterranean dish proof. |
| **Keyword placement guidance** | "Mediterranean catering Dubai" in title/H1/first paragraph. Use "Greek catering Dubai" and "Lebanese catering Dubai" in H3s. Include "seafood" and "healthy" in body. |
| **Internal links IN** | From `/cuisines-dubai` anchor "Mediterranean catering Dubai"; from `/arabic-catering-dubai` anchor "Mediterranean & Arabic catering"; from `/healthy-catering-dubai` anchor "healthy Mediterranean catering". |
| **Internal links OUT** | To `/arabic-catering-dubai` ("Arabic catering Dubai"), `/italian-catering-dubai` ("Italian catering Dubai"), `/healthy-catering-dubai` ("healthy catering Dubai"), `/seafood-catering-dubai` if exists, `/cuisines-dubai`. |
| **CTA recommendations** | Primary: **Get My Mediterranean Catering Quote**. Secondary: **Chat on WhatsApp**. Prefilled WhatsApp: `Hi myCHEF Dubai, I'd like a Mediterranean catering quote in Dubai. Event: [type], Guests: [number], Date: [date], Style: [Greek/Lebanese/seafood/mixed]. (via mychef.ae/mediterranean-catering-dubai)` |
| **CRO changes** | 1. Visual of mezze/seafood spread. 2. "Fresh seafood & halal options" badge. 3. Cuisine-style tabs. 4. Add sample menu for a villa dinner. 5. TrustSignalStrip. |
| **Sources** | Internal metadata; SERP emphasis on Greek mezze, seafood, and healthy modifiers. |

---

### 8. `/italian-catering-dubai`

| Field | Detail |
|-------|--------|
| **URL** | `https://www.mychef.ae/italian-catering-dubai` |
| **Priority** | **High** |
| **Current apparent keyword** | "Italian catering Dubai" |
| **Recommended primary keyword** | **Italian Catering Dubai** |
| **Secondary & long-tail keywords** | Italian wedding catering Dubai, Italian party catering Dubai, pasta catering Dubai, pizza catering Dubai, live pasta station Dubai, live pizza station Dubai, risotto catering Dubai, Italian buffet Dubai, Italian private chef Dubai, halal Italian catering Dubai, Italian corporate catering Dubai, Italian catering Palm Jumeirah, antipasti catering Dubai |
| **Semantic terms** | handmade pasta, risotto, antipasti, arancini, bruschetta, live pasta station, wood-fired pizza, osso buco, tiramisu, panna cotta, regional Italian, sharing boards |
| **Customer questions** | Can you do a live pasta or pizza station? Is the meat halal? Do you make fresh pasta on-site? What Italian dishes work for large events? Can you do a full Italian wedding menu? Do you offer vegetarian Italian options? How much is Italian catering per person? |
| **Search intent** | Commercial Investigation + Transactional |

#### BEFORE / AFTER

| Element | BEFORE | AFTER |
|---------|--------|-------|
| **Title** | Italian Catering Dubai \| Pasta & Risotto | **Italian Catering Dubai \| Live Pasta, Pizza & Risotto \| myCHEF** |
| **Meta** | Italian catering in Dubai — handmade pasta, risotto, antipasti, and live pasta and pizza stations for weddings, villa dinners, and corporate events. Halal sourcing. | **Italian catering Dubai with handmade pasta, risotto, antipasti & live pasta/pizza stations. Weddings, villas & corporate. Halal sourcing. Quote in ~15 mins.** |
| **H1** | Italian Catering in Dubai | **Italian Catering Dubai** |
| **CTA** | Request a Proposal | **Get My Italian Catering Quote** |

| Field | Detail |
|-------|--------|
| **Title reason** | Add "live" and "pizza" which are high-CTR proof points; pasta/risotto remains. |
| **Meta reason** | Front-load keyword, list live stations, and keep halal sourcing trust line. |
| **H1 reason** | Exact match. |
| **Recommended H2/H3 structure** | H2: "Italian Catering Menus" → H3 "Handmade pasta & risotto", H3 "Live pasta & pizza stations", H3 "Antipasti & sharing boards", H3 "Dolci & dessert". H2: "Weddings, Villas & Corporate". H2: "Halal Italian Ingredients". H2: "Book Italian Catering". |
| **Content missing / remove** | **Missing:** live station visuals/expectations, halal meat sourcing detail, and price anchors. **Remove:** generic Italian descriptors not tied to catering. |
| **Keyword placement guidance** | "Italian catering Dubai" in title/H1/first paragraph. Use "live pasta station Dubai" and "pizza catering Dubai" in H3s. Include "halal" in body. |
| **Internal links IN** | From `/cuisines-dubai` anchor "Italian catering Dubai"; from `/private-chef-dubai` anchor "Italian private chef"; from `/wedding-catering-dubai` anchor "Italian wedding catering". |
| **Internal links OUT** | To `/mediterranean-catering-dubai` ("Mediterranean catering Dubai"), `/vegan-catering-dubai` ("vegan catering Dubai"), `/vegetarian-catering-dubai` ("vegetarian catering Dubai"), `/cuisines-dubai`. |
| **CTA recommendations** | Primary: **Get My Italian Catering Quote**. Secondary: **Chat on WhatsApp**. Prefilled WhatsApp: `Hi myCHEF Dubai, I'd like an Italian catering quote in Dubai. Event: [type], Guests: [number], Date: [date], Live station: [pasta/pizza/both]. (via mychef.ae/italian-catering-dubai)` |
| **CRO changes** | 1. Hero video/GIF of live pasta station. 2. "Live pasta & pizza stations" badge. 3. 3 menu cards (Wedding, Villa Dinner, Corporate). 4. Add chef profile teaser. 5. TrustSignalStrip. |
| **Sources** | Internal metadata; SERP emphasis on live pasta/pizza stations for Italian catering. |

---

### 9. `/asian-catering-dubai`

| Field | Detail |
|-------|--------|
| **URL** | `https://www.mychef.ae/asian-catering-dubai` |
| **Priority** | **High** |
| **Current apparent keyword** | "Asian catering Dubai" |
| **Recommended primary keyword** | **Asian Catering Dubai** |
| **Secondary & long-tail keywords** | Thai catering Dubai, Chinese catering Dubai, pan-Asian catering Dubai, live wok station Dubai, dim sum catering Dubai, sushi catering Dubai, Asian wedding catering Dubai, Asian corporate catering Dubai, Asian buffet Dubai, halal Asian catering Dubai, Asian private chef Dubai, Asian catering Palm Jumeirah, noodle bar catering Dubai |
| **Semantic terms** | Thai curry, Chinese dim sum, wok-fried, pan-Asian fusion, satay, dumplings, spring rolls, sashimi, ramen, bao, Thai basil, soy, sesame, umami |
| **Customer questions** | What Asian cuisines do you cater? Can you do a live wok or dim sum station? Is it halal? Can I mix Thai, Chinese and sushi in one event? Do you cater Asian weddings? How spicy can the menu be? Do you have vegetarian Asian options? |
| **Search intent** | Commercial Investigation + Transactional |

#### BEFORE / AFTER

| Element | BEFORE | AFTER |
|---------|--------|-------|
| **Title** | Asian Catering Dubai \| Thai, Chinese & Wok | **Asian Catering Dubai \| Thai, Chinese, Sushi & Wok \| myCHEF** |
| **Meta** | Asian catering in Dubai — Thai, Chinese, and pan-Asian fusion with live wok, dim sum, and sushi stations for weddings, villas, and corporate events. Halal sourcing. | **Asian catering Dubai: Thai, Chinese, pan-Asian fusion & sushi with live wok, dim sum & noodle stations. Weddings, villas & corporate. Quote in ~15 mins.** |
| **H1** | Asian Catering in Dubai | **Asian Catering Dubai** |
| **CTA** | Request a Proposal | **Get My Asian Catering Quote** |

| Field | Detail |
|-------|--------|
| **Title reason** | Add "sushi" to capture the high-intent Japanese sub-cluster and align with the sushi page cross-link. |
| **Meta reason** | Front-load keyword, enumerate stations, and keep halal sourcing. |
| **H1 reason** | Exact match. |
| **Recommended H2/H3 structure** | H2: "Asian Catering Styles" → H3 "Thai curries & salads", H3 "Chinese dim sum & wok", H3 "Pan-Asian fusion", H3 "Sushi & sashimi". H2: "Live Wok, Dim Sum & Noodle Stations". H2: "Weddings, Villas & Corporate". H2: "Halal Asian Ingredients". H2: "Book Asian Catering". |
| **Content missing / remove** | **Missing:** explicit sushi cross-link, spice-level options, and halal soy/sauce statement. **Remove:** broad "Asian" claims without naming cuisines. |
| **Keyword placement guidance** | "Asian catering Dubai" in title/H1/first paragraph. Use "Thai catering Dubai", "Chinese catering Dubai", "sushi catering Dubai", "live wok station Dubai" in H3s. |
| **Internal links IN** | From `/cuisines-dubai` anchor "Asian catering Dubai"; from `/sushi-catering-dubai` anchor "Asian catering including sushi"; from `/wedding-catering-dubai` anchor "Asian wedding catering". |
| **Internal links OUT** | To `/sushi-catering-dubai` ("sushi catering Dubai"), `/indian-catering-dubai` ("Indian catering Dubai"), `/halal-catering-dubai` ("halal catering Dubai"), `/cuisines-dubai`. |
| **CTA recommendations** | Primary: **Get My Asian Catering Quote**. Secondary: **Chat on WhatsApp**. Prefilled WhatsApp: `Hi myCHEF Dubai, I'd like an Asian catering quote in Dubai. Event: [type], Guests: [number], Date: [date], Cuisines: [Thai/Chinese/sushi/mixed]. (via mychef.ae/asian-catering-dubai)` |
| **CRO changes** | 1. Cuisine-style tabs. 2. "Live wok station" visual. 3. Spice-level selector mention. 4. 3 menu cards (Thai Night, Chinese Banquet, Pan-Asian Fusion). 5. TrustSignalStrip. |
| **Sources** | Internal metadata; SERP patterns for Asian catering emphasize Thai, Chinese, wok, and sushi. |

---

### 10. `/sushi-catering-dubai`

| Field | Detail |
|-------|--------|
| **URL** | `https://www.mychef.ae/sushi-catering-dubai` |
| **Priority** | **High** |
| **Current apparent keyword** | "sushi catering Dubai" |
| **Recommended primary keyword** | **Sushi Catering Dubai** |
| **Secondary & long-tail keywords** | live sushi chef Dubai, sushi catering yacht Dubai, sushi catering villa Dubai, sashimi platter Dubai, nigiri platter Dubai, maki rolls Dubai, Japanese catering Dubai, sushi corporate catering Dubai, sushi party Dubai, halal sushi Dubai, sushi chef at home Dubai, sushi catering Palm Jumeirah, omakase catering Dubai |
| **Semantic terms** | sashimi, nigiri, maki, temaki, omakase, wasabi, ginger, soy, fresh fish, live sushi chef, platter, yacht sushi, Japanese fine dining |
| **Customer questions** | Can you provide a live sushi chef? Is the fish fresh and halal? Do you cater sushi on yachts? Can you do omakase-style? How is sushi served at a party? Do you have vegetarian sushi? How much is sushi catering per person? |
| **Search intent** | Commercial Investigation + Transactional |

#### BEFORE / AFTER

| Element | BEFORE | AFTER |
|---------|--------|-------|
| **Title** | Sushi Catering Dubai \| Live Sushi Chef | **Sushi Catering Dubai \| Live Sushi Chef & Platters \| myCHEF** |
| **Meta** | Sushi catering in Dubai with sashimi and nigiri platters, signature maki, and a live sushi chef for villas, yachts, and corporate events. Request your custom quote. | **Sushi catering Dubai with live sushi chef, sashimi, nigiri & signature maki. Villas, yachts & corporate. Fresh, halal-sourced. Quote in ~15 mins.** |
| **H1** | Sushi Catering in Dubai | **Sushi Catering Dubai** |
| **CTA** | Request a Proposal | **Get My Sushi Catering Quote** |

| Field | Detail |
|-------|--------|
| **Title reason** | Already strong with "live sushi chef"; add "platters" to capture platter queries and brand pipe. |
| **Meta reason** | Lead with keyword, list formats, and add halal sourcing trust line. |
| **H1 reason** | Exact match. |
| **Recommended H2/H3 structure** | H2: "Sushi Catering Formats" → H3 "Live sushi chef station", H3 "Sashimi & nigiri platters", H3 "Signature maki & temaki", H3 "Omakase experience". H2: "Yacht, Villa & Corporate". H2: "Fresh & Halal-Sourced Fish". H2: "Vegetarian & Dietary Sushi". H2: "Book Sushi Catering". |
| **Content missing / remove** | **Missing:** omakase mention, halal sourcing explanation, and yacht-specific sushi setup. **Remove:** vague "signature maki" without examples. |
| **Keyword placement guidance** | "Sushi catering Dubai" in title/H1/first paragraph. Use "live sushi chef Dubai" and "sashimi platter Dubai" in H3s. Include "halal sushi" in body. |
| **Internal links IN** | From `/cuisines-dubai` anchor "sushi catering Dubai"; from `/yachts` anchor "yacht sushi catering"; from `/asian-catering-dubai` anchor "sushi & Asian catering". |
| **Internal links OUT** | To `/asian-catering-dubai` ("Asian catering Dubai"), `/yachts` ("yacht catering Dubai"), `/halal-catering-dubai` ("halal catering Dubai"), `/private-chef-prices-dubai` ("catering prices Dubai"). |
| **CTA recommendations** | Primary: **Get My Sushi Catering Quote**. Secondary: **Chat on WhatsApp**. Prefilled WhatsApp: `Hi myCHEF Dubai, I'd like a sushi catering quote in Dubai. Event: [type], Guests: [number], Date: [date], Format: [live chef/platters/omakase], Venue: [villa/yacht/office]. (via mychef.ae/sushi-catering-dubai)` |
| **CRO changes** | 1. Hero visual of live sushi chef. 2. "Live sushi chef available" badge. 3. Yacht-specific menu card. 4. Add freshness/halal trust line. 5. TrustSignalStrip. |
| **Sources** | Internal metadata; SERP emphasis on live sushi chef, yacht sushi, and platters. |

---

### 11. `/healthy-catering-dubai`

| Field | Detail |
|-------|--------|
| **URL** | `https://www.mychef.ae/healthy-catering-dubai` |
| **Priority** | **High** |
| **Current apparent keyword** | "healthy catering Dubai" |
| **Recommended primary keyword** | **Healthy Catering Dubai** |
| **Secondary & long-tail keywords** | healthy corporate catering Dubai, wellness catering Dubai, nutritionist catering Dubai, low-carb catering Dubai, keto catering Dubai, balanced menu catering Dubai, salad bar catering Dubai, fitness catering Dubai, healthy buffet Dubai, healthy private chef Dubai, post-workout event catering Dubai, healthy catering Palm Jumeirah |
| **Semantic terms** | balanced macros, lean protein, whole grains, seasonal vegetables, low sodium, olive oil, grilled not fried, superfoods, nutritionist-designed, calorie-conscious, post-workout, wellness |
| **Customer questions** | What makes your catering healthy? Do you provide macros or calorie counts? Can you do keto or low-carb? Is healthy catering more expensive? Do you cater wellness retreats? Can you do corporate wellness lunches? Is the food still flavourful? |
| **Search intent** | Commercial Investigation + Transactional |

#### BEFORE / AFTER

| Element | BEFORE | AFTER |
|---------|--------|-------|
| **Title** | Healthy Catering Dubai \| Wellness Menus | **Healthy Catering Dubai \| Corporate Wellness & Nutritionist-Led \| myCHEF** |
| **Meta** | Healthy catering in Dubai with nutrition-focused, balanced menus, low-carb and keto options, salad bars, and corporate wellness lunches. Request your custom quote today. | **Healthy catering Dubai with nutritionist-led, balanced menus, low-carb, keto & salad bars. Corporate wellness lunches & events. Quote in ~15 mins.** |
| **H1** | Healthy Catering in Dubai | **Healthy Catering Dubai** |
| **CTA** | Request a Proposal | **Get My Healthy Catering Quote** |

| Field | Detail |
|-------|--------|
| **Title reason** | Add "corporate wellness" and "nutritionist-led" to differentiate from generic healthy claims and capture B2B wellness queries. |
| **Meta reason** | Front-load keyword, add nutritionist-led proof, list diet formats. |
| **H1 reason** | Exact match. |
| **Recommended H2/H3 structure** | H2: "What Healthy Catering Means". H2: "Menu Styles" → H3 "Balanced & macro-friendly", H3 "Low-carb & keto", H3 "Salad bars & grain bowls", H3 "Corporate wellness lunches". H2: "Nutritionist-Led Menu Design". H2: "Fitness, Retreats & Corporate". H2: "Book Healthy Catering". |
| **Content missing / remove** | **Missing:** nutritionist credential statement, macro/calorie transparency offer, and link to `/wellness-meal-prep-dubai`. **Remove:** generic wellness adjectives without proof. |
| **Keyword placement guidance** | "Healthy catering Dubai" in title/H1/first paragraph. Use "healthy corporate catering Dubai" and "nutritionist catering Dubai" in H2/H3. Include "low-carb" and "keto". |
| **Internal links IN** | From `/cuisines-dubai` anchor "healthy catering Dubai"; from `/corporate` anchor "healthy corporate catering"; from `/wellness-meal-prep-dubai` anchor "healthy catering". |
| **Internal links OUT** | To `/wellness-meal-prep-dubai` ("wellness meal prep Dubai"), `/keto-catering-dubai` ("keto catering Dubai"), `/vegan-catering-dubai` ("vegan catering Dubai"), `/vegetarian-catering-dubai` ("vegetarian catering Dubai"), `/cuisines-dubai`. |
| **CTA recommendations** | Primary: **Get My Healthy Catering Quote**. Secondary: **Chat on WhatsApp**. Prefilled WhatsApp: `Hi myCHEF Dubai, I'd like a healthy catering quote in Dubai. Event: [type], Guests: [number], Date: [date], Goals: [low-carb/keto/balanced/wellness]. (via mychef.ae/healthy-catering-dubai)` |
| **CRO changes** | 1. "Nutritionist-led" badge. 2. Macro-friendly menu sample. 3. Corporate wellness case-study teaser. 4. Link to wellness meal prep. 5. TrustSignalStrip. |
| **Sources** | Internal metadata; SERP emphasis on wellness, nutritionist, and corporate healthy catering. |

---

### 12. `/gluten-free-catering-dubai`

| Field | Detail |
|-------|--------|
| **URL** | `https://www.mychef.ae/gluten-free-catering-dubai` |
| **Priority** | **Medium** |
| **Current apparent keyword** | "gluten-free catering Dubai" |
| **Recommended primary keyword** | **Gluten-Free Catering Dubai** |
| **Secondary & long-tail keywords** | coeliac-safe catering Dubai, celiac catering Dubai, gluten-free wedding catering Dubai, gluten-free party catering Dubai, gluten-free buffet Dubai, gluten-free canapés Dubai, wheat-free catering Dubai, gluten-free private chef Dubai, gluten-free corporate catering Dubai, gluten-free Arabic catering Dubai, gluten-free Indian catering Dubai |
| **Semantic terms** | coeliac-safe, no wheat, no barley, no rye, certified gluten-free ingredients, separate prep, cross-contamination controls, celiac-friendly, naturally gluten-free grains, transparent labels |
| **Customer questions** | Is your gluten-free catering safe for coeliacs? Do you have separate prep areas? Can you guarantee no cross-contamination? What cuisines are naturally gluten-free? Can you do gluten-free canapés? Is the menu also dairy-free? |
| **Search intent** | Commercial Investigation + Transactional (high trust) |

#### BEFORE / AFTER

| Element | BEFORE | AFTER |
|---------|--------|-------|
| **Title** | Gluten-Free Catering Dubai \| Coeliac-Safe | **Gluten-Free Catering Dubai \| Coeliac-Safe Events \| myCHEF** |
| **Meta** | Gluten-free catering in Dubai for events, villas and offices. Coeliac-safe menus, transparent ingredients and full-service execution. Request a quote today. | **Gluten-free catering Dubai for events, villas & offices. Coeliac-safe menus, separate prep & transparent ingredients. Quote in ~15 mins.** |
| **H1** | Gluten-Free Catering in Dubai | **Gluten-Free Catering Dubai** |
| **CTA** | Request a Proposal | **Get My Gluten-Free Catering Quote** |

| Field | Detail |
|-------|--------|
| **Title reason** | Keep "Coeliac-Safe" as a trust modifier; add brand pipe. |
| **Meta reason** | Front-load keyword and add "separate prep" trust signal. |
| **H1 reason** | Exact match. |
| **Recommended H2/H3 structure** | H2: "Coeliac-Safe Catering Standards". H2: "Gluten-Free Menu Styles" → H3 "Canapés", H3 "Buffet", H3 "Plated dinner". H2: "Cuisines That Work Gluten-Free" (Arabic, Indian, Mediterranean). H2: "Cross-Contamination Controls". H2: "Book Gluten-Free Catering". |
| **Content missing / remove** | **Missing:** detailed cross-contamination protocol, coeliac vs gluten-free distinction, and sample menu. **Remove:** vague "transparent ingredients" without examples. |
| **Keyword placement guidance** | "Gluten-free catering Dubai" in title/H1/first paragraph. Use "coeliac-safe catering Dubai" in H2. Include "separate prep" and "cross-contamination" in body. |
| **Internal links IN** | From `/cuisines-dubai` anchor "gluten-free catering Dubai"; from `/allergy-safe-catering-dubai` anchor "gluten-free catering"; from `/healthy-catering-dubai` anchor "gluten-free healthy catering". |
| **Internal links OUT** | To `/allergy-safe-catering-dubai` ("allergy-safe catering Dubai"), `/dairy-free-catering-dubai` ("dairy-free catering Dubai"), `/nut-free-catering-dubai` ("nut-free catering Dubai"), `/arabic-catering-dubai` ("Arabic catering Dubai"), `/cuisines-dubai`. |
| **CTA recommendations** | Primary: **Get My Gluten-Free Catering Quote**. Secondary: **Chat on WhatsApp**. Prefilled WhatsApp: `Hi myCHEF Dubai, I'd like a gluten-free catering quote in Dubai. Event: [type], Guests: [number], Date: [date], Coeliac-safe: [yes/no]. (via mychef.ae/gluten-free-catering-dubai)` |
| **CRO changes** | 1. "Coeliac-safe" badge. 2. Cross-contamination protocol box. 3. Sample gluten-free menu card. 4. FAQ for coeliacs. 5. TrustSignalStrip. |
| **Sources** | Internal metadata; medical/allergy-catering best-practice language. |

---

### 13. `/dairy-free-catering-dubai`

| Field | Detail |
|-------|--------|
| **URL** | `https://www.mychef.ae/dairy-free-catering-dubai` |
| **Priority** | **Medium** |
| **Current apparent keyword** | "dairy-free catering Dubai" / "lactose-free catering Dubai" |
| **Recommended primary keyword** | **Dairy-Free Catering Dubai** |
| **Secondary & long-tail keywords** | lactose-free catering Dubai, dairy-free wedding catering Dubai, dairy-free party catering Dubai, vegan dairy-free catering Dubai, dairy-free buffet Dubai, dairy-free desserts Dubai, dairy-free canapés Dubai, dairy-free private chef Dubai, dairy-free corporate catering Dubai, nut-free dairy-free catering Dubai, dairy-free Indian catering Dubai |
| **Semantic terms** | lactose-free, no milk, no butter, no cream, plant-based alternatives, coconut cream, cashew cheese, oat milk, dairy-free desserts, allergen-aware, vegan overlap |
| **Customer questions** | Is your dairy-free catering also vegan? Can you make creamy sauces without dairy? What desserts are dairy-free? Do you check labels for hidden dairy? Can you do a dairy-free wedding cake? Is there cross-contamination risk? |
| **Search intent** | Commercial Investigation + Transactional |

#### BEFORE / AFTER

| Element | BEFORE | AFTER |
|---------|--------|-------|
| **Title** | Dairy-Free Catering Dubai \| Lactose-Free | **Dairy-Free Catering Dubai \| Lactose-Free Menus \| myCHEF** |
| **Meta** | Dairy-free and lactose-free catering in Dubai for weddings, villas, offices and parties. Creamy textures without dairy, full-service execution. Request a quote. | **Dairy-free catering Dubai for weddings, villas, offices & parties. Lactose-free menus, creamy dairy alternatives & full setup. Quote in ~15 mins.** |
| **H1** | Dairy-Free Catering in Dubai | **Dairy-Free Catering Dubai** |
| **CTA** | Request a Proposal | **Get My Dairy-Free Catering Quote** |

| Field | Detail |
|-------|--------|
| **Title reason** | Keep both dairy-free and lactose-free signals; add brand pipe. |
| **Meta reason** | Front-load keyword and clarify lactose-free coverage; keep "creamy alternatives" proof. |
| **H1 reason** | Exact match. |
| **Recommended H2/H3 structure** | H2: "Dairy-Free & Lactose-Free Standards". H2: "Menu Styles" → H3 "Canapés", H3 "Mains without dairy", H3 "Dairy-free desserts". H2: "Cuisines That Translate Well" (Mediterranean, Asian, Indian). H2: "Allergen Controls". H2: "Book Dairy-Free Catering". |
| **Content missing / remove** | **Missing:** dairy-free dessert examples, lactose vs dairy-free clarification, and ingredient-labeling process. **Remove:** repetitive "full-service execution" without specifics. |
| **Keyword placement guidance** | "Dairy-free catering Dubai" in title/H1/first paragraph. Use "lactose-free catering Dubai" in H2. Include "dairy-free desserts" and "allergen-aware" in body. |
| **Internal links IN** | From `/cuisines-dubai` anchor "dairy-free catering Dubai"; from `/vegan-catering-dubai` anchor "dairy-free vegan catering"; from `/allergy-safe-catering-dubai` anchor "dairy-free catering". |
| **Internal links OUT** | To `/vegan-catering-dubai` ("vegan catering Dubai"), `/gluten-free-catering-dubai` ("gluten-free catering Dubai"), `/nut-free-catering-dubai` ("nut-free catering Dubai"), `/allergy-safe-catering-dubai` ("allergy-safe catering Dubai"), `/cuisines-dubai`. |
| **CTA recommendations** | Primary: **Get My Dairy-Free Catering Quote**. Secondary: **Chat on WhatsApp**. Prefilled WhatsApp: `Hi myCHEF Dubai, I'd like a dairy-free/lactose-free catering quote in Dubai. Event: [type], Guests: [number], Date: [date], Also vegan: [yes/no]. (via mychef.ae/dairy-free-catering-dubai)` |
| **CRO changes** | 1. "Dairy-free & lactose-free" badge. 2. Dairy-free dessert menu card. 3. Ingredient-label trust line. 4. FAQ on hidden dairy. 5. TrustSignalStrip. |
| **Sources** | Internal metadata; allergy-catering best-practice patterns. |

---

### 14. `/nut-free-catering-dubai`

| Field | Detail |
|-------|--------|
| **URL** | `https://www.mychef.ae/nut-free-catering-dubai` |
| **Priority** | **Medium** |
| **Current apparent keyword** | "nut-free menus Dubai" / "nut-free private dining Dubai" |
| **Recommended primary keyword** | **Nut-Free Catering Dubai** |
| **Secondary & long-tail keywords** | nut-free private dining Dubai, tree-nut-free catering Dubai, peanut-free catering Dubai, nut-free wedding catering Dubai, nut-free party catering Dubai, nut-free canapés Dubai, allergy-safe catering Dubai, nut-free buffet Dubai, nut-free kids catering Dubai, nut-free corporate catering Dubai, nut-free dessert Dubai |
| **Semantic terms** | peanut-free, tree-nut-free, allergen-aware, EpiPen-friendly, no cross-contact, labeled menus, school-safe, nursery-safe, anaphylaxis-aware, separate prep |
| **Customer questions** | Is your kitchen nut-free? Do you check all ingredients for traces? Can you guarantee no cross-contact? Is this safe for anaphylaxis? Can you do nut-free canapés and desserts? Do you cater nut-free school events? |
| **Search intent** | Commercial Investigation + Transactional (very high trust) |

#### BEFORE / AFTER

| Element | BEFORE | AFTER |
|---------|--------|-------|
| **Title** | Nut-Free Private Dining & Menus Dubai | **Nut-Free Catering Dubai \| Allergy-Safe Events \| myCHEF** |
| **Meta** | Nut-free menus designed for private events and intimate dining in Dubai. myCHEF coordinates allergy-safe chef experiences — tell us your requirements. | **Nut-free catering Dubai for events, weddings & private dining. Peanut-free & tree-nut-free menus, allergy-safe prep & labeled dishes. Quote in ~15 mins.** |
| **H1** | Nut-Free Catering in Dubai | **Nut-Free Catering Dubai** |
| **CTA** | Request a Proposal | **Get My Nut-Free Catering Quote** |

| Field | Detail |
|-------|--------|
| **Title reason** | Current title targets "private dining" not "catering" and splits focus. Move to "Nut-Free Catering Dubai" to match URL and search demand, with allergy-safe modifier. |
| **Meta reason** | Front-load keyword, specify peanut/tree-nut, and highlight labeled dishes/allergy-safe prep. |
| **H1 reason** | Exact match. |
| **Recommended H2/H3 structure** | H2: "Nut-Free & Allergy-Safe Standards". H2: "Peanut-Free vs Tree-Nut-Free". H2: "Menu Styles" → H3 "Canapés", H3 "Mains", H3 "Desserts". H2: "Schools, Weddings & Private Dining". H2: "Cross-Contact Controls". H2: "Book Nut-Free Catering". |
| **Content missing / remove** | **Missing:** explicit peanut vs tree-nut distinction, anaphylaxis safety statement, labeled-dishes process, and school/nursery use case. **Remove:** vague "tell us your requirements" language. |
| **Keyword placement guidance** | "Nut-free catering Dubai" in title/H1/first paragraph. Use "allergy-safe catering Dubai" and "peanut-free catering Dubai" in H2/H3. Include "cross-contact" and "labeled dishes". |
| **Internal links IN** | From `/cuisines-dubai` anchor "nut-free catering Dubai"; from `/allergy-safe-catering-dubai` anchor "nut-free catering"; from `/kids-nutrition-chef-dubai` if exists anchor "nut-free kids catering". |
| **Internal links OUT** | To `/allergy-safe-catering-dubai` ("allergy-safe catering Dubai"), `/gluten-free-catering-dubai` ("gluten-free catering Dubai"), `/dairy-free-catering-dubai` ("dairy-free catering Dubai"), `/cuisines-dubai`. |
| **CTA recommendations** | Primary: **Get My Nut-Free Catering Quote**. Secondary: **Chat on WhatsApp**. Prefilled WhatsApp: `Hi myCHEF Dubai, I'd like a nut-free catering quote in Dubai. Event: [type], Guests: [number], Date: [date], Allergen: [peanut/tree nut/both], Severity: [intolerance/anaphylaxis]. (via mychef.ae/nut-free-catering-dubai)` |
| **CRO changes** | 1. "Allergy-safe" badge. 2. Cross-contact protocol box. 3. School-safe menu card. 4. FAQ for anaphylaxis. 5. TrustSignalStrip. |
| **Sources** | Internal metadata; food-allergy safety best-practice language. |

---

### 15. `/keto-catering-dubai`

| Field | Detail |
|-------|--------|
| **URL** | `https://www.mychef.ae/keto-catering-dubai` |
| **Priority** | **Medium** |
| **Current apparent keyword** | "keto catering Dubai" / "low-carb catering Dubai" |
| **Recommended primary keyword** | **Keto Catering Dubai** |
| **Secondary & long-tail keywords** | low-carb catering Dubai, high-protein catering Dubai, keto wedding catering Dubai, keto party catering Dubai, keto corporate catering Dubai, keto buffet Dubai, keto canapés Dubai, keto private chef Dubai, sugar-free keto catering Dubai, paleo catering Dubai, keto meal prep Dubai, keto healthy catering Dubai |
| **Semantic terms** | low-carb, high-fat, moderate protein, ketogenic, no added sugar, healthy fats, avocado, nuts, olive oil, grilled proteins, cauliflower rice, zucchini noodles, macros |
| **Customer questions** | Do you offer keto catering? How many carbs per dish? Can you provide macros? Is keto catering also sugar-free? Can I get a keto buffet? Do you cater keto weddings? What cuisines are easiest keto? |
| **Search intent** | Commercial Investigation + Transactional |

#### BEFORE / AFTER

| Element | BEFORE | AFTER |
|---------|--------|-------|
| **Title** | Keto & Low-Carb Catering Dubai \| High-Protein | **Keto Catering Dubai \| Low-Carb, High-Protein Menus \| myCHEF** |
| **Meta** | Keto and low-carb catering in Dubai for events, villas, offices and wellness retreats. High-protein menus, healthy fats and zero compromise on flavour. | **Keto catering Dubai for events, villas, offices & wellness retreats. Low-carb, high-protein menus with healthy fats. Macros on request. Quote in ~15 mins.** |
| **H1** | Keto & Low-Carb Catering in Dubai | **Keto Catering Dubai** |
| **CTA** | Request a Proposal | **Get My Keto Catering Quote** |

| Field | Detail |
|-------|--------|
| **Title reason** | Lead with "Keto Catering Dubai" (highest-volume term) and keep low-carb/high-protein modifiers. |
| **Meta reason** | Front-load keyword, list use cases, and add "macros on request" trust/proof. |
| **H1 reason** | Exact match; add sub-headline "Low-carb, high-protein catering in Dubai". |
| **Recommended H2/H3 structure** | H2: "Keto & Low-Carb Menu Principles". H2: "Menu Styles" → H3 "Keto canapés", H3 "Keto buffet", H3 "Plated keto dinner". H2: "Macros & Carb Counts on Request". H2: "Events, Villas & Wellness Retreats". H2: "Book Keto Catering". |
| **Content missing / remove** | **Missing:** macro/carb transparency offer, sample keto menu, and link to `/wellness-meal-prep-dubai`. **Remove:** vague "zero compromise on flavour" without concrete menu examples. |
| **Keyword placement guidance** | "Keto catering Dubai" in title/H1/first paragraph. Use "low-carb catering Dubai" and "high-protein catering Dubai" in H2. Include "macros" and "healthy fats". |
| **Internal links IN** | From `/cuisines-dubai` anchor "keto catering Dubai"; from `/healthy-catering-dubai` anchor "keto healthy catering"; from `/wellness-meal-prep-dubai` anchor "keto meal prep". |
| **Internal links OUT** | To `/wellness-meal-prep-dubai` ("wellness meal prep Dubai"), `/healthy-catering-dubai` ("healthy catering Dubai"), `/sugar-free-catering-dubai` ("sugar-free catering Dubai"), `/cuisines-dubai`. |
| **CTA recommendations** | Primary: **Get My Keto Catering Quote**. Secondary: **Chat on WhatsApp**. Prefilled WhatsApp: `Hi myCHEF Dubai, I'd like a keto/low-carb catering quote in Dubai. Event: [type], Guests: [number], Date: [date], Macro info needed: [yes/no]. (via mychef.ae/keto-catering-dubai)` |
| **CRO changes** | 1. "Low-carb, high-protein" badge. 2. Sample keto menu card with carb count. 3. Macros-on-request callout. 4. Wellness retreat use-case. 5. TrustSignalStrip. |
| **Sources** | Internal metadata; wellness/keto catering SERP patterns. |

---

### 16. `/jain-catering-dubai`

| Field | Detail |
|-------|--------|
| **URL** | `https://www.mychef.ae/jain-catering-dubai` |
| **Priority** | **Medium** |
| **Current apparent keyword** | "Jain catering Dubai" |
| **Recommended primary keyword** | **Jain Catering Dubai** |
| **Secondary & long-tail keywords** | Jain wedding catering Dubai, Jain party catering Dubai, no onion no garlic catering Dubai, sattvic catering Dubai, Jain vegetarian catering Dubai, Jain buffet Dubai, Jain thali Dubai, Jain event catering Dubai, Jain catering Palm Jumeirah, Jain corporate catering Dubai, Jain festival catering Dubai, Swaminarayan catering Dubai |
| **Semantic terms** | no onion, no garlic, no root vegetables, lacto-vegetarian, sattvic, thali, festival catering, religious dietary laws, separate utensils, pure veg, Jain community |
| **Customer questions** | Do you understand Jain dietary rules? Is there no onion, garlic, potato or carrot? Do you use separate utensils? Can you cater a Jain wedding? Do you offer Jain thalis? Is the food prepared in a Jain-friendly kitchen? |
| **Search intent** | Commercial Investigation + Transactional (high trust/community specificity) |

#### BEFORE / AFTER

| Element | BEFORE | AFTER |
|---------|--------|-------|
| **Title** | Jain Catering Dubai \| No-Onion/Garlic | **Jain Catering Dubai \| No-Onion/Garlic Weddings & Events \| myCHEF** |
| **Meta** | Jain catering in Dubai for weddings, festivals and family events. Lacto-vegetarian menus prepared without onion, garlic, root vegetables or eggs. | **Jain catering Dubai for weddings, festivals & family events. No onion, garlic, root vegetables or eggs. Separate-prep option. Quote in ~15 mins.** |
| **H1** | Jain Catering in Dubai | **Jain Catering Dubai** |
| **CTA** | Request a Proposal | **Get My Jain Catering Quote** |

| Field | Detail |
|-------|--------|
| **Title reason** | Keep the strong no-onion/garlic signal; add "weddings & events" for intent breadth and brand pipe. |
| **Meta reason** | Front-load keyword, list restrictions, and add "separate-prep option" trust line. |
| **H1 reason** | Exact match. |
| **Recommended H2/H3 structure** | H2: "Jain Dietary Standards". H2: "Jain Menu Styles" → H3 "Jain thali", H3 "Jain buffet", H3 "Jain canapés". H2: "Weddings, Festivals & Family Events". H2: "Separate Prep & Utensils". H2: "Book Jain Catering". |
| **Content missing / remove** | **Missing:** explicit root-vegetable list, separate-prep process, festival use cases (Paryushan, Diwali), and community trust signals. **Remove:** generic vegetarian claims not specific to Jain. |
| **Keyword placement guidance** | "Jain catering Dubai" in title/H1/first paragraph. Use "no onion no garlic catering Dubai" and "Jain wedding catering Dubai" in H2/H3. Include "root vegetables" and "separate prep". |
| **Internal links IN** | From `/cuisines-dubai` anchor "Jain catering Dubai"; from `/indian-catering-dubai` anchor "Jain Indian catering"; from `/vegetarian-catering-dubai` anchor "Jain vegetarian catering"; from `/diwali-catering-dubai` if exists. |
| **Internal links OUT** | To `/indian-catering-dubai` ("Indian catering Dubai"), `/vegetarian-catering-dubai` ("vegetarian catering Dubai"), `/diwali-catering-dubai` if exists, `/cuisines-dubai`. |
| **CTA recommendations** | Primary: **Get My Jain Catering Quote**. Secondary: **Chat on WhatsApp**. Prefilled WhatsApp: `Hi myCHEF Dubai, I'd like a Jain catering quote in Dubai. Event: [type], Guests: [number], Date: [date], Restrictions: [no onion/garlic/root veg/eggs], Separate prep: [yes/no]. (via mychef.ae/jain-catering-dubai)` |
| **CRO changes** | 1. "No onion, no garlic, no root veg" badge. 2. Jain thali menu card. 3. Separate-prep callout. 4. Festival/event use-case icons. 5. TrustSignalStrip. |
| **Sources** | Internal metadata; community-specific dietary catering patterns. |

---

### 17. `/pescatarian-catering-dubai`

| Field | Detail |
|-------|--------|
| **URL** | `https://www.mychef.ae/pescatarian-catering-dubai` |
| **Priority** | **Medium** |
| **Current apparent keyword** | "pescatarian catering Dubai" |
| **Recommended primary keyword** | **Pescatarian Catering Dubai** |
| **Secondary & long-tail keywords** | seafood catering Dubai, pescatarian wedding catering Dubai, pescatarian party catering Dubai, pescatarian buffet Dubai, fish catering Dubai, sustainable seafood catering Dubai, pescatarian private chef Dubai, Mediterranean pescatarian catering Dubai, pescatarian corporate catering Dubai, grilled fish catering Dubai |
| **Semantic terms** | seafood-forward, sustainably sourced, grilled fish, shellfish, salmon, seabass, prawns, calamari, ceviche, poke, coastal menu, dairy-free options, omega-3 rich |
| **Customer questions** | What is pescatarian catering? Do you use sustainable seafood? Can I get a fully seafood menu? Is it also dairy-free? Can you cater a pescatarian wedding? Do you offer grilled fish stations? How much per person? |
| **Search intent** | Commercial Investigation + Transactional |

#### BEFORE / AFTER

| Element | BEFORE | AFTER |
|---------|--------|-------|
| **Title** | Pescatarian Catering Dubai \| Seafood Menus | **Pescatarian Catering Dubai \| Seafood-Forward Events \| myCHEF** |
| **Meta** | Pescatarian catering in Dubai for events, villas and offices. Seafood-forward menus with seasonal vegetables, dairy-free options and full-service execution. Request a quote today. | **Pescatarian catering Dubai for events, villas & offices. Seafood-forward menus, seasonal vegetables & dairy-free options. Quote in ~15 mins.** |
| **H1** | Pescatarian Catering in Dubai | **Pescatarian Catering Dubai** |
| **CTA** | Request a Proposal | **Get My Pescatarian Catering Quote** |

| Field | Detail |
|-------|--------|
| **Title reason** | Keep seafood-forward signal; clarify event use case. |
| **Meta reason** | Front-load keyword and list proof points; add reply-time hook. |
| **H1 reason** | Exact match. |
| **Recommended H2/H3 structure** | H2: "What Pescatarian Catering Includes". H2: "Seafood Menu Styles" → H3 "Grilled fish station", H3 "Seafood buffet", H3 "Pescatarian canapés". H2: "Sustainable Sourcing". H2: "Weddings, Villas & Corporate". H2: "Book Pescatarian Catering". |
| **Content missing / remove** | **Missing:** sustainable sourcing statement, specific fish/seafood examples, and link to `/mediterranean-catering-dubai`. **Remove:** generic "full-service execution" filler. |
| **Keyword placement guidance** | "Pescatarian catering Dubai" in title/H1/first paragraph. Use "seafood catering Dubai" and "sustainable seafood catering Dubai" in H2/H3. |
| **Internal links IN** | From `/cuisines-dubai` anchor "pescatarian catering Dubai"; from `/mediterranean-catering-dubai` anchor "seafood & pescatarian catering"; from `/yachts` anchor "yacht seafood catering". |
| **Internal links OUT** | To `/mediterranean-catering-dubai` ("Mediterranean catering Dubai"), `/sushi-catering-dubai` ("sushi catering Dubai"), `/healthy-catering-dubai` ("healthy catering Dubai"), `/cuisines-dubai`. |
| **CTA recommendations** | Primary: **Get My Pescatarian Catering Quote**. Secondary: **Chat on WhatsApp**. Prefilled WhatsApp: `Hi myCHEF Dubai, I'd like a pescatarian/seafood catering quote in Dubai. Event: [type], Guests: [number], Date: [date], Style: [grilled fish/seafood buffet/mixed]. (via mychef.ae/pescatarian-catering-dubai)` |
| **CRO changes** | 1. "Seafood-forward" badge. 2. Sustainable sourcing trust line. 3. Grilled fish station visual. 4. 3 menu cards (Villa Dinner, Wedding, Corporate). 5. TrustSignalStrip. |
| **Sources** | Internal metadata; seafood/pescatarian catering SERP patterns. |

---

### 18. `/sugar-free-catering-dubai`

| Field | Detail |
|-------|--------|
| **URL** | `https://www.mychef.ae/sugar-free-catering-dubai` |
| **Priority** | **Medium** |
| **Current apparent keyword** | "sugar-free catering Dubai" / "diabetic-friendly catering Dubai" |
| **Recommended primary keyword** | **Sugar-Free Catering Dubai** |
| **Secondary & long-tail keywords** | diabetic-friendly catering Dubai, no-added-sugar catering Dubai, sugar-free wedding catering Dubai, sugar-free party catering Dubai, sugar-free desserts Dubai, low-GI catering Dubai, keto sugar-free catering Dubai, sugar-free buffet Dubai, sugar-free corporate catering Dubai, sugar-free canapés Dubai, naturally sweetened catering Dubai |
| **Semantic terms** | no added sugar, naturally sweetened, low glycaemic index, diabetic-friendly, stevia, monk fruit, date-sweetened, sugar-free desserts, balanced macros, wellness |
| **Customer questions** | Is your sugar-free catering diabetic-friendly? What sweeteners do you use? Can you make sugar-free desserts? Is it also keto? Can you provide nutritional info? Do you cater sugar-free corporate events? Will the food still taste good? |
| **Search intent** | Commercial Investigation + Transactional |

#### BEFORE / AFTER

| Element | BEFORE | AFTER |
|---------|--------|-------|
| **Title** | Sugar-Free Catering Dubai \| Diabetic-Friendly | **Sugar-Free Catering Dubai \| Diabetic-Friendly Menus \| myCHEF** |
| **Meta** | Sugar-free and diabetic-friendly catering in Dubai for offices, villas and wellness events. Naturally sweetened dishes, low-GI menus and full setup. Request a quote. | **Sugar-free catering Dubai for offices, villas & wellness events. Diabetic-friendly, naturally sweetened dishes & low-GI menus. Quote in ~15 mins.** |
| **H1** | Sugar-Free Catering in Dubai | **Sugar-Free Catering Dubai** |
| **CTA** | Request a Proposal | **Get My Sugar-Free Catering Quote** |

| Field | Detail |
|-------|--------|
| **Title reason** | Keep diabetic-friendly modifier; align with primary keyword and brand pipe. |
| **Meta reason** | Front-load keyword, list use cases, and add naturally sweetened/low-GI proof. |
| **H1 reason** | Exact match. |
| **Recommended H2/H3 structure** | H2: "Sugar-Free & Diabetic-Friendly Standards". H2: "Naturally Sweetened Desserts". H2: "Menu Styles" → H3 "Low-GI buffet", H3 "Sugar-free canapés", H3 "Diabetic-friendly plated dinner". H2: "Offices, Villas & Wellness Events". H2: "Book Sugar-Free Catering". |
| **Content missing / remove** | **Missing:** sweetener disclosure, low-GI explanation, sugar-free dessert showcase, and link to `/keto-catering-dubai`. **Remove:** generic "full setup" copy. |
| **Keyword placement guidance** | "Sugar-free catering Dubai" in title/H1/first paragraph. Use "diabetic-friendly catering Dubai" and "low-GI catering Dubai" in H2/H3. Include "naturally sweetened" and "no added sugar". |
| **Internal links IN** | From `/cuisines-dubai` anchor "sugar-free catering Dubai"; from `/keto-catering-dubai` anchor "sugar-free keto catering"; from `/healthy-catering-dubai` anchor "sugar-free healthy catering". |
| **Internal links OUT** | To `/keto-catering-dubai` ("keto catering Dubai"), `/healthy-catering-dubai` ("healthy catering Dubai"), `/wellness-meal-prep-dubai` ("wellness meal prep Dubai"), `/cuisines-dubai`. |
| **CTA recommendations** | Primary: **Get My Sugar-Free Catering Quote**. Secondary: **Chat on WhatsApp**. Prefilled WhatsApp: `Hi myCHEF Dubai, I'd like a sugar-free/diabetic-friendly catering quote in Dubai. Event: [type], Guests: [number], Date: [date], Sweetener preference: [stevia/monk fruit/dates/none]. (via mychef.ae/sugar-free-catering-dubai)` |
| **CRO changes** | 1. "No added sugar" badge. 2. Sugar-free dessert menu card. 3. Sweetener disclosure. 4. Low-GI callout. 5. TrustSignalStrip. |
| **Sources** | Internal metadata; wellness/diabetic-friendly catering patterns. |

---

### 19. `/fodmap-catering-dubai`

| Field | Detail |
|-------|--------|
| **URL** | `https://www.mychef.ae/fodmap-catering-dubai` |
| **Priority** | **Medium** |
| **Current apparent keyword** | "FODMAP-friendly catering Dubai" / "low-FODMAP catering Dubai" |
| **Recommended primary keyword** | **Low-FODMAP Catering Dubai** |
| **Secondary & long-tail keywords** | FODMAP-friendly catering Dubai, IBS-friendly catering Dubai, low-FODMAP private chef Dubai, low-FODMAP wedding catering Dubai, low-FODMAP party catering Dubai, low-FODMAP buffet Dubai, gut-friendly catering Dubai, low-FODMAP Mediterranean catering Dubai, low-FODMAP vegan catering Dubai, elimination-diet catering Dubai |
| **Semantic terms** | low-FODMAP, IBS-friendly, no onion, no garlic, lactose-free, fructose-aware, gut-friendly, gentle ingredients, trigger-free, certified nutritionist, Monash-style |
| **Customer questions** | What is low-FODMAP catering? Can you avoid onion and garlic? Is dairy limited? Can a nutritionist design the menu? Is this suitable for IBS? Can you do a low-FODMAP vegan menu? How do you prevent high-FODMAP ingredients? |
| **Search intent** | Commercial Investigation + Transactional (niche, high trust) |

#### BEFORE / AFTER

| Element | BEFORE | AFTER |
|---------|--------|-------|
| **Title** | FODMAP-Friendly Catering Dubai \| Low-FODMAP | **Low-FODMAP Catering Dubai \| IBS-Friendly Events \| myCHEF** |
| **Meta** | Low-FODMAP catering in Dubai for IBS-friendly events, wellness retreats and private dinners. Gentle menus without onion, garlic and high-FODMAP ingredients. Request a quote. | **Low-FODMAP catering Dubai for IBS-friendly events, wellness retreats & private dinners. No onion/garlic, gentle menus & nutritionist guidance. Quote in ~15 mins.** |
| **H1** | FODMAP-Friendly Catering in Dubai | **Low-FODMAP Catering Dubai** |
| **CTA** | Request a Proposal | **Get My Low-FODMAP Catering Quote** |

| Field | Detail |
|-------|--------|
| **Title reason** | "Low-FODMAP" has higher search volume than "FODMAP-friendly"; lead with it and keep IBS-friendly as a modifier. |
| **Meta reason** | Front-load keyword, list use cases, and add nutritionist guidance trust signal. |
| **H1 reason** | Exact match primary keyword. |
| **Recommended H2/H3 structure** | H2: "What Low-FODMAP Catering Means". H2: "Common Triggers We Avoid" (onion, garlic, certain dairy, wheat, pulses). H2: "Menu Styles" → H3 "Low-FODMAP buffet", H3 "Plated dinner", H3 "Canapés". H2: "Nutritionist Guidance Available". H2: "Wellness Retreats & Private Dinners". H2: "Book Low-FODMAP Catering". |
| **Content missing / remove** | **Missing:** specific high-FODMAP ingredient list, nutritionist involvement, and link to `/wellness-meal-prep-dubai`. **Remove:** vague "gentle menus" without ingredient specifics. |
| **Keyword placement guidance** | "Low-FODMAP catering Dubai" in title/H1/first paragraph. Use "FODMAP-friendly catering Dubai" and "IBS-friendly catering Dubai" in H2. Include "no onion/garlic" and "nutritionist". |
| **Internal links IN** | From `/cuisines-dubai` anchor "low-FODMAP catering Dubai"; from `/wellness-meal-prep-dubai` anchor "low-FODMAP meal prep"; from `/healthy-catering-dubai` anchor "low-FODMAP healthy catering". |
| **Internal links OUT** | To `/wellness-meal-prep-dubai` ("wellness meal prep Dubai"), `/healthy-catering-dubai` ("healthy catering Dubai"), `/nutritionist-meal-prep-dubai` if exists, `/cuisines-dubai`. |
| **CTA recommendations** | Primary: **Get My Low-FODMAP Catering Quote**. Secondary: **Chat on WhatsApp**. Prefilled WhatsApp: `Hi myCHEF Dubai, I'd like a low-FODMAP/IBS-friendly catering quote in Dubai. Event: [type], Guests: [number], Date: [date], Triggers to avoid: [onion/garlic/dairy/wheat/etc.]. (via mychef.ae/fodmap-catering-dubai)` |
| **CRO changes** | 1. "IBS-friendly" badge. 2. Trigger-free ingredient list. 3. Nutritionist guidance callout. 4. Wellness retreat use case. 5. TrustSignalStrip. |
| **Sources** | Internal metadata; niche dietary/FODMAP catering patterns. |

---

### Cross-Cutting Cuisines Recommendations

| Recommendation | Priority | Notes |
|----------------|----------|-------|
| Add price anchors ("From AED X/pp") on all Critical and High cuisine pages | Critical | Competitors (Captain Zaiqey, Splidu) use price in titles/descriptions; mychef.ae has none. |
| Standardise CTA text to "Get My [Cuisine] Catering Quote" + WhatsApp | Critical | Current "Request a Proposal" is generic and does not repeat in prefilled messages. |
| Add `TrustSignalStrip` directly under every cuisine H1/hero | Critical | Builds trust for high-intent catering queries. |
| Create a cuisine comparison/selector on `/cuisines-dubai` | High | Reduces pogo-sticking and distributes link equity. |
| Cross-link every cuisine page to 4–6 relevant sibling cuisine pages | High | Strengthens topical cluster and captures mixed-cuisine intent. |
| Add FAQ schema to Critical pages answering cost, halal, dietary safety | High | FAQPage schema eligible for rich snippets; aligns with voice/GEO search. |
| Add `Article` or `Service` schema with `servesCuisine` on each page | Medium | Helps Google understand cuisine focus; use `servesCuisine` value (e.g., "Indian", "Arabic", "Vegan"). |
| Audit image alt text to include cuisine keyword + "catering Dubai" | Medium | Improves image SEO and accessibility. |
| Review dietary pages for medical claim compliance | Medium | Use "designed for", "accommodates", "allergy-aware" rather than clinical claims. |
| Add seasonal banners (Ramadan/Eid/Diwali/Christmas) to relevant cuisine pages | Medium | Captures seasonal query spikes without new pages. |

---

### Sources

- myCHEF Dubai live site metadata, extracted 2026-08-20.
- [Catering Dubai — "30 Best Indian Catering Companies in Dubai"](https://cateringindubai.com/indian/)
- [Captain Zaiqey — Indian Catering Services in Dubai](https://captainzaiqey.com/catering/indian/)
- [Taza Biryani — Halal Iftar Catering Dubai 2026](https://tazabguae.com/halal-iftar-catering-dubai-2026/)
- [VEGO Cafe — Premium Vegan Catering in Dubai](https://vegocafe.co/catering/)
- [MyGovindas — Catering Companies in Dubai (vegetarian/vegan)](https://www.mygovindas.com/blogs/catering-companies-in-dubai)
- General SERP patterns for Mediterranean, Italian, Asian, sushi, healthy, and niche dietary catering in Dubai, observed 2026-08-20.
## Seasonal Pages Blueprints

**Scope:** 8 seasonal URLs under `https://www.mychef.ae` — festive hub, Ramadan, Iftar, Suhoor, Eid, Diwali, Christmas, New Year's Eve.  
**Seasonal search economics:** Ramadan / Iftar / Suhoor and Eid drive the largest constrained-window demand in the UAE, with consumer catering spend rising sharply 6–8 weeks before the event [source](https://www.seoing.org/blog/ramadan-seo-marketing-uae). Christmas and NYE are smaller but higher-ticket (gala / yacht / villa) windows. Diwali captures the South-Asian household and corporate segment.  
**Overall CRO thesis:** Seasonal pages must remove the "request and wait" friction. Searchers are time-pressured, comparing 3–5 caterers, and want proof of availability + pricing range before inquiring. Every seasonal page should display a response-time promise, indicative per-person pricing, and a WhatsApp one-tap CTA with a season-specific prefilled message.

---

### 1. Festive Catering Hub

- **URL:** `https://www.mychef.ae/festive-catering-dubai`
- **Current apparent keyword:** festive catering dubai / seasonal catering dubai
- **Recommended primary keyword:** `festive catering dubai`
- **Secondary + long-tail keywords:**
  - seasonal catering dubai
  - holiday catering dubai
  - festive catering services dubai
  - ramadan catering dubai
  - eid catering dubai
  - diwali catering dubai
  - christmas catering dubai
  - new year catering dubai
  - festive party catering dubai
  - corporate festive catering dubai
  - festive menu dubai
  - year end catering dubai
- **Semantic terms:** Ramadan, Iftar, Suhoor, Eid al-Fitr, Eid al-Adha, Diwali, Christmas, New Year's Eve, brunch, halal, private chef, bespoke menus, villa, yacht, office party, gala, hospitality, booking window.
- **Customer questions:**
  1. What seasonal events do you cater in Dubai?
  2. Do you offer halal festive menus?
  3. How far in advance should I book Ramadan or Christmas catering?
  4. Can you cater both home and corporate seasonal parties?
  5. Do you provide a private chef for Eid or Diwali?
  6. Are menus customizable for dietary restrictions?
  7. Which locations in Dubai do you serve?
  8. Do you include setup, service, and cleanup?
- **Search intent:** Informational + Commercial investigation. Users want to confirm the caterer covers their specific holiday/event and compare menu options.
- **Title (BEFORE/AFTER):**
  - BEFORE: `Festive Catering Dubai | Ramadan, Eid, NYE`
  - AFTER: `Festive Catering Dubai | Ramadan, Eid, Diwali, Christmas & NYE`
  - Reason: Title truncates safely and explicitly includes Diwali + Christmas, matching the page body and capturing the full seasonal keyword set; secondary holidays in the title lift long-tail visibility per competitor hub architecture [source](https://dish.ae/festive-catering/).
- **Meta description (BEFORE/AFTER):**
  - BEFORE: `Seasonal catering in Dubai for Christmas, New Year, Ramadan, Iftar, Suhoor, Eid, Diwali and brunch. Private chefs, bespoke menus and full service.`
  - AFTER: `Premium festive catering in Dubai for Ramadan, Eid, Iftar, Suhoor, Diwali, Christmas & New Year. Bespoke menus, private chefs, halal options & full service.`
  - Reason: Lead with the primary keyword and value prop; front-load "halal" and "bespoke menus" to match high-intent modifiers; keeps under 160 chars.
- **H1 (BEFORE/AFTER):**
  - BEFORE: `From Christmas roasts and New Year tasting menus to Ramadan iftars, Eid feasts and Diwali celebrations — we design seasonal catering that matches the occasion.`
  - AFTER: `Festive Catering Dubai for Every Season`
  - Reason: The current H1 is narrative and weak on exact-match keyword placement. A cleaner H1 improves topical clarity and CTR.
- **Recommended H2/H3 structure:**
  - H2: Seasonal Catering for Dubai's Most Celebrated Occasions
  - H3: Ramadan & Eid Catering
  - H3: Diwali Catering
  - H3: Christmas & New Year's Eve Catering
  - H2: Why Book myCHEF for Festive Events
  - H2: Festive Menu Formats We Offer
  - H3: Iftar & Suhoor Service
  - H3: Gala Dinners
  - H3: Villa & Yacht Celebrations
  - H3: Office Festive Lunches
  - H2: How Seasonal Catering Works
  - H2: Booking Windows & Availability
  - H2: Frequently Asked Questions
- **Content missing / remove:**
  - Missing: A visible "Book early" urgency block with specific windows (Ramadan 6–8 weeks, Diwali 4–6 weeks, Christmas/NYE 4–8 weeks).
  - Missing: Links out to each child seasonal page with descriptive anchors.
  - Missing: A "Festive Menu Sampler" teaser (not full menu) to increase dwell time.
  - Remove: Generic seasonal copy that does not mention Dubai-specific venues/villas/majalis.
- **Keyword placement guidance:**
  - Primary keyword in H1, first 100 words, one H2, title tag, meta, and image alt text.
  - Secondary keywords distributed in H3s (e.g., "Diwali Catering Dubai", "Christmas Catering Dubai").
  - Semantic terms in FAQ answers and anchor text.
- **Internal links IN/OUT (anchor text):**
  - IN from: `/catering` → "festive catering"
  - IN from: `/events` → "seasonal event catering"
  - IN from: `/corporate` → "corporate festive catering"
  - OUT to: `/ramadan-catering-dubai` → "Ramadan catering Dubai"
  - OUT to: `/iftar-catering-dubai` → "Iftar catering Dubai"
  - OUT to: `/suhoor-catering-dubai` → "Suhoor catering Dubai"
  - OUT to: `/eid-catering-dubai` → "Eid catering Dubai"
  - OUT to: `/diwali-catering-dubai` → "Diwali catering Dubai"
  - OUT to: `/christmas-catering-dubai` → "Christmas catering Dubai"
  - OUT to: `/new-year-catering-dubai` → "New Year's Eve catering Dubai"
  - OUT to: `/inquiry` → "Get a tailored festive quote"
- **CTA recommendations:**
  - Primary CTA button text: `Get a Festive Quote`
  - WhatsApp CTA: `WhatsApp Us for Seasonal Availability`
  - WhatsApp prefilled message: `Hi myCHEF, I'm planning a festive event in Dubai and would like a seasonal menu and availability check. Date / guests: ___.`
- **CRO changes:**
  - Add a seasonal countdown/urgency strip under the hero ("Ramadan bookings open — secure your date").
  - Insert a "Response in 15 minutes" trust line next to the CTA.
  - Show a 3-column format grid (Iftar/Suhoor, Gala/Villa, Office/Home) with indicative pricing ranges.
  - Add sticky WhatsApp button seasonally themed.
- **Priority:** High

---

### 2. Ramadan Catering Dubai

- **URL:** `https://www.mychef.ae/ramadan-catering-dubai`
- **Current apparent keyword:** ramadan catering dubai
- **Recommended primary keyword:** `ramadan catering dubai`
- **Secondary + long-tail keywords:**
  - ramadan private chef dubai
  - corporate iftar dubai
  - iftar catering dubai
  - suhoor catering dubai
  - halal ramadan catering dubai
  - home iftar dubai
  - majlis iftar dubai
  - villa ramadan catering dubai
  - ramadan catering packages dubai
  - ramadan hospitality dubai
  - ramadan buffet dubai
  - ramadan iftar menu dubai
- **Semantic terms:** halal, iftar, suhoor, majlis, dates, Arabic coffee, mezze, grills, thareed, harees, kunafa, luqaimat, fasting, pre-dawn, sunset, Quran, family gathering, corporate.
- **Customer questions:**
  1. Do you provide halal-certified Ramadan catering?
  2. Can you cater a corporate iftar in Dubai?
  3. What is included in a Ramadan catering package?
  4. How far in advance should I book Ramadan catering?
  5. Do you offer both Iftar and Suhoor service?
  6. Can the chef come to my villa for iftar?
  7. What traditional Ramadan dishes do you serve?
  8. Do you serve Arabic coffee and dates?
  9. Can you set up a Ramadan majlis?
  10. Is pricing per person or per package?
- **Search intent:** High commercial intent. Users are actively booking Ramadan catering during Q1 / pre-Ramadan; they compare packages, availability, and halal credibility.
- **Title (BEFORE/AFTER):**
  - BEFORE: `Ramadan Catering Dubai | Iftar & Suhoor Menus`
  - AFTER: `Ramadan Catering Dubai | Iftar, Suhoor & Private Chef Service`
  - Reason: Keeps primary keyword first, adds "Private Chef Service" to capture the high-ticket segment, and mirrors SERP leader phrasing [source](https://buffestra.ae/ramadan-catering-dubai/).
- **Meta description (BEFORE/AFTER):**
  - BEFORE: `Ramadan catering in Dubai with halal iftar and suhoor menus, corporate iftar, home and majlis gatherings, and villa service. Book six to eight weeks ahead — request your quote.`
  - AFTER: `Premium Ramadan catering in Dubai: halal iftar & suhoor menus, corporate iftar, private chefs, majlis & villa service. Book 6–8 weeks ahead — request a quote.`
  - Reason: Stronger opener, clearer value stack, retains urgency.
- **H1 (BEFORE/AFTER):**
  - BEFORE: `Ramadan Catering in Dubai`
  - AFTER: `Ramadan Catering Dubai: Iftar, Suhoor & Private Chef Service`
  - Reason: Adds secondary keywords without hurting readability; signals comprehensive service.
- **Recommended H2/H3 structure:**
  - H2: Ramadan Catering for Homes, Villas & Corporates in Dubai
  - H3: Corporate Iftar Catering
  - H3: Private Iftar at Home
  - H3: Villa & Majlis Iftar Service
  - H3: Suhoor Gatherings
  - H2: Halal Standards & Menu Planning
  - H2: Traditional Ramadan Menu Ideas
  - H3: Dates, Soups & Mezze
  - H3: Grills, Rice & Main Courses
  - H3: Ramadan Desserts
  - H2: Why Book myCHEF for Ramadan
  - H2: Ramadan Booking Timeline
  - H2: Frequently Asked Questions
- **Content missing / remove:**
  - Missing: A dedicated "Corporate Iftar Dubai" section with minimum headcount and venue logistics.
  - Missing: Halal sourcing statement and certification path (even if handled by independent chefs, state the standard).
  - Missing: Menu sampler with authentic dishes (thareed, harees, ouzi, kunafa, luqaimat).
  - Remove: Any employment-implying chef language; keep "chefs in our network" consistent with legal reword.
- **Keyword placement guidance:**
  - Primary keyword in H1, title, meta, first paragraph, and at least one H2.
  - "corporate iftar dubai" and "halal ramadan catering dubai" in dedicated H3s.
  - Use "iftar catering dubai" and "suhoor catering dubai" as contextual links to child pages.
- **Internal links IN/OUT (anchor text):**
  - IN from: `/festive-catering-dubai` → "Ramadan catering"
  - IN from: `/corporate` → "corporate iftar catering"
  - IN from: `/halal-private-dining-dubai` → "halal Ramadan catering"
  - OUT to: `/iftar-catering-dubai` → "Iftar catering Dubai"
  - OUT to: `/suhoor-catering-dubai` → "Suhoor catering Dubai"
  - OUT to: `/eid-catering-dubai` → "Eid catering Dubai"
  - OUT to: `/catering-packages-dubai` → "Ramadan catering packages"
  - OUT to: `/inquiry` → "Book Ramadan catering"
- **CTA recommendations:**
  - Primary CTA button text: `Secure My Ramadan Date`
  - WhatsApp CTA: `WhatsApp for Ramadan Availability`
  - WhatsApp prefilled message: `Hi myCHEF, I'm looking for Ramadan catering in Dubai (Iftar / Suhoor / both) for ___ guests on ___ date. Please share menus and pricing.`
- **CRO changes:**
  - Add an availability calendar/"Ramadan dates filling fast" banner.
  - Show package tiers (Classic / Premium / Majlis) with per-person starting prices.
  - Add trust signal: "Halal-first sourcing" + "vetted chefs" + "AED 5M liability cover".
  - Implement sticky CTA: "Get Ramadan Quote" on mobile.
- **Priority:** Critical

---

### 3. Iftar Catering Dubai

- **URL:** `https://www.mychef.ae/iftar-catering-dubai`
- **Current apparent keyword:** iftar catering dubai / ramadan private chef
- **Recommended primary keyword:** `iftar catering dubai`
- **Secondary + long-tail keywords:**
  - iftar party catering dubai
  - corporate iftar dubai
  - iftar private chef dubai
  - halal iftar dubai
  - iftar menu dubai
  - iftar buffet dubai
  - iftar at home dubai
  - family iftar dubai
  - iftar catering packages dubai
  - best iftar catering dubai
  - iftar majlis dubai
  - iftar villa dubai
- **Semantic terms:** breaking fast, dates, laban, jallab, Arabic mezze, grills, lamb ouzi, biryani, kunafa, umm ali, Ramadan tent, sunset, hospitality, family, corporate, halal.
- **Customer questions:**
  1. What is included in Iftar catering?
  2. Do you cater corporate iftar events?
  3. Can I book a private chef just for Iftar?
  4. How much does Iftar catering cost per person in Dubai?
  5. Do you provide dates and traditional drinks?
  6. Can you set up an Iftar buffet at my villa?
  7. How many guests can you cater for Iftar?
  8. Do you offer vegetarian or Jain Iftar options?
  9. What is the booking deadline for Ramadan Iftar?
  10. Do you serve Iftar outside Dubai?
- **Search intent:** Very high commercial intent. Searchers are often in active buying mode during Ramadan; listicle competition is fierce [source](https://cateringindubai.com/iftar-ramadan/).
- **Title (BEFORE/AFTER):**
  - BEFORE: `Iftar Catering Dubai | Ramadan Private Chef`
  - AFTER: `Iftar Catering Dubai | Corporate, Villa & Home Iftar Service`
  - Reason: "Corporate, Villa & Home" captures the three highest-value Iftar segments; title directly addresses searcher use-case.
- **Meta description (BEFORE/AFTER):**
  - BEFORE: `Iftar catering and Ramadan private chef service in Dubai. Traditional menus, dates, mezze, grills, desserts, and full service for family and corporate Iftars.`
  - AFTER: `Iftar catering Dubai: corporate, villa & home Iftar service with halal menus, dates, mezze, grills & desserts. Private chefs & full Ramadan hospitality.`
  - Reason: Front-loads keyword and use cases; includes "halal" and "private chefs".
- **H1 (BEFORE/AFTER):**
  - BEFORE: `Iftar Catering & Ramadan Private Chef in Dubai`
  - AFTER: `Iftar Catering Dubai: Corporate, Villa & Home Service`
  - Reason: More specific and conversion-oriented; avoids competing directly with the Ramadan page for "private chef" traffic.
- **Recommended H2/H3 structure:**
  - H2: Iftar Catering for Every Setting in Dubai
  - H3: Corporate Iftar Dubai
  - H3: Villa Iftar Gatherings
  - H3: Intimate Home Iftar
  - H3: Iftar Majlis Setup
  - H2: What an Iftar Menu Looks Like
  - H3: Breaking the Fast: Dates, Drinks & Soups
  - H3: Mezze, Salads & Starters
  - H3: Mains, Grills & Rice
  - H3: Ramadan Desserts
  - H2: Halal Iftar Catering Standards
  - H2: Pricing & Packages
  - H2: Booking Timeline
  - H2: Iftar FAQs
- **Content missing / remove:**
  - Missing: A "Corporate Iftar Dubai" mini-landing section with group sizes and venue logistics.
  - Missing: Price indicator ("From AED X per person") to qualify clicks.
  - Missing: Gallery or image captions mentioning "Iftar setup".
  - Remove: Duplicate private-chef messaging already covered on `/private-chef` and `/ramadan-catering-dubai`.
- **Keyword placement guidance:**
  - Primary keyword in H1, title, meta, first paragraph.
  - "corporate iftar dubai" as H3 and in first 300 words.
  - "halal iftar dubai" in a trust/Halal section.
  - Use "iftar menu dubai" / "iftar buffet dubai" in menu descriptions.
- **Internal links IN/OUT (anchor text):**
  - IN from: `/ramadan-catering-dubai` → "Iftar catering Dubai"
  - IN from: `/corporate` → "corporate iftar Dubai"
  - IN from: `/festive-catering-dubai` → "Iftar service"
  - OUT to: `/suhoor-catering-dubai` → "Suhoor catering Dubai"
  - OUT to: `/eid-catering-dubai` → "Eid catering Dubai"
  - OUT to: `/ramadan-catering-dubai` → "full Ramadan catering"
  - OUT to: `/catering-packages-dubai` → "Iftar packages"
  - OUT to: `/inquiry` → "Book Iftar catering"
- **CTA recommendations:**
  - Primary CTA button text: `Get My Iftar Quote`
  - WhatsApp CTA: `WhatsApp for Iftar Menu & Price`
  - WhatsApp prefilled message: `Hi myCHEF, I need Iftar catering in Dubai for ___ guests on ___ date. Please send a sample menu and per-person pricing.`
- **CRO changes:**
  - Add an "Iftar package builder" micro-form (guest count + setting + date).
  - Show response-time promise: "Ramadan enquiry replied within 15 minutes".
  - Insert an "Available this Ramadan" badge.
  - Add a short video/GIF of an Iftar table setup to increase dwell time.
- **Priority:** Critical

---

### 4. Suhoor Catering Dubai

- **URL:** `https://www.mychef.ae/suhoor-catering-dubai`
- **Current apparent keyword:** suhoor catering dubai
- **Recommended primary keyword:** `suhoor catering dubai`
- **Secondary + long-tail keywords:**
  - suhoor private chef dubai
  - suhoor at home dubai
  - pre dawn catering dubai
  - corporate suhoor dubai
  - suhoor majlis dubai
  - halal suhoor dubai
  - ramadan night catering dubai
  - suhoor menu dubai
  - suhoor gatherings dubai
  - late night catering dubai
  - suhoor buffet dubai
  - healthy suhoor catering dubai
- **Semantic terms:** pre-dawn meal, fasting, sehri, light dishes, energy, protein, dates, smoothies, shakshuka, foul medames, manakish, labneh, Arabic breads, Ramadan nights, majlis, villa, corporate.
- **Customer questions:**
  1. What time does Suhoor catering start?
  2. Can you cater Suhoor at my villa?
  3. Do you offer light and healthy Suhoor options?
  4. What dishes are typical for Suhoor?
  5. Can you cater corporate Suhoor events?
  6. How is Suhoor different from Iftar catering?
  7. Do you provide service staff for late-night Suhoor?
  8. Is Suhoor catering halal?
  9. How far in advance should I book?
  10. Can I combine Iftar and Suhoor in one package?
- **Search intent:** Commercial. Smaller volume than Iftar but higher average ticket per event (often combined with Iftar or late-night majlis).
- **Title (BEFORE/AFTER):**
  - BEFORE: `Suhoor Catering Dubai | Ramadan Pre-Dawn`
  - AFTER: `Suhoor Catering Dubai | Home, Villa & Majlis Pre-Dawn Service`
  - Reason: Expands title with high-intent setting modifiers; "pre-dawn" retained for semantic relevance.
- **Meta description (BEFORE/AFTER):**
  - BEFORE: `Suhoor catering in Dubai with halal pre-dawn menus, light and hearty options, home, majlis, and corporate service. Book six to eight weeks ahead — request your custom quote today.`
  - AFTER: `Suhoor catering Dubai: halal pre-dawn menus for home, villa, majlis & corporate gatherings. Light & hearty options, private chefs & full service.`
  - Reason: Front-loads keyword and settings; tightens to under 160 chars.
- **H1 (BEFORE/AFTER):**
  - BEFORE: `Suhoor Catering in Dubai`
  - AFTER: `Suhoor Catering Dubai: Pre-Dawn Menus for Home, Villa & Majlis`
  - Reason: Stronger keyword targeting and clearer service scope.
- **Recommended H2/H3 structure:**
  - H2: Suhoor Catering for Every Type of Gathering
  - H3: Home Suhoor Service
  - H3: Villa Suhoor Gatherings
  - H3: Suhoor Majlis
  - H3: Corporate Suhoor Events
  - H2: What to Serve at Suhoor
  - H3: Light & Energising Options
  - H3: Hearty Traditional Dishes
  - H3: Drinks, Dates & Breads
  - H2: Suhoor Timing & Service
  - H2: Halal Suhoor Standards
  - H2: Suhoor Packages & Pricing
  - H2: Suhoor FAQs
- **Content missing / remove:**
  - Missing: Timing guidance (e.g., service arrives by 2:00–3:00 AM, eaten before Fajr).
  - Missing: Distinction between Suhoor and Iftar menus.
  - Missing: Energy/healthy positioning (athletes, wellness, light options).
  - Remove: Generic statements that could apply to any meal; keep content Suhoor-specific.
- **Keyword placement guidance:**
  - Primary keyword in H1, title, meta, first paragraph.
  - "pre dawn catering dubai" and "suhoor at home dubai" in H3s or body.
  - "corporate suhoor dubai" in a dedicated corporate section.
  - Semantic terms (sehri, pre-dawn, fasting) naturally in body copy.
- **Internal links IN/OUT (anchor text):**
  - IN from: `/ramadan-catering-dubai` → "Suhoor catering Dubai"
  - IN from: `/iftar-catering-dubai` → "Suhoor service"
  - IN from: `/festive-catering-dubai` → "pre-dawn Suhoor catering"
  - OUT to: `/iftar-catering-dubai` → "Iftar catering Dubai"
  - OUT to: `/ramadan-catering-dubai` → "full Ramadan catering"
  - OUT to: `/wellness-meal-prep-dubai` → "healthy Suhoor options"
  - OUT to: `/inquiry` → "Book Suhoor catering"
- **CTA recommendations:**
  - Primary CTA button text: `Plan My Suhoor Gathering`
  - WhatsApp CTA: `WhatsApp for Suhoor Menu`
  - WhatsApp prefilled message: `Hi myCHEF, I'm interested in Suhoor catering in Dubai for ___ guests on ___ date. Please share menu options and pricing.`
- **CRO changes:**
  - Add a "Suhoor timing" reassurance block (service window, quiet setup).
  - Show pairing offer: "Book Iftar + Suhoor and save X%".
  - Add a late-night service trust signal (staff trained for night events).
  - Provide a sample Suhoor menu teaser.
- **Priority:** Critical

---

### 5. Eid Catering Dubai

- **URL:** `https://www.mychef.ae/eid-catering-dubai`
- **Current apparent keyword:** eid catering dubai
- **Recommended primary keyword:** `eid catering dubai`
- **Secondary + long-tail keywords:**
  - eid al fitr catering dubai
  - eid al adha catering dubai
  - eid feast dubai
  - eid private chef dubai
  - eid party catering dubai
  - eid dinner dubai
  - ouzi catering dubai
  - whole lamb roast dubai
  - eid lunch catering dubai
  - eid sweets dubai
  - eid catering packages dubai
  - halal eid catering dubai
- **Semantic terms:** Eid al-Fitr, Eid al-Adha, ouzi, whole lamb, mandi, biryani, kunafa, baklava, maamoul, family feast, majlis, hospitality, halal, celebration, gathering, sweets, desserts.
- **Customer questions:**
  1. Do you cater Eid al-Fitr and Eid al-Adha?
  2. Can I book a whole lamb roast for Eid?
  3. What Eid dishes do you offer?
  4. Do you provide Eid sweets and desserts?
  5. Can a private chef cook Eid lunch at my villa?
  6. How far in advance should I book Eid catering?
  7. Do you offer halal Eid menus?
  8. What is the minimum guest count for Eid catering?
  9. Can you cater large family Eid gatherings?
  10. Do you do Eid corporate catering?
- **Search intent:** High commercial. Eid is a peak family feast occasion; searchers look for whole-roast and large-format menus.
- **Title (BEFORE/AFTER):**
  - BEFORE: `Eid Catering Dubai | al-Fitr & al-Adha`
  - AFTER: `Eid Catering Dubai | al-Fitr, al-Adha & Whole Lamb Feasts`
  - Reason: "Whole lamb feasts" is a high-value Eid-specific modifier that differentiates from generic catering and matches search behavior.
- **Meta description (BEFORE/AFTER):**
  - BEFORE: `Eid catering in Dubai with halal feasts for Eid al-Fitr and al-Adha, ouzi and whole-lamb roasts, family gatherings, and Eid sweets. Book early — request your custom quote today.`
  - AFTER: `Eid catering Dubai for al-Fitr & al-Adha: halal feasts, ouzi, whole-lamb roasts, family gatherings & Eid sweets. Private chefs & full service.`
  - Reason: Tightens and front-loads keyword/value; keeps Eid-specific menu terms.
- **H1 (BEFORE/AFTER):**
  - BEFORE: `Eid Catering in Dubai`
  - AFTER: `Eid Catering Dubai: al-Fitr, al-Adha & Whole Lamb Feasts`
  - Reason: Stronger keyword targeting and clearer offering.
- **Recommended H2/H3 structure:**
  - H2: Eid Catering for al-Fitr & al-Adha in Dubai
  - H3: Eid al-Fitr Family Feasts
  - H3: Eid al-Adha Whole Lamb & Ouzi Roasts
  - H3: Villa Eid Celebrations
  - H3: Corporate Eid Events
  - H2: Signature Eid Menu Ideas
  - H3: Whole Lamb & Ouzi
  - H3: Rice, Biryani & Mandi
  - H3: Eid Sweets & Desserts
  - H2: Halal Eid Catering Standards
  - H2: Eid Packages & Pricing
  - H2: How to Book Eid Catering
  - H2: Eid FAQs
- **Content missing / remove:**
  - Missing: Whole-lamb roast logistics (serving size, carving, equipment).
  - Missing: Eid al-Adha vs Eid al-Fitr menu distinction.
  - Missing: Eid sweets section with specific items (maamoul, kunafa, baklava).
  - Remove: Generic catering language; lean into Eid-specific feast imagery.
- **Keyword placement guidance:**
  - Primary keyword in H1, title, meta, first paragraph.
  - "eid al fitr catering dubai" and "eid al adha catering dubai" in H3s.
  - "whole lamb roast dubai" and "ouzi catering dubai" in menu/feature sections.
  - "halal eid catering dubai" in trust/FAQ.
- **Internal links IN/OUT (anchor text):**
  - IN from: `/festive-catering-dubai` → "Eid catering Dubai"
  - IN from: `/ramadan-catering-dubai` → "Eid feasts"
  - IN from: `/cuisines-dubai` → "Arabic Eid catering"
  - OUT to: `/ramadan-catering-dubai` → "Ramadan catering Dubai"
  - OUT to: `/iftar-catering-dubai` → "Iftar catering Dubai"
  - OUT to: `/catering-packages-dubai` → "Eid catering packages"
  - OUT to: `/inquiry` → "Book Eid catering"
- **CTA recommendations:**
  - Primary CTA button text: `Plan My Eid Feast`
  - WhatsApp CTA: `WhatsApp for Eid Menu & Pricing`
  - WhatsApp prefilled message: `Hi myCHEF, I'm planning an Eid gathering in Dubai for ___ guests. I'd like a menu including whole-lamb/ouzi options and pricing. Date: ___.`
- **CRO changes:**
  - Hero visual: whole-lamb / ouzi platter to immediately signal Eid feast.
  - Add package card: "Eid Family Feast" with per-person price.
  - Urgency strip: "Eid dates book out 4–6 weeks in advance".
  - Add trust signal: "Whole lamb sourced to halal standards".
- **Priority:** Critical

---

### 6. Diwali Catering Dubai

- **URL:** `https://www.mychef.ae/diwali-catering-dubai`
- **Current apparent keyword:** diwali catering dubai
- **Recommended primary keyword:** `diwali catering dubai`
- **Secondary + long-tail keywords:**
  - diwali party catering dubai
  - indian diwali catering dubai
  - diwali sweets dubai
  - mithai catering dubai
  - jain diwali catering dubai
  - vegetarian diwali catering dubai
  - diwali private chef dubai
  - chaat station dubai
  - diwali catering packages dubai
  - diwali dinner dubai
  - diwali buffet dubai
  - corporate diwali catering dubai
- **Semantic terms:** Diwali, festival of lights, Indian cuisine, vegetarian, Jain, chaat, samosas, paneer tikka, biryani, dal, naan, mithai, gulab jamun, jalebi, barfi, laddoo, rangoli, family gathering, corporate Diwali party.
- **Customer questions:**
  1. Do you cater Diwali parties in Dubai?
  2. Can you provide pure vegetarian or Jain Diwali menus?
  3. What Indian sweets do you offer for Diwali?
  4. Do you do live chaat stations?
  5. Can a private chef cook a Diwali dinner at my villa?
  6. How far in advance should I book Diwali catering?
  7. Do you cater corporate Diwali events?
  8. Are your Diwali menus halal-friendly?
  9. What is the minimum guest count?
  10. Can you customize the menu regionally (North Indian, South Indian, Gujarati)?
- **Search intent:** High commercial. Diwali in Dubai is a major household + corporate event; vegetarian/Jain/mithai are key differentiators.
- **Title (BEFORE/AFTER):**
  - BEFORE: `Diwali Catering Dubai | Indian Festive`
  - AFTER: `Diwali Catering Dubai | Vegetarian, Jain, Chaat & Mithai`
  - Reason: "Vegetarian, Jain, Chaat & Mithai" are the exact menu elements searchers compare; improves CTR from Indian community searches.
- **Meta description (BEFORE/AFTER):**
  - BEFORE: `Diwali catering in Dubai with festive Indian menus, vegetarian and Jain spreads, live chaat stations, and traditional mithai. Book four to six weeks ahead — request your quote today.`
  - AFTER: `Diwali catering Dubai: festive Indian menus, vegetarian & Jain spreads, live chaat stations & traditional mithai. Private chefs & full service.`
  - Reason: Stronger opener, retains key modifiers, trims to under 160 chars.
- **H1 (BEFORE/AFTER):**
  - BEFORE: `Diwali Catering in Dubai`
  - AFTER: `Diwali Catering Dubai: Vegetarian, Jain, Chaat & Mithai`
  - Reason: Matches title and captures high-intent search modifiers.
- **Recommended H2/H3 structure:**
  - H2: Diwali Catering for Homes & Corporate Events in Dubai
  - H3: Home Diwali Celebrations
  - H3: Corporate Diwali Parties
  - H3: Villa Diwali Dinners
  - H2: Diwali Menu Specialties
  - H3: Vegetarian & Jain Diwali Spreads
  - H3: Live Chaat Stations
  - H3: Traditional Mithai & Desserts
  - H3: Regional Indian Menu Options
  - H2: Halal-Friendly Diwali Catering
  - H2: Diwali Packages & Pricing
  - H2: Diwali Booking Timeline
  - H2: Diwali FAQs
- **Content missing / remove:**
  - Missing: Explicit vegetarian / Jain sourcing and preparation separation statement.
  - Missing: Mithai menu names (gulab jamun, jalebi, barfi, laddoo, ras malai).
  - Missing: Live chaat station description and logistics.
  - Missing: Regional customization options.
  - Remove: Generic "Indian festive" language; be specific about Diwali.
- **Keyword placement guidance:**
  - Primary keyword in H1, title, meta, first paragraph.
  - "vegetarian diwali catering dubai" and "jain diwali catering dubai" in H3s.
  - "chaat station dubai" and "mithai catering dubai" in menu sections.
  - "corporate diwali catering dubai" in a dedicated H3.
- **Internal links IN/OUT (anchor text):**
  - IN from: `/festive-catering-dubai` → "Diwali catering Dubai"
  - IN from: `/cuisines-dubai` → "Indian Diwali catering"
  - IN from: `/catering-packages-dubai` → "Diwali catering packages"
  - OUT to: `/cuisines/indian-catering-dubai` → "Indian catering Dubai"
  - OUT to: `/allergy-safe-catering-dubai` → "Jain & vegetarian-safe catering"
  - OUT to: `/corporate` → "corporate Diwali catering"
  - OUT to: `/inquiry` → "Book Diwali catering"
- **CTA recommendations:**
  - Primary CTA button text: `Plan My Diwali Menu`
  - WhatsApp CTA: `WhatsApp for Diwali Menu & Prices`
  - WhatsApp prefilled message: `Hi myCHEF, I'm hosting a Diwali event in Dubai for ___ guests. I'd like a vegetarian/Jain-friendly menu with chaat and mithai. Date: ___.`
- **CRO changes:**
  - Visual: vibrant Diwali spread + chaat station + mithai platter.
  - Add "100% vegetarian kitchen option available" badge.
  - Add Diwali package cards (Silver / Gold / Platinum) with per-person pricing.
  - Testimonials/reviews placeholder (do not fabricate; use review-invite CTA).
  - Urgency: "Diwali dates fill 4–6 weeks ahead".
- **Priority:** Critical

---

### 7. Christmas Catering Dubai

- **URL:** `https://www.mychef.ae/christmas-catering-dubai`
- **Current apparent keyword:** christmas catering dubai
- **Recommended primary keyword:** `christmas catering dubai`
- **Secondary + long-tail keywords:**
  - christmas private chef dubai
  - christmas dinner catering dubai
  - christmas lunch catering dubai
  - roast turkey catering dubai
  - christmas canapes dubai
  - office christmas party catering dubai
  - christmas day catering dubai
  - christmas catering at home dubai
  - christmas villa catering dubai
  - festive lunch catering dubai
  - christmas menu dubai
  - new years eve catering dubai
- **Semantic terms:** Christmas, roast turkey, ham, canapés, mulled wine, mince pies, Christmas pudding, festive lunch, office party, family dinner, villa, yacht, December, New Year, halal options.
- **Customer questions:**
  1. Do you cater Christmas lunch or dinner in Dubai?
  2. Can you roast a turkey at my villa?
  3. Do you offer halal Christmas menus?
  4. Can you cater office Christmas parties?
  5. What is included in a Christmas catering package?
  6. Do you provide service staff for Christmas Day?
  7. Can you combine Christmas and Boxing Day catering?
  8. How far in advance should I book?
  9. Do you do Christmas canapés and cocktails?
  10. Can you cater a Christmas yacht party?
- **Search intent:** Commercial. December booking window; split between home/villa family dinners and corporate lunches.
- **Title (BEFORE/AFTER):**
  - BEFORE: `Christmas Catering Dubai | Festive Menus`
  - AFTER: `Christmas Catering Dubai | Lunch, Dinner & Private Chef`
  - Reason: "Lunch, Dinner & Private Chef" captures the three dominant Christmas catering use cases and improves CTR.
- **Meta description (BEFORE/AFTER):**
  - BEFORE: `Festive Christmas catering in Dubai with private chef service, roasted turkey, canapés, and seasonal menus for villa, office, and family celebrations across Dubai.`
  - AFTER: `Christmas catering Dubai: lunch, dinner & private chef service with roast turkey, canapés & festive menus. Home, villa & office celebrations.`
  - Reason: Front-loads keyword and use cases; tightens to under 160 chars.
- **H1 (BEFORE/AFTER):**
  - BEFORE: `Christmas Catering Dubai`
  - AFTER: `Christmas Catering Dubai: Lunch, Dinner & Private Chef`
  - Reason: Adds specificity and secondary keyword coverage.
- **Recommended H2/H3 structure:**
  - H2: Christmas Catering for Every Celebration in Dubai
  - H3: Christmas Family Dinner
  - H3: Christmas Lunch at Home or Villa
  - H3: Office Christmas Party Catering
  - H3: Christmas Yacht & Villa Parties
  - H2: Christmas Menu Highlights
  - H3: Roast Turkey & Festive Mains
  - H3: Canapés & Starters
  - H3: Christmas Desserts
  - H2: Halal & Dietary-Friendly Christmas Menus
  - H2: Christmas Packages & Pricing
  - H2: Christmas Booking Timeline
  - H2: Christmas FAQs
- **Content missing / remove:**
  - Missing: Specific Christmas Day / Eve service timing.
  - Missing: Halal Christmas menu positioning (Dubai audience is largely Muslim but hosts mixed groups).
  - Missing: Office party logistics (drop-off vs full service).
  - Missing: Link to New Year catering as natural upsell.
  - Remove: Repetitive "festive" filler.
- **Keyword placement guidance:**
  - Primary keyword in H1, title, meta, first paragraph.
  - "christmas dinner catering dubai" and "christmas lunch catering dubai" in H3s.
  - "roast turkey catering dubai" and "christmas canapes dubai" in menu sections.
  - "office christmas party catering dubai" in a dedicated corporate section.
- **Internal links IN/OUT (anchor text):**
  - IN from: `/festive-catering-dubai` → "Christmas catering Dubai"
  - IN from: `/corporate` → "office Christmas party catering"
  - IN from: `/catering-packages-dubai` → "Christmas catering packages"
  - OUT to: `/new-year-catering-dubai` → "New Year's Eve catering Dubai"
  - OUT to: `/yachts` → "Christmas yacht catering"
  - OUT to: `/villas` → "villa Christmas dinner"
  - OUT to: `/inquiry` → "Book Christmas catering"
- **CTA recommendations:**
  - Primary CTA button text: `Plan My Christmas Menu`
  - WhatsApp CTA: `WhatsApp for Christmas Catering`
  - WhatsApp prefilled message: `Hi myCHEF, I'd like Christmas catering in Dubai for ___ guests on ___ date. Lunch or dinner? ___ . Please send menu options and pricing.`
- **CRO changes:**
  - Hero image: roast turkey / Christmas table in a Dubai villa setting.
  - Add "December dates limited" urgency strip.
  - Display package tiers (Classic Roast / Festive Feast / Luxury Christmas).
  - Add dietary badges: halal available, vegetarian, gluten-free.
  - Cross-promote NYE with a "Book Christmas + NYE and save" banner.
- **Priority:** High

---

### 8. New Year's Eve Catering Dubai

- **URL:** `https://www.mychef.ae/new-year-catering-dubai`
- **Current apparent keyword:** new year's eve catering dubai
- **Recommended primary keyword:** `new years eve catering dubai`
- **Secondary + long-tail keywords:**
  - new year catering dubai
  - nye catering dubai
  - new year party catering dubai
  - new years eve private chef dubai
  - new years eve yacht catering dubai
  - gala dinner catering dubai
  - new year villa party dubai
  - midnight catering dubai
  - new years eve dinner dubai
  - new year brunch dubai
  - countdown party catering dubai
  - new years eve menu dubai
- **Semantic terms:** New Year's Eve, NYE, countdown, gala dinner, yacht party, villa party, midnight, canapés, champagne, mocktails, tasting menu, fireworks, Burj Khalifa, Dubai Marina, Palm Jumeirah, luxury, celebration.
- **Customer questions:**
  1. Do you cater New Year's Eve yacht parties?
  2. Can you provide a private chef for a villa NYE party?
  3. What is included in a New Year's Eve catering package?
  4. Do you do gala dinner catering?
  5. Can you serve until midnight?
  6. Do you offer non-alcoholic / mocktail options?
  7. How far in advance should I book NYE catering?
  8. Can you handle fireworks-viewing events?
  9. What locations in Dubai do you cover?
  10. Do you do New Year's Day brunch?
- **Search intent:** High commercial, high ticket. Searchers want luxury, full-service, and location-specific options (yacht, villa with view).
- **Title (BEFORE/AFTER):**
  - BEFORE: `New Year's Eve Catering Dubai | Gala & Yacht`
  - AFTER: `New Year's Eve Catering Dubai | Gala, Yacht & Villa Parties`
  - Reason: Adds "Villa Parties" — a major high-ticket segment; matches common Dubai NYE search patterns.
- **Meta description (BEFORE/AFTER):**
  - BEFORE: `New Year's Eve catering in Dubai for gala dinners, yacht countdowns, and villa parties. Custom menus, full service, and midnight hospitality across Dubai.`
  - AFTER: `New Year's Eve catering Dubai for gala dinners, yacht countdowns & villa parties. Custom menus, midnight service & full hospitality.`
  - Reason: Tightens; front-loads keyword and key use cases.
- **H1 (BEFORE/AFTER):**
  - BEFORE: `New Year's Eve Catering Dubai`
  - AFTER: `New Year's Eve Catering Dubai: Gala, Yacht & Villa Parties`
  - Reason: Adds specificity and secondary keyword coverage.
- **Recommended H2/H3 structure:**
  - H2: New Year's Eve Catering for Dubai's Best Celebrations
  - H3: Gala Dinner Catering
  - H3: Yacht Countdown Catering
  - H3: Villa NYE Parties
  - H3: Apartment / Private Dining NYE
  - H2: New Year's Eve Menu Ideas
  - H3: Canapés & Cocktails
  - H3: Tasting Menus & Sit-Down Dinners
  - H3: Midnight Bites & Celebratory Desserts
  - H2: Locations We Serve on NYE
  - H2: NYE Service Timing & Staffing
  - H2: NYE Packages & Pricing
  - H2: New Year's Eve FAQs
- **Content missing / remove:**
  - Missing: Specific location targeting (Palm Jumeirah, Dubai Marina, Downtown, etc.).
  - Missing: Midnight service logistics (staffing until 1:00 AM, late-night bites).
  - Missing: Non-alcoholic / mocktail bar positioning for Dubai market.
  - Missing: New Year's Day brunch upsell.
  - Remove: Generic gala language not specific to NYE/countdown.
- **Keyword placement guidance:**
  - Primary keyword in H1, title, meta, first paragraph.
  - "new year catering dubai", "nye catering dubai", "new year party catering dubai" in body/H3s.
  - "new years eve yacht catering dubai" and "gala dinner catering dubai" in dedicated sections.
  - "midnight catering dubai" in service/timing section.
- **Internal links IN/OUT (anchor text):**
  - IN from: `/festive-catering-dubai` → "New Year's Eve catering Dubai"
  - IN from: `/yachts` → "New Year's Eve yacht catering"
  - IN from: `/luxury-dining` → "gala dinner catering"
  - OUT to: `/christmas-catering-dubai` → "Christmas catering Dubai"
  - OUT to: `/yachts` → "yacht catering Dubai"
  - OUT to: `/villas` → "villa party catering"
  - OUT to: `/locations` → "NYE catering across Dubai"
  - OUT to: `/inquiry` → "Book NYE catering"
- **CTA recommendations:**
  - Primary CTA button text: `Plan My NYE Event`
  - WhatsApp CTA: `WhatsApp for NYE Availability`
  - WhatsApp prefilled message: `Hi myCHEF, I'm planning a New Year's Eve event in Dubai (gala / yacht / villa) for ___ guests. Date / location: ___. Please send menu options and pricing.`
- **CRO changes:**
  - Hero visual: yacht or villa countdown with fireworks/view.
  - Add "NYE premium dates — limited availability" banner.
  - Show high-ticket package tiers (Gala / Yacht / Villa).
  - Add "midnight service included" trust signal.
  - Cross-sell Christmas + NYE bundle.
  - Add location filter or list (Palm, Marina, Downtown, JBR).
- **Priority:** High

---

## Cross-Page Seasonal SEO & CRO Recommendations

### URL Architecture
- Keep the 8-page seasonal cluster intact. The hub-and-spoke model (`/festive-catering-dubai` → children) is the correct architecture and matches Dish.ae's festive hub approach [source](https://dish.ae/festive-catering/).
- Do **not** create date-stamped URLs (e.g., `/christmas-catering-dubai-2026`); update copy annually on the evergreen URLs to preserve authority.

### Internal Linking
- Every child seasonal page must link back to `/festive-catering-dubai` with descriptive anchor text.
- Add a seasonal sub-menu or sticky sidebar on the festive hub linking to all 7 child pages.
- Cross-link Ramadan → Iftar → Suhoor → Eid to capture the full fasting-to-feast journey.
- Cross-link Christmas → New Year to capture December holiday bundling.

### Content Cadence
- **Ramadan cluster:** Update 8–10 weeks before expected Ramadan start each year; refresh booking windows and menu availability.
- **Eid:** Update 6 weeks before Eid al-Fitr and Eid al-Adha.
- **Diwali:** Update 6 weeks before Diwali.
- **Christmas/NYE:** Update mid-October; add limited availability messaging from November.

### Schema Opportunities
- Add `Offer` schema with price range on package cards.
- Add `FAQPage` schema to each seasonal page (currently may exist; verify and expand).
- Add `Event` schema for seasonal events where relevant.
- Defer `Review` schema until real client reviews exist per T208/T209.

### Conversion Optimization Across All Seasonal Pages
1. **Response-time promise:** Add "Reply in 15 minutes during business hours" near every CTA.
2. **Indicative pricing:** Show "From AED X per person" on every seasonal page to qualify clicks and reduce bounce.
3. **WhatsApp one-tap:** Every CTA should have a WhatsApp fallback with a season-specific prefilled message.
4. **Booking window urgency:** Display season-specific lead times (Ramadan 6–8 weeks, Diwali 4–6 weeks, Christmas/NYE 4–8 weeks).
5. **Trust signals:** Halal sourcing, vetted chefs, background checks, AED 5M liability cover.
6. **Mobile sticky CTA:** "Get a [Seasonal] Quote" sticky bar on mobile.
7. **Lead form minimization:** On seasonal pages, reduce form fields to name, WhatsApp, guest count, date, event type.

### Priority Summary
| Page | Priority |
|------|----------|
| `/ramadan-catering-dubai` | Critical |
| `/iftar-catering-dubai` | Critical |
| `/suhoor-catering-dubai` | Critical |
| `/eid-catering-dubai` | Critical |
| `/diwali-catering-dubai` | Critical |
| `/festive-catering-dubai` | High |
| `/christmas-catering-dubai` | High |
| `/new-year-catering-dubai` | High |
