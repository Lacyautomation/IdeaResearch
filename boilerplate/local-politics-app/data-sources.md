# Data Sources - Local Election & Government Data

## Free / Low-Cost APIs

### Google Civic Information API
- **URL:** developers.google.com/civic-information
- **Provides:** Elected officials lookup by address, polling places, early vote locations, candidate data, election info
- **Pricing:** Free. 25,000 queries/day
- **Limitations:** Coverage depends on Voting Information Project data. Does not cover all local races. Data typically published 2-3 weeks before elections

### Open States API (v3)
- **URL:** docs.openstates.org/api-v3
- **Provides:** State legislative data -- bills, votes, legislators, committees
- **Pricing:** Free
- **Limitations:** State legislatures only. No local government data

### Voting Information Project (VIP)
- **URL:** votinginfoproject.org
- **Provides:** Polling places, ballot info, election office contacts. Partnership between Democracy Works and state election officials
- **Pricing:** Free for data consumers
- **Limitations:** Usually covers jurisdictions with 5,000+ voters. Data published 2-3 weeks before elections. Coverage gaps for smaller jurisdictions

### FEC API (Federal Election Commission)
- **URL:** api.open.fec.gov
- **Provides:** Campaign finance data for federal races. Updated daily
- **Pricing:** Free
- **Limitations:** Federal races only

### ProPublica APIs
- **Provides:** Campaign finance, congressional data
- **Pricing:** Free
- **Limitations:** Federal focus

---

## Paid / Partnership APIs

### Cicero API (Cicero Data)
- **URL:** cicerodata.com/api
- **Provides:** Address-based legislative district matching, elected official contact info (office addresses, emails, social media), district maps. Covers 400+ cities and counties
- **Pricing:** Paid (not publicly listed)
- **Best for:** Official lookup and district matching

### Democracy Works Elections API
- **URL:** democracy.works/elections-api
- **Provides:** Federal, state, county, municipal, sub-municipal, and school board elections for jurisdictions over 5,000 people. Voter guidance (dates, deadlines, ID requirements), youth preregistration info, statewide ballot measures
- **Pricing:** Partnership-based
- **Best for:** Most comprehensive election coverage across all levels

### Ballotpedia API
- **Provides:** Candidate lists, ballot measure data, election info
- **Pricing:** Paid licensing

### U.S. Vote Foundation Civic Data
- **URL:** civicdata.usvotefoundation.org
- **Provides:** Curated election data products
- **Pricing:** Paid licensing

---

## Raw Data Sources

### State Secretary of State Offices
- Primary source for candidate filings, election dates, certified results
- Varies dramatically by state in format and accessibility
- Some have APIs, many are PDFs or static HTML only

### County / Municipal Clerk Offices
- Most granular source for truly local races
- Requires scraping or manual collection in most cases
- Thousands of individual sources with different structures

---

## The Fundamental Data Challenge

**No single source covers all 500,000+ local elected offices.** The data is fragmented across thousands of county and municipal websites, often in non-machine-readable formats (PDFs, static HTML).

### Strategy for Comprehensive Coverage

1. **Start with APIs** - Google Civic Info + Democracy Works + Open States covers federal, state, and many local races
2. **Supplement with scraping** - Build scrapers for state Secretary of State sites and major county clerk sites
3. **Community-sourced data** - Let users contribute candidate info, local news links, event dates
4. **AI-powered extraction** - Use LLMs to extract structured data from PDFs and government websites
5. **Partnerships** - Partner with local news outlets, League of Women Voters chapters, and civic organizations

### Priority Data to Collect

| Data Type | Source | Difficulty |
|-----------|--------|------------|
| Federal races & candidates | FEC API, Google Civic | Easy |
| State legislature races | Open States API | Easy |
| Statewide ballot measures | Democracy Works, Ballotpedia | Easy |
| County/municipal elections | Secretary of State sites | Medium |
| School board elections | County clerk offices | Hard |
| Special district elections | Municipal websites | Very Hard |
| Candidate positions/platforms | Candidate websites, news, community | Very Hard |
| Council meeting summaries | Government websites, meeting recordings | Hard (AI can help) |
