# UI/UX Design Research: Web Audit, Scoring & "Roast" Tools

## Date: February 2026
## Purpose: Detailed visual design and UX pattern research for building a best-in-class website audit/roast tool

---

## 1. Score Display Patterns

### 1A. Circular Progress Indicators (The Google Standard)

**Google PageSpeed Insights / Lighthouse** established the dominant pattern:
- A large circular gauge (roughly 120-160px diameter) with an animated SVG stroke
- The score number sits centered inside the circle in bold, large type (32-48px)
- The circle stroke is color-coded: green (90-100), orange (50-89), red (0-49)
- On hover, the circle reveals segmented breakdown showing how each metric contributed points
- The circle animates on load -- the stroke draws clockwise from 0 to the final score over ~1.5 seconds
- Multiple circles displayed side-by-side for categories (Performance, Accessibility, Best Practices, SEO)

**GTmetrix** uses a similar approach:
- Letter grade (A-F) displayed prominently alongside the percentage score
- Combines the letter grade with a colored circular badge
- "Speed Visualization" timeline shown below the score, giving a visual waterfall of loading stages

**Semrush Site Audit** uses a "Site Health Score":
- Displayed as a percentage (0-100%) in a circular gauge
- Takes into account errors and warnings relative to total checks performed
- Accompanied by a page-health breakdown pie chart (healthy / issues / broken / redirects / blocked)

**Why circles dominate:** Circular gauges create an immediate emotional response. The filled-vs-unfilled arc is universally understood as progress. The animation of the stroke drawing creates a moment of suspense that keeps users engaged.

### 1B. Letter Grades (A, B, C, D, F)

**GTmetrix** uses both letter grades and numeric scores together -- the letter grade becomes the "headline" that is instantly scannable. Users typically share the letter grade on social media rather than the numeric score because it is more emotionally resonant.

**UX Scorecards** (as documented by Dscout and industry practice) commonly use A-F grading because it maps to a universal mental model from education. "A" means excellent, "C" is average, "F" is failing. This requires zero explanation.

**Best practice:** Pair the letter grade with a numeric score. The letter grade is the emotional hook; the number provides precision for those who want it.

### 1C. Numeric Scores (/100)

**HubSpot Website Grader** -- the original and one of the most successful:
- Overall score out of 100, displayed very large (60-80px font) at the top of results
- Broken into four sub-scores: Performance, Mobile Readiness, SEO, Security
- Each sub-category also scored out of 30 (Performance) or out of a category maximum
- Clean, simple numeric display without gauge ornamentation

**SEOptimer** uses a similar approach:
- Overall score plus individual category letter grades
- Categories include: On-Page SEO, Links, Usability, Performance, Social

**Nibbler** uses a 1-10 scale instead of /100, which is notably simpler but less granular.

### 1D. Color-Coded Systems

The three-tier traffic light system (red/yellow-orange/green) is universal across ALL major tools:
- **Green:** 90-100 (or A grade) -- "Good"
- **Orange/Yellow:** 50-89 (or B-C grade) -- "Needs Improvement"
- **Red:** 0-49 (or D-F grade) -- "Poor"

Specific hex values observed across tools:
- Green: #0CCE6B (PageSpeed), #18B663 (common SaaS green), #00C853 (Material Design)
- Orange: #FFA400 (PageSpeed), #FF9800 (Material Design warning)
- Red: #FF4E42 (PageSpeed), #FF1744 (Material Design error)

Some tools add a fourth tier (blue or purple for "excellent" / "perfect score") as a celebratory differentiator.

### 1E. Most Shared Format on Social Media

**Circular gauges with color coding win for social sharing.** The PageSpeed Insights four-circle layout (Performance, Accessibility, Best Practices, SEO all shown simultaneously) is the single most screenshotted and shared audit format on Twitter/X and LinkedIn. Reasons:

1. Visually distinctive -- the colored circles are recognizable even as a small thumbnail
2. Multiple scores create narrative ("I got all greens!" or "look at this terrible red")
3. The color creates emotional response without requiring reading
4. Compact enough to fit in a tweet image without cropping
5. The score number is legible even at small sizes

**Letter grades are second most shared** because they are dramatic and emotional. "My site got an F" is more shareable than "My site scored 23/100."

**Key insight for virality:** The ideal shareable format combines a large, colorful circular gauge with a clear letter grade or numeric score, the URL being tested, and branding. It should be legible at 400x200px (Twitter card size).

