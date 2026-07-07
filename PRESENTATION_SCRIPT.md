# ProcureAI — Presentation Script

**Presenter:** Ashish Gupta  
**Duration:** 8–10 minutes (5 min demo + 3 min intro/closing)  
**Login for live demo:** `pm@procure.ai` / `pm123`

---

## Before you start (checklist)

- [ ] Server running: `cd server && uv run langgraph dev`
- [ ] Client running: `cd client && pnpm dev`
- [ ] Browser open on login page
- [ ] Have `DEMO.md` open on second screen for copy-paste text
- [ ] Close unrelated tabs / notifications

---

## SLIDE 1 — Opening (30 seconds)

**[Look at audience]**

> Good [morning/afternoon], everyone. I'm **Ashish Gupta**, and today I'm presenting **ProcureAI** — an AI-powered procurement intelligence platform.

> Every organization runs procurement — RFPs, vendor bids, evaluations, awards. Today that process is **slow, manual, and inconsistent**. A requirement arrives as an email or a sentence. Someone spends days drafting an RFP. Vendor proposals arrive as PDFs, and teams compare them in spreadsheets.

> **ProcureAI fixes that** — from plain-language requirement to vendor-ready RFP, and from vendor PDFs to a scored award recommendation — **with humans in control at every step**.

---

## SLIDE 2 — The Problem (45 seconds)

> Let me make this concrete.

> Imagine you're an IT procurement manager. You receive this message:

> *"We need to migrate our legacy apps to AWS — budget cap $150,000, six months, AWS-certified team, minimal downtime, US data residency only."*

> That's one sentence. But a proper RFP needs **10+ sections** — scope, deliverables, evaluation criteria, timelines, compliance, submission rules, and more.

> Today, that takes **2 to 4 weeks**. And when four vendors respond with 50-page proposals each, someone spends **days** reading and comparing them manually — line by line, spreadsheet by spreadsheet.

> **That's the problem we're solving.**

---

## SLIDE 3 — Our Solution (45 seconds)

**[Gesture to architecture if on slide, or skip to app]**

> **ProcureAI** is one workspace with **three AI agents** powered by **LangGraph**:

> 1. **RFP Agent** — interviews the buyer, asks clarifying questions, and generates a structured RFP  
> 2. **Proposal Analysis Agent** — scores vendor PDFs against the published RFP  
> 3. **Proposal Chat Agent** — lets you ask questions about any vendor's bid  

> Key design choices:
> - **Human-in-the-loop** — AI drafts, humans confirm and approve  
> - **Template-driven** — your organization's RFP structure, not generic ChatGPT output  
> - **Role-based access** — Admin, Procurement Manager, and Viewer  

> Let me show you how it works live — with a real **cloud migration to AWS** scenario and four vendor bids.

---

## LIVE DEMO — Full Journey (5 minutes)

**[Switch to browser. Login as Procurement Manager.]**

### Part A — Login & Dashboard (20 sec)

> I'm logging in as **Ashish Gupta**, Procurement Manager.

**[Login: pm@procure.ai / pm123]**

> This is our dashboard — active events, briefs in review, published RFPs. You may already see a seed event, **Cloud migration to AWS** — we'll use that flow.

---

### Part B — Create procurement (30 sec)

**[Go to Procurement → New procurement request — or open existing "Cloud migration to AWS"]**

> I'll create a new procurement event for our AWS migration.

**Title (type or paste):**
```
Cloud migration to AWS
```

**Initial requirement (paste):**
```
We need a vendor to migrate our legacy on-prem applications to AWS. Scope includes assessment, migration planning, execution, and post-go-live support. Budget cap $150,000 USD. Timeline within 6 months. Must use AWS-certified team, minimal downtime under 4 hours per app, and data residency in US regions only. Proposal due 30 July 2026.
```

> Notice — I didn't write an RFP. I wrote **one paragraph in plain English**.

**[Click Create & open chat]**

---

### Part C — Template selection (45 sec)

**[On RFP chat tab — template picker visible]**

