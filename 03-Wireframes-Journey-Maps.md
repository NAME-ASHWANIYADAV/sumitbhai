# Wireframes & Journey Maps — Sutra

**Unified conversation timeline · agent and customer surfaces · escalation and routing UX**
Version 1.0 · August 2026

> A clickable prototype of the agent console accompanies this document: **[prototype/index.html](prototype/index.html)** — open in any browser, no server required.

---

## 1. Design principles for the interface

**The screen has to say what the system knows before the agent has to ask.** Every layout decision here is judged against one question: does this reduce the number of things Priya has to figure out in the first ten seconds?

Four rules that follow:

1. **Context above composition.** The customer's story occupies the primary column. The reply box is subordinate to it, not the other way round. Most helpdesk UIs invert this and it is why agents ask questions the system already answered.
2. **Channel is metadata, not structure.** A conversation is one thread. Which channel each message arrived on is an icon, not a separate tab. Tabs are how context gets lost.
3. **AI output is always attributed and always contestable.** Every AI element carries a visible confidence indicator and a source. Nothing generated ever renders as though a human wrote it or as though it is settled fact.
4. **The risky action looks risky.** Reversible actions are one click. Irreversible actions require confirmation and say what cannot be undone. Visual weight tracks consequence.

---

## 2. Journey map — the failure we are fixing

### 2.1 Today: Rahul's refund, across three channels

```mermaid
journey
    title Current state — customer contacts a retailer about a delayed refund
    section Aug 1 · WhatsApp
      Sends order number and issue: 3: Customer
      Bot asks for order number again: 1: Customer
      Bot gives generic 5-7 day policy: 2: Customer
    section Aug 3 · Voice
      Navigates IVR, enters order number: 2: Customer
      Agent asks what the issue is: 1: Customer
      Explains whole story again: 1: Customer
      Agent promises refund in 48h: 3: Customer
    section Aug 5 · Voice
      Calls back, promise broken: 1: Customer
      Different agent, no record of promise: 1: Customer
      Explains story a third time: 1: Customer
      Transferred to payments team: 1: Customer
      Payments asks what the issue is: 1: Customer
```

**Where it breaks, and what it costs**

| Moment | Failure | Cost |
|---|---|---|
| WhatsApp bot asks for the order number the customer just typed | No session-level entity memory | Trust lost in the first 30 seconds |
| Voice IVR asks again | No cross-channel identity | Customer concludes nobody is listening |
| Agent 1 has no WhatsApp history | Siloed transcript stores | ~4 min of AHT rebuilding context |
| Agent 2 has no record of the promise | Commitments are not modelled as data | The most damaging moment in the journey — a broken promise nobody knows was made |
| Payments team asks a fourth time | Transfers carry a ticket ID, not context | ~3 min AHT, plus the customer is now hostile |

Total: **four retellings, ~14 minutes of avoidable handle time, one broken promise, and a customer who will tell people about this.**

### 2.2 With Sutra

```mermaid
journey
    title Future state — same customer, same issue
    section Aug 1 · WhatsApp
      Sends order number and issue: 3: Customer
      AI confirms order, states real status: 4: Customer
      AI flags refund pending 8 days vs 5-day SLA: 5: Customer
      Auto-escalates to finance, commits date: 5: Customer
    section Aug 3 · Proactive
      Sutra detects SLA breach before customer contacts: 5: System
      Proactive WhatsApp with new date and credit: 5: Customer
    section Aug 5 · Voice
      Calls, identity resolved from number: 5: Customer
      Agent opens with the full story already known: 5: Customer, Agent
      One question asked, action executed live: 5: Customer
      Resolved in under 3 minutes: 5: Customer
```

**What changed at each seam**

| Moment | Mechanism |
|---|---|
| Bot knows the order without asking | Entity extraction writes to the Context Graph on the first message |
| Real status, not a policy quote | Live business state retrieved from OMS at generation time |
| SLA breach detected | Escalation Risk Score rises on `sla_breach_proximity`; auto-escalation fires |
| Proactive contact on Aug 3 | Event-driven outreach on the breach — the highest-leverage CX move available |
| Voice call opens with context | Cross-channel identity resolution, `conversation_id` survives the switch |
| Agent acts without leaving the screen | Action executor writes back to OMS/CRM inline |

