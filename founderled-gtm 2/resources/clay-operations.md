# Clay Operations Guide

> This is the operational reference for building lists in Clay. It covers the specific tools, providers, workflows, and gotchas that come from real campaign builds. Every team member should read this before building their first list. If you discover something that should be in here, add it.

---

## CORE PRINCIPLES

### 1. Waterfall Everything
No single data provider has more than 60-70% coverage for any audience. If you query Apollo for emails and stop there, you're leaving 30-40% of your list without contact data. Chain multiple providers in priority order — first available value wins.

### 2. Qualify Before You Enrich Contacts
Company enrichment is cheap. Contact enrichment (especially email verification) costs credits. Always qualify companies FIRST, then find contacts only at qualified companies. Don't waste credits enriching contacts at companies that fail qualification.

### 3. AI Columns Are Your Secret Weapon
Clay's AI enrichment columns can do things no traditional filter can — infer situation fit from unstructured data, score relevance from job descriptions, classify companies by maturity stage. Use them aggressively for qualification, but always validate with manual spot-checks.

### 4. Garbage In, Garbage Out
If the source data is bad (wrong industry classification, outdated headcount, stale titles), everything downstream is bad. Always spot-check the source data before building on it.

---

## DATA PROVIDERS — WHEN TO USE WHAT

### Apollo
**Best for:** Broad company discovery, contact search by title, email enrichment, department headcount
**Coverage strength:** North America, Europe, tech companies, mid-market
**Coverage weakness:** APAC, very early-stage companies (pre-seed), niche industries
**API field names:** `organization_name`, `title`, `email`, `phone`, `linkedin_url`, `organization_num_employees_ranges`
**Credit cost:** Varies — check your plan. Contact enrichment costs more than company enrichment.
**Common gotchas:**
- Headcount data can be 3-6 months stale for fast-growing companies
- Title accuracy is generally good but not perfect — always verify for VP+ level
- Email verification built-in is decent but we still run external verification

### Surfe
**Best for:** LinkedIn-sourced data, title accuracy, direct email verification
**Coverage strength:** Anyone with an active LinkedIn profile
**Coverage weakness:** Companies with minimal LinkedIn presence
**API field names:** `company_name`, `job_title`, `email_address`, `linkedin_profile_url`
**Common gotchas:**
- Rate limits can slow down large batches
- Best used as a secondary/tertiary provider in the waterfall
- Particularly valuable for verifying titles when Apollo data seems off

### Ark (RB2B / similar)
**Best for:** Filling gaps that Apollo and Surfe miss, especially smaller companies
**Coverage strength:** Emerging tech, smaller companies, recent hires
**Coverage weakness:** Enterprise companies (Apollo is better here)
**API field names:** `companyName`, `jobTitle`, `emailAddress` — note the camelCase vs snake_case difference from Apollo
**Common gotchas:**
- Coverage is growing but still less comprehensive than Apollo
- Use as the third provider in the waterfall, not the first

### BuiltWith
**Best for:** Tech stack detection — what technologies a website uses
**Coverage strength:** Publicly visible technologies (analytics, CDN, frameworks, CMS)
**Coverage weakness:** Backend technologies, internal tools, custom software — these aren't visible
**Use cases in our campaigns:**
- Identifying companies using a specific tool (competitor detection)
- Inferring technical maturity from the breadth of their stack
- Finding companies NOT using certain tools (gaps we can fill)
**Common gotchas:**
- BuiltWith shows what's on the WEBSITE, not what the engineering team uses internally
- A company might use React on their marketing site but Java for their core product
- Cross-reference with job description scraping for more accurate tech stack data

### Crunchbase
**Best for:** Funding data — rounds, amounts, investors, dates
**Coverage strength:** VC-backed companies, tech sector
**Coverage weakness:** Bootstrapped companies, companies outside tech, very early stage before PR
**Use cases:** Funding-triggered campaigns, pre-raise identification, investor landscape
**Common gotchas:**
- Funding announcements can appear 1-3 weeks after the actual round closes
- Some companies keep rounds private
- Use funding DATE (not announcement date) for recency calculations

