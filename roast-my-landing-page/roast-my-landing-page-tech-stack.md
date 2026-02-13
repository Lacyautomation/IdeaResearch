# Tech Stack Research: AI Landing Page Auditor / "Roast My Landing Page"

## Date: February 2026
## Goal: Optimal stack for 2-3 week build, low cost, scalable, vibecoder-friendly

---

## EXECUTIVE SUMMARY: THE RECOMMENDED STACK

| Category | Recommendation | Why in one sentence |
|----------|---------------|-------------------|
| Frontend | **Next.js (App Router)** | Largest ecosystem, best AI-tooling support, Vercel-native deployment |
| Page Capture | **Browserless.io API** (screenshots) + **Cheerio** (scraping) | Offload headless browser headaches entirely; scrape lightweight with Cheerio |
| AI/LLM | **Claude Sonnet 4.5** (primary) + **GPT-4o** (vision fallback) | Best structured output + coding-quality feedback; GPT-4o for screenshot analysis |
| Database | **Supabase** | Auth + DB + storage in one platform; 50K MAU free auth tier |
| Auth | **Supabase Auth** (bundled) | Comes free with Supabase; no extra vendor; 50K MAU free |
| Payments | **Lemon Squeezy** | Merchant of record handles taxes globally; 1-2 day setup; no tax headaches |
| Deployment | **Vercel** (frontend) + **Railway** (screenshot worker) | Split architecture: Vercel for the app, Railway for the headless browser worker |
| Email | **Resend** | React Email integration for Next.js; 3K emails/mo free; cleanest DX |
| Queue/Rate Limit | **Inngest** | Zero-infra durable functions; built-in rate limiting, retries, and concurrency control |
| Monitoring | **Sentry** (errors) + **PostHog** (analytics) | Sentry for crash tracking; PostHog for usage analytics and feature flags; both have free tiers |

**Estimated monthly cost at launch: $0-50/mo** (all free tiers)
**Estimated monthly cost at 1K users: ~$150-250/mo**

---

## 1. FRONTEND FRAMEWORK

### Recommendation: Next.js (App Router)

**Compared:**

| Factor | Next.js | SvelteKit | Nuxt | Astro |
|--------|---------|-----------|------|-------|
| Speed to build | Fast (massive ecosystem) | Fast (less boilerplate) | Fast (Vue ecosystem) | Medium (content-focused) |
| Component libraries | Excellent (shadcn/ui, Radix) | Good (Skeleton, Melt UI) | Good (Nuxt UI) | Limited (bring your own) |
| AI-tooling support | Best (v0, Cursor, Bolt all optimize for React/Next) | Growing but smaller | Moderate | Minimal |
| SEO for the tool itself | Excellent (SSR, ISR, metadata API) | Excellent | Excellent | Excellent (best for static) |
| Deployment simplicity | Vercel one-click | Vercel/Netlify | Vercel/Netlify | Vercel/Netlify |
| Hiring/community | Largest | Smallest | Large (Vue) | Growing |
| Dashboard components | Best selection | Limited | Good | Not designed for this |
| Server Actions | Native support | Requires more setup | Nitro server routes | Not a full-stack framework |

**Why Next.js wins for this project:**

1. **Vibecoder advantage**: Every AI coding tool (Claude Code, Cursor, v0.dev, Bolt) is most fluent in React/Next.js. When you are vibecoding at speed, the model's training data matters enormously. Next.js has the deepest representation in training data by a wide margin.

2. **shadcn/ui + Tailwind**: The dashboard UI (scores, charts, audit reports) will be the majority of the frontend work. shadcn/ui provides the best pre-built component library for this -- cards, progress bars, tabs, data display -- all customizable. Nothing in the Svelte or Vue ecosystem matches this for speed-of-assembly.

3. **Server Actions for API routes**: Taking a URL, queuing a screenshot job, polling for results -- all of this maps cleanly to Next.js Server Actions and Route Handlers. No separate API server needed.

4. **App Router + Streaming**: The audit results page can use React Suspense to stream in results as the AI analysis completes, giving users visual feedback while waiting. This is natively supported.

5. **SEO**: The tool itself needs to rank for "landing page audit", "landing page roast", etc. Next.js metadata API + ISR makes this trivial. You can also generate programmatic pages for public audits (e.g., `/audit/stripe.com`) that become SEO magnets.

**What you would miss by not choosing SvelteKit:** Smaller bundle sizes (~50% less JS shipped) and arguably cleaner code. For a dashboard app where most interaction is behind auth, the bundle size difference is negligible. The ecosystem gap matters more than the performance gap for a 2-3 week build.

**What you would miss by not choosing Astro:** Superior static-site performance for the marketing/landing pages. However, Astro is not designed for interactive dashboard apps. You could use Astro for the marketing site and Next.js for the app, but that doubles your complexity for a 2-3 week build. Not worth it.

