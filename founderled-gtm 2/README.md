# founderled.io — GTM Knowledge System

> This is the operational brain behind founderled.io's outbound campaigns. Every client engagement, every campaign, every email, every list builds on the frameworks and knowledge stored here. The system gets smarter over time as we learn from real campaign results.

---

## How This System Works

1. **New client comes in** → Run `/onboard-client` → System walks you through discovery, research, and builds the full client brain
2. **Ready to campaign** → Run `/campaign-ideas` → Generates 10-15 situation-based angles ranked by potential
3. **Pick winners** → Run `/campaign-brief` → Builds detailed execution briefs for each angle
4. **Write the emails** → Run `/email-copy` → Generates all variants, follow-ups, and split-specific copy
5. **Build the list** → Run `/list-strategy` → Produces step-by-step Clay build instructions
6. **Launch and learn** → Track results → Update master.md → System gets smarter

Every step reads the previous step's output. Quality compounds forward.

---

## Repo Structure

```
founderled-gtm/
├── .claude/
│   ├── profile.md                    ← Agency identity, methodology, copy rules, principles
│   └── commands/
│       ├── onboard-client.md         ← Full client onboarding (discovery → research → build)
│       ├── campaign-ideas.md         ← Situation mining and angle generation
│       ├── campaign-brief.md         ← Execution briefs from approved ideas
│       ├── email-copy.md             ← Cold email sequences from briefs
│       └── list-strategy.md          ← Clay build plans from briefs
│
├── resources/
│   ├── situation-patterns.md         ← Library of recurring B2B buying situations with Clay signals
│   ├── copy-frameworks.md            ← Email frameworks (diagnostic, anti-status-quo, investor pressure, etc.)
│   ├── objection-handling.md         ← Universal objection responses (email + call)
│   ├── clay-operations.md            ← Clay build guide (providers, waterfalls, workflows, troubleshooting)
│   └── campaign-lifecycle.md         ← Pre-launch checklist, monitoring, post-campaign analysis, reply templates
│
├── clients/
│   ├── _template/                    ← Blank starter for new clients
│   │   ├── master.md                 ← Single source of truth template
│   │   ├── kickoff-notes.md          ← Structured kickoff call extraction
│   │   ├── call-transcripts/
│   │   ├── campaign-briefs/
│   │   ├── copy/
│   │   └── list-strategy/
│   │
│   └── {client-name}/               ← One folder per client (created by /onboard-client)
│       ├── master.md
│       ├── kickoff-notes.md
│       ├── campaign-ideas.md
│       ├── call-transcripts/
│       ├── campaign-briefs/
│       │   ├── {angle-1}.md
│       │   └── {angle-2}.md
│       ├── copy/
│       │   ├── {angle-1}-copy.md
│       │   └── {angle-2}-copy.md
│       └── list-strategy/
│           ├── {angle-1}-list.md
│           └── {angle-2}-list.md
│
└── README.md                         ← This file
```

---

## Slash Commands

| Command | What It Does | When to Use |
|---------|-------------|-------------|
| `/onboard-client` | Full onboarding — collects info, researches the domain, identifies gaps, asks for confirmation, then builds master.md, campaign ideas, briefs, copy, and list strategies | New client engagement |
| `/campaign-ideas` | Mines 10-15 situation-based campaign angles from client data, ranks them, recommends top 5-6 | Starting campaign planning for a client |
| `/campaign-brief` | Turns an approved campaign idea into a complete execution brief with targeting, messaging, objection handling, splits, and test plan | After selecting winning campaign ideas |
| `/email-copy` | Generates 3 short + 2 long email variants, follow-ups for each, and split-specific copy — all following our copy rules | After campaign brief is approved |
| `/list-strategy` | Produces step-by-step Clay build instructions — company discovery, enrichment waterfall, AI qualification, contact search, splitting, export | After campaign brief is approved |

---

## Quick Start

### First Time Setup
1. Clone this repo
2. Install Claude Code (if not already installed)
3. Open terminal, `cd` into this folder
4. Type `claude` to start

