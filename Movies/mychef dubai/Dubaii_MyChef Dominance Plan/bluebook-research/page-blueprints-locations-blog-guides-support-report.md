# mychef.ae — Locations, Guides, Blog, Chefs & Support Page Blueprints
**Section:** `page-blueprints-locations-blog-guides-support`  
**Date:** 2026-08-20  
**Analyst:** Senior CRO/SEO/UX Research Specialist  
**Scope:** Existing page optimization only (no new pages, no backlink/PR campaigns).
## Executive Summary


1. **Live title tags are already optimized in many places, but CTR triggers are inconsistent.** Location and guide pages front-load keywords well, yet many lack numbers, years, or area-specific modifiers that competitors use (e.g., Splidu’s “from AED 200/pp”, Chef On Demand’s “2026 prices”). Updating titles to include `2026`, price cues and precise location/service modifiers is the fastest CTR win.
2. **Location pages have strong local schema and cross-linking, but secondary location titles are generic.** Pages such as `/locations/jvc` and `/locations/al-barsha` use broad “Catering X Dubai | Private Chef” titles. Adding service/occasion modifiers (family, office, beachfront) will capture more long-tail local searches.
3. **Guide pages are the strongest informational assets.** They already carry `Article` + `FAQPage` schema and internal links. The main opportunity is title-tag front-loading and adding sticky CTAs/table-of-contents to convert readers into inquiries.
4. **Blog cornerstone posts target high-intent queries, but conversion paths are soft.** Posts answer price/location/format questions well; adding inline service links, a key-facts box and a sticky mobile CTA would materially increase qualified inquiries.
5. **Chef profile pages underperform for branded chef searches.** Titles are name-only and H1s are weak. Keyword-rich “Private Chef [Name] Dubai | [Cuisine]” titles and richer `Person` schema (once real chefs are approved) would improve visibility.
6. **Inquiry and Thank-You pages have SEO/value leaks.** The inquiry page ships the site-wide default title and a fragmented H1; fixing this improves both branded conversion searches and post-click trust. The thank-you page can drive referrals immediately after conversion.
7. **Support/experience pages vary in metadata quality.** Pages like `/wellness-meal-prep-dubai` and `/referral-programme` are missing visible H1s; adding them and FAQ/Organization schema will improve indexability and CTR.
8. **Internal linking from informational pages to service/location pages is underused.** Guides and blogs are the natural bridge to commercial pages; contextual links with keyword anchor text should be added systematically.
9. **WhatsApp prefilled messages are mostly generic.** Customising messages by page (location, service, guide topic) will increase inquiry quality and make attribution cleaner.
10. **Mobile CRO on informational pages lags commercial pages.** Blog, guides and several support pages lack a sticky CTA and have tall heroes; adding a sticky WhatsApp/quote bar and shortening hero height will lift mobile conversions.

## Data Availability

- **Google Search Console / GA4 / Microsoft Clarity:** DATA NOT AVAILABLE — access not provided to this agent.
- **Paid keyword tools (Ahrefs, Semrush, etc.):** DATA NOT AVAILABLE — no confirmed subscription.
- **Search volume figures:** DATA NOT AVAILABLE — priority is based on commercial intent and SERP observation, not volume.
- **Sources used:**
  - Live site crawl of `public/sitemap.xml` (206 URLs) via `curl` on 2026-08-20.
  - Local codebase inspection: `app/src/routes.tsx`, `app/src/data/locations.ts`, page components in `app/src/pages/`.
  - Public SERP observations via web search for competitor title/description patterns (sources cited per section).

## A. Location Pages Blueprint

**Overview:** The location hub plus 15 dynamic location pages target `private chef + area` and `catering + area` searches. They already include `LocalBusiness`, `Service` and `FAQPage` schema, nearby-location cross-links and service links. The biggest wins are title-tag specificity, area-specific long-tail coverage and stronger IN-links from service pages.

### Current state summary table

|URL|Current Title|H1|FAQ count|Importance|
|---|---|---|---|---|
|/locations|Catering Locations Dubai \| Private Chef by Area \| myCHEF Dubai|Private Chef & Catering Across Dubai||High|
|/locations/dubai-marina|Private Chef & Catering Dubai Marina \| myCHEF Dubai|Private Chef & Catering Dubai Marina|6|High|
|/locations/downtown-dubai|Private Chef & Catering Downtown Dubai \| myCHEF Dubai|Private Chef & Catering Downtown Dubai|6|High|
|/locations/palm-jumeirah|Private Chef & Catering Palm Jumeirah \| myCHEF Dubai|Private Chef & Catering Palm Jumeirah|6|High|
|/locations/jumeirah|Private Chef & Catering Jumeirah Dubai \| myCHEF Dubai|Private Chef & Catering Jumeirah Dubai|6|High|
|/locations/jbr|Beachfront Catering & Private Chef JBR \| myCHEF Dubai|Private Chef & Catering JBR Dubai|6|Medium|
|/locations/business-bay|Private Chef & Catering Business Bay Dubai \| myCHEF Dubai|Private Chef & Catering Business Bay Dubai|6|High|
|/locations/difc|Corporate Catering & Private Chef DIFC Dubai \| myCHEF Dubai|Corporate Catering & Private Chef DIFC Dubai|6|Medium|
|/locations/emirates-hills|Private Chef & Catering Emirates Hills Dubai \| myCHEF Dubai|Private Chef & Villa Catering Emirates Hills Dubai|6|High|
|/locations/arabian-ranches|Private Chef & Catering Arabian Ranches \| myCHEF Dubai|Family Catering & Private Chef Arabian Ranches Dubai|6|Medium|
|/locations/dubai-hills|Private Chef & Catering Dubai Hills Estate \| myCHEF Dubai|Private Chef & Catering Dubai Hills Dubai|6|Medium|
|/locations/jvc|Catering JVC Dubai \| Private Chef & Events \| myCHEF Dubai|Private Chef & Catering JVC Dubai|6|Medium|
|/locations/jlt|Catering JLT Dubai \| Office & Private Events \| myCHEF Dubai|Private Chef & Catering JLT Dubai|6|Medium|
|/locations/bluewaters-island|Catering Bluewaters Dubai \| Private Chef \| myCHEF Dubai|Private Chef & Catering Bluewaters Dubai|6|Medium|
|/locations/umm-suqeim|Catering Umm Suqeim Dubai \| Private Chef \| myCHEF Dubai|Private Chef & Catering Umm Suqeim Dubai|6|Medium|
|/locations/al-barsha|Catering Al Barsha Dubai \| Private Chef \| myCHEF Dubai|Private Chef & Catering Al Barsha Dubai|6|Medium|


### Location page blueprints

### /locations
**Page type:** Location page
**Primary keyword:** private chef dubai locations
**Secondary keywords:** catering dubai locations, private chef near me dubai, catering by area dubai

**Current metadata** (live, 2026-08-20)
- Title: `Catering Locations Dubai | Private Chef by Area | myCHEF Dubai`
- Meta: `Premium private chef and luxury catering services across Dubai. Palm Jumeirah, Downtown, Dubai Marina, Emirates Hills, JBR, DIFC, Business Bay, JVC & more.`
- H1: `Private Chef & Catering Across Dubai`

**Recommended metadata**
- Title: `Private Chef & Catering Dubai by Location | myCHEF`
- Meta: `Hire a private chef or catering service anywhere in Dubai. We cover Palm Jumeirah, Downtown, Dubai Marina, Emirates Hills, JBR, DIFC, Business Bay & more. Reply in ~15 min.`
- H1: `Private Chef & Catering Across Dubai`

**Reason:** Add a search/filter input by area name above the grid; add short introductory paragraph naming the most searched areas; keep trust strip visible.

**CTA recommendation:** Primary: "Find Your Area"; Secondary: WhatsApp "Hi myCHEF Dubai, I'd like to check if you cover my area (via mychef.ae/locations)"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /locations)
**Priority:** High

**Unique angle to amplify:** 
**Property type note:** 
**Internal links OUT:** link to `/private-chef-dubai`, `/catering-dubai`, relevant occasion pages (e.g., `/birthday-catering-dubai`, `/yachts`), and nearby `/locations/*` pages.
**Internal links IN:** add links from `/yachts`, `/villas-private-residences`, `/corporate` and `/events` to this location page with anchor text containing the location name.
**CRO change:** Keep TrustSignalStrip under hero; add a visible ‘Typical 15-min reply’ line near CTA; reduce hero height on mobile.

### /locations/dubai-marina
**Page type:** Location page
**Primary keyword:** private chef dubai marina
**Secondary keywords:** yacht catering dubai marina, private chef marina walk, dubai marina dinner party, dubai marina catering

**Current metadata** (live, 2026-08-20)
- Title: `Private Chef & Catering Dubai Marina | myCHEF Dubai`
- Meta: `Private chef & catering in Dubai Marina from AED 700pp — villa dining, events and bespoke menus with vetted chefs. Serving Marina Walk apartment towers. Request a proposal.`
- H1: `Private Chef & Catering Dubai Marina`

**Recommended metadata**
- Title: `Private Chef Dubai Marina | Yacht & Penthouse Catering | myCHEF`
- Meta: `Hire a private chef in Dubai Marina. Yacht parties, penthouse dinners & Marina Walk events with tailored menus, setup and cleanup. Quote in 15 min.`
- H1: `Private Chef & Catering Dubai Marina`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Check Marina Availability"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I'd like a quote for a private chef / catering in Dubai Marina
**Priority:** High

**Unique angle to amplify:** Yacht-ready private chef and catering for Dubai Marina, with dedicated marine delivery and high-rise concierge coordination.
**Property type note:** High-rise apartments, luxury penthouses and serviced residences; no villas.
**Internal links OUT:** link to `/private-chef-dubai`, `/catering-dubai`, relevant occasion pages (e.g., `/birthday-catering-dubai`, `/yachts`), and nearby `/locations/*` pages.
**Internal links IN:** add links from `/yachts`, `/villas-private-residences`, `/corporate` and `/events` to this location page with anchor text containing the location name.
**CRO change:** Keep TrustSignalStrip under hero; add a visible ‘Typical 15-min reply’ line near CTA; reduce hero height on mobile.

### /locations/downtown-dubai
**Page type:** Location page
**Primary keyword:** private chef downtown dubai
**Secondary keywords:** corporate catering downtown dubai, penthouse dinner downtown dubai, burj khalifa private dining

**Current metadata** (live, 2026-08-20)
- Title: `Private Chef & Catering Downtown Dubai | myCHEF Dubai`
- Meta: `Private chef & catering in Downtown Dubai from AED 700pp — villa dining, events and bespoke menus with vetted chefs. Serving Burj Khalifa residences. Request a proposal.`
- H1: `Private Chef & Catering Downtown Dubai`