---

## 2. PAGE CAPTURE TECHNOLOGY

### Recommendation: Browserless.io API (primary) + Cheerio (scraping)

**Compared:**

| Factor | Self-hosted Playwright | Browserless.io | ScreenshotOne | Microlink/ScrapingBee |
|--------|----------------------|----------------|---------------|----------------------|
| Screenshot reliability | High (you control it) | Very High (managed) | Very High (specialized) | High |
| Setup complexity | High (Docker, memory, crashes) | Very Low (API call) | Very Low (API call) | Very Low (API call) |
| Cost | Server cost only | $50/mo starter | $17/mo (2K screenshots) | ~$50/mo |
| Scraping support | Full (same browser) | Full (API + custom scripts) | Screenshots only | Limited |
| Cookie/popup handling | Manual code needed | Built-in | 95% banner removal | Partial |
| Scaling headaches | You manage everything | They manage everything | They manage everything | They manage everything |
| Headless browser management | Your problem | Their problem | Their problem | Their problem |

**Why this hybrid approach wins:**

The single biggest time sink in building this product will be headless browser reliability. Self-hosting Playwright/Puppeteer means dealing with:
- Chromium binary management and memory issues
- Container crashes on complex pages
- Timeout handling for slow-loading sites
- Cookie consent popups blocking screenshots
- Resource consumption (each browser instance uses 200-500MB RAM)

**Browserless.io** eliminates all of this. One API call, you get a screenshot. Their free tier gives you 1K sessions to validate the product. The starter plan at $50/mo handles early growth.

For **scraping page content** (headings, copy, CTAs, meta tags), you do NOT need a headless browser for most pages. Use Cheerio (server-side HTML parser) to parse the raw HTML. This is:
- 10x faster than browser-based scraping
- Zero cost
- Runs in a regular serverless function

**Architecture:**

```
User submits URL
  -> Parallel:
     1. Browserless API -> screenshot (full page + mobile + desktop)
     2. fetch() + Cheerio -> extract headings, copy, meta tags, CTAs, forms, links
  -> Both results sent to AI for analysis
```

**Fallback strategy:** If Browserless is too expensive at scale, you can migrate the screenshot step to a self-hosted Playwright instance on Railway. The API interface stays the same -- just change the endpoint. Start with Browserless to ship fast, optimize later.

**ScreenshotOne consideration:** At $17/mo for 2K screenshots, ScreenshotOne is cheaper if you only need screenshots. But it does NOT support custom scraping scripts. For this product, you need both screenshots AND scraped content. Browserless handles both. If you split the work (ScreenshotOne for screenshots + Cheerio for scraping), you save money but add a vendor.

**Self-hosted Playwright consideration:** Only go this route if you are confident managing Docker containers and have experience with headless browser ops. On Vercel specifically, this is a known pain point -- Chromium exceeds the 250MB function size limit, workarounds exist (@sparticuz/chromium) but are fragile and 4-8x slower than a dedicated server. Railway handles Docker-based Playwright much better, but you are now an ops engineer.

---

## 3. AI/LLM INTEGRATION

### Recommendation: Claude Sonnet 4.5 (primary analysis) + GPT-4o (vision/screenshot analysis)

**Compared:**

| Factor | Claude Sonnet 4.5 | GPT-4o | Gemini 3 Pro |
|--------|-------------------|--------|-------------|
| Input price (per 1M tokens) | $3 | $2.50 | $2 |
| Output price (per 1M tokens) | $15 | $10 | $12 |
| Vision quality (MMMU) | 77.8% | 84.2% | 81.0% |
| Structured output support | Native JSON schema | Native JSON schema | Native JSON schema |
| Text analysis quality | Excellent (best for detailed feedback) | Very good | Good |
| Speed (TTFT) | Fast | Fast | Fast |
| Prompt caching | Yes (reduces cost) | Yes (50% off cached) | Yes |
| Estimated cost per audit | ~$0.02-0.05 | ~$0.02-0.04 | ~$0.01-0.03 |

**Why this dual-model approach:**

A landing page audit has two distinct analysis tasks:

1. **Screenshot analysis (visual)**: Layout, color scheme, visual hierarchy, CTA visibility, above-the-fold content, mobile responsiveness, overall design quality. This is a vision task. **GPT-4o wins here** -- it has the highest multimodal understanding scores and image-to-text capabilities.

2. **Content analysis (text)**: Headline clarity, value proposition strength, copy persuasiveness, social proof effectiveness, CTA copy, SEO meta tags, readability score. This is a text reasoning task. **Claude Sonnet 4.5 wins here** -- it produces more detailed, nuanced, and actionable written feedback. Claude's structured output support also makes it easy to extract scores and categorized feedback.

