---
name: writing-concise-ui-tech-designs
description: Write a short UI or frontend technical design document that holds only what reviewers and implementers need, with no filler. Covers components, state and data flow, routing, API contracts, accessibility, testing, risks and open questions. Use when asked to "write a tech design", "write a design doc", "draft a technical spec", "write an RFC" or "plan the architecture" for a UI feature, page, screen or frontend change, or to tighten or shorten an existing design doc.
---

# Writing concise UI tech designs

A design doc is for making decisions and agreeing on contracts before
building. Every sentence must help a reviewer approve the design or help an
engineer build it. Cut everything else.

## 1. Gather the facts first

Before writing, find out:

- The problem, who has it, and what "done" looks like.
- What is in scope and what is not.
- How the codebase already does similar things: search for existing
  components, state handling, routing, API clients and test patterns, and
  read the project's own conventions (README, contributing guide, lint and
  style config).
- Which decisions are already made, and which are still open.

Ask the user only about what you can't find out yourself. Don't invent
requirements, numbers or APIs: list unknowns as open questions.

## 2. Write it

Use the template in `references/template.md`. Include a section **only if
the feature needs it**. Leave a section out entirely rather than writing
"N/A" or "None".

Follow the project's existing frameworks, patterns and naming. Point to the
existing code to follow (by relative path) instead of describing a pattern
again.

## 3. Rules for concise wording

- **Decisions, not implementation.** State what was chosen and, in one
  clause, why. Leave the "how" to the code.
- **No code**, except interfaces, type signatures and API shapes that others
  depend on.
- **One idea per bullet**, and a bullet or table over a paragraph.
- **Plain, short words.** "Use" not "utilize", "to" not "in order to".
- **No filler:** no background the reader already knows, no restating the
  title, no "this document describes", no marketing language, no
  closing summary.
- **No hedging.** Write "X does Y", not "X should probably do Y". Put real
  uncertainty under Open questions.
- **Name things exactly:** component, route, endpoint and field names as
  they will appear in code.
- **Diagrams only when a list can't show it**, such as a component tree more
  than two levels deep or a multi-step data flow. Use a text format (Mermaid
  or an indented list).
- **Alternatives:** list only the ones a reviewer would actually raise, with
  one line each on why they lost.

Aim for one to two pages. If it runs longer, the feature probably needs
splitting into separate docs.

## 4. Edit before handing it over

Reread the draft and, for each sentence, ask: "Would a reviewer or
implementer miss this if it were gone?" Delete it if not. Then check:

- Every requirement in scope maps to something in the design.
- Every open question names who decides it.
- Nothing contradicts the project's existing conventions without saying why.

Save the doc where the project keeps design docs (look for a `docs/`,
`design/` or `rfcs/` folder), or ask the user where it should go.