> Before the AI writes anything, we choose our **RFP template**. Every organization has its own format. We use a real **NICSI government RFP template** — the system detects **section headings only**.

**[Click: NICSI — Data Analytics Platform]**

> Here: **10 sections** — Factsheet, Definitions, Scope of Work, Evaluation Criteria, Annexures, and so on.

**[Click: Use this template & start RFP]**

> Now the AI knows: *generate the RFP using exactly this structure*.

---

### Part D — AI intake (1 min)

**[Chat starts. Agent may ask clarifying questions.]**

> The agent is now interviewing me — like a smart procurement analyst. It uses **LangGraph interrupts** — it pauses and waits for my answer before continuing. **Humans stay in control.**

**[If agent asks for more detail, paste this in chat and click Resume:]**

```
Organization: Acme Corp IT — migrating 12 legacy apps (Java, .NET) from on-prem VMware to AWS.

Scope: Discovery, migration runbooks, wave-based cutover, hypercare support.

Deliverables: Migration plan, AWS landing zone, migrated workloads, runbooks, knowledge transfer.

Timeline: Project start 1 Aug 2026, go-live by 31 Jan 2027 (6 months max).

Budget: $150,000 USD fixed-price cap.

Evaluation criteria: Technical approach 35%, AWS migration experience 25%, Price 25%, Timeline & team 15%.

Must-haves:
- AWS-certified migration team (Solutions Architect / Professional level)
- Minimal downtime (< 4 hours per application)
- All data in US AWS regions (us-east-1 primary)
- 12 months post-migration hypercare support
- Fixed-price commercial model
```

> On the right, you can see the **structured brief building live** as I answer.

---

### Part E — RFP generation & review (1 min)

**[Wait for RFP draft. Point to right panel — Preview tab]**

> The AI has generated a full RFP. Look at the sections — they match our template. Key requirements vendors will be scored on:

> - **AWS-certified migration team**  
> - **Budget cap $150,000 USD**  
> - **Timeline within 6 months**  
> - **Downtime under 4 hours per app**  
> - **US data residency**

> This is the **human-in-the-loop review step**. I can read it here, export PDF or DOCX, or ask for edits. If I'm happy, I confirm.

**[Type in chat: `confirm` → click Resume]**

> RFP finalized. Now I **publish** it to vendors.

**[Click Publish RFP]**

---

### Part F — Vendor evaluation (1.5 min)

**[Vendor proposals tab]**

> Four vendors responded with AWS migration proposals — CloudTech, Nimbus, Apex, and PrimeVendor. All pre-loaded for the demo.

**[Click: Load all 4 demo vendors]**

> Each proposal goes to our **Proposal Analysis Agent**. It extracts text, compares against our RFP, and returns structured scores — technical, commercial, legal, and overall.

**[Wait ~10–30 seconds per vendor — narrate while waiting]**

> This is a real LLM call through LangGraph — not hardcoded scores.

**[When complete — point to comparison matrix]**

> Side-by-side comparison: cost, timeline, AI scores. Color-coded.

| Vendor | Price | Timeline | Overall |
|--------|-------|----------|---------|
| **CloudTech Solutions** | $142,500 | 5 mo | **8.7** |
| Nimbus Cloud Partners | $138,000 | 6 mo | 8.3 |
| Apex Systems Integrators | $155,000 | 4 mo | 8.1 |
| PrimeVendor Global | $149,000 | 5 mo | 7.6 |

> **CloudTech** scores highest at 8.7 — under budget with strong AWS certs. **Nimbus** is cheapest at $138k but flags an **8-hour ERP downtime** — our RFP asked for under 4 hours. **Apex** is fastest at 4 months but **exceeds our $150k cap**. **PrimeVendor** has several unclear compliance items.

**[Open CloudTech → Details — show compliance quotes]**

> Every score is backed by a **quote from the vendor's proposal** — AWS-certified team, $142,500 fixed price. **Evidence-based decision**, not gut feel.

**[Optional: open Nimbus → show not_met on downtime]**

**[Click: Award top vendor → CloudTech Solutions]**

> Award recorded. Full audit trail from AWS migration requirement to vendor decision.

