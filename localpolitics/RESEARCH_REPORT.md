# Local Election Tracking App: Deep Research Report

## An Honest, Unbiased Assessment of the Opportunity, Competition, and Challenges

---

## EXECUTIVE SUMMARY

**The gap you've identified is real and well-documented.** The data overwhelmingly confirms that local election engagement in the US is broken -- turnout averages 15-27% for municipal races and as low as 5% for school boards, compared to 65%+ for presidential elections. Younger voters (18-34) are 15x less likely to vote locally than those 65+. The #1 reason is not apathy -- it's an information failure. People don't know what's on their ballot, who's running, or when/where to vote.

**However, this is also one of the most brutally difficult spaces in technology.** The civic tech graveyard is littered with well-funded failures: Brigade ($40-50M from Sean Parker -- dead), Crowdpac ($16M raised -- dead), Votizen, Ruck.us, VoteIQ, Localocracy, ElectNext -- all dead. The survivors (BallotReady, Ballotpedia, iSideWith) either pivoted to B2B, operate as lean nonprofits, or focused on a single feature rather than trying to be comprehensive.

**Your specific combination of features -- local tracking + candidate self-service profiles + preference matching + voting logistics + notifications -- does not exist in a single app today.** That gap is real. Whether you can fill it sustainably is the hard question this report addresses.

---

## PART 1: THE MARKET GAP -- IS IT REAL?

### Yes. The Numbers Are Staggering.

| Election Type | Average Voter Turnout |
|---|---|
| Presidential elections | ~65-67% |
| Midterm congressional | ~50% |
| Municipal/mayoral (off-cycle) | ~15-27% |
| School board elections | ~5-10% |

**Specific examples:**
- Dallas 2023 mayoral election: **7.1% turnout**
- Michigan school board elections: **8% average** across ~500 districts
- In 10 of America's 30 largest cities (including NYC, Dallas, Baltimore, Miami), turnout is **below 15%**

*Sources: Portland State University "Who Votes for Mayor" study, Carnegie Corporation, National Civic League*

### Why People Don't Vote Locally

The Knight Foundation's research on "drop-off" millennials (those who vote nationally but skip local) found the primary reason is **they don't feel they have trustworthy information** about local candidates.

- 1 in 5 youth non-voters cited **insufficient information** (CIRCLE 2022)
- 13% of unregistered youth said they **didn't know how** to register
- Only 19% of youth have heard about local issues from a political party or campaign
- Only 35% say they have community support to understand and act on political information

**This is not apathy. This is an information desert.**

*Sources: Knight Foundation, CIRCLE at Tufts University, MAP "A Silenced Generation" Report 2024*

### The Scale

- **238 million** eligible voters in the US
- **~500,000** elected officials, with **96.2% being local** (city council, township, school board, special districts)
- **~100 million** Americans are chronic non-voters
- Hundreds of thousands of local races annually
- Gen Z and millennials will be the **majority of eligible voters by 2028**

*Sources: US Census Bureau 2024, Knight Foundation "100 Million Project", PoliEngine*

---

## PART 2: COMPETITIVE LANDSCAPE

### Who Already Exists

I researched 20+ platforms. Here's what matters:

#### Tier 1 -- Major Players

**BallotReady** (ballotready.org)
- The closest thing to what you're describing
- Covers races from Senate down to school board with candidate profiles
- 100,000+ government positions in their database
- BUT: Has QA issues (bugs sitting for months), data handling concerns from former employees, and pivoted primarily to B2B (CivicEngine API at ~$5K/year for orgs)
- No candidate self-service profiles -- BallotReady's team researches and builds profiles

**Ballotpedia** (ballotpedia.org)
- The "Wikipedia of politics" -- 6-8M monthly visits
- Great reference content but explicitly acknowledges it CANNOT cover all 500,000+ local offices
- No election reminders, no notifications, no candidate matching
- Dense, reference-style -- not designed for casual or younger voters
- 61% bounce rate suggests many users don't find what they need