**Cost estimate per audit:**
- Screenshot (1-2 images, ~1K tokens each as vision input): ~$0.005
- Scraped content input (~2-4K tokens): ~$0.01
- System prompt + scoring rubric (~1K tokens): ~$0.003
- Output (structured JSON, ~1-2K tokens): ~$0.015-0.03
- **Total per audit: ~$0.03-0.05**

At 1,000 audits/month: **~$30-50/mo in AI costs**. Very manageable.

**Structured output strategy:**

All three models now support JSON schema-constrained outputs. Your audit response should be a well-defined JSON schema:

```
{
  "overall_score": 73,
  "categories": {
    "headline": { "score": 8, "feedback": "...", "suggestions": [...] },
    "value_proposition": { "score": 6, "feedback": "...", "suggestions": [...] },
    "cta": { "score": 7, "feedback": "...", "suggestions": [...] },
    "social_proof": { "score": 5, "feedback": "...", "suggestions": [...] },
    "design": { "score": 8, "feedback": "...", "suggestions": [...] },
    "mobile": { "score": 6, "feedback": "...", "suggestions": [...] }
  },
  "top_3_fixes": [...],
  "roast_summary": "..."
}
```

This ensures consistent, parseable results that map directly to dashboard UI components.

**Why not Gemini alone:** Gemini 3 Pro is cheapest and natively multimodal (not "bolted on" vision), but its text feedback quality for subjective marketing analysis lags behind Claude. For a product where the QUALITY of the roast/feedback is the core value proposition, Claude's writing quality matters. Gemini is a solid budget fallback if costs become a concern.

**Why not Claude alone:** Claude's vision capabilities are good but not best-in-class for screenshot analysis. GPT-4o's vision is measurably better at identifying visual layout issues, color contrast problems, and design patterns. The cost difference for one additional API call per audit is negligible ($0.005-0.01).

---

## 4. DATABASE

### Recommendation: Supabase (PostgreSQL)

**Compared:**

| Factor | Supabase | Neon | PlanetScale | Turso |
|--------|----------|------|-------------|-------|
| Free tier | 500MB, 2 projects | 0.5 GB storage | No free tier | 5GB, 500 DBs |
| Bundled auth | Yes (50K MAU free) | No | No | No |
| Bundled storage | Yes (1GB free) | No | No | No |
| Real-time subscriptions | Yes | No | No | No |
| Row Level Security | Yes | Via policies | No (MySQL) | No |
| Branching | No (use migrations) | Yes | Yes | No |
| Edge performance | Good | Excellent (serverless) | Excellent | Best (SQLite at edge) |
| ORM compatibility | Excellent (Prisma, Drizzle) | Excellent | Excellent | Good (Drizzle) |
| Learning curve | Low | Low | Low | Medium (SQLite quirks) |

**Why Supabase wins for this project:**

1. **All-in-one platform**: Auth, database, file storage (for screenshots), and real-time -- all in one dashboard with one billing relationship. For a 2-3 week build, eliminating vendor juggling is critical.

2. **Screenshot storage**: You need to store the captured screenshots somewhere. Supabase Storage gives you 1GB free with an S3-compatible API. No need to set up a separate Cloudflare R2 or AWS S3 bucket.

3. **Row Level Security**: When users can only see their own audits, RLS handles this at the database level. No application-level authorization bugs.

4. **Real-time for audit progress**: When a user submits a URL and waits for results, Supabase real-time subscriptions can push the audit status to the frontend as each step completes (screenshot taken -> content scraped -> AI analyzing -> complete). This creates a great UX with minimal code.

5. **Free tier is generous enough**: 500MB stores tens of thousands of audit records. Screenshots go in Storage (1GB free). You won't outgrow this for months.

**Data model sketch:**
- `users` (managed by Supabase Auth)
- `audits` (id, user_id, url, status, scores_json, created_at)
- `audit_screenshots` (stored in Supabase Storage, referenced by audit_id)
- `subscriptions` (user_id, plan, lemon_squeezy_id, active)
- `usage` (user_id, month, audit_count) -- for free tier limits

**Why not Neon:** Neon is excellent for pure database needs and has a better serverless Postgres story (scale-to-zero, branching). But it does not include auth, storage, or real-time. You would need to add Clerk ($0 for 10K MAU but another vendor), S3/R2 for screenshots, and Pusher/Ably for real-time. Three extra integrations vs. zero. Neon is the better choice if you already have auth and storage solved.

**Why not PlanetScale:** PlanetScale removed its free tier in 2024. It is built on MySQL (Vitess), which means no Supabase-style bundled features. It is the most operationally reliable option for high-scale MySQL workloads, but overkill and overpriced for an MVP.

