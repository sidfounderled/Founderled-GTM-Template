# Objection Handling Library

> This is the universal objection library. Client-specific objections go in their master.md. This doc covers patterns that appear across most B2B SaaS and tech clients. Every objection has two response contexts: how to pre-handle it in cold email copy (before they ever say it) and how to handle it in real-time on a call or in a reply.

---

## HOW OBJECTIONS ACTUALLY WORK

Most agencies treat objections as problems to overcome. We treat them as information about the buyer's worldview.

When a prospect objects, they're telling you one of three things:
1. **"You haven't earned my trust yet"** — They need more proof, not more arguing
2. **"This isn't the right time"** — They may be right, and pushing harder makes you annoying
3. **"I don't understand how this applies to me"** — Your messaging missed the mark, not their judgment

The goal of objection handling is NOT to "overcome" objections. It's to understand what's behind them and address the real concern. Sometimes the right response is to back off. Sometimes it's to reframe. Sometimes it's to provide a specific proof point.

**In cold email:** We pre-handle the top 1-2 objections for each audience IN the email itself. Don't wait for the reply to address what they're already thinking.

**On calls and in replies:** We acknowledge the concern, ask a clarifying question, then address the specific version of the concern they have (not the generic version).

---

## PRICING OBJECTIONS

### "It seems expensive" / "What's the pricing?"
**What they actually mean:** They don't see the ROI yet. They're mentally comparing the price to what they'd pay for an alternative (including doing nothing or building in-house).

**In email (pre-handle):**
Never mention pricing in cold email. Instead, frame the cost of their current approach:
- "your team is spending [X hours/week] on [task]. at their loaded cost, that's $[Y]/month on work that could be automated"
- "a platform engineer costs $150-180K/year. [product] costs a fraction of that and is live in days, not months"
- Frame as investment with ROI, not cost: "teams typically see [X result] within [timeframe]"

**In reply/on call:**
- "What are you comparing it to?" — This reveals their mental anchor. If they're comparing to free/open-source, that's a different conversation than if they're comparing to a competitor.
- "If we could get you from [current state] to [desired state] in [timeframe], what would that be worth to your business?" — Shift from cost to value.
- Never justify the price. Justify the outcome.

---

### "We can build this in-house"
**What they actually mean:** Their engineers are confident they can replicate the core functionality. This is ego as much as economics.

**In email (pre-handle):**
- "you can absolutely build this in-house. the question is whether you want your team spending 6 months on infrastructure or 6 months on your actual product."
- The IP angle: "the advantage of keeping your agent logic in-house while offloading the infrastructure layer — your IP stays yours, the commodity stuff is handled"
- Frame build-in-house as a time decision, not a capability decision: "your team can definitely build this. the question is whether this is the highest-value use of their next 6 months."

**In reply/on call:**
- Never challenge their team's ability. That's insulting and they'll dig in.
- "Totally agree your team could build this. Most of our customers' teams could too. They chose not to because [specific reason — time to market, opportunity cost, maintenance burden]."
- Ask: "What's your timeline for getting this to production?" Then show how the platform compresses that timeline.
- The maintenance argument: "Building it is 20% of the work. Maintaining it, scaling it, keeping it reliable — that's the other 80% that never stops."

---

### "Open source gets us 80% there"
**What they actually mean:** They've evaluated open source alternatives and think the gap between free and paid is small.

**In email (pre-handle):**
- "open source gets you 80% to a prototype. the last 20% — reliability at scale, compliance, production monitoring — is where teams get stuck for months."
- The 80/20 flip: "the 20% that open source doesn't cover is the 20% that determines whether your system works in production or just in demos"

**In reply/on call:**
- "Which open source tool are you using? I'd love to know how it's working for you." — Genuine curiosity, not defensiveness.
- Ask what they're using for the remaining 20%. That's where the pain lives.
- "Most teams start with open source and it works great at small scale. The conversation usually happens when they hit [specific scale threshold] and the open source solution starts breaking. Where are you on that curve?"

---

## TIMING OBJECTIONS