### Onboarding a New Client
1. Type `/onboard-client`
2. Give it the client name and domain
3. Drop any materials you have (transcripts, docs, URLs)
4. It will research the client, ask questions, present findings for confirmation
5. Once confirmed, it builds everything into `clients/{client-name}/`
6. `git add . && git commit -m "Onboard {client}" && git push`

### Running a Campaign
1. Type `/campaign-ideas` → pick a client → review the 10-15 ideas → select top 5-6
2. Type `/campaign-brief` → pick a client and idea → review the brief → approve
3. Type `/email-copy` → pick a client and brief → review variants → approve
4. Type `/list-strategy` → pick a client and brief → follow the Clay build plan
5. Build the list in Clay following the plan
6. Run through the pre-launch checklist in `resources/campaign-lifecycle.md`
7. Launch
8. Monitor using the guidelines in `resources/campaign-lifecycle.md`
9. After 2-3 weeks, run post-campaign analysis
10. Update `clients/{client}/master.md` Campaign History table with results
11. `git add . && git commit -m "{client} - {campaign} results" && git push`

---

## Resource Documents

| Document | What It Contains | When to Reference |
|----------|-----------------|-------------------|
| `situation-patterns.md` | 15+ recurring B2B buying situations with triggers, pains, urgency drivers, Clay signals, messaging angles, and split strategies | When generating campaign ideas |
| `copy-frameworks.md` | 5 email frameworks (Diagnostic Opener, Anti-Status-Quo, Investor Pressure, Proof Point Lead, Follow-Up patterns) with examples, subject line rules, length guidelines, and kill list | When writing email copy |
| `objection-handling.md` | Pricing, timing, trust, and technical objections with email pre-handling and call response strategies | When building briefs and writing copy |
| `clay-operations.md` | Provider-by-provider guide (Apollo, Surfe, Ark, BuiltWith, Crunchbase), waterfall methodology, AI column best practices, common workflows, troubleshooting | When building lists in Clay |
| `campaign-lifecycle.md` | Pre-launch checklist, daily/weekly monitoring guidelines, when to pause/kill/scale, post-campaign analysis framework, reply management templates | Before launching and throughout campaign lifecycle |

---

## Core Methodology

### Situations Over Personas
We don't target "VP Engineering at Series B SaaS." We target "Series B company that just hired their first ML engineer but has no deployment infrastructure." Situations have triggers, pains, and urgency. Personas have demographics.

### Stealth Offers
We test 48 offer angles in 90 days. The market decides which wins. We stay agnostic. Our taste picks the tests. The market picks the winners.

### Diagnostic Messaging
First emails diagnose, they don't pitch. Name their situation. Articulate the pain they haven't said out loud. Show what's possible. Then offer something specific.

### Test Angles Not Tones
Every email variant tests a different strategic argument, not the same argument with different words. "Investor pressure" vs "tool frustration" vs "opportunity cost" — not "friendly" vs "professional."

### Category of One
Every client needs a unique mechanism — the thing that makes direct comparison impossible. Not features. Frameable differentiators that competitors can't claim without lying.

---

## Key Rules

### Copy Rules (Non-Negotiable)
- Lowercase subject lines always
- No m-dashes (—) — the #1 AI tell
- No semicolons
- Diagnostic first, pitch second
- 2-step sequences to start
- Specific CTAs: "conversation on how to [outcome]" not "let's chat"
- Write as a person: first person singular, conversational, plain text
- Position against the status quo, not competitors directly

### Process Rules
- Never build prematurely — confirm before executing
- Always qualify companies before enriching contacts (save credits)
- Waterfall everything — no single provider has full coverage
- Update master.md with every campaign result — the system gets smarter
- Spot-check AI columns — verify accuracy on 10-15 rows before trusting

---

## Growing the System

This repo is a living system. It gets smarter every time we:
- Add a new situation pattern discovered from a campaign
- Update copy frameworks based on what's actually working
- Add new objections found in replies
- Improve Clay workflows based on what we've learned about data providers
- Update client master.md files with campaign results and learnings

Every team member should feel empowered to add to the resource docs when they learn something new. The more operational knowledge lives here, the less dependent we are on any one person's memory.
