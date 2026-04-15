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
- Merged the auth module PR in learn-mcp-server after 3 rounds of review.
- Led the MCP strategy review with 8 participants; agreed to prioritize registry placement.
- Finalized the partner rollout plan document and shared with stakeholders.

By the Numbers: 3 PRs merged, 5 issues closed, 8 meetings, 14 emails sent, 17 commits
