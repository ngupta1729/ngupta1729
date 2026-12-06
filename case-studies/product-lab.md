# Product Lab

> **TL;DR** "How fast can we learn whether this is worth shipping?" A clickable design can't answer that for AI features, because AI behaves differently every time and its output quality *is* the experience. So I built a lab, starting from H5P's open-source code, that turns an idea into a working prototype real users can try with a share link, with usage data built in. Speed to learning beats speed of delivery.

▶ **Demo:** [40-second tour](../media/beta-lab.mp4) · [AI refinement pilot on the lab](../media/product-lab.mp4) · **Code:** private · **Status:** in use; four new features built on it

[![Product Lab tour](../media/beta-lab.jpg)](../media/beta-lab.mp4)

## Problem and user

- **Who:** product teams deciding what to build, and the teachers and learners who test it.
- **Where they're stuck:** between idea and evidence there's a design phase, a build phase and a release. By the time real people use something, months have passed and the team is committed.
- **Today they:** test static designs, which can't remember what users did, can't show AI quality, and are always used with someone watching.

## Learning loop

| Customer signal | First prototype in users' hands | What users did / said | What changed | Days |
|---|---|---|---|---|
| Ideas sat for months between design and real users | A share link to a working content type, in the real editor and player | TODO-USER-FEEDBACK | Four features built and tested on it (below) | TODO (idea → first tester) |

## Why a working prototype, not a design

A working prototype shows what a design can't:

- It **remembers** what people typed, chose and scored.
- People use **their own material**, which is messier, so they behave the way they really would.
- **AI behaviour can't be drawn.** Only a working version shows how good the output really is.
- People use it **alone, in their own setting**, with no one watching.
- It can be tested for **accessibility** on real devices and screen readers.
- It shows what will break: **costs, dependencies and edge cases**.

## Strategy

- **Why now:** AI made building cheap. That makes user research more important, not less. The lab changes the operating system research runs on; it doesn't replace it.
- **Build vs buy:** prototyping tools produce look-alikes. This runs the real open-source editor and player, so what's tested is what would ship.
- **From experiment to implementation:** each prototype comes with a one-page brief (problem, hypothesis, results, handover notes), so engineering gets something built from real parts.

## How it works

| Piece | What it does |
|---|---|
| **New types and forks** | Start a new content type from a template, or fork an existing open-source one to try an improvement on a branch |
| **One command to try it** | Build, validate, and load into the real editor and player |
| **Invite-only platform** | Authors get an invite link; learners play anonymously from a share link after a consent screen |
| **Usage data** | Every learner decision is stored (xAPI); an analytics view shows common wrong answers, with CSV export |
| **Bring your own AI key** | Authors add their own key, encrypted, so AI features can be tested without shared cost |

## Built on the lab

| Feature | What it tests |
|---|---|
| [Role Play](role-play.md) | Can AI practice conversations improve from attempt to attempt? |
| [Drop the Pin](drop-the-pin.md) | A richer image question, with a heatmap, and no AI |
| [Accessibility checker](a11y-checker.md) | Can authors fix accessibility while they write? |
| [AI refinement](ai-refinement.md) | Can authors edit with plain words and stay in control? |
| Immersive Scenario ([demo](../media/immersive-scenario.mp4)) | 360° scenes where learners notice, decide and act; build with AI or by hand |

## Results

- Four features went from idea to a usable prototype on the lab, each with its own brief.
- TODO-METRIC: e.g. time from idea to first user, number of testers, sessions recorded.

## What I'd do next

1. Make the lab setup reusable by any team with its own context: code, design system, guidelines and research rules, so prototypes look and behave like the real product.
