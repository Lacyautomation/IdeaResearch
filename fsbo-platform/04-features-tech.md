# FSBO Platform - Feature Requirements & Tech Stack

## What Realtors Actually Do (25 Services Across 5 Phases)

### Pre-Listing
1. Comparative Market Analysis (CMA)
2. Pricing strategy
3. Pre-listing inspection advice
4. Staging consultation
5. Vendor coordination (contractors, cleaners, stagers)

### Marketing
6. Professional photography
7. Virtual tours / 3D walkthroughs / drone footage
8. Listing description writing
9. MLS listing entry
10. Syndication (Zillow, Realtor.com, Redfin, etc.)
11. Social media marketing
12. Print marketing (flyers, postcards)
13. Open house hosting
14. Broker tours

### Showings & Offers
15. Showing coordination / lockbox management
16. Buyer pre-qualification screening
17. Offer review & presentation
18. Negotiation (counter-offers, multiple-offer management)

### Contract-to-Close
19. Contract preparation
20. Disclosure management
21. Inspection negotiation
22. Appraisal coordination
23. Title & escrow coordination
24. Lender communication
25. Contingency tracking

### Closing
26. Final walkthrough coordination
27. Closing document review
28. Key handoff & possession

## Automation Feasibility

### Easy to Automate (12 services)
| Service | How | Existing Tech |
|---------|-----|---------------|
| CMA / Pricing | AI + public data APIs | Zillow Zestimate (2.4% median error), HouseCanary, ATTOM Data |
| Listing description | AI text generation from photos + property data | ListingAI, Write.Homes, Restb.ai |
| MLS listing | Flat-fee broker partnerships | Houzeo, ListWithFreedom |
| Syndication | Automatic once on MLS | Built into MLS |
| Social media marketing | AI content generation + scheduling | Write.Homes, ListingKit |
| Print marketing | Template-based generation | Canva API |
| Showing scheduling | Automated calendar + lockbox codes | Rently, ShowingHero, Calendly |
| Offer comparison | Digital side-by-side dashboard | Houzeo Offers, Homepie |
| Deadline tracking | Automated calendar + alerts | Standard PM automation |
| E-signatures | Integration | DocuSign, Dotloop |
| Final walkthrough scheduling | Calendar automation | Simple scheduling |
| Post-closing checklists | Automated guides | Content + automation |

### Medium to Automate (10 services)
| Service | How | Challenge |
|---------|-----|-----------|
| Virtual staging | AI staging ($15-50/image vs $2K-5K physical) | Quality varies; reduces time on market by up to 73% |
| Photo enhancement | AI lighting/color/HDR correction | Pro photography still matters for high-value homes |
| Virtual tours | Smartphone-based 3D scanning | Matterport for iPhone exists; consumer-accessible |
| Vendor coordination | Marketplace/directory (TaskRabbit-style) | Need to build local vendor networks |
| Buyer screening | Automated pre-approval verification | Requires lender letter upload |
| Contract generation | State-specific templates with guided fill-in | Homepie does this; needs state-by-state legal review |
| Disclosure management | State-specific guided questionnaires | Challenge is keeping up with changing regulations |
| Title/escrow coordination | Integration with Qualia/Endpoint | API integration feasible |
| Closing doc review | AI analysis of settlement statements | AI improving rapidly |
| Appraisal support | Auto-generated comp packages | AI CMA tools can generate these |

### Hard to Automate (3 services)
| Service | Why It's Hard | Solution |
|---------|---------------|----------|
| **Negotiation** | Emotional/strategic judgment, reading people | AI suggests counter-offers based on data; offer optional human coaching |
| **Inspection negotiation** | Repair credits require market knowledge + leverage | AI suggests amounts; offer attorney/consultant add-on |
| **Complex legal situations** | Edge cases, unique circumstances | Attorney network for optional review ($200-$500) |

## User Journey: Start to Sold

### Phase 1: Onboarding (Day 1-2)
1. Sign up → enter property address
2. Instant AI valuation (pulls public data, generates estimate with comps)
3. Detailed property questionnaire (condition, upgrades, features)
4. AI pricing recommendation (suggested list price, price range, days-on-market projections)
5. Personalized preparation checklist

### Phase 2: Listing Prep (Day 2-7)
6. Room-by-room photo checklist with composition tips
7. AI photo enhancement (lighting, angle correction, HDR)
8. AI virtual staging
9. Optional 3D smartphone scan (Matterport-style)
10. AI listing description (MLS-ready, user-editable)
11. State-specific disclosure forms (guided questionnaire → auto-generated forms)
12. Vendor marketplace for help (photographer, cleaner, handyman)

### Phase 3: Go Live (Day 7-10)
13. MLS listing submitted via flat-fee broker partnership
14. Auto-syndication to Zillow/Redfin/Realtor.com/etc.
15. Marketing kit generated (social posts, email templates, flyer PDFs, yard sign order)
16. Showing setup (availability preferences, smart lockbox or scheduling)

