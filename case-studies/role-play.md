# Role Play

> **TL;DR** People learn a skill, then struggle to use it when it counts. Role Play lets learners practise hard conversations with an AI character who pushes back, then get feedback that quotes what they actually said, and try again. The hard part isn't the chat; it's trust. A director that follows the author's rules decides what the character reveals, every score quotes the learner, and a teacher can override it.

▶ **Demo:** [Role Play in ChatGPT, 60 s](../media/role-play.mp4) · **Write-up:** [Substack](https://aiportal.substack.com/p/h5p-role-play-putting-learning-into) · **Code:** private · **Status:** closed beta in Interactify

[![Role Play demo](../media/role-play.jpg)](../media/role-play.mp4)

## Problem and user

- **Who:** learners practising communication (feedback, complaints, patient history, sales, language), and the teachers who design the practice.
- **Where they're stuck:** the *transfer gap*. They read about hard conversations but rarely practise them. Practising with a person needs a partner, a time slot and courage.
- **Today they:** use commercial AI role-play tools, but those are closed, standalone and built for corporate sales teams.

## Learning loop

| Customer signal | First prototype in users' hands | What users did / said | What changed | Days |
|---|---|---|---|---|
| Learners can't practise hard conversations; corporate tools are closed | A text role play with an AI character, playable in ChatGPT via Interactify | TODO-USER-FEEDBACK | Progressive hints, self-rating before AI feedback, learners writing their own scenarios | TODO (started 31 Oct 2026 → closed beta) |

## Why AI, and where not

| AI does | Code does | A person does |
|---|---|---|
| Plays the character; drafts the scenario from one sentence; coaches with quotes from the conversation | Enforces the author's rules on what the character reveals and when it gives way; runs checks on each role play before learners see it | The author shapes and previews; the teacher can override any score; the learner rates themselves first |

## Strategy

- **Competitors:** five closed corporate tools reviewed (Attensi, Docebo, Second Nature, Yoodli, Synthesia). None publishes how its character avoids giving in too easily.
- **Where this differs:** it's built on an open standard and sits inside existing lessons, not in a separate product. Learners can also write their own scenarios to rehearse real situations.
- **Author control in three states:** every part can be left to the AI, suggested by it, or written by the author.
- **Sequencing:** text first. Voice and avatars later, once the feedback loop is proven.

## Technical choices

| Decision | Chose | Over | Because |
|---|---|---|---|
| Who controls the character | A director layer that follows the author's rules | One prompt for everything | The character mustn't give in too easily, or reveal too much too soon |
| Feedback | Scores that quote the learner's own words | A generic score | Feedback the learner can check is feedback they trust |
| Order of reflection | Learner rates themselves, then sees the AI's view | AI score first | Reflection before comparison, as in good coaching |
| Hints | Progressively stronger, on request | Fixed hints | Productive struggle: enough challenge to stretch, enough support to get through |

## Evals and guardrails

- **Hypothesis:** with author-ruled difficulty, evidence-quoted feedback and a rewind, learners do better on their second attempt than their first.
- **Measures:** improvement from attempt 1 to attempt 2; teacher trust, measured by how few scores they override.
- **Before release:** automatic checks test each role play before learners see it.
- TODO-EVAL-RESULTS: add numbers from the beta.

## Results

- Built and in closed beta inside Interactify. Demo: a learner uses the DESC framework to turn a late-night drum dispute with a neighbour into a win-win deal.

## What I'd do next

1. Measure attempt-over-attempt improvement with beta learners.
2. Add voice, then avatars.
