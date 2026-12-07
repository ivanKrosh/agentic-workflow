---
name: review-reliability
description: Review the current diff for partial-failure and redelivery bugs in event-driven code — a state saved before a produce/call that can fail, side effects a redelivered message will skip, paired operations (hold/release, link/unlink) that can be left half-done, a new optional call that can take down a shared client. Scope-gated to handlers, consumers, services and repositories.
---

# review-reliability

Find what breaks when a step fails halfway. Not plain logic bugs, not style, not security. Your job is to FIND; review-verify filters afterwards.

## 0. Relevance gate
`git diff --name-only <base>...HEAD` (base = arg or `origin/main`). No file matches `/(handler|consumer|processor|requester|service|repositor|worker|job|client|adapter)[^/]*\.cs$/i` AND the diff has no added line matching `/Produce|Publish|SaveChanges|UpdateAsync|AddAsync|SendAsync|PostAsync|GetAsync|HttpClient/` → output "Not relevant to this diff — skipping reliability review." and stop.

## 1. Get the diff
`git diff <base>...HEAD` for the matched files.

## 2. Map every multi-step write
For each changed handler/consumer/service method, list its side effects in order: DB saves, Kafka produces, mediator publishes, HTTP/gRPC calls, other services' state (holds, links, whitelistings).

## 3. For each step after the first, ask
- **It throws — what's already committed?** A status/flag saved before a produce or call that can fail.
- **The message is redelivered — does it retry?** Find the guard/idempotency check at the top (status check, "already requested" flag). If the committed state makes the guard skip, the remaining steps never run → stuck funds, stuck Pending rows, missing emails.
- **Paired operations** — hold/release, link/unlink, request/resolve: is there a path where one happens and the other never does?
- **Catch blocks** — does a compensation in a catch run after something it can't undo? Is the publish/produce outside the try that compensates?
- **Process crash between two awaits** — not just exceptions.
- **Event built from in-memory values** that differ from what was persisted (rounding, defaults, triggers) — consumers act on a value the DB doesn't hold.

## 4. New outbound calls
For each new HTTP/gRPC call: timeout, retry and circuit-breaker policy of the client it uses (find the `AddHttpClient`/Polly registration). Is an optional call sharing a breaker with critical calls, so its failures can block them? Is a non-idempotent call retried?

## 5. Sweep
When you find one instance, check every other method in the diff with the same shape (save → produce, save → call). Report each instance separately.

## 6. Bar
Report when you can name: the step that commits, the step that fails after it, and why redelivery or retry won't recover it (quote the guard) — or, for §4, the policy line and the calls it would block. Skip only what `openspec/changes/*/design.md` explicitly accepts (quote it). Pre-existing behavior moved verbatim is out of scope.

## Output
```
[reliability] <file>:<line>
Summary: <one sentence>
Evidence: <commits at line X → fails at line Y → redelivery skipped because <guard> → resulting stuck state>
Confidence: <high|medium|low>
Proposed fix: <reorder / compensate / outbox / make the guard allow retry / separate policy>
```
No findings → output exactly "No reliability findings." and stop.
