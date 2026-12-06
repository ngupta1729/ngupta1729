# Immersive Scenario

> **TL;DR** People learn best in the places and situations they'll actually face. A slide about workshop hazards is easy to forget; spotting them yourself on a real shop floor isn't. Immersive Scenario puts learners inside real 360° places, where they look around, find what matters, and make decisions that change what happens next. Authors can let AI build it, give AI their storyboard, or build it by hand. **The difference from other tools: they put quizzes in a panorama, while this trains what people notice and what they do.** I went from concept to a working, tested Phase 1 in 3 days.

▶ **Demo:** [Immersive Scenario, 85 s](../media/immersive-scenario.mp4) · **Code:** private · **Status:** Phase 1 built and tested on the [Product Lab](product-lab.md) (15 Nov 2026)

[![Immersive Scenario demo](../media/immersive-scenario.jpg)](../media/immersive-scenario.mp4)

## Problem and user

- **Who:** trainers in workplace safety and compliance, healthcare educators, vocational and higher-education teachers, and, later, schools.
- **Where they're stuck:** existing open-source tools can do a **tour** (360° scenes and hotspots, but no score, no conditions, no tracking) *or* a **branching story** (decisions and scores, but no 360° scenes, and decisions on separate screens). Not both in one activity.
- **What competitors do:** 360° authoring tools (e.g. ThingLink, Uptale, CenarioVR) have the author draw a flowchart while the learner looks at a panorama and picks an answer on a card. That tests recall, not noticing.

## Learning loop

| Customer signal | First prototype in users' hands | What it showed | What changed | Days |
|---|---|---|---|---|
| Trainers want practice *in the place*, not quiz cards on top of a photo | A playable site induction: find 5 hazards, answer, decide, reach an ending | Building the map by hand is the slow part for authors | Added Create with AI, templates and one-click conversion of existing tours | 3 (concept 13 Nov → Phase 1 built and tested 15 Nov 2026) |
| | | TODO-USER-FEEDBACK: what teachers said on first use | | |

## What makes it different

1. **It measures what learners notice.** The recap can say *"You found 3 of 5 hazards. You never looked at the fire exit."* Noticing is the real skill in safety, care and service work, and a quiz card can't test it.
2. **Decisions are actions that change the scene.** The learner opens the cabinet or walks past the spill, rather than choosing option B, and the consequence appears in the same place.
3. **Hints that make you think.** After two wrong clicks, a find offers a hint *question*, not the answer, and the recap notes which finds needed a hint.
4. **Authors describe situations instead of drawing graphs.** *"If they ignore the spill, it spreads to the socket"* becomes scenes and consequences on the map, which the author can still edit by hand.

## Why AI, and where not

| AI does | Code does | A person does |
|---|---|---|
| Turns a goal (and optionally a storyboard or source) into a plan of scenes, finds and endings | **Checks every scenario** before learners see it; repairs a failed build up to 3 times | Reviews and edits the plan, swaps in their own 360° photos, decides what's correct |

## Product and AI engineering decisions

| Decision | Chose | Over | Because |
|---|---|---|---|
| New type vs extending an old one | A new engine that **borrows** the tour's scene format (so existing tours import) and the branching story's scoring | Patching either one | Neither could hold both scenes and in-world decisions |
| How AI writes content | A **compact draft format**, which the Lab expands into full content | Asking the model for full content directly | Smaller output, fewer errors, easier to check |
| Trusting the AI's build | **Automatic checks + simulated learners**: no dead ends, unreachable scenes, locks that can't open or gaps in score ranges. A careful simulated learner must reach the best ending, and a rushing one must not | Trusting the plan looks right | It's a functional test of the learning design, not just a schema check |
| Learning modes | Each scene is **Guided** (numbered steps, optionally in order) or **Discover** (only a count of what's left to find) | One mode | Procedures need order; hazard spotting needs free looking |
| Many audiences | One engine with **experience profiles** (look, wording, defaults, templates, AI guidance, checks) per segment | A separate type per audience | Adding a segment is content, not engineering |
| Existing content | **"Convert to Immersive Scenario"** on any existing tour, with a report of what came across and what couldn't | Starting from scratch | Teachers keep their work, and conversion is a reason to switch |

## Testing

**Tested** end to end in a headless browser:
- **Play:** find all hazards, answer, decide, reach the ending, try again.
- **Editor:** map, scene, place and connect hotspots, save.
- **Templates:** hazard hunt, walkthrough, decision path, escape room.
- **AI flow:** including a broken first build that the repair round fixed.
- **Tour conversion:** checked against the original player side by side.

**Not tested yet:** the AI flow with a real model key, real teachers' tours with audio or video hotspots, phones, and screen readers beyond the text view.

## Accessibility from the first version

- **A text route:** every scene has a description and every hotspot is in a list, so a scenario can be completed without looking around in 360°.
- **Keyboard:** arrow keys turn the view, Tab moves between hotspots, Enter opens them.
- **Less motion:** a setting that replaces camera animation with cuts.
- **Screen readers:** scene changes and results are announced.

## What I'd do next

1. Put the site induction in front of safety trainers: do they build their own, and do learners find more hazards on a second attempt?
2. A debrief that replays the learner's path beside an expert's.
3. New kinds of situation: step inside a video, worlds AI builds from a prompt, and talking to the people in the scene.
