# Agentic development workflow

This is the set of agents and skills I use every day to take a user story from a ticket to "Ready for Testing". It is not a demo. It is my real daily workflow. I only removed the details of my former employer.

The README explains three things: how the work is specified, how the agents are steered, and how the result is proven. The files in `agents/` and `skills/` are the working instructions themselves. Read them if you want to see the exact wording.

## The flow

```
analyst → planner → [gate: plan] ─┬─ developer (per repo) → release (per repo) → verify (all) ─┐
                                  └─ qa design → [gate: cases] ───────────────────────────────┴→ qa run → reviewer (per PR) → communicator
```

One story goes through eight roles. Each role is a separate agent with its own skill. The `story-orchestrator` skill runs in the main session. It does not write code. It owns the process: it starts each agent, passes it what it needs, keeps the story state and stops at every human gate.

The flow ends with three independent checks: verify, QA and review. None of them trusts the others.

## Spec: how the work is defined

The work starts with the **analyst**. It reads the work item, the acceptance criteria and the comments, then finds the touch points in the code. It also follows the change across services: which repos must change and which contracts (messages, endpoints, packages) connect them.

The analyst must answer its own questions first. It uses the code, git history, linked work items, the wiki, OpenSpec and other services' contracts. Only the questions that no source can answer go to the human, together with what was already checked. This keeps the human's time for real decisions.

Then the **planner** writes the plan in plan mode: rules, changes per file, tests, the OpenSpec change, docs, how to verify, and what is out of scope. There is one section per repo. When a story touches several repos, the plan also fixes the contracts between them and the order of development and deploy.

**No code is written before a human approves the plan.** The repo list is approved at the same gate.

## Steering: how the agents stay on track

**Agent-sized roles with a clean context.** Each agent starts with an empty context. The orchestrator passes everything it needs in the prompt, following a handoff table in the skill. The decisions made with the user are the easiest thing to lose between agents, so they are always passed on.

**The right model for each role.** Judgment-heavy roles use the strongest model, and simple ones use cheaper models:

| Role | Model | Can edit files |
|---|---|---|
| analyst | Sonnet | no |
| planner | Opus | yes (branches, plan) |
| developer | Opus | yes |
| qa | Sonnet | no |
| release | Sonnet | yes |
| verify | Sonnet | no |
| reviewer | Opus | yes |
| communicator | Haiku | yes |

**Permissions and gates.** Agents that only need to read cannot edit files. Agents cannot talk to the user and cannot pass a gate themselves. They stop and return what needs approval. Some actions, such as a merge into a shared branch, are done only by the main session, after an explicit "yes" from the user.

**State and resume.** The orchestrator keeps a state file for each story: repos, branches, PRs, builds, decisions, steps and open items. A story can be continued in a new session. Before it repeats anything external (push, PR, merge, release, ADO, Teams), the orchestrator checks that it was not already done.

**Notifications at gates only.** The orchestrator posts one line to a Teams channel when it waits at a gate, hits a blocker, or finishes. There is no @mention, so the message waits in a queue and does not interrupt. I process the channel in fixed time slots. All questions from one step go into one message, so one slot can close it.

**Tools by code.** The skills do not use exact MCP server names. They use codes such as `dev-api` or `observability`. Only the orchestrator reads `tools.md`, which maps each code to a real server. It passes the exact names to each agent in the handoff, like any other input. If a name is missing, the orchestrator asks the user once and writes it into `tools.md`.

## Proof: how the result is verified

**Verify is white-box.** It knows the plan and the diff. It checks the deployed result on dev: the right version is deployed, the service is healthy, migrations are applied. It calls every changed endpoint and checks the response, the published messages, the database records and the logs against the plan. When several services are involved, it runs the flow across them end to end. It returns go or no-go, and prepares access and test data for QA.

**QA is black-box.** It tests what was asked, not what was built. It never reads the code, the diff, the PR, the plan or the verify checks. It designs cases from the requirements only, in parallel with development. A human approves the cases. QA runs them only after verify said go. Each failed case gets a likely cause: a code bug, a wrong case or an unclear requirement.

**Review is done by independent agents.** The reviewer runs the `pr-review` pipeline:

1. Six reviewers look at the diff in parallel: business logic, reliability, architecture, security, conventions and tests. Each one must describe a concrete failure scenario for every finding.
2. Every finding goes to a separate agent that tries to refute it by reading the real code. If it is not sure, the finding is dropped.
3. The findings that survive are triaged: auto-fix, needs verification, or human review.

Business logic, architecture and security findings are never fixed automatically. A human decides.

`pr-review` is packaged as a Claude Code plugin, so it can be shared. My team installed it and used it for their own PRs, not only inside this workflow.

**Loops.** A problem goes back only to the role and repo that caused it:
- a review finding → developer → reviewer;
- a verify no-go → developer → release → verify;
- a failed QA case → depends on its cause: a code bug goes back to the developer, a wrong case is fixed with the user's approval, an unclear requirement goes to the user.

