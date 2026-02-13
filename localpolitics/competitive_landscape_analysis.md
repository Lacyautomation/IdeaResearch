# Competitive Landscape Analysis: U.S. Local & Mid-Level Election Tracking Apps/Platforms

**Research Date:** February 13, 2026
**Scope:** All major apps, platforms, and tools that help U.S. voters track local, state, and mid-level elections

---

## TABLE OF CONTENTS

1. [Major Active Platforms (Tier 1)](#tier-1)
2. [Significant Active Platforms (Tier 2)](#tier-2)
3. [Niche / Specialized Tools (Tier 3)](#tier-3)
4. [Campaign-Side Tools (Not Voter-Facing)](#campaign-side)
5. [Failed / Shut Down / Pivoted Platforms](#failed)
6. [Feature Comparison Matrix](#matrix)
7. [Key Gaps in the Market](#gaps)
8. [Failure Pattern Analysis](#failure-patterns)

---

## <a name="tier-1"></a>1. MAJOR ACTIVE PLATFORMS (TIER 1)

### 1.1 BallotReady (CivicEngine)
- **URL:** https://www.ballotready.org / https://organizations.ballotready.org
- **Founded:** 2015 (Chicago, IL)
- **What it does:** Nonpartisan voter guide covering every race from U.S. Senate down to school board. Users enter their address and get a personalized ballot with candidate profiles, issue stances, endorsements, and ballot measures. Also offers a "Ballot Engine" (embeddable widget) for partner organizations via CivicEngine API.
- **Coverage depth:** Federal, state, county, municipal, school board, judicial, special district -- one of the deepest local coverage sets available. Covers 100,000+ government positions.
- **Popularity:** Raised $4.95M in funding. MIT researchers found users are 20% more likely to vote. Specific download numbers not publicly disclosed. 300,000+ officeholder records in database.
- **Monetization:** Free for voters. Revenue from CivicEngine API/data licensing to organizations (pricing starts at ~$5,000/year). Data sales to government agencies. Foundation grants.
- **Key features provided:**
  - Voter registration help: YES
  - Polling location info: YES
  - Election reminders: YES
  - Candidate matching/alignment: YES (issue-based filtering)
  - Local candidate profiles: YES (strongest feature)
  - Notification systems: YES
- **Weaknesses & complaints:**
  - Former employees report lack of QA processes; major bugs sit for months unresolved
  - Allegations of user data being sent to customers from opposite political parties (data handling concerns)
  - Employee compensation rated 2.7/5 on Glassdoor (talent retention risk)
  - Multi-language support is broad (9 languages) but quality may vary
  - API pricing ($5,000+) is prohibitive for small organizations
- **Languages:** Arabic, Chinese (Simplified), English, French, Hindi, Korean, Russian, Spanish, Vietnamese

---

### 1.2 Ballotpedia
- **URL:** https://ballotpedia.org
- **Founded:** 2007 (Middleton, WI) -- operated by the Lucy Burns Institute (501(c)(3))
- **What it does:** Nonpartisan online political encyclopedia. The "Wikipedia of American politics." Provides exhaustive reference information on candidates, elections, ballot measures, courts, and government bodies at all levels. Also offers a "My Vote" smartphone app and embeddable "Sample Ballot Lookup" tool.
- **Coverage depth:** Federal, state, county, municipal, school board (top 200 largest districts + all school boards in 25 states), judicial. However, does NOT cover all ~500,000 local elected offices.
- **Popularity:** 6-8 million monthly website visits (SimilarWeb, 2024). #2,100 ranked site in the U.S. Used by journalists, researchers, educators, and voters nationwide.
- **Monetization:** ~65-70% donations (including major funding from DonorsTrust/Donors Capital Fund -- over $30M since 2013). Digital ad sales. Premium research services. API access fees. Revenue ~$5.37M (2019 figure).
- **Key features provided:**
  - Voter registration help: Links to state registration
  - Polling location info: Via sample ballot tool
  - Election reminders: NO (not a core feature)
  - Candidate matching/alignment: NO (reference only, not a quiz/matching tool)
  - Local candidate profiles: YES (encyclopedia-style entries)
  - Notification systems: NO
- **Weaknesses & complaints:**
  - Local coverage remains incomplete -- only covers school boards in top 200 districts + 25 states, not all 500,000+ local offices
  - Funding transparency concerns: significant funding from conservative-aligned donor networks (DonorsTrust) despite nonpartisan positioning
  - Not designed for casual voters -- dense, reference-style content
  - App privacy is strong (no account required) but the app is relatively basic compared to the website
  - No election reminders or push notifications
  - Bounce rate of ~61% suggests many users don't find what they need quickly

---

### 1.3 Vote.org
- **URL:** https://www.vote.org
- **Founded:** 2008 (originally as Long Distance Voter, rebranded 2016 with Y Combinator backing)
- **What it does:** The largest 501(c)(3) nonpartisan voter registration and GOTV technology platform. Primary focus is on voter registration, absentee ballot requests, polling place lookup, and election reminders. NOT a candidate information platform.
- **Coverage depth:** Voter logistics in all 50 states + DC. "See What's On Your Ballot" tool covers federal, statewide, and select city-level races. Does NOT provide deep local candidate profiles.
- **Popularity:** 40+ million website visits in 2024. 8.3 million people used tools in 2024. 2.2 million voters registered in 2024 (majority under 25). 87 million voter outreach touchpoints in 2024. 100+ celebrity partnerships.
- **Monetization:** Donor-funded 501(c)(3). Revenue spiked to $18.5M in 2020, dropped to ~$3.3M in 2021 (election cycle dependency). Y Combinator backing. Also offers Vote.org+ paid tools for partner organizations (endorsement features, embeddable widgets).
- **Key features provided:**
  - Voter registration help: YES (core feature -- strongest in market)
  - Polling location info: YES
  - Election reminders: YES
  - Candidate matching/alignment: NO
  - Local candidate profiles: MINIMAL (ballot listing, not profiles)
  - Notification systems: YES (text/email reminders)
- **Weaknesses & complaints:**
  - Revenue is extremely election-cycle dependent (6x drop from 2020 to 2021)
  - "See What's On Your Ballot" tool is limited to select cities for local coverage
  - Not a candidate research tool -- users must go elsewhere for candidate info
  - Focused heavily on registration/logistics, not informed voting

---

### 1.4 VOTE411 (League of Women Voters)
- **URL:** https://www.vote411.org
- **Founded:** 2006, operated by the League of Women Voters Education Fund
- **What it does:** Nonpartisan voter guide providing customized ballot information, candidate questionnaire responses, registration info, and voting logistics. Candidates themselves fill out questionnaire responses, giving direct first-person answers.
- **Coverage depth:** All 50 states + DC. In 2024, covered nearly 56,000 candidates across nearly 29,000 races. Covers federal, state, county, municipal, and school board races -- though down-ballot depth varies by location depending on local LWV chapter capacity.
- **Popularity:** 9.19 million users visited in 2024. ~250,000 Spanish-speaking users. Multiple national awards over 15+ years. No mobile app (web-only as of research date).
- **Monetization:** Funded entirely by League of Women Voters (nonprofit). No ads. No data sales. No premium tier.
- **Key features provided:**
  - Voter registration help: YES (with deadlines for regular, mail-in, early voting)
  - Polling location info: YES
  - Election reminders: YES
  - Candidate matching/alignment: NO (shows candidate responses, no matching algorithm)
  - Local candidate profiles: YES (via candidate questionnaires -- quality depends on candidate participation)
  - Notification systems: LIMITED
- **Weaknesses & complaints:**
  - Coverage quality depends on local LWV chapter volunteers -- inconsistent across regions
  - Candidate questionnaire responses are voluntary; many candidates don't participate, leaving gaps
  - No native mobile app
  - In 2024, added campaign finance info for federal candidates only
  - No matching/quiz feature to help undecided voters
  - Bilingual only (English/Spanish) -- limited compared to BallotReady's 9 languages
  - UI is functional but not modern/engaging for younger voters

---

### 1.5 iSideWith
- **URL:** https://www.isidewith.com
- **Founded:** 2012
- **What it does:** Political quiz/matching platform. Users answer questions on policy issues and get matched to political parties and candidates based on alignment. Also provides voter guides, polling data, and discussion forums. Covers elections in multiple countries.
- **Coverage depth:** Primarily federal and state candidates. Local/municipal coverage is limited. Does NOT provide deep school board or special district coverage.
- **Popularity:** 81+ million users worldwide (cumulative). Widely used in schools/classrooms. Described as "world's most popular voting guide."
- **Monetization:** Appears to be ad-supported (the site displays advertising). No premium subscription publicly documented. Business model details are not publicly disclosed.
- **Key features provided:**
  - Voter registration help: NO
  - Polling location info: NO
  - Election reminders: NO
  - Candidate matching/alignment: YES (core feature -- strongest in market)
  - Local candidate profiles: LIMITED (federal and state focus)
  - Notification systems: NO
- **Weaknesses & complaints:**
  - App requires repeated manual sign-in
  - No Google sign-in on mobile app (available on web only)
  - Limited ways to connect with other users (discussions only, no profile search)
  - Minimal local election coverage -- not useful for school board, municipal, judicial races
  - Quiz methodology may oversimplify complex policy positions
  - Cumulative user count (81M) may be misleading -- unclear how many are active/returning

---

## <a name="tier-2"></a>2. SIGNIFICANT ACTIVE PLATFORMS (TIER 2)

### 2.1 Resistbot
- **URL:** https://resist.bot
- **Founded:** 2017
- **What it does:** SMS/text-based civic engagement tool. Users text "RESIST" to 50409 and can compose and send letters (delivered as fax, postal mail, or email) to elected officials. Also offers voter registration confirmation, polling place lookup, town hall finder, and AI-assisted letter drafting (COAUTHOR feature).
- **Coverage depth:** Contacts officials at federal, state, and local levels. Not an election information tool -- focused on advocacy/communication.
- **Popularity:** 9.7+ million users. 500+ million texts exchanged. 33 million letters delivered to officials. App rating 4.5/5.
- **Monetization:** 501(c)(4) nonprofit. Funded by 24,000+ small-dollar donations. Premium membership (bonus coins, skip donation requests, morning news, higher daily letter limits, merch discounts). Each nationwide push costs ~$40,000.
- **Key features provided:**
  - Voter registration help: YES (confirmation/checking)
  - Polling location info: YES
  - Election reminders: LIMITED
  - Candidate matching/alignment: NO
  - Local candidate profiles: NO
  - Notification systems: YES (text-based)
- **Weaknesses & complaints:**
  - Shifted from custom messaging to pre-scripted messages -- users say this makes it "worthless"
  - Only shows "two random petitions" -- limited campaign selection
  - Not iPad-compatible
  - Not an election information tool -- cannot help voters research candidates
  - Perceived as left-leaning despite nonpartisan positioning (name "Resistbot" emerged during Trump resistance)

---

### 2.2 TurboVote (by Democracy Works)
- **URL:** https://turbovote.org / https://www.democracy.works
- **Founded:** 2012 (Democracy Works founded 2010)
- **What it does:** Registration assistance, mail-in ballot assistance, election reminders, and personalized help desk. Sends customized text and email reminders about upcoming elections. For users needing to register or vote by mail, TurboVote provides paperwork plus a stamped, addressed envelope.
- **Coverage depth:** All levels -- notably praised for "picking up on hyper-local elections." One of the few services that sends reminders for local/special elections, not just federal.
- **Popularity:** 14+ million voters supported since 2012. ~200 partner organizations in 2024. Users turned out at 79% rate in 2024 vs. 64% national average. Youth users (under 25) turned out at 72% vs. 56% national rate. Partnerships with TikTok and Anthropic/Claude in 2024.
- **Monetization:** Nonprofit funded by left-of-center foundations (Knight Foundation, Democracy Fund, MacArthur Foundation, Rockefeller Brothers Fund, Pew Charitable Trusts). Also offers Elections API (launched January 2024) for institutional partners.
- **Key features provided:**
  - Voter registration help: YES (core feature)
  - Polling location info: YES
  - Election reminders: YES (core feature -- strongest for hyper-local)
  - Candidate matching/alignment: NO
  - Local candidate profiles: NO
  - Notification systems: YES (text + email, highly personalized)
- **Weaknesses & complaints:**
  - No candidate information -- purely a logistics/reminder tool
  - Institutional/campus-focused -- individual users may not discover it organically
  - Funded by left-of-center foundations, which may affect perception of nonpartisanship
  - Not a standalone consumer app -- works through partner organizations

---

### 2.3 GovTrack.us
- **URL:** https://www.govtrack.us
- **Founded:** 2004
- **What it does:** Tracks legislation, votes, and activity in the U.S. Congress. Allows users to follow specific bills, Members of Congress, and committees. Provides email alerts. Added White House/executive order tracking in 2025.
- **Coverage depth:** FEDERAL ONLY. Congress (House + Senate) + White House (as of 2025). No state or local coverage.
- **Popularity:** 7 million visitors per year. Used by tens of millions over its 20+ year history. Absorbed OpenCongress traffic when that platform shut down.
- **Monetization:** Originally personal project of Joshua Tauberer. Now a civic project. Funded by advertising and donations. Open data API.
- **Key features provided:**
  - Voter registration help: NO
  - Polling location info: NO
  - Election reminders: NO
  - Candidate matching/alignment: NO
  - Local candidate profiles: NO
  - Notification systems: YES (email alerts for bills/votes)
- **Weaknesses:** Federal only -- no local election value. Legislative tracking, not election tracking.

---

### 2.4 Vote Smart (JustFacts)
- **URL:** https://justfacts.votesmart.org / https://www.votesmart.org
- **Founded:** 1988 (as Project Vote Smart)
- **What it does:** Nonpartisan research platform providing candidate biographical info, issue positions (via "Political Courage Test"), voting records, campaign finances, interest group ratings, and public statements. Also offers VoteEasy matching tool.
- **Coverage depth:** Federal and state. Some local coverage but not comprehensive for municipal/school board.
- **Popularity:** Endorsed by former Presidents Carter and Ford. Used by Bing, USA Today, National Journal. Specific traffic numbers not publicly available.
- **Monetization:** Nonprofit funded by individual donations and foundation grants. Data subscription program. Voter's Research Hotline (1-888-VOTE-SMART).
- **Key features provided:**
  - Voter registration help: NO
  - Polling location info: NO
  - Election reminders: NO
  - Candidate matching/alignment: YES (VoteEasy tool)
  - Local candidate profiles: LIMITED (primarily federal/state)
  - Notification systems: NO
- **Weaknesses & complaints:**
  - Financial difficulties: laid off 6 employees in 2014, sold its Montana ranch HQ in 2016
  - Leadership transition in 2022 (new president Kyle Dell)
  - "Political Courage Test" has low candidate participation rates
  - Local/municipal coverage is thin
  - Website feels dated compared to competitors

---

### 2.5 BallotTrax
- **URL:** https://ballottrax.com
- **Founded:** 2009 (by i3Logix)
- **What it does:** Mail ballot tracking service. Voters receive notifications (email, SMS, or voice) about the status of their mail-in/absentee ballots -- from printed, to mailed, to received, to counted. Think "package tracking for your ballot."
- **Coverage depth:** Available in 15+ states. Statewide in Colorado, Nevada, North Carolina, Georgia (all 159 counties). 25 California counties. Individual counties in 10+ other states.
- **Popularity:** Tracked 60+ million ballots since 2009. Used by 25 states in 2020 election.
- **Monetization:** Government contracts (B2G model). Cost to taxpayers is a few cents per ballot tracked. Free to voters. Contracted directly by Secretaries of State and county election offices.
- **Key features provided:**
  - Voter registration help: NO
  - Polling location info: NO
  - Election reminders: YES (ballot status alerts)
  - Candidate matching/alignment: NO
  - Local candidate profiles: NO
  - Notification systems: YES (core feature -- email, SMS, voice)
- **Weaknesses & complaints:**
  - Only available in participating states/counties -- not universal
  - Only tracks mail-in/absentee ballots -- no help for in-person voters
  - Some voter confusion reported (CalMatters reported BallotTrax messages confused some voters)
  - Not a voter information tool -- purely logistics
  - Availability depends on government adoption, not user choice

---

### 2.6 ActiVote
- **URL:** https://www.activote.net
- **App Store:** iOS and Android
- **What it does:** All-in-one voting app that shows upcoming elections and candidates at local, state, and federal levels. Users can participate in polls, review bills/legislation, determine political alignment, and see all officials from President to school board. Also conducts its own polling (AAPOR-compliant).
- **Coverage depth:** Federal, state, local, school board -- claims full coverage down to local school board.
- **Popularity:** Specific download numbers not publicly available. Featured by ABC News/FiveThirtyEight for its polling methodology. Now available in Spanish.
- **Monetization:** No ads. Does not share personal data. Monetization model unclear -- possibly foundation-funded or seeking sustainable model.
- **Key features provided:**
  - Voter registration help: YES
  - Polling location info: YES
  - Election reminders: YES
  - Candidate matching/alignment: YES (political spectrum placement)
  - Local candidate profiles: LIMITED (links to external sources rather than in-app profiles)
  - Notification systems: YES
- **Weaknesses & complaints:**
  - Users complain that candidate information is "limited" -- just links to external sites, not in-app summaries
  - "Was hoping the app would provide at least a summary of candidates and their stances on issues. Instead there's just links taking you away from the app"
  - Relatively small user base compared to major platforms
  - Unclear long-term sustainability without a visible revenue model

---

## <a name="tier-3"></a>3. NICHE / SPECIALIZED TOOLS (TIER 3)

### 3.1 IssueVoter
- **URL:** https://issuevoter.org
- **What it does:** Tracks congressional legislation and lets users vote on bills, sending their opinions directly to lawmakers. Provides nonpartisan bill summaries and tracks how often representatives vote the way users want (personal scorecard).
- **Coverage:** FEDERAL ONLY (Congress)
- **Popularity:** 5+ million alerts sent. Active in all 435 Congressional Districts. Apple Intelligence integration for AI bill analysis.
- **Monetization:** Nonprofit (FFWD accelerator participant)
- **Weaknesses:** Federal only. Not an election tool -- focuses on legislation tracking between elections.

### 3.2 5 Calls
- **URL:** https://5calls.org
- **What it does:** Provides phone numbers, background info, and calling scripts to help users call their Congressional representatives about current issues. Tracks which reps you've called and about which issues.
- **Coverage:** FEDERAL ONLY (Congress)
- **Popularity:** 10+ million calls made through platform. Surge in usage in early 2025 (Washington Post coverage). iOS and Android apps.
- **Monetization:** Donation-funded nonprofit
- **Weaknesses:** Federal only. Phone-call focused -- not useful for election research.

### 3.3 Democracy.io
- **URL:** https://democracy.io
- **What it does:** EFF-backed open-source tool to email Members of Congress. Enter address, select representatives, write one message, sends to all.
- **Coverage:** FEDERAL ONLY (House + Senate)
- **Popularity:** Still active (GitHub activity through 2025). Relatively niche. Maintained by EFF, Sunlight Foundation, and Action Network.
- **Monetization:** Open source / nonprofit (AGPL licensed)
- **Weaknesses:** Federal only. Very narrow functionality (just email sending). CAPTCHA issues when Congressional websites change. Not an election or candidate information tool.

### 3.4 Rock the Vote
- **URL:** https://www.rockthevote.org
- **What it does:** Voter registration platform, election reminders, absentee ballot tools, and civics education. Strong brand recognition among younger voters.
- **Coverage:** All 50 states. Registration-focused, not candidate info.
- **Popularity:** 14+ million voter registrations processed. Available in 13 languages. Mobile-friendly. Pre-registration for 16-17 year olds.
- **Monetization:** Nonprofit. Also offers embeddable civic tech tools for partner organizations.
- **Weaknesses:** Registration/logistics only -- no candidate research. Brand may feel dated to Gen Z.

### 3.5 We Vote
- **URL:** https://wevote.us
- **What it does:** Open-source digital voter guide where users can see endorsements from friends, organizations, and campaigns in one place. Filter by issues you care about and see candidate scores based on trusted sources.
- **Coverage:** Attempts to cover all ballot levels including local.
- **Popularity:** 100+ volunteer contributors on GitHub. 12,000+ volunteer hours donated. Relatively small user base.
- **Monetization:** Dual nonprofit structure. Entirely volunteer/donation funded.
- **Weaknesses:** Small team and user base. Relies on volunteer labor for data. Social endorsement model requires friends to also use the platform (network effect problem).

### 3.6 GoodParty.org
- **URL:** https://goodparty.org
- **Founded:** Recent (2020s)
- **What it does:** Platform specifically for independent and nonpartisan candidates running for LOCAL office. Provides AI-powered campaign tools, voter data, expert advisors, and grassroots organizing features.
- **Coverage:** Local and state elections specifically -- school board, city council, mayor, state legislature.
- **Popularity:** In 2024, 6,206 independent candidates used the platform, earning 39.3 million votes with a 50.3% win rate. Won races in 47 states + DC.
- **Monetization:** Free and low-cost tools for candidates. Organizational funding model unclear.
- **Weaknesses:** Campaign-side tool, not voter-facing. Only serves independent/nonpartisan candidates, not the full field. Not useful for voters researching all candidates.

### 3.7 HeadCount
- **URL:** https://www.headcount.org
- **What it does:** Voter registration at concerts and live events. Real-time registration status checks. Follow-up with geo-targeted GOTV emails and texts.
- **Coverage:** All states. Registration only, no candidate info.
- **Monetization:** Nonprofit
- **Weaknesses:** Event-dependent model. No candidate research. Niche audience (concert-goers).

---

## <a name="campaign-side"></a>4. CAMPAIGN-SIDE TOOLS (Not Voter-Facing)

These tools are relevant to the competitive landscape but serve campaigns/organizations rather than voters directly:

| Platform | What It Does | Notes |
|----------|-------------|-------|
| **Civitech** | Voter registration data, precinct targeting, peer-to-peer texting for progressive campaigns | Austin, TX startup. Investment from A.R.I. in 2024. |
| **Impactive** (fka Outvote) | Digital organizing hub for progressive campaigns -- texting, calling, relational organizing | Y Combinator backed. Billions of messages sent. Still active. |
| **Reach** | Canvassing app for progressive campaigns | Not voter-facing. |

---

## <a name="failed"></a>5. FAILED / SHUT DOWN / PIVOTED PLATFORMS

This section is critical context for understanding what does and doesn't work in this market.

### 5.1 Brigade (Sean Parker) -- FAILED
- **Years active:** 2014-2019
- **Funding:** ~$40-50 million from Sean Parker
- **What it tried to do:** "Civic social network" to stimulate political debate and increase voter engagement
- **What happened:** Pivoted multiple times. Started as a debate platform, but openness led to toxicity (personal attacks, fewer participants). Pivoted to supporting social movements (like Causes). Never achieved user scale after two election cycles.
- **Why it failed:**
  - Product pivots destroyed user trust and clarity
  - "Debates" feature empowered aggressive voices, drove away constructive users
  - Silicon Valley bubble: engineers built clever algorithms but didn't check if anyone needed a centralized civic hub
  - People don't want "one site for generic political activity" (critic Micah Sifry)
- **Resolution:** Engineering team acqui-hired by Pinterest (2019). IP and Causes assets sold to Countable.
- **KEY LESSON:** Throwing money at civic tech doesn't guarantee adoption. Social features around politics breed toxicity.

### 5.2 Countable / Causes -- PIVOTED/FADED
- **Years active:** Countable ~2013-2020, Causes (Facebook era) ~2007-2019
- **What happened:** Causes grew to 200 million users as a Facebook app but couldn't sustain engagement independently. Countable acquired Causes + Brigade IP in 2019. Post-merger, relaunched as an enterprise platform for corporations and nonprofits. Consumer app (still listed as "Causes - Impact Your World") appears to have minimal recent updates and declining engagement.
- **Why it faded:**
  - Causes was dependent on Facebook's platform -- lost users when Facebook changed algorithms
  - Countable's enterprise pivot abandoned the consumer voter audience
  - Merger integration quality issues
- **KEY LESSON:** Platform dependency is fatal. Enterprise pivots may save the business but abandon the civic mission.

### 5.3 Voter's Edge (MapLight + LWVCEF) -- PARTNERSHIP ENDED
- **Years active:** 2014-2024
- **What it did:** Comprehensive California voter guide covering local candidates (city council, school board, special districts) with endorsements, funding sources, and editorials.
- **What happened:** The decade-long partnership between MapLight and the League of Women Voters of California ended in 2024/2025. LWV transitioned to VOTE411.
- **Impact:** CalMatters stepped in to fill the gap for California local ballot information.
- **KEY LESSON:** Partnership-dependent projects are fragile. When partners diverge, the tool dies.

### 5.4 OpenCongress -- SHUT DOWN
- **Years active:** ~2007-2016
- **What it did:** Open-source congressional tracking (bills, votes, committees)
- **What happened:** Shut down by the Sunlight Foundation. Traffic redirected to GovTrack.
- **Why it failed:** Parent organization (Sunlight Foundation) shifted priorities and couldn't justify maintaining a tool that duplicated GovTrack's functionality.
- **KEY LESSON:** Don't build what already exists. Differentiation matters.

### 5.5 Shadow Inc. (Iowa Caucus App) -- CATASTROPHIC FAILURE
- **Year:** 2020
- **What happened:** Iowa Democratic Party paid Shadow (a 6-month-old company) $60,000 to build a caucus results-reporting app. The app crashed on caucus night, causing days of delayed results and national embarrassment.
- **Why it failed:** Inadequate testing, rushed development, lack of oversight
- **KEY LESSON:** Election infrastructure requires rigorous engineering. Trust is paramount and easily destroyed.

### 5.6 Other Notable Failures
| Platform | What It Did | Why It Failed |
|----------|-------------|---------------|
| **Votizen** | Social recommendation engine for "who should I vote for" | Too complicated; competed with simpler general-purpose platforms |
| **Ruck.us** | Social network for voter information | Failed to gain users despite ample funding |
| **AskThem.io** | Open-source platform connecting citizens to representatives | Website disabled in 2018; lack of sustained funding/development |
| **Localocracy** | Local civic engagement | Acqui-hired by Huffington Post; product shut down |
| **ElectNext** | Candidate matching | Acqui-hired by Change.org; product shut down |
| **Hotsoup.com** | Political discussion platform | Failed to gain traction |
| **Speakout.com** | Civic engagement | Failed to gain traction |
| **Vote.com** | Voting/polling | Failed to sustain engagement |
| **VoterPal** (Voto Latino) | Voter registration app | Website (voterpal.org) appears defunct/hosting error |

---

## <a name="matrix"></a>6. FEATURE COMPARISON MATRIX

| Platform | Voter Reg | Polling Location | Reminders | Candidate Match | Local Profiles | Notifications | School Board | Municipal | Free |
|----------|:---------:|:----------------:|:---------:|:---------------:|:--------------:|:-------------:|:------------:|:---------:|:----:|
| **BallotReady** | Y | Y | Y | Y | Y | Y | Y | Y | Y |
| **Ballotpedia** | Link | Via tool | N | N | Y (partial) | N | Y (partial) | Y (partial) | Y |
| **Vote.org** | Y | Y | Y | N | N | Y | N | N | Y |
| **VOTE411** | Y | Y | Y | N | Y (if candidate participates) | Limited | Y (varies) | Y (varies) | Y |
| **iSideWith** | N | N | N | Y | N | N | N | N | Y |
| **Resistbot** | Y | Y | Limited | N | N | Y | N | N | Y* |
| **TurboVote** | Y | Y | Y | N | N | Y | Y (reminders) | Y (reminders) | Y |
| **GovTrack** | N | N | N | N | N | Y | N | N | Y |
| **Vote Smart** | N | N | N | Y (VoteEasy) | Limited | N | N | N | Y |
| **BallotTrax** | N | N | Y (ballot status) | N | N | Y | N/A | N/A | Y |
| **ActiVote** | Y | Y | Y | Y | Limited | Y | Y | Y | Y |
| **IssueVoter** | N | N | Y | N | N | Y | N | N | Y |
| **5 Calls** | N | N | N | N | N | N | N | N | Y |
| **We Vote** | Y | Y | N | Y (via endorsements) | Y | N | Y | Y | Y |

*Resistbot has a premium tier with additional features

---

## <a name="gaps"></a>7. KEY GAPS IN THE MARKET

Based on this analysis, the following gaps represent opportunities:

### Gap 1: Comprehensive Local Candidate Intelligence
No single platform provides truly comprehensive, nationwide coverage of ALL local races (school board, city council, county commission, water districts, fire districts, etc.) with substantive candidate profiles. BallotReady comes closest but still has QA issues and data gaps. Ballotpedia explicitly acknowledges it cannot cover all 500,000+ local offices.

### Gap 2: Year-Round Local Government Tracking
Almost all platforms are election-cycle focused. Between elections, there is virtually no consumer-facing tool that tracks what local officials (school board members, city council members) are actually doing -- how they vote, what policies they propose, whether they keep promises.

### Gap 3: Unified "One App" Experience
Voters currently need to cobble together multiple tools: Vote.org for registration, iSideWith for alignment, BallotReady for candidate profiles, BallotTrax for ballot tracking, Resistbot for contacting officials. No single app does all of this well.

### Gap 4: Engagement Between Elections
The "civic tech graveyard" shows that the #1 challenge is keeping users engaged between election cycles. Revenue, user retention, and relevance all collapse in off-years. Platforms that solve this (perhaps through local government meeting tracking, policy alerts, or community engagement) would have a structural advantage.

### Gap 5: Modern UX for Younger Voters
Most existing platforms feel utilitarian or dated. Vote411, Vote Smart, and Ballotpedia are information-dense but not designed for the TikTok/Instagram generation. ActiVote and We Vote attempt modern design but lack data depth.

### Gap 6: Nonpartisan Trust
Several major platforms have funding sources that create perception problems (Ballotpedia's DonorsTrust funding, TurboVote's left-of-center foundation funding, Resistbot's name and origin). A platform with genuinely diversified, transparent funding could differentiate on trust.

### Gap 7: State and Municipal Legislative Tracking
GovTrack and IssueVoter track Congress well, but there is no equivalent for state legislatures, city councils, or school boards. Users cannot easily track local legislation, votes, or policy changes.

---

## <a name="failure-patterns"></a>8. FAILURE PATTERN ANALYSIS

Research across the civic tech graveyard reveals consistent failure patterns:

### Top Reasons Civic Tech Projects Fail (ranked)
1. **No market need (42%)** -- Building what no one asked for
2. **Ran out of money (29%)** -- Revenue model unsustainable
3. **Wrong team (23%)** -- Silicon Valley builders who don't understand civic engagement
4. **Got outcompeted (19%)** -- Better-funded or better-positioned competitor emerged
5. **Pricing/cost issues (18%)** -- Can't charge voters; can't find B2B buyer
6. **Product too hard to use (17%)** -- Civic complexity made UX challenging
7. **Election cycle dependency** -- Revenue and usage collapse in off-years (80% of orgs 10+ years old had funding crises; 50%+ considered closing)

### Structural Challenges Specific to This Space
- **Data acquisition is extremely expensive** -- Gathering reliable info on 500,000+ local offices requires massive ongoing effort
- **Candidate participation is voluntary** -- Tools like VOTE411 that depend on candidate responses have inherent gaps
- **Users are episodic** -- Voters engage around elections, not year-round
- **Monetization is nearly impossible on the voter side** -- Users expect free tools; ads create bias perception; premium models conflict with civic mission
- **Platform dependency kills** -- Causes lost 200M users when Facebook changed algorithms
- **Social features breed toxicity** -- Brigade's debate feature is a cautionary tale
- **Acqui-hires destroy products** -- Localocracy, ElectNext, Brigade's engineering team all saw products die after acquisition

### What Survivors Have in Common
The platforms that have lasted 10+ years (Ballotpedia, Vote Smart, Rock the Vote, GovTrack) share:
- Narrow, well-defined missions
- Diversified nonprofit funding
- Low operational costs
- Strong institutional relationships
- Content that is reference-quality and evergreen

---

## SOURCES

- [BallotReady](https://www.ballotready.org/)
- [BallotReady for Organizations](https://organizations.ballotready.org/)
- [Ballotpedia](https://ballotpedia.org/)
- [Ballotpedia Wikipedia](https://en.wikipedia.org/wiki/Ballotpedia)
- [Vote.org](https://www.vote.org/)
- [Vote.org 2024 Impact Report](https://www.prnewswire.com/news-releases/voteorg-releases-powerful-2024-impact-report-302477187.html)
- [VOTE411](https://www.vote411.org/)
- [LWV 2024 Election Impact](https://www.lwv.org/2024-election-impact)
- [iSideWith](https://www.isidewith.com/)
- [iSideWith Built In LA Profile](https://www.builtinla.com/articles/isidewith-online-political-quiz-changing-way-we-vote)
- [Resistbot](https://resist.bot/)
- [Resistbot Wikipedia](https://en.wikipedia.org/wiki/Resistbot)
- [TurboVote](https://www.democracy.works/turbovote)
- [TurboVote 2024 Turnout Data](https://www.democracy.works/news/turbovote-user-turnout-surged-past-national-average-in-2024)
- [Democracy Works 2024 Impact Report](https://www.democracy.works/2024-impact-report)
- [GovTrack](https://www.govtrack.us/)
- [Vote Smart / JustFacts](https://justfacts.votesmart.org/)
- [BallotTrax](https://ballottrax.com/)
- [ActiVote](https://www.activote.net/)
- [IssueVoter](https://issuevoter.org/)
- [5 Calls](https://5calls.org/)
- [5 Calls Washington Post Coverage](https://www.washingtonpost.com/technology/2025/02/11/5-calls-app-call-representative/)
- [Democracy.io](https://democracy.io/)
- [Rock the Vote](https://www.rockthevote.org/)
- [We Vote](https://help.wevote.us/)
- [GoodParty.org](https://goodparty.org/)
- [GoodParty 2024 Results](https://goodparty.org/blog/article/3120-independents-victory-2024)
- [HeadCount](https://www.headcount.org/)
- [Civitech](https://civitech.io/)
- [Impactive (fka Outvote)](https://www.impactive.io/)
- [Voter's Edge / MapLight](https://www.votersedge.org/)
- [Brigade Failure - TechCrunch](https://techcrunch.com/2019/02/10/brigade-pinterest/)
- [Brigade/Causes Acquired by Countable - TechCrunch](https://techcrunch.com/2019/05/01/brigade-countable/)
- [Civic Tech Graveyard](https://civictech.guide/graveyard/)
- [Learning from Civic Tech Failures](https://civictech.guide/learning-from-the-civic-tech-graveyard/)
- [Civic Tech Longevity](https://civictech.guide/longevity-in-civic-tech/)
- [Countable Wikipedia](https://en.wikipedia.org/wiki/Countable_(company))
- [Ballotpedia SimilarWeb Data](https://www.similarweb.com/website/ballotpedia.org)
- [BallotReady GetApp Reviews](https://www.getapp.com/collaboration-software/a/civicengine/)
- [Vote Smart Wikipedia](https://en.wikipedia.org/wiki/Vote_Smart)
- [Ballotpedia Funding Concerns](https://www.chaoticera.news/p/this-popular-election-resource-is-funded-by-far-right-donors-does-it-matter)
- [PBS Ballot Information Problem](https://www.pbs.org/wnet/preserving-democracy/2024/02/27/the-ballot-information-problem/)