**Vote.org**
- The registration powerhouse -- 8.3M users, 2.2M registrations in 2024
- But it's purely logistics. No candidate profiles, no matching, no local candidate info
- Revenue crashed from $18.5M (2020) to $3.3M (2021) -- extreme cycle dependency

**VOTE411** (League of Women Voters)
- 9.19M users in 2024, covers ~56,000 candidates across ~29,000 races
- Unique feature: candidates fill out their own questionnaires (similar to your self-service concept)
- BUT: Depends entirely on local LWV chapter volunteers -- wildly inconsistent coverage
- Many candidates simply don't participate, leaving gaps
- No mobile app, no matching algorithm, limited notifications

**iSideWith** (isidewith.com)
- 81M+ cumulative quiz-takers -- the gold standard for political matching
- Rare example of a profitable civic tech company (ad-supported + candidate data tools)
- BUT: Primarily federal/state. Almost zero local coverage. No school board, no municipal
- No voter registration, no polling locations, no election reminders

#### Tier 2 -- Significant Players

**TurboVote** (Democracy Works)
- Best-in-class for hyper-local election reminders
- Users turn out at 79% vs 64% national average
- BUT: No candidate information at all -- purely logistics and reminders

**ActiVote** (activote.net)
- Claims coverage from President to school board with political alignment tools
- BUT: App store reviews complain candidate info is "limited" -- just external links, not in-app profiles
- Small user base, unclear sustainability

**We Vote** (wevote.us)
- Open-source, covers all ballot levels, social endorsement model
- BUT: Tiny user base, relies entirely on volunteers, classic network effect problem

#### Tier 3 -- Niche Tools

Resistbot (advocacy/letter-writing), GovTrack (federal legislation only), Vote Smart (federal/state only, financial struggles), BallotTrax (mail ballot tracking only), Rock the Vote (registration only)

### The Feature Gap Matrix

| Feature You Want | Who Does It? | Quality |
|---|---|---|
| Track local elections | BallotReady, VOTE411 | Partial coverage |
| Candidate self-service profiles | VOTE411 (questionnaires) | Depends on candidate participation |
| Preference matching | iSideWith | Federal/state only, not local |
| Where/when/how to vote | Vote.org, TurboVote | Good, but no candidate info |
| Election notifications | TurboVote | Good, but no candidate context |
| Map of upcoming elections | None comprehensively | Major gap |
| Preference-based notifications | None | Does not exist |

**The key finding: No single app combines all of these features.** Users today must cobble together 3-5 different tools. Your vision of a unified experience targeting local elections specifically is a genuine gap.

---

## PART 3: THE HARD TRUTHS -- WHY THIS IS DIFFICULT

### Challenge 1: The Data Problem (Severity: Critical)

**There is no central database of local elections in the United States.**

Elections are administered by **10,000+ separate jurisdictions** -- 3,069 counties plus municipalities, townships, and special districts. Each has its own formats, reporting standards, and publication methods.

- Detroit's voter data uses precinct numbers 1-502, while ballot rejection data from the same county uses a five-digit code from 01261 to 07415. Same election, same office, incompatible datasets.
- Data arrives as shapefiles, PDFs, JPGs, paper lists, or sometimes exists "only in a local official's head"
- The Google Civic Information API **shut down its Representatives endpoint on April 30, 2025**
- OpenSecrets API was **discontinued on April 15, 2025**

**Available data sources and their limits:**

| Source | Coverage | Cost | Limitation |
|---|---|---|---|
| Google Civic Information API | 40+ states, inconsistent local | Free | Representatives API killed |
| Democracy Works Elections API | Nationwide, school board+ | Paid | Excludes jurisdictions under 5K population |
| Ballotpedia API | Extensive but not exhaustive | Paid | Not all 500K offices |
| Vote Smart API | Federal and state | Free | Limited local coverage |
| WeVote (open source) | Aggregates 6+ sources | Free | Still has significant gaps |