**Why not Turso:** Turso's edge-first SQLite model is fascinating and has the best read latency globally. However, SQLite has limitations (no native JSON column type until recently, fewer ORM integrations, different migration patterns). The DX overhead is not worth the latency gain for a tool where users submit a URL and wait 10-30 seconds for an AI audit anyway.

---

## 5. AUTHENTICATION

### Recommendation: Supabase Auth (bundled with database choice)

**Compared:**

| Factor | Supabase Auth | Clerk | Auth.js (NextAuth) | Lucia |
|--------|--------------|-------|-------------------|-------|
| Free tier MAU | 50,000 | 10,000 | Unlimited (self-hosted) | Unlimited (self-hosted) |
| Setup time | Minutes (bundled) | 1-3 days | 2-5 days | DEPRECATED (March 2025) |
| Pre-built UI | Basic (customizable) | Excellent (polished) | None | N/A |
| Social login | Google, GitHub, Twitter, etc. | All providers | All providers | N/A |
| Magic link / OTP | Yes | Yes | Yes | N/A |
| DB integration | Native (same Postgres) | Webhook sync needed | Adapter needed | N/A |
| Vendor lock-in | Medium (Supabase ecosystem) | High (proprietary) | None | N/A |

**Why Supabase Auth wins here:**

Since we already chose Supabase for the database, using Supabase Auth is a no-brainer:

1. **Zero additional setup**: Auth is already configured when you create a Supabase project. Enable Google OAuth in the dashboard, done.
2. **Native RLS integration**: Auth user IDs are automatically available in RLS policies. No webhook sync, no adapter configuration.
3. **50K MAU free**: 5x more generous than Clerk's 10K MAU free tier.
4. **No extra dependency**: One fewer npm package, one fewer vendor dashboard, one fewer billing relationship.

**When Clerk would be better:** If you need polished, pre-built auth UI components (sign-in modal, user profile page, organization management) and do not want to build any auth UI yourself. Clerk's components are genuinely beautiful and save 40-80 hours of frontend work. However, for a landing page auditor, the auth UI is a minor part of the app. A simple email + Google sign-in page is sufficient.

**When Auth.js would be better:** If vendor lock-in is a serious concern and you want complete data ownership. Auth.js (NextAuth v5) is fully open-source and stores everything in your own database. The tradeoff is 2-5 days of setup vs. minutes with Supabase Auth, and you get no pre-built UI.

**Lucia is dead:** Deprecated in March 2025. The maintainers now provide educational resources only. Do not use it for new projects.

---

## 6. PAYMENTS

### Recommendation: Lemon Squeezy

**Compared:**

| Factor | Lemon Squeezy | Stripe |
|--------|--------------|--------|
| Transaction fee | 5% + $0.50 | 2.9% + $0.30 (+ add-ons) |
| Tax handling | Automatic (global, all jurisdictions) | Stripe Tax ($0.50/transaction add-on) |
| Merchant of record | Yes (they handle everything) | No (you are the merchant) |
| Subscription management | Built-in | Stripe Billing (add-on) |
| Setup time | 1-2 days | 3-5 days |
| Checkout UI | Hosted (clean) | Hosted (Checkout) or embedded (Elements) |
| Webhook complexity | Simple | More complex |
| Refund handling | They handle disputes | You handle disputes |
| Revenue at which Stripe becomes cheaper | ~$5K MRR+ | N/A |

**Why Lemon Squeezy wins for launch:**

1. **Tax compliance is a real problem**: If you sell to customers globally (and you will -- indie hackers are everywhere), you need to handle VAT, GST, sales tax across dozens of jurisdictions. Lemon Squeezy handles ALL of this as the merchant of record. With Stripe, you either pay $0.50/transaction for Stripe Tax or figure it out yourself.

2. **Speed to revenue**: Lemon Squeezy can be integrated in 1-2 days. Create products, set up webhook for subscription events, done. Stripe requires more configuration (customer portal, billing portal, webhook verification, subscription lifecycle handling).

3. **No business entity required**: Lemon Squeezy pays you as an individual. With Stripe, you need a business entity in most cases.

4. **The math for an MVP**: At $19/mo average subscription, the fee difference is $0.95 + $0.50 = $1.45 (Lemon Squeezy) vs. $0.55 + $0.30 = $0.85 (Stripe raw). The $0.60/transaction premium buys you complete tax compliance, dispute handling, and faster setup. Below $5K MRR, this is clearly worth it.

**When to switch to Stripe:** Once you hit ~$5K-10K MRR and the 5% fee becomes material ($250-500/mo), evaluate switching to Stripe + Stripe Tax. By then, you can afford the engineering time and potentially have a business entity.

**Note on the Stripe acquisition:** Stripe acquired Lemon Squeezy in July 2024 and is building "Stripe Managed Payments" -- a merchant-of-record solution at Stripe scale. This is not yet publicly available but expected in 2026. When it launches, it may be the best of both worlds.

