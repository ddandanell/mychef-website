# mychef.ae Site Inventory & Baseline Report

**Section:** `site-inventory-baseline`  
**Project:** myCHEF.ae CONVERSION + CTR + KEYWORD OPTIMIZATION BLUE BOOK  
**Date:** 2026-08-20  
**Analyst:** Kimi Code CLI (CRO/SEO/UX Research)  

---

## Executive Summary

1. **Scale:** The site has **206 indexable URLs** across 17 categories. Coverage is excellent for Dubai private-chef/catering verticals, but metadata quality is inconsistent.
2. **Critical metadata failures:** Five indexable pages have meta descriptions shorter than 10 characters (`/fathers-day-catering-dubai`, `/mothers-day-catering-dubai`, `/new-year-catering-dubai`, `/valentines-day-catering-dubai`, `/chefs-table-dubai`). These will appear blank or auto-truncated in SERPs.
3. **Meta length epidemic:** **105 of 206 pages** (51%) have meta descriptions longer than 160 characters. Google will truncate most of them, hiding CTAs and value propositions.
4. **Title-tag bloat:** **21 pages** have title tags longer than 70 characters, risking truncation before the brand pipe.
5. **Schema coverage is strong:** Most commercial pages implement `Service` + `FAQPage` + `BreadcrumbList`. Blogs/guides implement `Article` + `FAQPage`. Home uses `ProfessionalService` for the organization.
6. **Orphan/indexation gaps:** `/school-catering-dubai`, `/nursery-catering-dubai`, `/government-event-catering-dubai`, `/healthcare-catering-dubai`, `/university-catering-dubai`, `/inquiry`, and `/thank-you` exist as routes but are absent from `public/sitemap.xml`.
7. **WhatsApp CTA hygiene:** Most service pages have page-specific prefilled messages, but shared components (`HeroSection`, `CTASection`) use generic messages with missing page paths (e.g. `via mychef.ae/`), losing attribution.
8. **Duplicate/ambiguous intent:** Several holiday pages (`/romantic-dinner-dubai` vs `/valentines-day-catering-dubai`, `/mothers-day-catering-dubai` vs general occasion pages) could cannibalize unless titles/H1s clearly differentiate.
9. **Thin-content risk:** `HandoffPage` blog URLs (`/blog/brunch-at-home-dubai`, etc.) are indexed in the sitemap but render placeholder content, creating a low-quality signal.
10. **Commercial importance is front-loaded:** 11 core hubs + 16 location pages + key occasion/format pages drive the highest inquiry value. Optimizing these first maximizes qualified leads.

---

## Data Availability

| Data source | Status | Note |
|---|---|---|
| Live site HTML/metadata | Available | Crawled 206 URLs from `public/sitemap.xml` on 2026-08-20 |
| Source code (`/app/src`) | Available | Inspected page components, SEO component, routes, schemas |
| Google Search Console | DATA NOT AVAILABLE | DNS/domain access not provided to agent |
| GA4 | DATA NOT AVAILABLE | No access to analytics interface |
| Microsoft Clarity / heatmaps | DATA NOT AVAILABLE | Not installed or access unavailable |
| Ahrefs / Semrush / paid keyword tools | DATA NOT AVAILABLE | No confirmed access |

All claims below are sourced from live-site evidence, source-code inspection, and public SERP signals.

---

## Methodology

1. Parsed `app/public/sitemap.xml` for the canonical URL list (206 URLs).
2. Fetched each URL's rendered HTML and extracted `<title>`, `<meta name="description">`, `<h1>`, and canonical.
3. Cross-referenced URLs against `app/src/routes.tsx` to identify orphan/missing routes.
4. Inspected source files for the 11 core commercial hubs, `SEO.tsx`, `PageHero.tsx`, `HeroSection.tsx`, `CTASection.tsx`, `ServiceLandingPage.tsx`, `LocationDetail.tsx`, and sample blog/guide pages.
5. Categorized every URL by page type, commercial importance, search intent, and apparent keyword target.
6. Flagged metadata length issues, missing/truncated meta, schema gaps, and thin-content pages.

---

## Inventory Summary by Category

| Category | URLs | High Priority | Medium | Informational | Low | Issues Found |
|---|---:|---:|---:|---:|---:|---|
| Blog posts | 21 | 2 | 1 | 18 | 0 | 16 |
| Chef profiles | 4 | 0 | 4 | 0 | 0 | 4 |
| Core commercial hubs | 10 | 10 | 0 | 0 | 0 | 6 |
| Corporate & institutional | 13 | 3 | 10 | 0 | 0 | 9 |
| Cuisines & dietary | 20 | 0 | 20 | 0 | 0 | 14 |
| Food formats | 18 | 0 | 18 | 0 | 0 | 15 |
| Guides & calculators | 15 | 4 | 4 | 7 | 0 | 6 |
| Home | 1 | 1 | 0 | 0 | 0 | 1 |
| Legal & utility | 3 | 0 | 0 | 0 | 3 | 0 |
| Location pages | 16 | 16 | 0 | 0 | 0 | 15 |
| Occasions & parties | 19 | 4 | 15 | 0 | 0 | 12 |
| Other | 3 | 0 | 2 | 1 | 0 | 3 |
| Packages & experiences | 17 | 1 | 15 | 0 | 1 | 10 |
| Partner pages | 4 | 0 | 4 | 0 | 0 | 1 |
| Seasonal & occasions | 17 | 0 | 17 | 0 | 0 | 12 |
| Trust, support & conversion | 25 | 0 | 15 | 0 | 10 | 8 |

## Complete URL Inventory