**Bottom line:** You'll need to aggregate from 6+ data sources AND manually collect data for jurisdictions with no digital presence. This is not a "build once" problem -- it's a permanent, expensive operational cost.

*Sources: Princeton elections data guide, Nature Scientific Data, Union of Concerned Scientists, NIST, Voting Information Project*

### Challenge 2: The Business Model Problem (Severity: Critical)

Civic tech is one of the hardest sectors in technology to monetize. The Knight Foundation studied the entire field and concluded: **few civic tech startups have identified repeatable revenue sources that fully cover costs.**

**What won't work:**
- **VC-funded consumer app** -- Brigade burned $40-50M and died. Consumer civic engagement tools don't produce venture returns.
- **Subscriptions** -- Users expect civic information to be free. Every major platform is free.
- **Pure advertising** -- Insufficient scale with seasonal traffic. Political ads create bias perception.

**What might work:**
- **Nonprofit + Grants** -- Most common path. Knight Foundation, Democracy Fund, Omidyar Network fund civic tech. Risk: perpetual grant dependency.
- **B2B data/tools** -- Sell election data and embeddable tools to nonprofits, media, and brands (BallotReady's model). Best path to actual revenue.
- **Lean candidate tools** -- iSideWith's model: candidate advertising and data products. Legally complex but proven. Keep costs extremely low.
- **Government SaaS** -- OpenGov ($1.8B valuation) and CivicPlus ($290M acquisition) prove selling to government works. But requires pivoting from voter-facing to government-operational tools.

### Challenge 3: The Election Cycle Problem (Severity: High)

This is the structural killer. Engagement follows a dramatic boom-bust cycle:

- Vote.org: Revenue dropped from $18.5M to $3.3M (2020 to 2021) -- a **6x decline**
- iSideWith: 3-5M monthly uniques during elections, a fraction in off-years
- Civic engagement orgs describe funders "rushing to register voters then abandoning support"
- 80% of civic tech orgs lasting 10+ years have had funding crises, 60% furloughed staff, 50% considered closing

You need a strategy for what users do with your app when there's no election for 18 months.

### Challenge 4: The Legal Landscape (Severity: Moderate -- Manageable)

**Good news:** The FEC has specifically blessed political matching apps:
- **FEC AO 2015-12 (Ethiq):** A for-profit company may match users with candidates based on political views. This is analogous to a voter guide and is permissible.
- **FEC AO 2014-07 (Crowdpac):** Websites may use public data to match donors to candidates.

**Watch out for:**
- If candidates pay for promoted profiles, you must offer advertising at "usual and normal" market rates to ALL candidates equally. Discounting for some = potential in-kind contribution violation.
- State-by-state political advertising disclosure laws vary widely (disclaimers, record-keeping)
- Political preference data is highly sensitive under CCPA/CPRA. California's CPRA has specific rules about automated decision-making -- directly relevant to your matching algorithm.
- The FEC regulates federal candidates. State and local candidates are governed by 50 different state election law frameworks.

### Challenge 5: Technical Complexity (Severity: High)

- **500,000+** elected positions to track across **10,000+** jurisdictions
- District boundaries change via redistricting (decennial), court orders (ongoing), and municipal annexations (continuous)
- Polling locations change weeks before elections
- No central notification system when candidates file, withdraw, or are elected
- School board elections alone: ~13,000 districts, ~80,000+ seats

---

## PART 4: THE CIVIC TECH GRAVEYARD -- LESSONS FROM THE DEAD

### Major Failures

| Project | Funding | What Happened | Key Lesson |
|---|---|---|---|
| **Brigade** (Sean Parker) | $40-50M | Built a "civic social network." Social features bred toxicity. Multiple pivots destroyed user trust. Dead by 2019. | Money can't buy product-market fit. Social + politics = toxicity. |
| **Crowdpac** | $16M | Started nonpartisan, then suspended all Republican accounts. Lost remaining funding. Dead 2019. | The nonpartisan trap: staying neutral limits fundraising, going partisan alienates half your users. |
| **Causes** | 200M users (Facebook) | Entirely dependent on Facebook. Lost users when FB changed algorithms. Assets sold. | Platform dependency is fatal. |
| **Votizen** | Unknown | Social voting recommendations. Too complex. Absorbed into Brigade. | Keep it simple. |
| **Shadow Inc** | $60K contract | Iowa caucus app crashed on election night. National embarrassment. | Election infrastructure demands rigorous engineering. Trust is destroyed instantly. |
| **Localocracy** | Unknown | Local civic platform. Acqui-hired by HuffPost. Product killed. | Acqui-hires destroy civic products. |
| **ElectNext** | Unknown | Candidate matching tool. Acqui-hired by Change.org. Product killed. | Same pattern. |

### What Survivors Have In Common

Platforms lasting 10+ years (Ballotpedia, Vote Smart, Rock the Vote, GovTrack) share:
1. **Narrow, well-defined missions** -- they do one thing well
2. **Diversified nonprofit funding** -- not dependent on one source
3. **Low operational costs** -- lean teams
4. **Strong institutional relationships**
5. **Reference-quality evergreen content**

---

## PART 5: YOUR SPECIFIC FEATURES -- FEASIBILITY ASSESSMENT

### Feature 1: Track Local Elections
**Feasibility: Hard but doable with constraints**
Start with a subset of cities/states. Democracy Works Elections API covers jurisdictions over 5K population. You'll need to build a data pipeline from multiple sources. Full national coverage will take years and significant capital.

### Feature 2: Candidate Self-Service Profiles
**Feasibility: Moderate -- but participation is the bottleneck**
VOTE411 already does this via questionnaires. Their experience: many candidates simply don't participate, especially in low-profile races. You'll need to make it dead-simple for candidates AND provide value to them (analytics, voter reach) to incentivize participation. Consider pre-populating profiles from public data and letting candidates claim/enhance them.

### Feature 3: Where/When/How to Vote + Maps
**Feasibility: Moderate**
Polling location and registration data is available through Google Civic API, Vote.org's tools, and state SOS websites. A map of upcoming elections is technically doable but requires the election data pipeline from Feature 1.

### Feature 4: Preference Matching + Notifications
**Feasibility: Moderate-to-Hard**
iSideWith proves the matching concept works and is legally cleared (FEC AO 2015-12). The challenge is having enough candidate data at the local level for the algorithm to work. If candidates don't fill out profiles, matching doesn't function. This creates a chicken-and-egg problem.

### Feature 5: Preference-Based Election Notifications
**Feasibility: This is genuinely novel**
No existing platform does this. TurboVote sends reminders about elections near you, but not filtered by political alignment. This could be a strong differentiator -- "Never miss an election that matters to your values."

---

## PART 6: STRATEGIC RECOMMENDATIONS

### What I'd Do If This Were My Project

**1. Start Hyper-Local, Not National**
Pick ONE metro area. Build comprehensive coverage for every race in that metro -- city council, school board, water district, everything. Prove the model works in one place before expanding. National coverage on day one is how you burn through capital and die.

**2. Solve the Candidate Participation Problem First**
Your entire value proposition depends on candidates creating profiles. Before building the consumer app, validate that local candidates will actually use a self-service platform. Talk to 50+ local candidates. Find out what would make them participate. Consider: free campaign analytics, voter reach metrics, or the ability to target voters who match their platform.

**3. Build for Year-Round Value, Not Just Elections**
The cycle problem kills civic tech. Consider adding:
- Local government meeting tracking (city council votes, school board decisions)
- "Report card" features on elected officials between elections
- Community issue tracking and discussion
- Integration with local news

**4. Choose a Sustainability Model Early**
Don't punt on monetization. Three realistic paths:
- **Nonprofit with diversified grants** -- Apply to Knight Foundation, Democracy Fund, Omidyar Network early
- **B2B data tools** -- Build an API and sell election data to news orgs, nonprofits, and civic brands
- **Candidate-side SaaS** -- Charge candidates for enhanced profiles and analytics (legal under FEC AO 2015-12 if offered equally to all)

**5. Don't Build Social Features**
Brigade's failure proves that social + politics = toxicity. Keep the app informational and functional. Don't add comments, debates, or discussion forums. The moment you do, you inherit a moderation nightmare.

**6. Open Source the Data Layer**
WeVote's approach -- open source with volunteer contributors -- is smart for a data-intensive civic project. You'll attract volunteer developers who care about democracy, reduce costs, and build trust through transparency.

**7. Partner Aggressively**
- Local news organizations (they need election data, you need distribution)
- League of Women Voters chapters (they have volunteers and credibility)
- Universities (student engagement programs)
- Local government offices (they want higher turnout)

---

## PART 7: HONEST VERDICT

### Will This Work?

**The need is absolutely real.** The data is unambiguous: local election engagement is broken, the information gap is the primary cause, and no existing product fully solves this.

**But "real need" ≠ "viable business."** The civic tech graveyard is full of products that addressed real needs. The challenges are:

1. **Data acquisition and maintenance** -- This is a permanent, expensive operational cost with no shortcut
2. **Candidate participation** -- Your features only work if candidates use the platform
3. **Engagement between elections** -- Usage will crater between cycles unless you solve this
4. **Monetization** -- Users won't pay, ads create bias perception, and grants are competitive
5. **Competition** -- BallotReady and VOTE411 cover some of this already, even if imperfectly

### The Path Forward

This has the best chance of working if you:
- Accept it may need to be a nonprofit or hybrid model, not a VC-scale startup
- Start with one metro area and prove the concept before expanding
- Validate candidate participation before building the consumer product
- Build year-round value beyond just elections
- Keep the team small and costs low
- Pursue grants and B2B revenue simultaneously
- Partner with existing organizations rather than competing with them

The worst way to approach this is to raise $5M, try to cover the whole country on day one, and assume users will come because the product is good. That's how Brigade, Crowdpac, and a dozen others died.

The best way is to build something small that works brilliantly for one community, prove that it changes behavior, and grow from there.

---

## SOURCES

### Market Data & Voter Behavior
- Portland State University "Who Votes for Mayor" study (pdxscholar.library.pdx.edu)
- Carnegie Corporation voter turnout visualization
- Knight Foundation "100 Million Project" and "Overcoming the Hurdles" reports
- CIRCLE at Tufts University (2022 and 2024 election data)
- MAP "A Silenced Generation" Report (January 2024)
- Nonprofit VOTE and National Civic League
- US Census Bureau 2024 voting data
- Brookings Institution 2022 turnout analysis

### Competitive Landscape
- BallotReady (ballotready.org, organizations.ballotready.org)
- Ballotpedia (ballotpedia.org)
- Vote.org 2024 Impact Report
- VOTE411 / League of Women Voters (vote411.org)
- iSideWith (isidewith.com)
- TurboVote / Democracy Works (democracy.works)
- ActiVote (activote.net), We Vote (wevote.us)
- GoodParty.org, Resistbot, GovTrack, BallotTrax
- Civic Tech Field Guide Graveyard (civictech.guide/graveyard)

### Legal & Technical
- FEC Advisory Opinion 2015-12 (Ethiq) and 2014-07 (Crowdpac)
- Google Civic Information API documentation and shutdown notice
- NIST Election Results Reporting (SP 1500-100)
- Voting Information Project (votinginfoproject.org)
- Redistricting Data Hub
- California CCPA/CPRA regulations
- Brennan Center redistricting litigation tracker

### Business Model & Funding
- Knight Foundation "Scaling Civic Tech" and "Emergence of Civic Tech" reports
- Temerity Capital Partners "Why No One Invests in CivicTech"
- GovTech market data (industryresearch.biz, govtech.com)
- Verified Market Research voting software market report
- Crunchbase data on civic tech investments
- OpenGov, CivicPlus, Nextdoor financial data
