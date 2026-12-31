---
name: rock8cloud-prototype
description: Starts a new app from a Rock8Cloud blueprint (a ready-made stack that forks a template repo, or copies it into a Rock8Cloud-hosted repository when there is no GitHub owner and hosted git is available, and wires up services and databases) and hands the feature work to a cloud coding agent that returns a pull request with a live preview. Use when the user wants to build or prototype something from scratch, needs a starter stack such as Vue, TanStack Start, Next.js, Go or an Elysia dashboard, or wants to delegate coding to a Rock8Cloud agent and iterate on its pull request.
---

# Prototype from a blueprint, build with a cloud agent

A blueprint forks a template repository into the user's GitHub account, or copies it into a Rock8Cloud-hosted repository when there is no GitHub owner and hosted git is available. It creates the project and services, provisions any database or bucket, wires environment variables and starts the first deploy. A cloud agent then works on the code in an isolated sandbox and opens a pull request. Needs the rock8cloud MCP server connected (skill `rock8cloud-setup`) and, for the GitHub path, the GitHub App installed.

Hosted repositories are private and live in the organization's hosted git. They support pull requests, previews, code reviews and cloud agents. Their push tokens expire after 24 hours.

## 1. Pick and deploy a blueprint

1. `list_organizations` for `organizationId`.
2. `list_blueprints` with `organizationId`. Each entry has `slug`, `name`, `shortDescription`, `technologies`, `choices` and `inputs`. Match the user's goal to a stack. Not every blueprint has a database.
3. `list_git_owners` with `organizationId` (`list_github_owners` is a deprecated alias). Pick a `login` from `owners`. If `owners` is empty and `hostedGit.available` is true, skip GitHub and call `deploy_blueprint` without `githubOwner`. Use `create_repo_service` without `repoUrl` only for a single ad-hoc service. `unavailableOwners` explains linked accounts that fail or could not verify your blueprint access. Otherwise, if `owners` is empty, relay those reasons and give the user `connectUrl` to connect GitHub, wait until they say it is done, then call `list_git_owners` again. Do not assume an empty list means the App is uninstalled. Never pick a login from `unavailableOwners`.
4. Ask the user to confirm blueprint, project name (max 50 characters) and, for GitHub, the owner. This forks real repositories and creates billed services.
5. For each `choices` entry, show the user its options (`default` applies when omitted). Ask only for the non-secret `inputs` that apply to the chosen option. Never ask for inputs marked `secret` in the chat and never invent them. Leave them out, they deploy empty, unless the user volunteers one. After the deploy, give the user the `envVarsUrl` from `get_env_vars` to enter them in the dashboard, then redeploy with `deploy_service`.
6. `deploy_blueprint` with `organizationId`, `slug`, `projectName`, optional `githubOwner` (omit it to copy the templates into hosted repositories) and optional `choices` and `inputs`, both keyed by id.

The result has `projectId`, `services` (each with `slotId`, `serviceId`, `kind` of `code`, `database` or `s3`, and `repoUrl` for code services, plus `githubRepo` for GitHub forks), `notes` and `bootstrapFailures`. Without `githubOwner` the templates are copied into hosted repositories and the result also has `git` (`username`, `token`, `expiresAt`, valid 24 hours). The credentials are issued before the deploy and need the `read:services` and `write:services` scopes. If they cannot be issued, nothing is created and the error says so. The first deploy starts on its own, so do not call `deploy_service`. A service listed in `bootstrapFailures` was created but did not start, so call `deploy_service` for it. If `hostedCopyPending` is missing and `bootstrapFailures` says a repository is empty, the copy never started: do not call `deploy_service` on it. Instead push the code with the `git` credentials, or call `deploy_blueprint` again. Show the user `notes`.

If the call fails halfway, the error names the repositories it already forked or copied and could not delete. Relay that list. For GitHub forks tell the user to delete them before retrying, hosted leftovers need no action and a retry is safe.

## 2. Wait for the first deploy