### NeverBounce / ZeroBounce / MillionVerifier
**Best for:** Email verification before sending
**Required:** Always verify emails before loading into sending tool
**Verdict categories:**
- Valid → Send
- Catch-all → Send with caution (the domain accepts all emails — we can't verify the specific address exists). Monitor bounce rates closely.
- Invalid → Do NOT send. Remove from list.
- Unknown → Do NOT send. Not worth the bounce risk.
- Disposable → Do NOT send. Temporary email addresses.

---

## BUILDING A TABLE — STEP BY STEP

### Starting a New Table
1. Choose your source (Apollo Company Search for most campaigns)
2. Apply the broadest reasonable filters from the campaign brief
3. Pull in MORE companies than you need — you'll filter down. It's better to start with 2,000 and qualify down to 300 than to start with 300 and miss good companies.
4. Name the table clearly: `{client-name} - {campaign-label} - {date}` (e.g., "TensorLake - post-funding-infra - 2025-02")

### Adding Enrichment Columns
For each data point you need:
1. Add a new enrichment column
2. Choose the provider
3. Map the input field (usually the company domain or name)
4. For waterfall columns: Add multiple providers in order, use "Use first available" logic
5. Run the enrichment and check coverage (what % of rows got data?)
6. If coverage is below 50%, consider adding another provider to the waterfall

### AI Enrichment Columns
These are the most valuable columns and the most likely to go wrong.

**Writing good AI prompts for Clay:**
- Be EXTREMELY specific about the output format. If you want Yes/No, say "Respond with ONLY 'Yes' or 'No'"
- Include the context the AI needs: company description, tech stack, job postings
- Tell it what to ignore: "Do not consider the company's marketing language. Focus on observable signals."
- Always ask for reasoning: even if you only use the Yes/No, the reasoning helps you debug bad classifications

**Example AI qualification prompt:**
```
Based on the following company information, determine if this company is likely in the following situation: "Post-Series A company with a growing engineering team but no dedicated DevOps/Platform Engineering function."

Company: {{company_name}}
Description: {{company_description}}
Headcount: {{total_headcount}}
Engineering headcount: {{engineering_headcount}}
Funding: {{funding_stage}} - {{funding_amount}} - raised {{funding_date}}
Tech stack (from website): {{tech_stack}}
Open roles: {{open_job_titles}}

Respond in EXACTLY this format:
FIT: [Yes/Likely/Unlikely/No]
CONFIDENCE: [High/Medium/Low]
REASON: [One sentence]
```

**Validating AI columns:**
After running an AI enrichment, ALWAYS:
1. Sort by the AI output column
2. Manually review 10-15 "Yes" results — do they actually fit?
3. Manually review 10-15 "No" results — did the AI miss any that should be "Yes"?
4. If accuracy is below 80%, revise the prompt and re-run
5. Check for consistent misclassifications (e.g., AI marking all consulting firms as "Yes" when they shouldn't be)

### Filtering and Qualification
1. Apply hard filters first (headcount range, geography, industry)
2. Then filter on AI qualification (keep "Yes" and "Likely" with High/Medium confidence)
3. Remove any rows flagged as existing customers or in active campaigns
4. Check the count — does it match the estimate in the campaign brief?

### Finding Contacts
1. Add a "Find People" enrichment column on the qualified company rows
2. Use Apollo People Search as the primary source
3. Filter by title keywords from the campaign brief
4. Set seniority level (Director+ or VP+ typically)
5. Limit to 1-2 contacts per company
6. Run the enrichment

### Enriching Contacts
1. Add email enrichment (Apollo → Surfe → Ark waterfall)
2. Add email verification (NeverBounce or equivalent)
3. Add LinkedIn URL enrichment
4. Verify current title matches what you searched for
5. Filter: Keep only rows with valid/catch-all verified emails

### Splitting the List
1. Add a formula column or AI column that assigns each row to a split
2. Based on the campaign brief's split criteria (e.g., "Has DevOps team" → Split A, "No DevOps team" → Split B)
3. Verify splits are balanced enough for testing (no split should be less than 30% of total)
4. Add a `split` column with the assignment

### Exporting
1. Select only the columns needed for the sending tool
2. Export as CSV
3. Open the CSV and do a final visual check:
   - No blank email fields
   - No obviously wrong titles
   - No duplicate domains
   - Personalization fields look reasonable
4. Name the export: `{client} - {campaign-label} - {split} - {date}.csv`

---

## COMMON CLAY WORKFLOWS

### Workflow 1: Funding-Triggered Campaign
```
Source: Crunchbase → filter by round type, amount, date
↓
Enrich: Company data via Apollo (headcount, industry, description)
↓
Enrich: Tech stack via BuiltWith
↓
Qualify: AI column — does this company fit the situation?
↓
Deduplicate: Against CRM + active campaigns
↓
Find contacts: Apollo People Search (VP Engineering, CTO)
↓
Enrich contacts: Email waterfall (Apollo → Surfe → Ark)
↓
Verify: NeverBounce
↓
Split: By funding recency (0-3 months vs 3-12 months)
↓
Export
```

### Workflow 2: Hiring Signal Campaign
```
Source: Job board scrape → filter by title keywords + company size
↓
Deduplicate: By company domain (multiple job postings → one company)
↓
Enrich: Company data via Apollo
↓
Enrich: Scrape job descriptions → AI extract tech stack and pain signals
↓
Qualify: AI column — does the hiring pattern match the target situation?
↓
Deduplicate: Against CRM + active campaigns
↓
Find contacts: Apollo People Search (decision maker, NOT the hiring manager)
↓
Enrich contacts: Email waterfall
↓
Verify: NeverBounce
↓
Split: By signal type (hiring ML engineers vs hiring DevOps)
↓
Export
```

### Workflow 3: Competitor Displacement Campaign
```
Source: BuiltWith → filter by competitor technology
↓
OR Source: Apollo → filter by tech stack keywords
↓
Enrich: Company data (headcount, funding, industry)
↓
Enrich: Job descriptions → look for competitor-specific frustration signals
↓
Qualify: AI column — is this company a good fit for switching?
↓
Qualify: Hard filter — exclude companies that ALSO use our client's product
↓
Deduplicate: Against CRM + active campaigns
↓
Find contacts: Apollo People Search
↓
Enrich contacts: Email waterfall
↓
Verify: NeverBounce
↓
Split: By company size (scale pain is different for 50 vs 500 employees)
↓
Export
```

---

## TROUBLESHOOTING

### Problem: AI qualification is marking everything as "Yes"
**Cause:** Prompt is too broad. The AI is being generous.
**Fix:** Add negative examples to the prompt: "A company that is NOT in this situation would be: [example]. Do not include companies that [exclusion criteria]."

### Problem: Email coverage is below 40%
**Cause:** Audience is in a niche where data providers have weak coverage (early-stage, non-tech, APAC).
**Fix:** 
1. Add more providers to the waterfall
2. Try LinkedIn Sales Navigator as a contact source
3. If still low, this audience may need a LinkedIn-first outreach strategy instead of email

### Problem: Too many contacts per company
**Cause:** Title keywords are too broad. "Engineer" matches Software Engineer, Sales Engineer, Support Engineer.
**Fix:** Use more specific title keywords. "Software Engineer" instead of "Engineer." Add exclusion keywords: "Sales", "Support", "Customer", "Field."

### Problem: List is full of agencies and consulting firms
**Cause:** Agencies match many company-level signals (right size, right tech stack, right hiring patterns) but they're not the end customer.
**Fix:** Add an exclusion filter: company description does NOT contain "agency", "consulting", "services", "outsourcing", "staff augmentation."

### Problem: Enrichment is eating credits fast
**Cause:** Running expensive enrichments (email, full company profile) on all rows before qualifying.
**Fix:** Always qualify companies FIRST with cheap enrichment (company description, headcount). Then run expensive enrichment only on qualified rows.

---

## CREDIT MANAGEMENT

### How to not burn through credits:
1. Qualify before enriching contacts (biggest credit saver)
2. Use the cheapest provider first in the waterfall — only call expensive providers when cheap ones return null
3. Don't re-enrich data you already have — check if a column already has data before running enrichment
4. Batch your work — enriching 500 rows at once is more efficient than enriching 50 rows ten times
5. Set up monitoring — know your monthly credit usage and burn rate
6. For large campaigns (1,000+ companies), consider running enrichment in phases: Phase 1 = qualification columns only, Phase 2 = contact enrichment on qualified rows
