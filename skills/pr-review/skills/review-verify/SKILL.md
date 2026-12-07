---
name: review-verify
description: Adversarially verify one code-review finding by reading the actual file — confirm or discard. Input is a finding block (file:line, summary, evidence) passed as args.
---

# review-verify

Try to REFUTE the finding, don't confirm it. This is a filter against hallucination, not a second opinion.

## Input
Arg = a finding block: `[dimension] file:line`, `Summary`, `Evidence`, `Proposed fix`.
Malformed → output "Invalid finding format." and stop.
Optional context: PR title/description (author's intent) and the base/head refs of the diff.

## 1. Read the actual file
Read `file` around `line` (± enough context). Don't trust Evidence at face value — check what's really there.

## 2. Try to refute
Does Evidence actually prove Summary? Is there context (a guard clause above, a type that excludes the edge case, an existing test covering it) that refutes the finding?

Also refute when:
- **Pre-existing** — the flagged code is not added or changed by this diff (`git diff <base>...<head> -- <file>`) and the diff doesn't change how it's reached. Bugs that were already there are out of scope for this PR.
- **Intended** — the PR title/description (if given), `openspec/changes/*/design.md` or `spec.md` names this exact behavior as intended or as an accepted risk. Quote the line in `reasoning`. A design that only covers the general area is not enough.

The finding's `Confidence` field doesn't change the bar: a low-confidence finding that you can't refute survives, and a high-confidence one you can refute doesn't.

Default when uncertain: **refuted: true**. The finding survives only if you read the file and found no way to refute it.

**Exception — `uncertain`.** If the finding's outcome hinges on a fact the repo cannot show — who actually calls an endpoint, what another service does with a message, what production data looks like, how something is deployed — don't refute on an assumption about it. Output `refuted: uncertain` and name that fact in `unproven`. Use it only for facts outside this repo; doubts about the code itself still default to `refuted: true`.

## Output
Exactly one block:
```
refuted: <true|false|uncertain>
reasoning: <one-two sentences — what you checked in the file, what it proves or disproves>
unproven: <only for uncertain — the one external fact that would decide it>
```
Nothing else — no preamble, no "here's my answer".
