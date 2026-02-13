# ROAST MY LANDING PAGE - Complete Product Research & Build Guide

## Purpose
This document is a comprehensive reference for an AI agent team to craft a complete build plan for "Roast My Landing Page" -- an AI-powered landing page auditor with a viral, entertaining "roast" format. It contains all research, guidelines, and recommendations needed. **No code is included.** The agent team should use this to produce architecture documents, file structures, component specs, and implementation plans.

## Date: February 2026

---

# TABLE OF CONTENTS

1. [Product Vision & Positioning](#1-product-vision--positioning)
2. [Competitive Landscape](#2-competitive-landscape)
3. [Key Differentiators & Gaps](#3-key-differentiators--gaps)
4. [Tech Stack (Recommended)](#4-tech-stack-recommended)
5. [Architecture Overview](#5-architecture-overview)
6. [Feature Specification](#6-feature-specification)
7. [Audit Framework & Scoring System](#7-audit-framework--scoring-system)
8. [UI/UX Design System](#8-uiux-design-system)
9. [Visual Components Specification](#9-visual-components-specification)
10. [Roast Tone & AI Prompt Guidelines](#10-roast-tone--ai-prompt-guidelines)
11. [Viral Mechanics & Share System](#11-viral-mechanics--share-system)
12. [Pricing & Monetization](#12-pricing--monetization)
13. [Build Sequence (3-Week Plan)](#13-build-sequence-3-week-plan)
14. [Cost Projections](#14-cost-projections)
15. [Risks & Mitigations](#15-risks--mitigations)
16. [Marketing Launch Playbook](#16-marketing-launch-playbook)
17. [Benchmark Data Reference](#17-benchmark-data-reference)
18. [Sources](#18-sources)

---

# 1. PRODUCT VISION & POSITIONING

## One-Liner
An AI-powered tool that "roasts" your landing page with brutally honest, entertaining feedback and a score out of 100 -- then tells you exactly how to fix it.

## Positioning Statement
"I help founders and marketers get honest, actionable feedback on their landing page in 30 seconds -- without hiring a $350/hour CRO consultant."

## Target Users (Ranked by Priority)
1. **Indie hackers / solo founders** -- building landing pages for their SaaS/products, active on Twitter, share tools naturally
2. **Startup marketing teams** -- need quick feedback loops, budget-conscious, iterate fast
3. **Freelance marketers / agencies** -- audit client sites, need shareable reports
4. **Vibecoders** -- non-technical builders who just shipped a landing page and want feedback

## Core Value Proposition
- **Speed**: Results in 30 seconds (vs 48 hours for human expert)
- **Entertainment**: "Roast" format makes feedback memorable and shareable (vs dry audit reports)
- **Actionability**: Every roast comes with specific, prioritized fixes
- **Context-awareness**: Asks about your business before analyzing (unique differentiator vs every competitor)
- **Shareability**: Auto-generated score cards designed for social media

## What This Product Is NOT
- Not a full SEO audit tool (SEOptimer, Ahrefs handle that)
- Not a performance testing tool (PageSpeed Insights handles that)
- Not a human expert service (Roast My Landing Page by Oliver Meakings handles that)
- It IS an AI-powered conversion-focused landing page auditor with an entertaining delivery format

---

# 2. COMPETITIVE LANDSCAPE

## Market Map

### AI-Powered "Roast" Tools (Direct Competitors)

| Tool | Price | Output | Quality | Key Feature |
|------|-------|--------|---------|-------------|
| Roast My Web | $4-$500 (credits) | PDF report | Medium | White-label, editor for reports |
| PageRoast | Freemium | 9-page PDF | Medium | 30-second CRO audit |
| Roast The Website | Free | Inline text | Low | Free, fast, design-focused |
| Roastd | Free AI + $159-$249 video | AI text + expert video | AI: Low, Video: High | Hybrid AI + human model |
| FixRoast | Freemium (credits) | Inline + code fixes | Medium-High | PageSpeed API + competitor comparison |
| Flawless | $2.99-$11.99/audit | Screenshot annotations | Medium | GPT-4 Vision analysis |
| FixMyLanding | Free | PDF report | Medium | 50+ checks, comprehensive |
| PageAudit | Freemium | PDF report | Medium | 5-pillar analysis |
| BugSmash | Free | Inline text | Low | Loss leader for visual feedback tool |

### Human Expert Services

| Tool | Price | Output | Turnaround |
|------|-------|--------|------------|
| Roast My Landing Page (Oliver Meakings) | $350 | 15-min video | 48 hours |
| MakerBox | $149-$299 | Video review | 48 hours |
| Roast My Pricing Page | Tiered | Video + Figma | 72 hours |

### Established Audit Tools (Indirect)

| Tool | Price | Focus | Limitation for our market |
|------|-------|-------|--------------------------|
| HubSpot Website Grader | Free | Tech/SEO/Security | No conversion/copy analysis |
| Google PageSpeed Insights | Free | Performance | Technical only |
| SEOptimer | $29-$59/mo | Full SEO | No conversion focus |
| SiteGuru | $49/mo | SEO audit | SEO only |
| Zyro AI Heatmap | Free | Predictive attention | Visual only, no feedback |
| Unbounce | $74-$249/mo | Page builder + optimization | Requires using their builder |

## Critical Finding: The CrazyEgg Study (November 2025)

CrazyEgg tested every AI landing page analyzer available. Key findings:
- **All AI analyzers scored poorly** on expert evaluation
- **The best-performing tool had a NEGATIVE effect** when A/B tested
- **Root cause**: Almost no tool asks about the business, audience, or goals before analyzing. They give generic, context-free advice.
- **Only ONE tool** in the entire market even asked about the target audience (and it was optional).

**This is the #1 opportunity.** Context-aware analysis is the most impactful differentiator available.

## Viral Case Studies

### Wordware Twitter Personality Roast (Gold Standard for Viral AI Tools)
- 8.1M users, $100K+ revenue, 400K+ platform users
- Formula: Low-friction input (just a handle) + personalized entertaining results + custom shareable image card + one-click social sharing
- Most entertaining feature placed at TOP of results
- Key: personalized enough that people wanted to share their unique result

### HubSpot Website Grader (Gold Standard for Lead-Gen Audit Tools)
- 4M+ sites graded, 40K+ organic backlinks
- Formula: URL + email input -> score out of 100 -> recommendations
- Numerical score creates competitive desire ("I scored 87!")

### Roast My Landing Page - Oliver Meakings (Gold Standard for Content-Driven Growth)
- $300K+ revenue, $20K/month, 800+ founders
- Blog post "What I learnt roasting 200 landing pages" hit #1 on Hacker News
- 40,000 visits, $13,000 in bookings, 600 email subscribers in 48 hours from one post

---

# 3. KEY DIFFERENTIATORS & GAPS

Our tool should fill these market gaps that no competitor currently addresses:

## Must-Have Differentiators

### 1. Context-Aware Analysis (CRITICAL -- #1 Priority)
Before analyzing, ask the user 3-5 questions:
- What does your product/service do? (1 sentence)
- Who is your target customer?
- Where does your traffic come from? (ads, organic, social, email)
- What is the primary goal of this page? (sign up, purchase, book demo, download)
- What industry are you in?

This context feeds into the AI prompt so analysis is specific, not generic. This single feature differentiates from EVERY competitor.

### 2. Shareable Score Cards (Viral Mechanic)
Auto-generated 1200x630px OG images per audit showing:
- Overall score (large, color-coded)
- Letter grade
- Tested URL
- Tool branding
- Unique public audit URL

Every share of this card drives traffic back to the tool.

### 3. Screenshot Annotations
Visual feedback pinned to specific elements in the actual screenshot of the page. Not just text -- numbered markers on the screenshot showing exactly what needs fixing. Most competitors are text-only.

### 4. Before/After Tracking
No roast tool tracks improvements over time. Let users re-audit and see their score change. Creates retention and recurring engagement.

### 5. Public Roast Feed
A browsable gallery of opt-in public roasts for inspiration and social proof. Similar to what Roast My Pricing Page does with their free library.

### 6. The "Missing Middle" Price Tier
Free AI tools = low quality. Human experts = $150-$350. A high-quality AI analysis at $19-$49/mo with genuine depth doesn't exist.

---

# 4. TECH STACK (RECOMMENDED)

## Stack Summary

| Category | Choice | Why |
|----------|--------|-----|
| **Frontend** | Next.js (App Router) + shadcn/ui + Tailwind CSS | Best AI-tooling support (Cursor, v0, Bolt optimize for React/Next); deepest component ecosystem; Vercel-native |
| **Page Capture** | Browserless.io API (screenshots) + Cheerio (HTML scraping) | Offloads headless browser management entirely; Cheerio handles lightweight scraping in serverless |
| **AI - Text Analysis** | Claude Sonnet 4.5 | Best structured output; highest quality actionable feedback; excellent for the "roast" writing style |
| **AI - Vision Analysis** | GPT-4o | Best screenshot understanding; highest multimodal scores (84.2% MMMU) |
| **Database** | Supabase (PostgreSQL) | All-in-one: DB + Auth (50K MAU free) + File Storage (screenshots) + Real-time (live progress) |
| **Auth** | Supabase Auth (bundled) | Zero extra setup; 50K MAU free; native Row Level Security |
| **Payments** | Lemon Squeezy | Merchant of record handles global taxes; 1-2 day setup; no business entity required |
| **Deployment** | Vercel | One-click Next.js deploy; edge caching; great DX. Browserless API calls work from serverless functions |
| **Email** | Resend + React Email | React components for email templates (same stack as app); 3K emails/mo free |
| **Queue & Rate Limiting** | Inngest | Zero-infra durable functions; built-in rate limiting, retries, concurrency control; perfect for multi-step audit pipeline |
| **Error Tracking** | Sentry | Auto-captures client + server errors; source maps; 5K errors/mo free |
| **Product Analytics** | PostHog | 1M events/mo free; session recordings; feature flags; A/B testing |
| **OG Image Generation** | @vercel/og (Satori) | Server-side OG image rendering for dynamic social cards per audit |

## Why This Stack

### For Speed (2-3 Week Build)
- Next.js + shadcn/ui = fastest dashboard assembly
- Supabase bundles auth + DB + storage + real-time (eliminates 3-4 separate integrations)
- Inngest eliminates all job queue infrastructure
- Browserless.io eliminates headless browser ops
- Every tool here has excellent Next.js SDKs

### For Vibecoding
- Next.js has the deepest representation in AI model training data
- shadcn/ui components are well-known to AI coding tools
- Every service has copy-paste quickstart guides

### For Cost
- At launch (0-100 users): ~$8/month total
- At 1,000 users (~3K audits/month): ~$240-295/month
- Revenue needed to cover 1K user costs: 50 paying users at $19/mo = $950/mo (66% margin)

## Key Architecture Decisions

1. **Browserless.io API over self-hosted Playwright** -- Headless browser reliability is the single biggest time sink. Outsource it entirely. Migrate to self-hosted later if costs demand it.

2. **Dual AI model (Claude + GPT-4o)** -- The quality of the roast is the core product. Claude writes better feedback; GPT-4o analyzes screenshots better. Cost per audit with both: ~$0.03-0.05.

3. **Inngest for the pipeline** -- The audit is a multi-step workflow where each step can fail independently. Inngest handles retries per-step without re-running earlier steps.

4. **Supabase as the platform** -- Consolidating auth, DB, file storage, and real-time into one vendor eliminates integration overhead.

5. **Lemon Squeezy over Stripe at launch** -- The 2% higher fee buys complete tax compliance and faster setup. Switch to Stripe at $5-10K MRR.

---

# 5. ARCHITECTURE OVERVIEW

## Request Flow

```
User enters URL + context questions on landing page
  |
  v
Next.js API Route -> Inngest Event Triggered
  |
  v
Inngest Durable Function Pipeline:
  |
  |-- Step 1: Validate URL + check rate limit (Inngest built-in)
  |-- Step 2: Capture screenshots via Browserless.io API
  |     - Desktop viewport (1440px)
  |     - Mobile viewport (375px)
  |     - Full-page screenshot
  |-- Step 3: Scrape page content via fetch() + Cheerio
  |     - Headings (H1-H6)
  |     - Meta tags (title, description, OG tags)
  |     - Body copy text
  |     - CTAs (buttons, links with action text)
  |     - Forms (field count, labels)
  |     - Images (count, alt text presence)
  |     - Links (count, internal vs external)
  |     - Schema markup
  |-- Step 4: Visual analysis via GPT-4o
  |     - Send desktop + mobile screenshots
  |     - Analyze: layout, visual hierarchy, CTA visibility, color, whitespace, design quality
  |-- Step 5: Content analysis via Claude Sonnet 4.5
  |     - Send scraped content + user context (business, audience, goal)
  |     - Analyze: copy quality, CTA effectiveness, trust signals, SEO, conversion patterns
  |     - Generate roast-style feedback with scores
  |-- Step 6: Combine scores from both models into unified result
  |-- Step 7: Generate OG social card image via @vercel/og
  |-- Step 8: Save results + screenshots to Supabase (Postgres + Storage)
  |-- Step 9: Send completion email via Resend
  |-- Step 10: Push real-time status update via Supabase Realtime
  |
  v
User sees live progress via Supabase real-time subscription
  |
  v
Audit results displayed in dashboard with scores, roast, and fixes
```

## Data Model

### Tables
- **users** -- Managed by Supabase Auth
- **audits** -- id, user_id, url, status (pending/processing/complete/failed), context_json (business info from questionnaire), scores_json (full scoring breakdown), roast_text, overall_score, letter_grade, og_image_url, is_public, created_at
- **audit_screenshots** -- Stored in Supabase Storage, referenced by audit_id (desktop, mobile, full-page)
- **subscriptions** -- user_id, plan (free/pro/agency), lemon_squeezy_customer_id, lemon_squeezy_subscription_id, status, current_period_end
- **usage** -- user_id, month (YYYY-MM), audit_count (for free tier rate limiting)

---

# 6. FEATURE SPECIFICATION

## MVP Features (Week 1-2)

### F1: URL Input + Context Questionnaire
- Large URL input bar centered on landing page
- After URL entry, show 3-5 context questions (short form):
  1. "What does your product/service do?" (text, 1 sentence)
  2. "Who is your ideal customer?" (text, brief)
  3. "What's the #1 goal of this page?" (select: Sign up / Purchase / Book demo / Download / Other)
  4. "Where does your traffic come from?" (multi-select: Paid ads / Organic search / Social media / Email / Direct)
- Submit triggers the audit pipeline

### F2: Audit Pipeline
- Multi-step workflow via Inngest
- Screenshot capture (desktop + mobile) via Browserless.io
- Page scraping via Cheerio
- Dual AI analysis (GPT-4o vision + Claude text)
- Structured JSON output with scores per category

### F3: Results Dashboard
- Overall score (0-100) in circular gauge with letter grade
- 10 category score cards in a grid
- Expandable sections per category with individual issues
- Each issue: severity badge + roast-style feedback + specific fix recommendation
- Screenshot viewer with annotation pins (numbered markers on the actual screenshot)

### F4: Loading Experience
- Multi-phase animation showing audit progress
- Real-time status updates via Supabase
- Phase labels: "Capturing your site..." -> "Analyzing design..." -> "Reviewing copy..." -> "Generating your roast..."
- Skeleton cards that fill in as results arrive

### F5: Auth + Free Tier
- Supabase Auth with Google OAuth + email magic link
- Free tier: 3 audits per month
- No auth required for first audit (capture email after showing results for upsell)

### F6: Payment Integration
- Lemon Squeezy checkout for Pro plan ($19/mo)
- Webhook handler for subscription lifecycle events
- Usage tracking per billing period

## Post-MVP Features (Week 3+)

### F7: Share System
- Auto-generated OG social card per audit (1200x630px)
- Public audit URLs (e.g., `/audit/[id]`)
- Pre-filled share buttons for Twitter/LinkedIn
- Copy-to-clipboard for audit URL

### F8: PDF Export
- Professional audit report PDF
- Cover page with score + URL + date
- Category breakdowns with issues and fixes
- White-label option for Pro users (custom logo)

### F9: Re-Audit & Progress Tracking
- "Re-audit" button on any previous audit
- Score timeline chart showing improvement over time
- Email notification: "Your score changed from 73 to 81!"

### F10: Competitor Comparison
- Enter your URL + competitor URL
- Side-by-side score breakdown
- "You beat [competitor] in 3/5 categories"

### F11: Public Roast Feed
- Opt-in gallery of public audits
- Browsable by score range, industry, date
- Serves as social proof and inspiration

### F12: Embeddable Badge
- "Scored [X] on [Tool]" badge that sites can embed
- Links back to full audit results
- Free advertising for the tool

---

# 7. AUDIT FRAMEWORK & SCORING SYSTEM

## 10 Audit Categories with Weights

Based on synthesis of CRO research from CXL, Unbounce, Conversion Rate Experts, HubSpot, and the LIFT Model:

| # | Category | Weight (out of 100) | Rationale |
|---|----------|-------------------|-----------|
| 1 | **Copy & Messaging** | 20 | CXL: "Copy is the #1 conversion driver"; 109% CR difference from reading level alone |
| 2 | **CTA Effectiveness** | 15 | 202-304% improvement potential from CTA changes |
| 3 | **Trust Signals & Social Proof** | 15 | Up to 270% CR improvement; 82% of consumers rely on ratings |
| 4 | **Above-the-Fold / Hero Section** | 12 | Users decide in 2-3 seconds; first impression is decisive |
| 5 | **Conversion Optimization Patterns** | 10 | Form optimization alone = 160% improvement |
| 6 | **Page Speed & Performance** | 8 | 7-10% impact per 100ms; table stakes |
| 7 | **Visual Hierarchy & Design** | 8 | Supports all other elements; indirect but critical |
| 8 | **Mobile Responsiveness** | 5 | 82.9% of traffic; often binary (works or doesn't) |
| 9 | **SEO Fundamentals** | 4 | Traffic acquisition; less relevant if page is ad-driven |
| 10 | **Accessibility** | 3 | Legal/ethical importance; market expansion |

**Total: 100 points**

## Score Interpretation

| Score | Grade | Label | Color |
|-------|-------|-------|-------|
| 90-100 | A | Excellent | Green (#0CCE6B) |
| 75-89 | B | Good | Green (#18B663) |
| 60-74 | C | Needs Work | Orange (#FFA400) |
| 40-59 | D | Poor | Red (#FF4E42) |
| 0-39 | F | Critical | Red (#CC0000) |

## Specific Checks Per Category

### Category 1: Copy & Messaging (20 points)

| Check | What to Evaluate | Scoring Impact |
|-------|-----------------|----------------|
| Headline clarity | Can a visitor understand the offer in < 5 seconds? | High |
| Value proposition present | Clear statement of what visitor gets, why it matters, why here | High |
| Headline length | Optimal: ~6 words, under 10 words, < 70 characters | Medium |
| Reading level | Target: 5th-7th grade (5.3% vs 11.1% CR difference) | High |
| Copy conciseness | Reducing by 50% can increase CR by 30% | Medium |
| Benefit vs feature focus | Does copy focus on outcomes or specifications? | Medium |
| Message match | Does page copy match the traffic source promise? | High |
| Tone consistency | Consistent throughout? Matches target audience? | Low |
| Specificity | Claims backed with numbers, timeframes, results? | Medium |

### Category 2: CTA Effectiveness (15 points)

| Check | What to Evaluate | Scoring Impact |
|-------|-----------------|----------------|
| CTA word count | 4 words or fewer, action verbs | Medium |
| Button format | Is the CTA a button, not a link? | Medium |
| CTA copy specificity | "Get My Free Report" >> "Submit" | High |
| Color contrast | Strong contrast with page background | Medium |
| CTA quantity | Multiple okay if same destination; multiple goals = confusion | Medium |
| Placement | Above fold; repeated after key sections | High |
| Surrounding whitespace | Visually isolated and prominent | Low |
| Micro-copy | Reassurance text near CTA ("No credit card required") | Medium |
| Social proof near CTA | Adding near CTA = 68% CR increase | Medium |

### Category 3: Trust Signals & Social Proof (15 points)

| Check | What to Evaluate | Scoring Impact |
|-------|-----------------|----------------|
| Testimonials present | Minimum 3; 5+ = 4x purchase likelihood | High |
| Testimonial specificity | Real names, photos, companies, specific results? | High |
| Client/partner logos | Recognizable brands displayed? Near top? | Medium |
| Star ratings | 4.0-4.7 stars optimal (too perfect = suspicious) | Medium |
| Security badges | SSL, payment security where relevant | Low |
| Case studies/results | Quantified outcomes? | Medium |
| User count / usage stats | "Join 50,000+ companies" | Medium |
| Risk reversal | Money-back guarantee, free trial mentioned? | High |

### Category 4: Above-the-Fold / Hero Section (12 points)

| Check | What to Evaluate | Scoring Impact |
|-------|-----------------|----------------|
| Key elements visible | Headline, value prop, CTA visible without scrolling | High |
| Eye-flow alignment | Z-pattern (simple) or F-pattern (content-heavy) | Medium |
| Hero image relevance | Relevant, high-quality image supporting message | Medium |
| Navigation minimal | Nav removed or minimal on landing page (1:1 attention ratio) | Medium |
| CTA above the fold | At least one CTA visible without scrolling | High |
| Whitespace | Sufficient breathing room, not cramped | Low |

### Category 5: Conversion Optimization (10 points)

| Check | What to Evaluate | Scoring Impact |
|-------|-----------------|----------------|
| Form field count | 3-4 optimal for top-of-funnel | High |
| Form field types | Avoid age, street address, phone unless necessary | Medium |
| Submit button text | Custom text always beats generic "Submit" | Medium |
| Single goal | Is there only ONE thing to do? (Attention Ratio) | High |
| Urgency elements | Genuine scarcity or time limits? | Medium |
| Offer clarity | Crystal clear what visitor gets and how? | High |

### Category 6: Page Speed & Performance (8 points)

| Check | What to Evaluate | Target |
|-------|-----------------|--------|
| LCP | Largest Contentful Paint | < 2.5s |
| INP | Interaction to Next Paint | < 200ms |
| CLS | Cumulative Layout Shift | < 0.1 |
| Image optimization | Compressed, modern formats, proper sizing | Yes |
| Total page weight | Minimized assets | Reasonable |

### Category 7: Visual Hierarchy & Design (8 points)

| Check | What to Evaluate |
|-------|-----------------|
| Size hierarchy | Largest elements = most important |
| Color contrast | Meets WCAG AA (4.5:1 normal text, 3:1 large) |
| Font choices | Max 2-3 fonts; sans-serif body; min 16px |
| Whitespace | Sufficient padding between sections |
| Image quality | No pixelated or irrelevant stock photos |
| Consistent visual language | Colors, icons, imagery cohesive |

### Category 8: Mobile Responsiveness (5 points)

| Check | What to Evaluate |
|-------|-----------------|
| Responsive design | Adapts properly to mobile viewport |
| Touch targets | Minimum 44x44px buttons |
| Text readability | Font scales appropriately on mobile |
| No horizontal scroll | Fits within mobile viewport |
| CTA visible on mobile | Primary CTA accessible without excessive scroll |

### Category 9: SEO Fundamentals (4 points)

| Check | What to Evaluate |
|-------|-----------------|
| Title tag | Present, unique, 50-60 chars, keyword front-loaded |
| Meta description | Present, 150-160 chars, compelling |
| H1 tag | Exactly one, contains primary keyword |
| Heading hierarchy | H1 > H2 > H3 in logical order |
| Image alt text | All images have descriptive alt attributes |
| Open Graph / social meta | OG title, description, image present |

### Category 10: Accessibility (3 points)

| Check | What to Evaluate |
|-------|-----------------|
| Color contrast | 4.5:1 for normal text (WCAG AA) |
| Alt text | Meaningful images have alt text |
| Keyboard navigation | Interactive elements keyboard-reachable |
| Form labels | All inputs have associated labels |
| Heading structure | Logical hierarchy for screen readers |

---

# 8. UI/UX DESIGN SYSTEM

## Theme: Dark Mode First

Dark mode is now the default for developer/founder tools (Linear, Raycast, Vercel, Resend all ship dark first). Build dark mode as primary, light mode as option.

## Color Palette

### Dark Mode (Primary)
```
Background:         #000000 to #0A0A0B
Surface/Card:       #111111 to #141414
Surface Elevated:   #1A1A1A to #1E1E1E
Border:             rgba(255, 255, 255, 0.08) to rgba(255, 255, 255, 0.12)
Primary Text:       #EDEDED to #FFFFFF
Secondary Text:     #888888 to #A1A1A1
Muted Text:         #555555 to #666666
```

### Score Colors
```
Excellent (90-100): #0CCE6B (green)
Good (75-89):       #18B663 (green)
Needs Work (60-74): #FFA400 (orange)
Poor (40-59):       #FF4E42 (red)
Critical (0-39):    #CC0000 (dark red)
```

### Severity Colors
```
Critical Issue:     #FF4E42 (red)
Warning:            #FFA400 (orange)
Info:               #3B82F6 (blue)
Passed:             #0CCE6B (green)
```

### Accent Color
Choose ONE strong accent color for CTAs, links, and interactive elements. Recommended: a vibrant purple (#8B5CF6) or electric blue (#3B82F6) -- both work well on dark backgrounds and feel premium.

### Glassmorphism (for Cards and Panels)
```
Card background:    rgba(255, 255, 255, 0.05)
Backdrop filter:    blur(16px)
Border:             1px solid rgba(255, 255, 255, 0.08)
Border radius:      12-16px
Box shadow:         0 4px 30px rgba(0, 0, 0, 0.1)
```

Use glassmorphism for score cards, category cards, and detail panels. NOT for every element.

### Ambient Gradient Background
Subtle, blurred gradient orbs floating behind the UI (deep purple, neon blue, or hot pink). These are background atmosphere, never on UI elements directly. The gradient should be visible but not distracting -- aim for 5-10% opacity.

## Typography

### Font Stack
- **Headings**: Geist Sans (Vercel) or Inter Display -- 600-700 weight, tracking -0.02em to -0.04em
- **Body**: Geist Sans or Inter -- 400 weight, 16px base, 1.5 line-height
- **Scores/Numbers**: Geist Mono or tabular-nums -- 700-800 weight (monospace makes scores feel precise)
- **Labels/Micro-copy**: 12-13px, 500 weight, uppercase, tracking +0.05em

### Hierarchy
- H1 (Page title): 36-48px, 700 weight
- H2 (Section title): 24-30px, 600 weight
- H3 (Card title): 18-20px, 600 weight
- Body: 16px, 400 weight
- Small: 13-14px, 400 weight
- Micro: 11-12px, 500 weight, uppercase

## Animation Patterns

### Score Count-Up
- Number animates from 0 to final value over 1.5-2 seconds
- Easing: ease-out (fast start, slow finish)
- Circular gauge stroke animates in sync
- Color transitions as score crosses thresholds

### Card Reveal
- Staggered fade-in + slight upward translation (translateY(20px) -> 0)
- 100-150ms stagger between each category card
- Intersection Observer triggers on scroll into viewport

### Loading States
- Skeleton screens with pulse animation during audit
- Step indicator showing current phase
- Cycling text: "Capturing your site..." etc.

### Micro-interactions
- Category cards: subtle scale on hover (1.0 -> 1.02)
- Score circle: expand to show detail on hover
- Issue severity icons: subtle pulse for critical items
- Share button: satisfying press/success animation

---

# 9. VISUAL COMPONENTS SPECIFICATION

## Component 1: URL Input Bar

**Placement**: Centered in hero section, the singular focus above the fold

**Anatomy**:
- Container: 52px height, 560px width (desktop), full-width (mobile)
- Left icon: globe icon, 18px, muted gray
- Input field: placeholder "https://yoursite.com" in muted gray
- Right side: CTA button "Roast My Site" in accent color
- Border: 1px solid rgba(255,255,255,0.1)
- Border-radius: 12px (or pill shape)
- Focus state: accent color ring/glow

**States**: Default, Focus, Loading (spinner replaces button text), Error (red border + validation message)

## Component 2: Context Questionnaire

**Placement**: Appears after URL submission, before audit starts

**Anatomy**:
- Modal or inline expansion below URL input
- 3-5 questions in a clean, compact form
- Progress indicator (1 of 4, 2 of 4...)
- "Skip" option (but encourage completion: "Better context = better roast")
- Submit button: "Start the Roast"
- Estimated time: "Results in ~30 seconds"

## Component 3: Loading / Audit Progress

**Placement**: Replaces the input area while audit runs

**Anatomy**:
- Centered progress area with:
  - Circular progress indicator OR horizontal step indicator
  - Current step label: "Capturing your site..." / "Analyzing design..." / "Reviewing copy..." / "Generating your roast..."
  - Estimated time remaining
  - Below: skeleton cards in the layout where results will appear
  - Optional: live screenshot preview showing the captured page

**Duration**: 15-45 seconds typical

## Component 4: Overall Score Display (Hero Score)

**Placement**: Top of results page, above the fold

**Anatomy**:
- Large circular gauge: 140-160px diameter
- SVG stroke animation (draws clockwise from 0 to score)
- Score number centered inside: 48px, bold, monospace
- Letter grade displayed adjacent: 32px, bold
- Color matches score range (green/orange/red)
- Below: tested URL + audit date + "Share" button
- The share button is immediately visible next to the score

## Component 5: Category Score Grid

**Placement**: Directly below hero score, visible on first scroll

**Anatomy**:
- 2-column grid on desktop (5 rows), 1-column on mobile
- Each card:
  - Glassmorphic surface
  - Category icon (monochrome line icon) + category name
  - Mini circular gauge or numeric score
  - 1-line status: "3 critical issues" or "All checks passed"
  - Left accent bar colored by severity
  - Hover: subtle lift + shadow increase
  - Click: scrolls to expanded category section

## Component 6: Category Detail Section (Expandable)

**Placement**: Below the score grid, expandable accordion

**Anatomy**:
- Header: category name + score + expand/collapse chevron
- Default: worst-scoring category open, rest collapsed
- Issue list within:
  - Severity badge (colored pill: "Critical", "Warning", "Info", "Passed")
  - Issue title (bold)
  - Roast-style feedback paragraph
  - Expandable: "How to fix" section with specific recommendation
  - Optional: code snippet for technical fixes
- Footer: "X of Y checks passed" summary bar

## Component 7: Screenshot Annotation Viewer

**Placement**: Dedicated section or sidebar alongside issue details

**Anatomy**:
- Base layer: full-page screenshot of audited site (scrollable)
- Overlay: numbered circle markers pinned to specific coordinates
- Markers color-coded by severity (red/orange/blue/green)
- Click a marker: popover with issue title + brief description
- Spotlight effect: when issue selected, dim surroundings, highlight relevant area
- Toggle: "Show/Hide Annotations" switch
- Zoom controls: pinch-to-zoom (mobile), scroll-zoom (desktop)

## Component 8: Issue Card (Individual Finding)

**Anatomy**:
- Severity badge (top-left): colored pill with text ("Critical", "Warning", etc.)
- Issue title: bold, 16-18px
- Roast text: the entertaining observation (italic or distinct style)
- Impact indicator: tags showing what this affects (SEO, Speed, Conversion)
- Expandable "How to Fix" section:
  - Step-by-step recommendation
  - Before/after example (if applicable)
  - Estimated score impact: "+X points if fixed"
- Divider between issues

## Component 9: Share Card / OG Image

**Dimensions**: 1200x630px

**Layout**:
- Left side: large circular score gauge with letter grade
- Right side: tested URL, date, tool branding
- Background: dark with subtle gradient
- Score is legible even at thumbnail size (400x200px)
- Tool logo: present but not dominant (bottom-right corner)

**Generation**: Server-side via @vercel/og (Satori) for each audit

## Component 10: PDF Report

**Layout**:
- Cover page: tool logo, audit date, URL, overall score (large, centered)
- Executive summary: overall score, top 3 issues, top 3 strengths
- Category sections: each gets a page with score, issues, recommendations
- Adapted to light background for print readability
- Footer: page numbers, tool branding, audit URL
- A4/Letter page size, 1 inch margins

---

# 10. ROAST TONE & AI PROMPT GUIDELINES

## Tone Philosophy

The roast is the product's personality and core differentiator. It should be:
- **Savage but helpful**: every joke paired with a fix
- **Specific, not generic**: reference exact elements on the page
- **Page-focused, not person-focused**: roast the decisions, not the creator
- **Audience-aware**: use the language of founders, marketers, and builders

## Three Tone Levels (User-Selectable or Default to "Sarcastic")

### Savage
Maximum humor, direct callouts, borderline mean but always constructive.
- "Your hero section looks like it was designed by a committee that has never met."
- "I've seen more compelling CTAs on a 404 page."

### Sarcastic (Default)
Dry wit, ironic observations, raised eyebrows.
- "Oh, I see you went with the 'make them scroll for 10 minutes to find the price' strategy. Bold."
- "Your CTA says 'Submit.' Nothing says 'exciting opportunity' like paperwork language."

### Friendly
Warm but honest, encouraging with gentle corrections.
- "You've got a great product -- let's make sure your landing page does it justice."
- "Your copy is solid but could hit harder. Here's how."

## AI Prompt Structure Guidelines

The system prompt for the roast AI should include:

1. **Role**: "You are a brutally honest landing page conversion expert who delivers feedback in an entertaining 'roast' format."

2. **Context injection**: Insert the user's answers to context questions (business, audience, goal, traffic source).

3. **Scoring rubric**: Include the full 10-category scoring framework with weights.

4. **Output schema**: Enforce structured JSON output with:
   - `overall_score` (0-100)
   - `letter_grade` (A-F)
   - `categories` (array of 10 categories, each with score, issues array, and positive notes)
   - `roast_summary` (2-3 sentence overall roast)
   - `top_3_fixes` (prioritized action items)
   - Each issue: `severity`, `title`, `roast_text`, `fix_recommendation`, `score_impact`

5. **Format rules**:
   - Always pair the roast with the fix
   - Use specific page elements in the roast (reference the actual headline, CTA text, etc.)
   - Include analogies and real-life comparisons
   - Never insult the creator personally
   - End each category with something positive if applicable

6. **Temperature**: 0.3-0.5 (enough creativity for humor, enough consistency for scoring)

## Roast Format Patterns

The AI should use these proven patterns:

- **The Callout + Fix**: "[Savage observation]. Here's what to do instead: [specific fix]."
- **The Comparison**: "Your page has [X] links and [1] CTA. That's like opening a restaurant with 20 exits and 1 table."
- **The Visitor Inner Monologue**: "I've been scrolling for 45 seconds and I still don't know what you sell. I'm leaving."
- **The Priority Hit List**: "If you fix only 3 things, fix THESE. Everything else is rearranging deck chairs."

---

# 11. VIRAL MECHANICS & SHARE SYSTEM

## The Viral Loop

```
1. User enters URL (low friction -- just a URL)
     |
2. Audit runs (suspenseful loading animation)
     |
3. Results appear with prominent, colorful score
     |
4. "Share Your Score" button immediately visible next to score
     |
5. User shares on Twitter/LinkedIn with pre-filled text + unique audit URL
     |
6. Followers see the social card (OG image) with score in their feed
     |
7. Followers click through to full results on public audit page
     |
8. Public audit page has CTA: "Roast YOUR landing page" -> back to step 1
```

## Share Mechanics

### Auto-Generated OG Image (Critical)
- 1200x630px, dynamically rendered per audit via @vercel/og
- Shows: overall score (large, colored), letter grade, tested URL, tool branding
- Must be legible at 400x200px (Twitter card thumbnail size)

### Pre-Filled Share Text
- **Twitter/X**: "My landing page scored [SCORE]/100 on [Tool Name]! [emoji based on score] Check yours: [AUDIT_URL]"
- **LinkedIn**: "Just got my landing page audited -- scored [SCORE]/100. Here's what I learned about improving conversions: [AUDIT_URL]"
- Implementation: Twitter intent URL + LinkedIn share URL + copy-to-clipboard fallback

### Public Audit URLs
- Every audit gets a unique permalink: `yourtool.com/audit/[unique-id]`
- Public by default (user can toggle private)
- The public page renders full results + has its own "Roast YOUR site" CTA
- Page has OG meta tags pointing to the generated social card

### Embeddable Badge (Post-MVP)
- "Scored [X] on [Tool]" badge for embedding on websites
- Links back to full audit results
- Single line of embed code
- Free advertising: every embedded badge = a backlink + brand impression

### Public Roast Feed (Post-MVP)
- Browsable gallery of opt-in public roasts
- Filterable by score range, industry
- Creates social proof and browsable content

## Content Marketing Tied to Virality

- "We roasted the top 50 Indie Hackers landing pages. Here's what we found." (viral thread)
- "The 10 most common landing page mistakes we see in 1,000 roasts" (blog post)
- Weekly "Landing Page of the Week" roast (Twitter series)
- "Famous landing page roasts" (Stripe, Linear, etc. for engagement)

---

# 12. PRICING & MONETIZATION

## Pricing Tiers

| Tier | Price | Includes |
|------|-------|----------|
| **Free** | $0 | 3 audits/month, basic scores + roast, watermarked results |
| **Pro** | $19/month | Unlimited audits, full detailed breakdown, PDF export, re-audit tracking, no watermark, competitor comparison |
| **Agency** | $79/month | Everything in Pro + white-label PDF reports (custom branding), bulk auditing, team seats, API access, embeddable audit widget |

## Free Tier Strategy

The free tier exists for virality, not revenue:
- First audit does NOT require signup (capture email after showing results)
- Results are public by default on free tier (drives SEO + backlinks)
- Watermark on results: "Audited by [Tool Name]" with link
- Limited to top-level scores + roast summary. Detailed fixes behind paywall.
- Free audits count toward the "X,000 sites audited" social proof counter

## Upgrade Triggers
- "Unlock detailed fix recommendations" (gated behind Pro)
- "Track your progress over time" (re-audit feature = Pro)
- "Download PDF report" (Pro)
- "Compare with competitor" (Pro)
- "Remove watermark" (Pro)

## Payment Platform
- Lemon Squeezy at launch (merchant of record, handles taxes)
- Annual plan option at 2 months free ($190/year for Pro, $790/year for Agency)
- Switch to Stripe at $5-10K MRR when fee delta matters

---

# 13. BUILD SEQUENCE (3-WEEK PLAN)

## Week 1: Core MVP

| Day | Tasks |
|-----|-------|
| Day 1 | Next.js project setup, Tailwind + shadcn/ui config, project structure, Supabase project creation |
| Day 2 | Supabase Auth integration (Google OAuth + magic link), basic layout shell (nav, sidebar, main area) |
| Day 3 | URL input component, context questionnaire form, form validation |
| Day 4 | Inngest setup, audit pipeline Step 1-3 (validate URL, Browserless screenshot, Cheerio scrape) |
| Day 5 | AI integration: GPT-4o vision analysis (screenshot) + Claude content analysis (scraped text) |
| Day 6 | Structured scoring logic: combine AI outputs into unified 100-point score, store in Supabase |
| Day 7 | Results dashboard: overall score gauge, category score grid, basic issue list display |

## Week 2: Polish + Payments + Share

| Day | Tasks |
|-----|-------|
| Day 8 | Loading experience: multi-phase animation, Supabase real-time progress updates |
| Day 9 | Category detail sections: expandable accordions, issue cards with roast text + fix recommendations |
| Day 10 | Screenshot annotation viewer: numbered pins on screenshot, popover details |
| Day 11 | Lemon Squeezy integration: checkout flow, webhook handler, subscription status, free tier enforcement |
| Day 12 | OG image generation via @vercel/og, public audit URLs, share buttons (Twitter, LinkedIn, copy) |
| Day 13 | Email notifications via Resend: audit complete, welcome sequence, upgrade prompts |
| Day 14 | Free tier rate limiting via Inngest, usage tracking, upgrade gates on premium features |

## Week 3: Launch Prep

| Day | Tasks |
|-----|-------|
| Day 15 | Landing page for the tool itself (hero with URL input, features, pricing, social proof, FAQ) |
| Day 16 | Sentry error tracking + PostHog analytics integration, performance optimization |
| Day 17 | Mobile responsiveness pass across all pages, edge case handling (invalid URLs, timeouts, errors) |
| Day 18 | PDF export (basic version), re-audit button, audit history page |
| Day 19 | End-to-end testing, prompt tuning (run 20-30 test audits, refine scoring and roast quality) |
| Day 20 | Product Hunt assets, social media launch content, launch day plan |
| Day 21 | Ship it |

---

# 14. COST PROJECTIONS

## At Launch (0-100 Users)

| Service | Monthly Cost |
|---------|-------------|
| Vercel (Hobby) | $0 |
| Supabase (Free) | $0 |
| Browserless.io (Free, 1K sessions) | $0 |
| Claude API (~100 audits) | ~$5 |
| GPT-4o API (~100 audits) | ~$3 |
| Inngest (Free, 25K runs) | $0 |
| Resend (Free, 3K emails) | $0 |
| Lemon Squeezy | 5% per transaction |
| Sentry (Free) | $0 |
| PostHog (Free) | $0 |
| **Total** | **~$8/month** |

## At 1,000 Active Users (~3K Audits/Month)

| Service | Monthly Cost |
|---------|-------------|
| Vercel (Pro) | $20 |
| Supabase (Pro) | $25 |
| Browserless.io (Starter) | $50 |
| Claude API | ~$75 |
| GPT-4o API | ~$50 |
| Inngest (Free/Pro) | $0-25 |
| Resend (Pro) | $20 |
| Lemon Squeezy | 5% per transaction |
| Sentry/PostHog | $0-29 |
| **Total** | **~$240-295/month** |

## Revenue Math at 1K Users

- 5% conversion to Pro ($19/mo): 50 users x $19 = **$950/month revenue**
- Costs: ~$270 + ~$48 Lemon Squeezy fees = ~$318/month
- **Net margin: ~$632/month (66%)**

## AI Cost Per Audit

- Claude Sonnet 4.5: ~$0.02-0.03 per audit
- GPT-4o: ~$0.01-0.02 per audit
- **Total: ~$0.03-0.05 per audit**

At $19/month and an average of 10 audits/user/month, AI cost per paid user is ~$0.30-0.50/month. Excellent unit economics.

---

# 15. RISKS & MITIGATIONS

| Risk | Impact | Mitigation |
|------|--------|------------|
| **AI produces inconsistent scores** | Users lose trust | Detailed scoring rubric in system prompt; temperature 0.3; structured output schema; run same URL 5x and check variance during development |
| **Browserless.io goes down** | Users can't submit audits | Implement fallback to ScreenshotOne API; show graceful error with "retry" button |
| **AI costs spike** | Margins erode | Inngest concurrency limits; cache results for same URL (1-hour TTL); cap free tier to 3/month |
| **CrazyEgg problem repeats (generic advice)** | Product is perceived as low quality | Context questionnaire is mandatory; AI prompt includes user's business/audience; test against human expert feedback |
| **Screenshot quality varies** | Bad visual analysis | Capture desktop + mobile; wait for page full load; dismiss cookie banners programmatically; Browserless handles most of this |
| **Vercel function timeouts** | Pipeline fails | Inngest handles async execution independent of Vercel timeout limits |
| **Crowded market** | Hard to differentiate | Context-aware analysis + roast tone + viral share cards = triple differentiator |
| **Free users never convert** | No revenue | Gate detailed fixes behind Pro; show "score improved by +X" for re-audits (Pro only); PDF export = Pro |

---

# 16. MARKETING LAUNCH PLAYBOOK

## Pre-Launch (During Build, Weeks 1-2)

1. Create Twitter/X account for the product
2. Post daily build-in-public updates with screenshots (#buildinpublic)
3. Roast 5-10 famous landing pages manually and post as threads (builds audience + demonstrates value)
4. Landing page with email capture: "Be first to get your landing page roasted"
5. DM 20-30 founders who recently launched and offer free early access
6. Post "building in public" updates on Indie Hackers

## Launch Day (Tuesday-Thursday, 12:01 AM PT)

1. Product Hunt submission with compelling tagline + screenshots + demo video
2. Twitter launch thread: "I built an AI that roasts your landing page. Here's what it found on mine:" [screenshot of own roast]
3. Reddit posts: r/SideProject, r/Entrepreneur, r/SaaS, r/webdev
4. Hacker News: Show HN
5. Indie Hackers launch post
6. Email blast to waitlist: "It's live + your free roast is waiting"
7. Personal outreach to 10 people who pre-committed

## Post-Launch (Ongoing)

1. **Weekly content**: Roast a famous/popular landing page publicly on Twitter
2. **Blog posts**: "What we learned roasting 1,000 landing pages" type content
3. **SEO**: Public audit pages become programmatic SEO (e.g., /audit/stripe.com ranks for "stripe landing page review")
4. **YouTube**: 60-second demo videos, before/after case studies
5. **Partnerships**: Cross-promote with landing page builders (Framer, Webflow communities)
6. **Community engagement**: Reply to "just launched" posts with "want a free roast?"

## Key Marketing Channels (Ranked)

| Rank | Channel | Why | Effort |
|------|---------|-----|--------|
| 1 | Twitter/X | Organic reach, founders live here, share-friendly format | Daily |
| 2 | Product Hunt | Launch spike + social proof + backlinks | One-time |
| 3 | Indie Hackers | 23.1% conversion per engaged post | Regular |
| 4 | SEO (programmatic) | Public audit pages rank for brand + review keywords | Automatic |
| 5 | YouTube Shorts | Demo format perfect for 60-second roast previews | Weekly |
| 6 | Reddit / HN | Massive spikes, requires non-promotional approach | Occasional |
| 7 | Newsletter | Owned distribution, weekly "best roasts" roundup | Weekly |

---

# 17. BENCHMARK DATA REFERENCE

## Conversion Rate Benchmarks

| Metric | Value |
|--------|-------|
| Cross-industry median CR | 6.6% |
| Top performers | 15-20%+ |
| Email traffic CR | ~15% (highest) |
| Desktop CR | ~4.8% |
| Mobile CR | ~2.9% |
| SaaS CR | 3.8% |

## Copy & CTA Benchmarks

| Metric | Target |
|--------|--------|
| Headline word count | ~6 words, under 10 |
| Headline characters | < 70 |
| CTA word count | 4 or fewer |
| Optimal reading level | 5th-7th grade (Flesch-Kincaid) |
| Copy reduction impact | -50% copy = +30% CR |

## Page Speed Benchmarks (Core Web Vitals)

| Metric | Good | Needs Work | Poor |
|--------|------|-----------|------|
| LCP | < 2.5s | 2.5-4.0s | > 4.0s |
| INP | < 200ms | 200-500ms | > 500ms |
| CLS | < 0.1 | 0.1-0.25 | > 0.25 |
| FCP | < 1.8s | 1.8-3.0s | > 3.0s |

## Trust Signal Benchmarks

| Metric | Value |
|--------|-------|
| Reviews needed for 4x purchase likelihood | 5+ |
| Optimal star rating | 4.0-4.7 (too perfect = suspicious) |
| Social proof near CTA impact | +68% CR |
| Video testimonial vs text | +80% CR |

## Mobile Benchmarks

| Metric | Value |
|--------|-------|
| Mobile share of landing page traffic | 82.9% |
| Mobile-optimized vs not | +100% CR |
| Abandon at > 3s load | 53% |
| Minimum touch target | 44x44px |

## Form Benchmarks

| Metric | Value |
|--------|-------|
| Optimal field count | 3-4 |
| Short vs long form | +160% CR |
| Personalized CTA impact | +202% |
| Worst button text | "Submit" |

## Design Benchmarks

| Metric | Standard |
|--------|---------|
| Minimum body font | 16px |
| Line height | 1.5x font size |
| Color contrast (WCAG AA normal) | 4.5:1 |
| Color contrast (WCAG AA large) | 3:1 |
| Max fonts per page | 2-3 |

---

# 18. SOURCES

## Competitive Landscape
- [Roastd.io](https://www.roastd.io/)
- [PageRoast.io](https://pageroast.io)
- [Roast The Website](https://roastthewebsite.com/)
- [Roast My Web](https://www.roastmyweb.com/)
- [FixRoast](https://fixroast.com)
- [Flawless](https://flawless.is/)
- [FixMyLanding](https://fixmyland.ing/)
- [PageAudit](https://pageaudit.app/)
- [BugSmash Roast My Website](https://bugsmash.io/roast-my-website/)
- [WebsiteAuditAI](https://websiteauditai.com/)
- [HubSpot Website Grader](https://website.grader.com/)
- [Google PageSpeed Insights](https://developers.google.com/speed/docs/insights/v5/about)
- [SEOptimer](https://www.seoptimer.com/)
- [SiteGuru](https://www.siteguru.co/)
- [Unbounce Smart Traffic](https://unbounce.com/product/smart-traffic/)
- [Roast My Landing Page (Oliver Meakings)](https://www.roastmylandingpage.com/)
- [Roast My Pricing Page](https://www.roastmypricingpage.com/)
- [CrazyEgg AI Landing Page Analyzers Study](https://www.crazyegg.com/blog/ai-landing-page-analyzers/)
- [HubSpot Website Grader Case Study](https://outgrow.co/blog/hubspot-website-grader-case-study)
- [Wordware Twitter Roast Viral Analysis](https://blog.wordware.ai/twitter-roast-ai-with-llm-orchestration)

## Tech Stack
- [Browserless.io API](https://docs.browserless.io/)
- [Inngest Documentation](https://www.inngest.com/docs/)
- [Supabase Documentation](https://supabase.com/docs)
- [Lemon Squeezy Documentation](https://docs.lemonsqueezy.com/)
- [Resend Documentation](https://resend.com/docs)
- [shadcn/ui](https://ui.shadcn.com/)
- [@vercel/og Documentation](https://vercel.com/docs/functions/og-image-generation)
- [Claude API](https://platform.claude.com/docs/)
- [OpenAI GPT-4o API](https://platform.openai.com/docs/)

## CRO Frameworks & Research
- [Unbounce: 49-Point Landing Page Checklist](https://unbounce.com/landing-pages/checklist/)
- [CXL: Landing Page Optimization](https://cxl.com/blog/landing-page-optimization/)
- [Conversion.com: The LIFT Model](https://conversion.com/blog/the-six-landing-page-conversion-rate-factors/)
- [Conversion Rate Experts: CRE Methodology](https://conversion-rate-experts.com/our-methodology/)
- [Invesp: The Conversion Framework](https://www.invespcro.com/blog/the-conversion-framework/)
- [First Page Sage: Landing Page Conversion Rates 2026](https://firstpagesage.com/seo-blog/landing-page-conversion-rates-by-industry/)
- [Landingi: Landing Page Statistics 2026](https://landingi.com/landing-page/statistics/)
- [HubSpot: Form Fields That Lower Conversions](https://blog.hubspot.com/blog/tabid/6307/bid/6746/which-types-of-form-fields-lower-landing-page-conversions.aspx)
- [VWO: Website Copy Readability](https://vwo.com/blog/website-copy-readability/)
- [Nostra.ai: Website Performance & Conversion Rate](https://www.nostra.ai/blogs-collection/website-performance-conversion-rate)

## UI/UX Design
- [Linear UI Redesign](https://linear.app/now/how-we-redesigned-the-linear-ui)
- [Vercel Design Guidelines](https://vercel.com/design/guidelines)
- [Vercel Geist Font](https://vercel.com/font)
- [Dark Glassmorphism 2026 Trend](https://medium.com/@developer_89726/dark-glassmorphism-the-aesthetic-that-will-define-ui-in-2026-93aa4153088f)
- [NNGroup: Skeleton Screens](https://www.nngroup.com/articles/skeleton-screens/)
- [WebAIM: WCAG 2 Checklist](https://webaim.org/standards/wcag/checklist)

---

# END OF DOCUMENT

This guide contains everything needed to produce a complete build plan. The agent team should use this to generate:
1. Architecture document with file/folder structure
2. Database schema
3. API route specifications
4. Component hierarchy and specs
5. AI prompt templates
6. Inngest function definitions
7. Deployment configuration
8. Testing plan