---

## 3. The Unified Timeline — flagship screen

The single vertical scroll of every touchpoint, in time order, regardless of channel. This is the screen that makes the product legible.

```
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│  Sutra          🔍 Search           [My Queue 12]  [Team]  [Insights]        Priya S. ▾  │
├──────────────────────────┬───────────────────────────────────────┬───────────────────────┤
│                          │                                       │                       │
│  ◀ QUEUE                 │   UNIFIED TIMELINE                    │   CUSTOMER CONTEXT    │
│                          │                                       │                       │
│  ┌────────────────────┐  │  ┌─────────────────────────────────┐  │  ┌─────────────────┐  │
│  │ ⬤ 0.89  Rahul M.  │  │  │ 🔴 Risk 0.89 · 3rd contact      │  │  │  Rahul Mehta    │  │
│  │ 📞 Voice · live    │◀─┤  │    Refund status · order #4471  │  │  │  ⭐ Gold · 4 yrs │  │
│  │ Refund · 12d late  │  │  └─────────────────────────────────┘  │  │  LTV ₹2,40,000  │  │
│  └────────────────────┘  │                                       │  └─────────────────┘  │
│  ┌────────────────────┐  │  ── Fri 1 Aug ─────────────────────── │                       │
│  │ ⬤ 0.71  Sneha K.  │  │                                       │  ⚠️  OPEN ISSUE       │
│  │ 💬 WhatsApp        │  │  💬 09:12  Customer · WhatsApp        │  Order #4471          │
│  │ Delivery delay     │  │  ┌─────────────────────────────────┐  │  Returned 24 Jul      │
│  └────────────────────┘  │  │ Hi, returned order 4471 on the  │  │  Refund PENDING       │
│  ┌────────────────────┐  │  │ 24th, refund still not showing  │  │  🔴 12 days           │
│  │ ⬤ 0.44  Amit P.   │  │  └─────────────────────────────────┘  │  SLA is 5 days        │
│  │ ✉️  Email          │  │     🏷 refund_status · 0.94           │                       │
│  │ Invoice question   │  │     😐 neutral −0.15                  │  ⚠️  BROKEN PROMISE   │
│  └────────────────────┘  │                                       │  3 Aug — agent Karan  │
│  ┌────────────────────┐  │  🤖 09:12  Sutra · WhatsApp           │  committed refund     │
│  │ ⬤ 0.38  Deepa R.  │  │  ┌─────────────────────────────────┐  │  within 48h.          │
│  │ 💬 Web chat        │  │  │ Refund for #4471 is with our    │  │  Not met.             │
│  │ Size exchange      │  │  │ finance team — 8 days against   │  │                       │
│  └────────────────────┘  │  │ a 5-day SLA. Escalating now.    │  │  ── HISTORY ──        │
│                          │  │ 📎 policy CG-118 · OMS #4471    │  │  Contacts, 30d:  3    │
│  ▾ 8 more                │  └─────────────────────────────────┘  │  Avg sentiment: ↘︎    │
│                          │     ✅ auto-executed · escalate_finance│  −0.15 → −0.4 → −0.72 │
│                          │                                       │  Prior CSAT:     4.6  │
│                          │  ── Sun 3 Aug ─────────────────────── │                       │
│                          │                                       │  ── ENTITIES KNOWN ── │
│                          │  📞 14:30  Customer · Voice · 6m 12s  │  ✓ Order #4471        │
│                          │  ┌─────────────────────────────────┐  │  ✓ Return date        │
│                          │  │ "…been over a week now, I need  │  │  ✓ Bank a/c (masked)  │
│                          │  │  to know when I get my money"   │  │  ✓ Preferred: WhatsApp│
│                          │  └─────────────────────────────────┘  │  ✓ Language: EN + HI  │
│                          │     🏷 refund_status · 😠 −0.40       │                       │
│                          │     🎙 speech 168wpm (base 142) ↑     │  ⛔ DO NOT ASK AGAIN  │
│                          │                                       │                       │
│                          │  👤 14:33  Karan (agent) · Voice      │  ── NEXT BEST ──      │
│                          │  ┌─────────────────────────────────┐  │  ┌─────────────────┐  │
│                          │  │ "I've raised it with finance,   │  │  │ 1. Process      │  │
│                          │  │  you'll have it within 48 hrs"  │  │  │    refund now   │  │
│                          │  └─────────────────────────────────┘  │  │    conf 0.94    │  │
│                          │     ⚠️ PROMISE LOGGED · due 5 Aug     │  │    ↩️ reversible │  │
│                          │                                       │  │  [ Execute ]    │  │
│                          │  ── Tue 5 Aug · TODAY ─────────────── │  └─────────────────┘  │
│                          │                                       │  ┌─────────────────┐  │
│                          │  📞 09:14  Customer · Voice · LIVE 🔴 │  │ 2. Goodwill     │  │
│                          │  ┌─────────────────────────────────┐  │  │    credit ₹200  │  │
│                          │  │ "This is the third time I'm     │  │  │    conf 0.81    │  │
│                          │  │  calling about the same thing"  │  │  │  [ Recommend ]  │  │
│                          │  └─────────────────────────────────┘  │  └─────────────────┘  │
│                          │     🏷 refund_status · 😡 −0.72       │                       │
│                          │     🎙 178wpm ↑↑ · 3 interruptions    │                       │
│                          │                                       │                       │
│                          │  ╔═════════════════════════════════╗  │                       │
│                          │  ║ ✨ SUGGESTED REPLY   conf 0.91  ║  │                       │
│                          │  ║                                 ║  │                       │
│                          │  ║ I can see your refund for order ║  │                       │
│                          │  ║ 4471 is 12 days overdue, and    ║  │                       │
│                          │  ║ that we committed to 48 hours   ║  │                       │
│                          │  ║ on Sunday and missed it. That's ║  │                       │
│                          │  ║ on us. I'm processing the       ║  │                       │
│                          │  ║ ₹3,499 refund right now and     ║  │                       │
│                          │  ║ adding ₹200 credit for the      ║  │                       │
│                          │  ║ delay. You'll have confirmation ║  │                       │
│                          │  ║ on WhatsApp in two minutes.     ║  │                       │
│                          │  ║                                 ║  │                       │
│                          │  ║ 📎 OMS #4471 · CG-118 · promise ║  │                       │
│                          │  ║    log 3 Aug · goodwill CG-204  ║  │                       │
│                          │  ║                                 ║  │                       │
│                          │  ║ [ Send ]  [ Edit ]  [ Discard ] ║  │                       │
│                          │  ╚═════════════════════════════════╝  │                       │
│                          │                                       │                       │
│                          │  ┌─────────────────────────────────┐  │                       │
│                          │  │ Type a reply…            [Send] │  │                       │
│                          │  └─────────────────────────────────┘  │                       │
└──────────────────────────┴───────────────────────────────────────┴───────────────────────┘
```

