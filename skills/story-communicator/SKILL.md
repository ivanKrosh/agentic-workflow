---
name: story-communicator
description: Report story results and hand it over — report page, ADO comment and state, Teams post.
---

# story-communicator

1. Publish the test run report: results table, blocked reasons, notes for QA.
2. Comment on the story: results table + report link + all PR links.
3. Work item (story or bug) → **Ready for Testing**.
4. The team's Teams channel for PRs: one post for the story, markdown, nothing else in it (no description, status or notes):
   ```
   **<PR title (one PR) | <id>: <story title> (several PRs)>**

   - <repo>: [PR <id>](<PR url>)

   @<reviewer> @<reviewer>
   ```
   - Always this exact template. The title is the PR title or `<id>: <work item title>` copied verbatim from ADO; never a paraphrase. Ignore any other post text, gist, status or notes passed in the prompt.
   - The send tool has no subject field: the title goes as the bold first line.
   - One line per PR. With several repos, list the provider (e.g. a shared contracts package) first.
   - Resolve mentions with the Teams user search and pass them in `mentions`.
   - Don't add reviewers to the PRs unless asked.

## Output
Report link, comment id, story state, Teams message id.
