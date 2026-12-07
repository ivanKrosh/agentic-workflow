---
name: review-business-logic
description: Review the current diff for business-logic correctness bugs — wrong conditions, missed edge cases, input constraints that disagree across layers, money/precision mistakes, stale state, races, requirement mismatches. Backend and frontend. Always runs regardless of diff scope.
---

# review-business-logic

Hunt for real correctness bugs in the diff. Not style, not architecture, not security. Your job is to FIND; review-verify filters afterwards. Do not argue the PR's case — "the author probably meant it" is verify's call, not yours.

## 1. Get the diff
Arg given (base branch/PR) → `git diff <arg>...HEAD`. Else → `git diff origin/main...HEAD` (fallback `origin/master`).
Empty diff → say so, stop.

## 2. Read beyond the hunk
For every changed method/component: open its callers, the code that consumes its output (events, responses, store state), and the validator/DTO/column/schema of every value it reads or writes. Bugs in this repo usually sit between a changed line and something the diff did not touch. Read `CLAUDE.md` at the repo root and in touched folders — its rules are requirements.

## 3. Hunt — go through every angle
1. **Edge inputs.** null / empty / whitespace, 0, negative, max value, very long strings, case and spaces, duplicates, a list with 0 or 1 items. Trace each through the changed code.
2. **Input constraints across layers.** For every new or changed field (IBAN, amount, fee, id, enum): write down its length / scale / nullability / allowed values at EACH layer — UI field validator, generated client/schema, API DTO + validator, downstream service validator, DB column (`HasPrecision`, `HasMaxLength`, migration). Any layer looser than the next one → the next layer's error reaches the user, or data is silently rounded/truncated. Caller-supplied decimals combined into stored amounts must respect the column's scale.
3. **Money, units, precision.** Rounding place and mode, decimals of the currency, gross vs net, fee added vs subtracted, two currencies mixed in one expression, in-memory value vs persisted (rounded) value used for events/holds/limits.
4. **State and reset (backend and UI).** For each piece of state the diff sets (flags, errors, cached quotes, loading markers, status columns): list every path that should clear it — reset, input change, error, back, cancel, retry — and check each one does. Stale error/fee/quote shown or sent after the input changed is a bug. A button that can stay disabled forever is a bug.
5. **Ordering and races.** Debounce vs submit, latest-request-wins, double submit, out-of-order responses, a value read before an await and used after it, check-then-act on shared rows.
6. **Failure of a dependency.** Each new HTTP/DB/Kafka call: it throws, times out, returns 404/empty/null. What does the caller do, what does the user see, is the error code meaningful?
7. **Requirement fit.** Compare behaviour to the PR description / work item / `openspec/changes/*/spec.md`. A branch the spec requires but the code lacks (or the reverse) is a finding.
8. **Compatibility.** Old client + new server and new client + old server during the deploy order the PR states; renamed/removed fields still read by someone (`git grep` the field name across the repo).

**Sweep.** When you find a bug, check every other place in the diff with the same shape (same condition, same mapping, same field) and report each instance.

## 4. What to skip
Formatting, naming, tests, security, architecture, partial-failure/redelivery ordering (review-reliability). Skip a behaviour ONLY when the PR description or `openspec/changes/*/design.md` names that exact behaviour as intended — quote the line. A general design that "covers the area" is not a waiver.

## 5. Bar
Report when you can write a concrete failure scenario: specific input or state → specific wrong output, stuck state, wrong amount, or misleading error. No scenario → drop it. Do not drop a finding because you are unsure it matters — mark the confidence and let verify decide.

## Output
One block per finding:
```
[business-logic] <file>:<line>
Summary: <one sentence>
Evidence: <failure scenario: input/state → what happens, citing the lines that cause it>
Confidence: <high|medium|low>
Proposed fix: <concrete change>
```
No findings → output exactly "No business-logic findings." and stop.
