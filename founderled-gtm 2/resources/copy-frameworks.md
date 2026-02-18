# Cold Email Copy Frameworks

> These are operational patterns, not templates. Every email must be adapted to the specific situation, client product, and unique mechanism. If an email reads like a template, it will perform like a template (badly). The frameworks below give you the thinking structure. Your taste and the client's data give you the content.

---

## FRAMEWORK 1: THE DIAGNOSTIC OPENER

This is our default framework. Use it unless you have a specific reason to use another.

**Psychology:** When someone accurately describes your situation before you've told them about it, you pay attention. It triggers a "how did they know?" response that creates instant trust and curiosity. The diagnosis proves you understand their world, which makes them believe you can actually help.

**Structure:**
1. **Name their situation** — One sentence that describes what they're going through right now. Reference a specific, observable signal (they hired someone, they're using a specific tool, they just raised funding, etc.)
2. **Articulate the second-order pain** — Not the obvious problem, but the consequence of the problem that they might not have articulated yet. This is what separates generic outreach from diagnostic messaging.
3. **Show what's possible** — One sentence about the outcome. Frame it in their language, not product features. This is the bridge between "I see your problem" and "here's the path out."
4. **Specific CTA** — Something they would want even if they don't take a call. A specific asset, a specific question, a specific outcome to discuss.

**Example (AI infrastructure product targeting post-funding startups):**
```
saw you just closed your series a — congrats.

most teams in your spot spend the next 6 months building deployment infrastructure before shipping a single agent to production. your new ML hire ends up being a platform engineer instead of doing what you hired them for.

[product] eliminates that. your team ships agents to production on day one, not month six.

conversation on how to skip the platform phase worth 15 minutes?
```

**Why each line works:**
- Line 1: Observable signal. Proves this isn't a mass blast.
- Line 2: Second-order pain. They know they need to ship fast. They might not have realized their new hire is going to spend months on infra.
- Line 3: Outcome in their language. "Ships to production on day one" not "serverless deployment platform."
- Line 4: Specific CTA about a specific outcome. Not "let's chat about your infrastructure needs."

**Common mistakes with this framework:**
- Using a signal that's too old (3+ months) — feels stalky, not timely
- Naming an obvious pain without the second-order consequence — "I know you need to deploy fast" is what every competitor says
- Making the outcome about the product instead of the buyer — "our platform deploys in 60 seconds" vs "your team ships on day one"
- Generic CTA that doesn't connect to the situation — "want to learn more?" means nothing

---

## FRAMEWORK 2: ANTI-STATUS-QUO

**Psychology:** People don't switch from what they're doing unless you make the cost of inaction feel real. This framework names what they're currently doing (or using), shows why it's costing them more than they realize, and presents the alternative as the obvious rational choice.

**Structure:**
1. **Assume their current approach** — Be specific. Name the tool, the process, or the belief they likely have. Make the assumption accurate enough that they think "yeah, that's exactly what we're doing."
2. **The hidden cost** — What is their current approach costing them that they haven't calculated? Time, money, opportunity cost, team frustration, competitive disadvantage.
3. **The alternative** — Frame it as what smart companies in their position are doing instead. Not as your product, but as a category shift.
4. **CTA with a comparison angle** — Offer to show them the difference, send a comparison, or share a specific insight.

**Example (targeting companies using Azure for document processing):**
```
guessing your team is running document processing on azure ai services — works fine until you hit 100k documents and the accuracy drops off a cliff.

most teams at that scale end up building a custom pipeline on top of azure, which means 2-3 engineers spending months on infrastructure instead of features.

teams that switch to a dedicated document intelligence layer skip that entirely. same accuracy at 100 docs and 1 million docs.

can send you a one-pager comparing azure document ai to [product] for your use case. want me to?
```

**Why this works:**
- The assumption is specific enough to be accurate for the right audience
- The hidden cost (2-3 engineers spending months) is a real number they can calculate
- The alternative is framed as what "teams that switch" do, not what "our product" does
- The CTA offers something tangible (a comparison doc) that has standalone value

**When to use:** When there's a clear competitor or status quo to position against. Works especially well when the competitor has a known weakness at scale.

---

## FRAMEWORK 3: INVESTOR / STAKEHOLDER PRESSURE

**Psychology:** Founders and executives aren't just trying to build a great product — they're trying to satisfy investors, boards, and stakeholders who have specific expectations. When you name the external pressure they're under and show how you help them meet those expectations, you align with a motivation that goes beyond product features.

**Structure:**
1. **Name the external pressure** — Investor expectations, board metrics, next-round fundraising, competitive pressure from a recently-funded rival
2. **Connect to the timeline** — Show why their current pace won't meet the expectation in time
3. **The acceleration** — How the product compresses the timeline
4. **CTA tied to the urgency** — Frame the call as urgent relative to their timeline

**Example (targeting pre-Series B companies):**
```
your series b deck is going to need production AI metrics, not prototypes.

at the current pace, most teams your size have 6-12 months of infrastructure work between here and "AI in production" on a slide. that's a lot of runway spent before you have numbers to show.

what if the infrastructure was done tomorrow and your team spent the next 6 months building traction instead?

worth a 15-min conversation before your next board update?
```

**When to use:** Post-funding (investor expectations set), pre-raise (need metrics), or when a competitor just raised and the target feels competitive pressure.

**Important:** Don't overuse this framework. Not every buyer responds to investor pressure. Technical buyers (engineers, CTOs) often respond better to the diagnostic or anti-status-quo frameworks. Save this for founder/CEO-level outreach or companies where fundraising dynamics are clearly at play.

---

## FRAMEWORK 4: PROOF POINT LEAD

**Psychology:** Numbers are hard to ignore. When you lead with a specific, impressive result, it creates curiosity about how. The prospect's brain goes from "why should I care?" to "how did they do that?" which is exactly where you want them.

