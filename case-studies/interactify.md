# Interactify

> **TL;DR** Teachers draft content with AI in minutes, then spend an hour rebuilding it by hand in an authoring tool before learners can use it. Interactify does that second step inside the assistant they already use. It's an MCP server that ChatGPT and Claude call to turn notes, documents or a YouTube video into a real interactive activity, refined by chatting and exported as a standard H5P or SCORM file for any LMS.
>
> I started with the riskiest assumption, *"can an AI-authored package actually play?"*, and shipped a one-content-type MVP in 4 days. I then expanded it in 8 steps over 12 weeks, each one driven by what the previous step showed. It now has 10 activity types including AI Role Play, runs in ChatGPT and Claude, and has been used by real educators with no marketing.

**Try it:** [Interactify Beta in ChatGPT](https://chatgpt.com/plugins/interactify-beta) · **MCP endpoint:** `https://project2608b.vercel.app/api/mcp` · **Code:** private · **Status:** public beta, free, no sign-up

[![Interactify Role Play in ChatGPT](../media/role-play.jpg)](../media/role-play.mp4)

*▶ 60 s: an author builds a Role Play in ChatGPT, then a learner practises it ([watch](../media/role-play.mp4)).*

---

## Contents

[Install](#install-in-2-minutes) · [Problem](#problem-and-user) · [How I thought about the MVP](#how-i-thought-about-the-mvp) · [How it expanded](#how-it-expanded-8-steps-in-12-weeks) · [Workflow](#the-workflow) · [Architecture](#architecture) · [AI engineering decisions](#ai-engineering-decisions) · [Design decisions](#design-decisions) · [Testing](#testing-and-evals) · [Users and data](#users-and-data) · [Strategy](#strategy-and-open-questions) · [Artifacts](#linked-artifacts)

---

## Install in 2 minutes

No account, no API key, free. Up to 30 activities per hour per user.

### ChatGPT (full experience, with inline cards)

1. Open **[Interactify Beta in ChatGPT](https://chatgpt.com/plugins/interactify-beta)** (or search for it under **Apps**), then **Connect**.
2. In a new chat, open the **+** menu, choose Interactify, and ask in your own words, e.g. *"Make a 5-question quiz from these notes for Year 9: …"*
3. Refine it: *"make question 3 harder"*, *"translate it to Spanish"*. Then **Download** as H5P or SCORM.

*If it isn't listed in your region yet:* **Settings → Apps & Connectors → Advanced → Developer mode** (Plus or higher), then **Add connector** with MCP URL `https://project2608b.vercel.app/api/mcp` and authentication **None**.

### Claude (claude.ai or Claude Desktop)

**Settings → Connectors → Add custom connector**: name `Interactify`, URL `https://project2608b.vercel.app/api/claude/mcp`, no authentication. Then enable it in a chat and ask as above. Activities render inline through MCP Apps.

### Claude Code or any MCP client

```bash
claude mcp add --transport http interactify https://project2608b.vercel.app/api/mcp
```

To inspect the tools directly: `npx @modelcontextprotocol/inspector`, then choose Streamable HTTP and enter the URL above.

### What you can ask for

| Learning need | Activity |
|---|---|
| Check understanding | Quiz, Single Choice Set |
| Memorise terms | Dialog Cards (flashcards), Crossword |
| Recall words in context | Fill in the Blanks, Drag the Words |
| A chapter as a self-paced lesson | Interactive Book |
| Reference material or FAQ | Accordion |
| A YouTube video with questions in it | Interactive Video |
| Practise a real conversation | **Role Play** (played in the chat) |

---

## Problem and user

- **Who:** teachers, lecturers, trainers, course creators and L&D teams.
- **The moment they're stuck:** the content is drafted in ChatGPT, but making it *interactive* means leaving the conversation for an authoring tool. There they learn a new UI, re-type everything into form fields, and lose the context of what was just discussed.
- **The cost:** about an hour per activity, or no interactivity at all, so learners just read.

The AI already understood the content well enough to explain it. It's a short step from there to *building the activity*, if that capability lives where the content was drafted.

---

## How I thought about the MVP

**1. Name the riskiest assumption and test only that.** The biggest unknown wasn't demand. It was *can an AI-written package be built and actually play?* If not, nothing else mattered. So the MVP had to prove one path end to end: content → activity → refine → export → plays.

**2. One content type, deliberately.** Multiple choice only. Every other type was "deferred, not forgotten", written down with the reason.

**3. Study what already works.** Before writing code I reviewed how existing learning apps behave inside ChatGPT: draft first, an inline preview, edits in plain words. That gave me the UX baseline. It also showed the biggest open question early: H5P is an open format, so hosting alone can't be the reason to pay.

**4. Choose the autonomy level up front.** I chose **Level 2, Collaborator**: the AI drafts a complete activity and a human reviews it before learners see it. This was a conscious starting point, with a path to Level 3 once the output can be trusted.

**5. Crawl → Walk → Run, with written scope at each stage.** Crawl was a launchable MVP for a cohort demo 10 days out. The success criterion was a working end-to-end prototype; the stretch goal was a few real users.

| In the MVP | Out of the MVP, on purpose |
|---|---|
| 1 MCP tool: `create_h5p_quiz` | Other activity types |
| Inline card in ChatGPT + a browser player for other clients | App directory listing |
| A valid, playable `.h5p` download | Accounts, saved libraries, usage limits |
| Refinement by chatting | Editing individual fields by hand |
| Stateless: no database, no backend AI | Publishing straight to an LMS |

**Result:** first deploy on 8 Sep, MVP tagged on **11 Sep 2026**, working in Claude Desktop and in ChatGPT with the real H5P player inside the chat.

---

## How it expanded: 8 steps in 12 weeks

Each step answered a question raised by the one before.

| # | Date (2026) | What shipped | Why this, next |
|---|---|---|---|
| 1 | 8–11 Sep | **MVP:** quiz from chat, inline card, real H5P player in ChatGPT, browser player for Claude Desktop | Prove the riskiest assumption: AI-authored packages play |
| 2 | 11–15 Sep | **Usage analytics + feedback loop:** a one-question survey at download, click tracking, refinement capture | A portable file gives zero signal about whether people get value. I chose this **over publishing to an LMS**, which was blocked by missing platform APIs, because data was the cheaper way to learn |
| 3 | 16 Sep | **Interactive Book and Interactive Video** | The first types beyond quizzes, to test "any content → the right format" |
| 4 | 30 Sep – 1 Oct | **7 more types** (Accordion, Dialog Cards, Blanks, Drag the Words, Single Choice, Crossword…), **rate limit** | Breadth for different learning needs. Drag and Drop was **removed** after live testing showed crashes and broken layouts |
| 5 | 2 Oct | **Ready for the ChatGPT app directory:** tool annotations, plugin package, 3 agent skills, automatic 12-month data deletion | Distribution: move from a dev connector to something any teacher can add |
| 6 | 1–8 Nov | **Role Play**, ported from my [Product Lab](product-lab.md) | Quizzes test knowledge; teachers also need learners to *practise*. See [Role Play](role-play.md) |
| 7 | 10–13 Nov | **Privacy: stopped storing activity content**; **SCORM 1.2 export** for 9 types | Before an organisation can use it, it needs to know what's kept and that it works in *its* LMS. SCORM reports completion and score to any LMS |
| 8 | 26–29 Nov | **Claude support via MCP Apps**, per-platform analytics, Claude directory listing drafted | The same server, a second assistant: the hedge against depending on one platform |

**Next:** LMS integration (an LTI 1.3 app vs a Moodle plugin, plan written) and user interviews on the business model.

---

## The workflow

```mermaid
flowchart LR
    A["Teacher in ChatGPT or Claude<br/>pastes notes, a doc or a YouTube link"] --> B["Assistant picks the activity type<br/>(guided by tool descriptions + skills)"]
    B --> C["Interactify builds and validates<br/>a real H5P package"]
    C --> D["Inline card: answer key first<br/>▶ Take it · Download"]
    D -- "make Q3 harder" --> B
    D --> E["Download .h5p or SCORM<br/>→ Moodle, Canvas, Brightspace, WordPress…"]
```

**Role Play** has its own author flow: **Describe** (a short form) → **review the plan** (each part marked *written by you* or *suggested by AI*) → **build** (automatic checks; problems go back to the model to fix) → **play** (mood, turns left, hints) → **self-rating** → **scorecard with quotes**.

---

## Architecture

```mermaid
flowchart TB
    subgraph Clients
      GPT["ChatGPT<br/>Apps SDK"]
      CL["Claude<br/>MCP Apps"]
      ANY["Any MCP client"]
    end
    GPT & ANY --> MCP["/api/mcp"]
    CL --> MCPC["/api/claude/mcp"]
    subgraph Vercel["Next.js on Vercel (stateless)"]
      MCP & MCPC --> T["16 tools<br/>9 × create_h5p_* · 7 × roleplay_*"]
      T --> PB["Package builder<br/>open-source H5P runtime libraries"]
      T --> RP["Role Play rule engine<br/>(server enforces the author's rules)"]
      PB --> W["Inline widget<br/>real H5P player → fallback runner"]
      PB --> DL["Downloads: .h5p · SCORM 1.2"]
    end
    T -.-> DB[("Postgres<br/>usage events + survey<br/>no activity content")]
```

---

## AI engineering decisions

| Decision | Chose | Over | Why |
|---|---|---|---|
| **Where the model runs** | The user's own assistant writes the content; the server only builds and validates | A backend LLM | No API key, no inference cost, nothing to host. Quality grows as the assistants improve |
| **How to steer the model** | Tool descriptions, input schemas and the text in each tool result | Fine-tuning | With MCP, the assistant alone decides which tool to call; descriptions are the only lever. Tested with ≥5 positive and ≥3 negative prompts (e.g. "what's the weather?" must call nothing) |
| **Cross-cutting guidance** | 3 **agent skills**: choosing the right content type, learning design for interactives, accessible interactive design | Stuffing it into each tool | Keeps tool descriptions about mechanics, and gives the model pedagogy and accessibility rules for every type |
| **What the model is told vs what the user sees** | Hidden rules travel only in model-facing text; the card shows public content | One payload | In Role Play the character's secrets must reach the model but never the learner's screen |
| **Who enforces the rules** | The **server** decides when the character gives way, not the model | Trusting the prompt | Models give in too easily. Code checks the author's conditions every turn |
| **Guardrails on the model** | A leak check on the character's lines; a guard that ignores a repeated message (≥80% the same), so insisting never works; invented quotes in feedback are downgraded | Prompt-only rules | Each covers a failure seen in testing |
| **Buttons in the card** | Buttons *send a chat message*; the assistant then makes every tool call | Buttons calling tools directly | Keeps the hidden rules in the model's context on every turn. If the client can't, the card shows the message to type |
| **State** | The activity *is* its link: compressed content in a signed token | A database of activities | Works on any server instance, old versions keep working after edits, and nothing is kept |
| **Real player inside the chat** | Mount the real H5P runtime (div mode, assets from my origin); fall back to a lookalike on any failure within 12 s | Lookalike only | The real experience where the sandbox allows it, and the card never breaks |
| **Failing safely** | The rate limit *fails open* if the database is down; analytics are off for preview deployments and testers | Failing closed | A logging problem should never block a teacher |

---

## Design decisions

- **Answer key first, not the quiz.** The teacher checks the AI's work before anyone takes it, matching the Level 2 autonomy choice.
- **It should look like H5P, not like a demo.** My own verdict after the first test: it looked like plain radio buttons, not like H5P. I rebuilt the card from H5P's own open-source styles (progress dots, answer colours, score bar), then got the real player running in the chat.
- **One question at download, not a survey up front.** *How happy are you with this?* plus optional free text, shown only at the moment of highest intent. It started at several questions and was cut to one.
- **Learner rates first, then sees the AI's view** (Role Play), so reflection comes before comparison.
- **One-click buttons and a phone layout** for Role Play, after testing on mobile.
- **Honest limits in the product:** "Role Play can't be downloaded yet, as H5P doesn't support it", and "AI-generated, review before use".

---

## Testing and evals

| What | How |
|---|---|
| Every content type builds a valid, complete package | 9 smoke-build scripts, plus a dependency check that every required runtime library is included. This caught 6 of 7 new types missing a shared library before release |
| Role Play rules | **18 rule tests** on 5 example scenarios (*The Midnight Drummer*, *The Missed Deadline*, *Get Your Money Back*, …) |
| Role Play end to end | **12-step test over real MCP**: an early outcome is refused, a request for the secret is refused, an invented quote is downgraded, and the download works |
| Real clients | Every milestone tested live in ChatGPT and Claude. Live testing found and fixed repeat-use bugs (mount timing, re-opening, stale content after an edit) and layout bugs in Book and Video |
| Directory review | Test prompts that should and shouldn't trigger each tool, written for OpenAI's review |

---

## Users and data

**First two weeks live, with no marketing:** about **12 educators built 40 activities in 6 languages**, on topics from nursing to agriculture. <!-- TODO: confirm/update these numbers from the production dashboard -->

**How I measure** (designed before the data existed):
- **Educator-side only.** Learners play in the teacher's LMS, out of reach by design, so I don't pretend to measure learning.
- **A signal hierarchy, strongest first:** download or SCORM export (intent to use) → taking their own quiz → refinements (and *zero* refinements = one-shot acceptance) → the satisfaction answer → clicks.
- **Privacy by default:** pseudonymous IDs only, no activity content stored, automatic deletion after 12 months, and a public privacy policy written to match the code.

**What I learned:**
- **The assistant you're in changes the product.** Claude Desktop didn't render inline UI at first, so ChatGPT became the primary surface and Claude got a browser player. When MCP Apps arrived, Claude got the full card.
- **Breadth only counts if each type works.** Drag and Drop was cut rather than shipped broken.
- **For organisations, trust comes before features.** That's why step 7 was privacy and SCORM, not more types.
- <!-- TODO: add 2-3 things teachers said or did (quotes, surprising use cases, what they downloaded) -->

---

## Strategy and open questions

- **Distribution over destination:** meet teachers inside an assistant they already use, instead of competing for a new habit.
- **MCP first, not one vendor:** the same server works in ChatGPT, Claude and any MCP client.
- **The open question, stated plainly:** H5P is an open format, so once AI can generate a valid file, hosting alone isn't a reason to pay. Candidate answers are versioned "living" activities, analytics, an accessibility and validity guarantee, or the capability layer itself as the product. All four are hypotheses for user interviews, not conclusions.

---

## Linked artifacts

- **Interactify Beta in ChatGPT:** [chatgpt.com/plugins/interactify-beta](https://chatgpt.com/plugins/interactify-beta)
- **Launch post:** [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7520858118491402240/)
- **Docs:** [Support](https://project2608b.vercel.app/support) · [Privacy](https://project2608b.vercel.app/privacy) · [Terms](https://project2608b.vercel.app/terms)
- **Demo video:** [Role Play in ChatGPT, 60 s](../media/role-play.mp4)
- **Write-up:** [H5P Role Play: putting learning into practice through conversation](https://aiportal.substack.com/p/h5p-role-play-putting-learning-into) (Substack)
- **Related case studies:** [Role Play](role-play.md) · [Product Lab](product-lab.md), where Role Play was first prototyped

---

<sub>Interactify is an independent project, built on the open-source H5P standard. It isn't affiliated with or endorsed by H5P Group, OpenAI, Anthropic or D2L.</sub>
