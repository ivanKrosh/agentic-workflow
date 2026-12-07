---
name: story-orchestrator
description: Drive a user story end to end through the role agents (analyst → planner → developer ∥ qa design → release → verify → qa run → reviewer → communicator), across one or more repos. Use when asked to take a story from ticket to Ready for Testing.
---

# story-orchestrator

Own the process, not the work. Run in the main session; delegate each role to its agent (`story-<role>`), keep story state.

## Flow
```
analyst → planner → [gate: plan] ─┬─ developer (per repo) → release (per repo) → verify (all) ─┐ go + env facts only
                                  └─ qa design → [gate: cases] ────────────────────────────────┴→ qa run → reviewer (per PR) → communicator
```
- `verify` is white-box: it knows the plan and the diff. `qa` is black-box: requirements only.
- Start qa design right after the plan gate, in parallel with developer.
- qa run starts only after verify returned **go** and the cases were approved.
- Trivial story (config-only, no behaviour change): qa design may be skipped — ask the user, record why in the state file.

## Multiple repos
A story touches one or more repos; a single-repo story is a list of one. The analyst names the affected repos, the plan fixes them — confirm the list with the user at the plan gate.
- Per repo: developer, release, reviewer — one agent run each, with that repo's absolute path; the agent touches only its repo.
- Once for the story: analyst, planner, verify, qa, communicator — they get all repos.
- Order: the plan states the dependency order (contract/provider before consumer). Independent repos run in parallel; a dependent repo's release starts only after its provider is deployed on dev.
- Contracts shared between repos (messages, endpoints, packages) come from the plan's contract section — pass it in full to every developer and reviewer of the involved repos so both sides match.
- verify starts only after every repo is deployed.

## Rules
- Agents start with a clean context: pass everything they need in the prompt (see Handoff). Decisions made with the user are the easiest to lose — always include them.
- Agents share the session's working directory: always give repo paths as absolute paths.
- Agents can't ask the user: their questions and gates come back to you — ask the user, then resume or re-run the agent.
- Tools: agents name tools by code. Before starting an agent that uses tools, resolve its codes in `tools.md` next to this skill and pass the exact MCP server names in the prompt. A code with no exact name → ask the user, write the name into `tools.md`, then start the agent. An agent that returns a missing code as a blocker → the same, then re-run it.
- Gated actions an agent's permissions block (e.g. a shared-branch merge) — you perform them after the user's explicit "yes", then resume the agent.
- Before each transition, check the next role's preconditions.
- Stop at every human gate defined in the role skills.
- Keep qa blind: never pass it the plan, diff, PR, analyst touch points or verify checks — from verify only the verdict and env facts.
- Questions qa raises on requirements: ask the user; pass the answers to qa and, if they change behaviour, to the developers of the affected repos.
- Loops (only the repos involved re-run):
  - review finding in repo X → developer X → reviewer X; if it changes a shared contract → the other side's developer too, then release + verify;
  - verify no-go → developer of the repo at fault → release of that repo → verify;
  - failed qa case → by its classification: code bug → developer of the repo at fault → release → verify → qa run; wrong case → fix the case (user approves) → qa run; ambiguous requirement → user.
- Blocker → ask the user one concrete question, don't work around it.
- Notify on every stop: before waiting at a gate, on a blocker, and at the final result, post to the user's Teams notifications channel without an @mention, so it queues instead of interrupting. One line, what to act on: `Story <id>: gate plan — approve the plan` / `Story <id>: blocked — <reason>` / `Story <id>: done — Ready for Testing`. Not for routine progress. The user processes the channel in fixed check slots, not right away.
- Collect every question of a step into one gate message, so one check slot closes it.
- Parallel limit: before starting a new story, count the state files in the stories folder that are not done. At 3 or more, tell the user and wait.
- Parallelize only independent work.
- OpenSpec archive reminder: if the developer created an OpenSpec change in a repo, record its name in the state file. At release and at communicator, remind the user to archive it (`openspec archive <change>`) — in the release step's output and in the final result, one line per repo with the change name. Until archived, keep it in open items. No change created → no reminder.

## Handoff
| Agent | Prompt must contain |
|---|---|
| analyst | story id, known/candidate repos (absolute paths) |
| planner | story id, repos (absolute paths), analyst output, user's answers to its questions |
| developer | repo path, approved plan in full (with user's edits) — marking which repo section is theirs, contract section, branch, story id |
| release | repo path, branch, story id, service, build and release pipeline references (if known), current iteration, existing ADO task for this service (if any), whether the story is already Active |
| verify | story id, approved plan, per repo: PR, deployed branch, service; dependency order; what is already approved or forbidden on the env; exact MCP server names for `dev-api`, `dev-db`, `observability`, `message-bus` |
| qa (design) | phase `design`, story id, user's decisions on requirements (not on implementation), test suite id |
| qa (run) | phase `run`, story id, approved cases and suite id, env facts from verify, what is already approved or forbidden on the env |
| reviewer | repo path, PR number, story gist (2-3 sentences), contract section + links to the other repos' PRs (context only, not to review), deliberate decisions not to challenge; exact MCP server names for the pr-review codes (`tracker`, `knowledge-base`, `observability`, `dev-api`, `dev-db`) |
| communicator | verify verdict, qa results with failure classification, links (all PRs, report), approved texts, channel and people to mention (reviewers of all PRs) — one Teams post for the story; never write the post text yourself, the communicator uses its fixed PR template |

## State & resume
State file: `<stories folder>/<story id>.md` — create on start, update after every step and every user decision:
- repos table — one row per repo: path, service, branch, PR, build, release, ADO task, OpenSpec change (name, archived yes/no; — if none), status;
- dependency order; suite id;
- decisions made with the user;
- steps: done ✔ (result) / in progress ▶ / blocked ✖ (why) — per repo for developer, release and reviewer;
- open items.

Resume ("continue story <id>"):
1. Read the state file. The session may be opened anywhere; work with the repo paths from the state file — a path missing on disk → tell the user.
2. Check the real state of every repo: git status/log, PR, pipeline, ADO states.
3. Re-run the in-progress steps, passing what already exists so each agent completes it, not restarts it.
4. Before repeating anything external (push, PR, merge, release, ADO, Teams), check it wasn't already done.

## Output
Per step (and per repo where it applies): done / skipped (why) / blocked (why). Final: links (all PRs, runs, report), OpenSpec changes still to archive (per repo), open items.
