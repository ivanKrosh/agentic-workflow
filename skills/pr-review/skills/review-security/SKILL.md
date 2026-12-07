---
name: review-security
description: Review the current diff for security issues — injection, authz/authn gaps, trust in caller identity or client-supplied values, secret/PII leakage in logs, URLs and messages, unsafe deserialization. Scope-gated to auth/token/secret/sql/api/controller paths or identity/PII-touching lines.
---

# review-security

Hunt for real security issues in the diff. Not style, not business-logic, not architecture. Your job is to FIND; review-verify filters afterwards.

## 0. Relevance gate
`git diff --name-only <base>...HEAD` (base = arg or `origin/main`). Run if ANY of:
- a file matches `/(auth|token|password|secret|sql|api\/|controller|identity|claim|permission|policy)/i`;
- an added line matches `/User\.|Claims?|ClientId|client_id|\[Authorize|Policy|Permission|iban|password|token|secret|Log(Information|Warning|Error)/i`.
Otherwise output "Not relevant to this diff — skipping security review." and stop.

## 1. Get the diff
`git diff <base>...HEAD`. Read `CLAUDE.md` at the repo root and in touched folders — security rules there are requirements.

## 2. Hunt — go through every angle
1. **Authz on new/changed endpoints.** Policy matches sibling endpoints; resource-level check (customer id from the token vs from the route/body); a permission-only policy that lets one holder act on any customer.
2. **Trust in client-supplied values.** Fee, amount, strategy, flags, ids taken from the body and used without the server recomputing or confirming them. Can a client get a better outcome by sending a different value?
3. **Caller identity as a business rule.** When behaviour depends on who the caller is: which claim is read (`client_id` vs `name` vs `sub`)? Is it unique and immutable, or an editable display name? Who else can hold a token with that value?
4. **Leakage.** IBANs, card data, emails, tokens, secrets in URLs/query strings, log templates, exception messages returned to the client, serialized request/response bodies in error logs, validation messages that echo `{PropertyValue}`.
5. **Injection and parsing.** Untrusted input concatenated into SQL/commands/templates/paths; unsafe deserialization; SSRF; open redirects.
6. **Oracles.** An endpoint whose answer reveals something about a resource the caller doesn't own (membership, existence, status).

## 3. What to skip
Style, business logic without security impact, tests, architecture. Skip a behaviour ONLY when the PR description or `openspec/changes/*/design.md` names that exact behaviour as an accepted risk — quote the line.

## 4. Bar
Report when you can trace a concrete path: where untrusted input or a privileged identity enters → what it reaches → what the attacker or leaked reader gets. Mark the confidence; don't drop a traced path because you are unsure how likely it is.

## Output
```
[security] <file>:<line>
Summary: <one sentence>
Evidence: <concrete path: input/identity source → what happens to it → impact>
Confidence: <high|medium|low>
Proposed fix: <concrete change>
```
No findings → output exactly "No security findings." and stop.
