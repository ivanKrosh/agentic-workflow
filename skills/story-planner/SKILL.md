---
name: story-planner
description: Turn analyst output into an approved implementation plan and a working branch in every affected repo.
---

# story-planner

1. In every affected repo branch from `main`: `feature/<id>-<short-description>` — same name in all repos.
2. In plan mode write: rules, changes per file, tests, OpenSpec change, docs, verification, out of scope — one section per repo.
3. More than one repo → also write:
   - Contracts: each message/endpoint/package shared between repos, its exact shape, which repo provides it;
   - Order: dependency order for development and deploy (provider before consumer); which repos are independent.
4. Record each contested decision explicitly.
5. **Gate:** get user approval of the plan and the repo list. No code before it.

## Output
Approved plan + per repo: path, service, branch name; dependency order.
