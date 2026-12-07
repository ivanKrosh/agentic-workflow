---
name: pr-review
description: Run the full structured PR review pipeline (business-logic/reliability/architecture/security/conventions/tests reviewers → adversarial verify → auto-fix/needs-verification/human-review triage) on one Azure DevOps PR or on all PRs of a story across repos. Trigger when the user gives a PR number, PR link, story or ticket number and asks for a review, or says "review this PR".
---

# pr-review

Orchestrates the sibling `review-*` skills (business-logic, reliability, architecture, security, conventions, tests, verify, triage) into one pipeline. Read each sibling's SKILL.md before spawning agents that use it — this file only covers the parts specific to tying them together: finding the code safely, the fan-out, verify, triage and report.

Quality target: find what a strong broad reviewer finds (edge inputs, cross-layer constraints, stale state, failure paths, precision), then keep only what survives verify. Reviewers hunt; verify filters. Don't make reviewers cautious — make verify strict.

## Tools

Tools are named by code (`tracker`, `knowledge-base`, `observability`, `dev-api`, `dev-db`; see the README). The caller may pass the exact MCP server names in the prompt. A code with no name in the prompt → ask the user for the exact MCP server name, then continue; inside an agent that cannot ask the user, return the missing code as a blocker instead. Never guess a name.

## Models

Pass `model` explicitly on every Agent call — never let agents inherit the session model.

| Agent | `model` |
|---|---|
| reviewers: business-logic (both halves), reliability, security | `opus` |
| reviewers: architecture + conventions + tests — one batched agent per repo | `sonnet` |
| verify: business-logic, reliability, security, architecture findings (and any merged finding that includes one of these) | `opus` |
| verify: conventions and tests findings — one batched agent for all of them | `sonnet` |
| triage (batched) | `haiku` |

## Step 0 — Resolve the code

Input is a PR number, a PR link, a story/ticket number, or several PRs. You need, per PR: repo, base ref, head ref.

1. **Find the PRs.** A story/ticket → fetch the work item (`wit_work_item`, action `get`, `expand: Relations`) and collect every `vstfs:///Git/PullRequestId/<projectGuid>%2f<repoGuid>%2f<prNumber>` link; also accept PRs the user lists. For each PR call `repo_pull_request` get (`repositoryId` = repo GUID or name + `project`) to get `repository.name`, `sourceRefName`, `targetRefName`, title and description. If the `tracker` server is disconnected (check the system reminder), tell the user and stop — don't guess.
2. **Find the repo on disk.** Repos live under `<projects root>/<repo>` or `<projects root>/<repo>/src`; confirm with `git -C <path> remote get-url origin`. Ignore suffixed copies (`<repo>-<suffix>`) unless the user names one.
3. **No local clone** → make a blobless clone in the scratchpad: `git clone --filter=blob:none --no-checkout <remoteUrl> <scratchpad>/<repo>-clone`. Tell the user in one line that you did. Delete it in Step 4.
4. **Fetch, never checkout.** Local working trees usually have an unrelated branch checked out with uncommitted work. Never `git checkout`/`switch`/`stash` there. `git fetch origin <branch>` and `git fetch origin <target>`.
5. **One detached worktree per PR:** `git -C <repo> worktree add --detach <scratchpad>/<repo>-pr<N> origin/<branch>`. The worktree IS the head ref: agents may Read/Grep/Glob it directly and run `git -C <worktree> diff origin/<target>...HEAD`. They must never read the user's own working tree. Remove every worktree in Step 4.
6. Get each PR's changed-files list (`git -C <worktree> diff --name-only origin/<target>...HEAD`) — the dimension skills' gates need it.
7. Note for each repo whether it has `openspec/` and which `CLAUDE.md` files exist (root + touched folders).

## Step 1 — Fan out the reviewers

