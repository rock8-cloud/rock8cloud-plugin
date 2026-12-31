---
name: rock8cloud-setup
description: Signs in to Rock8Cloud through the rock8cloud MCP server that this plugin installs, then verifies the organization and where the code is hosted, Rock8Cloud git hosting or GitHub. Use before the first Rock8Cloud task, when rock8cloud tools are missing or fail with auth errors, or when the user asks how to connect, authorize or troubleshoot Rock8Cloud.
---

# Connect to Rock8Cloud

Rock8Cloud is an app hosting cloud in the EU with built-in git hosting, for deploying apps, reviewing code, running coding agents in sandboxes and watching logs. This plugin adds its remote MCP server, `https://app.rock8.cloud/mcp` (Streamable HTTP, OAuth 2.0). It needs no API key and sends nothing to any other address.

## 1. Sign in

If tools such as `list_organizations` and `deploy_service` are available, the server is signed in. Go to step 2.

Otherwise only the user can sign in. Tell them where, for the app you run in:

- Rakazo: open **Integrations**, choose **Sign in** on the rock8cloud server, then with a bot selected choose **Use in this bot**.
- Grok Build: the browser sign-in opens on first use. `/mcps` lists the server and `grok mcp doctor rock8cloud` checks it.
- Any other app: the sign-in popup, or the app's connector or MCP settings.

The sign-in has three steps: **Sign in** with GitHub or email, **Connect GitHub** and **Allow access**. When Rock8Cloud-hosted repositories are available, Connect GitHub is skipped and offered as an optional link. **Allow access** starts with every permission on, and **Customize** turns some off per area. A token never gets more than the user's role in the organization allows.

## 2. Verify the login

Call `list_organizations`. It returns `id`, `name`, `slug`, `tier` and `subscriptionStatus` per organization. The `id` is the `organizationId` that nearly every other tool requires. With one organization use it, with several ask the user which. An auth error here means the token expired or consent was not completed, so ask the user to sign in again.

## 3. Check where the code is hosted

Apps deploy from a Rock8Cloud-hosted repository or from GitHub through the Rock8Cloud GitHub App. Code that is not on GitHub yet needs no GitHub access: call `list_git_owners` and check that `hostedGit.available` is true, then continue with skill `rock8cloud-deploy` or `rock8cloud-prototype`. For a GitHub repository, take the owner and name from `git remote get-url origin` when you can run git, or ask the user for the repository URL. Then call `check_github_connection` with `organizationId`, `repoOwner`, `repoName`.

- `accessible: true` - ready.
- `accessible: false` with an `installUrl` - give the URL to the user to install or authorize the GitHub App, then call again.
- `accessible: false` with `configureStatus: available` and a `configureUrl` - show that URL so the user can configure or request repository access on GitHub. The link does not grant access by itself.
- `configureStatus: unavailable` or `unknown` - relay `configureReason`. Do not invent a configuration URL. `unknown` means verification failed, not confirmed denial. After the user changes GitHub permissions, wait up to a minute before checking again.
- `accessible: false` without a URL - relay the message, then call again once the user has acted. When the installation is not linked to the organization, the user links it in Rock8Cloud under Settings > GitHub App Setup.

`list_git_owners` returns the `owners` that can receive a blueprint fork. `unavailableOwners` explains linked accounts that cannot be used right now, so relay those reasons instead of telling the user to reinstall. When no owner is eligible, the result carries `connectUrl` (valid 15 minutes). When `owners` is empty and `hostedGit.available` is true, the user can skip GitHub: `create_repo_service` without `repoUrl` creates a hosted repository, and `deploy_blueprint` without `githubOwner` copies a blueprint into one.

## Working without a shell

In a chat app without a computer or files, such as a bot with no sandbox, you cannot run git, write a Dockerfile or upload a folder. Most work still runs through the tools:

- Start an app from a blueprint and hand code changes to a Rock8Cloud cloud agent with `task_agent` (skill `rock8cloud-prototype`).
- Deploy a repository that already has a Dockerfile, asking the user for the repository URL and branch (skill `rock8cloud-deploy`).
- Publish HTML that you write with `publish_page` (skill `rock8cloud-pages`).
- Read logs, metrics and uptime (skill `rock8cloud-logs`).
- Fetch code review findings, asking the user for the branch name (skill `rock8cloud-code-review`).

When a step needs files, give the user the repository and the live URL so they can continue in their editor.

## Troubleshooting

- `401 UNAUTHORIZED` - the token expired or is missing. Ask the user to sign in again.
- `403 INSUFFICIENT_SCOPE` - the token lacks the scope named in `required`. Ask the user to sign in again and keep that permission on.
- `402 USAGE_LIMIT_EXCEEDED` - a plan limit was reached. Tell the user which one the response names.

## API keys (REST API only)

The MCP server accepts OAuth only. For scripts and CI that call the REST API at `https://app.rock8.cloud/api`, the user creates a key in the dashboard under Settings > API Keys. Never ask for a key in the chat and never commit one.

## Next

- Ship an app: skill `rock8cloud-deploy`.
- Start from a template: skill `rock8cloud-prototype`.

Docs: https://docs.rock8.cloud/docs/guides/mcp-integration.md
