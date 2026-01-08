# CoverPath: Meeting Game Plan with Brad (Allstate)

## The Opportunity

Brad owns an Allstate agency. You're building CoverPath to generate high-volume insurance leads. This meeting is about aligning on vision, roles, and next steps.

**Why this matters:** Allstate agents are always hungry for quality leads. The typical agent pays $20-50+ per exclusive lead depending on product line and quality. If you can deliver volume at quality, you have a real business.

---

## YOUR POSITION GOING IN

You need to own this meeting. That means knowing:
1. What you're building and why it will work
2. What you need from Brad
3. What Brad gets out of this
4. All the directions this could go

---

## BUSINESS MODEL OPTIONS

### Option A: Captive Lead Gen (Build for Brad)
**What it is:** You build a lead funnel specifically for Brad's agency. He's your only customer.

| Pros | Cons |
|------|------|
| Guaranteed buyer | Limited upside |
| Fast feedback loop | Dependent on one relationship |
| Lower complexity | Not really a "business" |
| Can start immediately | Brad has all the leverage |

**Best if:** You want low risk, quick cash flow, learning opportunity

---

### Option B: Brad as Pilot Customer (Scale Later)
**What it is:** Brad is your first customer and proving ground. Once you nail his funnel, you sell to other Allstate agents, then other carriers.

| Pros | Cons |
|------|------|
| Real validation | Longer path to scale |
| Brad's feedback improves product | Need to balance Brad's needs vs. platform |
| Scalable business model | More complex to build |
| Brad could be reference/case study | May need more capital |

**Best if:** You want to build a real lead gen company

---

### Option C: Brad as Partner/Investor
**What it is:** Brad puts in capital and/or industry expertise. You build the platform together and share upside.

| Pros | Cons |
|------|------|
| Shared risk | Shared equity/profits |
| His industry knowledge | Decision-making complexity |
| His network of agents | Partnership dynamics |
| More capital for growth | Legal/structure complexity |

**Best if:** You need capital or industry connections and trust Brad long-term

---

## LEAD GENERATION STRATEGIES

### Strategy 1: Paid Media Funnels
**How it works:** Run Facebook/Google ads → Landing page → Form fill → Lead to Brad

```
[Ad] → [Landing Page] → [Quote Form] → [Lead Delivered] → [Brad Closes]
```

**Unit Economics Example (Auto):**
- Cost per click: $2-5
- Landing page conversion: 10-20%
- Cost per lead: $15-30
- Sell to Brad: $25-45
- Margin: $10-15/lead

**What you need:**
- Landing pages (can build fast)
- Ad accounts & budget
- Lead delivery system (CRM integration, email, or simple dashboard)
- Tracking/attribution

**Pros:** Fast to test, scalable, proven model
**Cons:** Competitive, margins can compress, compliance complexity

---

### Strategy 2: Content/SEO Play
**How it works:** Build content sites that rank for insurance queries → Capture leads organically

**Examples:**
- "Best car insurance in [city]"
- "How much is Allstate car insurance?"
- "Allstate vs State Farm"

**What you need:**
- Content sites
- SEO expertise
- Time (3-6+ months to rank)
- Lead capture forms

**Pros:** Lower ongoing costs, defensible, compounds over time
**Cons:** Slow to start, Google algorithm risk, requires content investment

---

### Strategy 3: Comparison/Quote Engine
**How it works:** Build a site where users compare insurance quotes. Capture info, route leads.

**What you need:**
- Quote comparison UI
- Either real API integrations OR "request quotes" model
- Trust signals, compliance
- More complex tech build

**Pros:** High intent leads, premium pricing, brand-building
**Cons:** Most complex to build, competitive space

---

### Strategy 4: Data-Driven Prospecting
**How it works:** Use data sources to identify prospects (new homeowners, new car registrations, life events) and generate outbound leads.

**What you need:**
- Data sources/partnerships
- Enrichment tools
- Outbound infrastructure
- TCPA compliance (critical)