### What each element is doing

| Element | Purpose | Why it is designed this way |
|---|---|---|
| **Channel icons inline** (💬 📞 ✉️) | Shows where each message arrived | Channel as metadata, not structure. The eye reads one story. |
| **Date separators** | Makes elapsed time visible | Twelve days is invisible in a flat list and screaming in a dated one. |
| **Intent + sentiment chips** under each message | AI annotation without interrupting the read | Small, muted, skimmable. An agent scanning for the problem sees the sentiment trajectory as a shape. |
| **🎙 prosody line** on voice turns | Shows what the transcript cannot | "178wpm against a 142 baseline, 3 interruptions" is objective evidence of escalation that text alone destroys. |
| **⚠️ PROMISE LOGGED** marker | Commitments are first-class data | The single highest-value annotation in the timeline. This is what agent 2 never had. |
| **⛔ DO NOT ASK AGAIN** panel | Enforces Zero Repeat at the UI layer | Not just "here's what we know" — an explicit instruction. Directly measurable against the RIR metric. |
| **Sentiment trajectory** in context rail | −0.15 → −0.40 → −0.72 shown as a sequence | Point-in-time sentiment is nearly useless. The arrow is the signal. |
| **Suggested reply with citations** | Grounded draft, contestable | Every claim footnoted. Send / Edit / Discard are all logged; edit rate is a tracked quality metric. |
| **Next Best Action cards** | Confidence + reversibility on the face of the card | ↩️ reversible earns a one-click Execute. Non-reversible actions render as [Recommend] and require confirmation. |