**Structure:**
1. **Specific result** — A number, a timeframe, a comparison. Must be specific and impressive. "Improved efficiency" is garbage. "Went from 100 document reviews/day to 1 million" is compelling.
2. **Why it matters for them** — Connect the result to their specific situation. "This matters because you're in the same spot [company in the case study] was 6 months ago."
3. **CTA** — Usually offering to show how, share the case study, or walk through the approach.

**Example:**
```
a fintech team our size shipped their compliance agent from prototype to 1 million document reviews in 60 seconds flat. took them 2 days instead of the 6 months they'd budgeted.

you're building something similar based on your recent [signal]. figured the approach might be relevant.

want me to send over how they did it?
```

**When to use:** When you have a strong case study or proof point that maps directly to the target's situation. Don't use if the proof point is vague or from a very different industry.

---

## FRAMEWORK 5: "FORGOT TO MENTION" FOLLOW-UP

**Psychology:** The best follow-ups don't feel like follow-ups. "Forgot to mention" implies you were thinking about their situation after you sent the first email — which is flattering and makes it feel like a real conversation, not a sequence.

**Structure:**
1. **The casual transition** — "forgot to mention" or "one more thing on this" or "was talking to [someone] and thought of your situation"
2. **New value** — A different angle on the same situation, a proof point, a specific asset, or a deeper insight that wasn't in email 1
3. **Light CTA or reverse CTA** — Even softer than email 1. "Happy to share more if relevant" or "if this isn't your world, ignore me — but figured it was worth flagging"

**Patterns for follow-ups:**

**Pattern A: New proof point**
```
forgot to mention — [company similar to them] was dealing with the same [situation].
they [specific result] in [timeframe]. three things that made the difference:
1. [specific thing]
2. [specific thing]
3. [specific thing]
benchmarks are public if you want them.
```

**Pattern B: New angle on same situation**
```
one more thing on this —

beyond [what email 1 was about], the other thing most teams at your stage miss is [second-order problem].

[one sentence on how the product addresses this too]

figured it was worth mentioning.
```

**Pattern C: Asset offer**
```
forgot to mention — we put together a comparison of [their current tool] vs [product] specifically for teams running [their use case].

happy to send it over if useful. no call needed.
```

**Pattern D: Reverse CTA**
```
totally understand if [situation from email 1] isn't top of mind right now.

if it ever becomes relevant — [product] takes teams from [current state] to [desired state] in [timeframe] instead of [alternative timeframe].

worth bookmarking for when the timing's right.
```

---

## SUBJECT LINE RULES

### Format
- All lowercase. Always. No exceptions.
- No periods at the end.
- 3-6 words ideal. 7 max.
- Make it feel like an internal email, not marketing.
- No question marks unless it's genuinely conversational.

### Good subject lines (feel like internal emails):
- `your ml team`
- `skip the platform hire`
- `quick question on agents`
- `saw your series a`
- `azure vs dedicated doc layer`
- `re: agent deployment` (only for follow-ups, and only if email 1 had a different subject)
- `one more thing`

### Bad subject lines (feel like marketing):
- `Revolutionize Your AI Deployment`
- `Quick Question`
- `Following Up On My Previous Email`
- `[Company Name] + [Product Name] Partnership`
- `Save 50% on Your Infrastructure Costs`
- `I noticed you're hiring...`

### The test: Would you open this if a colleague sent it? If yes, it's a good subject line. If it sounds like something from your promotions tab, kill it.

---

## LENGTH GUIDELINES

### Short variant (default — test this first)
- 40-70 words total
- 3-5 sentences
- 2-3 short paragraphs
- Feels like a quick note, not an essay
- Best for: senior buyers (C-suite, VPs) who skim everything

### Long variant (test second)
- 80-130 words total
- 5-8 sentences
- 3-4 paragraphs
- More framing, more context, more proof points
- Same punchiness — just more substance
- Best for: technical buyers who want more detail before responding, or situations where the context is complex

### Follow-up
- 30-60 words
- 2-4 sentences
- Feels off-the-cuff, not planned
- Should take 15 seconds to read max

### The rule: If it looks dense when you squint at it, it's too long. White space is your friend.

---

## THINGS THAT KILL COLD EMAILS

These are absolute deal-breakers. If you see any of these in a draft, it needs to be rewritten:

- **M-dashes (—)** — The most obvious AI tell. No human types m-dashes in a quick email.
- **Semicolons** — Same reason. Nobody uses semicolons in casual business emails.
- **"I hope this finds you well"** — Spam signal. Immediately deleted.
- **"Just reaching out"** — Means "I have nothing specific to say."
- **"I/we help companies do X"** — Leading with yourself instead of them.
- **Talking about yourself before talking about them** — Every sentence before you mention their situation is a sentence they'll skip.
- **Multiple CTAs** — One email, one ask. Don't give them "we could do A, B, or C."
- **Buzzwords without proof** — "AI-powered," "cutting-edge," "innovative," "revolutionary" — all meaningless without a specific proof point.
- **More than 2 steps before proving the angle** — If you're writing step 3 before knowing if steps 1-2 work, you're guessing.
- **"Is this a priority for you?"** — If it was, they'd have already responded. This question achieves nothing.
- **Passive voice** — "Deployment times can be reduced" vs "your team deploys in 60 seconds." Active, direct, specific.
- **Feature lists** — Nobody reads a list of features in a cold email. Pick the one that matters for their situation.
- **HTML formatting** — Bold text, images, fancy signatures, colored fonts. All of it screams marketing email. Plain text only.
- **Company descriptions** — "We're a Y Combinator-backed startup that..." Nobody cares about your pedigree in a cold email. They care about their problem.