| URL | Category | Title | Meta Length | H1 | Importance | Intent | Issues |
|---|---|---|---:|---|---|---|---|
| `/blog` | Blog posts | Catering Blog Dubai \| Real Prices, Menus &amp; How to ... | 85 | Private Chef &amp; Catering Blog | Medium | Commercial Investigation | title-too-long |
| `/blog/best-private-chef-birthday-dinner-dubai` | Blog posts | The Private Chef Birthday Dinner Guide for Dubai \| myC... | 140 | Best Private Chef Birthday Dinner in Dubai: Menu I... | Informational | Commercial Investigation | - |
| `/blog/brunch-at-home-dubai` | Blog posts | Brunch at Home Dubai: How to Host a Standout Spread (20... | 163 | Brunch at Home Dubai: How to Host a Standout Sprea... | Informational | Informational | meta-too-long, title-too-long |
| `/blog/corporate-catering-full-service-vs-drop-off` | Blog posts | Corporate Catering: Full-Service vs Drop-Off \| myCHEF ... | 130 | Corporate Catering: Full-Service vs Drop-Off | Informational | Commercial Investigation | - |
| `/blog/corporate-event-catering-ideas-dubai` | Blog posts | Corporate Event Catering Ideas Dubai (2026 Guide) \| my... | 171 | Corporate Event Catering Ideas for Dubai Offices —... | High | Informational | meta-too-long |
| `/blog/dinner-party-menu-ideas-dubai` | Blog posts | Dinner Party Menu Ideas Dubai: A Host's 2026 Guide \| m... | 153 | Dinner Party Menu Ideas for Dubai Hosts — Real Pri... | Informational | Informational | - |
| `/blog/grazing-table-vs-buffet-dubai` | Blog posts | Grazing Table vs Buffet Dubai: How to Choose (2026 Guid... | 192 | Grazing Table vs Buffet in Dubai: How to Choose — ... | Informational | Commercial Investigation | meta-too-long, title-too-long |
| `/blog/halal-private-dining-dubai-what-to-ask` | Blog posts | Halal Private Dining in Dubai: What to Ask \| myCHEF Du... | 156 | Halal Private Dining in Dubai: What to Ask Before ... | Informational | Commercial Investigation | - |
| `/blog/how-far-ahead-book-caterer-dubai` | Blog posts | How Far Ahead to Book a Caterer Dubai: 2026 Timeline Gu... | 144 | How Far Ahead to Book a Caterer in Dubai — Real Pr... | Informational | Commercial Investigation | title-too-long |
| `/blog/how-much-does-private-chef-cost-dubai` | Blog posts | How Much Does a Private Chef Cost in Dubai? \| myCHEF D... | 137 | How Much Does a Private Chef Cost in Dubai? | Informational | Commercial Investigation | - |
| `/blog/how-to-hire-a-private-chef-dubai` | Blog posts | How to Hire a Private Chef Dubai: 2026 Cost &amp; Booki... | 159 | How to Hire a Private Chef in Dubai (Step by Step)... | Informational | Commercial Investigation | title-too-long |
| `/blog/iftar-at-home-dubai` | Blog posts | Iftar at Home Dubai: Menu, Timing &amp; Cost Guide \| m... | 147 | Iftar at Home in Dubai: A Host's Menu, Timing &amp... | Informational | Commercial Investigation | - |
| `/blog/nye-party-catering-dubai` | Blog posts | NYE Party Catering Dubai: The Host's Planning Guide \| ... | 175 | NYE Party Catering Dubai: The Host's Planning Guid... | Informational | Commercial Investigation | meta-too-long |
| `/blog/private-chef-date-night-dubai` | Blog posts | Private Chef Date Night Dubai: Ideas &amp; Costs for Tw... | 161 | Private Chef Date Night Dubai: A Real Guide for Tw... | Informational | Commercial Investigation | meta-too-long, title-too-long |
| `/blog/private-chef-palm-jumeirah-guide` | Blog posts | Palm Jumeirah Villa Dining — A Local Guide \| myCHEF Du... | 165 | Private Chef Palm Jumeirah: A Complete Guide to Di... | Informational | Informational | meta-too-long |
| `/blog/private-chef-vs-restaurant-dubai` | Blog posts | Private Chef vs Restaurant Dubai: Which Wins a Special ... | 165 | Private Chef vs Restaurant Dubai: Choosing for a S... | Informational | Commercial Investigation | meta-too-long, title-too-long |
| `/blog/ramadan-iftar-catering-trends-2026` | Blog posts | Ramadan &amp; Iftar Catering Trends 2026 \| myCHEF Duba | 161 | Ramadan Iftar Catering Trends for 2026 | Informational | Informational | meta-too-long |
| `/blog/vegan-catering-dubai-guide` | Blog posts | Plant Based Catering Dubai — What to Expect \| myCHEF D... | 136 | Plant Based Catering Dubai — What to Expect | Informational | Commercial Investigation | - |
| `/blog/wedding-catering-cost-dubai` | Blog posts | Wedding Catering Cost Dubai: What to Budget in 2026 \| ... | 174 | Wedding Catering Cost in Dubai: What It Costs to F... | High | Commercial Investigation | meta-too-long |
| `/blog/weekly-meal-prep-vs-full-time-chef-dubai` | Blog posts | Weekly Meal Prep vs a Full-Time Chef in Dubai \| myCHEF... | 155 | Weekly Meal Prep vs Hiring a Full-Time Chef in Dub... | Informational | Commercial Investigation | - |
| `/blog/yacht-party-menu-ideas-dubai` | Blog posts | Yacht Party Menu Ideas in Dubai \| myCHEF Dubai | 141 | Yacht Party Menu Ideas in Dubai | Informational | Informational | - |
| `/chefs/ahmed-executive-chef` | Chef profiles | Ahmed Al-Rashid \| Executive Chef \| myCHEF Dubai | 203 | Ahmed Al-Rashid | Medium | Informational | meta-too-long |
| `/chefs/layla-middle-eastern-chef` | Chef profiles | Layla Hassan \| Middle Eastern Chef \| myCHEF Dubai | 199 | Layla Hassan | Medium | Informational | meta-too-long |
| `/chefs/marco-italian-chef` | Chef profiles | Marco Rossi \| Independent partner chef \| myCHEF Dubai | 213 | Marco Rossi | Medium | Informational | meta-too-long |
| `/chefs/sofia-pastry-chef` | Chef profiles | Sofia Moretti \| Pastry Chef \| myCHEF Dubai | 203 | Sofia Moretti | Medium | Informational | meta-too-long |
| `/catering-dubai` | Core commercial hubs | Catering Dubai \| Buffet, BBQ &amp; Plated \| from AED ... | 183 | Luxury Catering for Events in Dubai | High | Commercial Transactional | meta-too-long |
| `/catering-packages-dubai` | Core commercial hubs | Catering Packages Dubai \| from AED 90 per person \| my... | 129 | Catering Packages in Dubai | High | Commercial Transactional | - |
| `/corporate` | Core commercial hubs | Corporate Catering Dubai \| Menus &amp; Prices \| myCHE | 148 | Corporate Dining &amp; Event Catering Dubai | High | Commercial Investigation | - |
| `/events` | Core commercial hubs | Event Catering Dubai \| from AED 120 per person \| myCH | 168 | Event Catering Dubai | High | Commercial Transactional | meta-too-long |
| `/luxury-dining-experiences` | Core commercial hubs | Luxury Private Dining Dubai \| from AED 950 per person ... | 166 | Luxury Private Dining in Dubai | High | Informational | meta-too-long |
| `/party-catering-dubai` | Core commercial hubs | Party Catering Dubai \| from AED 120 per person \| myCH | 164 | Party Catering in Dubai | High | Commercial Transactional | meta-too-long |
| `/private-chef-dubai` | Core commercial hubs | Private Chef Dubai \| Hire from AED 700pp \| myCHEF | 150 | Hire a Private Chef in Dubai | High | Commercial Transactional | - |
| `/private-chef-prices-dubai` | Core commercial hubs | Private Chef Cost Dubai \| Prices AED 700–950 per perso... | 93 | Private Chef Prices in Dubai | High | Commercial Investigation | - |
| `/villas-private-residences` | Core commercial hubs | Villa Catering Dubai \| Private Chef Dining, from AED 7... | 166 | Villa Private Chef Dubai | High | Commercial Transactional | meta-too-long, title-too-long |
| `/yachts` | Core commercial hubs | Yacht Catering Dubai \| from AED 150 per person \| myCH | 158 | Yacht Catering Dubai | High | Commercial Transactional | - |
| `/brand-activation-catering-dubai` | Corporate & institutional | Brand Activation Catering Dubai \| from AED 700 per per... | 147 | Brand Activation Catering in Dubai | Medium | Commercial Transactional | - |
| `/business-lunch-catering-dubai` | Corporate & institutional | Business Lunch Catering Dubai \| From AED 90 Per Head | 176 | Business Lunch Catering in Dubai | High | Commercial Transactional | meta-too-long |
| `/conference-catering-dubai` | Corporate & institutional | Conference Catering Dubai \| Menus &amp; Prices \| myCH | 160 | Conference Catering in Dubai | Medium | Commercial Investigation | - |
| `/corporate-event-catering-dubai` | Corporate & institutional | Corporate Event Catering Dubai \| Menus &amp; Prices \|... | 171 | Corporate Event Catering in Dubai | High | Commercial Investigation | meta-too-long |
| `/corporate-meal-prep-dubai` | Corporate & institutional | Corporate Meal Prep Catering Dubai \| Menus &amp; Price... | 168 | Corporate Meal Prep in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/corporate-retainer-dubai` | Corporate & institutional | Corporate Retainer Catering Dubai \| Menus &amp; Prices... | 165 | Corporate Retainer Catering | Medium | Commercial Investigation | meta-too-long |
| `/exhibition-catering-dubai` | Corporate & institutional | Exhibition Catering Dubai \| stand catering from AED 70... | 184 | Exhibition &amp; Trade Show Catering in Dubai | Medium | Commercial Transactional | meta-too-long |
| `/film-crew-catering-dubai` | Corporate & institutional | Film Crew Catering Dubai \| Menus &amp; Prices \| myCHE | 167 | Film Crew Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/gala-dinner-catering-dubai` | Corporate & institutional | Gala Dinner Catering Dubai \| from AED 700 per person \... | 148 | Gala Dinners Worthy of the Occasion | Medium | Commercial Transactional | - |
| `/office-catering-dubai` | Corporate & institutional | Office Catering Dubai \| Prices From AED 90 Per Head \|... | 174 | Office Catering in Dubai | High | Commercial Investigation | meta-too-long |
| `/product-launch-catering-dubai` | Corporate & institutional | Product Launch Catering Dubai \| Menus &amp; Prices \| ... | 133 | Product Launch Catering in Dubai | Medium | Commercial Investigation | - |
| `/production-catering-dubai` | Corporate & institutional | Production Catering Dubai \| Menus &amp; Prices \| myCH | 169 | Production Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/staff-meals-catering-dubai` | Corporate & institutional | Staff Meals Catering Dubai \| Menus &amp; Prices \| myC... | 170 | Staff Meals Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/arabic-catering-dubai` | Cuisines & dietary | Arabic Catering Dubai \| Menus &amp; Prices \| myCHEF | 164 | Arabic Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/asian-catering-dubai` | Cuisines & dietary | Pan-Asian Catering Dubai \| Menus &amp; Prices \| myCHE | 164 | Asian Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/cuisines-dubai` | Cuisines & dietary | Cuisines Catering Dubai \| Per-Head Prices from AED 90 ... | 157 | Catering by Cuisine in Dubai | Medium | Commercial Investigation | - |
| `/dairy-free-catering-dubai` | Cuisines & dietary | Dairy Free Catering Dubai \| Menus &amp; Prices \| myCH | 160 | Dairy-Free Catering in Dubai | Medium | Commercial Investigation | - |
| `/fodmap-catering-dubai` | Cuisines & dietary | Low-FODMAP Catering Dubai \| Menus &amp; Prices \| myCH | 173 | FODMAP-Friendly Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/gluten-free-catering-dubai` | Cuisines & dietary | Gluten Free Catering Dubai \| Menus &amp; Prices \| myC... | 156 | Gluten-Free Catering in Dubai | Medium | Commercial Investigation | - |
| `/halal-catering-dubai` | Cuisines & dietary | Halal Catering Dubai \| Menus &amp; Prices \| myCHEF | 163 | Halal Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/halal-private-dining-dubai` | Cuisines & dietary | Halal Private Dining Catering Dubai \| from AED 700 per... | 201 | Halal Private Dining in Dubai | Medium | Informational | meta-too-long |
| `/healthy-catering-dubai` | Cuisines & dietary | Healthy Catering Dubai \| Menus &amp; Prices \| myCHEF | 169 | Healthy Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/indian-catering-dubai` | Cuisines & dietary | Indian Catering Dubai \| Menus &amp; Prices \| myCHEF | 166 | Indian Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/italian-catering-dubai` | Cuisines & dietary | Italian Catering Dubai \| Menus &amp; Prices \| myCHEF | 164 | Italian Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/jain-catering-dubai` | Cuisines & dietary | Jain Catering Dubai \| Menus &amp; Prices \| myCHEF | 145 | Jain Catering in Dubai | Medium | Commercial Investigation | - |
| `/keto-catering-dubai` | Cuisines & dietary | Keto Catering Dubai \| Menus &amp; Prices \| myCHEF | 151 | Keto &amp; Low-Carb Catering in Dubai | Medium | Commercial Investigation | - |
| `/mediterranean-catering-dubai` | Cuisines & dietary | Mediterranean Catering Dubai \| Menus &amp; Prices \| m... | 162 | Mediterranean Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/nut-free-catering-dubai` | Cuisines & dietary | Nut Free Catering Dubai \| Menus &amp; Prices \| myCHEF | 150 | Nut-Free Catering in Dubai | Medium | Commercial Investigation | - |
| `/pescatarian-catering-dubai` | Cuisines & dietary | Pescatarian Catering Dubai \| Menus &amp; Prices \| myC... | 179 | Pescatarian Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/sugar-free-catering-dubai` | Cuisines & dietary | Sugar Free Catering Dubai \| Menus &amp; Prices \| myCH | 165 | Sugar-Free Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/sushi-catering-dubai` | Cuisines & dietary | Sushi Catering Dubai \| Menus &amp; Prices \| myCHEF | 164 | Sushi Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/vegan-catering-dubai` | Cuisines & dietary | Vegan Catering Dubai \| Menus &amp; Prices \| myCHEF | 166 | Vegan Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/vegetarian-catering-dubai` | Cuisines & dietary | Vegetarian Catering Dubai \| Menus &amp; Prices \| myCH | 162 | Vegetarian Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/bar-services-dubai` | Food formats | Bar Services Catering Dubai \| mocktail &amp; barista b... | 144 | Premium Bar Services &amp; Bartender Hire in Dubai | Medium | Informational | title-too-long |
| `/bbq-catering-dubai` | Food formats | BBQ Catering Dubai \| Menus &amp; Prices \| myCHEF | 165 | BBQ Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/breakfast-catering-dubai` | Food formats | Breakfast Catering Dubai \| Menus &amp; Prices \| myCHE | 177 | Breakfast Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/brunch-catering-dubai` | Food formats | Brunch Catering Dubai \| Menus &amp; Prices \| myCHEF | 148 | Brunch Catering &amp; Private Breakfast Chef in Du... | Medium | Commercial Investigation | - |
| `/buffet-catering-dubai` | Food formats | Buffet Catering Dubai \| Menus &amp; Prices \| myCHEF | 167 | Buffet Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/canape-catering-dubai` | Food formats | Canape Catering Dubai \| Menus &amp; Prices \| myCHEF | 161 | Canapé Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/cocktail-party-catering-dubai` | Food formats | Cocktail Party Catering Dubai \| Menus &amp; Prices \| ... | 174 | Cocktail Party Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/coffee-tea-service-dubai` | Food formats | Coffee Tea Service Catering Dubai \| Barista Hire from ... | 154 | Coffee &amp; Tea Service in Dubai | Medium | Informational | title-too-long |
| `/dessert-cart-dubai` | Food formats | Dessert Cart Catering Dubai \| from AED 700 per person ... | 155 | Gelato &amp; Dessert Cart in Dubai | Medium | Informational | - |
| `/dessert-table-catering-dubai` | Food formats | Dessert Table Catering Dubai \| Menus &amp; Prices \| m... | 167 | Dessert Tables in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/drop-off-catering-dubai` | Food formats | Drop Off Catering Dubai \| from AED 90 per person \| my... | 179 | Drop-Off Catering in Dubai | Medium | Commercial Transactional | meta-too-long |
| `/finger-food-catering-dubai` | Food formats | Finger Food Catering Dubai \| Menus &amp; Prices \| myC... | 164 | Finger Food Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/grazing-table-dubai` | Food formats | Grazing Table Catering Dubai \| Prices from AED 150 per... | 163 | Grazing Tables in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/live-cooking-stations-dubai` | Food formats | Live Cooking Stations Catering Dubai \| from AED 700 pe... | 176 | Live Cooking Stations in Dubai | Medium | Informational | meta-too-long, title-too-long |
| `/mocktail-bar-catering-dubai` | Food formats | Mocktail Bar Catering Dubai \| Menus &amp; Prices \| my... | 168 | Mocktail Bar Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/oyster-bar-dubai` | Food formats | Oyster Bar Catering Dubai \| from AED 700–950 per perso... | 154 | Oyster &amp; Seafood Bar in Dubai | Medium | Informational | - |
| `/shawarma-station-dubai` | Food formats | Shawarma Station Catering Dubai \| from AED 150 per per... | 154 | Live Shawarma &amp; Kebab Station in Dubai | Medium | Informational | - |
| `/tasting-menu-dubai` | Food formats | Tasting Menu Catering Dubai \| from AED 1,400 per perso... | 171 | Tasting Menu &amp; Chef’s Table in Dubai | Medium | Informational | meta-too-long |
| `/buffet-vs-plated-dubai` | Guides & calculators | Buffet vs Plated Dubai: Which Catering Style Wins? \| m... | 146 | Buffet vs Plated Service: Choosing the Right Forma... | Medium | Commercial Investigation | - |
| `/catering-cost-calculator-dubai` | Guides & calculators | Catering Cost Calculator Dubai \| Estimate Your Event C... | 151 | Catering Cost Calculator Dubai | High | Commercial Investigation | - |
| `/corporate-catering-checklist-dubai` | Guides & calculators | Corporate Catering Checklist Dubai \| myCHEF Dubai | 156 | Corporate Catering Checklist for Dubai Businesses | Informational | Informational | - |
| `/dubai-catering-prices-guide` | Guides & calculators | Catering Prices in Dubai: The Published Price List \| m... | 170 | Dubai Catering Prices Guide: What to Budget for Yo... | High | Commercial Investigation | meta-too-long |
| `/dubai-food-trends-report-2026` | Guides & calculators | Dubai Food Trends Report 2026: Catering Trends 2026 \| ... | 176 | Dubai Food Trends Report 2026 | Informational | Informational | meta-too-long |
| `/guide/private-dining-dubai` | Guides & calculators | Private Dining in Dubai: The Complete Guide \| myCHEF | 145 | The Complete Guide to Private Dining in Dubai | Informational | Informational | - |
| `/how-to-choose-caterer-dubai` | Guides & calculators | How to Choose Caterer Dubai: A Practical Guide \| myCHE... | 165 | How to Choose the Right Caterer in Dubai | Medium | Informational | meta-too-long |
| `/luxury-dinner-planning-guide-dubai` | Guides & calculators | Luxury Dinner Planning Guide Dubai: How to Plan One \| ... | 146 | Luxury Dinner Planning Guide for Dubai | Informational | Informational | - |
| `/private-chef-vs-catering-dubai` | Guides & calculators | Private Chef vs Catering in Dubai: Your Private Chef vs... | 145 | Private Chef vs Catering: What Works Best in Dubai... | Medium | Commercial Investigation | title-too-long |
| `/ramadan-catering-guide-dubai` | Guides & calculators | Ramadan Guide Dubai: Iftar &amp; Suhoor Catering Planni... | 155 | Ramadan Catering Guide for Dubai: Iftar, Suhoor &a... | Informational | Informational | - |
| `/villa-catering-ideas-dubai` | Guides & calculators | Villa Catering Ideas Dubai: 12 Formats That Work at Hom... | 163 | Villa Catering Ideas for Dubai Homes and Residence... | Medium | Commercial Transactional | meta-too-long |
| `/wedding-catering-checklist-dubai` | Guides & calculators | Wedding Catering Checklist Dubai \| myCHEF Dubai | 158 | Wedding Catering Checklist for Dubai Celebrations | High | Informational | - |
| `/wedding-catering-menu-planning-dubai` | Guides & calculators | Wedding Menu Planning Dubai: How to Build the Menu \| m... | 152 | Wedding Catering Menu Planning Guide for Dubai | High | Commercial Transactional | - |
| `/yacht-catering-checklist-dubai` | Guides & calculators | Yacht Catering Checklist Dubai \| myCHEF Dubai | 163 | The Ultimate Dubai Yacht Catering Checklist | Informational | Informational | meta-too-long |
| `/yacht-catering-guide-dubai` | Guides & calculators | Yacht Catering Guide Dubai: Menus, Costs and Logistics ... | 150 | Yacht Catering Guide for Dubai Cruises and Celebra... | Informational | Commercial Investigation | - |
| `/` | Home | Private Chef &amp; Luxury Dining Dubai \| myCHEF Dubai | 162 | Private Chef &amp; Luxury Catering in Dubai | High | Informational | meta-too-long |
| `/privacy-policy` | Legal & utility | Privacy Policy \| myCHEF Dubai | 88 | Privacy Policy | Low | Informational | - |
| `/site-map` | Legal & utility | Site Map Dubai \| Every myCHEF Page \| myCHEF Dubai | 110 | Site Map | Low | Informational | - |
| `/terms` | Legal & utility | Terms of Service \| myCHEF Dubai | 106 | Terms of Service | Low | Informational | - |
| `/locations` | Location pages | Catering Locations Dubai \| Private Chef by Area \| myC... | 159 | Private Chef &amp; Catering Across Dubai | High | Informational | - |
| `/locations/al-barsha` | Location pages | Catering Al Barsha Dubai \| Private Chef \| myCHEF Duba | 165 | Private Chef &amp; Catering Al Barsha Dubai | High | Informational | meta-too-long |
| `/locations/arabian-ranches` | Location pages | Private Chef &amp; Catering Arabian Ranches \| myCHEF D... | 177 | Family Catering &amp; Private Chef Arabian Ranches... | High | Informational | meta-too-long |
| `/locations/bluewaters-island` | Location pages | Catering Bluewaters Dubai \| Private Chef \| myCHEF Dub | 200 | Private Chef &amp; Catering Bluewaters Dubai | High | Informational | meta-too-long |
| `/locations/business-bay` | Location pages | Private Chef &amp; Catering Business Bay Dubai \| myCHE... | 176 | Private Chef &amp; Catering Business Bay Dubai | High | Informational | meta-too-long |
| `/locations/difc` | Location pages | Corporate Catering &amp; Private Chef DIFC Dubai \| myC... | 178 | Corporate Catering &amp; Private Chef DIFC Dubai | High | Informational | meta-too-long |
| `/locations/downtown-dubai` | Location pages | Private Chef &amp; Catering Downtown Dubai \| myCHEF Du... | 173 | Private Chef &amp; Catering Downtown Dubai | High | Informational | meta-too-long |
| `/locations/dubai-hills` | Location pages | Private Chef &amp; Catering Dubai Hills Estate \| myCHE... | 185 | Private Chef &amp; Catering Dubai Hills Dubai | High | Informational | meta-too-long |
| `/locations/dubai-marina` | Location pages | Private Chef &amp; Catering Dubai Marina \| myCHEF Duba | 176 | Private Chef &amp; Catering Dubai Marina | High | Informational | meta-too-long |
| `/locations/emirates-hills` | Location pages | Private Chef &amp; Catering Emirates Hills Dubai \| myC... | 202 | Private Chef &amp; Villa Catering Emirates Hills D... | High | Informational | meta-too-long |
| `/locations/jbr` | Location pages | Beachfront Catering &amp; Private Chef JBR \| myCHEF Du... | 170 | Private Chef &amp; Catering JBR Dubai | High | Informational | meta-too-long |
| `/locations/jlt` | Location pages | Catering JLT Dubai \| Office &amp; Private Events \| my... | 185 | Private Chef &amp; Catering JLT Dubai | High | Informational | meta-too-long |
| `/locations/jumeirah` | Location pages | Private Chef &amp; Catering Jumeirah Dubai \| myCHEF Du... | 184 | Private Chef &amp; Catering Jumeirah Dubai | High | Informational | meta-too-long |
| `/locations/jvc` | Location pages | Catering JVC Dubai \| Private Chef &amp; Events \| myCH... | 173 | Private Chef &amp; Catering JVC Dubai | High | Informational | meta-too-long |
| `/locations/palm-jumeirah` | Location pages | Private Chef &amp; Catering Palm Jumeirah \| myCHEF Dub... | 178 | Private Chef &amp; Catering Palm Jumeirah | High | Informational | meta-too-long |
| `/locations/umm-suqeim` | Location pages | Catering Umm Suqeim Dubai \| Private Chef \| myCHEF Dub | 184 | Private Chef &amp; Catering Umm Suqeim Dubai | High | Informational | meta-too-long |
| `/afternoon-tea-catering-dubai` | Occasions & parties | Afternoon Tea Catering Dubai \| Menus &amp; Prices \| m... | 162 | Afternoon Tea Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/anniversary-catering-dubai` | Occasions & parties | Anniversary Catering Dubai \| Menus &amp; Prices \| myC... | 167 | Anniversary Dinner Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/baby-shower-catering-dubai` | Occasions & parties | Baby Shower Catering Dubai \| Menus &amp; Prices \| myC... | 171 | Baby Shower Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/bachelor-party-catering-dubai` | Occasions & parties | Bachelor Party Catering Dubai \| Menus &amp; Prices \| ... | 156 | Bachelor Party Catering in Dubai | Medium | Commercial Investigation | - |
| `/bachelorette-party-catering-dubai` | Occasions & parties | Bachelorette Party Catering Dubai \| Menus &amp; Prices... | 172 | Bachelorette Party Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/beach-catering-dubai` | Occasions & parties | Beach Catering Dubai \| from AED 700 per person \| myCH | 149 | Beach Catering in Dubai | Medium | Commercial Transactional | - |
| `/birthday-catering-dubai` | Occasions & parties | Birthday Catering Dubai \| Menus &amp; Prices \| myCHEF | 167 | Birthday Party Catering in Dubai | High | Commercial Investigation | meta-too-long |
| `/birthday-catering-package-dubai` | Occasions & parties | Birthday Package Catering Dubai \| Menus &amp; Prices \... | 180 | Birthday Celebration Catering Dubai | High | Commercial Investigation | meta-too-long |
| `/desert-dining-dubai` | Occasions & parties | Desert Dining Catering Dubai \| from AED 700–950 per pe... | 146 | Desert Dining &amp; Camp Catering in Dubai | Medium | Informational | - |
| `/engagement-catering-dubai` | Occasions & parties | Engagement Catering Dubai \| Menus &amp; Prices \| myCH | 167 | Engagement Party Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/farewell-catering-dubai` | Occasions & parties | Farewell Catering Dubai \| Menus &amp; Prices \| myCHEF | 167 | Farewell &amp; Retirement Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/graduation-catering-dubai` | Occasions & parties | Graduation Catering Dubai \| Menus &amp; Prices \| myCH | 158 | Graduation Party Catering in Dubai | Medium | Commercial Investigation | - |
| `/housewarming-catering-dubai` | Occasions & parties | Housewarming Catering Dubai \| Menus &amp; Prices \| my... | 199 | Housewarming Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/kids-birthday-catering-dubai` | Occasions & parties | Kids Birthday Catering Dubai \| Menus &amp; Prices \| m... | 154 | Kids Birthday Catering in Dubai | High | Commercial Investigation | - |
| `/picnic-catering-dubai` | Occasions & parties | Picnic Catering Dubai \| Menus &amp; Prices \| myCHEF | 153 | Picnic Catering in Dubai | Medium | Commercial Investigation | - |
| `/pool-party-catering-dubai` | Occasions & parties | Pool Party Catering Dubai \| Menus &amp; Prices \| myCH | 143 | Pool Party Catering in Dubai | Medium | Commercial Investigation | - |
| `/private-party-catering-dubai` | Occasions & parties | Private Party Catering Dubai \| Menus &amp; Prices \| m... | 164 | Private Party Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/reunion-catering-dubai` | Occasions & parties | Reunion Catering Dubai \| Menus &amp; Prices \| myCHEF | 167 | Reunion Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/wedding-catering-dubai` | Occasions & parties | Wedding Catering Dubai \| Prices, Menus &amp; Reception... | 171 | Wedding Catering in Dubai | High | Commercial Investigation | meta-too-long |
| `/dubai-event-catering-price-guide-2026` | Other | Dubai Event Catering Prices 2026 \| myCHEF Dubai | 174 | Dubai Event Catering Price Guide 2026 | Informational | Commercial Investigation | meta-too-long |
| `/guides` | Other | Catering Guides Dubai \| Prices, Checklists &amp; Plann... | 152 | Catering Guides for Dubai | Medium | Commercial Investigation | title-too-long |
| `/how-we-vet-our-chefs` | Other | How We Vet the Chefs in Our Network \| myCHEF Dubai | 162 | How We Vet Our Private Chefs in Dubai | Medium | Informational | meta-too-long |
| `/apartment-private-dining-dubai` | Packages & experiences | Apartment Private Dining Catering Dubai \| from AED 700... | 141 | Private Dining in Your Dubai Apartment | Medium | Informational | title-too-long |
| `/best-catering-companies-dubai` | Packages & experiences | Best Catering Companies Dubai: 11 Compared on Published... | 237 | Best Catering Companies in Dubai: 11 Compared on W... | Medium | Commercial Investigation | meta-too-long, title-too-long |
| `/chefs-table-dubai` | Packages & experiences | Chefs Table Catering Dubai \| from AED 700–950 per pers... | 4 | Chef's Table &amp; Omakase at Home | Medium | Informational | meta-too-short |
| `/corporate-dinner-package-dubai` | Packages & experiences | Corporate Dinner Package Catering Dubai \| Menus &amp; ... | 191 | Corporate Dinner Catering Dubai | Medium | Commercial Investigation | meta-too-long |
| `/date-night-package-dubai` | Packages & experiences | Date Night Package Catering Dubai \| from AED 1,200 \| ... | 194 | Date Night Private Chef Dubai | Medium | Informational | meta-too-long |
| `/family-feast-package-dubai` | Packages & experiences | Family Feast Package Dubai \| from AED 2,400 \| myCHEF | 211 | Family Feast Private Chef Dubai | Medium | Informational | meta-too-long |
| `/fitness-meal-prep-dubai` | Packages & experiences | Fitness Meal Prep Dubai \| from AED 1,898 / week \| myC... | 140 | Fitness Meal Prep by a Private Chef | Medium | Informational | - |
| `/full-time-private-chef-dubai` | Packages & experiences | Full Time Private Chef Catering Dubai \| Household Plac... | 128 | Full-Time Private Chef Dubai | Medium | Commercial Transactional | - |
| `/kids-nutrition-chef-dubai` | Packages & experiences | Kids Nutrition Chef Catering Dubai \| from AED 700–950 ... | 144 | Kids Nutrition Chef Dubai | Medium | Informational | title-too-long |
| `/mystery-dining-dubai` | Packages & experiences | Mystery Dining Catering Dubai \| from AED 700–950 per p... | 142 | Mystery Dining Dubai | Low | Informational | - |
| `/part-time-private-chef-dubai` | Packages & experiences | Part Time Private Chef Catering Dubai \| Quoted Per Sch... | 154 | Part-Time Private Chef for Your Home | Medium | Commercial Transactional | - |
| `/postpartum-meal-prep-dubai` | Packages & experiences | Postpartum Meal Prep Catering Dubai \| from AED 1,898 /... | 147 | Postpartum Meal Prep for New Mothers | Medium | Informational | - |
| `/private-cooking-classes-dubai` | Packages & experiences | Private Cooking Classes Catering Dubai \| from AED 700–... | 156 | Private Cooking Classes &amp; Chef Experiences in ... | Medium | Informational | title-too-long |
| `/proposal-dinner-dubai` | Packages & experiences | Proposal Dinner Catering Dubai \| from AED 1,200 \| myC... | 148 | Proposal Dinner Planning in Dubai | Medium | Informational | - |
| `/tourist-villa-chef-dubai` | Packages & experiences | Tourist Villa Chef Catering Dubai \| from AED 700–950 p... | 142 | Your Private Chef for Your Dubai Villa Stay | Medium | Commercial Transactional | title-too-long |
| `/weekly-meal-prep-dubai` | Packages & experiences | Weekly Meal Prep Dubai \| from AED 1,898 per week \| my... | 158 | Weekly Meal Prep by a Private Chef in Dubai | High | Informational | - |
| `/wellness-meal-prep-dubai` | Packages & experiences | Wellness Meal Prep Catering Dubai \| from AED 1,898 / w... | 155 | Wellness Meal Prep Dubai | Medium | Informational | - |
| `/partners/concierge-services-dubai` | Partner pages | Concierge Partnership Dubai \| Catering \| myCHEF Dubai | 126 | Concierge Partnership Dubai | Medium | Informational | - |
| `/partners/event-planners-dubai` | Partner pages | Event Planner Partnership Dubai \| myCHEF Dubai | 112 | Event Planner Partnership Dubai | Medium | Commercial Transactional | - |
| `/partners/villa-rentals-dubai` | Partner pages | Villa Rental Partnership Dubai \| Chef \| myCHEF Dubai | 161 | Villa Rental Partnership Dubai | Medium | Commercial Transactional | meta-too-long |
| `/partners/yacht-charters-dubai` | Partner pages | Yacht Charter Partnership Dubai \| Chef \| myCHEF Dubai | 140 | Yacht Charter Partnership Dubai | Medium | Commercial Transactional | - |
| `/chinese-new-year-catering-dubai` | Seasonal & occasions | Chinese New Year Catering Dubai \| Menus &amp; Prices \... | 156 | Chinese New Year Catering in Dubai | Medium | Commercial Investigation | - |
| `/christmas-catering-dubai` | Seasonal & occasions | Christmas Catering Dubai \| Menus &amp; Prices \| myCHE | 163 | Christmas Catering Dubai | Medium | Commercial Investigation | meta-too-long |
| `/diwali-catering-dubai` | Seasonal & occasions | Diwali Catering Dubai \| Menus &amp; Prices \| myCHEF | 182 | Diwali Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/easter-catering-dubai` | Seasonal & occasions | Easter Catering Dubai \| Menus &amp; Prices \| myCHEF | 165 | Easter Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/eid-catering-dubai` | Seasonal & occasions | Eid Catering Dubai \| Menus &amp; Prices \| myCHEF | 177 | Eid Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/fathers-day-catering-dubai` | Seasonal & occasions | Fathers Day Catering Dubai \| Menus &amp; Prices \| myC... | 6 | Father's Day Catering in Dubai | Medium | Commercial Investigation | meta-too-short |
| `/festive-catering-dubai` | Seasonal & occasions | Festive Catering Dubai \| Festive Season Menus &amp; Pr... | 146 | Festive Catering in Dubai | Medium | Commercial Investigation | - |
| `/halloween-catering-dubai` | Seasonal & occasions | Halloween Catering Dubai \| Menus &amp; Prices \| myCHE | 165 | Halloween Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/holi-catering-dubai` | Seasonal & occasions | Holi Catering Dubai \| Menus &amp; Prices \| myCHEF | 155 | Holi Catering in Dubai | Medium | Commercial Investigation | - |
| `/iftar-catering-dubai` | Seasonal & occasions | Iftar Catering Dubai \| Menus &amp; Prices \| myCHEF | 158 | Iftar Catering &amp; Ramadan Private Chef in Dubai | Medium | Commercial Investigation | - |
| `/mothers-day-catering-dubai` | Seasonal & occasions | Mothers Day Catering Dubai \| Menus &amp; Prices \| myC... | 6 | Mother's Day Catering in Dubai | Medium | Commercial Investigation | meta-too-short |
| `/new-year-catering-dubai` | Seasonal & occasions | New Year Catering Dubai \| New Year's Eve Menus &amp; P... | 8 | New Year's Eve Catering Dubai | Medium | Commercial Investigation | meta-too-short |
| `/ramadan-catering-dubai` | Seasonal & occasions | Ramadan Catering Dubai \| Menus &amp; Prices \| myCHEF | 176 | Ramadan Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/romantic-dinner-dubai` | Seasonal & occasions | Romantic Dinner Catering Dubai \| from AED 1,200 \| myC... | 124 | Romantic Dinner Dubai | Medium | Informational | - |
| `/suhoor-catering-dubai` | Seasonal & occasions | Suhoor Catering Dubai \| Menus &amp; Prices \| myCHEF | 179 | Suhoor Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/uae-national-day-catering-dubai` | Seasonal & occasions | UAE National Day Catering Dubai \| Menus &amp; Prices \... | 165 | UAE National Day Catering in Dubai | Medium | Commercial Investigation | meta-too-long |
| `/valentines-day-catering-dubai` | Seasonal & occasions | Valentines Day Catering Dubai \| Prices vs a Restaurant... | 9 | Valentine's Day Private Dining in Dubai | Medium | Commercial Investigation | meta-too-short |
| `/about` | Trust, support & conversion | About myCHEF \| Private Chef Company Dubai \| myCHEF Du... | 144 | The Story Behind Every Exceptional Meal | Medium | Informational | - |
| `/allergy-safe-catering-dubai` | Trust, support & conversion | Allergen-Aware Catering Dubai \| What Partner Kitchens ... | 153 | Allergy-Safe Catering You Can Trust | Medium | Commercial Transactional | title-too-long |
| `/become-a-mychef` | Trust, support & conversion | Become a myCHEF \| Private Chef Jobs Dubai \| myCHEF Du... | 146 | Join the myCHEF Dubai Chef Network | Low | Informational | - |
| `/booking-protection-insurance` | Trust, support & conversion | Booking Protection &amp; Insurance \| myCHEF Dubai | 152 | Booking Protection &amp; Insurance | Medium | Informational | - |
| `/case-studies` | Trust, support & conversion | Event Case Studies \| Luxury Catering Dubai \| myCHEF D... | 147 | myCHEF Case Studies &amp; Event Stories | Medium | Informational | - |
| `/chef-training-academy` | Trust, support & conversion | Chef Training Academy Dubai \| myCHEF Dubai | 23 | Chef Training Academy | Low | Informational | meta-too-short |
| `/contact` | Trust, support & conversion | Contact Us \| myCHEF Dubai | 192 | Contact Us onWhatsApp | Medium | Informational | meta-too-long |
| `/faq` | Trust, support & conversion | Catering FAQ Dubai — Prices, Minimums, Notice and Red F... | 117 | Frequently Asked Questions | Medium | Commercial Investigation | title-too-long |
| `/founding-customer-offer` | Trust, support & conversion | Founding Customer Offer Dubai \| Early Access \| myCHEF... | 134 | Founding Customer Offer | Low | Informational | - |
| `/gallery` | Trust, support & conversion | Event Gallery \| Private Chef &amp; Catering \| myCHEF ... | 140 | Event Gallery | Medium | Informational | - |
| `/gift-cards` | Trust, support & conversion | Gift Vouchers Dubai — myCHEF Does Not Offer Them \| myC... | 157 | Private Chef &amp; Dining Experience Gift Cards in... | Medium | Informational | - |
| `/how-it-works` | Trust, support & conversion | Private Chef Booking Process Dubai — How It Works \| my... | 140 | Simple. Seamless. Extraordinary. | Medium | Informational | - |
| `/influencer-partnerships` | Trust, support & conversion | Influencer Partnerships Dubai \| myCHEF Dubai | 123 | Influencer Partnerships | Low | Informational | - |
| `/loyalty-programme` | Trust, support & conversion | Loyalty Programme Dubai \| Private Dining \| myCHEF Dub | 150 | Loyalty Programme | Low | Informational | - |
| `/menus` | Trust, support & conversion | Catering Menus Dubai — Published Packages and Per-Perso... | 161 | Bespoke Menus, Crafted for Every Palate | Medium | Commercial Investigation | meta-too-long, title-too-long |
| `/mychef-certified` | Trust, support & conversion | MyChef Certified Chefs Dubai \| Quality \| myCHEF Dubai | 142 | MyChef Certified | Low | Informational | - |
| `/mychef-membership` | Trust, support & conversion | myCHEF Membership Dubai \| Priority Booking \| myCHEF D... | 151 | myCHEF Membership | Low | Informational | - |
| `/our-chefs` | Trust, support & conversion | Private Chefs Dubai \| How Our Chefs Are Vetted \| myCH... | 170 | Vetted Private Chefs in Dubai | Medium | Informational | meta-too-long |
| `/partner-with-us` | Trust, support & conversion | Partner With Us Dubai \| Chef Partnerships \| myCHEF Du... | 157 | Partner With myCHEF Dubai | Medium | Informational | - |
| `/press` | Trust, support & conversion | Press &amp; Media \| Brand Assets &amp; Media Kit \| my... | 144 | Press Kit &amp; Media Resources | Low | Informational | - |
| `/quality-guarantee-dubai` | Trust, support & conversion | Quality Guarantee Dubai \| Satisfaction \| myCHEF Dubai | 155 | Not Satisfied? We'll Make It Right | Medium | Informational | - |
| `/referral-programme` | Trust, support & conversion | Referral Programme Dubai \| Give &amp; Get AED 100 \| m... | 159 | Give AED 100, Get AED 100 | Low | Informational | - |
| `/review` | Trust, support & conversion | Leave a Review &amp; Get AED 50 Credit \| myCHEF Dubai | 111 | Leave a Review &amp; Get AED 50 Credit | Low | Informational | - |
| `/venue-partners` | Trust, support & conversion | Venue Partners \| Preferred Catering \| myCHEF Dubai | 185 | Venue Partners | Medium | Informational | meta-too-long |
| `/vip-club` | Trust, support & conversion | myCHEF VIP Club Membership \| myCHEF Dubai | 126 | myCHEF VIP Club | Medium | Informational | - |

## High-Priority Commercial Pages — Detailed Baseline

| URL | Page Type | Current Title | Current Meta | Current H1 | Main CTA | Secondary CTA | FAQ Count | Schema Types | Keyword Target | Intent |
|---|---|---|---|---|---|---:|---|---|---|---|
| `/` | Home | Private Chef &amp; Luxury Dining Dubai \| myCHEF Dubai | myCHEF Dubai designs private dining experiences and brings you professional, lic... | Private Chef &amp; Luxury Catering in Dubai | Get a Tailored Quote / WhatsApp | Browse packages / Learn more | 0 | ProfessionalService (Home) | Private Chef & Luxury Dining | Informational |
| `/birthday-catering-dubai` | Occasions & parties | Birthday Catering Dubai \| Menus &amp; Prices \| myCHEF | Birthday party catering in Dubai for kids and adults. Themed menus, custom cakes... | Birthday Party Catering in Dubai | Request a catering quote | Browse packages / Learn more | 0 | FAQPage, Question, Answer | Birthday Catering | Commercial Investigation |
| `/birthday-catering-package-dubai` | Occasions & parties | Birthday Package Catering Dubai \| Menus &amp; Prices \| myCHEF | A private chef birthday celebration package for 8–12 guests in Dubai. Includes a... | Birthday Celebration Catering Dubai | Request a catering quote | Browse packages / Learn more | 0 | ProfessionalService (Home) | Birthday Package Catering | Commercial Investigation |
| `/blog/corporate-event-catering-ideas-dubai` | Blog posts | Corporate Event Catering Ideas Dubai (2026 Guide) \| myCHEF Dubai | Corporate event catering ideas for Dubai offices: match drop-off lunches, live s... | Corporate Event Catering Ideas for Dubai Offices — Real Prices and Timings | Request a catering quote | Browse packages / Learn more | 0 | ProfessionalService (Home) | Corporate Event Catering Ideas (2026 Guide) | Informational |
| `/blog/wedding-catering-cost-dubai` | Blog posts | Wedding Catering Cost Dubai: What to Budget in 2026 \| myCHEF Dubai | Wedding catering cost in Dubai starts from around AED 700 per guest for plated s... | Wedding Catering Cost in Dubai: What It Costs to Feed Your Guests | Request a catering quote | Browse packages / Learn more | 0 | ProfessionalService (Home) | Wedding Catering Cost: What to Budget in 2026 | Commercial Investigation |
| `/business-lunch-catering-dubai` | Corporate & institutional | Business Lunch Catering Dubai \| From AED 90 Per Head | Business lunch catering in Dubai for boardroom meetings, client hosting, and wor... | Business Lunch Catering in Dubai | Request a catering quote | Browse packages / Learn more | 0 | FAQPage, Question, Answer | Business Lunch Catering | Commercial Transactional |
| `/catering-cost-calculator-dubai` | Guides & calculators | Catering Cost Calculator Dubai \| Estimate Your Event Cost \| myCHEF | Estimate the cost of private chef and luxury catering services in Dubai. Instant... | Catering Cost Calculator Dubai | Request a catering quote | Browse packages / Learn more | 0 | ProfessionalService (Home) | Catering Cost Calculator | Commercial Investigation |
| `/catering-dubai` | Core commercial hubs | Catering Dubai \| Buffet, BBQ &amp; Plated \| from AED 90pp \| myCHEF | Premium catering experiences in Dubai for events, corporate functions, weddings,... | Luxury Catering for Events in Dubai | Request a catering quote | Browse packages / Learn more | 0 | Service, Organization, OfferCatalog | Catering | Commercial Transactional |
| `/catering-packages-dubai` | Core commercial hubs | Catering Packages Dubai \| from AED 90 per person \| myCHEF | Indicative catering packages in Dubai for date nights, family dinners, birthdays... | Catering Packages in Dubai | Request a catering quote | Browse packages / Learn more | 0 | Service, Organization, City | Catering Packages | Commercial Transactional |
| `/corporate` | Core commercial hubs | Corporate Catering Dubai \| Menus &amp; Prices \| myCHEF | Private dining experiences and chef-coordinated corporate events in Dubai. myCHE... | Corporate Dining &amp; Event Catering Dubai | Request corporate catering quote | Browse packages / Learn more | 0 | ProfessionalService (Home) | Corporate Catering | Commercial Investigation |
| `/corporate-event-catering-dubai` | Corporate & institutional | Corporate Event Catering Dubai \| Menus &amp; Prices \| myCHEF | Chef-coordinated corporate events in Dubai for product launches, galas, networki... | Corporate Event Catering in Dubai | Request a catering quote | Browse packages / Learn more | 0 | FAQPage, Question, Answer | Corporate Event Catering | Commercial Investigation |
| `/dubai-catering-prices-guide` | Guides & calculators | Catering Prices in Dubai: The Published Price List \| myCHEF Dubai | Dubai catering prices per person in 2026: private chef, canapés, buffet, plated ... | Dubai Catering Prices Guide: What to Budget for Your Event | Request a catering quote | Browse packages / Learn more | 0 | ProfessionalService (Home) | Catering Prices in: The Published Price List | Commercial Investigation |
| `/events` | Core commercial hubs | Event Catering Dubai \| from AED 120 per person \| myCHEF | Premium event catering in Dubai for birthdays, weddings, and private celebration... | Event Catering Dubai | Get a Tailored Quote / WhatsApp | Browse packages / Learn more | 0 | ProfessionalService (Home) | Event Catering | Commercial Transactional |
| `/kids-birthday-catering-dubai` | Occasions & parties | Kids Birthday Catering Dubai \| Menus &amp; Prices \| myCHEF | Kids birthday party catering in Dubai: nut-free, allergy-aware menus, fun food s... | Kids Birthday Catering in Dubai | Request a catering quote | Browse packages / Learn more | 0 | ProfessionalService (Home) | Kids Birthday Catering | Commercial Investigation |
| `/locations` | Location pages | Catering Locations Dubai \| Private Chef by Area \| myCHEF Dubai | Premium private chef and luxury catering services across Dubai. Palm Jumeirah, D... | Private Chef &amp; Catering Across Dubai | Get a Tailored Quote / WhatsApp | Browse packages / Learn more | 0 | BreadcrumbList, ListItem | Catering Locations | Informational |
| `/locations/al-barsha` | Location pages | Catering Al Barsha Dubai \| Private Chef \| myCHEF Dubai | Private chef &amp; catering in Al Barsha from AED 700pp — villa dining, events a... | Private Chef &amp; Catering Al Barsha Dubai | Get a Tailored Quote / WhatsApp | Browse packages / Learn more | 0 | Service, Organization, Place | Catering Al Barsha | Informational |
| `/locations/arabian-ranches` | Location pages | Private Chef &amp; Catering Arabian Ranches \| myCHEF Dubai | Private chef &amp; catering in Arabian Ranches from AED 700pp — villa dining, ev... | Family Catering &amp; Private Chef Arabian Ranches Dubai | Get a Tailored Quote / WhatsApp | Browse packages / Learn more | 0 | Service, Organization, Place | Private Chef & Catering Arabian Ranches | Informational |
| `/locations/bluewaters-island` | Location pages | Catering Bluewaters Dubai \| Private Chef \| myCHEF Dubai | Private chef &amp; catering in Bluewaters Island from AED 700pp — villa dining, ... | Private Chef &amp; Catering Bluewaters Dubai | Get a Tailored Quote / WhatsApp | Browse packages / Learn more | 0 | Service, Organization, Place | Catering Bluewaters | Informational |
| `/locations/business-bay` | Location pages | Private Chef &amp; Catering Business Bay Dubai \| myCHEF Dubai | Private chef &amp; catering in Business Bay from AED 700pp — villa dining, event... | Private Chef &amp; Catering Business Bay Dubai | Get a Tailored Quote / WhatsApp | Browse packages / Learn more | 0 | Service, Organization, Place | Private Chef & Catering Business Bay | Informational |
| `/locations/difc` | Location pages | Corporate Catering &amp; Private Chef DIFC Dubai \| myCHEF Dubai | Private chef &amp; catering in DIFC from AED 700pp — villa dining, events and be... | Corporate Catering &amp; Private Chef DIFC Dubai | Get a Tailored Quote / WhatsApp | Browse packages / Learn more | 0 | Service, Organization, Place | Corporate Catering & Private Chef DIFC | Informational |
| `/locations/downtown-dubai` | Location pages | Private Chef &amp; Catering Downtown Dubai \| myCHEF Dubai | Private chef &amp; catering in Downtown Dubai from AED 700pp — villa dining, eve... | Private Chef &amp; Catering Downtown Dubai | Get a Tailored Quote / WhatsApp | Browse packages / Learn more | 0 | Service, Organization, Place | Private Chef & Catering Downtown | Informational |
| `/locations/dubai-hills` | Location pages | Private Chef &amp; Catering Dubai Hills Estate \| myCHEF Dubai | Private chef &amp; catering in Dubai Hills from AED 700pp — villa dining, events... | Private Chef &amp; Catering Dubai Hills Dubai | Get a Tailored Quote / WhatsApp | Browse packages / Learn more | 0 | Service, Organization, Place | Private Chef & Catering Hills Estate | Informational |
| `/locations/dubai-marina` | Location pages | Private Chef &amp; Catering Dubai Marina \| myCHEF Dubai | Private chef &amp; catering in Dubai Marina from AED 700pp — villa dining, event... | Private Chef &amp; Catering Dubai Marina | Get a Tailored Quote / WhatsApp | Browse packages / Learn more | 0 | Service, Organization, Place | Private Chef & Catering Marina | Informational |
| `/locations/emirates-hills` | Location pages | Private Chef &amp; Catering Emirates Hills Dubai \| myCHEF Dubai | Private chef &amp; catering in Emirates Hills from AED 700pp — villa dining, eve... | Private Chef &amp; Villa Catering Emirates Hills Dubai | Get a Tailored Quote / WhatsApp | Browse packages / Learn more | 0 | Service, Organization, Place | Private Chef & Catering Emirates Hills | Informational |
| `/locations/jbr` | Location pages | Beachfront Catering &amp; Private Chef JBR \| myCHEF Dubai | Private chef &amp; catering in JBR from AED 700pp — villa dining, events and bes... | Private Chef &amp; Catering JBR Dubai | Get a Tailored Quote / WhatsApp | Browse packages / Learn more | 0 | Service, Organization, Place | Beachfront Catering & Private Chef JBR | Informational |
| `/locations/jlt` | Location pages | Catering JLT Dubai \| Office &amp; Private Events \| myCHEF Dubai | Private chef &amp; catering in JLT from AED 700pp — villa dining, events and bes... | Private Chef &amp; Catering JLT Dubai | Get a Tailored Quote / WhatsApp | Browse packages / Learn more | 0 | Service, Organization, Place | Catering JLT | Informational |
| `/locations/jumeirah` | Location pages | Private Chef &amp; Catering Jumeirah Dubai \| myCHEF Dubai | Private chef &amp; catering in Jumeirah from AED 700pp — villa dining, events an... | Private Chef &amp; Catering Jumeirah Dubai | Get a Tailored Quote / WhatsApp | Browse packages / Learn more | 0 | Service, Organization, Place | Private Chef & Catering Jumeirah | Informational |
| `/locations/jvc` | Location pages | Catering JVC Dubai \| Private Chef &amp; Events \| myCHEF Dubai | Private chef &amp; catering in JVC from AED 700pp — villa dining, events and bes... | Private Chef &amp; Catering JVC Dubai | Get a Tailored Quote / WhatsApp | Browse packages / Learn more | 0 | Service, Organization, Place | Catering JVC | Informational |
| `/locations/palm-jumeirah` | Location pages | Private Chef &amp; Catering Palm Jumeirah \| myCHEF Dubai | Private chef &amp; catering in Palm Jumeirah from AED 700pp — villa dining, even... | Private Chef &amp; Catering Palm Jumeirah | Get a Tailored Quote / WhatsApp | Browse packages / Learn more | 0 | Service, Organization, Place | Private Chef & Catering Palm Jumeirah | Informational |
| `/locations/umm-suqeim` | Location pages | Catering Umm Suqeim Dubai \| Private Chef \| myCHEF Dubai | Private chef &amp; catering in Umm Suqeim from AED 700pp — villa dining, events ... | Private Chef &amp; Catering Umm Suqeim Dubai | Get a Tailored Quote / WhatsApp | Browse packages / Learn more | 0 | Service, Organization, Place | Catering Umm Suqeim | Informational |
| `/luxury-dining-experiences` | Core commercial hubs | Luxury Private Dining Dubai \| from AED 950 per person \| myCHEF | Experience luxury private dining in Dubai. Romantic dinners, special occasions, ... | Luxury Private Dining in Dubai | Get a Tailored Quote / WhatsApp | Browse packages / Learn more | 0 | Service, Organization, OfferCatalog | Luxury Private Dining | Informational |
| `/office-catering-dubai` | Corporate & institutional | Office Catering Dubai \| Prices From AED 90 Per Head \| myCHEF | Office catering in Dubai with daily lunches, breakfast spreads, and recurring re... | Office Catering in Dubai | Request a catering quote | Browse packages / Learn more | 0 | FAQPage, Question, Answer | Office Catering | Commercial Investigation |
| `/party-catering-dubai` | Core commercial hubs | Party Catering Dubai \| from AED 120 per person \| myCHEF | Chef-coordinated party dining in Dubai for birthdays, bachelor and bachelorette ... | Party Catering in Dubai | Request a catering quote | Browse packages / Learn more | 0 | FAQPage, Question, Answer | Party Catering | Commercial Transactional |
| `/private-chef-dubai` | Core commercial hubs | Private Chef Dubai \| Hire from AED 700pp \| myCHEF | Hire a professional private chef in Dubai. Bespoke dining experiences in your vi... | Hire a Private Chef in Dubai | Request a private chef quote | Browse packages / Learn more | 0 | Service, Organization, OfferCatalog | Private Chef | Commercial Transactional |
| `/private-chef-prices-dubai` | Core commercial hubs | Private Chef Cost Dubai \| Prices AED 700–950 per person \| myCHEF | Indicative private chef prices in Dubai by group size, menu style and service le... | Private Chef Prices in Dubai | Request a private chef quote | Browse packages / Learn more | 0 | Service, Organization, City | Private Chef Cost | Commercial Investigation |
| `/villas-private-residences` | Core commercial hubs | Villa Catering Dubai \| Private Chef Dining, from AED 700–950 per person \| myCHEF | Private chef services for Dubai villas and luxury residences. Palm Jumeirah, Emi... | Villa Private Chef Dubai | Get a Tailored Quote / WhatsApp | Browse packages / Learn more | 0 | Service, Organization, OfferCatalog | Villa Catering | Commercial Transactional |
| `/wedding-catering-checklist-dubai` | Guides & calculators | Wedding Catering Checklist Dubai \| myCHEF Dubai | A wedding catering checklist for Dubai celebrations: timeline, menu decisions, t... | Wedding Catering Checklist for Dubai Celebrations | Request a catering quote | Browse packages / Learn more | 0 | ProfessionalService (Home) | Wedding Catering Checklist | Informational |
| `/wedding-catering-dubai` | Occasions & parties | Wedding Catering Dubai \| Prices, Menus &amp; Reception Dining \| myCHEF | Luxury wedding catering in Dubai for villa, garden, and venue receptions. Plated... | Wedding Catering in Dubai | Request a catering quote | Browse packages / Learn more | 0 | FAQPage, Question, Answer | Wedding Catering | Commercial Investigation |
| `/wedding-catering-menu-planning-dubai` | Guides & calculators | Wedding Menu Planning Dubai: How to Build the Menu \| myCHEF | Plan a Dubai wedding catering menu: service styles, cuisines, dietary needs, sam... | Wedding Catering Menu Planning Guide for Dubai | Request a catering quote | Browse packages / Learn more | 0 | ProfessionalService (Home) | Wedding Menu Planning: How to Build the Menu | Commercial Transactional |
| `/weekly-meal-prep-dubai` | Packages & experiences | Weekly Meal Prep Dubai \| from AED 1,898 per week \| myCHEF | Weekly meal prep in Dubai by a private chef. Fresh, portioned meals prepared in ... | Weekly Meal Prep by a Private Chef in Dubai | Get a Tailored Quote / WhatsApp | Browse packages / Learn more | 0 | ProfessionalService (Home) | Weekly Meal Prep | Informational |
| `/yachts` | Core commercial hubs | Yacht Catering Dubai \| from AED 150 per person \| myCHEF | Premium yacht catering and private chef services in Dubai. Dining on your yacht ... | Yacht Catering Dubai | Get a Tailored Quote / WhatsApp | Browse packages / Learn more | 0 | BreadcrumbList, ListItem, Service | Yacht Catering | Commercial Transactional |

---

## Key Findings

### 1. Metadata Issues

**Critical (fix immediately):**

| URL | Current Meta | Problem | Recommended Fix |
|---|---|---|---|
| `/fathers-day-catering-dubai` | `Father` | Meta truncated to 6 chars | Rewrite full meta: `Father's Day catering in Dubai — private chef menus, BBQ, and family feasts at home. Request a custom quote from myCHEF.` |
| `/mothers-day-catering-dubai` | `Mother` | Meta truncated to 6 chars | Rewrite full meta: `Mother's Day catering in Dubai — elegant brunches, afternoon tea, and private chef dinners. Request a bespoke menu.` |
| `/new-year-catering-dubai` | `New Year` | Meta truncated to 8 chars | Rewrite full meta: `New Year's Eve catering in Dubai — canapés, live stations, mocktail bars, and countdown menus. Book early.` |
| `/valentines-day-catering-dubai` | `Valentine` | Meta truncated to 9 chars | Rewrite full meta: `Valentine's Day catering in Dubai — romantic private dinners, candlelit menus, and bespoke dining at home.` |
| `/chefs-table-dubai` | `Chef` | Meta truncated to 4 chars | Rewrite full meta: `Chef's table experiences in Dubai — multi-course tasting menus with a private chef. Intimate, theatrical dining.` |

**Meta descriptions >160 characters (top 15 by overage):**

| URL | Length | Current Meta Snippet |
|---|---:|---|
| `/best-catering-companies-dubai` | 237 | Eleven Dubai catering companies compared on what each publishes itself: 102 captured per-head prices, per-format medians with sample sizes, ... |
| `/chefs/marco-italian-chef` | 213 | Meet Marco Rossi, independent partner Independent partner chef in the myCHEF Dubai network. 15+ Years of Authentic Italian &amp; Mediterrane... |
| `/family-feast-package-dubai` | 211 | A relaxed, generous private chef dinner for 6–8 guests in Dubai. The Family Feast package features sharing-style menus, premium ingredients,... |
| `/chefs/ahmed-executive-chef` | 203 | Meet Ahmed Al-Rashid, independent partner Executive Chef in the myCHEF Dubai network. 18+ Years of Modern European &amp; Fine Dining experti... |
| `/chefs/sofia-pastry-chef` | 203 | Meet Sofia Moretti, independent partner Pastry Chef in the myCHEF Dubai network. 12+ Years of Modern Patisserie &amp; Dessert Design experti... |
| `/locations/emirates-hills` | 202 | Private chef &amp; catering in Emirates Hills from AED 700pp — villa dining, events and bespoke menus with vetted chefs. Serving gated mansi... |
| `/halal-private-dining-dubai` | 201 | Halal private dining in Dubai: bespoke halal menus served in your villa, home or venue by a dedicated chef and service team. Perfect for int... |
| `/locations/bluewaters-island` | 200 | Private chef &amp; catering in Bluewaters Island from AED 700pp — villa dining, events and bespoke menus with vetted chefs. Serving Bluewate... |
| `/housewarming-catering-dubai` | 199 | Housewarming party catering in Dubai: relaxed, delicious menus for new homes and villas across the city. From canapés to BBQ buffets, we des... |
| `/chefs/layla-middle-eastern-chef` | 199 | Meet Layla Hassan, independent partner Middle Eastern Chef in the myCHEF Dubai network. 14+ Years of Middle Eastern &amp; Arabic expertise f... |
| `/date-night-package-dubai` | 194 | A romantic private chef dinner for two in your Dubai home, villa, or apartment. The Date Night package includes a bespoke 3-course menu, per... |
| `/contact` | 192 | Get in touch with myCHEF Dubai. Request a custom quote for private chef services, luxury catering, or bespoke dining experiences across Duba... |
| `/blog/grazing-table-vs-buffet-dubai` | 192 | Grazing table vs buffet in Dubai: a grazing table is a styled, shareable centrepiece for mingling parties; a buffet is a full self-serve mea... |
| `/corporate-dinner-package-dubai` | 191 | A professional corporate dinner package for 10–15 guests in Dubai. Ideal for boardroom dinners, team celebrations, and client entertainment ... |
| `/venue-partners` | 185 | Discover Dubai venues where myCHEF provides private chef and catering services. From yacht charters to luxury villas and event spaces, we co... |

**Title tags >70 characters:**

| URL | Length | Current Title |
|---|---:|---|
| `/private-chef-vs-catering-dubai` | 89 | Private Chef vs Catering in Dubai: Your Private Chef vs Dubai Guide (2026) \| myCHEF Dubai |
| `/allergy-safe-catering-dubai` | 85 | Allergen-Aware Catering Dubai \| What Partner Kitchens Can and Cannot Confirm \| myCHEF |
| `/villas-private-residences` | 80 | Villa Catering Dubai \| Private Chef Dining, from AED 700–950 per person \| myCHEF |
| `/blog/brunch-at-home-dubai` | 79 | Brunch at Home Dubai: How to Host a Standout Spread (2026 Guide) \| myCHEF Dubai |
| `/blog/private-chef-vs-restaurant-dubai` | 79 | Private Chef vs Restaurant Dubai: Which Wins a Special Occasion? \| myCHEF Dubai |
| `/bar-services-dubai` | 79 | Bar Services Catering Dubai \| mocktail &amp; barista bars from AED 700 \| myCHEF |
| `/blog/how-to-hire-a-private-chef-dubai` | 78 | How to Hire a Private Chef Dubai: 2026 Cost &amp; Booking Guide \| myCHEF Dubai |
| `/apartment-private-dining-dubai` | 78 | Apartment Private Dining Catering Dubai \| from AED 700–950 per person \| myCHEF |
| `/private-cooking-classes-dubai` | 77 | Private Cooking Classes Catering Dubai \| from AED 700–950 per person \| myCHEF |
| `/best-catering-companies-dubai` | 77 | Best Catering Companies Dubai: 11 Compared on Published Prices \| myCHEF Dubai |
| `/faq` | 74 | Catering FAQ Dubai — Prices, Minimums, Notice and Red Flags \| myCHEF Dubai |
| `/blog` | 73 | Catering Blog Dubai \| Real Prices, Menus &amp; How to Book \| myCHEF Dubai |
| `/blog/how-far-ahead-book-caterer-dubai` | 73 | How Far Ahead to Book a Caterer Dubai: 2026 Timeline Guide \| myCHEF Dubai |
| `/kids-nutrition-chef-dubai` | 73 | Kids Nutrition Chef Catering Dubai \| from AED 700–950 per person \| myCHEF |
| `/menus` | 72 | Catering Menus Dubai — Published Packages and Per-Person Prices \| myCHEF |
| `/blog/grazing-table-vs-buffet-dubai` | 72 | Grazing Table vs Buffet Dubai: How to Choose (2026 Guide) \| myCHEF Dubai |
| `/guides` | 72 | Catering Guides Dubai \| Prices, Checklists &amp; Planning \| myCHEF Dubai |
| `/coffee-tea-service-dubai` | 72 | Coffee Tea Service Catering Dubai \| Barista Hire from AED 700pp \| myCHEF |
| `/tourist-villa-chef-dubai` | 72 | Tourist Villa Chef Catering Dubai \| from AED 700–950 per person \| myCHEF |
| `/blog/private-chef-date-night-dubai` | 71 | Private Chef Date Night Dubai: Ideas &amp; Costs for Two \| myCHEF Dubai |
| `/live-cooking-stations-dubai` | 71 | Live Cooking Stations Catering Dubai \| from AED 700 per person \| myCHEF |

### 2. Orphan / Indexation Issues

Routes in `routes.tsx` but missing from `public/sitemap.xml`:

| URL | Status | Action |
|---|---|---|
| `/school-catering-dubai` | Live route, not in sitemap | Add to sitemap or intentionally noindex |
| `/nursery-catering-dubai` | Live route, not in sitemap | Add to sitemap or intentionally noindex |
| `/government-event-catering-dubai` | Live route, not in sitemap | Add to sitemap or intentionally noindex |
| `/healthcare-catering-dubai` | Live route, not in sitemap | Add to sitemap or intentionally noindex |
| `/university-catering-dubai` | Live route, not in sitemap | Add to sitemap or intentionally noindex |
| `/inquiry` | Live route, not in sitemap | Acceptable (noindex recommended to avoid indexing form) |
| `/thank-you` | Live route, not in sitemap | Acceptable (noindex recommended) |

Note: `/locations/:slug` is a dynamic route; individual location URLs are correctly listed in the sitemap.

### 3. Duplicate / Ambiguous Intent

| Cluster | URLs | Risk | Recommendation |
|---|---|---|---|
| Romantic/Valentine's | `/romantic-dinner-dubai`, `/valentines-day-catering-dubai` | Same H1/theme overlap | Differentiate: `/romantic-dinner-dubai` targets 'romantic dinner Dubai' (any date); `/valentines-day-catering-dubai` targets seasonal 'Valentine's Day catering Dubai' |
| Private chef vs luxury dining | `/private-chef-dubai`, `/luxury-dining-experiences` | Similar hero/value prop | Keep `/private-chef-dubai` as the broad commercial hub; `/luxury-dining-experiences` focuses on fine-dining occasions and tasting menus |
| Party vs event vs birthday | `/party-catering-dubai`, `/events`, `/birthday-catering-dubai` | Hub/spoke overlap | `/events` = broad event catering; `/party-catering-dubai` = social parties; `/birthday-catering-dubai` = birthday-specific |
| BBQ format vs beach/pool | `/bbq-catering-dubai`, `/beach-catering-dubai`, `/pool-party-catering-dubai` | All mention outdoor grilling | Cross-link but keep distinct: BBQ = format; beach/pool = venue/occasion |

### 4. Thin Content / Placeholder Pages

The following URLs are in the sitemap but render `HandoffPage` (placeholder) content:

| URL | Current Title | Action |
|---|---|---|
| `/blog/brunch-at-home-dubai` | Brunch at Home Dubai: How to Host a Standout Spread (2026 Guide) \| myCHEF Dubai | Remove from sitemap + add `noindex` until content is built, OR build the article |
| `/blog/corporate-event-catering-ideas-dubai` | Corporate Event Catering Ideas Dubai (2026 Guide) \| myCHEF Dubai | Remove from sitemap + add `noindex` until content is built, OR build the article |
| `/blog/dinner-party-menu-ideas-dubai` | Dinner Party Menu Ideas Dubai: A Host's 2026 Guide \| myCHEF Dubai | Remove from sitemap + add `noindex` until content is built, OR build the article |
| `/blog/grazing-table-vs-buffet-dubai` | Grazing Table vs Buffet Dubai: How to Choose (2026 Guide) \| myCHEF Dubai | Remove from sitemap + add `noindex` until content is built, OR build the article |
| `/blog/how-far-ahead-book-caterer-dubai` | How Far Ahead to Book a Caterer Dubai: 2026 Timeline Guide \| myCHEF Dubai | Remove from sitemap + add `noindex` until content is built, OR build the article |
| `/blog/how-to-hire-a-private-chef-dubai` | How to Hire a Private Chef Dubai: 2026 Cost &amp; Booking Guide \| myCHEF Dubai | Remove from sitemap + add `noindex` until content is built, OR build the article |
| `/blog/iftar-at-home-dubai` | Iftar at Home Dubai: Menu, Timing &amp; Cost Guide \| myCHEF Dubai | Remove from sitemap + add `noindex` until content is built, OR build the article |
| `/blog/nye-party-catering-dubai` | NYE Party Catering Dubai: The Host's Planning Guide \| myCHEF Dubai | Remove from sitemap + add `noindex` until content is built, OR build the article |
| `/blog/private-chef-date-night-dubai` | Private Chef Date Night Dubai: Ideas &amp; Costs for Two \| myCHEF Dubai | Remove from sitemap + add `noindex` until content is built, OR build the article |
| `/blog/private-chef-vs-restaurant-dubai` | Private Chef vs Restaurant Dubai: Which Wins a Special Occasion? \| myCHEF Dubai | Remove from sitemap + add `noindex` until content is built, OR build the article |
| `/blog/vegan-catering-dubai-guide` | Plant Based Catering Dubai — What to Expect \| myCHEF Dubai | Remove from sitemap + add `noindex` until content is built, OR build the article |
| `/blog/wedding-catering-cost-dubai` | Wedding Catering Cost Dubai: What to Budget in 2026 \| myCHEF Dubai | Remove from sitemap + add `noindex` until content is built, OR build the article |

### 5. Schema Coverage

**Strengths:**
- Home page: `ProfessionalService` + Organization markup with sameAs social profiles.
- Commercial service pages: `Service` + `FAQPage` + `BreadcrumbList` is the dominant pattern.
- Location pages: `Service` + `LocalBusiness` + `Place` + `PostalAddress` + `FAQPage`.
- Blog/guides: `Article` + `FAQPage` + `BreadcrumbList` (datePublished/dateModified present on cornerstone posts).
- `/private-cooking-classes-dubai` and `/dubai-event-catering-price-guide-2026` include `HowTo` schema.

**Gaps:**
- No `Review` schema (deliberately deferred until real reviews exist — see project context).
- No `Person` schema on chef profiles beyond a basic `@type: Person` (also deferred).
- No `Offer`/`AggregateOffer` on package pages despite pricing tables.

### 6. CTA & WhatsApp Audit

| Element | Observation | Impact |
|---|---|---|
| Home hero WhatsApp | Message: `Hi myCHEF Dubai, I'd like to plan an event (via mychef.ae/)` | Missing page path reduces attribution |
| Home bottom CTASection WhatsApp | Message: `Hi myCHEF Dubai, I'd like to request a proposal (via mychef.ae/)` | Missing page path |
| Service pages | Mostly page-specific messages (e.g. `via mychef.ae/private-chef-dubai`) | Good attribution |
| Sticky mobile CTA | Exists globally | Positive conversion signal |
| Primary CTA text | `Get a Tailored Quote` on most pages | Strong, intent-matching |
| Secondary CTA | `Chat on WhatsApp` / `Browse Menus` | Good pairing |

---

## Prioritized Recommendations

### Immediate (this week)

1. **Fix 5 broken meta descriptions** on `/fathers-day-catering-dubai`, `/mothers-day-catering-dubai`, `/new-year-catering-dubai`, `/valentines-day-catering-dubai`, `/chefs-table-dubai`. These are actively hurting CTR.
2. **Trim 105 over-long meta descriptions** to 150–160 characters, ensuring the value proposition and CTA remain visible in SERPs.
3. **Resolve indexation ambiguity** for `/school-catering-dubai`, `/nursery-catering-dubai`, `/government-event-catering-dubai`, `/healthcare-catering-dubai`, `/university-catering-dubai` — either add to sitemap or add `noindex`.
4. **Remove or noindex 12 HandoffPage blog URLs** until real content exists.
5. **Fix generic WhatsApp messages** in `HeroSection.tsx` and `CTASection.tsx` to include the current page path for attribution.

### Short-term (next 2–4 weeks)

1. **Rewrite title tags for 21 pages** that exceed 70 characters; front-load the primary keyword.
2. **Standardize H1 → title → meta alignment** on high-priority hubs so search intent is consistent across the SERP snippet and landing page.
3. **Add `Offer` schema** to `/catering-packages-dubai`, `/date-night-package-dubai`, `/family-feast-package-dubai`, `/birthday-catering-package-dubai`, `/corporate-dinner-package-dubai`, `/private-chef-prices-dubai`, `/dubai-catering-prices-guide`.
4. **Strengthen internal linking** from hubs to related spoke pages using keyword-rich anchor text (see detailed blueprints in subsequent sections).
5. **Add unique meta descriptions** to `/inquiry` and `/thank-you` (even if noindex) to prevent search engines from using boilerplate.

### Medium-term (next 1–3 months)

1. **Build out the 12 placeholder blog posts** or redirect them to existing live content (e.g. `/blog/how-to-hire-a-private-chef-dubai` could redirect to `/how-it-works`).
2. **Implement `Review` schema** once real client reviews are collected.
3. **Add `Person` schema** to chef profiles with verifiable credentials, awards, and cuisine specializations.
4. **A/B test title tag formulas** for top 10 commercial URLs (price-led vs benefit-led vs trust-led).

---

## Appendix A: Source References

- Live site crawl: `https://www.mychef.ae/*` (206 URLs), accessed 2026-08-20.
- Sitemap: `/Users/openclaw/Movies/mychef dubai/app/public/sitemap.xml`
- Routes: `/Users/openclaw/Movies/mychef dubai/app/src/routes.tsx`
- SEO component: `/Users/openclaw/Movies/mychef dubai/app/src/components/SEO.tsx`
- PageHero component: `/Users/openclaw/Movies/mychef dubai/app/src/components/PageHero.tsx`
- HeroSection: `/Users/openclaw/Movies/mychef dubai/app/src/sections/HeroSection.tsx`
- CTASection: `/Users/openclaw/Movies/mychef dubai/app/src/sections/CTASection.tsx`
- ServiceLandingPage template: `/Users/openclaw/Movies/mychef dubai/app/src/pages/shared/ServiceLandingPage.tsx`
- LocationDetail template: `/Users/openclaw/Movies/mychef dubai/app/src/pages/LocationDetail.tsx`
- Project context: `/Users/openclaw/Movies/mychef dubai/Dubaii_MyChef Dominance Plan/bluebook-research/project-context.md`