---

## 2. Results Page Layout

### 2A. Summary-First Architecture

Every successful audit tool follows the same information hierarchy:

**Layer 1 -- Hero Score (above the fold):**
- Overall score/grade prominently displayed
- The tested URL shown clearly
- Date/timestamp of the audit
- 1-click share button nearby
- HubSpot Website Grader, SEOptimer, and PageSpeed Insights all place this in the top 200px

**Layer 2 -- Category Breakdown (visible on first scroll):**
- 3-6 category cards arranged in a grid (usually 2x2 or 3x2)
- Each card shows: category name, category score/grade, color indicator, brief status line
- Common categories across tools:
  - Performance / Speed
  - SEO / Search Optimization
  - Mobile Readiness / Responsiveness
  - Security (HTTPS, headers)
  - Accessibility
  - Content Quality / Copy
  - Social / Meta Tags
  - Design / UX (less common, emerging in AI tools)

**Layer 3 -- Detailed Findings (scrollable or expandable):**
- Individual issues listed under each category
- Each issue formatted as: severity icon + issue title + brief explanation
- Expandable "Why this matters" and "How to fix this" sections per issue
- Priority ordering: critical errors first, then warnings, then passed checks

**Layer 4 -- Action Items / Next Steps (bottom of page):**
- Prioritized recommendations
- CTA to "Download Full Report" (PDF)
- CTA to fix issues (often leads to paid service or upgrade)
- Option to re-run the audit

### 2B. Category Sections -- Common Patterns

**HubSpot Website Grader categories:**
1. Performance (page size, page speed, number of requests)
2. Mobile Readiness (responsive design, viewport, tap targets)
3. SEO (page titles, meta descriptions, headings, sitemap)
4. Security (SSL, safe browsing, dependency security)

**SEOptimer categories:**
1. On-Page SEO (title tags, meta description, headings, keyword usage)
2. Links (backlinks, internal links)
3. Usability (mobile, page speed, readability)
4. Performance (load time, page size, server response)
5. Social (OG tags, social profiles)

**Semrush Site Audit categories:**
1. Crawlability
2. HTTPS Implementation
3. International SEO
4. Performance (Core Web Vitals)
5. Internal Linking
6. AI Search Readiness (new in 2025-2026)

**Emerging categories for AI-era audit tools (2025-2026):**
- AI Search Optimization (how your site appears in ChatGPT, Perplexity, etc.)
- LLM Readability (is your content structured for AI consumption)
- Trust Signals (social proof, reviews, testimonials presence)
- Conversion Copy Quality
- CTA Effectiveness
- Visual Design Quality (new with vision AI capabilities)

### 2C. Expandable Sections vs. Continuous Scroll

**Expandable accordion pattern** (used by PageSpeed Insights, SEOptimer):
- Categories collapsed by default, showing only the category score
- Click to expand and see individual issues
- Pro: Reduces cognitive overload; users can focus on what matters to them
- Pro: Page loads faster (less DOM rendering)
- Con: Hides information; users may miss important issues

**Continuous scroll with anchor navigation** (used by Semrush, Ahrefs):
- All sections visible in a long scrollable page
- Sticky sidebar or top navigation with jump-links to each category
- Pro: Full picture without interaction required
- Pro: Better for PDF export (what you see is what you get)
- Con: Can be overwhelming; harder to focus

**Best practice for a roast/audit tool:** Use a hybrid. Show the summary score and category cards in a fixed hero area. Below that, use expandable sections for detailed findings, defaulting the worst-scoring category to "open." This creates a natural reading flow: shock (score) -> overview (categories) -> deep dive (expanded worst category) -> exploration (user opens other categories).

### 2D. Screenshot with Annotations vs. Text-Only

**Text-only feedback** is the norm for traditional SEO audit tools (SEOptimer, Semrush, Ahrefs). They analyze code and metrics, not visual design.

**Screenshot-based feedback** is the emerging differentiator for "roast" tools:
- Roast My Landing Page (roastmylandingpage.com) uses video roasts -- a human records themselves reviewing the live site
- Roastd.io accepts screenshots and design files, not just live URLs
- Annotation overlay tools (BugHerd, Instacap, ScreenClip) pin feedback directly onto specific page sections
- MockFlow AnnotatePro specializes in adding arrows, callouts, text notes, and shapes to UI screenshots