**Pros:** Unique angle, less competition
**Cons:** Compliance risk, data costs, lower intent leads

---

## ALLSTATE-SPECIFIC CONSIDERATIONS

### What Brad Probably Cares About:
1. **Lead quality** - Do they convert to policies?
2. **Lead exclusivity** - Is he competing against other agents for the same lead?
3. **Cost per acquisition** - What's his all-in cost to write a policy?
4. **Compliance** - Allstate has strict brand/compliance rules
5. **Volume consistency** - Can you deliver steady flow, not feast/famine?

### Allstate Product Lines (Revenue Potential):
| Product | Avg Premium | Commission | Lead Value |
|---------|-------------|------------|------------|
| Auto | $1,200/yr | 10-15% | $25-45 |
| Home | $1,500/yr | 10-15% | $30-50 |
| Bundle | $2,500/yr | 10-15% | $50-80 |
| Life | $500-2k/yr | 50-100% 1st yr | $30-60 |

### Compliance Notes:
- Can't use Allstate branding without approval
- TCPA compliance for any calls/texts
- State insurance marketing regulations
- Do Not Call list compliance
- Lead aging requirements (how fresh?)

---

## TECHNICAL ARCHITECTURE OPTIONS

### MVP / Quick Start (2-4 weeks)
```
Landing Page (Webflow/Carrd/Custom)
     ↓
Form (Typeform/Custom)
     ↓
Zapier/Make automation
     ↓
Google Sheet / Airtable / Simple CRM
     ↓
Email/SMS notification to Brad
```

**Cost:** $50-200/month + ad spend
**Best for:** Testing the concept fast

---

### Scalable Platform (1-3 months)
```
Custom Landing Pages
     ↓
Lead Capture API
     ↓
Lead Database (Postgres)
     ↓
Lead Routing Engine
     ↓
Agent Dashboard + CRM Integration
     ↓
Reporting/Analytics
```

**Tech Stack Options:**
- Frontend: Next.js, React, or simple HTML/Tailwind
- Backend: Node.js, Python (FastAPI), or serverless
- Database: PostgreSQL, Supabase
- Hosting: Vercel, Railway, AWS

**Best for:** Building a real business, multiple agents

---

### Enterprise/Platform (3-6+ months)
- Multi-carrier support
- Real-time bidding for leads
- Agent self-service portal
- API for lead delivery
- Advanced analytics/attribution
- White-label options

---

## KEY QUESTIONS TO ANSWER WITH BRAD

### About the Opportunity:
1. How many leads does Brad currently buy? From where? At what cost?
2. What's his close rate on purchased leads vs. referrals?
3. What makes a "good lead" vs "bad lead" in his experience?
4. What's his capacity? How many leads/week can he handle?

### About the Relationship:
1. Does Brad want to be a customer, partner, or investor?
2. Is he willing to be exclusive, or will he keep buying from others?
3. What's he willing to pay per lead? Per product line?
4. Is he open to rev-share or performance-based pricing?

### About Scaling:
1. Does Brad know other agents who need leads?
2. Would he refer you to his network once you prove it works?
3. Is there opportunity to expand within his agency (other products)?

### About Your Role:
1. What does Brad expect you to handle vs. what does he handle?
2. How much capital (if any) is he putting in?
3. What's the decision-making process?

---

## MEETING TALKING POINTS

### Your Pitch:
> "I'm building CoverPath to generate high-quality insurance leads at scale. I want to start by proving the model with your agency - delivering exclusive leads at a price that makes sense for both of us. Once we nail the formula, there's opportunity to scale this to other agents and build a real business. I'm here to figure out how we structure this so it's a win-win."

### Your Ask:
1. **Commitment:** Will Brad commit to buying X leads/week at $Y price?
2. **Feedback loop:** Will Brad share conversion data so you can optimize?
3. **Timeline:** Can you start testing within [X weeks]?
4. **Investment (if applicable):** Is Brad putting capital in?

