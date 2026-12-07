---
name: review-conventions
description: Review the current diff against this repo's OWN conventions and CLAUDE.md rules (naming, error handling, logging, reuse of existing helpers), grounded in neighboring code — not generic best practices. Always runs.
---

# review-conventions

Find deviations from THIS repo's conventions. Not generic best practices, not business-logic, not security.

## 1. Get the diff
Arg given → `git diff <arg>...HEAD`. Else → `git diff origin/main...HEAD` (fallback `origin/master`).
Empty diff → say so, stop.

## 2. Read the rules and find references
- Read `CLAUDE.md` at the repo root and in every touched folder (and `ui/CLAUDE.md` etc. for frontends). Each explicit rule there is a convention; a diff line that breaks one is a finding — quote the rule.
- For each changed file, find 1-2 neighboring files of the same type/layer (Grep/Glob by extension or directory). That's the source of truth for unwritten conventions — not general rules from memory.

## 3. Review
- Naming (vars, methods, classes), error handling (same throw/result/try-catch pattern as elsewhere), logging (same format/level already in use), file/method ordering if there's an established one.
- **Reuse.** New code that re-implements a helper, constant, validator or mapping the repo already has (search for it: `git grep` the concept) — cite the existing one.
- **Duplicated constants.** The same magic value (limit, name, code) introduced in several places when the repo keeps such values in one place.

Rule: no concrete contradicting example or written rule found in the repo → don't report. This isn't a place for your own opinion on "better" style.

## Output
```
[conventions] <file>:<line>
Summary: <one sentence>
Evidence: <quote of the CLAUDE.md rule, or path of the reference file showing the established pattern / existing helper>
Confidence: <high|medium|low>
Proposed fix: <change that brings the diff in line with the pattern>
```
No findings → output exactly "No conventions findings." and stop.
