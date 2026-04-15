# Recap My Week — Agent Skill Requirements

## Overview

An agent skill that generates a concise recap of the user's work activity over a configurable time period. Designed to be **portable and reusable** by anyone — not tied to a specific role or user.

Loosely inspired by [recap-my-week](https://github.com/pamelafox/recap-my-week) but scoped differently.

## Design Principles

- **Portable:** The skill is generic. User-specific preferences (communication style, role context, etc.) belong in the user's `copilot-instructions.md`, not in the skill.
- **Auto-discovery:** The skill resolves the authenticated user's identity from GitHub MCP tools and WorkIQ — no username configuration needed.
- **Graceful degradation:** Works with partial data; skips unavailable sources.

## Core Requirements

### Skill Inputs

When invoked, the skill accepts:

- Time period (required if not defaulted): e.g., "last 7 days", "since Monday", "April 1-7". Defaults to last 7 days if not specified.
- Main initiatives (optional): the user can describe their current projects or focus areas to help the skill contextualize activity. If not provided, the skill infers context from the data or from a local work context folder if available.
- Communication style (optional): the user can describe how they want the recap written (e.g., "direct and concise", "detailed narrative"). If not provided, the skill falls back to copilot-instructions.md, then to built-in defaults.

### Execution Flow

The skill follows three steps:

1. Gather activity data from all sources in parallel (WorkIQ, GitHub, and optionally local context). Do not query sources sequentially.
2. Identify top highlights by reviewing all gathered data and selecting the most meaningful items.
3. Write and deliver the recap in the output format below.

### Highlight Prioritization

When selecting the top 3-5 highlights, prioritize:

- Shipped work: merged PRs, completed deliverables, documents finalized
- Key decisions made in meetings or email threads
- Collaboration patterns: who the user worked with most, cross-team interactions
- Major document deliverables (presentations, strategy docs, Loop pages)
- Significant GitHub contributions (new repos, large PRs, issue resolutions)

### Data Sources

#### 1. Work Activity (WorkIQ / Microsoft 365)

Query via `WorkIQ-ask_work_iq` for:

- **Meetings:** meetings attended, key topics, decisions made
- **Email:** important emails sent and received, threads with activity
- **Teams messages:** notable chat and channel conversations
- **Documents:** files created or significantly edited (docs, PowerPoint, Loop pages)
- **Collaboration patterns:** who the user interacted with most across meetings, email, and chat

#### 2. GitHub Activity

Query via GitHub MCP tools (authenticated user auto-detected):

- **Pull Requests:** opened, reviewed, or merged
- **Issues:** filed or resolved
- **Commits:** significant commits across repos
- **Repos:** which repositories had the most activity

#### 3. Local Work Context (Optional)

Users may optionally point the skill to a local folder of markdown/work files (e.g., `~/_projects/workiq`) to provide additional context about their projects and priorities. This helps the skill produce more relevant recaps by understanding what the user is working on.

- Scan for README.md and other markdown files to understand project structure
- Use this context to enrich highlights (e.g., connecting a meeting to a known project)
- This is optional — the skill works without it

> **Background:** The AI agents landscape is evolving quickly. Many users work across multiple surfaces — M365 Copilot (work/web), GitHub Copilot CLI, local files — and increasingly bridge between them (e.g., copying Office content to markdown for CLI-based workflows and colleague sharing). The skill should accommodate this hybrid workflow without assuming any single tool is the canonical source of truth.

### Output Format

#### Top Highlights
- 3–5 most significant accomplishments or activities from the period
- Lead with the single biggest item

#### Work & Collaboration
- Summary of meetings, emails, Teams messages, and documents from WorkIQ
- Call out key meetings, decisions, or collaborations

#### GitHub Activity
- Summary of PRs (opened/merged/reviewed), issues (opened/closed), and commits
- Include specific numbers and repo names

#### By the Numbers
Quick stats:
- Meetings attended
- Emails sent
- PRs opened / merged / reviewed
- Issues opened / closed
- Commits pushed

## Tone & Style

- Driven by the user's copilot-instructions.md: the skill respects whatever communication style the user has configured.
- Defaults (when no user style is set):
  - Concise: Bullet points and short sentences. This is a recap, not a report.
  - Specific: Use real titles, numbers, repo names, and people's names from the data.
  - Positive: Focus on accomplishments and progress. Frame quiet periods as focus time.
  - Use actual numbers: "Merged 4 PRs across 2 repos" beats "busy week on GitHub."
- Backward-looking only: No action items or forward-looking suggestions.

## Error Handling

- If WorkIQ is unavailable or returns errors, skip and note: "Work activity from Microsoft 365 was unavailable for this period."
- If GitHub returns no activity, note: "No GitHub activity detected for this period."
- If LinkedIn (stretch) is unavailable, silently omit the section.
- Always deliver a recap even with partial data. Summarize what's available and note what was unavailable.

## Non-Goals

- No forward-looking action items or follow-ups

## Stretch Goals

- LinkedIn activity: Posts published, engagement stats. Only include if LinkedIn MCP tools are available; skip gracefully if not.
