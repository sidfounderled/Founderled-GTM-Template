# Campaign Lifecycle — Launch, Monitor, Iterate

> This document covers everything that happens AFTER the strategy work is done. From pre-launch checks to live monitoring to post-campaign analysis. Following this process ensures we don't waste good strategy with bad execution.

---

## PRE-LAUNCH CHECKLIST

Run through every item before any campaign goes live. A single missed step can tank deliverability or burn a list.

### Infrastructure (One-Time Per Client, Verify Per Campaign)
- [ ] Sending domains purchased and configured (separate from client's primary domain)
- [ ] DNS records verified — SPF, DKIM, DMARC all passing for every sending domain
- [ ] Warmup completed — minimum 2 weeks of gradual volume increase, inbox placement above 90%
- [ ] Sending tool configured — correct from-name, reply-to address, tracking settings
- [ ] Reply forwarding tested — send a test reply and confirm it arrives in the right inbox
- [ ] Unsubscribe mechanism in place (CAN-SPAM compliance)

### List Quality
- [ ] Every contact has a verified email (valid or catch-all — no unverified, invalid, or unknown)
- [ ] No duplicate domains in the send list
- [ ] Deduplicated against client's CRM / existing customers
- [ ] Deduplicated against other active campaigns
- [ ] Titles manually spot-checked (10-15 random contacts — are they actually the right people?)
- [ ] Company fit spot-checked (10-15 random companies — do they fit the situation?)
- [ ] Personalization fields populated (no blank {{variables}} that would show in the email)
- [ ] Total volume matches the campaign brief estimate (flag if significantly different)
- [ ] Splits are properly tagged and balanced

### Copy Quality
- [ ] All variants loaded in the sending tool
- [ ] Subject lines are lowercase (some sending tools auto-capitalize — verify after loading)
- [ ] No m-dashes in any email (search for "—" across all variants)
- [ ] No semicolons in any email
- [ ] No exclamation marks
- [ ] Personalization variables render correctly (send test emails with real data)
- [ ] Follow-ups are linked to the correct Email 1 variants
- [ ] Step timing set correctly (3-4 day gap between emails)
- [ ] Each variant is correctly assigned to its split

### Operations
- [ ] Campaign tagged for tracking (client name, campaign label, date, split)
- [ ] Reply management owner assigned (who monitors replies, response SLA)
- [ ] Positive reply workflow confirmed (who books the call, using what calendar link)
- [ ] Negative reply workflow confirmed (who manages unsubscribes)
- [ ] Daily send volume set (25-30 per mailbox per day max)
- [ ] Send schedule set (business hours in prospect's timezone, typically 8-11 AM)
- [ ] Client has approved the angle, copy, and list criteria

### Final Test
- [ ] Send test emails to at least 3 internal addresses (different email providers — Gmail, Outlook, etc.)
- [ ] Verify emails arrive in primary inbox, not promotions or spam
- [ ] Verify the email looks right on mobile
- [ ] Verify all links work (if any — usually none in cold email)
- [ ] Verify the plain text rendering looks clean

---

## LIVE CAMPAIGN MONITORING

### Daily Checks (First 7 Days)
Run these every day for the first week:

| Check | Where to Look | Action If Abnormal |
|-------|--------------|-------------------|
| Bounce rate | Sending tool dashboard | If above 5%: PAUSE immediately. Likely a list quality issue. Review bounced addresses. |
| Spam complaint rate | Sending tool / email provider | If above 0.1%: PAUSE. Review copy for spam triggers. Check deliverability. |
| Open rate (if tracked) | Sending tool | Below 20%: Possible deliverability issue or weak subject lines. |
| Reply rate | Inbox / sending tool | Track total replies AND positive vs negative ratio. |
| Unsubscribe rate | Sending tool | High unsubscribes = wrong audience or irrelevant messaging. |
| Inbox placement | Deliverability monitoring tool | If inbox rate drops below 85%: Reduce volume, check domain health. |

### Weekly Checks (Ongoing)
| Check | What to Look For | Action |
|-------|-----------------|--------|
| Variant performance | Which variants have highest reply rate? Highest positive reply rate? | After 50-75 sends per variant: pause underperformers. |
| Split performance | Which split is outperforming? | After 75+ sends per split: reallocate volume to winner. |
| Reply quality | Are replies from the right people? Are they asking the right questions? | If replies are from wrong titles or off-topic: list quality issue. |
| Call booking rate | How many replies convert to booked calls? | If replies are positive but calls aren't booking: the handoff process needs work. |
| Deliverability trend | Is inbox placement stable, improving, or declining? | Declining trend = slow down volume, rotate domains. |

### When to Pause a Campaign
Pause IMMEDIATELY if any of these happen:
1. Bounce rate exceeds 5% on any day
2. Spam complaints exceed 0.1%
3. Inbox placement drops below 75%
4. All replies are negative or hostile
5. Client requests a pause

### When to Kill a Variant
Kill a variant (stop sending, reallocate volume) when:
1. After 75+ sends, reply rate is below 1% AND zero positive replies
2. All replies to this variant are negative
3. A different variant is clearly outperforming (2x+ reply rate with statistical significance)

### When to Scale a Winner
Double down on a variant when:
1. Reply rate is above 3% with 50%+ positive sentiment after 75+ sends
2. It's consistently outperforming other variants
3. Calls are booking from this variant's replies

**Scaling steps:**
1. Increase daily send volume for the winning variant (stay under 40/day/mailbox)
2. Expand the list — can we find more companies in this situation?
3. Consider adding step 3 to the winning sequence (only after step 1+2 are proven)
4. Test the winning angle with adjacent situations

---

## POST-CAMPAIGN ANALYSIS

Run this analysis after every campaign completes (or after 2-3 weeks of a long-running campaign).

### Performance Summary Table

| Metric | Variant A | Variant B | Variant C | Long A | Long B |
|--------|----------|----------|----------|--------|--------|
| Emails sent | | | | | |
| Open rate | | | | | |
| Reply rate | | | | | |
| Positive reply rate | | | | | |
| Negative reply rate | | | | | |
| Calls booked | | | | | |
| Calls completed | | | | | |
| Cost per reply | | | | | |
| Cost per call | | | | | |

### Split Performance

| Metric | Split A | Split B |
|--------|---------|---------|
| Emails sent | | |
| Reply rate | | |
| Positive reply rate | | |
| Calls booked | | |
| Key learning | | |

### Qualitative Analysis

**What replies told us:**
{Read every reply. Categorize them:}
- Interested and fit: {count} — {common themes in their responses}
- Interested but bad timing: {count} — {when to re-engage}
- Wrong person, referred elsewhere: {count} — {who did they refer to? Should we target that title instead?}
- Not interested, polite: {count} — {any patterns in why?}
- Not interested, hostile: {count} — {what triggered the negative reaction?}
- Auto-reply/OOO: {count}

**What we learned about the audience:**
{What surprised us? What confirmed our hypothesis? What was wrong?}
- {e.g., "CTOs at this stage are NOT the decision maker — they referred us to VP Engineering in 4/6 cases"}
- {e.g., "The 'investor pressure' angle got the strongest emotional responses — but from the wrong titles"}
- {e.g., "Companies that had JUST raised (0-3 months) replied at 2x the rate of those 6-12 months post-raise"}

**What we learned about the messaging:**
- Winning angle: {which variant won and why we think it resonated}
- Losing angle: {which variant lost and what that tells us}
- Subject line performance: {which subject lines had highest open rates}
- CTA performance: {which CTAs got the most positive responses}
- Follow-up performance: {which follow-up pattern worked best}

### Action Items

**For this campaign:**
- [ ] {e.g., "Scale winning variant — expand list with same situation criteria"}
- [ ] {e.g., "Kill variant C — zero positive replies after 100 sends"}
- [ ] {e.g., "Add step 3 to winning sequence — asset offer follow-up"}
- [ ] {e.g., "Re-target 'bad timing' replies in 30 days"}

**For the client's master.md:**
- [ ] Update Campaign History table with results
- [ ] Add new messaging insights to "Do Say / Don't Say" section
- [ ] Add new objections discovered from replies
- [ ] Update ICP if we learned something about who actually buys
- [ ] Update decision maker table if we learned about title preferences

**For the system (resources folder):**
- [ ] {e.g., "Add 'post-funding urgency decays after 3 months' to situation-patterns.md"}
- [ ] {e.g., "Add 'reverse CTA outperformed direct CTA for VP-level contacts' to copy-frameworks.md"}
- [ ] {e.g., "Add 'compliance concern' to objection-handling.md — came up in 3 replies"}

---

## REPLY MANAGEMENT TEMPLATES

### Positive Reply — Book the Call
```
hey {first_name}, appreciate the response.

here is a link to grab a time that works: {calendar_link}

looking forward to it.

{sender_name}
```

### Positive but Bad Timing — Set Future Follow-Up
```
totally makes sense, {first_name}. no rush on this.

i will circle back in {timeframe they mentioned} to see if timing is better.

in the meantime, happy to send over {relevant asset} so you have it when you are ready.

{sender_name}
```

### Referred to Someone Else
```
appreciate the redirect, {first_name}. i will reach out to {referred_person} directly.

thanks for pointing me the right way.

{sender_name}
```

### Negative / Not Interested — Graceful Exit
```
no worries at all, {first_name}. appreciate you letting me know.

if anything changes down the road, happy to be a resource.

{sender_name}
```

### "Tell Me More" — Don't Over-Sell
```
sure thing, {first_name}. the short version:

{one sentence describing the outcome, not the product}

{one sentence with a specific proof point}

{one sentence CTA — suggest a quick call or offer to send a specific asset}

{sender_name}
```

**Reply management rules:**
- Respond within 2 hours during business hours (4 hours max)
- Keep replies SHORT. 2-4 sentences.
- Never send a wall of text in a reply — if they want details, that's what the call is for
- If they ask about pricing, suggest a quick call instead of quoting in email
- Log every reply and its category in the campaign tracking