With `hostedCopyPending` in the result the hosted repositories fill in the background, so wait for their first deployment before cloning one. While `hostedCopyPending` is set the services have no deployment yet, so `get_latest_build` answers `No active deployment found for this environment`. That is not a failure: retry it every 15 to 30 seconds until it returns a `deploymentId`. If none appears after about 10 minutes, the template copy failed and the user was notified: offer to push their own code into the empty repository or to deploy the blueprint again. `deploy_blueprint` returns service ids but no deployment id. For each service call `get_latest_build` with `serviceId` to get the `deploymentId`, then poll `get_deployment_status` every 15 to 30 seconds until `live`, `failed` or `cancelled`. On failure use skill `rock8cloud-logs`. When it is live, give the user the `url` from `get_deployment_status`.

## 3. Hand the feature to a cloud agent

Use the `code` service as `serviceId`. The agent needs a repository, not a running app.

Hosted repositories are private. To work on one locally, clone its `repoUrl` with the `git` credentials from the `deploy_blueprint` result and push with them (`get_git_credentials` renews them after 24 hours). A push redeploys the service.

`task_agent` with:

- `organizationId`, `serviceId`
- `agentType`: `code-autonomous` works alone, pushes a branch and opens a pull request. `code-collab` interviews the user first (through you) and then does the same. `analyze` is read-only and reports back.
- `prompt`: self-contained. The agent sees only this session, not your conversation. State the goal, the screens, endpoints or data involved, constraints and what done looks like.
- `modelId` (optional): from `list_agent_models`. Omit it for the platform default.

It returns `sessionId` and `runId` at once. Runs take minutes.

## 4. Poll and iterate

1. `get_agent_run` with `organizationId`, `sessionId`, `runId` every 15 to 30 seconds until `done` is `true`. `status` is `waiting`, `running`, `successful`, `error` or `cancelled`.
2. On `successful` read `reply`, `filesChanged`, `commitSha` and `pullRequestUrl`. If `published` is `false`, `gitState` or `conflictedFiles` explain what is stuck.
3. A non-null `pendingQuestion` means the agent is waiting. Relay it to the user, then answer with `continue_agent_session`.
4. For changes, call `continue_agent_session` with `sessionId` and a new `prompt`. Runs in one session are serialized. A suspended session resumes with full context. Continuing a closed session starts a new one and returns a new `sessionId`, so use the returned id from then on.
5. `get_agent_session` returns the conversation and the latest handoff brief, which is the agent's own summary and the best view of where it stands. `list_agent_sessions` finds earlier work, so prefer continuing a session over starting a new one for the same task.

A run that ends in `error` can mean the AI budget is used up, so read the `error` text. The user can check what is left, or top up, under Settings > AI in the dashboard.

## 5. Preview and ship

The Preview Deployments workflow is off on a new service. Turn it on first with `update_workflow` (`enabled: true`). Then an open pull request gets a preview environment if its branch matches the pattern (`feat/*` at first). Call `list_environments` with `serviceId` and give the user the `previewUrl` of the entry whose `pullRequestNumber` matches. If there is none on a GitHub repository, the user can comment `@<github-app> preview <service-name>` on the PR. Each push the agent makes updates the preview.

If AI code review is enabled, `get_code_reviews` with the agent's branch returns findings (skill `rock8cloud-code-review`).

Merging is the user's decision. After a merge, Deploy on Push puts the change on the stable URL.

Call `close_agent_session` only when the work is finished. It is permanent. Idle sessions park themselves for free.

## Cost

Agent runs spend the organization's AI budget and the sandbox time counts toward usage. Heavier models cost more. Do not start parallel sessions for work one session can do.

## Docs

- https://docs.rock8.cloud/docs/blueprint.md
- https://docs.rock8.cloud/docs/guides/agents.md
- https://docs.rock8.cloud/docs/guides/preview-deployments.md
- https://docs.rock8.cloud/docs/guides/mcp-integration.md