---

## 7. DEPLOYMENT

### Recommendation: Vercel (frontend + API) + Railway (screenshot worker)

**Why a split architecture:**

The landing page auditor has two very different compute profiles:

1. **The web app** (dashboard, auth, API routes): Standard web app workload. Vercel is perfect for this -- instant deploys, edge caching, great DX with Next.js.

2. **The screenshot/scraping worker**: Needs to run headless browsers or make API calls that take 5-30 seconds. This does NOT belong in Vercel serverless functions because:
   - Vercel free tier limits functions to 60-second timeout
   - Chromium binary exceeds Vercel's 250MB function size limit
   - Vercel serverless functions have limited memory (1GB free, 3GB Pro)
   - Vercel charges per-invocation, and long-running screenshot jobs get expensive

**Compared for the worker:**

| Factor | Railway | Fly.io | Render |
|--------|---------|--------|--------|
| Docker support | Excellent | Excellent | Good |
| Free tier | $5 free credit/mo | None (removed) | 750 hours free |
| Pricing model | Usage-based ($0.000463/min) | Usage-based | Fixed monthly |
| Ease of deploy | Git push | flyctl CLI | Git push |
| Playwright/Puppeteer | Works well in Docker | Works well | Works well |
| Auto-scaling | Yes | Yes | Manual |
| DX | Best (dashboard, logs, easy env vars) | Good (CLI-focused) | Good |

**Why Railway for the worker:**

1. **Easiest Docker deployment**: Railway has a one-click template for Browserless and Playwright. Push a Dockerfile, it deploys. No CLI tools, no fly.toml configuration.

2. **Usage-based pricing**: You only pay when audits are running. If nobody submits a URL at 3am, you pay nothing. This is critical for an MVP where usage is unpredictable.

3. **$5 free credit**: Enough to run hundreds of audit jobs during validation phase.

4. **Excellent logging and monitoring**: Railway's dashboard shows real-time logs, resource usage, and deployment history. Critical for debugging headless browser issues.

**However -- if using Browserless.io API:** If you take the recommended approach of using Browserless.io's managed API for screenshots, you do NOT need a separate worker for that specific task. The screenshot API call can happen from a Vercel serverless function (it is just an HTTP request that returns in 2-10 seconds). You only need Railway if:
- You want to self-host Playwright later
- Your audit pipeline is complex enough to warrant a dedicated worker (e.g., multiple screenshots, JavaScript execution, complex scraping)
- You need longer processing times than Vercel allows

**Simplest launch architecture:**
- Vercel only: Web app + API routes that call Browserless.io API + Cheerio scraping + AI APIs
- Add Railway later: When you need self-hosted screenshots or complex processing

**Scale architecture:**
- Vercel: Web app + API routes
- Railway: Dedicated worker running Playwright in Docker, processing audit jobs from a queue
- Inngest: Orchestrates the audit pipeline between Vercel and Railway

---

## 8. EMAIL

### Recommendation: Resend

**Compared:**

| Factor | Resend | Postmark | SendGrid |
|--------|--------|----------|----------|
| Free tier | 3,000 emails/mo | 100 test emails/mo | 100 emails/day (60 days) |
| Pricing | $20/mo for 50K emails | $15/mo for 10K emails | $19.95/mo for 50K emails |
| React Email templates | Native integration | No | No |
| Next.js SDK | Yes | Community | Community |
| Deliverability | Good | Excellent (best-in-class) | Good |
| Setup time | Minutes | 30 min | 30 min - 1 hr |
| Template engine | React Email (code-based) | Mustachio (HTML-based) | Dynamic Templates (HTML-based) |

**Why Resend wins:**

1. **React Email integration**: Since you are using Next.js, writing email templates as React components with React Email is a game-changer for DX. Your audit report email uses the same component library (Tailwind) as your web app. No separate HTML template system.

2. **3,000 emails/mo free**: For an MVP, this is enough for months. Each audit completion email + weekly digest + onboarding sequence = ~5-10 emails per active user per month. 3K free emails supports ~300-600 active users.

3. **Fastest setup**: `npm install resend`, add API key, send. No domain verification required for testing (though you should verify for production).

4. **Clean API**: One function call to send an email. No builder patterns, no configuration objects.

**When Postmark would be better:** If email deliverability is mission-critical (e.g., you are sending time-sensitive alerts or financial notifications). Postmark delivers most emails in under 2 seconds and has the best deliverability reputation in the industry. For audit report emails, this speed difference is negligible.

**What you need email for in this product:**
- Audit completion notifications ("Your audit of example.com is ready")
- Weekly/monthly audit summary digests
- Onboarding sequence (welcome, how-to, upgrade prompts)
- Payment receipts (Lemon Squeezy handles these automatically)
- Optional: Scheduled re-audits ("Your score changed from 73 to 81!")

