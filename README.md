# Rock8Cloud plugin

The official [Rock8Cloud](https://rock8.cloud) plugin for AI agents. It connects an agent to the Rock8Cloud MCP server and adds six skills that teach it to deploy apps from Rock8Cloud's built-in git hosting or from GitHub, add databases, read logs, act on AI code reviews and publish shareable pages.

Works in [Rakazo](https://rakazo.com), [Grok Build](https://grok.com/product/build) and any app that reads [Agent Plugins](https://agent-plugins.org) or Claude Code style plugins.

## What it adds

**MCP server** `rock8cloud` at `https://app.rock8.cloud/mcp` (Streamable HTTP, OAuth 2.0 sign-in).

**Skills**

| Skill | What it does |
| --- | --- |
| `rock8cloud-setup` | Sign in, pick the organization, check hosted git or GitHub access, troubleshoot |
| `rock8cloud-deploy` | Deploy from a Rock8Cloud-hosted repository or GitHub, write a Dockerfile when there is none, add PostgreSQL, Redis or S3 storage, set variables, attach a domain, roll back |
| `rock8cloud-prototype` | Start an app from a blueprint and hand features to a Rock8Cloud cloud coding agent that opens a pull request with a live preview |
| `rock8cloud-logs` | Find why a build failed or an app crashes from build logs, runtime logs, metrics and uptime |
| `rock8cloud-code-review` | Fetch the AI code review of a branch, verify each finding, fix the valid ones |
| `rock8cloud-pages` | Publish a report, preview or static site at `name.rock8cloud.page`, public, password-protected or members only |

## Install

**Rakazo:** open **Integrations**, choose **+** then **From GitHub**, paste `https://github.com/rock8-cloud/rock8cloud-plugin`, choose **Preview**, then **Connect** and **Add skills**. Sign in on the rock8cloud server and choose **Use in this bot**.

**Grok Build:** install it from the Marketplace tab, or try a local copy with `grok --plugin-dir ./rock8cloud-plugin`. The browser sign-in opens on first use.

**Any other MCP client:** add `https://app.rock8.cloud/mcp` as a remote server. Setup for each client is in the [MCP integration guide](https://docs.rock8.cloud/docs/guides/mcp-integration).

## Sign-in and permissions

Each user signs in to their own Rock8Cloud account in the browser. No API key or secret is stored in this repository or asked for in the chat. The consent screen lists every permission, and **Customize** turns some off per area. A token never gets more than the user's role in the organization allows.

With full permissions an agent can create projects and services, provision databases and storage, set environment variables, deploy, resize, roll back and delete services, and publish pages. Creating services and databases can cost money. The skills tell the agent to confirm names, billed resources, deletions and public pages with the user first, and destructive tools refuse to run without an explicit confirmation.

## Network endpoints and data

- `https://app.rock8.cloud/mcp` - the MCP server. All tool calls go here.
- `https://app.rock8.cloud/api/artifacts/uploads/...` - a single-use upload address that the `rock8cloud-pages` skill uses to publish a folder from disk, when the agent can run a shell.

When the host gives the agent a shell, the skills may run `git`, `docker build`, `tar` and `curl` in the user's own repository. The plugin ships no hooks, scripts, binaries or telemetry.

Rock8Cloud is hosted in the EU and operated by ProRocketeers s.r.o., Czechia. [Privacy policy](https://rock8.cloud/privacy) and [terms](https://rock8.cloud/terms).

## Files

| File | Read by |
| --- | --- |
| `plugin.json`, `mcp.json` | Rakazo and other Agent Plugins readers (Cursor too) |
| `.grok-plugin/plugin.json`, `.mcp.json` | Grok Build and the xAI plugin marketplace |
| `skills/*/SKILL.md` | All of them |

## Maintainers

Release a change by raising `version` in both `plugin.json` and `.grok-plugin/plugin.json`. The deploy, logs, prototype and code-review skills are the same files that Rock8Cloud publishes at `https://rock8.cloud/.well-known/agent-skills/`. The setup and pages skills are adapted for plugin hosts.

Support: https://rock8.cloud/contact

## License

[MIT](LICENSE)