### "Not a priority right now"
**What they actually mean:** Either genuinely bad timing (they're in the middle of something else), or they don't see the urgency yet (your messaging didn't connect the pain to a deadline).

**In email (pre-handle):**
You can't really pre-handle this in the first email. But you can in the follow-up:
- "totally understand if this isn't top of mind right now. if it ever becomes relevant — [product] takes teams from [current state] to [desired state] in [timeframe]. worth bookmarking."
- The "not going anywhere" angle: leave the door open without being pushy

**In reply/on call:**
- Don't push. "Makes sense. What is top of mind for you right now?" — Sometimes their current priority is blocked by the thing you solve.
- Offer something low-commitment: "Happy to send over a one-pager for when the timing's right. No call needed."
- Set a future touchpoint: "Totally get it. Would it make sense to reconnect in [timeframe]?"
- The insight angle: "Out of curiosity, when do you think this will move up the priority list? I might be able to share some prep work that makes it easier when you're ready."

---

### "We're in the middle of [other project]"
**What they actually mean:** Bandwidth is the constraint, not interest. They literally can't take on another initiative right now.

**In email (pre-handle):**
- Frame implementation as lightweight: "most teams set this up alongside existing work — no dedicated migration project needed"
- Time-to-value framing: "live in a day, not a quarter"

**In reply/on call:**
- "When does [other project] wrap up? We could time this so everything is set up right when your team has capacity."
- Show that your solution doesn't compete with their current project: "This actually runs in parallel with [project type]. Most teams set it up in [short timeframe] without disrupting ongoing work."
- Respect their bandwidth. If they're genuinely slammed, pushing is counterproductive.

---

### "We just signed with [competitor]"
**What they actually mean:** They recently made a commitment and switching feels premature and wasteful, regardless of whether the competitor is good or bad.

**In email (pre-handle):**
You generally won't know this in advance. But if you're targeting companies likely using a competitor:
- "if you're already using [competitor], this might not be relevant yet. but when [specific known limitation] starts slowing you down at scale, there's an alternative that handles it natively."

**In reply/on call:**
- Never attack their decision. They'll defend it out of principle.
- "Makes total sense. How's it going so far?" — Genuine curiosity. If there's early pain, they'll tell you.
- Plant a seed: "Glad it's working for you. If you ever hit [specific known limitation of competitor], we've helped a few teams in that exact spot. Happy to be a resource down the road."
- The comparison CTA: "Totally respect the decision. If you're ever curious how [product] compares specifically for [their use case], I can send a one-pager. Zero pressure."

---

## TRUST OBJECTIONS

### "I've never heard of you"
**What they actually mean:** They need social proof or credibility signals before they'll invest time in a conversation.

**In email (pre-handle):**
- Lead with a proof point in the email itself: "[specific company type] teams use us to [specific outcome]"
- Name-drop carefully (only with permission): "companies like [logo 1], [logo 2] use [product] for [use case]"
- Specific numbers over brand names: "50 teams have deployed [X] through [product] in the last 6 months" is more credible than "trusted by leading companies"

**In reply/on call:**
- Don't over-explain your company story. Nobody cares about your founding narrative in a cold interaction.
- Offer tangible proof: "Totally fair. Here's a case study from [company similar to theirs] — might give you a better sense of what we do."
- The demo offer: "Easiest way to evaluate is to see it. Happy to do a 15-minute walkthrough — no pitch, just product."

---

### "How is this different from [competitor]?"
**What they actually mean:** They're actively evaluating. This is a BUYING signal, not an objection. They want to understand positioning to make a decision.

**In email (pre-handle):**
- Pick ONE differentiator, not five. "The biggest difference between [product] and [competitor] is [unique mechanism]. That means [specific outcome they care about]."
- Comparison CTA: "Happy to send a side-by-side comparison for your specific use case."

**In reply/on call:**
- "Great question. The biggest difference is [unique mechanism]. [Competitor] does X, which works well for [use case]. We do Y, which is specifically built for [their use case]. Here's what that means in practice..."
- Never list 10 features. Pick the one that matters most for their specific situation.
- Acknowledge what the competitor does well: "They're solid at [thing]. Where we're different is [thing]." — This builds credibility because you're being honest, not just selling.

---

### "Our compliance/security team won't approve this"
**What they actually mean:** Security is a real gating factor for their organization. This isn't a brush-off — it's a real constraint.

**In email (pre-handle):**
- If the product has compliance certs: "[Product] is SOC2 compliant / HIPAA compliant / [cert]. Deploys on your private cloud. Your compliance team can review in a day."
- The deployment model matters: "Runs on your infrastructure, your VPC. Data never leaves your environment."

**In reply/on call:**
- "Totally understand. What's your compliance team's primary concern — data residency, access controls, audit trails?" — Get specific about their requirements.
- Offer to provide compliance documentation directly: "Happy to send our SOC2 report / security whitepaper directly to your security team."
- Offer a compliance-focused call: "We can set up a 15-minute call with your security team and our security lead. Usually resolves concerns in one session."

---

## TECHNICAL OBJECTIONS

### "We need [specific feature] that you don't have"
**What they actually mean:** There's a hard requirement that they believe is a dealbreaker.

**In email (pre-handle):**
- Don't address feature gaps you can't solve. Focus on what you do that nobody else does.
- The wedge strategy: "We're not trying to replace everything. We're the [specific layer] that makes everything else work better."

**In reply/on call:**
- "Tell me more about why you need [feature]." — Often the underlying need can be met differently than the specific feature they're asking for.
- If it's a real gap: "That's not something we do today. If [specific layer / what you do offer] is valuable enough on its own, it might be worth evaluating separately. If not, totally understand."
- Honesty > sales: "We don't do [feature], and I don't want to waste your time pretending we do. If that's a dealbreaker, I get it. If the [what you do] side is still relevant, happy to focus the conversation there."

---

### "We're worried about vendor lock-in"
**What they actually mean:** They've been burned before or they've heard horror stories. They want to maintain optionality.

**In email (pre-handle):**
- "Your agent logic stays yours. We're the infrastructure layer, not the agent framework. Switch any time."
- "Runs on your cloud. Your code. Nothing proprietary that locks you in."
- The portability angle: specifically describe what's portable and what's the platform's responsibility

**In reply/on call:**
- "What specifically are you concerned about? Data portability? Code portability? Switching costs?" — Different concerns need different answers.
- Show the exit path: "If you decided to leave tomorrow, here's exactly what that looks like: [specific steps]. We've designed it so there's no lock-in."
- The trust play: "A platform that needs lock-in to retain customers isn't a great platform. We retain customers because the product is better, not because switching is hard."

---

### "Our stack is [language/framework] and you only support [other]"
**What they actually mean:** Technical incompatibility. This might be a real disqualifier.

**In email (pre-handle):**
- If this is a known constraint (e.g., Python-only product), make sure the list is filtered before emailing. Don't email Ruby shops about a Python-only platform.
- If it's an API-based product: "Language agnostic — if you can make an HTTP request, it works with your stack."

**In reply/on call:**
- Confirm the constraint: "Just to clarify — you're running [language/framework] and need [specific integration]. Is that right?"
- If there's a workaround, share it honestly with effort level: "We have a REST API that works with any language. Most [their language] teams integrate in [timeframe]."
- If it's a real blocker: "That's a genuine constraint. We don't support [language/framework] today. I don't want to waste your time trying to make it work."

---

## HOW TO USE THIS IN CAMPAIGNS

1. **Before writing copy:** Read the client's objection section in their master.md. Identify the top 2 objections for the specific audience you're targeting.
2. **In email 1:** Pre-handle the #1 objection naturally within the email. Don't call it an objection — weave the counter into the framing.
3. **In email 2 (follow-up):** Pre-handle objection #2, either through a proof point that counters it or through a reverse CTA that acknowledges it.
4. **For sales calls:** Brief the client's sales team on the top objections and recommended responses. This is part of the sales enablement we deliver.
5. **After campaigns:** New objections that surface in replies get added to the client's master.md AND to this library if they're universal enough.
