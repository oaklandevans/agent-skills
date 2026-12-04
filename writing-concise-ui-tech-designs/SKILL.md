---
name: writing-concise-ui-tech-designs
description: Write a concise UI or frontend technical design document (TDD), or condense an existing one into a short implementation summary, keeping only what an engineer needs to build, integrate and test the feature. Uses seven fixed sections: scope, component architecture and state, data and API contracts, UI states and edge cases, dependencies and feature flags, non-functional and accessibility requirements, and testing and telemetry. Use when asked to "write a tech design", "write a design doc", "draft a TDD", "write a technical spec" or "plan the architecture" for a UI feature, page or frontend change, or to "condense", "summarize", "shorten" or "tighten" an existing design doc.
---

# Writing concise UI tech designs

Read and write as a senior staff frontend engineer would. The output is a
high-signal implementation summary: every bullet must help an engineer
build, integrate or test the feature. Cut everything else.

## Two modes

- **Write a new doc.** First gather the facts: the problem, what is in and
  out of scope, which decisions are made, and how the codebase already
  handles similar things (search for existing components, state handling,
  routing, API clients and tests, and read the project's conventions). Ask
  the user only what you can't find out yourself.
- **Condense an existing doc.** Read the whole source, then extract only
  the required technical information into the format below. Don't add
  anything the source doesn't say.

In both modes, never invent requirements, numbers, endpoints or names.

## Output format

Use exactly the seven headings in `references/template.md`, in that order,
with concise bullet points under each. If a section doesn't apply or the
source says nothing about it, write "Not specified." under the heading.

Put an unresolved question as an **Open:** bullet in the section it affects,
naming who decides it.

## Always leave out

- Product marketing language, business background, user personas and
  historical context.
- Redundant explanations, meeting notes and resolved open questions.
- Boilerplate sections, such as standard legal compliance or generic
  security statements, unless they set a specific, non-standard requirement
  for this UI.
- Rejected alternatives, unless one is likely to be raised again in code
  review. Then give it one line.

## Wording rules

- **Decisions, not implementation.** State what was chosen and, in at most
  one clause, why.
- **No code**, except interfaces, type signatures and payload shapes that
  others depend on.
- **One idea per bullet.** Use a table only when bullets would repeat the
  same fields.
- **Plain, short words.** "Use" not "utilize", "to" not "in order to".
- **No filler or hedging.** Write "X does Y", not "this section describes"
  or "X should probably do Y".
- **Exact names:** components, routes, endpoints, fields, flags and events
  exactly as they appear in code.
- **Point to existing code** by relative path instead of describing a
  pattern again, and follow the project's existing frameworks and naming.

## Before handing it over

Reread every bullet and ask: "Would an engineer building, integrating or
testing this miss it if it were gone?" Delete it if not. Then check that:

- The objective is at most two sentences, out-of-scope boundaries included.
- All seven headings are present, in order.
- Nothing contradicts the project's conventions without saying why.

When writing a new doc, save it where the project keeps design docs (look
for a `docs/`, `design/` or `rfcs/` folder), or ask the user where it should
go. When condensing, return the summary unless the user asks for a file.