Read `skills/review-business-logic/SKILL.md`, `skills/review-reliability/SKILL.md`, `skills/review-architecture/SKILL.md`, `skills/review-security/SKILL.md`, `skills/review-conventions/SKILL.md`, `skills/review-tests/SKILL.md` (paths relative to this plugin's root). For each PR spawn in parallel (one message, all PRs at once):

- **business-logic × 2** (opus): half A takes angles 1-4 (edge inputs, input constraints across layers, money/precision, state and reset), half B takes angles 5-8 (ordering and races, dependency failure, requirement fit, compatibility). Each half gets the full skill text plus "focus on angles X-Y; report anything else you trip over too".
- **reliability** (opus), **security** (opus) — they self-gate.
- **architecture + conventions + tests** (sonnet) — one agent applying the three skills one after another, outputting each skill's blocks or its skip/none line.

Every reviewer prompt:
- Gives the worktree path, base/head refs, and the rule "read only the worktree, never the user's own clone of the repo".
- Pastes the skill's instructions verbatim.
- Gives the PR title and description and the work item's acceptance criteria (author's intent) and names the `openspec/changes/<change>/` folder and `CLAUDE.md` files.
- **Story mode:** gives the worktree paths of the sibling PRs and tells business-logic half A to check the contract across them (routes, field names and types, length/scale limits, enum names, error codes) and half B to check the stated deploy order.
- Does NOT include your own hypotheses about what is fine or already handled. State intent and scope, not conclusions — a reviewer handed a conclusion confirms it.
- Says: report only issues introduced by this diff — code the diff adds or changes, or whose behavior the diff changes. Pre-existing problems in touched files are out of scope.

A "not relevant, skipping" result from a gated skill is a correct outcome.

## Step 2 — Verify every raw finding

Collect all findings from Step 1 (skip "No X findings." / "Not relevant" results).

**Deduplicate first.** Findings from different reviewers (including the two business-logic halves) that point at the same file and lines (±3) and describe the same underlying problem are one finding: keep the block with the strongest Evidence, list the other dimensions in its header (`[business-logic+security] file:line`), verify it once. Same location but different problems stay separate.

Spawn `review-verify` agents (read `skills/review-verify/SKILL.md`, paste its instructions), all in parallel, with `model` from the Models table:
- **opus findings** (business-logic, reliability, security, architecture) — one agent per finding. Findings in the same file that share a root cause may share one agent that outputs one verify block per finding.
- **sonnet findings** (conventions, tests) — one agent for all of them; it outputs `#N` + the skill's block per finding.

Give every verify agent:
- the finding block(s);
- the PR title and description and the worktree path (+ sibling worktrees in story mode);
- **the diff hunk(s) for the finding's file** (`git -C <worktree> diff origin/<target>...HEAD -- <file>`, trimmed to the hunks around the line) pasted into the prompt, plus the 1-3 other file paths the finding's Evidence names;
- if the repo has `openspec/`: "check `openspec/changes/*/design.md` and `spec.md`; refute as intended only when they name this exact behavior — quote the line".

## Step 3 — Triage every confirmed finding

Findings where verify returned `refuted: uncertain` skip triage and go straight to Step 3.5 as `needs-verification`, with verify's `unproven` line as the question to investigate.

For every finding where verify returned `refuted: false`, run `review-triage` (read `skills/review-triage/SKILL.md`): one `haiku` agent with all findings batched, each with its verify verdict and reasoning.

## Step 3.5 — Deep-investigate needs-verification findings

Spend one targeted investigation on each, using whichever tool answers the specific unresolved question:

- **Contract/cross-service question** → `knowledge-base` (contracts, code search across repos, wiki).
- **Runtime/traffic/deployment assumption** → `observability` (logs, error patterns, metrics).
- **Concrete behavioral hypothesis testable live** → `dev-api` (call the endpoint) — dev only, never prod.
- **Data/schema state question** → `dev-db`.
- **"Can any real caller send this input?"** → read the callers in sibling repos (story worktrees or `knowledge-base` code search).

Before invoking any of these, get its exact name (see Tools) and confirm the MCP server is connected (system-reminder, or `ToolSearch`). If it's disconnected: tell the user which tool, for which finding, and ask whether to proceed without it (finding stays needs-verification) or wait for reconnection. Never silently downgrade or drop.

After the query, re-decide: clean confirm → human-review; refuted → discard with the evidence; reachable only in theory → keep as human-review with severity `low` and say why.

## Step 4 — Report and clean up

Give every surviving finding a severity: `high` (money, data or security impact reachable today), `medium` (wrong behavior a user will hit), `low` (misleading UI, hardening, reachable only by an unusual caller). Group by triage category, highest severity first:
- **auto-fix** — list them; offer to apply the fixes now and re-run the relevant check.
- **needs-verification** — the unresolved question, and which tool was skipped and why.
- **human-review** — the developer-facing review comments: what happens, impact, fix.

Also report briefly: raw findings per dimension, how many reviewers self-skipped, how many went `uncertain`, how many were refuted (one-line reason each, grouped: intended / pre-existing / wrong / style).

Finally remove every worktree (`git -C <repo> worktree remove --force <path>`) and any scratchpad clone.
