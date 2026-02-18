# Situation Patterns Library

> This is our proprietary library of recurring B2B buying situations. Each pattern includes the trigger, the pain, the urgency, specific Clay signals to find these companies, and messaging angles. This library grows over time as we learn from real campaigns. If you discover a new pattern that works, add it here.

---

## How to Use This Library

1. When onboarding a new client, scan every pattern below and ask: "Does this apply to companies that would buy this product?"
2. For each relevant pattern, validate that the Clay signals are actually findable for this specific market
3. Adapt the angle to the client's specific product and unique mechanism
4. Cross-reference with the client's sales call transcripts — real prospect language always beats our assumptions
5. Each pattern can generate 2-3 campaign variations depending on how you split it

---

## CATEGORY 1: FUNDING-TRIGGERED SITUATIONS

### 1.1 Just Raised, Need to Ship Fast
**Trigger:** Funding announcement in last 3 months
**Pain:** Investor expectations are set. The board wants to see traction in the next 2 quarters. But the team is still building infrastructure instead of shipping product.
**Urgency:** The clock started the day the wire hit. Every month of building platform instead of product is a month of runway burned with nothing to show investors.
**Second-order pain:** The founder knows they need to show growth metrics for the next round. If they spend 6 months on infrastructure, they have 6 fewer months of traction data.

**Clay signals:**
- Crunchbase: funding round in last 90 days
- Filter by round size (Seed $1-5M, Series A $5-20M, Series B $20-50M — adjust per client)
- Cross-reference with company headcount (small team + big raise = about to hire and build fast)
- Job postings appearing within 30 days of funding announcement

**Messaging angles:**
- "Your investors want [outcome] in production, not another prototype in staging"
- "Most teams spend the first 6 months post-raise building infrastructure. Your competitors are spending it shipping product."
- Investor pressure angle — the implicit competition for the next round

**Splits:**
- Split by round size (Seed has different urgency than Series B)
- Split by team size at time of raise (5 people with $10M = about to scale fast vs 50 people with $10M = different situation)
- Split by time since raise (1 month ago = still planning, 3 months ago = should be executing)

---

### 1.2 Post-Series A Hiring Spree
**Trigger:** 5+ engineering roles posted simultaneously within 60 days of funding
**Pain:** They're building the team but the infrastructure isn't ready for them. New hires are going to spend their first 3 months setting up environment instead of shipping features.
**Urgency:** Every day a new hire spends on setup instead of product work is wasted salary. At $150-200K per engineer, a 3-month infrastructure detour costs $100K+ per hire in lost productivity.

