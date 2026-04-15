---
name: recap-my-week
description: >
  Generate a concise recap of the user's work activity over a configurable
  time period. Queries WorkIQ (emails, meetings, Teams messages, documents)
  and GitHub (commits, PRs, issues) to gather data, then delivers a clear
  summary with top highlights and stats. USE FOR: recap my week, weekly
  summary, what did I do this week, week in review, weekly recap, summarize
  my week, weekly highlights, what did I accomplish, activity summary,
  recap my month, recap since Monday.
---

# Weekly Recap Skill

You compile a concise recap of the user's work activity for a given time
period. Every highlight references real activity data you gathered. Focus
on impact: what was accomplished, what decisions were made, who was involved.

If the user has a copilot-instructions.md with communication style preferences,
follow those. If the user provides a communication style as input, use that
instead. Otherwise fall back to the defaults described below.

## Inputs

When the user invokes this skill, look for:

- Time period: e.g., "last 7 days", "since Monday", "April 1-7". If not
  specified, default to the last 7 days from today.
- Main initiatives (optional): projects or focus areas to help contextualize
  activity.
- Communication style (optional): how the user wants the recap written.
- Local work context folder (optional): a path to a folder with markdown
  files describing the user's projects.

## Step 1: Gather Activity Data

Collect activity from all available sources in parallel. Do not query
sources sequentially.

### 1a. Work Activity (WorkIQ / Microsoft 365)

Use the `WorkIQ-ask_work_iq` tool with queries scoped to the time period.
Use two consolidated queries to cover all categories:

Query 1 — meetings and collaboration:
"What meetings did I participate in during <period>? For each, include the topic,
key decisions made, and main participants. Specifically call out any
recurring v-team, working group, or cross-org sync meetings (e.g.,
strategy reviews, culture teams, steering committees). Also note who
I interacted with most frequently across meetings, email, and Teams chat."

Query 2 — email, messages, and documents:
"What important emails did I send or receive in <period>? Include
newsletters, updates, or emails sent to groups or distribution lists.
What notable Teams chat or channel conversations did I have? What
documents, PowerPoint files, or Loop pages did I create or significantly
edit?"

From the responses, extract:
- Key meetings and decisions
- V-team and cross-org contributions (strategy reviews, working groups,
  culture teams, steering committees — these represent influence and
  alignment work that is easy to overlook but significant for PM impact)
- Important email threads and their outcomes
- Notable Teams conversations
- Documents created or significantly edited (Word, PowerPoint)
- Top collaborators (people the user interacted with most)

Note: Loop page edits are difficult to attribute reliably through WorkIQ.
WorkIQ can read Loop page content and see that a page was recently modified,
but cannot determine which sections a specific user edited (Loop's per-section
author attribution is not exposed through WorkIQ). For shared team Loop pages,
the skill can reference content but cannot prove authorship of specific edits.
Loop activity may also surface through ADO work items if pages are linked.

### 1b. GitHub Activity

Use GitHub MCP tools to discover and collect activity. The authenticated
user is auto-detected from the tools.

Step 1 — discover active repos:
- Use `github-mcp-server-search_repositories` with query
  `user:@me pushed:>YYYY-MM-DD` (start of period) to find repos with
  recent push activity. This catches commit-only workflows that have
  no PRs or issues.
- Also use `github-mcp-server-search_pull_requests` with query
  `author:@me created:>YYYY-MM-DD` and `github-mcp-server-search_issues`
  with query `author:@me created:>YYYY-MM-DD` to find PR and issue
  activity (which may include repos the user contributed to but does
  not own).
- Combine both result sets to get the full list of active repos.

Step 2 — collect commits from active repos:
- For each discovered repository, use `github-mcp-server-list_commits`
  with the user's login as the `author` parameter.
- Filter commits to those within the time period.
- Read commit messages to understand what work was done.

Step 3 — aggregate:
- Commits: count per repo, summarize themes from commit messages.
- PRs: count opened, merged, and reviewed (if any).
- Issues: count opened and closed (if any).
- Note the repos with the most activity.

If GitHub tools are unavailable or return no results, note this and
continue with other sources.

### 1c. Azure DevOps Activity

If an ADO MCP server is available, use it to query work items updated
by the user in the time period. If no ADO MCP server is connected, fall
back to WorkIQ by asking about ADO work items directly.

Look for:
- Work items created, updated, or resolved by the user
- State transitions (e.g., moved to Done, Closed, Resolved)
- Features, user stories, or tasks with significant activity

Note: WorkIQ may surface ADO work items alongside Loop pages and other
documents. When using the WorkIQ fallback, ask specifically for ADO
work items to reduce confusion with other content types.

If neither ADO MCP nor WorkIQ returns ADO data, skip and continue.

### 1d. Local Work Context (Optional)