## What must be proven before a change reaches a client

| Step | What must be true | Who checks |
|---|---|---|
| Plan | Plan and repo list approved | human |
| Development | Build with 0 warnings, all tests green, OpenSpec change valid | developer agent |
| QA design | Test cases approved | human |
| Shared branch | Merge approved | human (agents cannot merge) |
| Release | Only dev is deployed; qa and prod stay manual | release agent |
| Verify | Go on dev, against the plan and the diff | verify agent |
| QA run | Cases run on dev; any change to shared env state approved | QA agent + human |
| Review | Findings fixed or decided by a human | reviewer agent + human |
| Hand-over | Story moves to "Ready for Testing"; QA engineers test it next | communicator agent |

Agents release only to dev. Everything after that is a human decision.

## Design decisions and why

**QA never sees the code.** A tester who knows the implementation starts testing what was built. Keeping QA blind makes it test what was asked. It only gets the verify verdict and environment facts.

**Reviewers hunt, verify filters.** If reviewers try to be careful, they drop real leads. So reviewers have no confidence bar: they only need a concrete failure scenario. The filtering happens in verify, which is strict.

**Reviewers never get conclusions.** The prompt gives intent and scope, not "this part is fine". A reviewer that is given a conclusion tends to confirm it.

**Verify reads OpenSpec first.** In real runs, the most common reason a finding was correctly refuted was a documented design decision the reviewer did not know about. Verify must quote the exact line. A design that only covers the general area is not enough.

**Review never checks out code.** Developers often have another branch checked out with uncommitted work. The review uses a detached worktree for each PR and never touches the developer's working copy.

**Auto-fix is narrow on purpose.** Only conventions and simple test gaps that copy an existing pattern are fixed automatically. Everything else needs a person's judgment.

**Controls are written into the skills.** Risky steps have explicit rules, so the agent does not depend on luck. For example, the release skill explains how to create a release so that qa is never deployed by accident, and how to pick the right build id.

**Three stories at most in parallel.** Before a new story starts, the orchestrator counts the open ones. At three, it stops and asks.

## Multi-repo stories

A story can touch several repos. The analyst finds them, and the plan fixes the list and the order: the repo that provides a contract goes before the repo that uses it. Independent repos run in parallel.

Developer, release and reviewer run once per repo. Analyst, planner, verify, QA and communicator run once for the whole story. The contract section of the plan is passed to every developer and reviewer of the repos involved, so both sides match. Verify starts only after every repo is deployed.

## Integrations

The real setup uses:
- **Azure DevOps** for work items, PRs, pipelines and releases;
- **Teams** for notifications at gates and for the final post;
- **OpenSpec** for specs;
- **MCP servers** for the knowledge base, logs and metrics, the dev API, the dev database and the message bus.

`tools.md` keeps the MCP part replaceable. To use another tracker or chat (Jira, Linear, GitHub, GitLab, Slack), you change the ADO and Teams steps in the release and communicator skills. The rest of the flow stays the same.

## How the team worked this way

There was no single strict workflow that everyone in the team had to follow. This repo is my own workflow. What the team shared were the concepts and approaches behind it: spec first, agent-sized tasks with a clean context, independent checks and human gates.

We kept sharing results and improvements with each other: the workflows that worked, the tools we built (such as `pr-review`), and the processes we kept improving. It worked as continuous knowledge sharing, together with AI retrospectives.

## Repo layout and how to use it

```
agents/            one file per role: model, permissions, short instruction
skills/
  story-*/         one skill per role, plus story-orchestrator
                   (its tools.md maps tool codes → exact MCP server names)
plugins/
  pr-review/       the review pipeline, packaged as a Claude Code plugin
```

To use it with Claude Code:
1. Copy `agents/` to `~/.claude/agents/` and `skills/` to `~/.claude/skills/`.
2. Install `plugins/pr-review` as a Claude Code plugin. The reviewer role runs it.
3. Fill in `skills/story-orchestrator/tools.md`, or leave the names empty: the orchestrator asks for each one the first time it is needed.
4. Ask Claude to take a story through the workflow, for example "take story 1234 to Ready for Testing".

## Limits

**Gates add waiting time.** The flow stops at every gate until a human checks the channel. This is safe, but a story can wait for hours at the plan or cases gate.

**Agents cannot ask questions directly.** Every question goes back through the orchestrator, and the agent is run again. Each round trip costs time and tokens.

**The agents are not measured regularly.** Nothing tracks, story by story, how many review findings were real, how often QA cases were wrong, or the token cost of a story. Today the skills improve through retrospectives, not through numbers.

**For now it is tied to Claude Code and Azure DevOps.** Agents, skills, plan mode and permissions are Claude Code features. The release skill is built around Azure DevOps classic releases. Moving to another platform means rewriting those parts, not only filling in `tools.md`.