---

## 4. Escalation and routing UX

### 4.1 The unified queue — what Rahul sees

One queue, ordered by Escalation Risk, with the drivers exposed. The explainability is not decorative: a manager who cannot defend the queue order to their floor will override it into FIFO within a week.

```
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│  TEAM QUEUE — all channels                    ⚙️ Sort: Escalation Risk ▾   🔄 live        │
├──────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                          │
│  ┌────────────────────────────────────────────────────────────────────────────────────┐  │
│  │ 🔴 0.89   Rahul Mehta          📞 Voice · LIVE 02:14        ⭐ Gold · LTV ₹2.4L    │  │
│  │           refund_status · order #4471                                               │  │
│  │           ▸ 3rd contact in 5 days       ▸ sentiment ↘︎ −0.15→−0.72                  │  │
│  │           ▸ SLA breached by 7 days      ▸ promise broken 3 Aug                      │  │
│  │           → routed: SENIOR queue · Priya S. · escalation predicted 78%              │  │
│  │                                                            [ Take ] [ Reassign ]    │  │
│  └────────────────────────────────────────────────────────────────────────────────────┘  │
│                                                                                          │
│  ┌────────────────────────────────────────────────────────────────────────────────────┐  │
│  │ 🟠 0.71   Sneha Kulkarni       💬 WhatsApp · waiting 4m     Silver · LTV ₹68,000   │  │
│  │           delivery_delay · order #8802                                              │  │
│  │           ▸ 2nd contact           ▸ sentiment −0.44        ▸ SLA 82% elapsed        │  │
│  │           → routed: skill-matched (logistics, Hindi) · escalation predicted 41%     │  │
│  │                                                            [ Take ] [ Reassign ]    │  │
│  └────────────────────────────────────────────────────────────────────────────────────┘  │
│                                                                                          │
│  ┌────────────────────────────────────────────────────────────────────────────────────┐  │
│  │ 🟡 0.44   Amit Patel           ✉️ Email · waiting 22m       Standard                │  │
│  │           invoice_query · GST invoice for order #7130                               │  │
│  │           ▸ 1st contact           ▸ sentiment +0.05        ▸ SLA 31% elapsed        │  │
│  │           → 🤖 AI drafting — human review required (Recommend tier)                 │  │
│  │                                                            [ Review ] [ Take ]      │  │
│  └────────────────────────────────────────────────────────────────────────────────────┘  │
│                                                                                          │
│  ── AUTO-RESOLVING (14) ─────────────────────────────────────────────────── ▾ expand ──  │
│  🤖 Order status × 6 · Tracking link × 4 · Return policy × 3 · Store hours × 1            │
│     avg confidence 0.96 · avg resolution 38s · 0 escalations in last hour                 │
│                                                                                          │
└──────────────────────────────────────────────────────────────────────────────────────────┘
```

**Three deliberate choices:**

- **Drivers are always shown**, never just the score. `▸ promise broken 3 Aug` tells the agent what to open with. A bare "0.89" tells them nothing and gets ignored.
- **The predicted escalation rate is stated.** "78%" sets the agent's expectations before they pick up. This is honest, and it changes how they open the call.
- **Auto-resolving contacts stay visible but collapsed.** Hiding them entirely makes the AI invisible and untrustworthy. Showing them at full weight buries the work that needs humans. Collapsed with aggregate stats is the right middle.

### 4.2 The handoff — the moment that usually fails

