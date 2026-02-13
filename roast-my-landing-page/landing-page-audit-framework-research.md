# Landing Page Audit Framework Research
## Comprehensive Research for AI Landing Page Auditor Tool - February 2026

---

## TABLE OF CONTENTS

1. [Audit Categories & Frameworks](#1-audit-categories--frameworks)
2. [Specific Checks Per Category](#2-specific-checks-per-category)
3. [Scoring Methodology & Weighting](#3-scoring-methodology--weighting)
4. [Top 20 Common Landing Page Mistakes](#4-top-20-common-landing-page-mistakes)
5. [Roast Tone & Entertainment Value](#5-roast-tone--entertainment-value)
6. [Benchmark Data](#6-benchmark-data)

---

## 1. AUDIT CATEGORIES & FRAMEWORKS

### Established Frameworks Referenced

**The LIFT Model (Chris Goward, Conversion.com)**
The LIFT (Landing Page Influence Function for Tests) Model, created in 2009, evaluates landing pages across 6 conversion factors from the visitor's perspective:
- **Value Proposition** (the core vehicle) -- Is there a compelling reason to convert?
- **Clarity** (conversion driver) -- Is the design and content clear? Most common failure point.
- **Relevance** (conversion driver) -- Does the page match visitor intent/expectations?
- **Urgency** (conversion driver) -- Is there internal or external urgency to act now?
- **Distraction** (conversion inhibitor) -- Are there elements diverting attention from the goal?
- **Anxiety** (conversion inhibitor) -- Does the page ask for more trust than it has earned?

**Oli Gardner's Attention-Driven Design (Unbounce)**
23 visual principles for designing persuasive landing pages, centered on the concept of "Attention Ratio" -- the ratio of links on a page to the number of campaign conversion goals (ideal: 1:1).

**The Conversion Framework (Invesp)**
7 principles explaining why visitors convert or don't: Trust, FUDs (fears/uncertainties/doubts), Incentives, Engagement, Persona temperament, Buying stage, Sale complexity.

**CXL Optimization Framework (Peep Laja)**
Research-driven process: Technical analysis, Heuristic analysis, Web analytics analysis, Mouse tracking analysis, Qualitative research/surveys, User testing, Copy testing. CXL's position: "Copy is the biggest driver of conversions."

**CRE Methodology (Conversion Rate Experts)**
Maps every action a prospect must take to become a customer, then prioritizes the highest-impact, easiest-to-change areas. Iterative -- each experiment informs the next. Always "zoom out" after each test to reassess the full funnel.

### Recommended Audit Categories (10 Categories)

Based on synthesis of all major frameworks, a comprehensive landing page audit should score these 10 categories:

| # | Category | What It Covers |
|---|----------|---------------|
| 1 | **Copy & Messaging** | Headline, subheadline, value proposition, body copy, reading level, tone |
| 2 | **Above-the-Fold / Hero Section** | First impression, hero layout, key info visible without scrolling |
| 3 | **CTA Effectiveness** | Button design, placement, copy, quantity, visibility |
| 4 | **Visual Hierarchy & Design** | Layout, whitespace, typography, color, eye-flow patterns |
| 5 | **Trust Signals & Social Proof** | Testimonials, logos, reviews, badges, case studies |
| 6 | **Conversion Optimization Patterns** | Forms, friction reduction, urgency, scarcity, offer clarity |
| 7 | **Mobile Responsiveness** | Mobile layout, touch targets, mobile-specific UX |
| 8 | **Page Speed & Performance** | Load time, Core Web Vitals, image optimization |
| 9 | **SEO Fundamentals** | Title tag, meta description, heading structure, keyword targeting |
| 10 | **Accessibility** | Color contrast, alt text, keyboard navigation, WCAG compliance |

---

## 2. SPECIFIC CHECKS PER CATEGORY

### Category 1: Copy & Messaging

| Check | What to Evaluate | Research Basis |
|-------|-----------------|----------------|
| **Headline clarity** | Can a visitor understand the offer in < 5 seconds? Is it specific, not vague? | CXL: Clarity is the #1 issue marketers struggle with |
| **Value proposition present** | Is there a clear statement of what the visitor gets, why it matters, and why here? | Unbounce: If someone can't figure out value prop in seconds, they bounce |
| **Headline word count** | Average effective headline is 6 words; 88% of headlines are < 10 words | Landingi 2026 statistics |
| **Reading level** | 5th-7th grade reading level achieves 11.1% conversion vs 5.3% for college-level (109% difference) | VWO, Nielsen research |
| **Copy length** | Reducing copy by 50% can increase conversions by 30%. Pages with too much text average 11.1% CR vs 14.3% for concise pages | Unbounce/Landingi data |
| **Benefit-oriented vs feature-oriented** | Does the copy focus on what the user gains or just list features? | CRO best practice consensus |
| **Message match** | Does the landing page copy match the ad/email/link that brought the visitor? | Conversion killer if mismatched |
| **Tone consistency** | Is the tone consistent throughout? Does it match the target audience? | Copy Hackers (Joanna Wiebe) |
| **Power words & urgency language** | Does the copy use emotional triggers appropriately? | Behavioral psychology / CRO research |
| **Specificity** | Are claims backed with specific numbers, timeframes, results? | Vague claims = low trust |

### Category 2: Above-the-Fold / Hero Section

| Check | What to Evaluate | Research Basis |
|-------|-----------------|----------------|
| **Key elements visible** | Headline, value prop, CTA, and hero image visible without scrolling | Eye-tracking research: users decide in 2-3 seconds |
| **Z-pattern or F-pattern alignment** | Does the layout follow natural eye movement? Z for simple pages, F for content-heavy | NNGroup eye-tracking studies |
| **Hero image relevance** | Is there a relevant, high-quality image that supports the message? | Visuals convey message faster than text |
| **No navigation distractions** | Is the nav bar minimal or removed? (Attention ratio = 1:1 ideal) | Oli Gardner's Attention Ratio principle |
| **CTA above the fold** | Is at least one CTA visible without scrolling? | Best practice: CTA high on page, middle column |
| **Loading speed of hero** | Does the above-the-fold content load within 2.5 seconds (LCP target)? | Google Core Web Vitals |
| **Whitespace around key elements** | Is there sufficient breathing room so elements don't feel cramped? | Visual hierarchy principles |

### Category 3: CTA Effectiveness

| Check | What to Evaluate | Research Basis |
|-------|-----------------|----------------|
| **CTA word count** | Keep to 4 words or fewer, use strong action verbs | Crazy Egg, SeedProd research |
| **CTA button format** | Is the CTA a button (not just a link)? Buttons convert best "by far" | Crazy Egg CRO research |
| **CTA copy specificity** | Does it say what happens next? ("Get My Free Report" > "Submit") | HubSpot: "Submit" buttons have lower conversion rates |
| **CTA color contrast** | Does the button color contrast strongly with the page background? | CXL: It's about contrast, not specific colors. Red beat green by 21-35% in some tests due to contrast |
| **CTA quantity** | Multiple CTAs okay IF they all point to the same destination. Multiple different goals = confusion | Unbounce best practices |
| **CTA placement** | Primary CTA above fold; repeated after key sections. Strategic placement can improve CR by 304% | Michael Aagaard experiment |
| **CTA size** | Large enough to be obvious, not so large it feels aggressive | UX best practices |
| **Surrounding whitespace** | Is the CTA visually isolated so it stands out? | Visual hierarchy principles |
| **Micro-copy near CTA** | Is there reassurance text? ("No credit card required", "Cancel anytime") | Anxiety reduction (LIFT Model) |
| **Social proof near CTA** | Adding social proof below CTA can increase CR by 68% | Research data |

### Category 4: Visual Hierarchy & Design

| Check | What to Evaluate | Research Basis |
|-------|-----------------|----------------|
| **Size hierarchy** | Largest elements = most important. H1 > H2 > body text | Visual hierarchy principle: size dominates |
| **Color hierarchy** | Bright/saturated colors for key elements, muted for secondary | Color draws eyes ahead of muted elements |
| **Contrast ratios** | WCAG AA: 4.5:1 for normal text, 3:1 for large text (18px+ or 14px+ bold) | WCAG 2.1 guidelines |
| **Font choices** | Max 2-3 fonts. Sans-serif for body (Arial, Helvetica, Open Sans). No decorative fonts for body | UX readability research |
| **Font size** | Body text minimum 16px. Headings proportionally larger | IxDF, accessibility standards |
| **Line height** | 1.5x font size for body text (e.g., 16px text = 24px line height) | Typography best practices |
| **Whitespace usage** | Sufficient padding between sections. No visual clutter | Decluttering improves focus on CTA |
| **Consistent visual language** | Colors, icons, imagery style all cohesive | Brand trust + professionalism |
| **Image quality** | No pixelated, generic stock photos. Relevant imagery only | Authenticity research |
| **Responsive layout** | Grid system, proportional scaling, no horizontal scroll | Modern web standards |

### Category 5: Trust Signals & Social Proof

| Check | What to Evaluate | Research Basis |
|-------|-----------------|----------------|
| **Testimonials present** | At minimum 3, ideally 5+ (purchase likelihood increases 4x at 5 reviews) | Research data on review thresholds |
| **Testimonial specificity** | Do testimonials include real names, photos, companies, specific results? | Specific > vague social proof |
| **Video testimonials** | Video testimonials increase CR by 80% over text alone | Social proof research |
| **Client/partner logos** | Are recognizable brand logos displayed? Placement near top outperforms bottom | A/B test: top-placed logos significantly outperform bottom-placed |
| **Star ratings** | 4.0-4.7 stars optimal (too perfect = suspicious). 82% of consumers rank star ratings as most effective trust signal | Trustpilot research |
| **Security badges** | SSL, payment security, privacy badges present where relevant | Trust signal hierarchy |
| **Awards/certifications** | Industry awards, certifications, media mentions ("As seen in...") | Authority principle (Cialdini) |
| **Case studies/results** | Quantified outcomes ("Increased revenue by 47%") | Specificity = credibility |
| **Social proof placement** | Near CTAs, in hero section, and throughout the page -- not just at the bottom | Strategic placement research |
| **User count / usage stats** | "Join 50,000+ companies" or "Trusted by X users" | Bandwagon effect |

### Category 6: Conversion Optimization Patterns

| Check | What to Evaluate | Research Basis |
|-------|-----------------|----------------|
| **Form field count** | 3-4 fields optimal for top-of-funnel offers. Each extra field reduces completion | HubSpot study of 40,000+ landing pages |
| **Form field types** | Avoid asking for age, street address, phone unless necessary (each kills CR) | HubSpot form field analysis |
| **Dropdown fields** | Multiple dropdowns associated with lower conversion rates | HubSpot research |
| **Submit button text** | Custom text ("Get My Free Guide") always beats generic "Submit" | HubSpot: "Submit" underperforms |
| **Offer clarity** | Is what the visitor gets crystal clear? What format, how delivered, what's included? | CXL framework |
| **Urgency elements** | Limited time, limited quantity, countdown timers (if genuine) | LIFT Model: urgency driver |
| **Risk reversal** | Money-back guarantee, free trial, no credit card required | Anxiety reduction |
| **Exit-intent / secondary conversion** | Is there a fallback offer for visitors who don't convert on primary CTA? | Conversion funnel optimization |
| **Single goal / no competing actions** | Is there only ONE thing you want the visitor to do? | Attention Ratio (Oli Gardner) |
| **Personalized CTAs** | Customized CTAs improve performance by 202% | HubSpot personalization data |

### Category 7: Mobile Responsiveness

| Check | What to Evaluate | Research Basis |
|-------|-----------------|----------------|
| **Responsive design** | Does the page adapt properly to mobile viewport? | 82.9% of landing page traffic is mobile |
| **Touch target size** | Buttons minimum 44x44px for reliable tapping | Apple/Google HIG guidelines |
| **Text readability on mobile** | Font size scales appropriately? No tiny text? | Mobile UX best practices |
| **CTA visibility on mobile** | Is the primary CTA visible without excessive scrolling on mobile? | Mobile-first CRO |
| **Image scaling** | Do images resize and not break layout on small screens? | Responsive design fundamentals |
| **Form usability on mobile** | Are forms easy to fill on mobile? Appropriate keyboard types? | Mobile form UX |
| **No horizontal scroll** | Page fits within mobile viewport width | Basic responsive requirement |
| **Tap vs click considerations** | Hover effects don't hide critical info on touch devices | Mobile interaction patterns |
| **Mobile page speed** | 53% of mobile users abandon pages taking > 3 seconds to load | Google mobile speed research |
| **Dynamic content adaptation** | Dynamic landing pages convert 25.2% more mobile users | Fibr.ai research |

### Category 8: Page Speed & Performance

| Check | What to Evaluate | Benchmark |
|-------|-----------------|-----------|
| **Largest Contentful Paint (LCP)** | Time to render largest visible element | Target: < 2.5 seconds (Google "Good") |
| **Interaction to Next Paint (INP)** | Time from user interaction to visual response | Target: < 200ms |
| **Cumulative Layout Shift (CLS)** | Visual stability -- do elements jump around? | Target: < 0.1 |
| **First Contentful Paint (FCP)** | Time to first visual content | Target: < 1.8 seconds |
| **Total page weight** | Combined size of all assets | Smaller = faster; optimize images |
| **Image optimization** | Are images compressed, properly sized, using modern formats (WebP/AVIF)? | Major speed factor |
| **Render-blocking resources** | Are CSS/JS files blocking initial render? | Critical render path optimization |
| **Lazy loading** | Are below-fold images/videos lazy loaded? | Performance best practice |
| **CDN usage** | Is content served from geographically distributed servers? | Speed for global audiences |
| **Third-party script impact** | Do analytics/chat/tracking scripts slow the page? | Common hidden performance killer |

### Category 9: SEO Fundamentals

| Check | What to Evaluate | Best Practice |
|-------|-----------------|---------------|
| **Title tag** | Present, unique, 50-60 characters, keyword near the front | SearchEngineJournal guidelines |
| **Meta description** | Present, 150-160 characters, compelling ad-like copy with keyword variations | SEO for landing pages |
| **H1 tag** | Exactly one H1, contains primary keyword, matches page topic | On-page SEO fundamentals |
| **Heading hierarchy** | H1 > H2 > H3 used in logical order, not skipping levels | Semantic HTML best practices |
| **Image alt text** | All images have descriptive alt attributes | Accessibility + SEO |
| **URL structure** | Clean, descriptive, keyword-containing URL slug | SEO best practice |
| **Internal links** | Relevant internal links (though fewer on focused landing pages) | SEO authority flow |
| **Schema markup** | Relevant structured data (FAQ, Product, Review schema) | Enhanced SERP features |
| **Canonical tag** | Present and pointing to correct URL | Duplicate content prevention |
| **Open Graph / social meta** | OG title, description, image for social sharing | Social distribution optimization |

### Category 10: Accessibility

| Check | What to Evaluate | Standard |
|-------|-----------------|----------|
| **Color contrast** | 4.5:1 ratio for normal text, 3:1 for large text | WCAG 2.1 AA |
| **Alt text on images** | All meaningful images have descriptive alt text | WCAG 1.1.1 |
| **Keyboard navigation** | All interactive elements reachable via keyboard (Tab/Enter) | WCAG 2.1.1 |
| **Focus indicators** | Visible focus outline on interactive elements | WCAG 2.4.7 |
| **Form labels** | All form inputs have associated labels | WCAG 1.3.1 |
| **Link text** | Descriptive link text (not "click here") | WCAG 2.4.4 |
| **Heading structure** | Logical heading hierarchy for screen readers | WCAG 1.3.1 |
| **Video captions** | Captions/transcripts for video content | WCAG 1.2.2 |
| **Seizure-safe content** | No flashing content > 3 flashes per second | WCAG 2.3.1 |
| **Skip navigation** | Skip-to-content link for keyboard users | WCAG 2.4.1 |

---

## 3. SCORING METHODOLOGY & WEIGHTING

### What Research Says About Impact Weighting

The elements that have the most proven impact on conversion rates, based on aggregated CRO research:

| Rank | Element | Why It Matters Most | Research Evidence |
|------|---------|--------------------|--------------------|
| 1 | **Copy & Messaging** | "Copy is the biggest driver of conversions" | CXL framework; 109% CR difference based on reading level alone |
| 2 | **CTA Effectiveness** | Strategic placement can improve CR by 304%; personalized CTAs improve by 202% | Michael Aagaard; HubSpot |
| 3 | **Trust Signals** | Social proof increases CR up to 270% (reviews) and 34% (general social proof) | Spiegel Research Center; multiple studies |
| 4 | **Above-the-Fold / Hero** | Users decide in 2-3 seconds; first impression is decisive | Eye-tracking research; 5-second test methodology |
| 5 | **Page Speed** | 0.1s improvement = 8-10% increase in conversions; 100ms delay = 7% CR drop | Google/Deloitte research; Vodafone A/B test |
| 6 | **Conversion Patterns** | Form field reduction alone can boost CR by 160% | HubSpot 40K page study |
| 7 | **Visual Design** | Clear hierarchy dramatically improves conversion; F/Z pattern alignment | Eye-tracking studies |
| 8 | **Mobile Responsiveness** | Mobile-optimized sites convert 100% higher than non-optimized | Landingi 2026 data |
| 9 | **SEO Fundamentals** | Drives organic traffic acquisition (indirect conversion impact) | Search visibility |
| 10 | **Accessibility** | Opens market to 15-20% of population; improves usability for all | W3C/WAI research |

### Proposed Scoring Weights (Out of 100)

Based on the research evidence for conversion impact:

| Category | Weight | Rationale |
|----------|--------|-----------|
| Copy & Messaging | **20 points** | Single biggest driver per CXL; reading level alone creates 109% difference |
| CTA Effectiveness | **15 points** | Direct conversion mechanism; 202-304% improvement potential |
| Trust Signals & Social Proof | **15 points** | Up to 270% CR improvement; 82% of consumers rely on ratings |
| Above-the-Fold / Hero | **12 points** | First impression; users decide in 2-3 seconds |
| Conversion Optimization Patterns | **10 points** | Form optimization alone = 160% improvement |
| Page Speed & Performance | **8 points** | Proven 7-10% impact per 100ms; table stakes |
| Visual Hierarchy & Design | **8 points** | Supports all other elements; indirect but critical |
| Mobile Responsiveness | **5 points** | 82.9% of traffic; but often binary (works or doesn't) |
| SEO Fundamentals | **4 points** | Traffic acquisition; less relevant if page is ad-driven |
| Accessibility | **3 points** | Legal/ethical importance; market expansion; usability benefit |

**Total: 100 points**

### Score Interpretation Guide

| Score Range | Label | Meaning |
|-------------|-------|---------|
| 90-100 | Excellent | Optimized and likely performing well. Minor tweaks only. |
| 75-89 | Good | Solid foundation with room for improvement. |
| 60-74 | Needs Work | Several significant issues hurting conversion potential. |
| 40-59 | Poor | Major structural problems. Significant overhaul needed. |
| 0-39 | Critical | Fundamental issues across multiple categories. Rebuild recommended. |

---

## 4. TOP 20 COMMON LANDING PAGE MISTAKES

Compiled from Unbounce, CXL, Conversion Rate Experts, HubSpot, CrazyEgg, and practitioner consensus:

### Messaging & Copy Mistakes

| # | Mistake | Impact | Source |
|---|---------|--------|--------|
| 1 | **No clear value proposition** | Visitors bounce in < 5 seconds if they can't understand what you offer | Unbounce (Oli Gardner) |
| 2 | **Message mismatch between ad and landing page** | Visitors feel misled; immediate bounce. Must mirror the ad's promise | Conversion Rate Experts |
| 3 | **Too much text / wall of words** | Pages with too much text average 11.1% CR vs 14.3% for concise pages (29.5% of pages have this problem) | Landingi/Unbounce data |
| 4 | **Writing at too high a reading level** | College-level copy converts at 5.3% vs 11.1% for 5th-7th grade level | VWO research |
| 5 | **Feature-focused instead of benefit-focused copy** | Visitors care about outcomes, not specifications | CRO consensus |

### CTA & Conversion Mistakes

| # | Mistake | Impact | Source |
|---|---------|--------|--------|
| 6 | **Weak or generic CTA text ("Submit", "Click Here")** | "Submit" specifically shown to lower conversion rates | HubSpot (40K page study) |
| 7 | **No CTA above the fold** | Primary action not visible without scrolling | Conversion best practice |
| 8 | **Multiple competing CTAs with different goals** | Confuses visitors about what action to take; violates 1:1 Attention Ratio | Oli Gardner (Unbounce) |
| 9 | **Too many form fields** | 3-4 fields optimal; shorter forms boost CR by up to 160% | HubSpot research |
| 10 | **Asking for sensitive info too early** | Street addresses, phone numbers, age all significantly reduce form completion | HubSpot form field analysis |

### Design & UX Mistakes

| # | Mistake | Impact | Source |
|---|---------|--------|--------|
| 11 | **Cluttered design with no visual hierarchy** | Visitors don't know where to look; competing elements create decision paralysis | LIFT Model (distraction factor) |
| 12 | **Slow page load time** | Going from 2.4s to 5.7s = 68% drop in conversions; 53% of mobile users abandon at 3+ seconds | Google, industry data |
| 13 | **Not mobile-optimized** | Desktop-formatted pages on mobile cause bounce rates to skyrocket; 82.9% of traffic is mobile | Unbounce, Landingi |
| 14 | **Full website navigation on landing page** | Navigation links are "leaks" that let visitors escape the conversion funnel | Unbounce: eliminate leaks |
| 15 | **Autoplay video** | Disrespects user autonomy; worse retention rates vs user-directed playback | Unbounce best practices |

### Trust & Credibility Mistakes

| # | Mistake | Impact | Source |
|---|---------|--------|--------|
| 16 | **No social proof or testimonials** | Missing trust signals is a critical mistake, especially in competitive industries | CrazyEgg, SmartBug |
| 17 | **Fake or overly perfect reviews** | Purchase likelihood peaks at 4.0-4.7 stars; perfect 5.0 triggers suspicion | Trustpilot research |
| 18 | **No risk reversal** | No mention of guarantees, free trials, or cancellation policy creates anxiety | LIFT Model (anxiety factor) |

### Strategic Mistakes

| # | Mistake | Impact | Source |
|---|---------|--------|--------|
| 19 | **Not A/B testing** | Making changes without testing is a conversion killer; you can't know what works | CXL, industry consensus |
| 20 | **No clear single goal** | Landing page tries to accomplish too many things (sign up + learn more + download + contact) | Conversion Rate Experts |

---

## 5. ROAST TONE & ENTERTAINMENT VALUE

### What Makes a "Roast" Different From an Audit

| Dimension | Dry Audit | Entertaining Roast |
|-----------|-----------|-------------------|
| **Tone** | Clinical, corporate, passive | Direct, witty, conversational, slightly irreverent |
| **Framing** | "Issue: The CTA lacks contrast" | "Your CTA is playing hide-and-seek with your visitors. It's winning." |
| **Emotional hook** | None -- just data | Humor creates shareability and memorability |
| **Actionability** | Often buried in jargon | Clear, immediate fixes after each joke |
| **Shareability** | Nobody shares an audit report | People screenshot and share roasts on social media |

### Tone Spectrum (from existing roast services)

Based on research of Roastd.io, RoastMyLandingPage.com, PageRoast.io, RoastTheWebsite.com, and Good-Roasts.com:

1. **Savage**: Maximum humor, direct callouts, borderline mean but always constructive
   - Example: "Your hero section looks like it was designed by a committee that has never met."

2. **Sarcastic**: Dry wit, ironic observations, raised eyebrows
   - Example: "Oh, I see you went with the 'make them scroll for 10 minutes to find the price' strategy. Bold."

3. **Friendly**: Warm but honest, encouraging with gentle corrections
   - Example: "You've got a great product here -- let's make sure your landing page does it justice."

### Key Principles for "Savage but Helpful" Tone

1. **Always pair the roast with the fix**: Every joke must be followed by a concrete, actionable recommendation. The humor is the hook; the advice is the value.

2. **Roast the page, not the person**: Never make the founder/creator feel stupid. Attack the decisions on the page, not the intelligence of whoever made them.

3. **Use specificity for comedy**: "Your CTA button" is not funny. "Your tiny gray 'Submit' button that blends into the background like a chameleon at a paint store" is.

4. **Reference common patterns**: "Oh, the classic 'we put our mission statement where our value prop should be' move."

5. **Escalate then resolve**: Build tension with the problem, then release it with the solution. Comedy structure mirrors problem-solution structure.

6. **Make analogies to real life**: "Asking for a phone number on the first form is like asking for someone's social security number on a first date."

7. **Use the language of the audience**: Founders and marketers get references to startup culture, marketing jargon, growth hacking cliches.

### Format Patterns That Work

From successful roast services:

- **The Callout + Fix**: "[Savage observation about the problem]. Here's what to do instead: [specific fix]."
- **The Comparison**: "Your page has [X] links and [1] CTA. That's like opening a restaurant with 20 exits and 1 table."
- **The Scorecard Reveal**: Building tension with each category score, then a dramatic overall reveal.
- **The "What Your Visitor Is Thinking"**: Narrating the user's inner monologue as they browse the page. "I've been scrolling for 45 seconds and I still don't know what you sell. I'm leaving."
- **The Priority Hit List**: "If you fix only 3 things, fix THESE. Everything else is rearranging deck chairs."

### Roast My Landing Page (OG Human Expert Service) Format

The original Roast My Landing Page by Olman Quesada offers 15-minute private video with personalized feedback covering: copy, design, positioning, pain-building, social proof, illustrations/images, sign-up forms, CTAs, and load speed. The tone is described as "ironic, focused on productive criticism, never offensive."

---

## 6. BENCHMARK DATA

### Conversion Rate Benchmarks by Industry (2025-2026)

| Industry | Median Conversion Rate | Notes |
|----------|----------------------|-------|
| Events & Entertainment | 12.3% | Highest median |
| Restaurants & Food | ~40% (outlier) | Extremely high due to intent |
| Financial Services | 8.4% | Complex products, higher trust needed |
| Legal Services | 3-4% | "Urgent need" category |
| Education | ~5-8% | Varies widely by offer type |
| SaaS | 3.8% | Lowest median; complex decision |
| B2B Professional Services | 1-2% | Consulting, manufacturing |
| E-Commerce | ~2.35% | Broad category average |
| **Cross-Industry Median** | **6.6%** | ~1 in 15 visitors converts |
| **Top Performers** | **15-20%+** | Warm traffic, highly targeted campaigns |

**Source:** First Page Sage 2026 Report, Landingi, Unbounce Conversion Benchmark Report

### Conversion Rate by Traffic Source

| Traffic Source | Average Conversion Rate |
|---------------|------------------------|
| Email traffic | ~15% (highest) |
| Desktop visitors | ~4.8% |
| Mobile visitors | ~2.9% |
| Paid search | Varies by industry |

### Headline & Copy Benchmarks

| Metric | Benchmark | Source |
|--------|-----------|--------|
| Headline word count | 6 words average; 88% under 10 words | Landingi 2026 |
| Headline character limit | < 70 characters (platform truncation) | SEO/ad platform limits |
| CTA word count | 4 words or fewer | Crazy Egg, SeedProd |
| Optimal reading level | 5th-7th grade (Flesch-Kincaid) | VWO, Nielsen |
| Body copy impact | Reducing by 50% can increase CR by 30% | Unbounce data |

### Page Speed Benchmarks (Google Core Web Vitals)

| Metric | Good | Needs Improvement | Poor |
|--------|------|-------------------|------|
| LCP (Largest Contentful Paint) | < 2.5s | 2.5-4.0s | > 4.0s |
| INP (Interaction to Next Paint) | < 200ms | 200-500ms | > 500ms |
| CLS (Cumulative Layout Shift) | < 0.1 | 0.1-0.25 | > 0.25 |
| FCP (First Contentful Paint) | < 1.8s | 1.8-3.0s | > 3.0s |

**Speed-to-Conversion Data:**
- 0.1s improvement in load time = 8-10% increase in conversions (Google/Deloitte)
- 100ms delay = 7% conversion rate drop
- 1s to 3s load time: bounce probability increases 32%
- 53% of mobile visitors abandon at > 3 seconds
- Going from 2.4s to 5.7s = 68% conversion drop

### Trust Signal Benchmarks

| Metric | Benchmark | Source |
|--------|-----------|--------|
| Minimum testimonials needed | 5+ reviews = 4x purchase likelihood increase | Spiegel Research |
| Optimal star rating | 4.0-4.7 stars (too perfect = suspicious) | Trustpilot |
| Social proof CR impact | Up to 34% general; up to 270% (reviews on product pages) | Multiple studies |
| Video testimonial impact | 80% higher CR than text-only testimonials | Social proof research |
| Social proof near CTA | 68% CR increase when placed below CTA | Placement studies |
| B2B reliance on social proof | 79% of B2B buyers rely on social proof for decisions | B2B trust research |

### Mobile Traffic & Conversion Benchmarks

| Metric | Benchmark | Source |
|--------|-----------|--------|
| Mobile share of landing page traffic | 82.9% | Landingi 2026 |
| Global mobile web traffic share | 62.5-64.35% | StatCounter 2025 |
| Desktop vs mobile conversion gap | Desktop converts ~8% better | Industry data |
| Mobile-optimized vs non-optimized | Mobile-optimized converts 100% higher | Landingi |
| Dynamic mobile pages | 25.2% more mobile conversions | Fibr.ai |

### Form Optimization Benchmarks

| Metric | Benchmark | Source |
|--------|-----------|--------|
| Optimal form fields | 3-4 for top-of-funnel offers | HubSpot (40K page study) |
| Short vs long form impact | Shorter forms boost CR by ~160% | HubSpot |
| Personalized CTA impact | 202% improvement over generic | HubSpot |
| Worst-performing button text | "Submit" (lowest CR of all tested options) | HubSpot |

### Design & Accessibility Benchmarks

| Metric | Standard/Benchmark |
|--------|-------------------|
| Minimum body font size | 16px |
| Line height (body text) | 1.5x font size |
| Color contrast (normal text) | 4.5:1 ratio (WCAG AA) |
| Color contrast (large text) | 3:1 ratio (WCAG AA) |
| Maximum fonts per page | 2-3 |
| Touch target size (mobile) | 44x44px minimum |

---

## 7. SUMMARY: ESSENTIAL TAKEAWAYS FOR BUILDING THE AUDITOR

### The Most Impactful Checks (Pareto Principle)

If the auditor could only check 10 things, these deliver the most conversion impact:

1. **Is there a clear, specific value proposition visible in < 5 seconds?**
2. **Is the CTA obvious, above the fold, with action-oriented text (not "Submit")?**
3. **Does the message match what brought the visitor to the page?**
4. **Is there social proof (testimonials, logos, reviews) visible and specific?**
5. **Is the copy at a 5th-7th grade reading level?**
6. **Does the page load in under 2.5 seconds (LCP)?**
7. **Is the page mobile-responsive with touch-friendly elements?**
8. **Is there a single, clear goal (Attention Ratio close to 1:1)?**
9. **Are form fields minimized to 3-4 or fewer?**
10. **Is there risk reversal / anxiety reduction near the CTA?**

### Framework Synthesis

The best approach combines:
- **LIFT Model** for the psychological evaluation (clarity, relevance, urgency, distraction, anxiety)
- **Oli Gardner's Attention Ratio** for structural simplicity
- **CXL's emphasis on copy** as the #1 conversion driver
- **Google Core Web Vitals** for technical performance
- **WCAG AA** for accessibility baseline
- **A roast-style delivery** for engagement, shareability, and memorability

---

## SOURCES

- [Unbounce: 49-Point Landing Page Checklist](https://unbounce.com/landing-pages/checklist/)
- [Unbounce: Landing Page Best Practices](https://unbounce.com/landing-page-articles/landing-page-best-practices/)
- [Unbounce: 15 Unforgiving Landing Page Critiques](https://unbounce.com/landing-page-examples/15-unforgiving-landing-page-critiques-joanna-wiebe/)
- [CXL: Landing Page Optimization Process](https://cxl.com/blog/landing-page-optimization/)
- [CXL: Which Color Converts Best](https://cxl.com/blog/which-color-converts-the-best/)
- [Conversion.com: The LIFT Model](https://conversion.com/blog/the-six-landing-page-conversion-rate-factors/)
- [Conversion Rate Experts: CRE Methodology](https://conversion-rate-experts.com/our-methodology/)
- [Conversion Rate Experts: 15 Common Causes of Conversion Death](https://conversion-rate-experts.com/conversion-killers/)
- [Invesp: The Conversion Framework](https://www.invespcro.com/blog/the-conversion-framework/)
- [First Page Sage: Landing Page Conversion Rates by Industry 2026](https://firstpagesage.com/seo-blog/landing-page-conversion-rates-by-industry/)
- [Landingi: Landing Page Statistics 2026](https://landingi.com/landing-page/statistics/)
- [Involve.me: 100+ Landing Page Statistics 2026](https://www.involve.me/blog/landing-page-statistics)
- [HubSpot: Form Fields That Lower Conversions](https://blog.hubspot.com/blog/tabid/6307/bid/6746/which-types-of-form-fields-lower-landing-page-conversions.aspx)
- [HubSpot: 36 Landing Page Examples](https://blog.hubspot.com/marketing/fantastic-landing-page-examples)
- [Contentsquare: CRO Audit Guide](https://contentsquare.com/guides/conversion-rate-optimization/audit/)
- [Glassbox: CRO Audit Framework](https://www.glassbox.com/conversion-rate-optimization/cro-audit/)
- [Landingi: CRO Audit Checklist](https://landingi.com/conversion-optimization/audit/)
- [Fibr.ai: Landing Page Mistakes](https://fibr.ai/landing-page/mistakes)
- [CrazyEgg: Trust Signals](https://www.crazyegg.com/blog/trust-signals/)
- [VWO: Website Copy Readability](https://vwo.com/blog/website-copy-readability/)
- [VWO: CTA Buttons Ultimate Guide](https://vwo.com/blog/call-to-action-buttons-ultimate-guide/)
- [WiserNotify: 33 Social Proof Statistics 2026](https://wisernotify.com/blog/social-proof-statistics/)
- [Nostra.ai: Website Performance & Conversion Rate](https://www.nostra.ai/blogs-collection/website-performance-conversion-rate)
- [NitroP: Page Speed and Conversion](https://nitropack.io/blog/how-page-speed-affects-conversion/)
- [Prismic: Hero Section Best Practices](https://prismic.io/blog/website-hero-section)
- [99designs: F and Z Patterns in Landing Page Design](https://99designs.com/blog/tips/visual-hierarchy-landing-page-designs/)
- [WebAIM: WCAG 2 Checklist](https://webaim.org/standards/wcag/checklist)
- [W3C: WCAG 2.1 Contrast Minimum](https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html)
- [IxDF: Visual Hierarchy](https://www.interaction-design.org/literature/article/visual-hierarchy-organizing-content-to-follow-natural-eye-movement-patterns)
- [Roastd.io](https://www.roastd.io/)
- [RoastMyLandingPage.com](https://www.roastmylandingpage.com/)
- [PageRoast.io](https://pageroast.io)
- [RoastTheWebsite.com](https://roastthewebsite.com/)
- [Good-Roasts.com](https://good-roasts.com/)
- [SaaS Landing Page: Where to Get Your Landing Page Roasted](https://saaslandingpage.com/articles/where-to-get-your-landing-page-roasted-the-top-5-websites/)
- [ResearchGate: Landing Page Analysis Framework and Testing Guide (PDF)](https://www.researchgate.net/publication/394465562_Landing_Page_Analysis_Framework_and_Testing_Guide)