---

## 9. RATE LIMITING AND QUEUING

### Recommendation: Inngest

**Compared:**

| Factor | Inngest | Upstash Redis + @upstash/ratelimit | BullMQ |
|--------|---------|-----------------------------------|--------|
| Infrastructure needed | None (managed) | Upstash Redis instance | Self-hosted Redis |
| Rate limiting | Built-in (per function) | Excellent (@upstash/ratelimit) | Manual implementation |
| Job queuing | Built-in (event-driven) | Manual (Redis lists/streams) | Excellent (purpose-built) |
| Retries | Built-in (configurable) | Manual | Built-in |
| Concurrency control | Built-in | Manual | Built-in |
| Serverless-native | Yes | Yes | No (needs persistent worker) |
| Dashboard/observability | Excellent | Basic | BullBoard (self-hosted) |
| Cost | Free for 25K runs/mo | Free for 10K commands/day | Free (self-hosted Redis cost) |
| Next.js integration | Native (serve from API routes) | Middleware | Separate worker process |

**Why Inngest wins:**

The audit pipeline is a perfect fit for Inngest's durable function model:

1. **The audit is a multi-step workflow**: URL submitted -> screenshot captured -> content scraped -> AI analysis (possibly multiple calls) -> results saved -> email sent. Each step can fail independently. Inngest handles retries, timeouts, and step-level failure recovery automatically.

2. **Built-in rate limiting and throttling**: Free users get 3 audits/day? Configure it in Inngest: `rateLimit: { limit: 3, period: "1d", key: "event.data.userId" }`. Done. No Redis, no middleware, no custom code.

3. **Concurrency control**: Limit to 10 simultaneous audits to control Browserless API costs? `concurrency: { limit: 10 }`. One line.

4. **Zero infrastructure**: Inngest runs as a managed service. Your functions are defined in your Next.js API routes and Inngest invokes them via HTTP. No Redis to manage, no worker processes to keep alive, no Docker containers.

5. **Excellent observability**: Inngest's dashboard shows every function run, every step, every retry, with full event payloads. When a user reports "my audit is stuck," you can see exactly which step failed and why.

6. **Free tier is generous**: 25,000 function runs/month is ~830 audits/day even with multi-step workflows. More than enough for MVP.

**When Upstash would be better:** If you need simple rate limiting without job queuing (e.g., just limiting API requests), Upstash Redis + @upstash/ratelimit is simpler and cheaper. But for this product, you need BOTH rate limiting AND a job queue for the audit pipeline. Inngest handles both.

**When BullMQ would be better:** If you are running a dedicated worker server (e.g., on Railway) and want a battle-tested Redis-based queue with fine-grained control. BullMQ is the industry standard for Node.js job queues. The tradeoff is that you need to manage Redis and a persistent worker process.

**Audit pipeline with Inngest:**

```
Step 1: Validate URL + check rate limit
Step 2: Capture screenshot via Browserless API (with retry)
Step 3: Scrape page content via Cheerio (with retry)
Step 4: Send screenshot to GPT-4o for visual analysis (with retry)
Step 5: Send scraped content to Claude for content analysis (with retry)
Step 6: Combine scores, save to Supabase
Step 7: Send completion email via Resend
Step 8: Update real-time status via Supabase
```

Each step is independently retryable. If GPT-4o has a hiccup, Inngest retries step 4 without re-running steps 1-3. This saves money and time.

---

## 10. MONITORING

### Recommendation: Sentry (error tracking) + PostHog (product analytics)

**Compared:**

| Factor | Sentry | PostHog | LogRocket |
|--------|--------|---------|-----------|
| Primary focus | Error tracking + performance | Product analytics + feature flags | Session replay + debugging |
| Free tier | 5K errors/mo, 10K transactions/mo | 1M events/mo, 5K recordings/mo | 1K sessions/mo |
| Next.js integration | Excellent (official SDK) | Excellent (official SDK) | Good |
| Session replay | Yes (limited) | Yes (5K/mo free) | Yes (core feature) |
| Feature flags | No | Yes (free) | No |
| A/B testing | No | Yes (free) | No |
| Self-hosting | Yes (complex) | Yes (complex) | No |
| Alerting | Excellent (Slack, email, PagerDuty) | Basic | Basic |
| Source maps | Yes | No | Yes |

**Why this combination:**

1. **Sentry for errors**: When a user's audit fails silently, you need to know immediately. Sentry captures the exact error, stack trace, and context (which URL they tried, which step failed). The Next.js SDK auto-captures both client and server errors with source maps. The free tier (5K errors/month) is ample for an MVP.