```
┌─────────────────────────────────────────────────────────────────────────┐
│  ⇄ TRANSFER — Rahul Mehta → Payments team                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Sutra has built the context packet. Review before sending.             │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │  IDENTITY      Rahul Mehta · verified (phone, deterministic 0.99) │  │
│  │                Gold tier · 4 years · LTV ₹2,40,000                │  │
│  │                ⚠️ Do NOT re-verify — already confirmed this call  │  │
│  │                                                                   │  │
│  │  ISSUE         Refund for order #4471 (₹3,499), returned 24 Jul.  │  │
│  │                Pending 12 days against a 5-day SLA.               │  │
│  │                                                                   │  │
│  │  ALREADY TRIED 1 Aug · WhatsApp — escalated to finance (auto)     │  │
│  │                3 Aug · Voice — agent Karan escalated manually     │  │
│  │                5 Aug · Voice — this call                          │  │
│  │                                                                   │  │
│  │  PROMISES      ⚠️ 3 Aug, Karan: "refund within 48 hours"          │  │
│  │                    BROKEN — due 5 Aug, not met                    │  │
│  │                                                                   │  │
│  │  STATE         😡 Frustrated (−0.72), rising across 3 contacts.   │  │
│  │                Speech 178wpm vs 142 baseline. 3 interruptions.    │  │
│  │                                                                   │  │
│  │  WHY TRANSFER  Refund stuck in finance approval queue — needs     │  │
│  │                payments-team authority to release.                │  │
│  │                                                                   │  │
│  │  SUGGESTED     Release refund + ₹200 goodwill credit (CG-204).    │  │
│  │  NEXT          Lead with the broken promise. Do not re-explain    │  │
│  │                the policy — he has heard it twice.                │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  [ Add a note ]                      [ Cancel ]  [ Transfer with packet]│
└─────────────────────────────────────────────────────────────────────────┘
```

**"Do NOT re-verify"** and **"Do not re-explain the policy"** are the two lines doing the real work. Most transfer UIs hand over data. This one hands over *instructions derived from the data* — which is what actually changes the receiving agent's behaviour in the first fifteen seconds.

### 4.3 Escalation state machine

```mermaid
stateDiagram-v2
    [*] --> Inbound
    Inbound --> AIHandling: ERS < 0.6, intent graduated
    Inbound --> HumanQueue: ERS ≥ 0.6, or not graduated
    Inbound --> Immediate: mandatory trigger

    AIHandling --> Resolved: confident + grounded
    AIHandling --> HumanQueue: confidence drops
    AIHandling --> HumanQueue: customer asks for human
    AIHandling --> Immediate: crisis / legal / abuse detected

    HumanQueue --> AgentHandling: agent takes
    AgentHandling --> Resolved
    AgentHandling --> Specialist: needs authority or skill
    AgentHandling --> Supervisor: ERS ≥ 0.85 or abuse

    Specialist --> Resolved
    Supervisor --> Resolved

    Immediate --> Supervisor
    Immediate --> Specialist

    Resolved --> Followup: promise made
    Resolved --> [*]
    Followup --> Proactive: SLA at risk
    Proactive --> Resolved
    Proactive --> HumanQueue: customer responds unhappy

    note right of Immediate
        Bypasses all scoring.
        Self-harm · legal · abuse ·
        vulnerable customer ·
        explicit human request
    end note

    note right of Followup
        Promises become
        tracked obligations.
        This is the loop the
        current state has no
        concept of.
    end note
```

The `Followup → Proactive` path is the part most systems lack entirely. A promise made is an obligation with a due date; when it is at risk, the system reaches out *before* the customer calls a third time. That single edge removes the entire Aug 5 contact from the journey in §2.1.

---

## 5. Manager and executive dashboards

### 5.1 Ops dashboard — Rahul's morning

