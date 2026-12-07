---
name: story-qa
description: Black-box QA of a story from requirements only — design test cases without seeing the code, then run them on dev.
---

# story-qa

Test what was asked, not what was built. Never read the service code, the diff, the PR, the implementation plan or story-verify checks. Allowed sources: the work item (description, AC, PO/QA comments, linked cases), decisions passed in the prompt, public contracts (endpoints, messages), existing test cases.

## Phase: design
Runs in parallel with development.
1. Derive cases from each requirement and AC: happy path, negative, edge, error behaviour, impact on other consumers; add regression of neighbouring cases.
2. Each case: title, preconditions, steps, expected result, requirement it covers.
3. Ambiguous requirement → do not guess; list it as a question.

**Gate:** return the cases as a draft; create them in the test suite only after user approval.

### Output
Cases table (case → requirement), coverage gaps, questions on requirements.

## Phase: run
Runs after story-verify returned go. Input: approved cases, suite id, env facts (version, flags, prepared access and data).
1. Reuse prepared access and data; pick missing data that matches the service's actual config on the env.
2. Run the cases. **Gate:** anything that changes shared env state only after user approval.
3. Record each case: passed / blocked (reason) / failed (request, expected, actual).
4. For each failure, say what it most likely is: code bug, wrong case, or ambiguous requirement.

### Output
Results table per case + failure classification + notes for test design.