2. **PostHog for product analytics**: You need to understand user behavior to iterate on the product:
   - How many audits are started vs. completed?
   - Where do free users drop off in the upgrade flow?
   - Which audit categories do users engage with most?
   - What is the conversion rate from free to paid?
   PostHog's 1M events/month free tier is extraordinarily generous. It also includes feature flags (for gradual rollouts) and A/B testing (for optimizing the upgrade prompt).

3. **Why not LogRocket instead of PostHog**: LogRocket's session replay is its killer feature, but its free tier is limited (1K sessions/month). PostHog gives you 5K session recordings/month free PLUS product analytics, feature flags, and A/B testing. LogRocket is a better debugging tool; PostHog is a better product development tool. At the MVP stage, understanding user behavior matters more than debugging UX issues via replay.

---

## ARCHITECTURE OVERVIEW

```
User -> Vercel (Next.js App)
  |
  |-- Auth: Supabase Auth (Google OAuth, magic link)
  |-- Dashboard: React + shadcn/ui + Tailwind
  |-- Submit URL:
  |     |
  |     |-- Inngest (event-driven pipeline):
  |     |     Step 1: Rate limit check (Inngest built-in)
  |     |     Step 2: Screenshot via Browserless.io API
  |     |     Step 3: Scrape via fetch + Cheerio
  |     |     Step 4: Visual analysis via GPT-4o
  |     |     Step 5: Content analysis via Claude Sonnet 4.5
  |     |     Step 6: Save results to Supabase (Postgres + Storage)
  |     |     Step 7: Send email via Resend
  |     |     Step 8: Real-time update via Supabase
  |     |
  |     |-- User sees live progress via Supabase real-time
  |     |-- Audit results displayed in dashboard
  |
  |-- Payments: Lemon Squeezy (webhook -> Supabase)
  |-- Monitoring: Sentry (errors) + PostHog (analytics)
```

---

## COST PROJECTION

### At Launch (0-100 users)

| Service | Cost |
|---------|------|
| Vercel (Hobby) | $0/mo |
| Supabase (Free) | $0/mo |
| Browserless (Free tier, 1K sessions) | $0/mo |
| Claude API | ~$5/mo |
| GPT-4o API | ~$3/mo |
| Inngest (Free, 25K runs) | $0/mo |
| Resend (Free, 3K emails) | $0/mo |
| Lemon Squeezy | $0 base + 5% per transaction |
| Sentry (Free) | $0/mo |
| PostHog (Free) | $0/mo |
| **Total** | **~$8/mo** |

### At 1,000 Active Users (~3K audits/month)

| Service | Cost |
|---------|------|
| Vercel (Pro) | $20/mo |
| Supabase (Pro) | $25/mo |
| Browserless (Starter) | $50/mo |
| Claude API | ~$75/mo |
| GPT-4o API | ~$50/mo |
| Inngest (Pro or still free) | $0-25/mo |
| Resend (Pro) | $20/mo |
| Lemon Squeezy | 5% per transaction |
| Sentry (Free or Team) | $0-29/mo |
| PostHog (Free) | $0/mo |
| **Total** | **~$240-295/mo** |

### Revenue Needed to Cover Costs at 1K Users
- If 5% convert to $19/mo: 50 paying users x $19 = $950/mo revenue
- Costs: ~$270/mo + ~$48/mo Lemon Squeezy fees = ~$318/mo
- **Margin: ~$632/mo (66%)**

---

## BUILD SEQUENCE (2-3 Weeks)

### Week 1: Core MVP
- Day 1-2: Next.js project setup, Supabase config, Supabase Auth (Google + email)
- Day 3-4: URL submission flow, Browserless screenshot, Cheerio scraping
- Day 5-6: AI analysis pipeline (Claude + GPT-4o), structured scoring
- Day 7: Audit results dashboard with scores and feedback

### Week 2: Polish + Payments
- Day 8-9: Inngest integration for queue, rate limiting, retries
- Day 10-11: Lemon Squeezy integration (free/paid tiers, upgrade flow)
- Day 12-13: Email notifications (Resend + React Email)
- Day 14: Landing page for the product itself, SEO basics

### Week 3: Launch Prep
- Day 15-16: Sentry + PostHog integration, error handling polish
- Day 17-18: Mobile responsiveness, loading states, edge cases
- Day 19-20: Product Hunt prep, social media assets, launch content
- Day 21: Ship it

---

## RISKS AND MITIGATIONS

| Risk | Impact | Mitigation |
|------|--------|------------|
| Browserless.io goes down | Users cannot submit audits | Implement fallback to ScreenshotOne or self-hosted Playwright |
| AI costs spike unexpectedly | Margins erode | Use Inngest concurrency limits; cap free tier audits; cache results for same URL |
| Vercel function timeouts | Audit pipeline fails | Use Inngest (HTTP-based, not bound by Vercel timeouts) |
| AI produces inconsistent scores | User trust erodes | Detailed scoring rubric in system prompt; temperature=0; structured output schema |
| Screenshot quality varies | Bad visual analysis | Capture desktop + mobile views; wait for page load; block popups/banners |
| Supabase vendor lock-in | Migration pain later | Use Drizzle ORM (database-agnostic); standard SQL; avoid Supabase-specific features beyond auth |

