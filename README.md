# Saarthi

**Agentic AI for proactive, behaviour-driven customer engagement.**

Built for the **SBI AI Hackathon · Global Fintech Fest 2026** — Theme: *Digital Engagement*.

> Saarthi reaches out at the right moment — before the customer even asks.

---

## The problem

Banks engage everyone the same way, and usually too late. The same offer is blasted to
millions, the timing is wrong, and behaviour or life events are never acted on. A nudge
that would have landed on salary day arrives two weeks later as a generic SMS — and gets ignored.

This breaks all three of the hackathon's focus areas at the same point: customer acquisition,
digital adoption, and long-term engagement.

## The idea

Saarthi is an agentic AI system that runs **inside the bank's environment**, continuously turning
everyday banking activity into well-timed, genuinely useful conversations — fully autonomously.

It works in a loop: **Sense → Decide → Engage → Learn.**

- **Sense** — reads behaviour and life-event signals: salary credits, idle balances, finished EMIs, large purchases.
- **Decide** — a planner agent judges whether this is the right moment, and what would actually help.
- **Engage** — sends a personalised, grounded nudge on the customer's preferred channel, and can hold the conversation.
- **Learn** — every outcome is traced and scored, feeding the next decision.

---

## How it works (process flow)

1. **Signal capture** — account events and transaction patterns are read inside the bank's environment.
2. **Pattern & life-event detection** — lightweight models turn raw signals into meaning (e.g. a job change from a new employer in the salary credit, a home purchase from a large outflow paired with a loan).
3. **Decision (Planner agent)** — decides whether to engage at all. Many signals lead to *no action*, which avoids spam and protects trust.
4. **Reason & ground (RAG)** — specialist agents pick the best-fit product or message and pull grounded facts from the bank's knowledge base, so nothing is invented.
5. **Compliance check** — a guardrail agent screens the message against regulatory and mis-selling rules before anything is sent.
6. **Deliver** — the message goes out on the customer's preferred channel; replies are handled by the agent.
7. **Learn & improve** — decisions are traced and scored, and real outcomes feed back so the system gets sharper over time.

---

## Architecture

```
                ┌─────────────────────────────────────────────┐
   Channels     │   In-app  ·  WhatsApp  ·  SMS  ·  Email      │
                └─────────────────────────────────────────────┘
                                    ▲  ▼
                ┌─────────────────────────────────────────────┐   ┌──────────────┐
   Agent layer  │   LangGraph orchestration                   │   │ Observability│
                │   Planner + specialist agents:              │   │   & evals    │
                │   product-fit · timing · channel · compliance│   │              │
                └─────────────────────────────────────────────┘   │  Langfuse    │
                                    ▲  ▼                            │  (traces /   │
                ┌─────────────────────────────────────────────┐   │   audits)    │
   Knowledge    │   pgvector RAG over SBI docs                 │   │              │
   & data       │   Vanna AI text-to-SQL on transactions      │   │  RAGAS       │
                └─────────────────────────────────────────────┘   │  (eval of    │
                                    ▲  ▼                            │   quality)   │
                ┌─────────────────────────────────────────────┐   │              │
   Models &     │   Ollama local models · tiered routing      │   └──────────────┘
   cost control │   SetFit classifiers                        │
                └─────────────────────────────────────────────┘
                                    ▲  ▼
                ┌─────────────────────────────────────────────┐
   Foundation   │   Runs fully inside the bank's secure        │
                │   environment — no customer data leaves      │
                └─────────────────────────────────────────────┘
```

---

## Tech stack

| Layer | Technology | Why |
|-------|-----------|-----|
| Orchestration | **LangGraph** | Multi-agent workflow: planner + specialist agents |
| Knowledge / retrieval | **Postgres + pgvector** | RAG over SBI product catalogue, policies, FAQs |
| Data access | **Vanna AI** | Safe text-to-SQL on transaction and behaviour data |
| Models | **Ollama** (self-hosted) | Local open models for routine decisions |
| Routing | **Tiered model routing** | Escalates to a stronger model only when reasoning is hard |
| Classification | **SetFit** | Fast intent / segmentation, works with little starting data |
| Observability | **Langfuse** | Traces and audits every agent decision (key for compliance) |
| Evaluation | **RAGAS** | Continuously scores recommendation quality |
| Channels | in-app, WhatsApp, SMS, email | Meets the customer where they are |

---

## Why it works at SBI scale

- **Cheaper** — open-source and self-hosted, so no per-message API bills. Small local models handle
  routine work and escalate only when needed. Cost-aware routing keeps inference spend low across millions of customers.
- **Faster** — lightweight SetFit classifiers decide in milliseconds, local inference avoids
  external round-trips, and the agent acts the moment a signal appears.
- **Consistent** — every reply is grounded in RAG, screened by a compliance agent, and traced via
  Langfuse + RAGAS, so quality stays the same for every customer.

---

## Business model

B2B SaaS for banks, priced **per active customer engaged per month** — cost scales with value, not a flat licence.
The open-source, self-hosted stack keeps margins healthy at scale.

First step: a pilot through the **SBI Sandbox** on one segment (e.g. salaried account holders) to measure
adoption and engagement lift before a wider rollout. Expandable to dormant-account revival, collections,
and cross-sell for insurance and investments — and reusable across other banks, NBFCs, and co-operative banks.

---

## Proposed repository structure

```
saarthi/
├── README.md
├── docs/
│   ├── architecture.md        # detailed component breakdown
│   └── data-privacy.md        # how data stays inside the bank
├── agents/                    # LangGraph agents (planner + specialists)
├── retrieval/                 # pgvector RAG + Vanna text-to-SQL
├── signals/                   # signal capture + life-event detection
├── compliance/                # guardrail agent
└── eval/                      # Langfuse + RAGAS setup
```

*(This repo currently documents the design submitted for the idea phase. Code modules will follow.)*

---

## Compliance & data privacy

- Runs entirely inside the bank's secure environment — **no customer data leaves**.
- Every agent decision is traceable and auditable (Langfuse).
- A dedicated compliance agent screens messages for mis-selling and regulatory rules before sending.

---

## Team

- **Madanika** — GITAM University, Hyderabad
- **Kottangi Charan** — GITAM University, Hyderabad

---

## Status

Idea-phase submission for the SBI AI Hackathon (GFF 2026). The intellectual property of this solution
remains with the team.
