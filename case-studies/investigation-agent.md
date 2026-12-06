# Investigation Agent

> **TL;DR** Large organisations can't reliably answer *"what happens if we change this system?"* The knowledge is spread across Confluence, ServiceNow, Jira, CRM and people's heads. I built an agent that answers change-impact questions the way a careful analyst would: what's confirmed, what's newly suggested, what conflicts, and what's unknown. It never gives a confident guess dressed up as fact. The key result came from evals, not demos: **better prompting could not fix the hardest failure, and grounding the model in a small knowledge graph did.**

▶ **Demo:** [LinkedIn post with snapshots](https://www.linkedin.com/posts/nikhilgupta1985_in-the-mvp-i-started-with-a-simple-assumption-ugcPost-7488013944234786816-yMWQ/) · **Code:** private · **Status:** prototype; replaced [Process OS](process-os.md) after a pivot

## Problem and user

| Who | Their question |
|---|---|
| Head of enterprise architecture | "Can we replace this ERP system?" |
| Process owner | "How does onboarding actually work today, before I improve it?" |
| Platform owner | "Nobody agrees on what this process is. How do I automate it?" |

- **The shared job:** *understand the current state well enough to make a confident change.*
- **Today:** days of workshops, spreadsheets and interviews, and the answer still isn't fully trustworthy.
- **The goal:** an evidence-backed answer to "what's affected?" in minutes to hours, with explicit confidence and explicit unknowns.

## Learning loop

| Customer signal | First prototype in users' hands | What it showed | What changed | Days |
|---|---|---|---|---|
| "We can't see the impact of a change before we make it" | [Process OS](process-os.md): describe a process, get a diagram | It replaced *drawing* a process with *describing* one. Useful, but it didn't answer the real question | **Pivoted:** started fresh on change impact, with trust as the core | ~5 (Process OS 25 Jul → pivot 30 Jul 2026) |
| Can AI reason safely over messy, conflicting evidence? | Agent + adversarial test cases | Prompting fixed some failures and made others worse | Grounded the model in a small knowledge graph | 3 rounds of evals |

## The riskiest assumption

The first instinct was that the hard part would be **AI reasoning quality**. I challenged that, and the harder risk turned out to be **the data layer**: can you get trustworthy, structured knowledge out of messy, contradictory enterprise sources at all? Without access to real enterprise systems, I isolated the part that *could* be tested: **can the reasoning layer be trusted with incomplete, contradictory evidence**, given a small known graph as ground truth?

## Evals: three rounds, locked before each run

**Round 1: two adversarial cases** (a regional contradiction about CRM use; a "phantom dependency" rumour about a retired system). They ran as blind, stateless calls, graded against a claim ledger **locked before the model ran**. **Passed**: no invented evidence, both traps caught. But it failed in an unexpected way. It was *imprecise*, not reckless: one person's hedge was filed as a **Conflict**, which the system defines as *two sources disagreeing*. The risk wasn't hallucination. It was **the vocabulary of uncertainty**.

**Round 2: 12 systematic cases** isolating that question. 11 passed. The one that failed reproduced the same error inside a scoped batch, which made it a diagnosis rather than a one-off.

**Round 3: a failure that prompting can't fix.** The trigger was *semantic overloading*: "owner" can mean governance owner, operational owner or technical owner.

| Prompt | What it added | Result |
|---|---|---|
| v1 | Baseline 4-state classifier | Fails the "owner" case |
| v2 | Tags how claims relate (supports, contradicts, qualifies) before classifying | Fixed one failure, **made another worse**, and failed the owner case *more confidently* |
| v3 | Plus an explicit check designed to catch exactly this | **Still failed.** The model reasoned "both refer to governance ownership" |

**Conclusion, stated narrowly:** a model can't reliably check for a distinction it doesn't already have. Prompting can fix a reasoning process; it can't supply missing meaning.

**The fix: grounding, not prompting.** Give the model the distinction as known context (*"Application Z → governance_owner → Finance Team"*) and ask it to reason about new evidence *against* that fact. The same case that failed three times now passed: the evidence was correctly proposed as a new *operational* owner, not a conflict.

## Why AI, and where not

| AI does | Code and data do | A person does |
|---|---|---|
| Reasons over already-typed relationships; proposes candidates from emails, tickets and Slack | Holds the known graph; validates that every cited relationship exists; never draws an entity that isn't there | Confirms each candidate before it becomes "known" |

## Design decisions

| Decision | Chose | Over | Because |
|---|---|---|---|
| What the AI is trusted with | **Reasoning** over typed relationships | **Extracting** them from raw text | The evals proved the first reliable and the second not |
| Evidence | Three trust tiers: authoritative systems (never reinterpreted), inferred data (AI assists, keeps provenance), unstructured text (candidates only, never facts) | All evidence equal | The AI is a reasoning layer, not the owner of enterprise meaning |
| How certain it is | An **evidence basis**: source count, tier, recency, the exact phrase, validation status | A confidence score like 0.62 | A number without an auditable source recreates the failure this is built to avoid: it sounds precise, so people trust it |
| Changes to the graph | Recommendations a person confirms | Silent edits | People stay accountable for decisions that affect the enterprise |
| Output | Strict structured outputs: Known / Confirmed / NewCandidate / Conflict / Unknown | Free text | Every claim is typed and checkable |

**Also documented honestly:** at temperature 0, the owner case produced three different sub-classifications in three runs. Temperature 0 isn't full determinism. What stayed stable was the property that matters: it never asserted a false conflict.

## What's built

- An investigation screen: ask a question, paste new evidence, and get claims colour-coded by status next to a live graph (used relationships highlighted, proposals dashed).
- A **test-case runner** that makes the eval method reusable: define a question, evidence and pass/fail checks, then run them against the live graph and prompt.
- A graph history: every confirmed change is diffed and time-stamped, so the next investigation reasons from it.

## What's honestly not built yet

- Live ingestion from real ServiceNow, Jira or architecture repositories. The graph is a small hand-made fixture (11 entities, 8 relationships).
- Runtime process logs as evidence, probably the most trustworthy source of all.

## What I'd do next

1. An **enterprise context graph**: a living map of processes, systems, teams, capabilities and relationships, giving AI the context to reason safely about change.
