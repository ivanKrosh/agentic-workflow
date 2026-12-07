# pr-review

Structured, validated PR review pipeline. Specialized reviewers per dimension, every finding adversarially verified before a human sees it, and a triage layer that separates what can be fixed automatically from what genuinely needs a person.

## Why this exists

A single "review this PR" pass tends to either miss things or drown the developer in low-confidence noise. This plugin splits the job into narrow, cheap reviewers, forces every finding to survive an adversarial check before it counts as real, and only then decides what happens to it — fix it, investigate it further, or hand it to a human. The goal is moderate token cost with a high signal-to-noise ratio, not exhaustive coverage.

## Flow

```
PR number / link / ticket
        │
        ▼
Step 0 — Resolve the diff
  local git first (branch search under the projects root),
  tracker MCP fallback (work item → repo GUID → PR).
  Fetch only, never checkout — target repos may have
  unrelated work checked out locally.
        │
        ▼
Step 1 — Fan out the dimension reviewers (parallel, per PR)
  business-logic ×2 (angles 1-4 / 5-8) · reliability · security ·
  architecture+conventions+tests (one batched agent).
  Reviewers hunt with no confidence bar: every finding needs a
  concrete failure scenario; verify does the filtering.
  reliability / architecture / security / tests self-gate.
  Story mode: all PRs of a story at once, plus a cross-repo
  contract and deploy-order check.
        │
        ▼
Step 2 — Dedup, then verify every raw finding (parallel)
  One adversarial agent per finding, default "refuted" when unsure.
  "uncertain" when the answer depends on a fact outside the repo
  (callers, other services, prod data) → straight to Step 3.5.
  Checks openspec/changes/*/design.md and spec.md first — a
  documented design decision has repeatedly overturned "obvious" bugs.
        │
        ▼
Step 3 — Triage every confirmed finding (batched)
  auto-fix          — conventions, or a tests gap that copies an
                       already-established pattern (value+location known)
  needs-verification — verify's refutation relied on conflicting
                       sources or an unprovable runtime/org assumption
  human-review        — everything else (business-logic / architecture /
                       security, and tests gaps needing a new scenario)
        │
        ▼
Step 3.5 — Deep-investigate "needs-verification" (as needed)
  knowledge-base → contract / cross-service questions
  observability  → runtime, traffic, deployment assumptions
  dev-api        → a concrete behavior testable live (dev only)
  dev-db         → does the data actually look like this
  (exact MCP server names passed in by the caller, or asked from the user)
  If the right tool is disconnected: say so, then ask the user
  whether to proceed without it or wait for reconnection — never
  guess or silently downgrade.
        │
        ▼
Step 4 — Report
  auto-fix (offer to apply + re-check) · needs-verification
  (what's still unresolved and why) · human-review (the actual
  developer-facing comments) · plus raw/skipped/refuted counts.
```

## Bundled skills

| Skill | Role |
|---|---|
| `pr-review` | Orchestrator — entry point, runs the flow above |
| `review-business-logic` | Always runs — wrong conditions, missed edge cases, requirement mismatches |
| `review-reliability` | Scope-gated — partial failure and redelivery: state saved before a produce/call that can fail, guards that skip the retry, half-done hold/release or link/unlink |
| `review-architecture` | Scope-gated — layer/boundary violations |
| `review-security` | Scope-gated — injection, authz/authn gaps, secret leakage |
| `review-conventions` | Always runs — deviations from *this* repo's own patterns, grounded in neighboring code |
| `review-tests` | Scope-gated — missing/weak coverage, component tests prioritized over unit tests |
| `review-verify` | Adversarial: tries to refute one finding by reading the actual code; `uncertain` when it hinges on a fact outside the repo |
| `review-triage` | Routes one confirmed finding into auto-fix / needs-verification / human-review |

## Tools

The skills name MCP tools by code, not by server name. The caller may pass the exact server names in the prompt; otherwise the review asks the user the first time a code is needed.

| Code | Used for | Step |
|---|---|---|
| `tracker` | work items, PRs and their links | 0 — resolve the code |
| `knowledge-base` | contracts, code search across repos, wiki | 3.5 — deep-investigate |
| `observability` | logs, error patterns, metrics | 3.5 — deep-investigate |
| `dev-api` | call an endpoint on the dev environment — dev only, never prod | 3.5 — deep-investigate |
| `dev-db` | read data and schema on the dev environment | 3.5 — deep-investigate |

Only `tracker` is needed for every run. The other four are used only when a finding needs deep investigation.

## Use

```
/pr-review PR 1234
```
or just describe the PR/ticket and ask for a review — the orchestrator's description covers common trigger phrasing.

## Design decisions worth knowing before changing this

- **Model per step.** Opus for the bug-finding reviewers (business-logic, reliability, security) and their verify agents; Sonnet for architecture/conventions/tests reviewers and one batched verify for conventions+tests; Haiku for triage. Verify agents get the diff hunk up front instead of re-exploring the repo.
- **Router without an agent call.** Scope-gating (architecture/security/tests) is a plain regex check inside each skill's own Step 0, not a separate LLM call — keeps the router itself free.
- **No checkout, ever.** Target repos routinely have an unrelated branch checked out with uncommitted work. All reading goes through `git show <ref>:<path>` / `git diff <ref>...<ref>` against remote refs.
- **Auto-fix is deliberately narrow.** Only conventions, and only tests gaps that copy an already-known pattern. Business-logic/architecture/security findings are never auto-fixed — those require a human's judgment by design, not by current limitation.
- **Verify checks openspec first.** In every real run so far, the single biggest source of correct refutations was a documented design.md/spec.md decision the raw finding didn't know about. Since v0.4.0 it must quote the exact line; a design that only covers the area is not enough.
- **Reviewers hunt, verify filters.** Finder skills have no confidence bar; they need a concrete failure scenario and mark `Confidence`. Reviewer prompts carry intent and scope, never the orchestrator's own conclusions.

## v0.4.0 — reviewer quality (2026-11-09)

Compared with Anthropic's /code-review on a three-repo story, the dimension reviewers missed the two real issues. Both were input limits that disagree between layers, and one reviewer had dropped a correct lead under its 70% bar. Changes:
- The /code-review lane is removed; the reviewers themselves hunt at that level.
- No confidence bar in the finder skills: a concrete failure scenario is required, plus a `Confidence` field. Verify stays strict.
- business-logic has an 8-angle checklist (edge inputs, input constraints across layers, money and precision, state and reset, ordering and races, dependency failure, requirement fit, compatibility) and runs as two agents.
- security covers caller-identity claims, client-supplied values, PII leakage and oracles; its gate also triggers on identity/PII lines.
- reliability covers new outbound calls (timeouts, shared circuit breakers) and events built from unpersisted values.
- conventions checks CLAUDE.md rules and reuse of existing helpers; architecture and tests cover frontend paths.
- Orchestrator: story mode across repos, one detached worktree per PR, blobless-clone fallback, no conclusions in reviewer prompts, severity in the report.
