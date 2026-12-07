---
name: review-triage
description: Route one CONFIRMED finding (post-verify) into Auto-Fix / Needs-Additional-Verification / Human-Review. Input is the finding block plus its verify verdict and reasoning.
---

# review-triage

Route one confirmed finding into exactly one bucket. Do not re-litigate whether the finding is real — review-verify already decided that. Your only job is where it goes next.

## Input
A finding block (`[dimension] file:line`, Summary, Evidence, Proposed fix) plus the verify agent's `refuted: false` verdict and its `reasoning` text.

## Decision rules — check in order, stop at first match

1. **auto-fix** — dimension is `conventions`, OR a narrow `tests` gap where the missing assertion copies an already-established pattern already visible in the same file/PR (value and location both already known, no new test scenario to design) — AND the proposed fix requires copying an existing pattern, not a new decision.

2. **needs-verification** — not auto-fixable, AND the verify `reasoning` shows at least one of:
   - two authoritative sources (e.g. two sections of a design/spec doc) disagree with each other
   - the refutation rests on an assumption about runtime/deployment/org context that the repo alone cannot prove (e.g. "assumes only trusted staff can reach this endpoint" — that's a policy/config claim, not something the handler code itself demonstrates)
   - the reasoning itself reads as borderline/hedged rather than a clean confirm

3. **human-review** — everything else that survived verify. This is the default for `business-logic`/`reliability`/`architecture`/`security` findings and any `tests` finding needing a real new test scenario.

## Output
Exactly one block, nothing else:
```
category: <auto-fix|needs-verification|human-review>
rationale: <one sentence citing which rule fired and why>
```
