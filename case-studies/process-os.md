# Process OS

> **TL;DR** The person who runs a process can't draw it in BPMN, and the person who can draw BPMN has usually never run it. Process OS lets the domain expert describe the process in plain words while an AI interviews them like a business analyst: approvers, exceptions, systems, branch conditions. The output is a structurally correct process model that exports to BPMN, n8n and Mermaid. The lesson: **you get completeness by enforcing it in code, not by asking for it in the prompt.** Pressure-testing it against the real customer problem then led me to pivot to the [Investigation Agent](investigation-agent.md).

**Code:** private · **Status:** prototype, set aside after a deliberate pivot (July 2026)

## Problem and user

- **Who:** process owners and the teams who automate their processes.
- **Where they're stuck:** domain knowledge gets translated second-hand into formal notation, with no way to check what was lost. The diagram drifts from reality as soon as the process changes, because updating it means going back to a tool nobody remembers how to use.

## Learning loop

| Customer signal | Prototype | What it showed | What changed | Days |
|---|---|---|---|---|
| "Our process diagrams are wrong, and nobody can update them" | Chat interview → live swimlane diagram → BPMN, n8n and Mermaid exports | It worked, but it replaced *drawing* with *describing*. It didn't answer the harder question teams actually had: *what happens if we change this?* | Kept as prior work; restarted as the [Investigation Agent](investigation-agent.md) | ~5 |

Stopping a working prototype because it solves the wrong problem is the point of building fast.

## Why AI, and where not

| AI does | Code does | A person does |
|---|---|---|
| Interviews the expert; proposes the next change to the process | Enforces the schema; applies each change as a small patch; writes the "what I changed" message from the actual patch | Describes the process, answers the questions, checks the diagram |

## AI engineering decisions

| Decision | Chose | Over | Because |
|---|---|---|---|
| Completeness | **Strict structured outputs**: every field required, nothing extra allowed | Asking in the prompt to "always fill in who's responsible" | The model silently skipped required fields, and once declared a graph "complete" while one was missing. The schema rejecting it fixed that; the prompt never did |
| "Here's what I added" | Written by code from the patch that was applied | Written by the model | The model sometimes claimed five additions when one had landed |
| Each turn | A small **diff** (add a node, connect two, relabel a branch) | Regenerating the whole graph | Layout and earlier decisions are never silently thrown away |
| The model of a process | Five node kinds mapped to **BPMN 2.0 (ISO/IEC 19510)**; lanes are always people, roles or teams, never systems | Inventing fields that "feel right" | It's grounded in the real standard, after reviewing how Pipefy, n8n, ServiceNow, Flowise and Ardoq handle it |
| Outputs | One graph, three exports (BPMN XML, n8n workflow, Mermaid) | One format | One source of truth for documentation and automation |

## What I'd do next

Nothing more on this path. The pivot was the result. Its strict schemas and code-written change logs carried straight into the [Investigation Agent](investigation-agent.md), [Interactify](interactify.md) and [AI refinement](ai-refinement.md).
