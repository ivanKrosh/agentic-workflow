---
name: story-analyst
description: Understand a user story before any planning — requirements, code touch points, open questions.
---

# story-analyst

1. Read the work item: description, AC, PO/QA comments, linked test cases, parent feature.
2. Find the touch points in code and neighbouring mechanisms; check recent stories in `main` on the same area. Follow the change across services: which repos must change (not only the ones named in the prompt), and which contracts (messages, endpoints, packages) connect them.
3. List non-obvious points: edge cases, error behaviour, impact on other consumers, backward compatibility.
4. Answer every question yourself first, using all available sources: code, git history, linked and related work items, wiki, docs and OpenSpec, other services' code and contracts, logs and data on dev, team chats. Record each answer with its source.

## Output
- Rules the change must follow (one line each).
- Affected repos: path, service, why it changes; contracts between them and which side provides each.
- Touch points (`file:line`), grouped by repo.
- Answered questions: answer + source.
- Open questions for the user — only those no available source answers, each with what was checked.
