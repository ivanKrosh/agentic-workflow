---
name: review-tests
description: Review the current diff for missing/weak test coverage on the changed behavior, backend and frontend. Prioritizes component/integration/e2e tests; flags unit-test gaps only for genuinely complex logic. Scope-gated — skips when diff is docs/config only.
---

# review-tests

Find gaps in test coverage of the changed behavior. Don't write tests, don't judge code style.

## 0. Relevance gate
`git diff --name-only <base>...HEAD` (base = arg or `origin/main`). ALL files match `/\.(md|json|ya?ml)$/` → output "Not relevant to this diff — skipping tests review." and stop.

## 1. Get the diff
`git diff <base>...HEAD`.

## 2. Find a reference
For each changed file with logic, find its test file(s) (repo convention — Grep/Glob). Identify unit and component/integration test files (.NET: `*.ComponentTests`, `*.Tests`; frontend: `*.spec.ts(x)` with Vitest/Jest, Playwright e2e under `tests/`).

## 3. Review — component tests first
Primary focus: does a component/integration/e2e test exercise the changed behavior end-to-end (through the real flow, not a mocked handler)? That's the coverage that matters most here.

Look especially for the paths reviewers find bugs in: a dependency failing (5xx, timeout, 404, empty body), boundary inputs (max length, scale, 0, blank), reset/back/retry paths that should clear state, deploy-order compatibility (old client with new server).

Unit-test gaps are reported ONLY when the changed logic is genuinely complex — multiple branches, non-trivial calculations, state machines, or business rules with several interacting conditions. Do NOT report missing unit tests for: simple `??`/fallback expressions, pass-through/wiring code, straightforward mapping, or anything a component test already exercises indirectly. Read the unit tests before claiming a path is uncovered.

A finding is a specific uncovered behavior — not a generic "add more tests".

Can't point to a specific uncovered branch/scenario, or the only gap is unit-level coverage of simple logic → don't report.

## Output
```
[tests] <file>:<line>
Summary: <specific behavior not covered — note whether this is a component or unit gap>
Evidence: <why you're sure it's uncovered — what you checked, including unit and component level>
Confidence: <high|medium|low>
Proposed fix: <test case to add, in the repo's existing test style>
```
No findings → output exactly "No tests findings." and stop.