**Annotation overlay pattern components:**
- Screenshot of the full page (or viewport) as the base layer
- Numbered pins/markers placed on specific areas
- Click a pin to reveal the feedback/issue
- Color-coded pins by severity (red for critical, yellow for warning, green for positive)
- Arrows and callout boxes connecting feedback to specific elements
- Spotlight/dim effect: highlight the area being discussed, dim the rest

**This is a major opportunity.** Most automated audit tools are text-only. Adding visual annotation (especially AI-powered, pointing at specific elements in the screenshot) would be a significant differentiator.

### 2E. Before/After Suggestions

**Before/after comparison sliders** are well-established UI components:
- Draggable divider reveals two overlapping images
- Used extensively in portfolio sites to show redesign work
- Key requirement: both images must be captured at identical dimensions and scroll positions
- On mobile: touch-friendly with larger drag handle
- Animation on load: handle moves slightly to demonstrate the interaction

**For audit tools, the before/after pattern applies to:**
- Current site vs. suggested improvements (mockup)
- Current score vs. projected score after fixes
- Mobile vs. desktop view comparison
- Competitor comparison (your site vs. competitor side-by-side)

**Implementation options:**
- React Compare Slider (zero dependencies, responsive)
- Framer's Before/After Slider component
- GoatSlider (lightweight web component)

---

## 3. Visual Theme Trends for Developer/Founder Tools (2025-2026)

### 3A. Dark Mode vs. Light Mode

**Dark mode is now the DEFAULT for developer-facing tools**, not an alternative. Key data points:

- Linear, Raycast, Vercel, and Resend all ship dark mode as the primary experience
- 2026 guides from Digital Silk indicate dark mode converts better, with dark interfaces feeling "premium, focused, and futuristic"
- Dark mode reduces eye strain in extended coding/working sessions
- OLED screens (increasingly common) save battery with dark UIs
- The 2025-2026 trend is designing dark and light modes simultaneously from the start, not bolting dark mode on afterward

**Recommendation:** Build dark mode first. Offer light mode as an option. The target audience (founders, developers, marketers using audit tools) overwhelmingly prefers dark mode in 2026.

### 3B. Color Palettes -- Reference Products

