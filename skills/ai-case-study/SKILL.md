---
name: ai-case-study
description: Turns a software project into a one-page AI product case study (README or case-study markdown) that shows AI product-manager judgment - problem and user, why AI and where not, strategy, technical trade-offs, evals and guardrails, results, next steps - with a demo link. Use when the user asks to "write a case study", "document this project for my portfolio", "make a README that shows my AI PM skills", "add this to my GitHub portfolio", or wants a project presented for a job application or interview.
---

# AI case study

Write a case study that lets a hiring manager see, in two minutes, how the author makes AI product decisions. The reader is judging judgment, not code volume: show decisions and trade-offs, not a feature list.

## Steps

1. **Read before writing.** Read the repo's README, specs, PRDs, decision logs, journey or changelog files, eval scripts and tests, and the main code paths. Note: the user, the problem, every explicit decision ("chose X over Y because"), every eval or test, every failure that was fixed, and any numbers.
2. **Confidentiality check (always).** Before drafting, list anything that may belong to an employer or client: internal product names, unreleased features, specs, pricing, customer names, screenshots of their products, internal metrics. Ask the user which may be published. When unsure, describe the work generically ("a content editor", "an enterprise system") and leave it out. Never copy employer images or screenshots into a public repo.
3. **Ask for what the code can't tell you**, in one short message: demo video or LinkedIn post URL, real usage numbers, who it was tested with, what they'd do next. Use `TODO-<WHAT>` placeholders for anything still missing; never invent numbers.
4. **Draft with the template** below. Keep it to one page (about 80-120 lines of markdown).
5. **Check it** against the quality bar, then show the user the draft and the list of TODOs.

## Template

```markdown
# <Project>

> **TL;DR** <decision + result in 3 lines>

▶ **Demo:** [<title>](<url>) · **Code:** <link or "private"> · **Status:** <prototype/beta/shipped>

## Problem and user
## Learning loop                <- table: customer signal | prototype in users' hands | what users did | what changed | days
## Why AI, and where not        <- table: AI does | code does | a person does
## Strategy                     <- why now, build vs buy, defensibility, sequencing
## Technical choices            <- table: decision | chose | over | because
## Evals and guardrails         <- eval set, pass bar, guardrails, what failed
## Results
## What I'd do next
```

## Quality bar

- **Show time to learning, not time to build.** The story is customer problem → prototype real users tried → what they did → what changed, with the number of days. Use dates from commits, changelogs or journey files. A stopped idea is a valid result.
- **Lead with the decision.** The TL;DR says what was decided and why, not what the app is.
- **Every section shows a trade-off.** "Chose X over Y because Z" beats "used X".
- **Say where AI is not used.** Deterministic code for anything that must always be right is a strength; show it.
- **Evals are concrete.** Name the cases, the pass bar, and whether the set was fixed before the run. Include one honest failure and what changed.
- **Numbers or honest unknowns.** If nothing has been measured, say what has and hasn't been validated.
- **Plain language.** Short sentences, no hype words ("revolutionary", "seamless", "cutting-edge"), jargon explained once.
- **Demo first.** A visible link to a video or live version near the top.

## Mapping to AI PM interview skills

| Skill an interviewer looks for | Section that shows it |
|---|---|
| AI product sense | Problem and user; Why AI, and where not |
| AI product strategy | Strategy |
| Technical judgment | Technical choices |
| Evals and execution | Evals and guardrails; Results |
| Executive communication | TL;DR; the whole page fitting on one screen |
