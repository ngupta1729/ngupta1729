# Snakklar: Norwegian conversation coach

> **TL;DR** I'm learning Norwegian myself, and the gap is practice with honest correction. Most chat partners either let mistakes slide or stop the conversation to lecture. Snakklar does both jobs at once: for every message, one AI call gives strict feedback (correction, a better option, how a native speaker would say it, why), while a second keeps the role play going naturally. I built it for my own problem first, the fastest user to test with.

**Code:** private · **Status:** Phase 1 MVP

## Problem and user

- **Who:** adult learners of Norwegian (me first), practising everyday situations like ordering coffee or checking into a hotel.
- **Where they're stuck:** speaking practice either has no correction or only correction. Neither feels like a real conversation.

## Learning loop

| Customer signal | First prototype | What I saw | What changed | Days |
|---|---|---|---|---|
| My own practice: feedback and conversation fight each other | Scenario chat with feedback and a reply side by side | TODO-USER-FEEDBACK | TODO | TODO |

## Example

> **You:** *Jeg vil ha kaffe*
>
> **Feedback:** Correction: *Jeg vil ha **en** kaffe* · Better: *Kan jeg få en kaffe?* · Why: the article *en* is missing.
>
> **Café worker:** *Selvfølgelig! Vil du ha melk eller sukker i kaffen din?*

## Technical choices

| Decision | Chose | Over | Because |
|---|---|---|---|
| Feedback vs conversation | **Two parallel Claude calls**, one per job | One prompt doing both | Each stays good at its job; the character never breaks role to correct you |
| Backend | Supabase Edge Function | A custom server | The API key stays server-side, with nothing to run myself |
| Strictness | Strict feedback on grammar, vocabulary and tone | Encouraging-only | Learners at B1 and above need the honest correction |

## What I'd do next

1. Save sessions and track recurring mistakes over time (Phase 2).
2. Voice, for real speaking practice.

**Built with:** React, TypeScript, Tailwind, Supabase Edge Functions, Claude.