**Linear:**
- Dark theme base: near-black backgrounds (#0A0A0B or similar)
- Primary accent: desaturated blue (works on both dark and light backgrounds)
- Theme system uses only 3 variables: base color, accent color, and contrast
- Mostly monochrome with a single accent color
- Text: light gray on dark (#E5E5E5 range), dark gray on light
- Uses Inter Display for headings, Inter for body text

**Raycast:**
- Dark background with vibrant gradient overlays (purple -> pink -> blue)
- The gradient sits behind UI elements, creating depth
- Crisp, minimal typography
- High-impact visuals with motion cues
- Color scheme: deep purples, hot pinks, electric blues on charcoal/black

**Vercel:**
- Extremely minimal, almost monochrome
- Generous whitespace as a design element
- Geist font family (Sans + Mono) -- purpose-built for developer tools
- Swiss design inspiration: precision, clarity, functionality
- Seamless dark/light mode switching
- Black (#000) and white (#FFF) as primary, with very subtle gray hierarchy

**Resend:**
- Developer-first aesthetic with clean documentation style
- Minimal UI chrome, content-focused
- Professional but approachable -- not as stark as Vercel
- Strong focus on developer experience (setup speed, clear docs)

**Common palette pattern across all four:**
- Background: #000000 to #0A0A0B (dark) or #FFFFFF (light)
- Surface/Card: #111111 to #1A1A1A (dark) or #F5F5F5 (light)
- Border: #222222 to #2A2A2A (dark) or #E5E5E5 (light)
- Primary text: #EDEDED to #FFFFFF (dark) or #171717 (light)
- Secondary text: #888888 to #A1A1A1
- Accent: one strong color (blue, purple, or brand-specific)

### 3C. Typography Choices

**The dominant font stack for 2025-2026 developer tools:**

1. **Geist** (Vercel) -- purpose-built for dev tools, available on Google Fonts, SIL Open Font License. Inspired by Inter, Univers, and Swiss design. Includes Geist Sans, Geist Mono, and Geist Pixel variants.

2. **Inter** (Linear, widely adopted) -- still the most popular choice. Inter Display variant used for headings. Extremely legible at all sizes, large character set.

3. **SF Pro / SF Mono** (Apple ecosystem reference) -- influential but not directly usable on web without licensing.

4. **Monospace for code/data:** Geist Mono, JetBrains Mono, or Fira Code for any data, scores, or code-like content. Monospace fonts make numeric scores feel more "technical" and precise.

**Typography pattern:**
- Headings: 600-700 weight, tracking -0.02em to -0.04em (tight tracking is the trend)
- Body: 400 weight, 16px base, 1.5-1.6 line height
- Scores/Numbers: 700-800 weight, often in monospace or tabular-nums for alignment
- Micro-copy: 12-13px, 500 weight, uppercase tracking +0.05em for labels

### 3D. Glassmorphism, Gradients, or Flat Design?

**Dark Glassmorphism is the defining aesthetic of 2026:**

- Semi-transparent card surfaces (rgba background with 10-40% opacity)
- backdrop-filter: blur(10-20px) for the frosted glass effect
- Layered over vibrant, deep gradient backgrounds
- Subtle borders (1px solid rgba(255,255,255,0.1))
- Box shadows for depth

**CSS implementation pattern:**
```
background: rgba(255, 255, 255, 0.05);
backdrop-filter: blur(16px);
-webkit-backdrop-filter: blur(16px);
border: 1px solid rgba(255, 255, 255, 0.08);
border-radius: 12-16px;
box-shadow: 0 4px 30px rgba(0, 0, 0, 0.1);
```

**Gradient trends:**
- Ambient/mesh gradients, NOT harsh rainbow blends
- Deep purples, neon blues, hot pinks as ambient orbs floating behind UI
- "Soft glow" effect -- gradients are blurred and diffused, not sharp
- Gradients primarily used as background atmosphere, not on UI elements directly

**Flat design is dead for premium tools.** The trend has moved firmly toward layered, dimensional design with glass effects and subtle shadows. However, the glassmorphism is RESTRAINED -- it is used for cards and panels, not applied everywhere indiscriminately.

**Accessibility warning:** Text on glassmorphic surfaces must be light-colored and high contrast. Dark text on frosted glass is nearly unreadable. Always test contrast ratios.

### 3E. Animation Patterns

**Score counting up:**
- Number animates from 0 to the final value over 1-2 seconds
- Easing: ease-out (fast start, slow finish) for a satisfying landing
- The circular gauge stroke animates in sync with the number
- Color transitions as the score crosses thresholds (red -> orange -> green)

**Sections revealing:**
- Staggered fade-in + slight upward translation (translateY(20px) -> translateY(0))
- Category cards animate in sequence, 100-150ms stagger between each
- Intersection Observer triggers animation when elements enter viewport
- Skeleton screens shown while audit is running, then replaced with real content

**Micro-interactions observed across top tools:**
- Hover on score circle reveals detailed breakdown (tooltip or expanded view)
- Category cards have subtle scale transform on hover (1.0 -> 1.02)
- Issue severity icons pulse subtly to draw attention to critical items
- "Passed" items have a subtle checkmark animation (draw-on effect)
- Share buttons have a satisfying press animation

**Loading/analysis animation (the "running audit" state):**
- Skeleton screens with pulse animation (simulates content loading)
- Progress bar or step indicator showing which phase of the audit is running
- Animated text cycling through what is being analyzed: "Checking SEO...", "Analyzing performance...", "Reviewing accessibility..."
- Some tools show a live screenshot of the site being crawled
- Duration: most audits take 10-60 seconds. The animation must sustain engagement for this period.

---

## 4. Share Mechanics

### 4A. Auto-Generated Social Cards (OG Images)

**The most important viral mechanic.** When someone shares their audit URL, the preview card must be compelling:

- Optimal dimensions: 1200x630px (Twitter/LinkedIn standard)
- Must include: the score (large, colorful), the tested URL, tool branding
- Dynamically generated per audit (each URL gets a unique card)
- Implementation: server-side rendering of the score into an image (using libraries like @vercel/og, Satori, or Puppeteer screenshots)
- The card should be visually distinctive enough to be recognized in a feed

**What makes a shareable card:**
- The score is legible at thumbnail size
- Color coding creates emotional response (all green = flex, any red = drama)
- The tested URL is visible (people want to know whose site it is)
- Minimal text -- the visual does the work
- Tool branding is present but not dominant

### 4B. "Share Your Score" Buttons

**Placement:** Immediately adjacent to the overall score, above the fold. Not buried at the bottom.

**Pre-filled share text patterns observed:**
- Twitter/X: "My website scored [SCORE]/100 on [TOOL NAME]! Check yours: [LINK]" with appropriate emoji
- LinkedIn: More professional framing -- "Just ran a website audit and scored [SCORE]. Here's what I learned..."
- The share link includes a unique audit URL that shows the results publicly

**Implementation:**
- Twitter intent URL: `https://twitter.com/intent/tweet?text=[PREFILLED]&url=[AUDIT_URL]`
- LinkedIn share URL: `https://www.linkedin.com/sharing/share-offsite/?url=[AUDIT_URL]`
- ClickToTweet-style tracking to measure viral coefficient
- Copy-to-clipboard button as fallback for all platforms

### 4C. Embeddable Badges

**SecurityScorecard** pioneered the embeddable trust badge:
- Lightweight badge that displays a daily-updated score
- Single line of embed code
- Customizable colors, fonts, sizes to match host site branding
- Displays live score that updates automatically

**For audit tools:**
- "Scored [X] on [Tool]" badge that sites can embed
- Acts as both social proof for the site owner AND free advertising for the tool
- Similar to "Built with [Framework]" badges in developer culture
- Should link back to the full audit results

### 4D. Public Audit URLs

**Critical for virality.** Every audit must have a unique, shareable permalink:
- Pattern: `tool.com/audit/[unique-id]` or `tool.com/results/[domain-name]`
- The public URL renders the full results page (not just a card)
- Anyone with the link can see the results
- The page itself has OG tags pointing to the auto-generated social card
- Optional: allow site owners to make results private

### 4E. Viral Loop Design

The complete viral loop:
1. User enters their URL on the landing page
2. Audit runs (suspenseful loading animation)
3. Results appear with a prominent, colorful score
4. "Share Your Score" button is immediately visible
5. User shares on Twitter/LinkedIn with pre-filled text + unique audit URL
6. Followers see the social card with the score
7. Followers click through to see the full results
8. The results page has a CTA: "Audit YOUR website" -- cycling back to step 1

**Amplification tactics observed:**
- "Compare with competitor" feature -- generates TWO audits, doubling share potential
- "Track your progress" -- re-audit over time, creating recurring engagement
- "Leaderboard" or community gallery of audits -- public competition element
- Email the results as a PDF -- extends reach beyond social

---

## 5. Landing Page Design

### 5A. Hero Section Patterns

**The URL-input-in-hero pattern is the gold standard for audit tools:**

- Centered layout with bold headline above, subheadline below
- A large, prominent input field (styled like a search bar) in the center
- Placeholder text: "Enter your website URL..." or "Paste your URL here"
- Prominent CTA button adjacent to the input ("Audit My Site", "Get Your Score", "Roast My Site")
- The input + button combo is the singular focus of the hero

**Observed across:** HubSpot Website Grader, SEOptimer, Grade My Website, GTmetrix, PageSpeed Insights

**Design details:**
- Input field: large (48-56px height), rounded corners (8-12px), subtle border or shadow
- CTA button: high contrast color, 48-56px height to match input, bold text
- Often the ONLY interactive element above the fold
- Background: either minimal/clean (Vercel style) or with subtle animated gradient
- Some tools show a miniature preview of what results look like below the input

**Headline patterns observed:**
- "Check your website's [performance/health/score]" (HubSpot)
- "Free website audit in seconds" (SEOptimer)
- "How good is your website?" (various)
- For roast tools: "Get your landing page roasted" / "Brutally honest AI audit in 30 seconds" (Roast The Website)

### 5B. Social Proof Placement

**Above the fold or immediately below the hero input:**
- Logo bar: "Trusted by teams at [Company logos]" -- 5-8 recognizable logos
- Counter: "X,000+ websites audited" -- large number, often animated count-up
- Star rating: aggregated review score from G2/Capterra/Trustpilot

**Below the hero (first scroll):**
- 2-3 testimonials with photos, names, titles, and company names
- Specific, quantifiable quotes work best: "We increased conversions by 30%" over "Great service!"
- Video testimonials for roast-style tools (showing the roast itself as proof)

**Near the CTA (reinforcement):**
- Small trust indicators: "Free, no credit card required"
- Security badges if applicable
- "Used by X founders this week" (recency signal)

**Emerging pattern:** Showing a real, live example audit inline on the landing page. Rather than abstract screenshots, some tools display an actual (anonymized or example) audit result that users can interact with.

### 5C. How Tools Show Example Audits

- **Interactive demo:** A live, explorable audit result embedded in the landing page (most engaging but complex)
- **Annotated screenshot:** A static image of an audit result with callout annotations highlighting key features
- **Video walkthrough:** Short (30-60 second) video showing the audit process from URL input to results
- **"Before" tease:** Show the score and top-level categories, blur or lock the detailed findings, with a CTA to "Run your own audit to see full details"

### 5D. Pricing Page Structure

**Freemium is the dominant model for audit tools:**

**Free tier (lead generation):**
- 1 audit per day (or per URL)
- Basic score + top-level categories
- No PDF export
- Watermarked or branded results
- Purpose: viral distribution and email capture

**Pro tier ($19-49/month):**
- Unlimited audits
- Full detailed breakdown
- PDF/White-label export
- Historical tracking
- Priority processing
- Competitor comparison

**Agency tier ($99-299/month):**
- White-label reports (custom branding)
- Bulk auditing
- Client management
- API access
- Embeddable audit widget for agency websites
- Team collaboration

**Pricing page design patterns:**
- 3-column layout (Free / Pro / Agency)
- Middle column highlighted as "Most Popular"
- Feature comparison table below the cards
- Annual vs. monthly toggle (annual shown by default with savings highlighted)
- FAQ section at bottom addressing common objections

---

## 6. Specific Visual Components Needed

### 6A. URL Input Bar Design

**Anatomy:**
- Container: 48-56px height, 480-640px width on desktop, full-width on mobile
- Left icon: globe icon or link icon (16-20px, muted color)
- Input: placeholder "https://yoursite.com" in muted gray
- Right side: CTA button ("Analyze", "Roast", "Audit") in primary accent color
- Border: 1px solid with subtle color, or shadow-based depth (no border)
- Rounded corners: 8-12px, or fully rounded (pill shape) for a softer feel
- Focus state: ring or glow effect in accent color
- Error state: red border + "Please enter a valid URL" below

**Dark mode variant:**
- Background: rgba(255,255,255,0.05) or #1A1A1A
- Border: rgba(255,255,255,0.1)
- Placeholder text: #666666
- Input text: #FFFFFF
- CTA button: solid accent color (purple, blue, or green)

### 6B. Loading/Analysis Animation

**Multi-phase progress pattern (best practice):**

Phase 1 -- "Capturing your site" (0-20%):
- Show a browser frame with the site loading inside it
- Or a screenshot being captured animation

Phase 2 -- "Analyzing [Category]..." (20-80%):
- Cycling text showing what is being analyzed
- Categories appear and get checkmarks as they complete
- Progress bar fills incrementally
- Skeleton cards appear in the layout where results will be

Phase 3 -- "Generating your report" (80-100%):
- Score counter begins to animate up
- Final results fade in, replacing skeletons
- Confetti or subtle celebration if the score is high

**Animation tech stack:**
- Lottie animations for complex sequences
- Framer Motion for React-based transitions
- CSS keyframes for simpler pulse/skeleton effects
- SVG animations for the score gauge

### 6C. Score Cards

**Individual category score card anatomy:**
- Card container: glassmorphic dark surface, 12-16px border-radius
- Top section: category icon (monochrome line icon) + category name
- Center: score display (circular mini-gauge or large number)
- Bottom: 1-line status text ("3 critical issues found" or "All checks passed")
- Left accent bar or top accent bar colored by severity (red/orange/green)
- Hover: subtle lift (translateY(-2px)) + shadow increase

**Grid layout:** 2 columns on desktop (for 4-6 cards), 1 column on mobile. 16-24px gap between cards.

### 6D. Category Breakdown Cards

**Expanded category view anatomy:**
- Header: category name + score + expand/collapse chevron
- Issue list within:
  - Each issue is a row with: severity icon (colored dot or icon) + issue title + brief description
  - Expandable detail: "Why this matters" + "How to fix" sections
  - Some tools include code snippets for technical fixes
- Footer: "X of Y checks passed" summary bar

**Severity indicators:**
- Critical (red circle or X icon): must fix, severely impacts performance
- Warning (orange triangle): should fix, moderate impact
- Info (blue circle "i"): optional improvement, minor impact
- Passed (green checkmark): this check passed successfully

### 6E. Individual Issue Cards

**Issue card anatomy (problem + recommendation):**
- Top bar: severity badge (colored pill: "Critical", "Warning", "Info")
- Title: clear, concise issue name ("Missing meta description", "Images not optimized")
- Description: 1-2 sentences explaining the problem
- Impact indicator: what this affects (SEO, Speed, UX, Conversion)
- Expandable section:
  - "Why this matters": educational explanation
  - "How to fix": actionable step-by-step recommendation
  - Code snippet (if applicable): before/after code comparison
  - "Learn more" link to documentation
- Right side or bottom: estimated impact score ("Fixing this could improve your score by +5 points")

### 6F. Screenshot Viewer with Annotation Overlays

**Component architecture:**
- Base layer: full-page screenshot of the audited website (scrollable)
- Overlay layer: semi-transparent issue markers pinned to specific coordinates
- Pin design: numbered circle (1, 2, 3...) with color-coded severity
- Click a pin: popover appears with issue details (title, description, recommendation)
- Sidebar mode: list of all issues on the left, screenshot on the right. Click an issue to scroll and zoom to the relevant area
- Zoom controls: pinch-to-zoom on mobile, scroll-zoom on desktop
- Toggle: show/hide all annotations

**Spotlight effect:**
- When an issue is selected, the surrounding area dims (opacity overlay)
- The relevant area is highlighted with a colored border or glow
- This draws the eye exactly to the problem being discussed

### 6G. Comparison Views

**Side-by-side comparison (your site vs. competitor):**
- Split-screen layout with a vertical divider
- Left: your site score breakdown. Right: competitor's score breakdown
- Color coding shows where you win (green) and where you lose (red)
- Summary bar at top: "You beat [competitor] in 3/5 categories"

**Before/after slider (current vs. suggested):**
- Draggable divider between current screenshot and improved mockup
- Handle: pill-shaped, centered on the divider line, with left/right arrows
- Responsive to touch on mobile
- Brief animation on load to demonstrate interactivity

**Score timeline (progress over time):**
- Line chart showing score history
- X-axis: dates of each audit. Y-axis: score (0-100)
- Color-coded zones behind the chart (red/orange/green bands)
- Hover to see individual audit details

### 6H. PDF Export Styling

**Professional audit report PDF anatomy:**
- Cover page: tool logo, audit date, tested URL, overall score (large, centered)
- Table of contents with page numbers
- Executive summary: 1 page with overall score, top 3 issues, top 3 strengths
- Category sections: each category gets a full page with score, issues list, and recommendations
- Appendix: full technical details, raw data
- Footer: page numbers, tool branding, audit date
- Color scheme: consistent with web app (adapt dark mode to light for print readability)

**Design standards:**
- A4 / Letter page size support
- Margins: 1 inch all sides
- Brand-customizable (white-label option for agencies)
- Clean, professional typography (avoid playful fonts in PDF)
- Charts and gauges rendered as vector graphics (sharp at any zoom)
- Minimal use of background colors (saves ink if printed)

**Implementation:**
- Puppeteer / Playwright for HTML-to-PDF rendering
- @react-pdf/renderer for React-native PDF generation
- Custom HTML template rendered server-side, then converted

---

## 7. Competitive Product Reference Summary

### Products Studied

| Product | Score Format | Key UI Feature | Share Mechanic |
|---------|-------------|----------------|----------------|
| Google PageSpeed Insights | Circular gauge /100, color coded | Multi-category circle display | Screenshot sharing (organic) |
| HubSpot Website Grader | Numeric /100 | Clean category breakdown | PDF email + social sharing |
| SEOptimer | Letter grade (A-F) + /100 | White-label reports | PDF export, embeddable widget |
| GTmetrix | Letter grade + percentage | Waterfall visualization | Report sharing URL |
| Semrush Site Audit | Health % score | Comprehensive issue categorization | Dashboard sharing |
| Ahrefs Site Audit | Issue-count focused | 100+ auto-detected issues | Project sharing |
| Roast My Landing Page | Video review (human) | Expert video roast format | Social sharing of roast |
| Roast The Website | AI text critique | 30-second AI roast | Shareable results URL |
| Roastd.io | AI + expert review | Accepts designs + URLs | Conversion-focused feedback |
| SecurityScorecard | Numeric + badge | Embeddable trust badge | Badge embed code |

### Key Design Takeaways

1. **The circular gauge is the industry standard** for score display. Do not deviate from this unless you have a strong reason. Users expect it.

2. **Dark mode first** is now the default for developer/founder-facing tools. Light mode is the secondary option.

3. **The URL input in the hero** is the defining UX pattern. Make it huge, centered, and the only thing above the fold.

4. **Auto-generated OG images** are the single most important viral mechanic. Every audit needs a unique, visually compelling social card.

5. **Glassmorphism on dark backgrounds** is the visual trend for 2026. Use it for cards and panels, not everywhere.

6. **Geist or Inter** for typography. These are the safe, modern choices that signal "developer tool."

7. **Screenshot annotation** is the major differentiator opportunity. Most tools are text-only. Adding visual, pinpointed feedback on actual screenshots would be a significant competitive advantage.

8. **The viral loop depends on making results public and shareable.** Every design decision should ask: "Will this make someone want to screenshot/share this?"

---

## Sources

- [VWO - UX Audit Tools 2026](https://vwo.com/blog/ux-audit-tools/)
- [Kinsta - Google PageSpeed Insights](https://kinsta.com/blog/google-pagespeed-insights/)
- [HubSpot Website Grader](https://website.grader.com/)
- [SEOptimer](https://www.seoptimer.com/)
- [Semrush Site Audit](https://www.semrush.com/features/site-audit/)
- [GTmetrix Reports Guide](https://gtmetrix.com/blog/everything-you-need-to-know-about-the-new-gtmetrix-report-powered-by-lighthouse/)
- [Roast The Website](https://roastthewebsite.com/)
- [Roastd.io](https://www.roastd.io/)
- [Roast My Landing Page](https://www.roastmylandingpage.com/)
- [Linear UI Redesign](https://linear.app/now/how-we-redesigned-the-linear-ui)
- [Linear Style Design Trend](https://medium.com/design-bootcamp/the-rise-of-linear-style-design-origins-trends-and-techniques-4fd96aab7646)
- [Linear Brand Guidelines](https://linear.app/brand)
- [Vercel Design Guidelines](https://vercel.com/design/guidelines)
- [Vercel Geist Font](https://vercel.com/font)
- [Vercel Geist Typography](https://vercel.com/geist/typography)
- [Raycast Design Inspiration](https://www.narrowlabs.design/website-inspiration/raycast)
- [Resend](https://resend.com)
- [Dark Glassmorphism 2026](https://medium.com/@developer_89726/dark-glassmorphism-the-aesthetic-that-will-define-ui-in-2026-93aa4153088f)
- [Dark Mode Color Palettes 2025](https://mypalettetool.com/blog/dark-mode-color-palettes)
- [Glassmorphism in 2026](https://invernessdesignstudio.com/glassmorphism-what-it-is-and-how-to-use-it-in-2026)
- [Linear Design SaaS Trend - LogRocket](https://blog.logrocket.com/ux-design/linear-design/)
- [Digital Silk Dark Mode Guide 2026](https://www.digitalsilk.com/digital-trends/dark-mode-design-guide/)
- [Pixelmatters UI Design Trends 2025](https://www.pixelmatters.com/insights/8-ui-design-trends-2025)
- [SaaS Design Trends 2026 - JetBase](https://jetbase.io/blog/saas-design-trends-best-practices)
- [Hero Section Best Practices - LogRocket](https://blog.logrocket.com/ux-design/hero-section-examples-best-practices/)
- [SaaS Hero Section Guide](https://landingrabbit.com/blog/saas-website-hero-section)
- [Before/After Slider Design Patterns](https://www.goatslider.com/blog/before-and-after-sliders-design-patterns)
- [Skeleton Screens - NNGroup](https://www.nngroup.com/articles/skeleton-screens/)
- [Loading UX Patterns](https://www.pencilandpaper.io/articles/ux-pattern-analysis-loading-feedback)
- [Microinteractions in UX](https://clevertap.com/blog/microinteractions/)
- [Social Proof on Landing Pages](https://landerlab.io/blog/social-proof-examples)
- [My Web Audit Templates](https://www.mywebaudit.com/template)
- [SecurityScorecard Badges](https://support.securityscorecard.com/hc/en-us/articles/4414858473371-Showcase-your-cyber-diligence-on-your-website-with-Badges)
- [Embeddable SEO Audit Widget](https://seoaudit.software/seo-tools/embed-seo-audit-widget-on-website/)
- [ClickToTweet](https://clicktotweet.com/)
- [Design Feedback Tools - Webflow](https://webflow.com/blog/design-feedback-tools)
