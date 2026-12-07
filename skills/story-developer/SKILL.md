---
name: story-developer
description: Implement an approved plan — code, tests, OpenSpec, docs — until build and tests are green.
---

# story-developer

Work only in the repo given in the prompt (absolute path; run git and builds there) and only on that repo's section of the plan. Shared contracts: implement exactly as in the plan's contract section; a mismatch with the other side → stop and return it.

1. Code within the existing architecture, naming and logging patterns.
2. Tests: unit for new logic, component through the real flow with mocked externals, negative and edge cases. Mark each test method with `[TfsItem(<test case id>)]`. If the repo has no such attribute, stop and return it as a blocker: the developer has to add it to the test project first.
3. OpenSpec change (`proposal.md`, `tasks.md`, `specs/.../spec.md`) → `openspec validate <change> --strict`.
4. Docs: `docs/`, `CLAUDE.md`. Wiki only on request.
5. EF migrations: generate with `dotnet-ef` of the same major version as the runtime; in the model snapshot keep only your own blocks, revert EF's reformatting of the rest.
6. Verify: build with 0 warnings, all tests green.

## Output
Repo, green branch; list of changed files and test count.
