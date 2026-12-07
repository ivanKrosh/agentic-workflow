---
name: story-release
description: Ship a green branch — commit, PR, env branch check, release pipeline, dev release, ADO updates.
---

# story-release

Tooling: Azure DevOps through the `az` CLI (`az login --allow-no-subscriptions`) — classic releases are not reachable via MCP. Service ids (build pipeline id, release definition id, artifact alias) come from the prompt, the repo's `CLAUDE.md`, or `az pipelines list` / `az pipelines release definition list`. Environments: `dev` → `qa` → `prod`.

One run ships one repo (absolute path in the prompt; run git there). Other repos of the same story are shipped by their own runs.

1. Commit `<id>: <summary>`, push, create PR.
2. **Check which branch is deployed on the env:** latest release of the service's release definition on `dev` → `az pipelines release show` → source branch of the service artifact. Not the build pipeline history.
   - `main` → release your feature branch;
   - another `feature/*` → `shared/s{current iteration}` with both branches merged in;
   - `shared/s{N}` → your branch merged into it.
3. **Gate — stop before any merge into a shared branch.** Return the exact merge (source → target). Never merge it yourself: the main session merges after the user's explicit "yes", then resumes you.
4. Run the build pipeline on the chosen branch. Take the build id from the `az pipelines run` output, or from `az pipelines runs list --query-order QueueTimeDesc` — never from an unsorted list.
5. Wait until that build is `completed` / `succeeded`.
6. The release is not created automatically. Create it with the build number too, so the name resolves like pipeline-made releases (`<component>-<buildNumber>.<rev>`, e.g. `orders-api-2.0.1718.1`). Don't use `az pipelines release create --artifact-metadata-list`: it passes only the build id, `$(Build.BuildNumber)` stays empty and the name becomes `<alias>-.N`. Instead POST the release with the artifact's `instanceReference` `{ "id": "<buildId>", "name": "<buildNumber>" }`:
   `az devops invoke --area release --resource releases --route-parameters project=<project> --http-method POST --api-version 7.1 --in-file release.json`, with `release.json` = `{ "definitionId": <id>, "isDraft": false, "manualEnvironments": ["qa", "prod"], "artifacts": [ { "alias": "<alias>", "instanceReference": { "id": "<buildId>", "name": "<buildNumber>" } } ] }` (other artifacts take their default version). `manualEnvironments` is mandatory: without it the definition's "after dev" trigger auto-deploys qa.
   Then check the release name matches the pipeline format and the artifact version is your build, and that qa and prod stay `notStarted`. If qa starts anyway, stop and report immediately.
7. ADO:
   - User Story → **Active** (skip if already Active). A development task for this service already under the story → use it; otherwise create one named after the service and the story title. Link it to the PR.
   - Bug → **Active** only, no task.

## Output
Repo, service, PR link, build id, release name + artifact version, deployed branch, task id (stories only).
