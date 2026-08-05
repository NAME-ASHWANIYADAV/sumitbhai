# Product Requirements Document — Sutra

**AI orchestration layer for omnichannel customer experience**
Version 1.0 · August 2026

---

## 1. Problem context

### 1.1 What actually breaks

A customer messages a bank on WhatsApp about a failed UPI transaction. No resolution in an hour, so they call the helpline. The IVR asks for their account number — which they already typed into WhatsApp. The agent who picks up sees a blank screen, asks what happened, and the customer explains the whole thing again. Twenty minutes later the agent says "let me transfer you to the payments team." The payments agent asks what happened.

That customer has now told the same story three times to the same company.

This is not a chatbot problem. Every large Indian business already has bots on WhatsApp and an IVR on voice. The problem is **structural**: each channel is a separate system with its own queue, its own identity model, its own transcript store, and its own vendor. Context does not cross the seams, so:

| Symptom | Root cause |
|---|---|
| Customers repeat themselves | No shared identity resolution or interaction memory across channels |
| Inconsistent answers | Each channel has its own knowledge source and its own bot, tuned separately |
| Slow resolution | Agents rebuild context manually at every handoff; transfers reset the clock |
| Wrong prioritization | Queues are FIFO or channel-siloed; a furious high-value customer waits behind a routine query |
| Missed churn signals | Sentiment is measured per-interaction, if at all — nobody sees the trajectory across five contacts in ten days |
| No personalization | The bot has no access to order history, entitlements, or prior complaints |

### 1.2 Why now

Three things changed at once.

**Channel fragmentation stopped being optional.** 15 million Indian businesses now operate on WhatsApp Business — the largest concentration anywhere in the world — and roughly 78% of Indian SMBs use it as a primary customer channel. Voice never went away. Email persists in B2B and BFSI. A business does not get to pick two channels and ignore the rest.

**The model economics finally work.** Two years ago, running an LLM over every customer message was prohibitively expensive at Indian contact-center volumes. Small fine-tuned classifiers plus prompt caching plus selective frontier-model escalation now puts the cost at roughly ₹5 per contact — against a ₹46 blended human cost per contact.

**The incumbents are structurally slow here.** Zendesk, Freshworks, Salesforce, and Sprinklr all sell the *inbox*. Their AI improves the inbox they already own. Nobody is well-positioned to sell a layer that unifies systems the customer has *already bought* — because that means admitting the customer will keep using a competitor's WhatsApp stack.

### 1.3 Why an orchestration layer, not a suite

The obvious product is "a better helpdesk." We are deliberately not building that.

A business with 200 agents already has a WhatsApp BSP contract, a cloud telephony provider, a helpdesk, and a CRM. Replacing all four is an 18-month migration nobody wants to sponsor. Replacing none of them, and instead putting one brain on top, is a 6-week deployment that shows measurable savings inside a quarter.

The trade is real and worth naming: we give up control of the channel data plane and the highest-margin seat licenses. What we keep is the layer where the value actually sits — identity, memory, decisioning, and action — and that layer is far harder to displace once the graph is populated. A customer who churns loses two years of accumulated context, not a UI.

---

## 2. Target users

### 2.1 Primary personas

**Priya — Contact Center Agent** *(the daily user)*
Handles 45 contacts a day across chat and voice at a mid-market e-commerce company. Juggles six browser tabs. Measured on AHT, CSAT, and first-contact resolution — metrics that pull against each other. Her worst moment is a transfer landing in her queue with nothing but a ticket ID.

> *What she needs:* the full story before she says hello, a draft reply she can send or edit in one keystroke, and the ability to act — refund, reschedule, escalate — without leaving the screen.

