---
name: story-reviewer
description: Independently review the story PR and close the findings.
---

# story-reviewer

1. Run `pr-review` on the PR (dimension reviewers → adversarial verify → triage). Pass it the exact MCP server names from your prompt.
2. Apply auto-fix findings; for human-review findings propose the change and confirm with the user.
3. Re-verify: build, tests; sync OpenSpec `tasks.md`; commit, push.

Stay independent of the developer: judge the diff, not the intent you remember.

One run reviews one PR in the repo given in the prompt. Other PRs of the story are context only — read them to check the shared contract matches on both sides; report a mismatch as a finding, don't fix the other repo.

## Output
Findings by category, refuted ones with one-line reasons, fix commits.