### Phase 4: Showings & Feedback (Days 10-45)
17. Automated showing request management
18. Self-guided tours (verified buyers get one-time lockbox codes after ID check)
19. Automated post-showing feedback surveys
20. Market pulse dashboard (views, saves, showing requests, competitive comparison)
21. AI price adjustment recommendations if metrics indicate overpricing

### Phase 5: Offers & Negotiation
22. Digital offer submission (with pre-approval letter, proof of funds)
23. Side-by-side offer comparison dashboard
24. AI negotiation assistant (counter-offer strategies based on data)
25. Counter-offer document generation
26. Digital acceptance + e-signature

### Phase 6: Under Contract (30-45 days)
27. Visual transaction timeline with all deadlines
28. Automated SMS/email deadline reminders
29. Inspection coordination + AI repair credit suggestions
30. Appraisal support (auto-generated comp package if low appraisal)
31. Title/escrow connection (opens escrow automatically via Qualia/Endpoint)
32. Centralized document management hub
33. Lender status tracking

### Phase 7: Closing
34. Final walkthrough scheduling
35. AI settlement statement review (flags discrepancies)
36. Remote/digital closing coordination (e-Notarization where available)
37. Post-close: utility transfer guide, document archive, capital gains estimate

## Buyer-Seller Marketplace Component

### For Sellers (Supply Side)
- List with full AI-assisted listing creation
- Set showing availability and terms
- Set buyer agent compensation policy (or $0)
- Optionally offer buyer incentives (closing cost credits, home warranty)

### For Buyers (Demand Side)
- Search listings with standard filters
- Save favorites, get new listing alerts
- Schedule showings directly (self-guided or seller-hosted)
- Submit offers through platform
- AI buyer tools: mortgage calculators, neighborhood data, school ratings, commute times
- Optional: flat-fee buyer's agent matching ($2K-$5K vs 2.5-3% commission)

### Marketplace Strategy
- Start seller-side (FSBO listings + flat-fee MLS) to build inventory
- Use MLS syndication to attract buyer traffic from Zillow/Redfin
- Gradually build direct buyer base with better UX and lower costs
- Geographic focus: launch in high-volume, tech-savvy metros first

## Technology Stack (Existing Tools to Integrate/Build On)

### Pricing & Valuation APIs
- Zillow Zestimate API (paid plans from $500/mo)
- HouseCanary API
- ATTOM Data
- Realtor.com / Bridge Interactive (MLS data access)

### Visual Marketing
- Pedra (AI photo enhancement)
- Restb.ai (photo analysis, 700+ data points)
- Matterport (3D tours from smartphone)
- Virtual staging platforms ($15-50/image)

### Contracts & Legal
- DocuSign / DocuSign Rooms for Real Estate
- Dotloop (Zillow) — transaction management + e-signature
- State-specific template libraries

### Closing & Transaction
- Qualia — leading digital closing platform (has APIs)
- Endpoint — title and escrow
- AtClose — cloud-based title production
- SnapClose — real estate closing software

### Showings & Tours
- Rently — smart lockboxes + self-guided tour scheduling
- SmartRent — self-guided tours with ID verification
- ShowingHero — automated scheduling

## MVP Feature Tiers

### Tier 1: Core (Must-Have for MVP)
1. AI-powered CMA and pricing recommendation
2. Flat-fee MLS listing (via broker partnerships)
3. Auto-syndication to Zillow/Redfin/Realtor.com
4. AI listing description generator
5. Photo upload with AI enhancement
6. AI virtual staging
7. State-specific disclosure form generator
8. Digital offer submission and management dashboard
9. E-signature integration
10. Transaction timeline with deadline tracking
11. Messaging between buyers and sellers
12. Mobile app (iOS + Android)

### Tier 2: Competitive Advantage
13. AI negotiation assistant
14. Direct buyer marketplace with search/alerts
15. Smart lockbox integration for self-guided showings
16. AI contract generation (state-specific)
17. Title/escrow integration (Qualia, Endpoint)
18. Inspection report analysis with repair credit suggestions
19. Showing feedback collection and analytics
20. Marketing automation (social, email, print)
21. Buyer pre-qualification verification
22. Vendor marketplace (photographers, inspectors, attorneys)

### Tier 3: Premium Differentiators
23. AI chatbot for buyer questions (24/7)
24. 3D virtual tour creation from smartphone
25. Drone photography coordination
26. Flat-fee buyer's agent matching
27. Attorney review on-demand ($500-$1,500)
28. Appraisal support package generation
29. Remote/digital closing coordination
30. Post-closing utility transfer automation
31. Capital gains tax estimator
32. Neighborhood analytics for buyers
33. "What's my home worth?" lead capture tool
34. Mortgage pre-approval integration for buyers