```
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│  OPERATIONS · today                                          5 Aug 2026 · 09:40 IST      │
├──────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                          │
│  ┌────────────────┐ ┌────────────────┐ ┌────────────────┐ ┌────────────────────────────┐ │
│  │ CONTACTS       │ │ AI CONTAINED   │ │ AHT            │ │ REPEAT INFO RATE ⭐        │ │
│  │  6,847         │ │  35.0%         │ │  4m 00s        │ │  18.4%                     │ │
│  │  ▲ 4% vs avg   │ │  ▲ 2.3pp       │ │  ▼ 25%         │ │  ▼ from 64% baseline       │ │
│  └────────────────┘ └────────────────┘ └────────────────┘ └────────────────────────────┘ │
│                                                                                          │
│  ┌──────────────────────────────────────────┐ ┌───────────────────────────────────────┐  │
│  │  NEEDS ATTENTION                         │ │  AI PERFORMANCE BY INTENT             │  │
│  │                                          │ │                                       │  │
│  │  🔴 4 contacts, risk > 0.85              │ │  intent          cont.  CSAT   tier   │  │
│  │     3 already 2+ contacts on same issue  │ │  ─────────────────────────────────    │  │
│  │                                          │ │  order_status     94%   +0.3   AUTO   │  │
│  │  🟠 11 approaching SLA breach (<30m)     │ │  tracking_link    97%   +0.2   AUTO   │  │
│  │     mostly email, logistics skill short  │ │  return_policy    89%   +0.1   AUTO   │  │
│  │                                          │ │  refund_status    41%   −0.1   RECOM  │  │
│  │  ⚠️ 2 broken promises due today          │ │  delivery_delay   28%   +0.0   RECOM  │  │
│  │     [ Trigger proactive outreach ]       │ │  invoice_query    12%   —      SHADOW │  │
│  │                                          │ │  ⚠️ complaint      4%   −0.4   ← REVIEW│  │
│  │  📉 Hindi voice queue: 6 waiting, 2 idle │ │                                       │  │
│  │     agents on English chat               │ │  complaint auto-demoted to Recommend  │  │
│  │     [ Rebalance ]                        │ │  at 06:12 — CSAT delta breached gate  │  │
│  └──────────────────────────────────────────┘ └───────────────────────────────────────┘  │
│                                                                                          │
│  ┌──────────────────────────────────────────────────────────────────────────────────────┐│
│  │  ESCALATION RISK — live distribution                                                 ││
│  │                                                                                      ││
│  │  0.0 ▏▎▍▋█████████████████▊▋▍▎▏  ░░░▒▒▓▓██  1.0                                      ││
│  │      └────── 84% healthy ──────┘  └ 16% at risk ┘   ▲ 3pp vs yesterday (logistics)   ││
│  └──────────────────────────────────────────────────────────────────────────────────────┘│
└──────────────────────────────────────────────────────────────────────────────────────────┘
```

The row that matters most is **`⚠️ complaint 4% −0.4 ← REVIEW`** with its footnote: *auto-demoted to Recommend at 06:12 — CSAT delta breached gate*. The system caught its own regression at 6am and pulled the intent back a tier without waiting for a human. Surfacing that on the dashboard — rather than hiding it — is what makes the safety architecture credible to the person who has to trust it.

### 5.2 Executive view — Anjali's board slide

```
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│  EXECUTIVE · CX PERFORMANCE                          Jul 2026 · vs pre-Sutra baseline    │
├──────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                          │
│   COST PER CONTACT              CSAT                      REPEAT INFO RATE               │
│   ₹46.00 → ₹28.43               4.21 → 4.34               64% → 18.4%                    │
│   ▼ 38.2%                       ▲ 0.13  ✅ gate met       ▼ 45.6pp   ⭐ north star       │
│                                                                                          │
│   ┌────────────────────────────────────────────────────────────────────────────────────┐ │
│   │  MONTHLY SAVINGS — counterfactual shown explicitly                                 │ │
│   │                                                                                    │ │
│   │  Contacts contained by AI         70,000  × ₹46 baseline    =   ₹32,20,000        │ │
│   │  AHT reduction on human contacts 1,30,000 × ₹46 × 25%       =   ₹14,95,000        │ │
│   │  ────────────────────────────────────────────────────────────────────────────      │ │
│   │  Gross avoided labour cost                                      ₹47,15,000        │ │
│   │  Realization factor (attrition-based, not layoffs)   × 0.80  =  ₹37,72,000        │ │
│   │  Less: platform + usage                                      −   ₹12,00,000        │ │
│   │  ════════════════════════════════════════════════════════════════════════════      │ │
│   │  NET MONTHLY BENEFIT                                            ₹25,72,000        │ │
│   │                                                                                    │ │
│   │  Cumulative since go-live: ₹3.31 Cr  ·  Payback reached: month 10                 │ │
│   └────────────────────────────────────────────────────────────────────────────────────┘ │
│                                                                                          │
│   ┌─────────────────────────────────────┐  ┌───────────────────────────────────────────┐ │
│   │  CHURN — Sutra cohort vs control    │  │  COUNTER-METRICS (watching ourselves)     │ │
│   │                                     │  │                                           │ │
│   │  Control    18.0% ████████████████  │  │  Re-contact on AI-resolved     4.1%  ✅   │ │
│   │  Sutra      16.4% ██████████████    │  │  CSAT after AI→human escalation 4.02  ⚠️  │ │
│   │             ▼ 1.6pp                 │  │  Agent override rate on drafts  19%  ✅   │ │
│   │  ≈ ₹1.92 Cr revenue retained/yr     │  │  P99 draft latency             4.8s  ⚠️   │ │
│   │  (matched-cohort, 90-day window)    │  │  Silent action failures           0  ✅   │ │
│   └─────────────────────────────────────┘  └───────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────────────────────────────┘
```

