# Drop the Pin

> **TL;DR** Existing image questions either just present information or let the learner click once and get an instant answer. Drop the Pin lets learners place, move and check several pins, and gives authors a heatmap of where learners actually clicked. It uses no AI, by design: a correct answer zone must always be right, so this is a job for rules, not a model.

▶ **Demo:** [Drop the Pin, 2 min](../media/drop-the-pin.mp4) · **Code:** private · **Status:** built and tested on the Product Lab (images and 3D models; 360° images next)

[![Drop the Pin demo](../media/drop-the-pin.jpg)](../media/drop-the-pin.mp4)

## Problem and user

- **Who:** teachers who want to test whether learners can *find* things (anatomy, maps, machine parts, a UI), and the learners themselves.
- **Where they're stuck:** today's image types either have nothing to answer, or allow one click with instant feedback: no pin to adjust, one answer only, simple shapes only.

## Learning loop

| Customer signal | First prototype in users' hands | What users did / said | What changed | Days |
|---|---|---|---|---|
| Image questions allow one click and no score worth trusting | Pins, zones and a heatmap on the Product Lab | TODO-USER-FEEDBACK | 3D models added the next day | TODO (phase 1 tested 26 Nov → 3D 27 Nov 2026) |

## Why AI, and where not

| AI does | Code does | A person does |
|---|---|---|
| Nothing, deliberately | Scores pins against zones (rectangle, ellipse, point with tolerance, freeform); validates before saving; builds the heatmap | The author decides where the right answers are |

Not every good idea needs AI. Scoring has to be exact and explainable, so it stays in code.

## Strategy

- **Competitor review:** Kahoot, Mentimeter, Wooclap and Quizizz each have a version. What I took: freeform zones and a time limit (Kahoot), survey mode and a heatmap (Mentimeter), validation before saving (Wooclap), point zones and decoys (Quizizz).
- **New type vs improving an old one:** a new type, because the click-once model of the existing one couldn't hold pins that learners place and move.
- **Accessibility:** one competitor says its pin question doesn't work for learners with visual impairments. An accessible alternative is part of the design; colour is never the only difference between pin types.

## Key design choices

- **Pin types** with a label, colour, shape or letter, and a count. An optional prompt per type ("Pin the aorta").
- **Zones** accept one or more pin types, or none. A zone that accepts none is a **decoy**, a plausible wrong answer.
- **Modes:** find, find all, label, sort, and survey (no right answer, just the heatmap).

## Results

- Phase 1 and the heatmap report built and tested; 3D models built and tested.

## What I'd do next

1. 360° images.
2. "Move the image under a fixed pin" for phones.