**Recommended metadata**
- Title: `Private Chef Downtown Dubai | Penthouse & Corporate Dining | myCHEF`
- Meta: `Private chef and corporate catering in Downtown Dubai. Penthouse dinners, boardroom lunches and Burj Khalifa views. Request a bespoke quote.`
- H1: `Private Chef & Catering Downtown Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Plan My Downtown Event"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I'd like a quote for catering in Downtown Dubai
**Priority:** High

**Unique angle to amplify:** Fine dining catering with Burj Khalifa views for penthouses, corporate events and private celebrations in Downtown Dubai.
**Property type note:** Luxury high-rise apartments, serviced residences and corporate offices; no villas.
**Internal links OUT:** link to `/private-chef-dubai`, `/catering-dubai`, relevant occasion pages (e.g., `/birthday-catering-dubai`, `/yachts`), and nearby `/locations/*` pages.
**Internal links IN:** add links from `/yachts`, `/villas-private-residences`, `/corporate` and `/events` to this location page with anchor text containing the location name.
**CRO change:** Keep TrustSignalStrip under hero; add a visible ‘Typical 15-min reply’ line near CTA; reduce hero height on mobile.

### /locations/palm-jumeirah
**Page type:** Location page
**Primary keyword:** private chef palm jumeirah
**Secondary keywords:** villa catering palm jumeirah, beach bbq palm jumeirah, luxury catering palm jumeirah

**Current metadata** (live, 2026-08-20)
- Title: `Private Chef & Catering Palm Jumeirah | myCHEF Dubai`
- Meta: `Private chef & catering in Palm Jumeirah from AED 700pp — villa dining, events and bespoke menus with vetted chefs. Serving The Fronds (A–M) beach villas. Request a proposal.`
- H1: `Private Chef & Catering Palm Jumeirah`

**Recommended metadata**
- Title: `Private Chef Palm Jumeirah | Villa & Yacht Catering | myCHEF`
- Meta: `Hire a private chef for your Palm Jumeirah villa or yacht. Seven-course dining, beach BBQs and discreet service. Bespoke quote in 15 min.`
- H1: `Private Chef & Catering Palm Jumeirah`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Book Palm Jumeirah Chef"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I'd like a quote for a private chef / catering in Palm Jumeirah
**Priority:** High

**Unique angle to amplify:** Discreet seven-course villa dining and private chef service for Palm Jumeirah\'s most exclusive addresses.
**Property type note:** Ultra-luxury villas on The Fronds, apartments on The Trunk and hotel residences.
**Internal links OUT:** link to `/private-chef-dubai`, `/catering-dubai`, relevant occasion pages (e.g., `/birthday-catering-dubai`, `/yachts`), and nearby `/locations/*` pages.
**Internal links IN:** add links from `/yachts`, `/villas-private-residences`, `/corporate` and `/events` to this location page with anchor text containing the location name.
**CRO change:** Keep TrustSignalStrip under hero; add a visible ‘Typical 15-min reply’ line near CTA; reduce hero height on mobile.

### /locations/jumeirah
**Page type:** Location page
**Primary keyword:** private chef jumeirah dubai
**Secondary keywords:** beachfront villa dining jumeirah, family catering jumeirah, garden party catering dubai

**Current metadata** (live, 2026-08-20)
- Title: `Private Chef & Catering Jumeirah Dubai | myCHEF Dubai`
- Meta: `Private chef & catering in Jumeirah from AED 700pp — villa dining, events and bespoke menus with vetted chefs. Serving beachside villas off Jumeirah Beach Road. Request a proposal.`
- H1: `Private Chef & Catering Jumeirah Dubai`

**Recommended metadata**
- Title: `Private Chef Jumeirah Dubai | Beachfront Villa Dining | myCHEF`
- Meta: `Private chef and villa catering in Jumeirah. Beachfront dinners, family brunches and garden parties with tailored menus. Request a quote.`
- H1: `Private Chef & Catering Jumeirah Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Plan My Jumeirah Dinner"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I'd like a quote for catering in Jumeirah Dubai
**Priority:** High

**Unique angle to amplify:** Beachfront private chef and villa dining for Jumeirah\'s coastal homes and family celebrations.
**Property type note:** Beachfront villas, luxury compounds and low-rise apartments; no high-rise towers.
**Internal links OUT:** link to `/private-chef-dubai`, `/catering-dubai`, relevant occasion pages (e.g., `/birthday-catering-dubai`, `/yachts`), and nearby `/locations/*` pages.
**Internal links IN:** add links from `/yachts`, `/villas-private-residences`, `/corporate` and `/events` to this location page with anchor text containing the location name.
**CRO change:** Keep TrustSignalStrip under hero; add a visible ‘Typical 15-min reply’ line near CTA; reduce hero height on mobile.

### /locations/jbr
**Page type:** Location page
**Primary keyword:** private chef jbr dubai
**Secondary keywords:** beachfront catering jbr, birthday catering jbr, apartment private chef jbr

**Current metadata** (live, 2026-08-20)
- Title: `Beachfront Catering & Private Chef JBR | myCHEF Dubai`
- Meta: `Private chef & catering in JBR from AED 700pp — villa dining, events and bespoke menus with vetted chefs. Serving Jumeirah Beach Residence towers. Request a proposal.`
- H1: `Private Chef & Catering JBR Dubai`

**Recommended metadata**
- Title: `Private Chef JBR Dubai | Beachfront Catering & Events | myCHEF`
- Meta: `Beachfront catering and private chef in JBR Dubai. Birthdays, apartment dinners and sunset canapés. Tailored menus and full service. Quote today.`
- H1: `Private Chef & Catering JBR Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Book JBR Catering"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I'd like a quote for catering in JBR Dubai
**Priority:** Medium-High

**Unique angle to amplify:** Beachfront luxury catering in JBR for sandy birthdays, apartment dinners and sunset gatherings by the Arabian Gulf.
**Property type note:** Apartments, penthouses and serviced residences; no villas.
**Internal links OUT:** link to `/private-chef-dubai`, `/catering-dubai`, relevant occasion pages (e.g., `/birthday-catering-dubai`, `/yachts`), and nearby `/locations/*` pages.
**Internal links IN:** add links from `/yachts`, `/villas-private-residences`, `/corporate` and `/events` to this location page with anchor text containing the location name.
**CRO change:** Keep TrustSignalStrip under hero; add a visible ‘Typical 15-min reply’ line near CTA; reduce hero height on mobile.

### /locations/business-bay
**Page type:** Location page
**Primary keyword:** corporate catering business bay dubai
**Secondary keywords:** private chef business bay, office lunch business bay, canal-front catering dubai

**Current metadata** (live, 2026-08-20)
- Title: `Private Chef & Catering Business Bay Dubai | myCHEF Dubai`
- Meta: `Private chef & catering in Business Bay from AED 700pp — villa dining, events and bespoke menus with vetted chefs. Serving Dubai Canal apartment towers. Request a proposal.`
- H1: `Private Chef & Catering Business Bay Dubai`

**Recommended metadata**
- Title: `Corporate Catering Business Bay Dubai | Private Chef | myCHEF`
- Meta: `Corporate catering and private chef services in Business Bay. Boardroom lunches, office events and canal-front dining. Tailored quote in 15 min.`
- H1: `Private Chef & Catering Business Bay Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Business Bay Quote"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I'd like a quote for corporate catering in Business Bay Dubai
**Priority:** Medium-High

**Unique angle to amplify:** Canal-front corporate dining — from tower boardrooms to waterfront venues in Dubai's busiest business district.
**Property type note:** Office towers, Grade A commercial buildings, residential high-rises and canal-front mixed-use developments.
**Internal links OUT:** link to `/private-chef-dubai`, `/catering-dubai`, relevant occasion pages (e.g., `/birthday-catering-dubai`, `/yachts`), and nearby `/locations/*` pages.
**Internal links IN:** add links from `/yachts`, `/villas-private-residences`, `/corporate` and `/events` to this location page with anchor text containing the location name.
**CRO change:** Keep TrustSignalStrip under hero; add a visible ‘Typical 15-min reply’ line near CTA; reduce hero height on mobile.

### /locations/difc
**Page type:** Location page
**Primary keyword:** corporate catering difc dubai
**Secondary keywords:** private chef difc, boardroom lunch difc, financial district catering dubai

**Current metadata** (live, 2026-08-20)
- Title: `Corporate Catering & Private Chef DIFC Dubai | myCHEF Dubai`
- Meta: `Private chef & catering in DIFC from AED 700pp — villa dining, events and bespoke menus with vetted chefs. Serving Gate Village and the DIFC art district. Request a proposal.`
- H1: `Corporate Catering & Private Chef DIFC Dubai`

**Recommended metadata**
- Title: `Corporate Catering DIFC Dubai | Boardroom Private Chef | myCHEF`
- Meta: `Corporate catering and private chef in DIFC. Power lunches, boardroom dining and financial district events. Discreet, timely service. Quote now.`
- H1: `Corporate Catering & Private Chef DIFC Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "DIFC Catering Quote"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I'd like a quote for corporate catering in DIFC Dubai
**Priority:** Medium-High

**Unique angle to amplify:** 60-minute power lunches and discreet boardroom dining for Dubai\'s financial district.
**Property type note:** Office towers in Gate Village and Gate District, with limited residential units in Index Tower and DIFC Living.
**Internal links OUT:** link to `/private-chef-dubai`, `/catering-dubai`, relevant occasion pages (e.g., `/birthday-catering-dubai`, `/yachts`), and nearby `/locations/*` pages.
**Internal links IN:** add links from `/yachts`, `/villas-private-residences`, `/corporate` and `/events` to this location page with anchor text containing the location name.
**CRO change:** Keep TrustSignalStrip under hero; add a visible ‘Typical 15-min reply’ line near CTA; reduce hero height on mobile.

### /locations/emirates-hills
**Page type:** Location page
**Primary keyword:** private chef emirates hills
**Secondary keywords:** villa catering emirates hills, luxury private dining emirates hills, family celebration emirates hills

**Current metadata** (live, 2026-08-20)
- Title: `Private Chef & Catering Emirates Hills Dubai | myCHEF Dubai`
- Meta: `Private chef & catering in Emirates Hills from AED 700pp — villa dining, events and bespoke menus with vetted chefs. Serving gated mansions across the Sectors (E, L, W and more). Request a proposal.`
- H1: `Private Chef & Villa Catering Emirates Hills Dubai`

**Recommended metadata**
- Title: `Private Chef Emirates Hills | Luxury Villa Catering | myCHEF`
- Meta: `Private chef and luxury villa catering in Emirates Hills. Discreet multi-course dining, BBQs and family celebrations. Bespoke quote.`
- H1: `Private Chef & Villa Catering Emirates Hills Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Emirates Hills Quote"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I'd like a quote for a private chef in Emirates Hills Dubai
**Priority:** High

**Unique angle to amplify:** Ultra-discreet villa dining for Dubai\'s most exclusive addresses around Montgomerie Golf Course.
**Property type note:** Ultra-luxury villas and mansions only, with no apartments or townhouses.
**Internal links OUT:** link to `/private-chef-dubai`, `/catering-dubai`, relevant occasion pages (e.g., `/birthday-catering-dubai`, `/yachts`), and nearby `/locations/*` pages.
**Internal links IN:** add links from `/yachts`, `/villas-private-residences`, `/corporate` and `/events` to this location page with anchor text containing the location name.
**CRO change:** Keep TrustSignalStrip under hero; add a visible ‘Typical 15-min reply’ line near CTA; reduce hero height on mobile.

### /locations/arabian-ranches
**Page type:** Location page
**Primary keyword:** private chef arabian ranches
**Secondary keywords:** family catering arabian ranches, bbq catering arabian ranches, villa dining arabian ranches

**Current metadata** (live, 2026-08-20)
- Title: `Private Chef & Catering Arabian Ranches | myCHEF Dubai`
- Meta: `Private chef & catering in Arabian Ranches from AED 700pp — villa dining, events and bespoke menus with vetted chefs. Serving Arabian Ranches 1, 2 and 3. Request a proposal.`
- H1: `Family Catering & Private Chef Arabian Ranches Dubai`

**Recommended metadata**
- Title: `Private Chef Arabian Ranches | Family BBQ Catering | myCHEF`
- Meta: `Private chef and family catering in Arabian Ranches. Villa dinners, BBQs and kids' parties with tailored menus. Request a quote.`
- H1: `Family Catering & Private Chef Arabian Ranches Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Ranches Event Quote"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I'd like a quote for catering in Arabian Ranches Dubai
**Priority:** Medium

**Unique angle to amplify:** Trusted family catering for Arabian Ranches — from villa garden BBQs to community seasonal celebrations.
**Property type note:** Villa-only community across Arabian Ranches 1, 2 and 3 with mature landscaping and community parks.
**Internal links OUT:** link to `/private-chef-dubai`, `/catering-dubai`, relevant occasion pages (e.g., `/birthday-catering-dubai`, `/yachts`), and nearby `/locations/*` pages.
**Internal links IN:** add links from `/yachts`, `/villas-private-residences`, `/corporate` and `/events` to this location page with anchor text containing the location name.
**CRO change:** Keep TrustSignalStrip under hero; add a visible ‘Typical 15-min reply’ line near CTA; reduce hero height on mobile.

### /locations/dubai-hills
**Page type:** Location page
**Primary keyword:** private chef dubai hills
**Secondary keywords:** villa catering dubai hills, golf event catering dubai, family dinner dubai hills

**Current metadata** (live, 2026-08-20)
- Title: `Private Chef & Catering Dubai Hills Estate | myCHEF Dubai`
- Meta: `Private chef & catering in Dubai Hills from AED 700pp — villa dining, events and bespoke menus with vetted chefs. Serving Dubai Hills Estate villas and mansions. Request a proposal.`
- H1: `Private Chef & Catering Dubai Hills Dubai`

**Recommended metadata**
- Title: `Private Chef Dubai Hills | Villa & Golf Event Catering | myCHEF`
- Meta: `Private chef and villa catering in Dubai Hills. Golf event dining, family celebrations and bespoke menus. Quote in 15 min.`
- H1: `Private Chef & Catering Dubai Hills Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Dubai Hills Quote"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I'd like a quote for catering in Dubai Hills Dubai
**Priority:** Medium

**Unique angle to amplify:** Dubai Hills Estate's family luxury caterer — seven-course fine dining for villa gardens and golf events.
**Property type note:** Villas, townhouses and apartments across Sidra, Maple, Golf Place, Park Ridge, Acacia and Mulberry.
**Internal links OUT:** link to `/private-chef-dubai`, `/catering-dubai`, relevant occasion pages (e.g., `/birthday-catering-dubai`, `/yachts`), and nearby `/locations/*` pages.
**Internal links IN:** add links from `/yachts`, `/villas-private-residences`, `/corporate` and `/events` to this location page with anchor text containing the location name.
**CRO change:** Keep TrustSignalStrip under hero; add a visible ‘Typical 15-min reply’ line near CTA; reduce hero height on mobile.

### /locations/jvc
**Page type:** Location page
**Primary keyword:** private chef jvc dubai
**Secondary keywords:** catering jvc dubai, family events jvc, apartment private dining jvc

**Current metadata** (live, 2026-08-20)
- Title: `Catering JVC Dubai | Private Chef & Events | myCHEF Dubai`
- Meta: `Private chef & catering in JVC from AED 700pp — villa dining, events and bespoke menus with vetted chefs. Serving Jumeirah Village Circle townhouses. Request a proposal.`
- H1: `Private Chef & Catering JVC Dubai`

**Recommended metadata**
- Title: `Private Chef JVC Dubai | Family Catering & Events | myCHEF`
- Meta: `Private chef and catering in JVC Dubai. Family dinners, apartment gatherings and small events with tailored menus. Request a quote.`
- H1: `Private Chef & Catering JVC Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "JVC Quote"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I'd like a quote for catering in JVC Dubai
**Priority:** Medium

**Unique angle to amplify:** Premium family catering tailored to JVC's fast-growing community of young families and home entertainers.
**Property type note:** Apartments, townhouses and villas across landscaped community clusters.
**Internal links OUT:** link to `/private-chef-dubai`, `/catering-dubai`, relevant occasion pages (e.g., `/birthday-catering-dubai`, `/yachts`), and nearby `/locations/*` pages.
**Internal links IN:** add links from `/yachts`, `/villas-private-residences`, `/corporate` and `/events` to this location page with anchor text containing the location name.
**CRO change:** Keep TrustSignalStrip under hero; add a visible ‘Typical 15-min reply’ line near CTA; reduce hero height on mobile.

### /locations/jlt
**Page type:** Location page
**Primary keyword:** private chef jlt dubai
**Secondary keywords:** office catering jlt, apartment private dining jlt, lakeside catering dubai

**Current metadata** (live, 2026-08-20)
- Title: `Catering JLT Dubai | Office & Private Events | myCHEF Dubai`
- Meta: `Private chef & catering in JLT from AED 700pp — villa dining, events and bespoke menus with vetted chefs. Serving Jumeirah Lake Towers clusters around the lakes. Request a proposal.`
- H1: `Private Chef & Catering JLT Dubai`

**Recommended metadata**
- Title: `Private Chef JLT Dubai | Office & Apartment Catering | myCHEF`
- Meta: `Private chef and office catering in JLT Dubai. Apartment dinners, corporate lunches and lakeside events. Tailored quote in 15 min.`
- H1: `Private Chef & Catering JLT Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "JLT Quote"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I'd like a quote for catering in JLT Dubai
**Priority:** Medium

**Unique angle to amplify:** Lakeside private chef and corporate catering built for JLT's mix of DMCC offices, high-rise residences and outdoor spaces.
**Property type note:** Mixed-use towers with apartments, offices and hotel residences around three lakes.
**Internal links OUT:** link to `/private-chef-dubai`, `/catering-dubai`, relevant occasion pages (e.g., `/birthday-catering-dubai`, `/yachts`), and nearby `/locations/*` pages.
**Internal links IN:** add links from `/yachts`, `/villas-private-residences`, `/corporate` and `/events` to this location page with anchor text containing the location name.
**CRO change:** Keep TrustSignalStrip under hero; add a visible ‘Typical 15-min reply’ line near CTA; reduce hero height on mobile.

### /locations/bluewaters-island
**Page type:** Location page
**Primary keyword:** private chef bluewaters dubai
**Secondary keywords:** apartment dining bluewaters, luxury catering bluewaters, private chef bluewaters island

**Current metadata** (live, 2026-08-20)
- Title: `Catering Bluewaters Dubai | Private Chef | myCHEF Dubai`
- Meta: `Private chef & catering in Bluewaters Island from AED 700pp — villa dining, events and bespoke menus with vetted chefs. Serving Bluewaters Residences apartments and penthouses. Request a proposal.`
- H1: `Private Chef & Catering Bluewaters Dubai`

**Recommended metadata**
- Title: `Private Chef Bluewaters Dubai | Apartment Dining | myCHEF`
- Meta: `Private chef and luxury dining in Bluewaters Island. Apartment dinners, small celebrations and Ain Dubai views. Bespoke menus. Quote today.`
- H1: `Private Chef & Catering Bluewaters Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Bluewaters Quote"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I'd like a quote for a private chef in Bluewaters Dubai
**Priority:** Medium

**Unique angle to amplify:** Exclusive private chef dining for Bluewaters residents and visitors, designed around the island's luxury apartments, Ain Dubai views and short-stay lifestyle.
**Property type note:** Luxury apartments and serviced residences on an iconic waterfront island.
**Internal links OUT:** link to `/private-chef-dubai`, `/catering-dubai`, relevant occasion pages (e.g., `/birthday-catering-dubai`, `/yachts`), and nearby `/locations/*` pages.
**Internal links IN:** add links from `/yachts`, `/villas-private-residences`, `/corporate` and `/events` to this location page with anchor text containing the location name.
**CRO change:** Keep TrustSignalStrip under hero; add a visible ‘Typical 15-min reply’ line near CTA; reduce hero height on mobile.

### /locations/umm-suqeim
**Page type:** Location page
**Primary keyword:** private chef umm suqeim dubai
**Secondary keywords:** beach villa catering umm suqeim, family dinner umm suqeim, private dining umm suqeim

**Current metadata** (live, 2026-08-20)
- Title: `Catering Umm Suqeim Dubai | Private Chef | myCHEF Dubai`
- Meta: `Private chef & catering in Umm Suqeim from AED 700pp — villa dining, events and bespoke menus with vetted chefs. Serving beachside villas near the Burj Al Arab. Request a proposal.`
- H1: `Private Chef & Catering Umm Suqeim Dubai`

**Recommended metadata**
- Title: `Private Chef Umm Suqeim Dubai | Beach Villa Dining | myCHEF`
- Meta: `Private chef and beach villa catering in Umm Suqeim. Family dinners, seafood menus and relaxed entertaining. Request a bespoke quote.`
- H1: `Private Chef & Catering Umm Suqeim Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Umm Suqeim Quote"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I'd like a quote for catering in Umm Suqeim Dubai
**Priority:** Medium

**Unique angle to amplify:** Beachfront villa private dining for Umm Suqeim's established coastal community, with menus and service designed for garden, pool and shoreline settings.
**Property type note:** Beachfront villas and luxury compounds with private gardens and pools.
**Internal links OUT:** link to `/private-chef-dubai`, `/catering-dubai`, relevant occasion pages (e.g., `/birthday-catering-dubai`, `/yachts`), and nearby `/locations/*` pages.
**Internal links IN:** add links from `/yachts`, `/villas-private-residences`, `/corporate` and `/events` to this location page with anchor text containing the location name.
**CRO change:** Keep TrustSignalStrip under hero; add a visible ‘Typical 15-min reply’ line near CTA; reduce hero height on mobile.

### /locations/al-barsha
**Page type:** Location page
**Primary keyword:** private chef al barsha dubai
**Secondary keywords:** home catering al barsha, office catering al barsha, apartment private dining al barsha

**Current metadata** (live, 2026-08-20)
- Title: `Catering Al Barsha Dubai | Private Chef | myCHEF Dubai`
- Meta: `Private chef & catering in Al Barsha from AED 700pp — villa dining, events and bespoke menus with vetted chefs. Serving Al Barsha 1, 2 and 3. Request a proposal.`
- H1: `Private Chef & Catering Al Barsha Dubai`

**Recommended metadata**
- Title: `Private Chef Al Barsha Dubai | Home & Office Catering | myCHEF`
- Meta: `Private chef and catering in Al Barsha. Home dinners, office lunches and flexible menus for apartments and villas. Quote in 15 min.`
- H1: `Private Chef & Catering Al Barsha Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Al Barsha Quote"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I'd like a quote for catering in Al Barsha Dubai
**Priority:** Medium

**Unique angle to amplify:** Flexible private chef and event catering tailored to Al Barsha's diverse mix of apartments, villas, hotel residences and local businesses.
**Property type note:** Mixed residential area with apartments, villas and hotel apartments near Mall of the Emirates.
**Internal links OUT:** link to `/private-chef-dubai`, `/catering-dubai`, relevant occasion pages (e.g., `/birthday-catering-dubai`, `/yachts`), and nearby `/locations/*` pages.
**Internal links IN:** add links from `/yachts`, `/villas-private-residences`, `/corporate` and `/events` to this location page with anchor text containing the location name.
**CRO change:** Keep TrustSignalStrip under hero; add a visible ‘Typical 15-min reply’ line near CTA; reduce hero height on mobile.

## B. Guides Blueprint

**Overview:** The guides hub and 15 guide pages cover price, planning, checklists and comparisons. Most have `Article` + `FAQPage` schema and strong internal links. CTR wins come from title-tag front-loading and conversion wins from sticky CTAs/tables of contents.

### Current state summary table

|URL|Current Title|H1|FAQ count|Importance|
|---|---|---|---|---|
|/buffet-vs-plated-dubai|Buffet vs Plated Dubai: Which Catering Style Wins? \| myCHEF Dubai|Buffet vs Plated Service: Choosing the Right Format in Dubai|6|Medium|
|/corporate-catering-checklist-dubai|Corporate Catering Checklist Dubai \| myCHEF Dubai|Corporate Catering Checklist for Dubai Businesses|6|Medium|
|/dubai-catering-prices-guide|Catering Prices in Dubai: The Published Price List \| myCHEF Dubai|Dubai Catering Prices Guide: What to Budget for Your Event|6|Medium|
|/dubai-event-catering-price-guide-2026|Dubai Event Catering Prices 2026 \| myCHEF Dubai|Dubai Event Catering Price Guide 2026||Medium|
|/dubai-food-trends-report-2026|Dubai Food Trends Report 2026: Catering Trends 2026 \| myCHEF|Dubai Food Trends Report 2026|6|Medium|
|/guide/private-dining-dubai|Private Dining in Dubai: The Complete Guide \| myCHEF|The Complete Guide to Private Dining in Dubai|7|Medium|
|/guides|Catering Guides Dubai \| Prices, Checklists & Planning \| myCHEF Dubai|Catering Guides for Dubai||Medium|
|/how-to-choose-caterer-dubai|How to Choose Caterer Dubai: A Practical Guide \| myCHEF Dubai|How to Choose the Right Caterer in Dubai|6|Medium|
|/luxury-dinner-planning-guide-dubai|Luxury Dinner Planning Guide Dubai: How to Plan One \| myCHEF Dubai|Luxury Dinner Planning Guide for Dubai|6|Medium|
|/private-chef-vs-catering-dubai|Private Chef vs Catering in Dubai: Your Private Chef vs Dubai Guide (2026) \| myCHEF Dubai|Private Chef vs Catering: What Works Best in Dubai?|6|Medium|
|/ramadan-catering-guide-dubai|Ramadan Guide Dubai: Iftar & Suhoor Catering Planning \| myCHEF|Ramadan Catering Guide for Dubai: Iftar, Suhoor & Eid|6|Medium|
|/villa-catering-ideas-dubai|Villa Catering Ideas Dubai: 12 Formats That Work at Home \| myCHEF|Villa Catering Ideas for Dubai Homes and Residences|6|Medium|
|/wedding-catering-checklist-dubai|Wedding Catering Checklist Dubai \| myCHEF Dubai|Wedding Catering Checklist for Dubai Celebrations|6|Medium|
|/wedding-catering-menu-planning-dubai|Wedding Menu Planning Dubai: How to Build the Menu \| myCHEF|Wedding Catering Menu Planning Guide for Dubai|8|Medium|
|/yacht-catering-checklist-dubai|Yacht Catering Checklist Dubai \| myCHEF Dubai|The Ultimate Dubai Yacht Catering Checklist|6|Medium|
|/yacht-catering-guide-dubai|Yacht Catering Guide Dubai: Menus, Costs and Logistics \| myCHEF|Yacht Catering Guide for Dubai Cruises and Celebrations|6|Medium|

### Guide page blueprints

### /buffet-vs-plated-dubai
**Page type:** Guide page
**Primary keyword:** buffet vs plated service dubai
**Secondary keywords:** buffet or plated wedding dubai, dinner service style dubai, catering format dubai

**Current metadata** (live, 2026-08-20)
- Title: `Buffet vs Plated Dubai: Which Catering Style Wins? | myCHEF Dubai`
- Meta: `Buffet vs plated catering in Dubai: compare atmosphere, variety, cost, staffing, and venue fit. Learn when to choose each or combine both formats.`
- H1: `Buffet vs Plated Service: Choosing the Right Format in Dubai`

**Recommended metadata**
- Title: `Buffet vs Plated Service Dubai | Which Suits Your Event? | myCHEF`
- Meta: `Buffet vs plated service in Dubai: pros, cons, venue fit and how to combine both. Choose the right format for your event.`
- H1: `Buffet vs Plated Service: Choosing the Right Format in Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Choose My Format"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /buffet-vs-plated-dubai)
**Priority:** Medium

**Content/CRO:** Add a table of contents for long guides; place a sticky sidebar CTA on desktop and a sticky mobile CTA; refresh `dateModified` quarterly.
**Internal links OUT:** Link to relevant service pages (`/private-chef-dubai`, `/catering-dubai`, `/corporate`, `/yachts`, `/wedding-catering-dubai`) and related guides.
**Internal links IN:** Link from blog posts and service pages using question/keyword anchor text.
**Schema:** Keep `Article` + `FAQPage`; add `HowTo` for checklist guides where applicable.

### /corporate-catering-checklist-dubai
**Page type:** Guide page
**Primary keyword:** corporate catering checklist dubai
**Secondary keywords:** office lunch checklist dubai, corporate event catering plan, conference catering dubai

**Current metadata** (live, 2026-08-20)
- Title: `Corporate Catering Checklist Dubai | myCHEF Dubai`
- Meta: `A corporate catering checklist for Dubai businesses: headcount, dietary needs, format, timing, budget, menu options, service flow, and post-event follow-up.`
- H1: `Corporate Catering Checklist for Dubai Businesses`

**Recommended metadata**
- Title: `Corporate Catering Checklist Dubai | Office & Events | myCHEF`
- Meta: `Corporate catering checklist for Dubai offices and events: headcount, dietary requirements, formats and service flow. Free guide.`
- H1: `Corporate Catering Checklist for Dubai Businesses`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Plan Corporate Event"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /corporate-catering-checklist-dubai)
**Priority:** Medium-High

**Content/CRO:** Add a table of contents for long guides; place a sticky sidebar CTA on desktop and a sticky mobile CTA; refresh `dateModified` quarterly.
**Internal links OUT:** Link to relevant service pages (`/private-chef-dubai`, `/catering-dubai`, `/corporate`, `/yachts`, `/wedding-catering-dubai`) and related guides.
**Internal links IN:** Link from blog posts and service pages using question/keyword anchor text.
**Schema:** Keep `Article` + `FAQPage`; add `HowTo` for checklist guides where applicable.

### /dubai-catering-prices-guide
**Page type:** Guide page
**Primary keyword:** dubai catering prices
**Secondary keywords:** catering cost per person dubai, private chef price dubai, buffet price dubai, how much catering dubai

**Current metadata** (live, 2026-08-20)
- Title: `Catering Prices in Dubai: The Published Price List | myCHEF Dubai`
- Meta: `Dubai catering prices per person in 2026: private chef, canapés, buffet, plated dinner, BBQ, and yacht catering. Learn what affects cost and how to get an accurate quote.`
- H1: `Dubai Catering Prices Guide: What to Budget for Your Event`

**Recommended metadata**
- Title: `Dubai Catering Prices 2026 | Per-Person Cost Guide | myCHEF`
- Meta: `Dubai catering prices per person in 2026: private chef AED 350–650, canapés AED 180–350, buffet AED 220–420, plated dinner, BBQ and yacht. Get a custom quote.`
- H1: `Dubai Catering Prices Guide: What to Budget for Your Event`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Get My Custom Quote"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /dubai-catering-prices-guide)
**Priority:** Critical

**Content/CRO:** Add a table of contents for long guides; place a sticky sidebar CTA on desktop and a sticky mobile CTA; refresh `dateModified` quarterly.
**Internal links OUT:** Link to relevant service pages (`/private-chef-dubai`, `/catering-dubai`, `/corporate`, `/yachts`, `/wedding-catering-dubai`) and related guides.
**Internal links IN:** Link from blog posts and service pages using question/keyword anchor text.
**Schema:** Keep `Article` + `FAQPage`; add `HowTo` for checklist guides where applicable.

### /dubai-event-catering-price-guide-2026
**Page type:** Guide page
**Primary keyword:** event catering prices dubai 2026
**Secondary keywords:** wedding catering cost dubai, corporate event catering prices dubai, yacht party catering cost dubai

**Current metadata** (live, 2026-08-20)
- Title: `Dubai Event Catering Prices 2026 | myCHEF Dubai`
- Meta: `Honest Dubai event catering prices for 2026: per-person ranges for weddings, corporate events, yacht catering, BBQ, buffet, and plated dinners. Plus factors that affect cost.`
- H1: `Dubai Event Catering Price Guide 2026`

**Recommended metadata**
- Title: `Event Catering Prices Dubai 2026 | Wedding, Corporate & Yacht | myCHEF`
- Meta: `Event catering prices in Dubai for 2026: weddings, corporate events, yacht parties and galas. Per-person and total budgets with transparent quoting.`
- H1: `Event Catering Price Guide 2026`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Get Event Quote"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /dubai-event-catering-price-guide-2026)
**Priority:** High

**Content/CRO:** Add a table of contents for long guides; place a sticky sidebar CTA on desktop and a sticky mobile CTA; refresh `dateModified` quarterly.
**Internal links OUT:** Link to relevant service pages (`/private-chef-dubai`, `/catering-dubai`, `/corporate`, `/yachts`, `/wedding-catering-dubai`) and related guides.
**Internal links IN:** Link from blog posts and service pages using question/keyword anchor text.
**Schema:** Keep `Article` + `FAQPage`; add `HowTo` for checklist guides where applicable.

### /dubai-food-trends-report-2026
**Page type:** Guide page
**Primary keyword:** dubai food trends 2026
**Secondary keywords:** catering trends dubai 2026, private dining trends dubai, food trends uae

**Current metadata** (live, 2026-08-20)
- Title: `Dubai Food Trends Report 2026: Catering Trends 2026 | myCHEF`
- Meta: `The Dubai catering trends shaping events in 2026: local sourcing, inclusive menus, chef-led tasting experiences, global-Dubai cuisine, live stations and non-alcoholic pairings.`
- H1: `Dubai Food Trends Report 2026`

**Recommended metadata**
- Title: `Dubai Food Trends Report 2026 | Catering Insights | myCHEF`
- Meta: `Dubai food and catering trends for 2026: menus, formats, dietary shifts and event styles shaping private dining in the UAE.`
- H1: `Dubai Food Trends Report 2026`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Request Trend Menu"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /dubai-food-trends-report-2026)
**Priority:** Medium

**Content/CRO:** Add a table of contents for long guides; place a sticky sidebar CTA on desktop and a sticky mobile CTA; refresh `dateModified` quarterly.
**Internal links OUT:** Link to relevant service pages (`/private-chef-dubai`, `/catering-dubai`, `/corporate`, `/yachts`, `/wedding-catering-dubai`) and related guides.
**Internal links IN:** Link from blog posts and service pages using question/keyword anchor text.
**Schema:** Keep `Article` + `FAQPage`; add `HowTo` for checklist guides where applicable.

### /guide/private-dining-dubai
**Page type:** Guide page
**Primary keyword:** private dining dubai guide
**Secondary keywords:** hire private chef dubai, private dining at home dubai, private chef cost dubai

**Current metadata** (live, 2026-08-20)
- Title: `Private Dining in Dubai: The Complete Guide | myCHEF`
- Meta: `A complete guide to private dining in Dubai: where to host, types of experiences, how to choose a private chef, menu planning, pricing, and FAQs.`
- H1: `The Complete Guide to Private Dining in Dubai`

**Recommended metadata**
- Title: `Private Dining Dubai Guide | Hire a Private Chef | myCHEF`
- Meta: `The complete guide to private dining in Dubai: formats, tastings, pricing, occasions and how to book a private chef.`
- H1: `The Complete Guide to Private Dining in Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Book Private Dining"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /guide/private-dining-dubai)
**Priority:** High

**Content/CRO:** Add a table of contents for long guides; place a sticky sidebar CTA on desktop and a sticky mobile CTA; refresh `dateModified` quarterly.
**Internal links OUT:** Link to relevant service pages (`/private-chef-dubai`, `/catering-dubai`, `/corporate`, `/yachts`, `/wedding-catering-dubai`) and related guides.
**Internal links IN:** Link from blog posts and service pages using question/keyword anchor text.
**Schema:** Keep `Article` + `FAQPage`; add `HowTo` for checklist guides where applicable.

### /guides
**Page type:** Guide page
**Primary keyword:** dubai catering guides
**Secondary keywords:** catering prices dubai guide, wedding catering checklist dubai, how to choose caterer dubai

**Current metadata** (live, 2026-08-20)
- Title: `Catering Guides Dubai | Prices, Checklists & Planning | myCHEF Dubai`
- Meta: `Free Dubai catering guides: prices, wedding and corporate checklists, villa ideas, yacht catering, Ramadan planning, private chef vs catering, and more.`
- H1: `Catering Guides for Dubai`

**Recommended metadata**
- Title: `Dubai Catering Guides | Prices, Checklists & Planning | myCHEF`
- Meta: `Free Dubai catering guides: prices, wedding and corporate checklists, villa ideas, yacht catering, Ramadan, private chef vs catering, and more.`
- H1: `Catering Guides for Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Request a Custom Quote"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /guides)
**Priority:** High

**Content/CRO:** Add a table of contents for long guides; place a sticky sidebar CTA on desktop and a sticky mobile CTA; refresh `dateModified` quarterly.
**Internal links OUT:** Link to relevant service pages (`/private-chef-dubai`, `/catering-dubai`, `/corporate`, `/yachts`, `/wedding-catering-dubai`) and related guides.
**Internal links IN:** Link from blog posts and service pages using question/keyword anchor text.
**Schema:** Keep `Article` + `FAQPage`; add `HowTo` for checklist guides where applicable.

### /how-to-choose-caterer-dubai
**Page type:** Guide page
**Primary keyword:** how to choose a caterer in dubai
**Secondary keywords:** best catering companies dubai, caterer red flags dubai, wedding caterer dubai

**Current metadata** (live, 2026-08-20)
- Title: `How to Choose Caterer Dubai: A Practical Guide | myCHEF Dubai`
- Meta: `Use our 10-point checklist to choose a caterer in Dubai. Covers tastings, licenses, staffing, dietary handling, transparent quotes, venue familiarity, and red flags.`
- H1: `How to Choose the Right Caterer in Dubai`

**Recommended metadata**
- Title: `How to Choose a Caterer in Dubai | 10-Point Checklist | myCHEF`
- Meta: `How to choose a caterer in Dubai: 10-point checklist, red flags, questions to ask and what should be in your quote. Free guide.`
- H1: `How to Choose the Right Caterer in Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Compare myCHEF"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /how-to-choose-caterer-dubai)
**Priority:** High

**Content/CRO:** Add a table of contents for long guides; place a sticky sidebar CTA on desktop and a sticky mobile CTA; refresh `dateModified` quarterly.
**Internal links OUT:** Link to relevant service pages (`/private-chef-dubai`, `/catering-dubai`, `/corporate`, `/yachts`, `/wedding-catering-dubai`) and related guides.
**Internal links IN:** Link from blog posts and service pages using question/keyword anchor text.
**Schema:** Keep `Article` + `FAQPage`; add `HowTo` for checklist guides where applicable.

### /luxury-dinner-planning-guide-dubai
**Page type:** Guide page
**Primary keyword:** luxury dinner planning guide dubai
**Secondary keywords:** fine dining at home dubai, tasting menu home dubai, romantic dinner setup dubai

**Current metadata** (live, 2026-08-20)
- Title: `Luxury Dinner Planning Guide Dubai: How to Plan One | myCHEF Dubai`
- Meta: `Plan a luxury dinner in Dubai: tasting menus, tablescape, wine pairings, private chef, service staff, lighting, music, ambience, and hosting tips.`
- H1: `Luxury Dinner Planning Guide for Dubai`

**Recommended metadata**
- Title: `Luxury Dinner Planning Guide Dubai | At-Home Fine Dining | myCHEF`
- Meta: `Plan a luxury dinner at home in Dubai: tasting menus, tablescape, wine pairings and service details. Bespoke private chef guide.`
- H1: `Luxury Dinner Planning Guide for Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Plan Luxury Dinner"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /luxury-dinner-planning-guide-dubai)
**Priority:** Medium

**Content/CRO:** Add a table of contents for long guides; place a sticky sidebar CTA on desktop and a sticky mobile CTA; refresh `dateModified` quarterly.
**Internal links OUT:** Link to relevant service pages (`/private-chef-dubai`, `/catering-dubai`, `/corporate`, `/yachts`, `/wedding-catering-dubai`) and related guides.
**Internal links IN:** Link from blog posts and service pages using question/keyword anchor text.
**Schema:** Keep `Article` + `FAQPage`; add `HowTo` for checklist guides where applicable.

### /private-chef-vs-catering-dubai
**Page type:** Guide page
**Primary keyword:** private chef vs catering dubai
**Secondary keywords:** hire private chef or caterer dubai, difference private chef catering, which is better dubai

**Current metadata** (live, 2026-08-20)
- Title: `Private Chef vs Catering in Dubai: Your Private Chef vs Dubai Guide (2026) | myCHEF Dubai`
- Meta: `Private chef vs catering in Dubai: compare guest count, service style, cost, and when to choose each. Hybrid options and scale guidance included.`
- H1: `Private Chef vs Catering: What Works Best in Dubai?`

**Recommended metadata**
- Title: `Private Chef vs Catering Dubai | Which Should You Book? | myCHEF`
- Meta: `Compare private chef vs catering in Dubai by group size, occasion, budget and customisation. Find the right fit for your event.`
- H1: `Private Chef vs Catering: What Works Best in Dubai?`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Get Tailored Advice"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /private-chef-vs-catering-dubai)
**Priority:** Medium-High

**Content/CRO:** Add a table of contents for long guides; place a sticky sidebar CTA on desktop and a sticky mobile CTA; refresh `dateModified` quarterly.
**Internal links OUT:** Link to relevant service pages (`/private-chef-dubai`, `/catering-dubai`, `/corporate`, `/yachts`, `/wedding-catering-dubai`) and related guides.
**Internal links IN:** Link from blog posts and service pages using question/keyword anchor text.
**Schema:** Keep `Article` + `FAQPage`; add `HowTo` for checklist guides where applicable.

### /ramadan-catering-guide-dubai
**Page type:** Guide page
**Primary keyword:** ramadan catering guide dubai
**Secondary keywords:** iftar catering dubai, suhoor catering dubai, eid catering dubai, halal ramadan menus

**Current metadata** (live, 2026-08-20)
- Title: `Ramadan Guide Dubai: Iftar & Suhoor Catering Planning | myCHEF`
- Meta: `Ramadan catering guide for Dubai: iftar, suhoor, and Eid menus, timing around sunset and Fajr, halal requirements, large gatherings, and booking timelines.`
- H1: `Ramadan Catering Guide for Dubai: Iftar, Suhoor & Eid`

**Recommended metadata**
- Title: `Ramadan Catering Guide Dubai | Iftar, Suhoor & Eid | myCHEF`
- Meta: `Ramadan catering guide for Dubai: Iftar and Suhoor menus, halal standards, large-group service and cultural timing. Request a quote.`
- H1: `Ramadan Catering Guide for Dubai: Iftar, Suhoor & Eid`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Plan Ramadan Event"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /ramadan-catering-guide-dubai)
**Priority:** High

**Content/CRO:** Add a table of contents for long guides; place a sticky sidebar CTA on desktop and a sticky mobile CTA; refresh `dateModified` quarterly.
**Internal links OUT:** Link to relevant service pages (`/private-chef-dubai`, `/catering-dubai`, `/corporate`, `/yachts`, `/wedding-catering-dubai`) and related guides.
**Internal links IN:** Link from blog posts and service pages using question/keyword anchor text.
**Schema:** Keep `Article` + `FAQPage`; add `HowTo` for checklist guides where applicable.

### /villa-catering-ideas-dubai
**Page type:** Guide page
**Primary keyword:** villa catering ideas dubai
**Secondary keywords:** villa party menu dubai, poolside catering dubai, at home celebration dubai

**Current metadata** (live, 2026-08-20)
- Title: `Villa Catering Ideas Dubai: 12 Formats That Work at Home | myCHEF`
- Meta: `Villa catering ideas for Dubai homes: BBQ, mezze, brunch, canapés, seated dinners, live stations, and dessert tables. Setup tips, staffing, and seasonality advice.`
- H1: `Villa Catering Ideas for Dubai Homes and Residences`

**Recommended metadata**
- Title: `Villa Catering Ideas Dubai | Menus & Setups | myCHEF`
- Meta: `Villa catering ideas for Dubai homes: menu formats, poolside setups, BBQs, canapés and live stations. Plan your at-home celebration.`
- H1: `Villa Catering Ideas for Dubai Homes and Residences`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Plan Villa Event"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /villa-catering-ideas-dubai)
**Priority:** Medium

**Content/CRO:** Add a table of contents for long guides; place a sticky sidebar CTA on desktop and a sticky mobile CTA; refresh `dateModified` quarterly.
**Internal links OUT:** Link to relevant service pages (`/private-chef-dubai`, `/catering-dubai`, `/corporate`, `/yachts`, `/wedding-catering-dubai`) and related guides.
**Internal links IN:** Link from blog posts and service pages using question/keyword anchor text.
**Schema:** Keep `Article` + `FAQPage`; add `HowTo` for checklist guides where applicable.

### /wedding-catering-checklist-dubai
**Page type:** Guide page
**Primary keyword:** wedding catering checklist dubai
**Secondary keywords:** wedding catering timeline dubai, book wedding caterer dubai, wedding catering planning

**Current metadata** (live, 2026-08-20)
- Title: `Wedding Catering Checklist Dubai | myCHEF Dubai`
- Meta: `A wedding catering checklist for Dubai celebrations: timeline, menu decisions, tastings, dietary needs, bar service, cake, rentals, staff, setup, and cleanup.`
- H1: `Wedding Catering Checklist for Dubai Celebrations`

**Recommended metadata**
- Title: `Wedding Catering Checklist Dubai | Month-by-Month | myCHEF`
- Meta: `Month-by-month wedding catering checklist for Dubai: tastings, headcount, dietary needs, service style and final details. Downloadable guide.`
- H1: `Wedding Catering Checklist for Dubai Celebrations`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Start Wedding Planning"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /wedding-catering-checklist-dubai)
**Priority:** High

**Content/CRO:** Add a table of contents for long guides; place a sticky sidebar CTA on desktop and a sticky mobile CTA; refresh `dateModified` quarterly.
**Internal links OUT:** Link to relevant service pages (`/private-chef-dubai`, `/catering-dubai`, `/corporate`, `/yachts`, `/wedding-catering-dubai`) and related guides.
**Internal links IN:** Link from blog posts and service pages using question/keyword anchor text.
**Schema:** Keep `Article` + `FAQPage`; add `HowTo` for checklist guides where applicable.

### /wedding-catering-menu-planning-dubai
**Page type:** Guide page
**Primary keyword:** wedding catering menu planning dubai
**Secondary keywords:** wedding menu ideas dubai, how to plan wedding catering dubai, wedding tasting menu dubai

**Current metadata** (live, 2026-08-20)
- Title: `Wedding Menu Planning Dubai: How to Build the Menu | myCHEF`
- Meta: `Plan a Dubai wedding catering menu: service styles, cuisines, dietary needs, sample menus, and how to work with your caterer. WhatsApp +971 55 174 4849.`
- H1: `Wedding Catering Menu Planning Guide for Dubai`

**Recommended metadata**
- Title: `Wedding Catering Menu Planning Dubai | 2026 Guide | myCHEF`
- Meta: `Plan your Dubai wedding catering menu: guest profiling, tasting, dietary coverage, service style and final timeline. Downloadable checklist inside.`
- H1: `Wedding Catering Menu Planning Guide for Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Plan Wedding Menu"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /wedding-catering-menu-planning-dubai)
**Priority:** High

**Content/CRO:** Add a table of contents for long guides; place a sticky sidebar CTA on desktop and a sticky mobile CTA; refresh `dateModified` quarterly.
**Internal links OUT:** Link to relevant service pages (`/private-chef-dubai`, `/catering-dubai`, `/corporate`, `/yachts`, `/wedding-catering-dubai`) and related guides.
**Internal links IN:** Link from blog posts and service pages using question/keyword anchor text.
**Schema:** Keep `Article` + `FAQPage`; add `HowTo` for checklist guides where applicable.

### /yacht-catering-checklist-dubai
**Page type:** Guide page
**Primary keyword:** yacht catering checklist dubai
**Secondary keywords:** yacht party planning dubai, dubai yacht event checklist, boat catering checklist

**Current metadata** (live, 2026-08-20)
- Title: `Yacht Catering Checklist Dubai | myCHEF Dubai`
- Meta: `Downloadable yacht catering checklist for Dubai. Plan menus, galley logistics, loading, service, and cleanup for yacht events in Dubai Marina and the Arabian Gulf.`
- H1: `The Ultimate Dubai Yacht Catering Checklist`

**Recommended metadata**
- Title: `Yacht Catering Checklist Dubai | Week-by-Week Plan | myCHEF`
- Meta: `Week-by-week yacht catering checklist for Dubai parties and cruises. Menu, logistics, permissions and timing. Printable guide.`
- H1: `The Ultimate Dubai Yacht Catering Checklist`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Plan Yacht Party"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /yacht-catering-checklist-dubai)
**Priority:** Medium-High

**Content/CRO:** Add a table of contents for long guides; place a sticky sidebar CTA on desktop and a sticky mobile CTA; refresh `dateModified` quarterly.
**Internal links OUT:** Link to relevant service pages (`/private-chef-dubai`, `/catering-dubai`, `/corporate`, `/yachts`, `/wedding-catering-dubai`) and related guides.
**Internal links IN:** Link from blog posts and service pages using question/keyword anchor text.
**Schema:** Keep `Article` + `FAQPage`; add `HowTo` for checklist guides where applicable.

### /yacht-catering-guide-dubai
**Page type:** Guide page
**Primary keyword:** yacht catering guide dubai
**Secondary keywords:** yacht party food dubai, dubai marina yacht catering, yacht menu ideas dubai

**Current metadata** (live, 2026-08-20)
- Title: `Yacht Catering Guide Dubai: Menus, Costs and Logistics | myCHEF`
- Meta: `Plan yacht catering in Dubai: galley constraints, canapés, BBQ, buffet, seated menus, Marina and Palm routes, weather, crew coordination, and permits.`
- H1: `Yacht Catering Guide for Dubai Cruises and Celebrations`

**Recommended metadata**
- Title: `Yacht Catering Guide Dubai | Menus, Logistics & Prices | myCHEF`
- Meta: `Complete yacht catering guide for Dubai: menus, marine logistics, service tips and price ranges for Marina and Palm cruises.`
- H1: `Yacht Catering Guide for Dubai Cruises and Celebrations`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Plan Yacht Catering"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /yacht-catering-guide-dubai)
**Priority:** High

**Content/CRO:** Add a table of contents for long guides; place a sticky sidebar CTA on desktop and a sticky mobile CTA; refresh `dateModified` quarterly.
**Internal links OUT:** Link to relevant service pages (`/private-chef-dubai`, `/catering-dubai`, `/corporate`, `/yachts`, `/wedding-catering-dubai`) and related guides.
**Internal links IN:** Link from blog posts and service pages using question/keyword anchor text.
**Schema:** Keep `Article` + `FAQPage`; add `HowTo` for checklist guides where applicable.

## C. Blog Blueprint

**Overview:** The blog hub and 8 cornerstone posts target high-intent informational queries. They already use Article schema and related-post components. The priority is to turn readers into inquiries via stronger CTAs, inline links and sticky mobile conversion bars.

### Current state summary table

|URL|Current Title|H1|FAQ count|Importance|
|---|---|---|---|---|
|/blog|Catering Blog Dubai \| Real Prices, Menus & How to Book \| myCHEF Dubai|Private Chef & Catering Blog||Medium|
|/blog/best-private-chef-birthday-dinner-dubai|The Private Chef Birthday Dinner Guide for Dubai \| myCHEF Dubai|Best Private Chef Birthday Dinner in Dubai: Menu Ideas, Costs & How to Book|5|High|
|/blog/corporate-catering-full-service-vs-drop-off|Corporate Catering: Full-Service vs Drop-Off \| myCHEF Dubai|Corporate Catering: Full-Service vs Drop-Off|5|Medium-High|
|/blog/halal-private-dining-dubai-what-to-ask|Halal Private Dining in Dubai: What to Ask \| myCHEF Dubai|Halal Private Dining in Dubai: What to Ask Before You Book|5|High|
|/blog/how-much-does-private-chef-cost-dubai|How Much Does a Private Chef Cost in Dubai? \| myCHEF Dubai|How Much Does a Private Chef Cost in Dubai?|5|Critical|
|/blog/private-chef-palm-jumeirah-guide|Palm Jumeirah Villa Dining — A Local Guide \| myCHEF Dubai|Private Chef Palm Jumeirah: A Complete Guide to Dining at Home|5|High|
|/blog/ramadan-iftar-catering-trends-2026|Ramadan & Iftar Catering Trends 2026 \| myCHEF Dubai|Ramadan Iftar Catering Trends for 2026|5|High|
|/blog/weekly-meal-prep-vs-full-time-chef-dubai|Weekly Meal Prep vs a Full-Time Chef in Dubai \| myCHEF Dubai|Weekly Meal Prep vs Hiring a Full-Time Chef in Dubai|5|Medium-High|
|/blog/yacht-party-menu-ideas-dubai|Yacht Party Menu Ideas in Dubai \| myCHEF Dubai|Yacht Party Menu Ideas in Dubai|5|High|

### Blog post blueprints

### /blog
**Page type:** Blog post
**Primary keyword:** catering blog dubai
**Secondary keywords:** private chef blog dubai, dubai catering tips, dubai event catering ideas

**Current metadata** (live, 2026-08-20)
- Title: `Catering Blog Dubai | Real Prices, Menus & How to Book | myCHEF Dubai`
- Meta: `Expert tips, trends, and inspiration for private dining and luxury catering in Dubai.`
- H1: `Private Chef & Catering Blog`

**Recommended metadata**
- Title: `Dubai Catering Blog | Private Chef Prices, Menus & Tips | myCHEF`
- Meta: `Expert tips, real prices and menu inspiration for private dining and luxury catering in Dubai. Browse by topic.`
- H1: `Private Chef & Catering Blog`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Subscribe / Get Quote"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /blog)
**Priority:** Medium

**Content/CRO:** Add a key-facts box near top; include 2–3 contextual internal links to service/location pages; end with lead-capture CTA box; add sticky mobile CTA.
**Internal links OUT:** Link to `/private-chef-dubai`, `/catering-dubai`, `/locations/*`, and related guides (e.g., cost post → `/dubai-catering-prices-guide`).
**Internal links IN:** Link from `/blog` hub and related blog posts.
**Schema:** Article + FAQPage; set `dateModified` to latest refresh date.

### /blog/best-private-chef-birthday-dinner-dubai
**Page type:** Blog post
**Primary keyword:** best private chef birthday dinner dubai
**Secondary keywords:** private chef birthday party dubai, birthday dinner at home dubai, birthday catering dubai

**Current metadata** (live, 2026-08-20)
- Title: `The Private Chef Birthday Dinner Guide for Dubai | myCHEF Dubai`
- Meta: `Plan a private chef birthday dinner in Dubai with menu ideas, indicative costs, booking tips, and answers to the most common host questions.`
- H1: `Best Private Chef Birthday Dinner in Dubai: Menu Ideas, Costs & How to Book`

**Recommended metadata**
- Title: `Best Private Chef Birthday Dinner in Dubai | Menu Ideas & Costs | myCHEF`
- Meta: `Plan the best private chef birthday dinner in Dubai: menu ideas, indicative costs, how to book and answers to common host questions.`
- H1: `Best Private Chef Birthday Dinner in Dubai: Menu Ideas, Costs & How to Book`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Plan Birthday Dinner"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /blog/best-private-chef-birthday-dinner-dubai)
**Priority:** High

**Content/CRO:** Add a key-facts box near top; include 2–3 contextual internal links to service/location pages; end with lead-capture CTA box; add sticky mobile CTA.
**Internal links OUT:** Link to `/private-chef-dubai`, `/catering-dubai`, `/locations/*`, and related guides (e.g., cost post → `/dubai-catering-prices-guide`).
**Internal links IN:** Link from `/blog` hub and related blog posts.
**Schema:** Article + FAQPage; set `dateModified` to latest refresh date.

### /blog/corporate-catering-full-service-vs-drop-off
**Page type:** Blog post
**Primary keyword:** corporate catering full service vs drop off dubai
**Secondary keywords:** drop off catering dubai, full service corporate catering dubai, office lunch catering dubai

**Current metadata** (live, 2026-08-20)
- Title: `Corporate Catering: Full-Service vs Drop-Off | myCHEF Dubai`
- Meta: `Compare drop-off and fully-coordinated catering by cost, setup, staffing, and guest experience so you can choose the right format.`
- H1: `Corporate Catering: Full-Service vs Drop-Off`

**Recommended metadata**
- Title: `Corporate Catering: Full-Service vs Drop-Off Dubai | myCHEF`
- Meta: `Compare full-service and drop-off corporate catering in Dubai by cost, setup, staffing and guest experience. Choose the right format.`
- H1: `Corporate Catering: Full-Service vs Drop-Off`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Plan Office Catering"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /blog/corporate-catering-full-service-vs-drop-off)
**Priority:** Medium-High

**Content/CRO:** Add a key-facts box near top; include 2–3 contextual internal links to service/location pages; end with lead-capture CTA box; add sticky mobile CTA.
**Internal links OUT:** Link to `/private-chef-dubai`, `/catering-dubai`, `/locations/*`, and related guides (e.g., cost post → `/dubai-catering-prices-guide`).
**Internal links IN:** Link from `/blog` hub and related blog posts.
**Schema:** Article + FAQPage; set `dateModified` to latest refresh date.

### /blog/halal-private-dining-dubai-what-to-ask
**Page type:** Blog post
**Primary keyword:** halal private dining dubai
**Secondary keywords:** halal private chef dubai, halal catering dubai, what to ask halal caterer

**Current metadata** (live, 2026-08-20)
- Title: `Halal Private Dining in Dubai: What to Ask | myCHEF Dubai`
- Meta: `A practical guide for Dubai hosts booking halal private dining, covering certification, cross-contamination, alcohol policy, sourcing, and indicative costs.`
- H1: `Halal Private Dining in Dubai: What to Ask Before You Book`

**Recommended metadata**
- Title: `Halal Private Dining Dubai: What to Ask Before You Book | myCHEF`
- Meta: `Booking halal private dining in Dubai? Ask about certification, cross-contamination, alcohol policy, sourcing and costs. Practical guide.`
- H1: `Halal Private Dining in Dubai: What to Ask Before You Book`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Book Halal Dining"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /blog/halal-private-dining-dubai-what-to-ask)
**Priority:** High

**Content/CRO:** Add a key-facts box near top; include 2–3 contextual internal links to service/location pages; end with lead-capture CTA box; add sticky mobile CTA.
**Internal links OUT:** Link to `/private-chef-dubai`, `/catering-dubai`, `/locations/*`, and related guides (e.g., cost post → `/dubai-catering-prices-guide`).
**Internal links IN:** Link from `/blog` hub and related blog posts.
**Schema:** Article + FAQPage; set `dateModified` to latest refresh date.

### /blog/how-much-does-private-chef-cost-dubai
**Page type:** Blog post
**Primary keyword:** how much does a private chef cost in dubai
**Secondary keywords:** private chef price dubai, private chef cost per person dubai, hire private chef dubai price

**Current metadata** (live, 2026-08-20)
- Title: `How Much Does a Private Chef Cost in Dubai? | myCHEF Dubai`
- Meta: `A practical breakdown of private chef pricing in Dubai, the factors that move the cost, and how to get an accurate quote for your dinner.`
- H1: `How Much Does a Private Chef Cost in Dubai?`

**Recommended metadata**
- Title: `How Much Does a Private Chef Cost in Dubai? (2026 Prices) | myCHEF`
- Meta: `Private chef cost in Dubai: AED 350–650 per person for multi-course dinners, AED 1,500–4,000/day for weekly service. Factors, inclusions and how to quote.`
- H1: `How Much Does a Private Chef Cost in Dubai?`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Get My Private Chef Quote"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /blog/how-much-does-private-chef-cost-dubai)
**Priority:** Critical

**Content/CRO:** Add a key-facts box near top; include 2–3 contextual internal links to service/location pages; end with lead-capture CTA box; add sticky mobile CTA.
**Internal links OUT:** Link to `/private-chef-dubai`, `/catering-dubai`, `/locations/*`, and related guides (e.g., cost post → `/dubai-catering-prices-guide`).
**Internal links IN:** Link from `/blog` hub and related blog posts.
**Schema:** Article + FAQPage; set `dateModified` to latest refresh date.

### /blog/private-chef-palm-jumeirah-guide
**Page type:** Blog post
**Primary keyword:** private chef palm jumeirah
**Secondary keywords:** palm jumeirah villa dining, private chef the palm, palm jumeirah catering

**Current metadata** (live, 2026-08-20)
- Title: `Palm Jumeirah Villa Dining — A Local Guide | myCHEF Dubai`
- Meta: `A practical guide to hiring a private chef in Palm Jumeirah, covering menus, service styles, indicative pricing, and how to book a curated dining experience at home.`
- H1: `Private Chef Palm Jumeirah: A Complete Guide to Dining at Home`

**Recommended metadata**
- Title: `Private Chef Palm Jumeirah Guide | Villa Dining at Home | myCHEF`
- Meta: `Complete guide to hiring a private chef in Palm Jumeirah: menus, service styles, indicative pricing and how to book.`
- H1: `Private Chef Palm Jumeirah: A Complete Guide to Dining at Home`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Book Palm Chef"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /blog/private-chef-palm-jumeirah-guide)
**Priority:** High

**Content/CRO:** Add a key-facts box near top; include 2–3 contextual internal links to service/location pages; end with lead-capture CTA box; add sticky mobile CTA.
**Internal links OUT:** Link to `/private-chef-dubai`, `/catering-dubai`, `/locations/*`, and related guides (e.g., cost post → `/dubai-catering-prices-guide`).
**Internal links IN:** Link from `/blog` hub and related blog posts.
**Schema:** Article + FAQPage; set `dateModified` to latest refresh date.

### /blog/ramadan-iftar-catering-trends-2026
**Page type:** Blog post
**Primary keyword:** ramadan iftar catering trends 2026
**Secondary keywords:** iftar catering dubai 2026, ramadan catering trends dubai, eid catering dubai

**Current metadata** (live, 2026-08-20)
- Title: `Ramadan & Iftar Catering Trends 2026 | myCHEF Dubai`
- Meta: `Discover the Ramadan Iftar catering trends shaping Dubai in 2026, from grazing-style tables and modern Emirati dishes to sustainable sourcing and mocktail menus.`
- H1: `Ramadan Iftar Catering Trends for 2026`

**Recommended metadata**
- Title: `Ramadan Iftar Catering Trends 2026 | Dubai Guide | myCHEF`
- Meta: `Ramadan and Iftar catering trends for 2026 in Dubai: grazing tables, modern Emirati flavours, zero-waste menus and more.`
- H1: `Ramadan Iftar Catering Trends for 2026`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Plan Iftar Event"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /blog/ramadan-iftar-catering-trends-2026)
**Priority:** High

**Content/CRO:** Add a key-facts box near top; include 2–3 contextual internal links to service/location pages; end with lead-capture CTA box; add sticky mobile CTA.
**Internal links OUT:** Link to `/private-chef-dubai`, `/catering-dubai`, `/locations/*`, and related guides (e.g., cost post → `/dubai-catering-prices-guide`).
**Internal links IN:** Link from `/blog` hub and related blog posts.
**Schema:** Article + FAQPage; set `dateModified` to latest refresh date.

### /blog/weekly-meal-prep-vs-full-time-chef-dubai
**Page type:** Blog post
**Primary keyword:** weekly meal prep vs full time chef dubai
**Secondary keywords:** weekly meal prep dubai, full time private chef dubai, private chef meal prep cost

**Current metadata** (live, 2026-08-20)
- Title: `Weekly Meal Prep vs a Full-Time Chef in Dubai | myCHEF Dubai`
- Meta: `Compare weekly meal prep services and full-time private chefs in Dubai by cost, flexibility, vetting, and lifestyle fit so you can choose the right option.`
- H1: `Weekly Meal Prep vs Hiring a Full-Time Chef in Dubai`

**Recommended metadata**
- Title: `Weekly Meal Prep vs Full-Time Chef Dubai | Which Suits You? | myCHEF`
- Meta: `Compare weekly meal prep and full-time private chefs in Dubai: cost, flexibility, vetting and lifestyle fit. Choose the right option.`
- H1: `Weekly Meal Prep vs Hiring a Full-Time Chef in Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Choose Meal Plan"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /blog/weekly-meal-prep-vs-full-time-chef-dubai)
**Priority:** Medium-High

**Content/CRO:** Add a key-facts box near top; include 2–3 contextual internal links to service/location pages; end with lead-capture CTA box; add sticky mobile CTA.
**Internal links OUT:** Link to `/private-chef-dubai`, `/catering-dubai`, `/locations/*`, and related guides (e.g., cost post → `/dubai-catering-prices-guide`).
**Internal links IN:** Link from `/blog` hub and related blog posts.
**Schema:** Article + FAQPage; set `dateModified` to latest refresh date.

### /blog/yacht-party-menu-ideas-dubai
**Page type:** Blog post
**Primary keyword:** yacht party menu ideas dubai
**Secondary keywords:** yacht catering menu dubai, dubai marina yacht food, yacht dinner menu dubai

**Current metadata** (live, 2026-08-20)
- Title: `Yacht Party Menu Ideas in Dubai | myCHEF Dubai`
- Meta: `Plan a stylish, seaworthy menu for your next Dubai Marina or Palm Jumeirah cruise with canapés, fresh seafood, and desserts that travel well.`
- H1: `Yacht Party Menu Ideas in Dubai`

**Recommended metadata**
- Title: `Yacht Party Menu Ideas Dubai | Canapés, Seafood & Desserts | myCHEF`
- Meta: `Yacht party menu ideas for Dubai Marina and Palm Jumeirah cruises: canapés, fresh seafood, stable desserts and drinks. Plan your menu.`
- H1: `Yacht Party Menu Ideas in Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Plan Yacht Menu"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /blog/yacht-party-menu-ideas-dubai)
**Priority:** High

**Content/CRO:** Add a key-facts box near top; include 2–3 contextual internal links to service/location pages; end with lead-capture CTA box; add sticky mobile CTA.
**Internal links OUT:** Link to `/private-chef-dubai`, `/catering-dubai`, `/locations/*`, and related guides (e.g., cost post → `/dubai-catering-prices-guide`).
**Internal links IN:** Link from `/blog` hub and related blog posts.
**Schema:** Article + FAQPage; set `dateModified` to latest refresh date.

## D. Chefs Blueprint

**Overview:** The chefs hub and 4 profile pages establish E-E-A-T and answer ‘who will cook for me?’ Profile pages currently use name-only titles and weak H1s, leaving branded chef searches on the table. The legal reword has already positioned chefs as independent partners; schema can be expanded once real chefs approve.

### Current state summary table

|URL|Current Title|H1|Schema|Importance|
|---|---|---|---|---|
|/chefs/ahmed-executive-chef|Ahmed Al-Rashid \| Executive Chef \| myCHEF Dubai|Ahmed Al-Rashid||Medium|
|/chefs/layla-middle-eastern-chef|Layla Hassan \| Middle Eastern Chef \| myCHEF Dubai|Layla Hassan||Medium|
|/chefs/marco-italian-chef|Marco Rossi \| Independent partner chef \| myCHEF Dubai|Marco Rossi||Medium|
|/chefs/sofia-pastry-chef|Sofia Moretti \| Pastry Chef \| myCHEF Dubai|Sofia Moretti||Medium|
|/our-chefs|Private Chefs Dubai \| How Our Chefs Are Vetted \| myCHEF Dubai|Vetted Private Chefs in Dubai||High|

### Chef page blueprints

### /chefs/ahmed-executive-chef
**Page type:** Chef page
**Primary keyword:** private chef ahmed al rashid dubai
**Secondary keywords:** executive chef dubai, fine dining private chef dubai, villa chef dubai

**Current metadata** (live, 2026-08-20)
- Title: `Ahmed Al-Rashid | Executive Chef | myCHEF Dubai`
- Meta: `Meet Ahmed Al-Rashid, independent partner Executive Chef in the myCHEF Dubai network. 18+ Years of Modern European & Fine Dining expertise for private dining, villas, yachts, and events across Dubai.`
- H1: `Ahmed Al-Rashid`

**Recommended metadata**
- Title: `Private Chef Ahmed Al-Rashid Dubai | Fine Dining & Villa Events | myCHEF`
- Meta: `Ahmed Al-Rashid is an independent partner chef in the myCHEF Dubai network. 18+ years of modern European and fine-dining experience for villas, yachts and corporate events.`
- H1: `Ahmed Al-Rashid — Private Chef for Fine Dining in Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Request Chef Ahmed"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /chefs/ahmed-executive-chef)
**Priority:** Medium

**CRO:** Add sample menu cards as conversion anchors; show certifications with dates; add trust strip; add inquiry CTA after each menu.
**Internal links OUT:** Link to `/private-chef-dubai`, `/our-chefs`, relevant cuisine page and 2–3 location pages.
**Internal links IN:** Link from `/our-chefs`, service pages and relevant blog posts.
**Schema:** Expand `Person` schema with `knowsAbout`, `alumniOf`, `hasCredential` and `makesOffer` (after legal/chef approval).

### /chefs/layla-middle-eastern-chef
**Page type:** Chef page
**Primary keyword:** private chef layla hassan dubai
**Secondary keywords:** arabic private chef dubai, middle eastern chef dubai, iftar chef dubai

**Current metadata** (live, 2026-08-20)
- Title: `Layla Hassan | Middle Eastern Chef | myCHEF Dubai`
- Meta: `Meet Layla Hassan, independent partner Middle Eastern Chef in the myCHEF Dubai network. 14+ Years of Middle Eastern & Arabic expertise for private dining, villas, yachts, and events across Dubai.`
- H1: `Layla Hassan`

**Recommended metadata**
- Title: `Private Chef Layla Hassan Dubai | Arabic & Iftar Dining | myCHEF`
- Meta: `Layla Hassan is an independent partner chef in the myCHEF Dubai network. 14+ years of Lebanese and Emirati cuisine for mezze, grills and Iftar feasts.`
- H1: `Layla Hassan — Arabic Private Chef in Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Request Chef Layla"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /chefs/layla-middle-eastern-chef)
**Priority:** Medium

**CRO:** Add sample menu cards as conversion anchors; show certifications with dates; add trust strip; add inquiry CTA after each menu.
**Internal links OUT:** Link to `/private-chef-dubai`, `/our-chefs`, relevant cuisine page and 2–3 location pages.
**Internal links IN:** Link from `/our-chefs`, service pages and relevant blog posts.
**Schema:** Expand `Person` schema with `knowsAbout`, `alumniOf`, `hasCredential` and `makesOffer` (after legal/chef approval).

### /chefs/marco-italian-chef
**Page type:** Chef page
**Primary keyword:** private chef marco rossi dubai
**Secondary keywords:** italian private chef dubai, pasta chef dubai, tuscan chef dubai

**Current metadata** (live, 2026-08-20)
- Title: `Marco Rossi | Independent partner chef | myCHEF Dubai`
- Meta: `Meet Marco Rossi, independent partner Independent partner chef in the myCHEF Dubai network. 15+ Years of Authentic Italian & Mediterranean expertise for private dining, villas, yachts, and events across Dubai.`
- H1: `Marco Rossi`

**Recommended metadata**
- Title: `Private Chef Marco Rossi Dubai | Italian Home Dining | myCHEF`
- Meta: `Marco Rossi is an independent partner chef in the myCHEF Dubai network. 15+ years of Tuscan Italian cuisine, handmade pasta and seafood.`
- H1: `Marco Rossi — Italian Private Chef in Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Request Chef Marco"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /chefs/marco-italian-chef)
**Priority:** Medium

**CRO:** Add sample menu cards as conversion anchors; show certifications with dates; add trust strip; add inquiry CTA after each menu.
**Internal links OUT:** Link to `/private-chef-dubai`, `/our-chefs`, relevant cuisine page and 2–3 location pages.
**Internal links IN:** Link from `/our-chefs`, service pages and relevant blog posts.
**Schema:** Expand `Person` schema with `knowsAbout`, `alumniOf`, `hasCredential` and `makesOffer` (after legal/chef approval).

### /chefs/sofia-pastry-chef
**Page type:** Chef page
**Primary keyword:** private pastry chef sofia moretti dubai
**Secondary keywords:** pastry chef dubai, wedding cake dubai, dessert table dubai

**Current metadata** (live, 2026-08-20)
- Title: `Sofia Moretti | Pastry Chef | myCHEF Dubai`
- Meta: `Meet Sofia Moretti, independent partner Pastry Chef in the myCHEF Dubai network. 12+ Years of Modern Patisserie & Dessert Design expertise for private dining, villas, yachts, and events across Dubai.`
- H1: `Sofia Moretti`

**Recommended metadata**
- Title: `Private Pastry Chef Sofia Moretti Dubai | Desserts & Wedding Cakes | myCHEF`
- Meta: `Sofia Moretti is an independent partner pastry chef in the myCHEF Dubai network. 12+ years of plated desserts, chocolate work and wedding cakes.`
- H1: `Sofia Moretti — Private Pastry Chef in Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Request Chef Sofia"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /chefs/sofia-pastry-chef)
**Priority:** Medium

**CRO:** Add sample menu cards as conversion anchors; show certifications with dates; add trust strip; add inquiry CTA after each menu.
**Internal links OUT:** Link to `/private-chef-dubai`, `/our-chefs`, relevant cuisine page and 2–3 location pages.
**Internal links IN:** Link from `/our-chefs`, service pages and relevant blog posts.
**Schema:** Expand `Person` schema with `knowsAbout`, `alumniOf`, `hasCredential` and `makesOffer` (after legal/chef approval).

### /our-chefs
**Page type:** Chef page
**Primary keyword:** private chefs dubai
**Secondary keywords:** vetted private chefs dubai, hire private chef dubai, mychef chef network

**Current metadata** (live, 2026-08-20)
- Title: `Private Chefs Dubai | How Our Chefs Are Vetted | myCHEF Dubai`
- Meta: `Meet the experienced private chefs in the myCHEF Dubai network. Professional independent chefs specializing in fine dining, international cuisine, and luxury hospitality.`
- H1: `Vetted Private Chefs in Dubai`

**Recommended metadata**
- Title: `Private Chefs Dubai | Vetted by myCHEF | Fine Dining & Events`
- Meta: `Meet the experienced, vetted private chefs in the myCHEF Dubai network. Independent chefs for fine dining, villas, yachts and events.`
- H1: `Vetted Private Chefs in Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Request a Chef Match"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /our-chefs)
**Priority:** High

**CRO:** Add review/rating microdata placeholder (real reviews only); link each chef card to their profile; add sticky CTA.
**Internal links OUT:** Each chef profile links to `/private-chef-dubai`, relevant cuisine pages (`/italian-catering-dubai`, `/arabic-catering-dubai`), and location pages they serve.
**Internal links IN:** Add ‘Meet our chefs’ links from `/private-chef-dubai`, `/catering-dubai`, `/luxury-dining-experiences` and `/villas-private-residences`.
**Schema:** Implement rich `Person` schema once real chefs are approved; until then keep basic `Person` + `BreadcrumbList`.

## E. Support & Experience Pages Blueprint

**Overview:** 39 support, utility and experience pages handle trust, conversion, recruitment and ancillary services. Many have strong content but weak or default titles/H1s and inconsistent schema. Fixing inquiry/thank-you, FAQ and contact pages has the highest conversion impact.

### Current state summary table

|URL|Current Title|H1|FAQ count|Importance|
|---|---|---|---|---|
|/about|About myCHEF \| Private Chef Company Dubai \| myCHEF Dubai|The Story Behind Every Exceptional Meal|0|Medium|
|/allergy-safe-catering-dubai|Allergen-Aware Catering Dubai \| What Partner Kitchens Can and Cannot Confirm \| myCHEF|Allergy-Safe Catering You Can Trust|5|Medium|
|/apartment-private-dining-dubai|Apartment Private Dining Catering Dubai \| from AED 700–950 per person \| myCHEF|Private Dining in Your Dubai Apartment|5|Medium|
|/become-a-mychef|Become a myCHEF \| Private Chef Jobs Dubai \| myCHEF Dubai|Join the myCHEF Dubai Chef Network|6|Low|
|/booking-protection-insurance|Booking Protection & Insurance \| myCHEF Dubai|Booking Protection & Insurance|6|Low|
|/case-studies|Event Case Studies \| Luxury Catering Dubai \| myCHEF Dubai|myCHEF Case Studies & Event Stories|6|Medium|
|/chefs-table-dubai|Chefs Table Catering Dubai \| from AED 700–950 per person \| myCHEF|Chef's Table & Omakase at Home|5|Medium|
|/contact|Contact Us \| myCHEF Dubai|Contact Us onWhatsApp|0|High|
|/corporate-retainer-dubai|Corporate Retainer Catering Dubai \| Menus & Prices \| myCHEF|Corporate Retainer Catering|5|High|
|/faq|Catering FAQ Dubai — Prices, Minimums, Notice and Red Flags \| myCHEF Dubai|Frequently Asked Questions|50|High|
|/fitness-meal-prep-dubai|Fitness Meal Prep Dubai \| from AED 1,898 / week \| myCHEF|Fitness Meal Prep by a Private Chef|5|Medium|
|/full-time-private-chef-dubai|Full Time Private Chef Catering Dubai \| Household Placement \| myCHEF|Full-Time Private Chef Dubai|5|Medium|
|/gallery|Event Gallery \| Private Chef & Catering \| myCHEF Dubai|Event Gallery|0|Medium|
|/gift-cards|Gift Vouchers Dubai — myCHEF Does Not Offer Them \| myCHEF Dubai|Private Chef & Dining Experience Gift Cards in Dubai|5|Low|
|/how-it-works|Private Chef Booking Process Dubai — How It Works \| myCHEF Dubai|Simple. Seamless. Extraordinary.|9|High|
|/how-we-vet-our-chefs|How We Vet the Chefs in Our Network \| myCHEF Dubai|How We Vet Our Private Chefs in Dubai|6|Medium|
|/influencer-partnerships|Influencer Partnerships Dubai \| myCHEF Dubai|Influencer Partnerships|5|Low|
|/inquiry|||0|Critical|
|/kids-nutrition-chef-dubai|Kids Nutrition Chef Catering Dubai \| from AED 700–950 per person \| myCHEF|Kids Nutrition Chef Dubai|5|Low|
|/loyalty-programme|Loyalty Programme Dubai \| Private Dining \| myCHEF Dubai|Loyalty Programme|5|Low|
|/menus|Catering Menus Dubai — Published Packages and Per-Person Prices \| myCHEF|Bespoke Menus, Crafted for Every Palate|3|High|
|/mychef-certified|MyChef Certified Chefs Dubai \| Quality \| myCHEF Dubai|MyChef Certified|5|Medium|
|/mychef-membership|myCHEF Membership Dubai \| Priority Booking \| myCHEF Dubai|myCHEF Membership|5|Low|
|/mystery-dining-dubai|Mystery Dining Catering Dubai \| from AED 700–950 per person \| myCHEF|Mystery Dining Dubai|5|Low|
|/part-time-private-chef-dubai|Part Time Private Chef Catering Dubai \| Quoted Per Schedule \| myCHEF|Part-Time Private Chef for Your Home|5|Medium|
|/partner-with-us|Partner With Us Dubai \| Chef Partnerships \| myCHEF Dubai|Partner With myCHEF Dubai|5|Medium|
|/postpartum-meal-prep-dubai|Postpartum Meal Prep Catering Dubai \| from AED 1,898 / week \| myCHEF|Postpartum Meal Prep for New Mothers|5|Low|
|/press|Press & Media \| Brand Assets & Media Kit \| myCHEF Dubai|Press Kit & Media Resources|3|Low|
|/private-cooking-classes-dubai|Private Cooking Classes Catering Dubai \| from AED 700–950 per person \| myCHEF|Private Cooking Classes & Chef Experiences in Dubai|5|Medium|
|/proposal-dinner-dubai|Proposal Dinner Catering Dubai \| from AED 1,200 \| myCHEF|Proposal Dinner Planning in Dubai|5|Medium-High|
|/quality-guarantee-dubai|Quality Guarantee Dubai \| Satisfaction \| myCHEF Dubai|Not Satisfied? We'll Make It Right|5|Medium|
|/referral-programme|Referral Programme Dubai \| Give & Get AED 100 \| myCHEF Dubai|Give AED 100, Get AED 100|0|Low|
|/review|Leave a Review & Get AED 50 Credit \| myCHEF Dubai|Leave a Review & Get AED 50 Credit|5|Low|
|/thank-you|||0|Medium|
|/tourist-villa-chef-dubai|Tourist Villa Chef Catering Dubai \| from AED 700–950 per person \| myCHEF|Your Private Chef for Your Dubai Villa Stay|5|Medium|
|/venue-partners|Venue Partners \| Preferred Catering \| myCHEF Dubai|Venue Partners|0|Medium|
|/vip-club|myCHEF VIP Club Membership \| myCHEF Dubai|myCHEF VIP Club|5|Low|
|/weekly-meal-prep-dubai|Weekly Meal Prep Dubai \| from AED 1,898 per week \| myCHEF|Weekly Meal Prep by a Private Chef in Dubai|6|High|
|/wellness-meal-prep-dubai|Wellness Meal Prep Catering Dubai \| from AED 1,898 / week \| myCHEF|Wellness Meal Prep Dubai|5|Medium|

### Support page blueprints

### /about
**Page type:** Support page
**Primary keyword:** about mychef dubai
**Secondary keywords:** private chef company dubai, luxury catering dubai, mychef story

**Current metadata** (live, 2026-08-20)
- Title: `About myCHEF | Private Chef Company Dubai | myCHEF Dubai`
- Meta: `Discover myCHEF Dubai — a private-dining house that designs bespoke dining experiences and brings you professional, licensed chefs across Dubai.`
- H1: `The Story Behind Every Exceptional Meal`

**Recommended metadata**
- Title: `About myCHEF Dubai | Private Chef & Luxury Catering`
- Meta: `Learn about myCHEF Dubai: our approach to private dining, how we vet chefs, and the experiences we design across Dubai.`
- H1: `About myCHEF Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Meet the Team"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /about)
**Priority:** Medium

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /allergy-safe-catering-dubai
**Page type:** Support page
**Primary keyword:** allergy safe catering dubai
**Secondary keywords:** allergen aware catering dubai, nut free catering dubai, gluten free catering dubai

**Current metadata** (live, 2026-08-20)
- Title: `Allergen-Aware Catering Dubai | What Partner Kitchens Can and Cannot Confirm | myCHEF`
- Meta: `Allergy-safe private chef and catering in Dubai. Detailed allergen briefings, ingredient verification, cross-contact controls, and dietary accommodation.`
- H1: `Allergy-Safe Catering You Can Trust`

**Recommended metadata**
- Title: `Allergy-Safe Catering Dubai | Allergen-Aware Kitchens | myCHEF`
- Meta: `Allergen-aware catering in Dubai with strict cross-contamination protocols. Nut-free, gluten-free, dairy-free and halal options available.`
- H1: `Allergy-Safe Catering You Can Trust`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Request Allergy-Safe Quote"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /allergy-safe-catering-dubai)
**Priority:** Medium

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /apartment-private-dining-dubai
**Page type:** Support page
**Primary keyword:** apartment private dining dubai
**Secondary keywords:** private chef apartment dubai, small dinner party dubai, intimate dining dubai

**Current metadata** (live, 2026-08-20)
- Title: `Apartment Private Dining Catering Dubai | from AED 700–950 per person | myCHEF`
- Meta: `Restaurant-quality private dining in your Dubai apartment. A private chef shops, cooks, serves, and cleans for intimate groups of 2–8 guests.`
- H1: `Private Dining in Your Dubai Apartment`

**Recommended metadata**
- Title: `Apartment Private Dining Dubai | 2–8 Guests | myCHEF`
- Meta: `Private dining in your Dubai apartment for 2–8 guests. Personal chef, tailored menu and full service in your home.`
- H1: `Private Dining in Your Dubai Apartment`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Book Apartment Dining"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /apartment-private-dining-dubai)
**Priority:** Medium

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /become-a-mychef
**Page type:** Support page
**Primary keyword:** private chef jobs dubai
**Secondary keywords:** chef jobs dubai, become a private chef dubai, mychef partner chef

**Current metadata** (live, 2026-08-20)
- Title: `Become a myCHEF | Private Chef Jobs Dubai | myCHEF Dubai`
- Meta: `Join the myCHEF Dubai private chef network. Experienced chefs, pastry chefs, and event chefs can apply via WhatsApp. Flexible events across Dubai.`
- H1: `Join the myCHEF Dubai Chef Network`

**Recommended metadata**
- Title: `Become a myCHEF Partner Chef | Private Chef Jobs Dubai`
- Meta: `Join the myCHEF Dubai partner chef network. Independent, licensed chefs for private dining, villas, yachts and events. Apply now.`
- H1: `Join the myCHEF Dubai Chef Network`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Apply as Chef"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /become-a-mychef)
**Priority:** Low

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /booking-protection-insurance
**Page type:** Support page
**Primary keyword:** booking protection insurance dubai catering
**Secondary keywords:** catering cancellation insurance dubai, private chef booking protection

**Current metadata** (live, 2026-08-20)
- Title: `Booking Protection & Insurance | myCHEF Dubai`
- Meta: `Learn how myCHEF Dubai protects your booking with backup chefs, liability insurance, fair cancellation terms, deposit structure, and complaint handling.`
- H1: `Booking Protection & Insurance`

**Recommended metadata**
- Title: `Booking Protection & Insurance | myCHEF Dubai`
- Meta: `myCHEF Dubai booking protection and insurance: coverage for cancellations, postponements and unexpected changes.`
- H1: `Booking Protection & Insurance`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Learn More"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /booking-protection-insurance)
**Priority:** Low

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /case-studies
**Page type:** Support page
**Primary keyword:** catering case studies dubai
**Secondary keywords:** private chef events dubai, luxury catering case studies, event stories dubai

**Current metadata** (live, 2026-08-20)
- Title: `Event Case Studies | Luxury Catering Dubai | myCHEF Dubai`
- Meta: `See how myCHEF Dubai delivers luxury catering for weddings, yachts, villas, and corporate events. Real event stories, menus, and guest experiences.`
- H1: `myCHEF Case Studies & Event Stories`

**Recommended metadata**
- Title: `Event Case Studies Dubai | Luxury Catering & Private Chef | myCHEF`
- Meta: `Real event case studies from myCHEF Dubai: villas, yachts, corporate events and weddings. See menus, logistics and outcomes.`
- H1: `myCHEF Case Studies & Event Stories`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Plan Similar Event"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /case-studies)
**Priority:** Medium

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /chefs-table-dubai
**Page type:** Support page
**Primary keyword:** chefs table dubai
**Secondary keywords:** omakase at home dubai, private tasting menu dubai, chef table experience dubai

**Current metadata** (live, 2026-08-20)
- Title: `Chefs Table Catering Dubai | from AED 700–950 per person | myCHEF`
- Meta: `Chef's table and omakase experiences at home in Dubai. Interactive multi-course tasting menus with chef narration for intimate groups of 2–12 guests.`
- H1: `Chef's Table & Omakase at Home`

**Recommended metadata**
- Title: `Chef's Table Dubai | Omakase at Home | myCHEF`
- Meta: `Chef's table and omakase dining at home in Dubai. Interactive tasting menu with a private chef. Book your experience.`
- H1: `Chef's Table & Omakase at Home`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Book Chef's Table"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /chefs-table-dubai)
**Priority:** Medium

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /contact
**Page type:** Support page
**Primary keyword:** contact mychef dubai
**Secondary keywords:** private chef contact dubai, catering whatsapp dubai, call caterer dubai

**Current metadata** (live, 2026-08-20)
- Title: `Contact Us | myCHEF Dubai`
- Meta: `Get in touch with myCHEF Dubai. Request a custom quote for private chef services, luxury catering, or bespoke dining experiences across Dubai. We reply within 15 minutes during business hours.`
- H1: `Contact Us onWhatsApp`

**Recommended metadata**
- Title: `Contact myCHEF Dubai | WhatsApp, Phone & Email`
- Meta: `Contact myCHEF Dubai on WhatsApp, phone or email. Fast replies, no commitment. Private chef and catering enquiries welcome.`
- H1: `Contact Us on WhatsApp`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Chat on WhatsApp"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /contact)
**Priority:** High

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /corporate-retainer-dubai
**Page type:** Support page
**Primary keyword:** corporate retainer dubai
**Secondary keywords:** monthly catering retainer dubai, office meal plan dubai, corporate meal prep dubai

**Current metadata** (live, 2026-08-20)
- Title: `Corporate Retainer Catering Dubai | Menus & Prices | myCHEF`
- Meta: `myCHEF Dubai corporate retainer programmes for Dubai businesses. Monthly catering credit, priority booking, consolidated invoicing, and dedicated account management.`
- H1: `Corporate Retainer Catering`

**Recommended metadata**
- Title: `Corporate Retainer Dubai | Monthly Catering Plans | myCHEF`
- Meta: `Corporate catering retainer in Dubai: monthly plans for offices, staff meals and events. Starter AED 3,500/mo. Request a plan.`
- H1: `Corporate Retainer Catering`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Request Retainer Plan"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /corporate-retainer-dubai)
**Priority:** High

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /faq
**Page type:** Support page
**Primary keyword:** catering faq dubai
**Secondary keywords:** private chef faq dubai, catering prices faq, halal catering faq dubai

**Current metadata** (live, 2026-08-20)
- Title: `Catering FAQ Dubai — Prices, Minimums, Notice and Red Flags | myCHEF Dubai`
- Meta: `Find answers about private chef services, catering, pricing, booking, chefs, halal, locations, and more. myCHEF Dubai's comprehensive FAQ hub.`
- H1: `Frequently Asked Questions`

**Recommended metadata**
- Title: `Catering FAQ Dubai — Prices, Minimums, Notice & Red Flags | myCHEF`
- Meta: `Answers to private chef and catering questions in Dubai: pricing, booking, halal, dietary needs, locations and what to watch for.`
- H1: `Private Chef & Catering FAQ Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Ask Us on WhatsApp"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /faq)
**Priority:** High

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /fitness-meal-prep-dubai
**Page type:** Support page
**Primary keyword:** fitness meal prep dubai
**Secondary keywords:** macro meal prep dubai, healthy meal prep dubai, athlete meal plan dubai

**Current metadata** (live, 2026-08-20)
- Title: `Fitness Meal Prep Dubai | from AED 1,898 / week | myCHEF`
- Meta: `Fitness meal prep in Dubai by a private chef. Macro-calculated, calorie-precision meals for fat loss, muscle gain, and athletic performance.`
- H1: `Fitness Meal Prep by a Private Chef`

**Recommended metadata**
- Title: `Fitness Meal Prep Dubai | Macro Meals by a Private Chef | myCHEF`
- Meta: `Fitness meal prep in Dubai by a private chef. Macro-balanced meals for training, weight goals and busy lifestyles.`
- H1: `Fitness Meal Prep by a Private Chef`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Start Meal Prep"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /fitness-meal-prep-dubai)
**Priority:** Medium

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /full-time-private-chef-dubai
**Page type:** Support page
**Primary keyword:** full time private chef dubai
**Secondary keywords:** live in chef dubai, household chef dubai, private cook dubai

**Current metadata** (live, 2026-08-20)
- Title: `Full Time Private Chef Catering Dubai | Household Placement | myCHEF`
- Meta: `Hire a full-time private chef in Dubai. myCHEF Dubai sources vetted residential chefs for villas, families, and HNWI households.`
- H1: `Full-Time Private Chef Dubai`

**Recommended metadata**
- Title: `Full-Time Private Chef Dubai | Live-In & Household | myCHEF`
- Meta: `Hire a full-time private chef in Dubai for your household. Live-in or daily placement, bespoke menus and dietary management.`
- H1: `Full-Time Private Chef Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Hire Full-Time Chef"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /full-time-private-chef-dubai)
**Priority:** Medium

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /gallery
**Page type:** Support page
**Primary keyword:** catering gallery dubai
**Secondary keywords:** private chef event photos dubai, catering gallery, luxury dining dubai images

**Current metadata** (live, 2026-08-20)
- Title: `Event Gallery | Private Chef & Catering | myCHEF Dubai`
- Meta: `Explore our portfolio of luxury private chef and catering events across Dubai. Villa dinners, yacht parties, weddings, and corporate events.`
- H1: `Event Gallery`

**Recommended metadata**
- Title: `Event Gallery Dubai | Private Chef & Catering Photos | myCHEF`
- Meta: `See private chef and luxury catering events across Dubai: villas, yachts, corporate events and celebrations. Get inspired.`
- H1: `Private Chef & Catering Event Gallery Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Plan My Event"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /gallery)
**Priority:** Medium

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /gift-cards
**Page type:** Support page
**Primary keyword:** private chef gift cards dubai
**Secondary keywords:** dining experience gift dubai, catering gift voucher dubai

**Current metadata** (live, 2026-08-20)
- Title: `Gift Vouchers Dubai — myCHEF Does Not Offer Them | myCHEF Dubai`
- Meta: `Give an unforgettable private chef experience in Dubai with myCHEF gift cards. Digital or printed vouchers for birthdays, anniversaries, and corporate gifts.`
- H1: `Private Chef & Dining Experience Gift Cards in Dubai`

**Recommended metadata**
- Title: `Private Chef Gift Cards Dubai | myCHEF Dining Experiences`
- Meta: `Give a myCHEF Dubai private chef or dining experience gift card. Bespoke at-home dining for birthdays, anniversaries and celebrations.`
- H1: `Private Chef & Dining Experience Gift Cards in Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Buy Gift Card"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /gift-cards)
**Priority:** Low

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /how-it-works
**Page type:** Support page
**Primary keyword:** private chef booking process dubai
**Secondary keywords:** how to book private chef dubai, catering process dubai, hire chef steps

**Current metadata** (live, 2026-08-20)
- Title: `Private Chef Booking Process Dubai — How It Works | myCHEF Dubai`
- Meta: `See how easy it is to book a private chef in Dubai. From your first message to the final course — a seamless, bespoke experience every time.`
- H1: `Simple. Seamless. Extraordinary.`

**Recommended metadata**
- Title: `How It Works | Book a Private Chef in Dubai | myCHEF`
- Meta: `Step-by-step private chef booking process in Dubai: inquiry, menu proposal, booking, prep, service and cleanup. Get started.`
- H1: `How It Works: Book a Private Chef in Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Start My Booking"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /how-it-works)
**Priority:** High

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /how-we-vet-our-chefs
**Page type:** Support page
**Primary keyword:** how we vet our chefs dubai
**Secondary keywords:** private chef vetting dubai, background check chef dubai, mychef standards

**Current metadata** (live, 2026-08-20)
- Title: `How We Vet the Chefs in Our Network | myCHEF Dubai`
- Meta: `See how myCHEF Dubai vets private chefs: ID checks, skill assessments, references, food-safety training, trial events, and ongoing reviews. No chef is guaranteed.`
- H1: `How We Vet Our Private Chefs in Dubai`

**Recommended metadata**
- Title: `How We Vet Our Chefs Dubai | Background Checks & Training | myCHEF`
- Meta: `Learn how myCHEF Dubai vets every partner chef: interviews, tastings, background checks, licensing and food-safety training.`
- H1: `How We Vet Our Private Chefs in Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Meet Vetted Chefs"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /how-we-vet-our-chefs)
**Priority:** Medium

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /influencer-partnerships
**Page type:** Support page
**Primary keyword:** influencer partnerships dubai catering
**Secondary keywords:** food influencer dubai, brand collaboration dubai, private chef influencer

**Current metadata** (live, 2026-08-20)
- Title: `Influencer Partnerships Dubai | myCHEF Dubai`
- Meta: `Partner with myCHEF Dubai for private chef experiences, content collaborations, and exclusive dining events across the UAE.`
- H1: `Influencer Partnerships`

**Recommended metadata**
- Title: `Influencer Partnerships Dubai | myCHEF Private Chef & Catering`
- Meta: `Collaborate with myCHEF Dubai on influencer partnerships, content creation and private dining experiences.`
- H1: `Influencer Partnerships`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Apply to Collaborate"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /influencer-partnerships)
**Priority:** Low

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /inquiry
**Page type:** Support page
**Primary keyword:** request catering quote dubai
**Secondary keywords:** private chef quote dubai, catering inquiry dubai, book private chef dubai

**Current metadata** (live, 2026-08-20)
- Title: ``
- Meta: ``
- H1: ``

**Recommended metadata**
- Title: `Request a Private Chef Quote Dubai | myCHEF`
- Meta: `Request a custom private chef or catering quote in Dubai. Tell us your date, guest count, venue and menu ideas. Reply in ~15 min.`
- H1: `Request Your Custom Catering Quote`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Get My Tailored Quote"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /inquiry)
**Priority:** Critical

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /kids-nutrition-chef-dubai
**Page type:** Support page
**Primary keyword:** kids nutrition chef dubai
**Secondary keywords:** healthy meals kids dubai, private chef for children dubai, family nutrition dubai

**Current metadata** (live, 2026-08-20)
- Title: `Kids Nutrition Chef Catering Dubai | from AED 700–950 per person | myCHEF`
- Meta: `Hire a kids nutrition chef in Dubai. myCHEF Dubai creates balanced, child-friendly meals designed around allergies, growth, and family routines.`
- H1: `Kids Nutrition Chef Dubai`

**Recommended metadata**
- Title: `Kids Nutrition Chef Dubai | Healthy Family Meals | myCHEF`
- Meta: `Private chef for kids' nutrition in Dubai. Healthy, balanced meals for children and families. Indicative from AED 700–950pp.`
- H1: `Kids Nutrition Chef Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Book Kids Nutrition Chef"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /kids-nutrition-chef-dubai)
**Priority:** Low

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /loyalty-programme
**Page type:** Support page
**Primary keyword:** loyalty programme dubai catering
**Secondary keywords:** catering rewards dubai, private chef loyalty, mychef rewards

**Current metadata** (live, 2026-08-20)
- Title: `Loyalty Programme Dubai | Private Dining | myCHEF Dubai`
- Meta: `Earn rewards every time you book a private chef or catering with myCHEF Dubai. Our loyalty programme turns repeat dining into credits and experiences.`
- H1: `Loyalty Programme`

**Recommended metadata**
- Title: `Loyalty Programme Dubai | Private Chef Rewards | myCHEF`
- Meta: `Earn rewards every time you book private chef or catering with myCHEF Dubai. Learn how our loyalty programme works.`
- H1: `Loyalty Programme`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Join Loyalty"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /loyalty-programme)
**Priority:** Low

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /menus
**Page type:** Support page
**Primary keyword:** catering menus dubai
**Secondary keywords:** private chef menus dubai, bespoke menu dubai, catering packages menu

**Current metadata** (live, 2026-08-20)
- Title: `Catering Menus Dubai — Published Packages and Per-Person Prices | myCHEF`
- Meta: `Explore bespoke menu options from myCHEF Dubai. Fine dining, Mediterranean, Middle Eastern, Asian fusion, and more. Every menu is custom-designed for your event.`
- H1: `Bespoke Menus, Crafted for Every Palate`

**Recommended metadata**
- Title: `Catering Menus Dubai | Bespoke Packages & Per-Person Prices | myCHEF`
- Meta: `Browse bespoke catering menus and indicative per-person prices in Dubai. Private chef, buffet, BBQ, canapés, plated dinners and more.`
- H1: `Catering Menus Dubai | Bespoke Packages`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Request Menu Proposal"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /menus)
**Priority:** High

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /mychef-certified
**Page type:** Support page
**Primary keyword:** mychef certified chefs
**Secondary keywords:** certified private chef dubai, vetted chef dubai, food safety certified chefs

**Current metadata** (live, 2026-08-20)
- Title: `MyChef Certified Chefs Dubai | Quality | myCHEF Dubai`
- Meta: `Only MyChef Certified chefs make it to your table. Learn our audition, background-check, food-safety and halal competency standards for Dubai.`
- H1: `MyChef Certified`

**Recommended metadata**
- Title: `MyChef Certified Chefs Dubai | Vetted & Food-Safe | myCHEF`
- Meta: `MyChef Certified means independently vetted, licensed and food-safety-trained chefs. Learn about our certification standards.`
- H1: `MyChef Certified`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Meet Certified Chefs"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /mychef-certified)
**Priority:** Medium

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /mychef-membership
**Page type:** Support page
**Primary keyword:** mychef membership dubai
**Secondary keywords:** private chef membership dubai, priority booking membership, catering membership

**Current metadata** (live, 2026-08-20)
- Title: `myCHEF Membership Dubai | Priority Booking | myCHEF Dubai`
- Meta: `Join myCHEF Dubai membership for priority booking, quarterly dining credits, member-only pricing, and concierge support. Plans start from AED 99/month.`
- H1: `myCHEF Membership`

**Recommended metadata**
- Title: `myCHEF Membership Dubai | Priority Booking & Perks`
- Meta: `Join myCHEF Membership for priority chef booking, seasonal menus and exclusive perks across Dubai private dining and catering.`
- H1: `myCHEF Membership`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Join Membership"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /mychef-membership)
**Priority:** Low

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /mystery-dining-dubai
**Page type:** Support page
**Primary keyword:** mystery dining dubai
**Secondary keywords:** surprise menu dubai, private chef surprise dinner, mystery dinner party dubai

**Current metadata** (live, 2026-08-20)
- Title: `Mystery Dining Catering Dubai | from AED 700–950 per person | myCHEF`
- Meta: `Book a mystery dining experience in Dubai. A private chef creates a surprise multi-course menu tailored to your preferences and dietary needs.`
- H1: `Mystery Dining Dubai`

**Recommended metadata**
- Title: `Mystery Dining Dubai | Surprise Private Chef Menu | myCHEF`
- Meta: `Book a mystery dining experience in Dubai: a surprise menu crafted by a private chef. Indicative from AED 700–950pp.`
- H1: `Mystery Dining Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Book Mystery Dinner"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /mystery-dining-dubai)
**Priority:** Low

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /part-time-private-chef-dubai
**Page type:** Support page
**Primary keyword:** part time private chef dubai
**Secondary keywords:** private chef 2 days a week dubai, flexible chef dubai, part time cook dubai

**Current metadata** (live, 2026-08-20)
- Title: `Part Time Private Chef Catering Dubai | Quoted Per Schedule | myCHEF`
- Meta: `Hire a part-time private chef in Dubai for 2–3 days per week. Meal planning, shopping, cooking, and cleanup — regular support without full-time placement.`
- H1: `Part-Time Private Chef for Your Home`

**Recommended metadata**
- Title: `Part-Time Private Chef Dubai | 2–3 Days/Week | myCHEF`
- Meta: `Hire a part-time private chef in Dubai for 2–3 days per week. Flexible menus, grocery shopping and meal prep.`
- H1: `Part-Time Private Chef for Your Home`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Hire Part-Time Chef"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /part-time-private-chef-dubai)
**Priority:** Medium

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /partner-with-us
**Page type:** Support page
**Primary keyword:** partner with mychef dubai
**Secondary keywords:** chef partnership dubai, catering partnership, venue partner dubai

**Current metadata** (live, 2026-08-20)
- Title: `Partner With Us Dubai | Chef Partnerships | myCHEF Dubai`
- Meta: `Partner with myCHEF Dubai to offer private chef and luxury catering services to villa guests, yacht charter clients, wedding parties, and corporate contacts.`
- H1: `Partner With myCHEF Dubai`

**Recommended metadata**
- Title: `Partner With myCHEF Dubai | Venues, Concierge & Chefs`
- Meta: `Partner with myCHEF Dubai: venue referrals, concierge collaborations, chef network and corporate catering partnerships.`
- H1: `Partner With myCHEF Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Become a Partner"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /partner-with-us)
**Priority:** Medium

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /postpartum-meal-prep-dubai
**Page type:** Support page
**Primary keyword:** postpartum meal prep dubai
**Secondary keywords:** new mother meal prep dubai, recovery meals dubai, private chef postpartum

**Current metadata** (live, 2026-08-20)
- Title: `Postpartum Meal Prep Catering Dubai | from AED 1,898 / week | myCHEF`
- Meta: `Postpartum meal prep in Dubai by a private chef. Nutrient-dense, culturally appropriate recovery meals for new mothers during the fourth trimester.`
- H1: `Postpartum Meal Prep for New Mothers`

**Recommended metadata**
- Title: `Postpartum Meal Prep Dubai | Recovery Meals by a Chef | myCHEF`
- Meta: `Postpartum meal prep in Dubai for new mothers. Nourishing, halal-friendly recovery meals prepared by a private chef.`
- H1: `Postpartum Meal Prep for New Mothers`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Start Recovery Meals"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /postpartum-meal-prep-dubai)
**Priority:** Low

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /press
**Page type:** Support page
**Primary keyword:** mychef press kit dubai
**Secondary keywords:** media kit private chef dubai, catering press assets, mychef brand assets

**Current metadata** (live, 2026-08-20)
- Title: `Press & Media | Brand Assets & Media Kit | myCHEF Dubai`
- Meta: `Download the myCHEF Dubai press kit: brand facts, media assets, linkable resources, and contact details for journalists, bloggers, and partners.`
- H1: `Press Kit & Media Resources`

**Recommended metadata**
- Title: `Press & Media Kit | myCHEF Dubai Private Chef & Catering`
- Meta: `Download myCHEF Dubai press assets, brand kit, logos and media resources. For press, partnerships and influencer enquiries.`
- H1: `Press Kit & Media Resources`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Download Assets"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /press)
**Priority:** Low

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /private-cooking-classes-dubai
**Page type:** Support page
**Primary keyword:** private cooking classes dubai
**Secondary keywords:** chef cooking class dubai, at home cooking lesson dubai, culinary experience dubai

**Current metadata** (live, 2026-08-20)
- Title: `Private Cooking Classes Catering Dubai | from AED 700–950 per person | myCHEF`
- Meta: `Learn from a private chef with hands-on cooking classes in Dubai. Perfect for couples, families, and team building. Bespoke menus & premium ingredients.`
- H1: `Private Cooking Classes & Chef Experiences in Dubai`

**Recommended metadata**
- Title: `Private Cooking Classes Dubai | Chef-Led at Home | from AED 700pp | myCHEF`
- Meta: `Private cooking classes in Dubai with a professional chef in your home. Learn techniques, cuisines and menu ideas. Book a class.`
- H1: `Private Cooking Classes & Chef Experiences in Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Book Cooking Class"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /private-cooking-classes-dubai)
**Priority:** Medium

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /proposal-dinner-dubai
**Page type:** Support page
**Primary keyword:** proposal dinner dubai
**Secondary keywords:** private chef proposal dubai, romantic dinner dubai, engagement dinner dubai

**Current metadata** (live, 2026-08-20)
- Title: `Proposal Dinner Catering Dubai | from AED 1,200 | myCHEF`
- Meta: `Plan an unforgettable proposal dinner in Dubai with a private chef, personalised menu, floral styling, photography coordination, and perfect timing.`
- H1: `Proposal Dinner Planning in Dubai`

**Recommended metadata**
- Title: `Proposal Dinner Dubai | Private Chef from AED 1,200 | myCHEF`
- Meta: `Plan an unforgettable proposal dinner in Dubai with a private chef. Bespoke menu, romantic setup and discreet service.`
- H1: `Proposal Dinner Planning in Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Plan Proposal Dinner"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /proposal-dinner-dubai)
**Priority:** Medium-High

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /quality-guarantee-dubai
**Page type:** Support page
**Primary keyword:** quality guarantee dubai catering
**Secondary keywords:** catering satisfaction guarantee dubai, mychef guarantee

**Current metadata** (live, 2026-08-20)
- Title: `Quality Guarantee Dubai | Satisfaction | myCHEF Dubai`
- Meta: `myCHEF Dubai quality guarantee: vetted chefs, backup cover, written briefings, and fair resolution if your private chef or catering experience falls short.`
- H1: `Not Satisfied? We'll Make It Right`

**Recommended metadata**
- Title: `Quality Guarantee Dubai | myCHEF Catering Promise`
- Meta: `myCHEF Dubai quality guarantee: if you are not satisfied, we will make it right. Learn how we stand behind every event.`
- H1: `Not Satisfied? We'll Make It Right`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Book with Confidence"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /quality-guarantee-dubai)
**Priority:** Medium

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /referral-programme
**Page type:** Support page
**Primary keyword:** referral programme dubai
**Secondary keywords:** refer private chef dubai, catering referral aed 100, mychef refer a friend

**Current metadata** (live, 2026-08-20)
- Title: `Referral Programme Dubai | Give & Get AED 100 | myCHEF Dubai`
- Meta: `Refer friends to myCHEF Dubai and earn AED 100 credit for every booking. Your friend also receives AED 100 off their first private chef or catering experience.`
- H1: `Give AED 100, Get AED 100`

**Recommended metadata**
- Title: `Referral Programme Dubai | Give AED 100, Get AED 100 | myCHEF`
- Meta: `Refer friends to myCHEF Dubai and you both get AED 100 credit. Simple, trackable and no limit.`
- H1: `Give AED 100, Get AED 100`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Refer a Friend"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /referral-programme)
**Priority:** Low

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /review
**Page type:** Support page
**Primary keyword:** leave review mychef dubai
**Secondary keywords:** mychef review aed 50 credit, private chef review dubai

**Current metadata** (live, 2026-08-20)
- Title: `Leave a Review & Get AED 50 Credit | myCHEF Dubai`
- Meta: `Share your myCHEF Dubai experience and receive AED 50 credit toward your next private chef or catering booking.`
- H1: `Leave a Review & Get AED 50 Credit`

**Recommended metadata**
- Title: `Leave a Review & Get AED 50 Credit | myCHEF Dubai`
- Meta: `Leave a review for your myCHEF Dubai experience and receive AED 50 credit. Takes 2 minutes.`
- H1: `Leave a Review & Get AED 50 Credit`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Leave Review"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /review)
**Priority:** Low

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /thank-you
**Page type:** Support page
**Primary keyword:** catering quote received dubai
**Secondary keywords:** thank you mychef dubai, quote request confirmation

**Current metadata** (live, 2026-08-20)
- Title: ``
- Meta: ``
- H1: ``

**Recommended metadata**
- Title: `Thank You — Catering Quote Request Received | myCHEF`
- Meta: `Thank you for requesting a catering quote from myCHEF Dubai. We typically reply within 15 minutes during business hours.`
- H1: `Thank You for Your Quote Request`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Refer a Friend"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /thank-you)
**Priority:** Medium

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /tourist-villa-chef-dubai
**Page type:** Support page
**Primary keyword:** tourist villa chef dubai
**Secondary keywords:** holiday chef dubai, short stay private chef dubai, villa rental chef dubai

**Current metadata** (live, 2026-08-20)
- Title: `Tourist Villa Chef Catering Dubai | from AED 700–950 per person | myCHEF`
- Meta: `Tourist villa chef packages in Dubai. Multi-day private chef service for luxury villa rentals, with themed dinners and an Arabic feast finale.`
- H1: `Your Private Chef for Your Dubai Villa Stay`

**Recommended metadata**
- Title: `Tourist Villa Chef Dubai | Multi-Day Private Chef | myCHEF`
- Meta: `Hire a private chef for your Dubai villa stay. Multi-day holiday chef service for families and groups. Indicative from AED 700–950pp.`
- H1: `Your Private Chef for Your Dubai Villa Stay`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Book Holiday Chef"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /tourist-villa-chef-dubai)
**Priority:** Medium

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /venue-partners
**Page type:** Support page
**Primary keyword:** venue partners dubai catering
**Secondary keywords:** wedding venue partners dubai, event venues dubai catering, preferred caterer dubai

**Current metadata** (live, 2026-08-20)
- Title: `Venue Partners | Preferred Catering | myCHEF Dubai`
- Meta: `Discover Dubai venues where myCHEF provides private chef and catering services. From yacht charters to luxury villas and event spaces, we coordinate catering at distinguished locations.`
- H1: `Venue Partners`

**Recommended metadata**
- Title: `Venue Partners Dubai | Preferred Catering & Private Chef | myCHEF`
- Meta: `Our preferred venue partners across Dubai for weddings, corporate events, yachts and private celebrations. Enquire about packages.`
- H1: `Wedding & Event Venue Partners Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Partner Enquiry"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /venue-partners)
**Priority:** Medium

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /vip-club
**Page type:** Support page
**Primary keyword:** mychef vip club dubai
**Secondary keywords:** private chef membership dubai, priority booking chef dubai

**Current metadata** (live, 2026-08-20)
- Title: `myCHEF VIP Club Membership | myCHEF Dubai`
- Meta: `Join the myCHEF VIP Club for priority private chef bookings, exclusive menus, member rates, and concierge dining across Dubai.`
- H1: `myCHEF VIP Club`

**Recommended metadata**
- Title: `myCHEF VIP Club Dubai | Priority Booking & Perks`
- Meta: `Join the myCHEF VIP Club for priority chef booking, seasonal menus and member-only perks in Dubai.`
- H1: `VIP Club Dubai | Priority Private Chef Access`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Join VIP Club"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /vip-club)
**Priority:** Low

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /weekly-meal-prep-dubai
**Page type:** Support page
**Primary keyword:** weekly meal prep dubai
**Secondary keywords:** private chef meal prep dubai, meal prep service dubai, healthy weekly meals dubai

**Current metadata** (live, 2026-08-20)
- Title: `Weekly Meal Prep Dubai | from AED 1,898 per week | myCHEF`
- Meta: `Weekly meal prep in Dubai by a private chef. Fresh, portioned meals prepared in your home. Starting from AED 1,898/week. Halal, healthy, and fully customised.`
- H1: `Weekly Meal Prep by a Private Chef in Dubai`

**Recommended metadata**
- Title: `Weekly Meal Prep Dubai | Private Chef from AED 1,898/week | myCHEF`
- Meta: `Weekly meal prep in Dubai by a private chef. Fresh, customised meals cooked in your kitchen. From AED 1,898/week.`
- H1: `Weekly Meal Prep by a Private Chef in Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Start Weekly Prep"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /weekly-meal-prep-dubai)
**Priority:** High

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

### /wellness-meal-prep-dubai
**Page type:** Support page
**Primary keyword:** wellness meal prep dubai
**Secondary keywords:** nutritionist meal prep dubai, weight management meals dubai, healthy meal plan dubai

**Current metadata** (live, 2026-08-20)
- Title: `Wellness Meal Prep Catering Dubai | from AED 1,898 / week | myCHEF`
- Meta: `Wellness meal prep in Dubai by a private chef. Macro-calculated, fitness-focused, and medical-condition-friendly meals. Optional nutritionist consultation.`
- H1: `Wellness Meal Prep Dubai`

**Recommended metadata**
- Title: `Wellness Meal Prep Dubai | Nutritionist-Aligned | myCHEF`
- Meta: `Wellness meal prep in Dubai: nutritionist-aligned programmes for fitness, weight management, clinical and postpartum needs.`
- H1: `Wellness Meal Prep Dubai`

**Reason:** Front-load primary keyword, add click triggers (price/benefit/area), and align H1 with search intent.

**CTA recommendation:** "Start Wellness Plan"
**WhatsApp prefilled message:** Hi myCHEF Dubai, I would like a quote (via /wellness-meal-prep-dubai)
**Priority:** Medium

**CRO:** Add TrustSignalStrip and visible response-time microcopy; ensure primary CTA is above the fold on mobile; add breadcrumb schema.
**Internal links OUT:** Link to `/inquiry`, `/private-chef-dubai`, `/catering-dubai`, `/faq` and relevant service pages.
**Internal links IN:** Add footer and navigation links; link from relevant service pages and guides.
**Schema:** Add `FAQPage` schema where FAQs exist; add `LocalBusiness`/`Organization` to contact pages; add `HowTo` for process pages.

## F. Cross-Cutting Recommendations for This Section


### Internal linking architecture
- **From every location page:** link to the 2–3 most relevant service hubs (`/private-chef-dubai`, `/catering-dubai`, `/yachts`, `/villas-private-residences`, `/corporate`) using anchors that include the location name, e.g. “private chef Dubai Marina”.
- **From every service/occasion page:** add an “Also available in” block linking to the 3–5 most relevant location pages (e.g., Yachts → Dubai Marina, Palm Jumeirah, JBR; Villas → Emirates Hills, Palm Jumeirah, Jumeirah).
- **From every guide:** add 2–3 contextual links to service pages and 1 link to a related guide using question/keyword anchor text.
- **From every blog post:** add inline links to the relevant service page, location page and guide. Example: the private-chef-cost post should link to `/private-chef-dubai`, `/dubai-catering-prices-guide` and `/locations/palm-jumeirah`.
- **From chef profiles:** link to the cuisine pages matching the chef’s specialty and to 2–3 location pages they typically serve.

### Mobile CRO
- Add the existing sticky mobile CTA bar to all guide, blog, chef and support pages (currently missing on several informational pages).
- Shorten hero sections on guide/support pages so the first CTA is visible without scrolling on a 6.1-inch screen.
- Make WhatsApp button tap-target at least 48×48 px and keep the message pre-filled with page context.

### Trust optimization
- Ensure `TrustSignalStrip` (AED 5M liability insurance, vetted chefs, halal-first standards) is present on every support/experience page; add it to `/inquiry`, `/thank-you`, `/contact`, `/faq` and `/review` if absent.
- Add a visible “Typical 15-min reply during business hours” line within one thumb-scroll of every primary CTA.
- On chef profiles, display certification names and dates; once real reviews exist, add aggregate rating markup under `Person` schema.

### Pricing strategy
- Keep the current “from AED X” or “AED X–Y per person” language and add “indicative — custom quote on request” directly under every price table/card.
- On experience pages that quote a tight band (e.g., AED 700–950pp), test adding a single higher anchor (“from AED 700pp”) in the title tag to match price-sensitive searches without overpromising.
- Ensure `/inquiry` and `/menus` do not display exact totals without context; use ranges and “based on menu and guest count”.

### WhatsApp conversion
Use page-specific prefilled messages (examples already included in blueprints above). In general:
- **Location pages:** “Hi myCHEF Dubai, I’d like a quote for [service] in [Location].”
- **Guide pages:** “Hi myCHEF Dubai, I read your [guide name] and would like a quote for [topic].”
- **Blog posts:** “Hi myCHEF Dubai, I read [post title] and would like a custom quote.”
- **Support pages:** keep the existing `/inquiry` primary CTA but make WhatsApp secondary with a message that repeats the page topic.

### FAQ system
- Ensure every page with visible FAQs also includes `FAQPage` JSON-LD. `/faq` currently shows no schema in source; add it.
- Consolidate duplicate questions across location pages into the location-specific FAQ (already mostly done) and cross-link to `/faq` for generic questions.
- Add 2–3 PAA-derived questions to each guide based on competitor pages (e.g., “How far in advance should I book a caterer in Dubai?” already exists).

## G. Implementation Priority Matrix

|Priority|Pages / Changes|Expected Impact|Effort|
|---|---|---|---|
|P0 — Critical|Inquiry title/H1; Dubai catering prices guide title/meta; private-chef-cost blog title/CTA; location hub title|Conversion + CTR|Low|
|P1 — High|Top 8 location pages title/meta/H1; all guide title front-loading; chef profile titles/H1; FAQ schema; sticky CTA on informational pages|CTR + qualified inquiries|Low–Medium|
|P2 — Medium|Remaining 7 location pages; support page H1s and schema; internal linking from guides/blogs to services/locations; WhatsApp message customization|Long-tail rankings + conversion|Medium|
|P3 — Low|Chef Person schema enrichment (post-approval); gallery alt text; press kit H1; loyalty/referral page UX polish|E-E-A-T + brand|Low–Medium|

---

**Report generated from:** live crawl of `https://www.mychef.ae` (206 URLs) and local codebase `/Users/openclaw/Movies/mychef dubai/app` on 2026-08-20.

## H. Sources Consulted

### Live site & codebase (primary evidence)
- `https://www.mychef.ae` — live site crawl of all 206 URLs in `public/sitemap.xml` using `curl`, 2026-08-20.
- `/Users/openclaw/Movies/mychef dubai/app/public/sitemap.xml` — official URL list and priorities.
- `/Users/openclaw/Movies/mychef dubai/app/src/routes.tsx` — route-to-component mapping.
- `/Users/openclaw/Movies/mychef dubai/app/src/data/locations.ts` — location page content, schema and FAQs.
- `/Users/openclaw/Movies/mychef dubai/app/src/pages/guides/*.tsx`, `/app/src/pages/blog/*.tsx`, `/app/src/pages/chefs/*.tsx`, `/app/src/pages/*.tsx` — page-level titles, descriptions, H1s, CTAs and schema.

### Competitor / SERP observations (title/description patterns, pricing cues, PAA-style questions)
- Splidu private chef Dubai — title pattern “Hire a private chef in Dubai from AED 200/pp” and rating star trigger. Source: [splidu.com/private_chef](https://splidu.com/private_chef) (accessed 2026-08-20).
- Chef On Demand Dubai cost content — 2026 price-breakdown posts for private chef cost, birthday party, weekly meal prep and Ramadan Iftar. Source: [chefondemand.it/blog/en/private-chef-dubai-cost/](https://www.chefondemand.it/blog/en/private-chef-dubai-cost/) (accessed 2026-08-20).
- Take a Chef Palm Jumeirah — per-person pricing (≈AED 305–482) in title/SERP. Source: [takeachef.com/en-ae/private-chef/the-palm-jumeirah](https://www.takeachef.com/en-ae/private-chef/the-palm-jumeirah) (accessed 2026-08-20).
- ChefMaison Palm Jumeirah — area-specific private chef landing page and pricing. Source: [chefmaison.com/en-ae/services/private-chef/palm-jumeirah/](https://chefmaison.com/en-ae/services/private-chef/palm-jumeirah/) (accessed 2026-08-20).
- Baguette Catering wedding checklist Dubai — competitor checklist content. Source: [baguette.ae/wedding-catering-checklist-dubai/](https://baguette.ae/wedding-catering-checklist-dubai/) (accessed 2026-08-20).
- Dish Catering yacht catering Dubai — menu formats and marina coverage. Source: [dish.ae/blogs/yacht-catering-dubai-and-abu-dhabi/](https://dish.ae/blogs/yacht-catering-dubai-and-abu-dhabi/) (accessed 2026-08-20).
- Private Chefs Atelier cost guide — structure and PAA-style “what affects cost” questions. Source: [privatechefsatelier.com/post/how-much-does-a-private-chef-cost-in-dubai](https://www.privatechefsatelier.com/post/how-much-does-a-private-chef-cost-in-dubai) (accessed 2026-08-20).
- Eventify Dubai corporate catering guide — non-negotiables and service-style questions. Source: [eventifydubai.com/blog/corporate-catering-dubai-guide/](https://eventifydubai.com/blog/corporate-catering-dubai-guide/) (accessed 2026-08-20).
- TAK TAK DIFC event catering — DIFC-specific corporate catering page. Source: [taktak.ae/services/dubai/downtown-dubai/difc/event-catering-services](https://www.taktak.ae/services/dubai/downtown-dubai/difc/event-catering-services) (accessed 2026-08-20).
- myCHEF Dubai live pages referenced throughout for current title/H1/meta baseline.

*All search-volume, ranking-position and click-through claims are labelled DATA NOT AVAILABLE where no tool access existed. Keyword priority is based on commercial intent, query specificity and competitor coverage, not volume estimates.*