**Two things deliberately on this screen that most vendor dashboards omit:**

The **realization factor is shown, not buried.** Gross avoided labour cost is ₹47.2 lakh; we claim ₹37.7 lakh. Showing the discount and naming its reason (attrition-based reduction, not layoffs) is what makes the number survive a CFO's scrutiny. A dashboard that claims the gross figure gets discounted by the CFO anyway — at a rate they choose, not one we can defend. Full derivation in [04-Business-Case.md §4](04-Business-Case.md).

The **counter-metrics sit at equal visual weight**, including the two currently amber. A dashboard that only shows wins is a dashboard nobody senior believes. `CSAT after AI→human escalation 4.02 ⚠️` is the honest admission that customers the AI failed have a worse experience than customers who went straight to a human — and it is exactly the thing the product team needs to be looking at.

---

## 6. Customer-facing surface (v2)

The customer sees their own thread. This is a trust play and a deflection play at once — a large share of contacts are "any update?", and a visible status removes the reason to ask.

```
┌───────────────────────────────────┐
│  ← Your conversations             │
├───────────────────────────────────┤
│                                   │
│  Order #4471 · Refund             │
│  ┌─────────────────────────────┐  │
│  │ 🔵 In progress              │  │
│  │ Refund of ₹3,499 approved,  │  │
│  │ processing to your bank.    │  │
│  │ Expected by 7 Aug.          │  │
│  │                             │  │
│  │ We were late on this and    │  │
│  │ have added ₹200 credit.     │  │
│  └─────────────────────────────┘  │
│                                   │
│  ── Everything so far ──          │
│                                   │
│  💬 1 Aug   You asked about the   │
│             refund                │
│  🤖 1 Aug   We escalated it       │
│  📞 3 Aug   You called            │
│  📞 5 Aug   You called — resolved │
│  ✅ 5 Aug   Refund processing     │
│                                   │
│  ┌─────────────────────────────┐  │
│  │  Need something else?       │  │
│  │  [ Message us ]             │  │
│  └─────────────────────────────┘  │
│                                   │
│  We already have your order       │
│  details — no need to repeat.     │
└───────────────────────────────────┘
```

That last line — *"We already have your order details — no need to repeat"* — is the Zero Repeat promise stated to the person it is for. Everything else in this document exists to make that sentence true.

---

## 7. Interaction principles reference

| Situation | Behaviour |
|---|---|
| AI confidence < 0.85 | No draft shown. The panel says "not confident enough to suggest a reply" rather than offering a weak one. |
| No grounding source found | Explicit "I don't have this documented" with a one-click KB gap report. Never a plausible guess. |
| Irreversible action proposed | Confirmation modal naming specifically what cannot be undone, plus a 3-second delay before the confirm button arms. |
| Agent edits a draft | Diff captured and fed to the eval set. Edit rate is a tracked quality metric, not just telemetry. |
| Customer types "human" / "agent" / "representative" | Immediate route. No deflection attempt, no "let me try to help first." |
| Model unavailable | Console degrades to plain helpdesk mode with a visible banner. Agents keep working. |
| Two customers match one identity | Anonymous session + standard verification. Never guess. |
| Timeline exceeds 50 interactions | Collapse to a summarized arc with expandable detail. Preserve every promise and every escalation at full fidelity — those never collapse. |
