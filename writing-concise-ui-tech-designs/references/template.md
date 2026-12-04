# Template

Use all seven headings, in this order. Replace the italic guidance with
bullets, or with "Not specified." when a section doesn't apply.

```markdown
# <Feature name>: UI tech design

## 1. Core objective and scope

_At most two sentences: what is being built, and the explicit out-of-scope boundaries._

## 2. Component architecture and state

- _Key components, new or changed, and their hierarchy._
- _Local vs. global state: what lives where and who owns it._
- _Routing changes: routes, params, guards, lazy loading._

## 3. Data and API contracts

- _Required endpoints, with request payloads and expected responses._
- _Data transformations between the API and the UI._

## 4. UI states and edge cases

- _Loading, empty, error and offline handling._
- _Boundary states: limits, long or missing values, permissions, concurrency._

## 5. Dependencies and feature flags

- _Third-party libraries and shared internal packages._
- _Rollout flags and environment variables._

## 6. Non-functional and accessibility requirements

- _Performance budgets and caching rules._
- _Responsive breakpoints._
- _Keyboard and screen-reader requirements._

## 7. Testing and telemetry

- _Required unit and end-to-end test scenarios._
- _Analytics events to fire, with names and properties._
```
