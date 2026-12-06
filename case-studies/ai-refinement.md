# AI refinement

> **TL;DR** Generated content is rarely right first time, and fixing it field by field is slow. AI refinement is a chat inside the content editor: the author says "make the distractors harder" or "simplify for 14-year-olds" and stays in control of every change. The design choices are all about trust: changes land in a draft, the summary of what changed is built by code rather than by the model, and rules the content must follow are enforced in code.

▶ **Demo:** [AI refinement pilot on the Product Lab](../media/product-lab.mp4) · **Code:** private · **Status:** MVP prototype (multiple choice) on the Product Lab

[![AI refinement pilot](../media/product-lab.jpg)](../media/product-lab.mp4)

## Problem and user

- **Who:** educators editing content, whether it was AI-generated or hand-written.
- **Where they're stuck:** small changes across many fields ("make all the wrong answers more plausible") mean many manual edits.

## Learning loop

| Customer signal | First prototype in users' hands | What users did / said | What changed | Days |
|---|---|---|---|---|
| Fixing generated content field by field is slow | A chat panel that edits multiple choice in a draft | TODO-USER-FEEDBACK | Hand edits and AI edits allowed in one session (decided 26 Nov 2026) | TODO |

## Why AI, and where not

| AI does | Code does | A person does |
|---|---|---|
| Understands the request and proposes the edit | Enforces field rules (e.g. at least two options); writes the "what changed" summary from the actual change; locks the editor while the AI works | Reviews the draft; undoes, cancels or saves |

## Key design decisions

| Decision | Chose | Over | Because |
|---|---|---|---|
| Interface | Open chat | Fixed buttons | It handles the long tail; logged requests show which buttons to build later |
| Source of truth | The editor's current content, every turn | The AI's memory of the conversation | Hand edits are never lost or "protected"; they're simply the starting point |
| Commit model | AI changes land in an unsaved draft; Save commits | Auto-save | Undo reverses the last change, Cancel reverses all |
| AI and hand edits | Work together in one session | Lock one while the other works | Undo reverses only the AI's fields the author hasn't touched since, and says which hand edits it kept |
| "What changed?" | Built by code from the actual diff | The model's own summary | Models sometimes describe more changes than they made |
| When the AI can't help | One clarifying question, or one sentence on why plus the nearest alternative | Guessing | Doing nothing is better than doing the wrong thing |

## Evals and guardrails

- A list of quality risks was written before building, and each has a check.
- Any edit blocked by a code check returns the content unchanged with one clear message, and every block is logged to decide later whether more specific messages are needed.
- TODO-EVAL-RESULTS: add the eval set size and pass rate.

## What I'd do next

1. A pilot with educators, then extend from multiple choice to other content types (one shared engine, an adapter per type).