**Clay signals:**
- 5+ open engineering roles on LinkedIn/careers page
- Funding announcement within last 6 months
- Current engineering team size < 15 (they're scaling, not backfilling)
- Job descriptions mentioning infrastructure/platform/DevOps alongside product roles

**Messaging angles:**
- "You're about to onboard [number] engineers. Are they going to spend month one shipping product or setting up infrastructure?"
- "Don't make your $180K/year ML engineer a platform engineer for their first quarter"
- The hidden cost angle — hiring is expensive, wasting new hires on setup is even more expensive

**Splits:**
- Split by whether they have existing DevOps/Platform roles (yes = they know they need infra, no = they might not realize the bottleneck yet)
- Split by seniority of new hires (senior engineers will be frustrated by infra work, junior engineers will struggle with it)

---

### 1.3 Pre-Raise, Need Metrics
**Trigger:** Series A/B company with 18+ months since last raise, no recent funding announcement
**Pain:** They need to show growth or efficiency numbers for the next round. Current pace isn't going to produce the metrics investors want.
**Urgency:** The fundraising window is approaching. Every month of slow execution is a month less of impressive traction data.

**Clay signals:**
- Last funding round 18-24+ months ago (Crunchbase)
- Company still appears active (posting content, hiring, product updates)
- Job postings for growth/sales roles (signal they're trying to accelerate)
- No recent funding announcement (they haven't raised yet)

**Messaging angles:**
- "Shipping faster with the same team = better metrics for your Series [X] deck"
- "What if your next board update showed 3x deployment velocity instead of the same pace?"
- Efficiency framing — do more with what you have, show investors you're capital-efficient

---

## CATEGORY 2: TEAM COMPOSITION SITUATIONS

### 2.1 Engineers but No DevOps
**Trigger:** Engineering team exists (3-15 engineers) but zero DevOps/SRE/Platform Engineering titles on the team
**Pain:** Engineers are building product but deployment is a bottleneck. Every release is a manual, painful process. Nobody on the team specializes in infrastructure, so engineers context-switch between product work and ops work.
**Urgency:** The bottleneck compounds. As the product grows, deployment complexity grows, and the team that's already stretched thin gets stretched thinner. At some point, shipping slows to a crawl.

**Clay signals:**
- LinkedIn company page: filter for Engineering titles, exclude DevOps/SRE/Platform/Infrastructure titles
- Company headcount 20-200 (big enough to have a product, small enough to not have dedicated ops)
- Job descriptions for engineers that mention infrastructure tasks (signal: they're asking product engineers to do ops work)
- No DevOps/SRE job posting (they haven't decided to hire for it yet, or can't afford to)

**Messaging angles:**
- "Skip the platform hire" — eliminate an entire role from the headcount plan
- "Your engineers should be building [what they build], not fighting with Kubernetes"
- Tool consolidation — "You need Kubernetes, Terraform, CI/CD, monitoring, logging. Or you need one platform that handles all of it"
- The cost angle — a DevOps hire is $150-180K. The platform costs a fraction.

**Splits:**
- Split by tech stack complexity (simple stack = less pain, complex stack = more pain)
- Split by company stage (early startup = can't afford DevOps, growth company = chose not to hire DevOps)
- Split by whether they're hiring engineers (expanding team without ops support = the bottleneck gets worse)

---

### 2.2 First AI/ML Hire
**Trigger:** Company recently posted or filled their first AI/ML engineering role
**Pain:** This person is going to spend their first 3-6 months building infrastructure, evaluating tools, and figuring out deployment — not building the AI features they were hired for.
**Urgency:** The company hired this person because they have a specific AI initiative. Leadership expects results. If the first AI hire spends months on infrastructure, the initiative looks like it's failing.

**Clay signals:**
- Job posting for "AI Engineer," "ML Engineer," "Machine Learning Engineer" at a company with no existing AI team
- Company headcount suggests this is a new function, not a backfill (check existing team for AI/ML titles)
- Job description mentions "build from scratch," "greenfield," "first hire"
- Funding in last 12 months (they have budget for this initiative)

**Messaging angles:**
- "Your first AI engineer should be building intelligence, not infrastructure"
- "Give them superpowers on day one instead of a 6-month setup project"
- The time-to-impact angle — how quickly does this hire need to show results?

**Splits:**
- Split by role seniority (senior AI hire = they'll have opinions on tools, junior = they need more guidance)
- Split by company industry (regulated industries have additional compliance complexity)

---

### 2.3 Lean Team Doing Too Much
**Trigger:** Small engineering team (3-8 engineers) at a company with 50+ total employees
**Pain:** Engineers are wearing too many hats. They can't specialize. Product development is slow because everyone is context-switching between features, infrastructure, bug fixes, and ops.
**Urgency:** The business is growing (50+ people) but the engineering team hasn't kept pace. Product delivery is the bottleneck for the whole company.

**Clay signals:**
- Company headcount 50-200 on LinkedIn
- Engineering team size 3-8 (check LinkedIn for engineering titles)
- Ratio: total employees / engineering headcount > 10:1 (engineering is lean relative to company size)
- Multiple job functions in engineering job descriptions (full-stack + DevOps + data engineering in one role)

**Messaging angles:**
- "Your team of 5 can ship like a team of 20 — without hiring the other 15"
- "Stop asking your engineers to be product devs, platform engineers, and DevOps all at once"
- The specialization angle — let your engineers focus on what they're best at

---

### 2.4 Non-Technical Leadership Pushing AI
**Trigger:** CEO/COO/VP of Operations posting about AI on LinkedIn, company has no dedicated AI roles
**Pain:** Leadership sees the AI opportunity but doesn't have the technical team to execute. The gap between vision and execution is wide.
**Urgency:** Competitors are shipping AI features. Leadership feels like they're falling behind. They want results but don't know how to get from "we should use AI" to "we have AI in production."

**Clay signals:**
- LinkedIn content from C-suite/VP mentioning AI, automation, agents (headline keywords, post content)
- Company has no AI/ML engineering titles on the team
- Company is in a traditional industry being disrupted by AI (legal, finance, insurance, healthcare, manufacturing)
- Possible: attending AI conferences or events (if trackable)

**Messaging angles:**
- "Bridge the gap between AI vision and AI in production — without hiring a full ML team"
- "Your competitors are shipping AI. Here's how to catch up without building an AI team from scratch."
- The accessibility angle — AI shouldn't require a PhD team to deploy

---

## CATEGORY 3: TECH STACK SITUATIONS

### 3.1 Outgrowing Current Tools
**Trigger:** Company is using a basic/legacy tool for a function that has become core to their business
**Pain:** The tool worked when they were small. Now it's breaking under load, missing critical features, or requiring painful workarounds.
**Urgency:** The workarounds are consuming engineering time. Every week spent duct-taping the old tool is a week not spent on the product.

**Clay signals:**
- BuiltWith/tech stack data showing specific tools (identify which tools they'd be outgrowing)
- Job descriptions mentioning the old tool + pain keywords ("migration," "scaling challenges," "legacy")
- Company growth indicators (headcount growth, funding) suggesting they've outgrown their early-stage tools
- Forum posts, GitHub issues, or social media from employees complaining about the tool

**Messaging angles:**
- "You've outgrown [tool]. Here's what the next stage looks like."
- Specific comparison — "At [X] documents/requests/users, [tool] starts breaking. We've seen it 50 times."
- The migration fear counter — "Most teams are afraid of migration because they've seen it go wrong. Here's how we make it painless."

**Splits:**
- Split by which specific tool they're using (different tools have different pain points)
- Split by how long they've been using it (2 years = deeply embedded, 6 months = easier switch)
- Split by whether they're actively evaluating alternatives (job posting for evaluation = active, no signal = they might not know there's a better option)

---

### 3.2 Tool Overload / Multi-Tool Chaos
**Trigger:** Job descriptions or tech stack data showing 5+ tools in the same functional area
**Pain:** Too many moving parts. Every tool has its own setup, its own API, its own failure modes. Integration complexity is slowing everything down.
**Urgency:** Complexity compounds. Every new tool added increases the surface area for bugs, outages, and maintenance burden. The team spends more time managing tools than building product.

**Clay signals:**
- Job descriptions listing 5+ tools in one domain (e.g., "Kubernetes, Terraform, Jenkins, CircleCI, DataDog, PagerDuty, Prometheus")
- BuiltWith showing tool sprawl
- Job titles like "Platform Engineer" or "Developer Experience Engineer" (hired specifically to manage the complexity)
- Job descriptions mentioning "simplify," "consolidate," "reduce complexity"

**Messaging angles:**
- "100 tools in 100 places. You literally start to forget what's in your stack."
- "What if your entire [function] stack was one platform instead of twelve tools?"
- The maintenance cost angle — every tool has an annual license, a learning curve, and a maintenance burden

---

### 3.3 Evaluating Build vs Buy
**Trigger:** Job posting for a platform/infrastructure engineer, OR company blog/social about architecture decisions
**Pain:** They're debating whether to build infrastructure internally or use a platform. Both options feel risky.
**Urgency:** The debate itself is consuming decision-making bandwidth. Every week spent debating is a week not spent executing.

**Clay signals:**
- Job posting for "Platform Engineer" or "Infrastructure Engineer" (signal: they're leaning toward build)
- Blog posts or LinkedIn posts about "build vs buy" from engineering leadership
- No existing platform engineer on team (they're evaluating from scratch)
- Recent funding (they have budget to make this decision)

**Messaging angles:**
- "You build the product logic. We handle the infrastructure. Your IP stays yours."
- Anti-build argument: "A platform engineer costs $180K/year and 6 months to build what already exists."
- Anti-buy fear counter: "Your code runs on your cloud. No lock-in. Switch any time."

---

### 3.4 Locked Into a Competitor
**Trigger:** Tech stack shows a competitor product (identify specific competitors per client)
**Pain:** The competitor works but has known limitations. Switching feels expensive but staying means accepting those limitations forever.
**Urgency:** The limitations are becoming more painful as they scale. What was acceptable at 100 users/documents/requests is unacceptable at 100,000.

**Clay signals:**
- BuiltWith or tech stack data showing specific competitor
- Job descriptions mentioning the competitor by name
- GitHub repos using competitor's SDK/API
- Social media or forum posts from employees mentioning competitor frustrations

**Messaging angles:**
- Comparison-based CTA: "Can send you a one-pager on how [client product] compares to [competitor] for [specific use case]."
- Don't attack the competitor — "You probably chose [competitor] for good reasons. Here's where most teams hit limits at scale."
- The switching cost counter — "Most teams migrate in [timeframe] with zero downtime."

---

## CATEGORY 4: GROWTH STAGE SITUATIONS

### 4.1 First Enterprise Deal Incoming
**Trigger:** Company hiring first compliance/security role, OR SOC2/ISO27001 mentioned in job posts or website
**Pain:** They've been selling to startups and SMBs. Now they have an enterprise prospect, and they're not ready — their infrastructure doesn't meet enterprise security requirements.
**Urgency:** The enterprise deal is sitting there waiting. Every day of compliance prep is a day that deal might walk. Enterprise deals are 10-50x larger than their current deals.

**Clay signals:**
- Job posting for "Security Engineer," "Compliance Officer," "GRC Analyst"
- Website recently added SOC2/compliance badges (check with Wayback Machine or web monitoring)
- Company stage suggests they're moving upmarket (Series A-B with product-market fit)
- LinkedIn posts from leadership about "enterprise readiness" or "moving upmarket"

**Messaging angles:**
- "Don't let infrastructure block your first enterprise deal."
- "Enterprise-ready out of the box. Your compliance team can approve in a day, not a quarter."
- The deal size angle — "One enterprise deal pays for a year of the platform."

---

### 4.2 Scaling from Prototype to Production
**Trigger:** Product launched in last 6 months, now hiring for growth roles
**Pain:** The prototype works. It impresses in demos. But it's held together with duct tape. Scaling it to thousands of users without a complete rebuild feels impossible.
**Urgency:** Users/customers are coming. The window to scale without a rewrite is closing. If they wait too long, they'll need a complete rebuild, which means months of downtime.

**Clay signals:**
- Product launch announcement in last 6 months (ProductHunt, TechCrunch, company blog)
- Hiring for growth roles (sales, marketing, customer success) alongside engineering
- Early customer logos on website (they have traction)
- Job descriptions mentioning "scale," "production," "reliability"

**Messaging angles:**
- "Go from demo to deployment without a rebuild."
- "Your prototype works for 10 users. What happens at 10,000?"
- The rewrite fear — "Most teams hit a wall at scale and spend 6 months rebuilding. What if you didn't have to?"

---

### 4.3 Competitor Just Raised / Shipped
**Trigger:** A direct competitor of the target company just announced funding or a major product launch
**Pain:** Competitive pressure just increased. The target needs to move faster to maintain their position.
**Urgency:** The competitor's announcement is a forcing function. Customers and prospects are seeing the competitor's marketing. If the target doesn't respond quickly, they lose mindshare.

**Clay signals:**
- Competitor funding announcement (Crunchbase, news)
- Cross-reference: companies in the same space as the competitor (same industry, same ICP)
- Companies that are direct competitors to the recently-funded company
- Social media activity from leadership responding to competitor news

**Messaging angles:**
- "[Competitor] just raised $[X]M. They're going to spend it on [what you sell]. How are you responding?"
- "Your competitor just shipped [feature]. Your customers are going to ask when you will."
- Speed advantage angle — "You don't need to raise to match them. You need to ship faster."

---

## CATEGORY 5: PAIN-TRIGGERED SITUATIONS

### 5.1 Recent Outage or Failure
**Trigger:** Status page incidents, social media complaints, or Glassdoor reviews mentioning instability
**Pain:** They had an outage that cost them customers, reputation, or revenue. The pain is fresh and raw.
**Urgency:** The memory of the outage is still sharp. Leadership is demanding it never happens again. Budget for reliability solutions has been unlocked.

**Clay signals:**
- Status page history showing incidents (if public)
- Social media posts about outages from customers or employees
- Glassdoor reviews mentioning reliability issues
- Job posting for SRE/reliability roles that appeared right after an incident date

**Messaging angles:**
- "After the outage, the question isn't 'will it happen again?' It's 'when.'"
- Reliability framing — specific uptime numbers, specific failure recovery mechanisms
- The cost of downtime — "Last outage cost you [estimated hours/revenue]. How much does the next one cost?"

---

### 5.2 Key Person Left
**Trigger:** Senior engineering/AI/platform leader recently departed (LinkedIn activity shows role change)
**Pain:** They've lost institutional knowledge. The person who built the system or made the key architecture decisions is gone. The remaining team doesn't fully understand how things work.
**Urgency:** The knowledge gap is immediate. If something breaks, there's nobody who knows how to fix it. The longer they wait, the more tribal knowledge fades.

**Clay signals:**
- LinkedIn: senior engineer/CTO/VP Engineering shows new role at different company
- The departed person's previous company is still hiring for their replacement
- Time since departure (1-3 months = acute pain, 6+ months = they've either solved it or adapted)

**Messaging angles:**
- "When [role] left, how much of your infrastructure knowledge left with them?"
- "Don't let one departure set you back 6 months."
- The documentation/resilience angle — systems should be understandable without the person who built them

---

### 5.3 Compliance Deadline Approaching
**Trigger:** Industry-specific compliance deadlines (SOC2 renewal, DORA, GDPR audit, HIPAA review)
**Pain:** They need to be compliant by a specific date. Their current infrastructure might not pass audit.
**Urgency:** The deadline is externally imposed. Missing it means legal risk, lost customers, or inability to operate.

**Clay signals:**
- Industry-specific compliance deadlines (research per vertical)
- Job postings for compliance/GRC roles
- Company in regulated industry (fintech, healthcare, insurance, legal)
- Website mentioning compliance certifications (about to renew = opportunity)

**Messaging angles:**
- "Compliance-ready out of the box. Your audit is in [timeframe] — this solves the infrastructure gap."
- "[Specific compliance framework] requires [specific requirement]. That's built into the platform."
- The risk angle — "What does a failed audit cost your business?"

---

## CATEGORY 6: STRATEGIC SITUATIONS

### 6.1 AI Automation Agency (Partnership Angle)
**Trigger:** Agency/consulting firm that builds AI solutions for their clients
**Pain:** Every client engagement requires custom infrastructure setup. It's expensive, time-consuming, and creates maintenance burden.
**Urgency:** Their margins are getting squeezed by infrastructure work. If they can deploy faster, they can take more clients.

**Clay signals:**
- Company describes itself as AI agency/consultancy/development firm
- Small team (5-30 people) doing custom AI work
- Portfolio/case studies showing multiple client engagements
- Job descriptions mentioning "client work," "custom solutions," "consulting"

**Messaging angles:**
- White label / partnership framing
- "Give your clients enterprise-grade infrastructure without building it for each one"
- "Deploy on their cloud, your branding. 10x your delivery speed."
- Margin improvement angle — less time on infra = more time on billable work

---

### 6.2 Event-Based Outreach
**Trigger:** Target is attending or sponsoring a relevant industry event/conference
**Pain:** Not necessarily a pain — this is an opportunity to connect around a shared context
**Urgency:** Time-bound to the event dates

**Clay signals:**
- Event attendee/sponsor lists (if publicly available)
- LinkedIn posts about attending/speaking at events
- Company blog announcing conference participation
- Events to track per client: AWS re:Invent, AI Dev World, KubeCon, industry-specific conferences

**Messaging angles:**
- "Noticed you're at [event] — we're seeing a lot of teams there dealing with [situation]"
- Context-based opener that's relevant to the event theme
- Lower friction CTA — "Grabbing coffee there?" or "Happy to share [asset] before your sessions"

---

## HOW TO ADD NEW PATTERNS

When you discover a new situation from campaign results, add it here using this format:

```
### X.X Pattern Name
**Trigger:** What changed or what state they're in
**Pain:** What problem this creates (first-order and second-order)
**Urgency:** Why this needs solving now, not later
**Clay signals:** Specific, findable data points (be exact about which tools and filters)
**Messaging angles:** 2-3 angles with example first lines
**Splits:** How to divide the list for meaningful testing
```

Always include the Clay signals. A pattern without findable signals is just a theory.
