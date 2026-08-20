# myCHEF.ae Blue Book Research Context

## Brand Identity
- **Brand:** myCHEF Dubai
- **Positioning:** Premium private chef & luxury catering for Dubai
- **Domain:** https://www.mychef.ae
- **WhatsApp:** +971 55 174 4849
- **Email:** hallo@mychef.ae / info@mychef.id (site recently changed to info@mychef.id)
- **NAP:** myCHEF Dubai, Dubai, UAE, +971 55 174 4849
- **GA4 ID:** G-26YM3CE8CB
- **Vercel project:** mychef-dubai-vite
- **GitHub repo:** ddandanell/mychef-dubai

## Technical Stack
- Vite 7.3 + React 19 + TypeScript SPA
- Tailwind CSS 3.4 + custom design tokens
- Routing: react-router BrowserRouter
- SEO: Custom `<SEO>` component + JSON-LD `@graph` schema per page
- Hosting: Vercel with SPA rewrites
- Sitemap: public/sitemap.xml (206 indexable URLs)

## SEO Component Pattern
- Title format: `{title} | myCHEF Dubai` (or default)
- Default title: "myCHEF Dubai — Premium Private Chef & Luxury Dining Experiences"
- Default description: mentions designing private dining experiences, licensed chefs across Dubai
- Canonical: `https://www.mychef.ae{canonicalPath}`
- OG/Twitter cards use title + description + ogImage

## Site Scale
- ~206 indexable URLs per sitemap
- Routes table in `app/src/routes.tsx`
- Page categories:
  - Hubs: home, private chef, catering, events, corporate, villas, yachts, luxury dining, party catering
  - Event pages: wedding, birthday, bachelor/bachelorette, engagement, anniversary, baby shower, private party
  - Food formats: BBQ, buffet, canapé, finger food, live cooking stations, grazing table, dessert table, cocktail party, mocktail bar, bar services
  - Cuisines: Indian, Arabic, Mediterranean, Italian, Asian, sushi, vegan, vegetarian, halal, healthy
  - Pricing/packages: prices guide, cost calculator, packages
  - Corporate: office, business lunch, corporate event, conference, staff meals, film crew, production, school, nursery, meal-prep, product launch, brand activation, gala dinner
  - Seasonal: festive hub + Ramadan, Iftar, Suhoor, Eid, Diwali, Christmas, New Year, brunch
  - Locations: hub + 15 dynamic location pages
  - Guides/blog: 10+ guides, 4+ cornerstone posts
  - Chefs: hub + 4 profiles
  - Trust/support: FAQ, menus, gallery, venue partners, case studies
  - Experiences: cooking classes, VIP club, gift cards
  - Meal prep/wellness: weekly meal prep, wellness meal prep, corporate retainer, fitness, postpartum, kids nutrition
  - Private dining formats: proposal dinner, apartment dining, chef's table, part-time/full-time chef
  - Legal: privacy, terms

## Current Site State (as of 2026-08-20)
- Vercel production commit: a5b5c3e7 "fix(mobile): kill horizontal scroll + responsive media everywhere"
- Local repo now synced to main at a5b5c3e7
- Domain mychef.ae correctly connected to Vercel, redirects apex to www

## Data Availability Constraints
- Google Search Console: DATA NOT AVAILABLE (DNS/domain access not provided to agent)
- GA4: DATA NOT AVAILABLE
- Microsoft Clarity / heatmaps: DATA NOT AVAILABLE
- Paid keyword tools (Ahrefs, Semrush, etc.): not confirmed available
- Use: live site evidence, public SERPs, Google autocomplete/People Also Ask/Related Searches, competitor pages, web search, sitemap analysis, source code inspection

## Mission Constraints (from user)
- DO NOT build a backlink strategy
- DO NOT focus on domain authority, digital PR, link outreach
- DO NOT create hundreds of new pages
- DO NOT redesign the website
- Optimize existing pages FIRST
- Generate more qualified inquiries from existing traffic
- Improve rankings through better on-page optimization
- Increase conversion rate, organic CTR, keyword targeting, search intent matching

## Conversion Channels
- Primary: WhatsApp (wa.me links with prefilled messages and UTM params)
- Secondary: /inquiry form (multi-step)
- Sticky mobile CTA bar exists
- TrustSignalStrip exists on many pages (AED 5M liability insurance, vetted chefs, halal-first standards)

## Notes
- Recent legal reword positioned myCHEF as experience designer/coordinator; independent licensed chefs perform regulated food work
- License number line deferred until business/legal details provided
- Site uses AI-generated WebP hero images where available