---

## SOURCES

- [Nuxt vs Next.js vs Astro vs SvelteKit: 2026 Frontend Framework Showdown](https://www.nunuqs.com/blog/nuxt-vs-next-js-vs-astro-vs-sveltekit-2026-frontend-framework-showdown)
- [Top 10 Full Stack Frameworks in 2026](https://www.nucamp.co/blog/top-10-full-stack-frameworks-in-2026-next.js-remix-nuxt-sveltekit-and-more)
- [SvelteKit vs. Next.js: Which Should You Choose in 2026?](https://prismic.io/blog/sveltekit-vs-nextjs)
- [Playwright vs Puppeteer in 2026: Scraping & Automation](https://research.aimultiple.com/playwright-vs-puppeteer/)
- [Browserless API Comparison](https://docs.browserless.io/overview/comparison)
- [3 Best Screenshot APIs in 2026](https://screenshotone.com/blog/best-screenshot-apis/)
- [Best AI Models 2026: GPT-5 vs Claude 4.5 Opus vs Gemini 3 Pro](https://www.humai.blog/best-ai-models-2026-gpt-5-vs-claude-4-5-opus-vs-gemini-3-pro-complete-comparison/)
- [Claude Opus 4.6 vs GPT-5.2 vs Gemini 3 Pro](https://www.humai.blog/claude-opus-4-6-vs-gpt-5-2-vs-gemini-3-pro-which-ai-model-should-you-actually-use-in-2026/)
- [AI API Pricing Comparison 2026](https://intuitionlabs.ai/articles/ai-api-pricing-comparison-grok-gemini-openai-claude)
- [Claude API Pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- [Claude Structured Outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)
- [GPT-4o Pricing 2026](https://pricepertoken.com/pricing-page/model/openai-gpt-4o)
- [Gemini API Pricing](https://ai.google.dev/gemini-api/docs/pricing)
- [Best Database Software for Startups and SaaS 2026](https://makerkit.dev/blog/tutorials/best-database-software-startups)
- [Supabase vs PlanetScale vs Neon](https://getsabo.com/blog/supabase-vs-neon)
- [PlanetScale vs Supabase vs Neon vs Turso Comparison](https://toolstac.com/compare/planetscale/supabase/neon/xata/turso/cockroachdb/developer-focused-comparison)
- [Clerk vs Supabase Auth vs NextAuth.js: Production Reality](https://medium.com/better-dev-nextjs-react/clerk-vs-supabase-auth-vs-nextauth-js-the-production-reality-nobody-tells-you-a4b8f0993e1b)
- [Supabase vs Clerk](https://www.devtoolsacademy.com/blog/supabase-vs-clerk/)
- [Stripe vs Lemon Squeezy: Which Payment Platform for Your SaaS? (2026)](https://designrevision.com/blog/stripe-vs-lemonsqueezy)
- [Lemon Squeezy + Stripe Managed Payments 2026 Update](https://www.lemonsqueezy.com/blog/2026-update)
- [Stripe vs Lemon Squeezy for Solo SaaS](https://howtocodefast.com/stripe-vs-lemon-squeezy-saas)
- [Comparing Deployment Platforms: Railway vs Fly.io vs Vercel vs Render](https://www.jasonsy.dev/blog/comparing-deployment-platforms-2025)
- [Railway vs Render 2026](https://northflank.com/blog/railway-vs-render)
- [Deploying Puppeteer with Next.js on Vercel](https://vercel.com/kb/guide/deploying-puppeteer-with-nextjs-on-vercel)
- [How to Deploy Playwright on Vercel](https://www.zenrows.com/blog/playwright-vercel)
- [Transactional Email APIs Compared 2025](https://www.pingram.io/blog/transactional-email-apis)
- [Choosing the Right Email Service](https://bahroze.substack.com/p/choosing-the-right-email-service)
- [Upstash Serverless Rate Limiting](https://upstash.com/blog/upstash-ratelimit)
- [Inngest Background Jobs](https://www.inngest.com/docs/guides/background-jobs)
- [Inngest: Serverless Node Background Jobs](https://www.inngest.com/uses/serverless-node-background-jobs)
- [PostHog vs LogRocket: Features, Pricing & Best Pick](https://www.zipy.ai/blog/posthog-vs-logrocket)
- [Sentry vs LogRocket Compare 2026](https://trackjs.com/compare/sentry-vs-logrocket/)
