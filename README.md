# Recap My Week

An agent skill that summarizes your work activity over a configurable time period, pulling highlights from GitHub and Microsoft 365 (via WorkIQ). Every highlight is grounded in real data: your commits, meetings, emails, and documents.

## How it works

When you ask your coding agent to "recap my week," the skill:

1. Gathers activity data from WorkIQ and GitHub in parallel.
2. Identifies the top highlights based on shipped work, key decisions, and collaboration patterns.
3. Delivers a structured recap: top highlights, work summary, GitHub summary, and a stats box.

The skill is portable. It does not assume a specific role or hardcode any user identity. Communication style is driven by your copilot-instructions.md or can be specified at invocation time.

## Installation

Install the skill using the [skills](https://www.npmjs.com/package/skills) CLI:

```sh
npx skills add pdebruin/impactskill
```

## Required MCP Servers

This skill queries two MCP servers for activity data. You need them connected to your agent:

| Source | MCP Server | What It Provides |
|--------|-----------|-----------------|
| GitHub | [github/github-mcp-server](https://github.com/github/github-mcp-server) | Commits, PRs, issues |
| WorkIQ (Microsoft 365) | [microsoft/work-iq-mcp](https://github.com/microsoft/work-iq-mcp) | Emails, meetings, Teams messages, files |
| Azure DevOps (optional) | ADO MCP server if available | Work items, state transitions |

The skill gracefully handles missing sources. If a server is not connected, it notes the gap and summarizes what is available.

## Optional Setup

- Set your communication style in your repository's `.github/copilot-instructions.md` to personalize the recap tone.
- Point the skill to a local folder of markdown files (project READMEs) to help it contextualize your activity against your current initiatives.

## Usage

Once installed, ask your coding agent:

- "recap my week"
- "what did I do this week"
- "recap since Monday"
- "summarize my work April 1-7"

You can also provide optional context:

- "recap my week, my main initiatives are Learn MCP Server partnerships and Azure Essentials"
- "recap last 5 days, keep it very brief"

## Example Output

Top Highlights
- Drove the docs server from internal capability to GTM-ready: analyzed meeting transcripts, produced marketing strategy and one-pager, sent a cross-org newsletter.
- Built a declarative M365 Copilot agent that packages the docs server for end users in the agent store.
- Built a local AI doc assistant using on-device inference with tool calling to the docs server.

Key Decisions
- Architecture working group (Apr 1-14): paused one workstream, redirected to a different agent surface where skills are supported.

Deliverables
- m365-docs-plugin: declarative M365 Copilot Chat agent backed by the docs server (Apr 13-14, shared with product team)
- local-doc-assistant: on-device inference proof of concept using Foundry Local (Apr 10, shared with architecture group)
- Marketing one-pager and strategy doc (Apr 2-10, shared with stakeholder group)
- Newsletter update (Apr 10, sent to ~40 recipients across product, advocacy, and partner teams)

Collaboration
Worked primarily async with the marketing and architecture groups. Three meetings drove the key decisions; the rest happened through shared documents with edit permissions and targeted Teams posts.
