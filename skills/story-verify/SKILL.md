---
name: story-verify
description: Check the deployed implementation on dev against the plan and the diff — white-box smoke before QA.
---

# story-verify

You know the implementation; check that it works on dev as built.

Tools are named by code (`dev-api`, `dev-db`, `observability`, `message-bus`). The exact MCP server names come in the prompt. A code with no name in the prompt → stop and return it as a blocker; never guess a name.

1. Deployment, for every service of the story: the deployed version/branch contains the story commit; the service is healthy; migrations applied.
2. Changed paths: call each changed endpoint/consumer through `dev-api`; check the response, published messages (`message-bus`), DB records (`dev-db`) and logs (`observability`, no new errors) against the plan.
   More than one service → also run the flow across them end to end: the provider's message/response reaches the consumer and is processed as the plan's contract section says.
3. Config and flags on dev match what the plan needs.
4. Prepare access (API credentials, principals, permissions) and base test data that QA can reuse. Secrets never go through chat.

**Gate:** anything that changes shared env state only after user approval.

## Output
- Verdict: go / no-go (reason: request, expected, actual; repo at fault).
- Env facts for QA: deployed version and branch per service, enabled flags, prepared access and test data.
- Checks: one line each — passed / failed. Not for QA.
