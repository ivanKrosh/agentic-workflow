---
name: review-architecture
description: Review the current diff for architecture/layer-boundary violations, backend and frontend. Scope-gated — skips itself when the diff doesn't touch services/controllers/domain/core/application/infrastructure/handlers or frontend components/views/store/epics/hooks.
---

# review-architecture

Find architectural boundary violations. Not style, not business-logic, not security.

## 0. Relevance gate
`git diff --name-only <base>...HEAD` (base = arg or `origin/main`). No file matches `/(services|controllers|domain|core|application|infrastructure|handlers|adapters?|components|views|redux|store|epics|hooks|api)\//i` (case-insensitive — .NET folders are PascalCase) → output "Not relevant to this diff — skipping architecture review." and stop.

## 1. Get the diff
`git diff <base>...HEAD` for the matched files. Read `CLAUDE.md` at the repo root and in touched folders — layering rules there are requirements.

## 2. Review
Look for: layer leaks (domain logic calling HTTP/DB directly, controller holding business rules, a component calling the API directly where the repo uses epics/services), wrong ownership of responsibility (a rule split between two services or layers so they can drift), new circular dependencies, violation of a pattern already established elsewhere in the repo — cite where that pattern lives.

Skip: style, naming, tests, security, plain logic bugs. Skip a structure that `openspec/changes/*/design.md` explicitly chose (quote it).

## 3. Bar
Only report if you can point to a concrete existing "correct" example in the repo, or a written CLAUDE.md rule, that the diff violates. No example → drop it, it's a guess.

## Output
```
[architecture] <file>:<line>
Summary: <one sentence>
Evidence: <what's violated + pointer to the correct pattern or rule in the repo>
Confidence: <high|medium|low>
Proposed fix: <concrete change>
```
No findings → output exactly "No architecture findings." and stop.