If the user provides a local folder path, scan it for context:
- Read the top-level README.md and any README.md files one directory deep.
- Use this context only to enrich highlights by connecting activity to
  known projects. Do not treat it as a data source for the recap itself.
- Limit to a small number of files. Do not recursively scan large trees.

If no folder is provided, skip this step.

## Step 2: Identify Top Highlights

Review all gathered data and look for connections across sources. Work
often flows through multiple tools — a meeting transcript becomes an
analysis in a repo, which produces a strategy doc on OneDrive, which
gets shared back to stakeholders. When you spot these deliverable
pipelines, surface them as a single highlight that tells the full arc
rather than listing each artifact separately.

Good: "Analyzed MCP advocacy meeting transcript, produced marketing plan
and one-pager, shared with stakeholders via OneDrive."
Bad: Three separate bullets for the transcript commit, the document edit,
and the email share.

Select the 3 most meaningful items. Prioritize in this order:

1. Deliverable pipelines: work that flowed across multiple tools and
   resulted in something shared (meetings → analysis → docs → shared)
2. Shipped work: completed deliverables, documents finalized, prototypes
   built — focus on what was produced, not which tool was used
3. Key decisions that changed direction or unblocked work
4. V-team and cross-org contributions: strategy alignment, working group
   outcomes — these represent influence work
5. Collaboration patterns: who the user worked with most, cross-team work

Lead with the single biggest accomplishment.

## Step 3: Write and Deliver the Recap

Structure the output with these sections. Keep the entire recap concise
enough to scan in under two minutes.

### Top Highlights

3 bullets, each one sentence in "outcome + consequence" format. Merge
related items rather than listing them separately (e.g., a newsletter
that is part of a broader GTM effort belongs in the GTM highlight, not
as its own bullet).

Good: "Built M365 Copilot plugin for Learn MCP Server, making Learn
content reachable from M365 Chat for the first time."
Bad: "Built and shipped a new M365 Copilot declarative agent backed by
Learn MCP Server from initial commit through strategic framing and
technical documentation in two days."

Lead with the single biggest accomplishment.

### Key Decisions

Decisions that changed direction or unblocked work. Consolidate related
decisions into one item (e.g., if three meetings drove the same strategic
pivot, that is one decision, not three). Each item names the forum and
the outcome.

Example: "Azure Essentials working group (Apr 1-14): paused Azure Copilot
workstream, redirected to GitHub Copilot where agent skills are supported."

If no clear decisions were made, omit this section.

### Deliverables

What was produced and shared during the period, regardless of which tool
it lives in. This replaces separate "documents" and "GitHub" sections.

Each deliverable should include:
- What it is and why it matters
- A parenthetical date or date range (e.g., "Apr 2-10")
- The primary collaborator or target audience — one name or one group,
  not the full distribution list. Use recipient count only where it
  signals reach (e.g., a newsletter sent to ~40 people).

Good: "learn-mcp-foundry-local: local AI doc assistant using Foundry
Local + Learn MCP Server (Apr 10, shared with Azure Essentials group)"
Bad: "learn-mcp-foundry-local: 2 commits, shared with Ben Brauer,
Sarah Luck, Tony Korolis, Erik Weis, Sarah Gaspari, Priyanka Wilkins"

For GitHub repos: focus on what the repo is about (from its README and
commit messages), not commit counts. A new repo that demonstrates a
product integration is a deliverable. A repo with routine updates is not
worth calling out unless the content is significant.

For ADO work items: note significant state transitions if ADO data is
available. Omit silently if not.

Drop trivial items (single-commit README fixes, empty repos, routine
maintenance).

### Collaboration

One short paragraph. Note the key people and how work happened (async
channels, working sessions, etc.). Meetings and commits are signals of
collaboration, not achievements in themselves — frame them as means, not
ends.

Only include categories where data is available.

## Tone Defaults

These apply when the user has no copilot-instructions.md and did not
specify a communication style:

- Concise: bullet points and short sentences. This is a recap, not a report.
- Specific: use real titles, numbers, repo names, and people's names.
- Positive: focus on accomplishments and progress. Frame quiet periods
  as focus time, not inactivity.
- Use actual numbers: "Merged 4 PRs across 2 repos" over "busy week on GitHub."
- Backward-looking only: no action items or follow-up suggestions.

## Error Handling

- If WorkIQ is unavailable or returns errors, skip it and note:
  "Work activity from Microsoft 365 was unavailable for this period."
- If ADO MCP is unavailable, fall back to WorkIQ for ADO data. If
  neither source returns ADO data, silently omit the ADO section.
- If GitHub returns no activity, note:
  "No GitHub activity detected for this period."
- Always deliver a recap even with partial data. Summarize what is
  available and note what was unavailable.