### Your Value:
- You build the tech and run the marketing
- You take the risk on ad spend (or split it)
- You deliver leads directly to his preferred format
- You optimize based on his feedback

---

## PRICING MODELS TO PROPOSE

### Model 1: Per Lead (Simple)
- Pay per delivered lead
- Example: $30/auto lead, $40/home lead
- You take the risk on ad costs

### Model 2: Revenue Share
- Lower per-lead cost + % of written premium
- Example: $15/lead + 10% of first year premium
- Aligned incentives, but need tracking

### Model 3: Retainer + Performance
- Monthly retainer covers your costs
- Bonus for leads that convert
- Example: $2k/month + $20/converted lead

### Model 4: Cost-Plus
- Brad reimburses ad spend + markup
- Example: Ad cost + 40% margin
- Lower risk for you, transparent for Brad

---

## DECISIONS TO MAKE IN THE MEETING

| Decision | Options | Recommendation |
|----------|---------|----------------|
| Relationship structure | Customer / Partner / Investor | Start as customer, revisit partnership later |
| Product focus | Auto / Home / Bundle / Life | Start with Auto (highest volume), add Home for bundles |
| Lead gen strategy | Paid ads / SEO / Both | Paid ads first (faster validation) |
| Pricing model | Per lead / Rev share / Retainer | Per lead (simple, clear) |
| Exclusivity | Exclusive to Brad / Sell to others | Exclusive initially, revisit at scale |
| Tech approach | MVP / Full build | MVP first, iterate |
| Timeline | Start date, milestones | 2-week MVP, 30-day pilot |

---

## YOUR PREP CHECKLIST

### Before the Meeting:
- [ ] Know your numbers (estimated CPL, margins, volume)
- [ ] Have a clear ask (what do you need from Brad?)
- [ ] Know your walk-away (what's the minimum deal you'd accept?)
- [ ] Prepare questions about his current lead buying
- [ ] Have a rough timeline/milestones ready

### During the Meeting:
- [ ] Listen first - understand Brad's pain points and goals
- [ ] Present options, not just one plan
- [ ] Be confident but open to his input
- [ ] Get specific commitments (numbers, timelines)
- [ ] Agree on next steps before leaving

### After the Meeting:
- [ ] Send summary email with agreed points
- [ ] Start building MVP immediately
- [ ] Set up regular check-in cadence

---

## POTENTIAL RISKS & OBJECTIONS

| Objection | Response |
|-----------|----------|
| "I already buy leads from [vendor]" | "Great - what's working and what isn't? I can tailor this to beat that." |
| "Lead quality is usually bad" | "That's exactly why I want your feedback loop. We'll optimize for leads that actually close." |
| "I don't want to pay upfront" | "Let's start with a small test - 50 leads. If they don't convert, we adjust." |
| "What if this doesn't work?" | "We start small, test fast, and iterate. Minimal risk for both of us." |
| "Why should I trust you?" | "Let's do a 30-day pilot. Results speak for themselves." |

---

## NEXT STEPS (Post-Meeting)

Assuming you reach agreement:

**Week 1-2:**
- Set up landing page
- Create ad accounts
- Build basic lead capture
- Connect delivery to Brad (email/CRM)

**Week 3-4:**
- Launch test campaigns
- Start delivering leads
- Get feedback from Brad
- Optimize based on results

**Month 2:**
- Scale what's working
- Kill what isn't
- Discuss expansion (more products, more agents)

---

## SUMMARY: HOW TO OWN THIS MEETING

1. **Know your stuff** - Understand lead gen economics, Allstate's products, compliance basics
2. **Have options** - Present multiple paths, let Brad weigh in
3. **Ask good questions** - Learn about his current situation and pain points
4. **Get specific** - Leave with numbers, timelines, commitments
5. **Be confident** - You're bringing value, not asking for a favor
6. **Start small** - Propose a pilot to reduce risk for both sides

**Your goal:** Leave with a clear agreement on structure, pricing, and timeline to start testing.

---

*Good luck tomorrow. You've got this.*
