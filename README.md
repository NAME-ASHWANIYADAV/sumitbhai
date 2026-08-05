# Sutra — One Thread Across Every Channel

**An AI orchestration layer for omnichannel customer experience.**

*Candidate submission · August 2026*

---

## The 60-second version

Customers today talk to a business on WhatsApp, then call, then email — and start over every time. Every vendor answers this with "put a bot on more channels." That misses the actual failure: **channel-siloed context**. The bot on WhatsApp doesn't know what the customer said on the phone twenty minutes ago, and neither does the agent who picks up the call.

**Sutra does not own the channels.** It sits on top of the ones a business already runs — WhatsApp BSP, Exotel/Ozonetel, Gmail, Zendesk/Freshdesk, Salesforce — and unifies them into one customer brain and one action engine.

**North-star promise: Zero Repeat.** A customer never repeats information they have already given, on any channel. It is a marketing claim *and* a measurable metric (Repeat Information Rate), which is why every document in this folder ties back to it.

### The three ideas that carry the product

| | Idea | Why it matters |
|---|---|---|
| 1 | **Escalation Risk Score** | Not sentiment. A composite of sentiment *trajectory*, customer LTV, SLA-breach proximity, repeat-contact count, and issue severity. Sentiment alone is table stakes; trajectory plus business value is what actually predicts churn. |
| 2 | **Confidence-gated action tiers** | Auto-execute (high confidence, low risk, **reversible**), Recommend, Escalate. An irreversible action never auto-executes regardless of confidence. Makes the safety story concrete instead of aspirational. |
| 3 | **Unified Timeline** | Every touchpoint across every channel on one vertical scroll, with AI annotations inline. This is the screen that makes the difference visible. |

### The numbers

For a 200-agent Indian mid-market company handling 2.4M contacts a year:

- Cost per contact **₹46.00 → ₹28.43** (−38.2%)
- **₹4.53 crore/year** in realized agent-cost avoidance at steady state, against ₹1.62 crore/year of platform and usage cost
- **Payback in month 10**, 156% three-year ROI on cost savings alone (224% including revenue retention)
- **₹3.50 per contact** in AI cost of goods — roughly **9× cheaper** than routing everything through a frontier LLM, which is what makes the margin exist at all

India SAM of **₹4,750 crore (~$560M)** after an adoption adjustment, built bottom-up from company counts. Full derivation and sensitivity analysis in the business case — including a combined-pessimistic case that still pays back.

---

## What's in this folder

| Document | What it covers |
|---|---|
| **[01-PRD.md](01-PRD.md)** | Problem context, target users, user stories, MVP vs. future scope, success metrics |
| **[02-AI-Blueprint.md](02-AI-Blueprint.md)** | Data flow, the four-layer architecture, the hybrid model cascade, RAG, routing engine, and the safety + accuracy plan |
| **[03-Wireframes-Journey-Maps.md](03-Wireframes-Journey-Maps.md)** | Journey maps, unified conversation timeline, agent and customer dashboards, escalation and routing UX |
| **[04-Business-Case.md](04-Business-Case.md)** | TAM/SAM/SOM, cost savings, revenue potential, ROI model with worked example and sensitivity |
| **[prototype/index.html](prototype/index.html)** | Clickable agent console — real interactions, synthetic data. Open it in any browser. |

**Suggested reading order:** README → PRD → AI Blueprint → Wireframes → Business Case. Open the prototype alongside the wireframes document.

---

## Architecture at a glance

```
                    VOICE   WHATSAPP   EMAIL   WEB CHAT   SOCIAL
                      │        │         │        │         │
        ┌─────────────┴────────┴─────────┴────────┴─────────┴───────────┐
  L1    │  INGEST — normalize everything into one Interaction event      │
        └───────────────────────────────┬───────────────────────────────┘
        ┌───────────────────────────────┴───────────────────────────────┐
  L2    │  UNDERSTANDING — language → PII redaction → intent →          │
        │  sentiment → entities → urgency    (cheap models first)       │
        └───────────────────────────────┬───────────────────────────────┘
        ┌───────────────────────────────┴───────────────────────────────┐
  L3    │  DECISION — Customer Context Graph → Next Best Action →       │
        │  routing policy                          ← the moat           │
        └───────────────────────────────┬───────────────────────────────┘
        ┌───────────────────────────────┴───────────────────────────────┐
  L4    │  ACTION — grounded reply · tool execution · human handoff     │
        └───────────────────────────────────────────────────────────────┘

        TRUST PLANE (cuts across all four): grounding checks · confidence
        gates · PII vault · audit log · human-in-the-loop tiers
```

---

## A note on the numbers

Every market figure in the business case is either cited to a named source or shown as a derived estimate with its assumptions written out. Where published estimates disagree — the global CEM market has 2025 figures ranging from $12.9B to $22.4B depending on the research house — the range is given rather than a single number picked to flatter the case. The ROI model is deliberately conservative against published benchmarks: it assumes 35% deflection where the 2026 median is 41%, and applies a 70% realization factor on top because headcount does not fall one-for-one with workload.

The name *Sutra* is Sanskrit for the thread that binds — chosen because the metaphor does real work here, and because a conversation is literally a thread.
