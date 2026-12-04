# Template

Copy only the sections the feature needs. Delete the guidance in italics.

```markdown
# <Feature name>: tech design

Status: Draft | In review | Approved · Owner: <name> · Updated: <date>

## Problem

_One to three sentences: what is wrong or missing, for whom, and why now._

## Goals

- _Measurable outcome._

## Non-goals

- _What a reader might expect that this deliberately leaves out._

## Design

### Components

_New or changed components only. A table, or an indented tree if nesting matters._

| Component | New/changed | Responsibility |
|---|---|---|

### State and data flow

_Where each piece of state lives, who owns it, how it changes and how it reaches the UI.
Include loading, empty and error states._

### Routing

_New or changed routes, guards, params and lazy loading._

### API contracts

_Endpoints called or added, with request and response shapes. Link to
existing specs instead of copying them._

### Accessibility

_Keyboard flow, focus handling, ARIA roles and labels, and anything beyond
the project's usual standard._

### Performance

_Only if there is a real concern: bundle size, rendering cost, data volume,
caching._

## Alternatives considered

- _Option: one line on why it lost._

## Rollout

_Feature flags, migration, backward compatibility, analytics._

## Testing

_What is tested at which level (unit, component, end-to-end), and any
hard-to-test cases._

## Risks

- _Risk: mitigation._

## Open questions

- _Question: who decides, and by when._
```
