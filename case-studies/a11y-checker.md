# Accessibility checker

> **TL;DR** Most accessibility problems in learning content are introduced by authors, and found (if ever) after publishing. This checker runs while authors write and tells them exactly what to fix, mapped to WCAG 2.2. It is on by default, uses plain rules and no AI, and treats every issue as something to fix, confirm or dismiss with a reason.

**Code:** private · **Status:** MVP built on the Product Lab

## Problem and user

- **Who:** authors creating interactive learning content, and the learners with disabilities who use it.
- **Where they're stuck:** accessibility guidance lives in long documents and audits, not in the editor where the mistake happens.

## Learning loop

| Customer signal | First prototype in users' hands | What users did / said | What changed | Days |
|---|---|---|---|---|
| Accessibility issues found after publishing, if at all | Live checks in the editor plus badges on the content list | TODO-USER-FEEDBACK | TODO | TODO |

## Why AI, and where not

| AI does | Code does | A person does |
|---|---|---|
| Nothing in the MVP | Checks seven rules the same way every time, in the editor and on the content list | Fixes, confirms ("captions exist on YouTube") or dismisses with a reason |

A checker must give the same answer every time and never invent a problem. Rules do that; a model doesn't. For example, the alt-text rule checks that alt text *exists*, never its quality, because quality is a judgment a rule can't make honestly.

## The seven rules

| Rule | WCAG 2.2 |
|---|---|
| Image with no alt text, not marked decorative | 1.1.1 |
| Uploaded video with no captions | 1.2.2 |
| Hosted video (e.g. YouTube): author confirms captions | 1.2.2 |
| Autoplay or loop is on | 2.2.2 |
| Text colour contrast below 4.5:1, or icon background below 3:1 | 1.4.3, 1.4.11 |
| Content language not set | 3.1.1 |
| Link text like "click here", "read more" or a bare URL | 2.4.4 |

An item is **ready** when it has no open issues.

## Technical choices

| Decision | Chose | Over | Because |
|---|---|---|---|
| Engine | One rule engine shared by the server and the editor | Separate checks | The list badge and the live panel can never disagree |
| Wording | All messages in one template file | Strings in code | Easy to review, translate and improve |
| Default | On by default, author can switch off | Opt-in | Accessibility by design, not as an afterthought |

## Evals and guardrails

- Every rule has a pass case and a fail case in the test suite.
- Unsupported content shows **Not checked**, never a false "all clear".

## What I'd do next

1. Test with authors: do they fix issues, or dismiss them?
2. Only then consider AI, for the judgments rules can't make (e.g. suggesting alt text for a person to approve).