---

## SLIDE 4 — What makes this different (30 sec)

**[Optional — if you have time after demo, or while vendors load]**

> Three things that set ProcureAI apart:

> 1. **Template-first** — your format, not generic AI output  
> 2. **End-to-end** — requirement → RFP → evaluation → award in one product  
> 3. **Human-in-the-loop by design** — LangGraph interrupts at intake and at RFP review  

> Built with **React**, **LangGraph**, and **structured LLM output** — production patterns, not a chatbot wrapper.

---

## SLIDE 5 — Closing (30 sec)

**[Look at audience]**

> To summarize: **ProcureAI turns an AWS migration requirement into a vendor-ready RFP in minutes**, and **turns four vendor proposals into a scored comparison matrix** — with humans approving every critical step.

> What took weeks now takes one session. Consistent format. Audit-ready trail. CloudTech wins on evidence — not guesswork.

> Thank you. I'm happy to take questions — or I can show **advisor mode** for buyers who don't know what to procure yet.

---

## BACKUP — If something breaks

| What happens | What to say |
|--------------|-------------|
| LangGraph is slow | "Real AI analysis — about 10 to 30 seconds per vendor." |
| LangGraph is down | "Demo falls back to local scores — in production this hits our LangGraph server." |
| Template upload fails | "Built-in NICSI button uses a predefined section list — same 10 sections." |
| Agent asks too many questions | Paste the full detail block from DEMO.md and click Resume. |
| Blank chat | Make sure template was applied first — click NICSI button, then Use template. |
| Compliance scores seem off | "Scores match the RFP you published — include $150k cap and downtime SLA for best alignment with demo vendors." |

---

## Q&A — Likely questions & answers

**Q: Is this just ChatGPT with a UI?**  
> No. We use **LangGraph state machines** with structured outputs, persistent threads, and **interrupt/resume** for human approval. The RFP draft is a typed JSON schema, not freeform chat.

**Q: Can it handle our company's RFP template?**  
> Yes. Upload any PDF or DOCX — we detect section headings and the compose agent follows that structure.

**Q: What about data security / hallucinations?**  
> Humans confirm before the RFP is finalized. Vendor scores include **quotes from the proposal** so evaluators can verify. We don't auto-award — the manager decides.

**Q: Why did CloudTech win over Nimbus if Nimbus is cheaper?**  
> Price is one factor. Nimbus flagged **not_met** on downtime — 8 hours vs our 4-hour requirement. CloudTech is under budget *and* stronger on compliance overall.

**Q: What LLM do you use?**  
> Provider-agnostic via LangChain — configurable through environment variables. We used OpenAI for the hackathon.

**Q: What's next / roadmap?**  
> ERP integration (SAP Ariba, Coupa), multi-tenant org policies, approval chains, OCR for scanned PDFs, and contract redline analysis.

**Q: Can viewers create RFPs?**  
> No — **Viewer** role is read-only. **Procurement Manager** creates and publishes. **Admin** has full access plus org settings.

---

## SHORT VERSION (3 min — if time is cut)

1. **30 sec** — Problem: AWS migration, $150k cap, four vendor PDFs (Slides 1–2 condensed)  
2. **2 min** — Demo: Cloud migration to AWS → NICSI template → paste requirement → confirm RFP → load 4 vendors → award CloudTech  
3. **30 sec** — Closing line  

**Skip:** Dashboard tour, Nimbus downtime drill-down, Q&A prep  

---

## Demo 2 teaser (optional 60 sec — if asked)

> Let me quickly show **advisor mode** for buyers who aren't sure what to buy.

**[New event: Office Ergonomics Refresh — empty requirement]**

**Type in chat:**
```
Our Bangalore office needs better ergonomic setup for staff. Not sure what to specify — help me figure out what we should procure.
```

> Instead of jumping to an RFP, the agent gives a **roadmap and guiding questions** — chair standards, quantity, budget, timeline. Once clear, same flow generates the RFP.

> **ProcureAI works for both expert buyers and teams that need guidance first.**

---

*Good luck with your presentation!*
