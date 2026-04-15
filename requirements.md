# Recap My Week -- Agent Skill Requirements

## Overview

An agent skill that generates a concise recap of the user's work activity over a configurable time period. Designed to be portable and reusable by anyone -- not tied to a specific role or user.

Loosely inspired by [recap-my-week](https://github.com/pamelafox/recap-my-week) but scoped differently.

## Design Principles

- Portable: The skill is generic. User-specific preferences (communication style, role context, etc.) belong in the user's copilot-instructions.md, not in the skill.
- Auto-discovery: The skill resolves the authenticated user's identity from GitHub MCP tools and WorkIQ -- no username configuration needed.
- Graceful degradation: Works with partial data; skips unavailable sources.

## Core Requirements

### Skill Inputs

When invoked, the skill accepts:

- Time period (required if not defaulted): e.g., "last 7 days", "since Monday", "April 1-7". Defaults to last 7 days if not specified.
- Main initiatives (optional): projects or focus areas to help contextualize activity. If not provided, the skill infers context from the data or from a local work context folder if available.
- Communication style (optional): how the user wants the recap written. If not provided, the skill falls back to copilot-instructions.md, then to built-in defaults.

### Execution Flow

The skill follows three steps:

1. Gather activity data from all sources in parallel (WorkIQ, GitHub, ADO, and optionally local context). Do not query sources sequentially.
2. Identify top highlights by reviewing all gathered data, detecting cross-source deliverable pipelines, and selecting the 3 most meaningful items.
3. Write and deliver the recap in the output format below.

### Highlight Prioritization

When selecting the top 3 highlights, prioritize:

1. Deliverable pipelines: work that flowed across multiple tools and resulted in something shared (meetings to analysis to docs to shared)
2. Shipped work: completed deliverables, documents finalized, prototypes built -- focus on what was produced, not which tool was used
3. Key decisions that changed direction or unblocked work
4. V-team and cross-org contributions: strategy alignment, working group outcomes -- these represent influence work
5. Collaboration patterns: who the user worked with most, cross-team work

### Data Sources

#### 1. Work Activity (WorkIQ / Microsoft 365)

Query via WorkIQ-ask_work_iq for:

- Meetings: topics, key decisions, participants. Specifically call out v-team, working group, or cross-org sync meetings.
- Email: important emails sent and received, including newsletters and group updates.
- Teams messages: notable chat and channel conversations.
- Documents: files created or significantly edited (Word, PowerPoint, Loop pages).
- Collaboration patterns: who the user interacted with most across meetings, email, and chat.

Note: Loop page edits are difficult to attribute reliably through WorkIQ. The skill can reference Loop content but cannot prove authorship of specific edits.

#### 2. GitHub Activity

Query via GitHub MCP tools (authenticated user auto-detected):

- Discover active repos via search_repositories (pushed) and search_pull_requests/search_issues (authored).
- Collect commits per repo, read commit messages to understand what work was done.
- Focus on what repos are about (from READMEs and commit messages), not commit counts.

#### 3. Azure DevOps Activity

If an ADO MCP server is available, query work items updated by the user. If not, fall back to WorkIQ. If neither returns ADO data, omit silently.

#### 4. Local Work Context (Optional)

Users may optionally point the skill to a local folder of markdown files to provide additional context about their projects. Scan top-level and one-deep READMEs only. Use for enrichment, not as a data source.

### Output Format

#### Top Highlights
- 3 bullets in "outcome + consequence" format
- Merge related items rather than listing separately
- Lead with the single biggest accomplishment

#### Key Decisions
- Decisions that changed direction or unblocked work
- Consolidate related decisions into one item
- Each item names the forum and the outcome
- Omit if no clear decisions were made

#### Deliverables
- What was produced and shared, regardless of which tool it lives in
- Each item includes: what it is, parenthetical date, primary collaborator or target audience
- GitHub repos described by purpose (from README), not commit counts
- Drop trivial items (empty repos, routine maintenance)

#### Collaboration
- One short paragraph
- Key people and how work happened (async channels, working sessions)
- Meetings and commits are signals, not achievements

## Tone and Style

- Driven by the user's copilot-instructions.md: the skill respects whatever communication style the user has configured.
- Defaults (when no user style is set):
  - Concise: bullet points and short sentences. This is a recap, not a report.
  - Specific: use real titles, repo names, and people's names from the data.
  - Positive: focus on accomplishments and progress. Frame quiet periods as focus time.
  - Use actual numbers where meaningful, with context.
- Backward-looking only: no action items or forward-looking suggestions.

## Error Handling

- If WorkIQ is unavailable or returns errors, skip and note: "Work activity from Microsoft 365 was unavailable for this period."
- If ADO MCP is unavailable, fall back to WorkIQ. If neither returns data, omit silently.
- If GitHub returns no activity, note: "No GitHub activity detected for this period."
- Always deliver a recap even with partial data.

## Non-Goals

- No forward-looking action items or follow-ups
- No LinkedIn integration (stretch goal, not implemented)