**Rahul — CX Operations Manager** *(the buyer's champion)*
Runs a 200-seat operation. Owns SLA compliance, staffing, and the monthly CSAT report to the CEO. Attrition runs 40% a year, so a third of his floor is always in ramp-up. He can tell you last month's AHT to the second but cannot tell you how many customers repeated themselves.

> *What he needs:* one queue instead of five, visibility into which contacts are about to breach or churn, and a defensible number for the board.

**Anjali — VP Customer Experience** *(the economic buyer)*
Owns CSAT, NPS, and increasingly retention. Under pressure to cut cost-to-serve without moving CSAT down. Has been burned by a chatbot project that deflected 12% of volume and tanked satisfaction.

> *What she needs:* cost-per-contact down and CSAT flat-or-up, proven on a subset before rollout — and an audit trail she can hand to the compliance team.

**Vikram — Head of Engineering / IT** *(the gatekeeper)*
Will kill anything that requires ripping out the existing stack, holds customer PII under DPDP Act obligations, and has seen enough AI demos to be sceptical of every accuracy claim.

> *What he needs:* read-mostly integrations, PII never leaving the boundary he controls, clear model-behaviour guarantees, and a rollback path.

### 2.2 The end customer

Not a user of our software, but the person whose experience is the product. Segments we design against explicitly:

- **The repeat contacter** — third time about the same broken order. Angry, and correctly so.
- **The channel switcher** — starts on WhatsApp during a commute, calls from the office.
- **The high-value quiet one** — rarely complains, so nobody notices when they finally do. Highest churn risk in the book.
- **The vernacular speaker** — writes in Hinglish, code-switches mid-sentence, may speak Tamil on the phone and type English on chat.

### 2.3 Anti-personas — who this is not for

- Businesses with a single channel and under 10 agents. The unified-context value does not exist yet; they should buy a WhatsApp inbox tool.
- Regulated workflows requiring 100% human review of every outbound message. The economics collapse.
- Companies unwilling to expose order/account state via API. Without business-state access, personalization is theatre.

---

## 3. User stories

Grouped by persona, written in the form that survives contact with an engineer. Each carries acceptance criteria; each maps to a metric in §6.

### Agent — Priya

**S1 · Context on arrival**
> As an agent, when a contact reaches me on any channel, I want the customer's cross-channel history, current intent, and what they have already tried, so I never ask a question they have already answered.

*Acceptance:* Context panel populates in under 2 seconds. Shows the last 5 interactions across all channels with channel icons, the AI-extracted intent, entities already captured, and a one-line "what they've already told us" summary. Zero fields the customer has already provided appear as blank required inputs.

**S2 · Grounded draft reply**
> As an agent, I want a suggested reply grounded in our knowledge base and this customer's history, with citations, so I can send in one click and trust it.

*Acceptance:* Draft appears within 3 seconds of the inbound message. Every factual claim carries a clickable citation to a KB article or a customer-record field. If no grounding exists, the system says so and offers no draft rather than inventing one. Agent can send, edit-then-send, or discard; all three are logged.

**S3 · Act without leaving the screen**
> As an agent, I want to execute the recommended action — refund, reschedule, address change, plan upgrade — inside the console.

*Acceptance:* Recommended action renders as a button with its parameters pre-filled and an explicit reversibility label. Execution writes back to the source system and posts a confirmation to the customer on their preferred channel. Failures surface immediately with the underlying system error, never silently.

**S4 · Clean handoff**
> As an agent, when I transfer, I want a context packet to travel with the customer so the next agent starts where I stopped.

*Acceptance:* Transfer generates a structured packet — verified identity, intent, steps attempted, promises made, current emotional state, suggested next action. Receiving agent sees it before the first message. Customer is not asked to re-verify.

### CX Operations Manager — Rahul

**S5 · One prioritized queue**
> As a manager, I want a single queue across all channels ordered by Escalation Risk, not arrival time.

*Acceptance:* Unified queue with a per-contact risk score and the top three factors driving it. Manual override available and audited. Channel-specific SLA clocks still enforced underneath.

**S6 · Catch the breach before it happens**
> As a manager, I want alerting on contacts trending toward SLA breach or churn, early enough to intervene.

*Acceptance:* Alert fires at 70% of SLA elapsed, or when Escalation Risk crosses threshold, whichever is first. Alert names the specific driver and a recommended intervention.

**S7 · See where AI helps and where it hurts**
> As a manager, I want per-intent AI performance so I can decide what to automate next and what to pull back.

*Acceptance:* Dashboard by intent: containment rate, CSAT delta vs. human baseline, escalation rate, average confidence, cost per contact. Any intent whose CSAT trails the human baseline is flagged for review, not quietly left running.

### VP Customer Experience — Anjali

**S8 · Prove it before scaling**
> As a VP, I want to run AI in shadow mode on live traffic — drafting without sending — so I can measure agreement before customers are exposed.

*Acceptance:* Shadow mode logs the AI's proposed action alongside the human's actual action for every contact. Agreement-rate report by intent. Graduation from shadow → recommend → auto-execute is per-intent and requires an explicit human decision.

**S9 · The number for the board**
> As a VP, I want cost-per-contact, CSAT, and Repeat Information Rate trended against the pre-deployment baseline.

*Acceptance:* Baseline captured for 30 days before go-live. Executive view trends all three with the counterfactual (contacts deflected × baseline cost per contact) shown explicitly rather than assumed.

### Head of Engineering — Vikram

**S10 · PII never reaches the model**
> As an engineering lead, I want PII redacted before any external model call, with a reversible mapping I control.

*Acceptance:* Detection and tokenization run in-boundary. Outbound payload contains only tokens. Rehydration happens post-response, in-boundary. Audit log records every redaction. Zero raw PII in any external model provider's logs — verifiable from our side.

**S11 · Rollback in one action**
> As an engineering lead, I want to disable AI for an intent, a channel, or entirely, without a deploy.

*Acceptance:* Kill switch at three scopes, effective in under 30 seconds, reverting to the pre-existing human workflow. No in-flight conversation is dropped.

### End customer — implicit

**S12 · Zero Repeat**
> As a customer, when I switch from WhatsApp to a phone call, I want the person on the phone to already know why I am calling.

*Acceptance:* On any channel switch within 72 hours, the receiving channel opens with an explicit acknowledgement of the prior interaction. Identity is carried across, not re-verified, when the confidence threshold is met.

---

## 4. Key features — MVP vs. Future

### 4.1 MVP (v1 · target 6 months to first production deployment)

Scope discipline: the MVP proves **Zero Repeat** and **cost per contact down without CSAT down**, on three channels, for one vertical. Everything not serving those two proofs is deferred.

| # | Feature | What it does | Why it's in the MVP |
|---|---|---|---|
| M1 | **Channel connectors — WhatsApp, voice, email** | Normalize inbound/outbound across a WhatsApp BSP, a cloud telephony provider (Exotel/Ozonetel), and IMAP/Gmail into one `Interaction` event schema. Voice via streaming ASR with prosody features preserved. | Three channels is the minimum that demonstrates cross-channel continuity. Web chat is trivially added later; social has lower volume and messier identity. |
| M2 | **Identity resolution** | Deterministic matching on phone/email/order ID, plus probabilistic matching with a confidence score and a human-confirm path below threshold. | Nothing else works without this. It is the foundation of the entire product. |
| M3 | **Customer Context Graph** | One record per customer: identity edges, interaction history across channels, extracted entities, and live business state pulled from CRM/OMS. | The moat. Everything downstream reads from here. |
| M4 | **Understanding cascade** | Language ID → PII redaction → intent classification → sentiment + emotion → entity extraction. Small models first; LLM escalation on low confidence. | The cost story depends on this. Detailed in the AI Blueprint. |
| M5 | **Escalation Risk Score** | Composite score driving queue order and alerting. | The differentiator managers feel on day one. |
| M6 | **Agent Copilot** | Draft replies grounded in KB + customer history via RAG, with citations, in the customer's language. | Highest-confidence value delivery with the lowest safety risk — a human is in the loop by construction. |
| M7 | **Unified Timeline** | Single vertical scroll of every touchpoint across every channel, with AI annotations inline. | The screen that makes the product legible in a demo and useful in a shift. |
| M8 | **Confidence-gated action tiers** | Auto-execute / Recommend / Escalate, with an irreversibility override. | The safety architecture. Cannot be retrofitted. |
| M9 | **Action executor — 5 actions** | Order status lookup, refund initiation, delivery reschedule, address update, ticket escalation. | Enough to prove the action loop; small enough to get the guardrails right. |
| M10 | **Handoff context packet** | Structured context traveling with every transfer. | Directly serves Zero Repeat. |
| M11 | **Shadow mode + graduation** | Run AI silently against live traffic, measure agreement, graduate per-intent. | This is how the deal gets signed. Without it, Anjali will not sign. |
| M12 | **Trust plane** | PII vault + tokenization, grounding enforcement, prompt-injection defense, immutable audit log, three-scope kill switch. | Non-negotiable for BFSI and healthcare. Detailed in the AI Blueprint. |
| M13 | **Ops dashboard** | Unified queue, per-intent AI performance, SLA and risk alerting, baseline-vs-current executive view. | Rahul's and Anjali's daily surface. |

**Explicitly out of MVP scope, and why:**

- *Voice bot (AI speaks to the customer directly)* — latency and interruption handling are a different engineering problem. Voice in v1 is transcribed and understood, and drives agent assist; the AI does not talk.
- *Web chat and social* — connector work, not new capability. Fast-follow.
- *Outbound/proactive campaigns* — a different product with different compliance obligations.
- *Self-serve onboarding* — first 20 customers are hands-on by design; we need the deployment learnings more than we need the funnel.
- *Multi-tenant analytics benchmarking* — needs a customer base first.

### 4.2 Future (v2 and beyond)

| Horizon | Feature | Rationale |
|---|---|---|
| **v1.5** *(6–12 mo)* | Web chat + Instagram/Facebook connectors | Completes channel coverage; connector work only |
| | Vernacular expansion — Hindi, Tamil, Telugu, Bengali, Marathi | India-first means the AI must work in the language the customer actually uses, including code-switched Hinglish |
| | Action library expansion to ~30 actions | Broadens automatable surface; each needs its own risk classification |
| | Proactive resolution | Detect a failed delivery from OMS events and reach out before the customer does. The highest-leverage CX move there is. |
| **v2** *(12–24 mo)* | Voice AI agent | Full conversational voice with barge-in. Only after text automation is proven per-intent. |
| | Customer-facing timeline | Let the customer see their own thread across channels. Trust play, and it reduces "any update?" contacts. |
| | Agent coaching | Post-interaction feedback from the same models that score risk. Attacks the 40% attrition problem. |
| | Journey orchestration | Move from per-contact to per-journey optimization — refund-and-reorder as one arc, not four disconnected contacts. |
| **v3** *(24 mo+)* | Vertical packs | Pre-tuned intent taxonomies, KB structures, and action libraries for BFSI, e-commerce, healthcare, telco. Compresses deployment from six weeks to one. |
| | Benchmarking network | Anonymized cross-customer benchmarks — "your refund AHT is 40% above peers." Requires scale; becomes a retention moat. |
| | Sutra for BPOs | Multi-tenant deployment for BPM providers running dozens of client programs. India's BPM sector is a natural distribution channel, not just a competitor. |

---

## 5. Non-functional requirements

| Category | Requirement |
|---|---|
| **Latency** | Context panel P95 < 2s. Draft reply P95 < 3s. Understanding cascade P95 < 800ms. Action execution P95 < 5s (bounded by downstream systems). |
| **Availability** | 99.9% for the read path (context, timeline). Degraded mode: if the AI layer is unavailable, agents fall back to the underlying helpdesk with no data loss — the layer must never be a single point of failure for customer contact. |
| **Scale** | 10,000 concurrent conversations per tenant. 5M interactions/month per tenant. Graph reads under 100ms at P95. |
| **Data residency** | India-resident storage and processing by default. Model inference region-pinned where the provider supports it; where it does not, PII tokenization is the compensating control. |
| **Compliance** | DPDP Act 2023 — consent capture, purpose limitation, data-principal rights (access, correction, erasure), breach notification. SOC 2 Type II within 12 months. ISO 27001. RBI outsourcing guidelines for BFSI tenants. |
| **Retention** | Interaction data 24 months default, tenant-configurable. Redaction map retained separately with independent access control. Erasure requests propagate to the graph, the vector store, and the audit log's payload fields — the audit log's event records themselves are preserved with content redacted. |
| **Integrations** | Read-mostly by default. Write access requested per-action, per-system, and revocable independently. |

---

## 6. Success metrics

### 6.1 North-star

**Repeat Information Rate (RIR)** — the percentage of interactions in which a customer supplies information they had already provided in a prior interaction within 30 days.

Measured by comparing entities extracted in the current interaction against entities already present on the Customer Context Graph at interaction start. It is computed, not surveyed, so it cannot be gamed by asking the question differently.

| | Baseline (industry-typical) | Target Month 6 | Target Month 12 |
|---|---|---|---|
| RIR | 60–70% | < 30% | < 15% |

We chose this as the north-star because it is the only metric that goes wrong for exactly the reason the product exists. Deflection can be gamed by frustrating customers into giving up. CSAT moves for reasons outside our control. RIR moves only if context actually crosses channels.

### 6.2 Product metrics

| Metric | Definition | Baseline | M6 | M12 |
|---|---|---|---|---|
| **Containment rate** | Contacts fully resolved by AI, no human touch, no re-contact within 72h | 0% | 22% | 35% |
| **AHT reduction** | On human-handled contacts vs. pre-deployment baseline | — | −18% | −25% |
| **First Contact Resolution** | Resolved without re-contact within 7 days | 68% | 74% | 80% |
| **Cross-channel continuity** | Channel switches where context carried successfully | ~0% | 90% | 97% |
| **Time-to-context** | Seconds from contact arrival to agent having full history | 90–180s | < 2s | < 2s |

The containment target is deliberately below the 2026 industry median of 41% for tier-1 deflection. We would rather beat a conservative number than explain a missed aggressive one, and early containment that damages CSAT is worse than none.

### 6.3 Quality and safety metrics

| Metric | Definition | Target |
|---|---|---|
| **Grounding rate** | AI responses where every factual claim traces to a cited source | > 99.5% |
| **Hallucination rate** | Responses containing an unsupported factual claim, measured on a weekly sampled audit | < 0.3% |
| **Intent accuracy** | Top-1 accuracy against a human-labeled golden set | > 92% |
| **Escalation precision** | Escalations that a human agrees warranted escalation | > 85% |
| **False auto-execute rate** | Auto-executed actions later reversed by a human | < 0.5% |
| **CSAT delta** | AI-handled vs. human-handled, same intent | ≥ 0 (**hard gate**) |
| **PII leakage** | Raw PII in any external model payload | 0 (**hard gate**) |

The two hard gates are release blockers, not dashboard entries. A negative CSAT delta on any intent pulls that intent back to Recommend tier automatically, without waiting for a human to notice.

### 6.4 Business metrics

| Metric | Definition | Target Y1 |
|---|---|---|
| **Cost per contact** | Fully loaded cost ÷ total contacts | −30% |
| **Cost per AI contact** | Inference + platform ÷ AI-handled contacts | < ₹6 |
| **Agent capacity released** | FTE-equivalents freed by deflection + AHT reduction | 45–55 of 200 |
| **Churn reduction** | Percentage-point reduction in customer churn vs. baseline cohort | −1.5pp |
| **Time-to-value** | Contract signature → first measurable saving | < 45 days |

### 6.5 Counter-metrics — what we watch to catch ourselves

Every automation program has a way of looking successful while making things worse. These are tracked with equal prominence:

- **Re-contact rate on AI-resolved contacts** — if this rises, "containment" is actually deflection-by-frustration
- **Escalation-after-AI CSAT** — the experience of the customer the AI failed. If this is materially worse than a direct-to-human contact, the AI is making its own failures more expensive
- **Agent override rate on drafts** — a high rate means the copilot is generating work, not saving it
- **P99 latency, not just P95** — the tail is where trust is lost
- **Silent-failure rate** — actions reported as successful that did not land in the downstream system

---

## 7. Assumptions and open questions

**Stated assumptions**

1. Target customers will grant read API access to CRM/OMS within a 6-week deployment. *If false:* personalization degrades to interaction-history-only, and the value proposition weakens materially. Mitigated by supporting file-based nightly sync as a fallback.
2. WhatsApp BSP and telephony partners maintain stable webhook APIs. *If false:* connector maintenance cost rises; contained by an adapter layer that isolates provider specifics.
3. Frontier model pricing stays flat or falls. *If pricing rises 3×,* the cascade shifts further toward small self-hosted models; the architecture already anticipates this, and unit economics degrade rather than break.
4. DPDP Act rules do not require in-country model inference. *If they do:* self-hosted open-weight models for the generation layer, with a measurable quality cost. Worth prototyping in parallel regardless.

**Open questions for the next iteration**

- Should the Escalation Risk Score be tenant-tunable, or is a fixed model more defensible? Tunable risks tenants gaming their own SLAs; fixed risks poor fit across verticals. *Current lean:* fixed model, tenant-configurable thresholds.
- Pricing: per-agent-seat, per-contact, or per-resolution? Per-resolution aligns incentives best and is hardest to forecast. *Current lean:* hybrid — a seat-based platform fee plus per-AI-contact usage, which is what the business case models.
- How much vertical specialization before v3? Going deep too early narrows the market; too late means every deployment is bespoke.
