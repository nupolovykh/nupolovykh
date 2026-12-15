# Development layer: where EmployMe / HandyBackup tasks, plans, phases and decisions should live (GitHub Issues + Projects vs Linear vs others), and how each Claude surface reaches them — state on 15.12.2026

Scope note: sources read on 15.12.2026. Primary sources: docs.github.com (fetched through the docs API), code.claude.com docs, claude.com/docs, support.claude.com, linear.app docs. Pre-downloaded copies used where available (GitHub "About Projects", "Built-in automations", "Iteration fields"; Claude Code memory and best-practices; Linear pricing). Hosts that could not be reached from this sandbox: cli.github.com (DNS blocked; the `gh project` text was checked with local `gh` 2.89.0 instead), github.com pages via curl (reachable only through WebFetch).

## 1. GitHub Issues + Projects: what a solo developer gets for free on private repos (Dec 2026)

### Takeaway
On a free personal account, GitHub now has almost everything Linear has for a dev backlog: Projects (table/board/roadmap, 50 fields, iterations with breaks and bulk rollover, built-in workflows, auto-archive, status updates, charts), and on the issue itself sub-issues, issue types, custom issue fields and (public preview) native issue statuses that move forward automatically from PR activity. None of the pages read states a plan restriction for these features on user-owned repos; the only metered part for private repos is Actions compute ($12/month included ≈ 2,000 standard Linux minutes).

### Cited Findings
**Projects (the board/table layer)**
- A project is "an adaptable table, board, and roadmap that integrates with your issues and pull requests … at the user or organization level"; views can filter, sort, group, show charts, custom fields, templates, status updates, automation. Sync is two-way: changing an assignee in the project changes the issue. — [About Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects)
- Up to 50 fields per project, including built-in metadata (assignee, milestone, labels) and custom fields: date, number, single select, text, iteration. — [About Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects)
- Iteration field: any length, "can include breaks"; three iterations auto-created; filters `@current`, `@previous`, `@next`; roadmap layout uses iterations. Bulk "Move items to…" another iteration exists — "useful for rolling over unfinished work to the next sprint". Rollover is a manual bulk action, not automatic (unlike Linear cycles). — [About iteration fields](https://docs.github.com/en/issues/planning-and-tracking-with-projects/understanding-fields/about-iteration-fields)
- Built-in workflows: two are on by default (item closed → Status Done; PR merged → Status Done); others can set Todo on add, close an issue when its project Status changes, auto-archive items, auto-add items from a repo by filter. — [Using the built-in automations](https://docs.github.com/en/issues/planning-and-tracking-with-projects/automating-your-project/using-the-built-in-automations)
- "Sync with issue status" setting (off by default) links the project Status field to native issue statuses; moving an item can then change the issue's status (and close/reopen it). — [Using the built-in automations](https://docs.github.com/en/issues/planning-and-tracking-with-projects/automating-your-project/using-the-built-in-automations)
- Auto-archive filters: `is:` open/closed/merged/draft/issue/pr, `reason:` completed/reopened/"not planned", `updated:` 14d/3w/1m; enabling it also archives items that already match. A project holds up to 50,000 items including the archive. — [Archiving items automatically](https://docs.github.com/en/issues/planning-and-tracking-with-projects/automating-your-project/archiving-items-automatically)
- Status updates: project-level status ("On track", "At risk"…), start and target dates, Markdown message, full history in the side panel; current status shown in the project header and project lists. — [Sharing project updates](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/sharing-project-updates)
- Project templates are an organization feature (share a pre-configured project inside an org). — [About Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects)

**Issue-level planning (lives in the repo, independent of any project)**
- Sub-issues: up to 100 per parent, up to 8 nesting levels; parent progress visible and groupable in projects. — [Adding sub-issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/adding-sub-issues)
- Issue types now exist for "organization and user-owned repositories": up to 25 types; defaults task, bug, feature (editable). REST endpoints exist at `/user/issue-types`. — [Managing issue types](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/managing-issue-types); [REST: issue types (user)](https://docs.github.com/en/rest/users/issue-types)
- Issue fields: custom structured metadata defined "at the organization or user level and apply across all repositories"; up to 25; types single-select, text, number, date; defaults Priority (Urgent/High/Medium/Low), Effort, Start date, Target date; usable in any project of that owner. — [Managing issue fields](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/managing-issue-fields)
- Issue statuses (public preview): Backlog, Todo, In progress, In review, Done, Not planned, Duplicate, each tied to open/closed state. Automatic changes "only move an issue forward … and never close or reopen it" (exception: In review → In progress when the last ready PR leaves review). Triggers: linking a draft PR → In progress; linking a ready PR → In review; assigning a person → Todo; assigning an agent such as Copilot → In progress. Only PRs in the same repo (or public repos) change status. Workflows with `GITHUB_TOKEN` `issues: write` can set statuses. — [About issue statuses](https://docs.github.com/en/issues/tracking-your-work-with-issues/learning-about-issues/about-issue-statuses)
- REST endpoint `GET /repos/{owner}/{repo}/planning-statuses` lists statuses (public preview). — [REST: planning statuses](https://docs.github.com/en/rest/repos/planning-statuses)

**Costs**
- GitHub Free: $12/month included Actions compute for private repos, 500 MB artifact storage; standard Linux runner $0.006/min (so ≈2,000 min); public repos' standard runners free. — [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
- `gh project` CLI needs the `project` token scope (`gh auth refresh -s project`); it can create fields, add/edit/archive items, list items, link a project to a repo. — [gh project manual](https://cli.github.com/manual/gh_project) (text verified from local `gh` 2.89.0 help, host not reachable)

**Agents on GitHub itself (not Claude-plan related)**
- GitHub's third-party coding agents (Anthropic Claude agent built on the Claude Agent SDK, OpenAI Codex) can be assigned an issue; they run on a GitHub Copilot subscription (Pro, Pro+, Max, Business, Enterprise must enable them); public preview. — [About third-party coding agents](https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-third-party-coding-agents); [Agent HQ announcement](https://github.blog/news-insights/company-news/welcome-home-agents/)

### Inferences
- The issue itself (type + fields + milestone + sub-issues + native status) can now carry everything a solo dev needs; a Project becomes an optional view (board, iterations, roadmap, status updates) on top. This matters for Claude access (see section 2): issue data is REST-reachable everywhere, Project data is GraphQL-only.
- GitHub's native self-cleaning works for a solo dev: closed issues → Done → auto-archive after N days; nothing requires "bounded projects" the way Linear's auto-close does.
- Milestone = phase (due date, % complete per repo); sub-issues = breakdown of a phase item; iteration = week plan. Milestones are per repo, so a cross-repo week view needs a user-level Project.
- The free tier is enough; no GitHub plan purchase is needed. Actions minutes only matter if Claude Code GitHub Actions or heavy CI run on private repos.

### Gaps
- Whether "Insights" historical charts on a personal account's private project are free was not verified.
- Whether issue status can be set via REST (PATCH on an issue) was not confirmed — only the list endpoint and "apps and workflows can choose statuses" were seen.
- GitHub Mobile support for Projects views/fields was not checked.

## 2. Claude ↔ GitHub integrations now, and which plan each needs

### Takeaway
On Claude Pro, every surface that runs Claude Code reaches GitHub issues and PRs: local CLI via `gh` (full, including Projects), cloud sessions via built-in GitHub tools and REST `gh api` (but NOT Projects v2 and NOT `gh issue`/`gh pr`, because the cloud GitHub proxy blocks GraphQL), cloud scheduled tasks with GitHub issue/PR triggers, and Claude Code GitHub Actions with a subscription token. claude.ai chat's built-in GitHub integration reads repository files only — no issues, PRs or projects; GitHub's remote MCP server can be added as a custom connector on Pro to fill that gap. Code Review, PR Steward and Claude Approvals (Claude Ship) are Team/Enterprise only.

### Cited Findings
**Local Claude Code CLI**
- Anthropic recommends the CLI route for trackers: "With `gh` installed and signed in … Claude will open pull requests and read review comments without any explanation from you"; MCP for systems without a CLI; connected MCP servers cost context even when unused. — [Best practices](https://code.claude.com/docs/en/best-practices)
- `/ship` (CLI, local clone) opens a PR, reviews it with `/code-review`, then "watches" it, fixing failing checks, conflicts and review comments; `/steward` skips the review. Runs in your session and counts against your usage (no Team requirement stated; Claude Ship org agents are separate). — [/ship and /steward](https://code.claude.com/docs/en/ship-command)
- GitHub's remote MCP server can be added to the CLI with a fine-grained PAT (`claude mcp add --transport http github https://api.githubcopilot.com/mcp/ …`). — [Claude Code MCP](https://code.claude.com/docs/en/mcp)

**Claude Code on the web / cloud sessions (Pro included)**
- Cloud sessions are available on Pro, Max, Ultra, Team, Enterprise; they count against the plan's usage limits, no separate VM charge. — [Feature availability](https://code.claude.com/docs/en/feature-availability); [Use Claude Code in the cloud](https://code.claude.com/docs/en/claude-code-on-the-web)
- GitHub connection: Claude GitHub App (private repos it is installed on; needed for Auto-fix and for Projects threads) or `/web-setup` (sends local `gh` token). Credentials stay on Anthropic servers; a GitHub proxy injects them. — [Use Claude Code in the cloud](https://code.claude.com/docs/en/claude-code-on-the-web)
- "Cloud sessions include built-in GitHub tools that let Claude read issues, list pull requests, fetch diffs, and post comments without any setup." `gh` is pre-installed; REST `gh api` works for attached repos. — [Configure cloud environments](https://code.claude.com/docs/en/cloud-environments)
- Critical limit: the proxy "rejects requests to GitHub's GraphQL endpoint"; "`gh` subcommands that use GraphQL, such as `gh pr` and `gh issue`, get the same 403", even with your own `GH_TOKEN`; "Claude can't reach GitHub APIs that exist only in GraphQL, such as Projects v2, through the proxy." The proxy also serves only repositories attached to the session. — [Configure cloud environments › GitHub proxy](https://code.claude.com/docs/en/cloud-environments)
- Auto-fix PRs: needs the Claude GitHub App; turn on from the session, `/autofix-pr` in the terminal, or by asking in the mobile app; Claude reacts to CI failures and review comments (not to merge conflicts). — [Use Claude Code in the cloud › Auto-fix](https://code.claude.com/docs/en/claude-code-on-the-web)
- Cloud sessions get MCP tools from claude.ai account connectors (e.g. Linear), and account-enabled skills and plugins; repo `CLAUDE.md`, `.claude/rules/` (non-path) and repo skills load; repo `.mcp.json` and `.claude/settings.json` hooks do not load in Projects threads. — [Claude Code Projects](https://code.claude.com/docs/en/claude-projects)

**Cloud scheduled tasks (formerly routines)**
- Pro included; research preview. Triggers: schedule, API POST, or GitHub events — Pull request, Release, and Issue (opened, edited, closed, labeled, assigned…). Runs are full cloud sessions with chosen connectors; actions appear as you on GitHub/Linear/Slack. Limits: 100 scheduled runs/hour per account; GitHub webhook events capped per task and per account per hour (excess dropped). — [Automate work with scheduled tasks](https://code.claude.com/docs/en/routines)

**Claude Code Projects (cloud coordinator; new project experience)**
- Public beta on Pro/Max/Ultra/Team/Enterprise; on Pro "rolling out gradually … join the waitlist". One conversation that starts parallel cloud threads with shared instructions (≤16,000 chars) and project memory (MEMORY.md + files: "requirements, decisions, and pitfalls"). Needs the Claude GitHub App on each repo. Not available in the terminal CLI. "You reach your usage limits sooner with a project than with a single session, especially on a Pro plan." — [Let Claude coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects)

**Claude Code GitHub Actions (@claude)**
- `anthropics/claude-code-action`: `@claude` in issue/PR comments (interactive) or a `prompt` on any GitHub event (automation); can turn issues into PRs; setup via `/install-github-app`. Auth either `ANTHROPIC_API_KEY` or `CLAUDE_CODE_OAUTH_TOKEN` ("available on Pro, Max, Ultra, Team, and Enterprise plans", made with `claude setup-token`). Costs: GitHub Actions minutes + tokens (subscription usage when using the OAuth token). — [Claude Code GitHub Actions](https://code.claude.com/docs/en/github-actions)

**Claude Ship (Anthropic GitHub agents)**
- Code Review, PR Steward, Claude Approvals: Team and Enterprise only (✗ on Pro/Max/Ultra). Locally, `/ship` gives review + fixes on your own PRs. — [Claude Ship](https://code.claude.com/docs/en/claude-ship); [Feature availability](https://code.claude.com/docs/en/feature-availability)

**claude.ai chat / classic projects**
- The GitHub integration adds a repo to a chat or files/folders to a (private) project's knowledge; "Claude reads file names and contents only: it doesn't see commit history, pull requests, or issues." Available on every plan; project content updates only with "Sync now". — [GitHub integration (claude.com docs)](https://claude.com/docs/connectors/github); [Using the GitHub integration (support, updated ~01.12.2026)](https://support.claude.com/en/articles/10167454-using-the-github-integration)
- GitHub's remote MCP server can be added to claude.ai as a custom connector; with the base URL `https://api.githubcopilot.com/mcp/` "you don't register an OAuth client" (Anthropic's registered client is used); toolset or read-only URLs need your own GitHub App; read-only mode via header `X-MCP-Readonly: true`. Custom connectors by URL: Free (one), Pro, Max, Ultra, Team, Enterprise. — [Add an unlisted connector](https://claude.com/docs/connectors/custom/add-unlisted)
- github-mcp-server toolsets include `issues` (incl. sub-issues, issue types, issue fields), `pull_requests`, `projects`; default set is "context, repos, issues, pull_requests, users" — `projects` is not default. — [github/github-mcp-server README](https://github.com/github/github-mcp-server)
- A GitHub App "tied to the official remote MCP connector for Github", listed under the anthropics account, exists for Claude products such as Cowork. — [Claude GitHub MCP connector app](https://github.com/apps/claude-github-mcp-connector)

### Inferences
- Design rule that follows from the GraphQL block: keep the source of truth on the issue (type, fields, milestone, sub-issues, status), not only in Project-only fields (iteration, project Status). Then CLI, cloud sessions, scheduled tasks, Actions and the GitHub MCP connector all see the same data; the Project board is just a view Nikita uses in the browser and that the local CLI can edit.
- On Pro, the cheapest native "issue → PR" automation is a cloud scheduled task with a GitHub Issue trigger (e.g. label `claude`), which uses subscription usage and no Actions minutes; Claude Code GitHub Actions does the same inside GitHub but also burns the $12 Actions allowance on private repos. Both are optional; the core loop is CLI `gh` + `/ship`.
- Upgrading to Team only for Code Review is not justified for a solo budget-sensitive dev; `/code-review` and `/ship` locally cover the solo case.
- Claude Code Projects (cloud) is a possible future "EmployMe coordinator", but it is waitlisted on Pro, drains Pro limits faster, and keeps its memory outside the repo; the earlier research already advised against the new project experience.

### Gaps
- Whether the GitHub remote MCP connector on claude.ai works in scheduled claude.ai chat tasks and on the phone app was not tested.
- Whether the remote GitHub MCP connector can enable the `projects` toolset without registering an own GitHub App is not documented (the Claude doc says toolset URLs need one).
- Exact per-hour cap numbers for GitHub-triggered scheduled tasks are not stated.

## 3. Linear for development: GitHub integration, pitfalls, Linear Code agent, Linear Review agent

### Takeaway
Linear's GitHub integration (free) links PRs/commits to issues by branch name, PR title or magic words and moves issue statuses per team on PR events; two-way GitHub Issues sync works for one repo per team and only for new issues. Linear's own coding agent and review agent are paid in Linear AI credits and cannot run on a Claude Pro subscription, so for a Claude Code user they duplicate what Pro already includes. On Linear Free the 250-issue cap and 2 teams make Linear a poor home for a growing dev backlog.

### Cited Findings
- Linear Free: unlimited members, 2 teams, 250 issues, Agent platform, Linear Agent, Automations (usage-based), MCP access, integrations, documents; Review agent "Not included" on Free (usage-based from Basic); cloud coding agent usage-based on all plans; Basic $10/user/month for unlimited issues. — [Linear pricing](https://linear.app/pricing)
- PR linking: issue ID in branch name ("Copy git branch name", Cmd/Ctrl+Shift+.), issue ID in PR title, or magic words in PR description/title. Closing words (fixes, closes, resolves, completes, implements…) apply the "On PR or commit merge" status; non-closing words (ref, part of, contributes to, towards) move earlier statuses but not the merge status; "relates to" links only. `Ignore ENG-123` prevents linking. `ENG-NEW` in a PR description creates an issue. Commit magic words: In Progress on push, Done when the commit reaches the default branch. — [Linear GitHub docs](https://linear.app/docs/github)
- Status automation is a team setting ("Team settings > Issues > Rules > Pull request and commit automations"), per event: drafted, opened, review requested, ready for merge, merged; default: In Progress on open, Done on merge. "Ready for merge" depends on GitHub reporting a stable/mergeable state; without branch protection rules a PR is always mergeable, so the review state is skipped. — [Linear GitHub docs](https://linear.app/docs/github)
- "Automatic PR Cancellation": cancelling an issue (or marking duplicate) closes open GitHub PRs linked with Closes/Contributes; completing an issue and automated cancellations do not close PRs. — [Linear GitHub docs](https://linear.app/docs/github)
- "Automatically link or create issues on merge": AI-matched existing issues get a contributing (non-closing) link; unlinked PRs can create issues on merge. — [Linear GitHub docs](https://linear.app/docs/github)
- GitHub Issues Sync: one-way (GitHub → Linear) or two-way, "only one repo can be configured for two-way sync at a time" per team; syncs title, description, status, assignee, labels, sub-issues, comments (only in the synced thread), priority; "custom statuses set at the GitHub Project level do not sync"; only newly created issues sync (historical needs the GitHub → Linear importer). — [Linear GitHub docs](https://linear.app/docs/github)
- Starting work: moving an issue to started when copying the branch name or opening it in a coding tool; "Issues that have already started, and closed issues, are not moved." "Terminal-based tools require the Linear desktop app on a supported platform" (to open an issue in Claude Code). — [Coding settings](https://linear.app/docs/code-and-reviews)
- Linear desktop app: "Available for macOS, Windows, iOS, and Android" (no Linux). — [Download Linear](https://linear.app/download)
- Linear Code (cloud coding agent): "available on all plans and requires AI credits"; BYOK possible, but Claude billing requires linking a Claude (API) organization "billed directly by Anthropic" with Owner/Admin/Billing role; sandbox runtime still uses Linear credits. Supports repo skills in `.claude/skills`. — [Linear cloud coding agent](https://linear.app/docs/linear-cloud-coding-agent)
- Linear Review agent: reviews PRs using codebase plus "product expectations, past decisions"; private repos only; priced per review in AI credits: Standard $0.98, Deep (default) $2.60. — [Linear Review Agent](https://linear.app/docs/review-agent). Plan availability conflicts: pricing page says usage-based from Basic — [Linear pricing](https://linear.app/pricing); Reviews doc says "Linear Review is available on Business and Enterprise plans" — [Reviews](https://linear.app/docs/reviews)
- Agent guidance (team conventions such as which repo to use, how to reference issues in commits) is given to agents installed in Linear. — [Agents in Linear](https://linear.app/docs/agents-in-linear)
- Linear Reviews shows "on behalf of" attribution for agents including Claude Code. — [Reviews](https://linear.app/docs/reviews)

### Inferences
- For a Claude Code user on Pro, Linear Code and Linear Review are redundant and cost extra (credits or API billing); Claude Code cloud sessions, auto-fix and local `/code-review` / `/ship` are already in Pro.
- "Open issue in Claude Code" from Linear does not work on Arch Linux (desktop app needed, no Linux build); the workflow would be copy-branch-name + paste, which GitHub issues give natively (`gh issue develop` / branch from issue).
- Keeping dev in Linear means two status systems (Linear status + GitHub PR state) bridged by an integration whose automation is per team; with Job Search custom statuses in the same team (context.md), dev automation and job-search statuses collide. Moving dev to GitHub removes that coupling and frees the 250-issue budget (EmployMe alone holds 81 issues per context.md).
- Two-way GitHub Issues Sync would double-count dev issues against the 250 cap and add a sync layer to maintain — it fits a team that lives in Linear, not a solo dev moving out of it.

### Gaps
- The specific pitfall "Linear automation reopens cancelled issues" was not found in Linear docs; docs only describe cancel → close linked PRs, and closed issues not being moved by branch-copy/open-in-tool. What a later PR merge does to a Canceled issue is undocumented (a search found nothing either: [search results incl. Linear GitHub page](https://linear.app/integrations/github)).
- No native Linear → GitHub migration tool was found (importer is GitHub → Linear); moving EmployMe's 40 open issues would need a script or Claude via Linear MCP + `gh`.

## 4. Where architecture decision records and plans should live for a Claude Code project

### Takeaway
Anthropic's docs put decisions Claude can't infer from code into short, always-loaded `CLAUDE.md` (under 200 lines) or path-scoped `.claude/rules/`, procedures into skills, and specs into files like `SPEC.md`; auto memory is machine-local and does not reach cloud sessions. The only store that every Claude surface can read (CLI, cloud sessions, scheduled tasks, Actions, claude.ai GitHub integration, Linear Code) is files in the repo — so ADRs belong in the repo (e.g. `docs/adr/`), with one-line pointers in `CLAUDE.md`, not in Linear documents, a GitHub wiki or auto memory.

### Cited Findings
- Project `CLAUDE.md` holds "build and test commands, coding standards, architectural decisions, naming conventions, and common workflows", shared via version control. Target "under 200 lines per CLAUDE.md file"; "Imports … don't reduce its context cost". Multi-step procedures or rules for one part of the code → skills or path-scoped rules. — [How Claude remembers your project](https://code.claude.com/docs/en/memory)
- Best practices: CLAUDE.md should only hold what Claude can't work out from code, including "Decisions that aren't in the repo: which error helper the team settled on, how deploys work…" and anything corrected twice; `/doctor prompt-audit` finds stale/conflicting instructions. — [Best practices](https://code.claude.com/docs/en/best-practices)
- Spec workflow: "Interview me until you could write the spec, then write it to SPEC.md"; start a fresh session to build from it; review the diff "against SPEC.md". — [Best practices](https://code.claude.com/docs/en/best-practices)
- `.claude/rules/*.md` load at launch (no `paths`) or when matching files are read (`paths:` frontmatter); skills load only when invoked or relevant. — [How Claude remembers your project](https://code.claude.com/docs/en/memory)
- Auto memory note types include `project`: "ongoing work, deadlines, and decisions that Claude can't derive from the code or git history" and `reference`: "where to find information outside the project, such as an issue tracker". "Auto memory is machine-local … Files are not shared across machines or cloud environments." — [How Claude remembers your project](https://code.claude.com/docs/en/memory)
- Claude Code Projects keep project memory (requirements, decisions, pitfalls) separate from repo `CLAUDE.md`: "put instructions about a repository in its CLAUDE.md and notes about the project in project memory." — [Claude Code Projects](https://code.claude.com/docs/en/claude-projects)
- Anthropic context engineering: "structured note-taking" — agent writes notes persisted outside the context window (e.g. "a NOTES.md file") to track progress across complex tasks. — [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- claude.ai chat/projects see repo files only (no issues/PRs), via the GitHub integration. — [GitHub integration](https://claude.com/docs/connectors/github)
- Linear Code loads repo skills from `.claude/skills`; Linear Review checks against "past decisions" in Linear (paid). — [Linear cloud coding agent](https://linear.app/docs/linear-cloud-coding-agent); [Linear Review Agent](https://linear.app/docs/review-agent)

### Inferences
- Recommended layout per repo (EmployMe, HandyBackup):
  - `CLAUDE.md` (≤200 lines): commands, conventions, gotchas, plus a 5–10 line "Decisions" list, each line = decision + link to its ADR file (plain path in backticks, not `@import`, so ADRs don't load every session).
  - `docs/adr/NNNN-title.md`: one decision per file (context, decision, consequences, status: accepted/superseded). The installed engineering plugin already has an ADR skill (`engineering:architecture`, seen in this session's skill list), which can write them.
  - `docs/specs/<feature>.md` (or `SPEC.md` per feature branch): the plan Claude builds from; the GitHub issue links to it; the PR closes the issue.
  - `.claude/rules/` with `paths:` for area-specific rules (already used per context.md).
- Plans/phases go to GitHub (milestone = phase, issues = work, sub-issues = breakdown); decisions go to repo files; neither goes to auto memory (machine-local, invisible to cloud sessions) or to Linear documents (invisible to Actions and to claude.ai's GitHub integration; readable only through the Linear connector).
- GitHub wiki is a poor fit: it is a separate git repository, so it is not in the session's clone (inference from GitHub's wiki model; not verified in this research).

### Gaps
- No Anthropic page found that explicitly says "put ADRs in docs/adr"; the recommendation is assembled from the memory, best-practices and Projects docs.
- GitHub wiki cloning behaviour in cloud sessions not verified.

## 5. Can a claude.ai project (web chat, phone) answer "what should I do today" from GitHub issues/projects? Workarounds

### Takeaway
Not with the built-in GitHub integration: it syncs file contents only. Native options, cheapest first: (a) add GitHub's remote MCP server as a custom connector on claude.ai (allowed on Pro) so chats and scheduled chat tasks can read issues and PRs; (b) keep Linear (already connected) as the cross-area daily layer and put only one weekly pointer to the GitHub milestone there; (c) run a Claude Code cloud scheduled task (Pro) that reads GitHub issues with built-in tools and posts a digest to Linear or Slack; (d) start a Claude Code cloud session from the phone app, which can read issues natively.

### Cited Findings
- claude.ai GitHub integration: "Claude reads file names and contents only: it doesn't see commit history, pull requests, or issues." — [GitHub integration](https://claude.com/docs/connectors/github); same in [support FAQ](https://support.claude.com/en/articles/10167454-using-the-github-integration) ("We do not retrieve commit history, PRs, or other metadata").
- Custom connectors by URL on Pro; GitHub remote MCP base URL uses Anthropic's registered OAuth client; read-only header available. — [Add an unlisted connector](https://claude.com/docs/connectors/custom/add-unlisted)
- github-mcp-server default toolsets include issues and pull_requests; projects is a separate toolset. — [github/github-mcp-server](https://github.com/github/github-mcp-server)
- Cloud scheduled tasks on Pro can run on a schedule with repositories and connectors; examples include "Backlog maintenance … posts a summary to Slack". — [Automate work with scheduled tasks](https://code.claude.com/docs/en/routines)
- Cloud sessions can be started and steered from the Claude mobile app; built-in GitHub tools read issues. — [Use Claude Code in the cloud](https://code.claude.com/docs/en/claude-code-on-the-web); [Configure cloud environments](https://code.claude.com/docs/en/cloud-environments)
- Connected MCP servers add their tools and instructions to context even when unused — turn off unneeded ones. — [Best practices](https://code.claude.com/docs/en/best-practices)

### Inferences
- Simplest robust design for Nikita: the Daily skill reads Linear (life areas) + GitHub issues assigned to him in the current milestone (via the GitHub MCP connector, read-only header) — one call each, no sync between the two trackers. If the connector misbehaves in scheduled chat tasks, fall back to (b): the week issue in Linear carries one line "Dev: milestone X in EmployMe, link".
- Do not mirror GitHub issues into Linear (two-way sync) just for the daily view: it reintroduces two sources of truth and eats the 250-issue cap.

### Gaps
- Not tested: GitHub MCP connector inside claude.ai scheduled tasks and the Android app; whether `projects` toolset reads iteration fields through the default connector URL.

## 6. Comparison and recommendation: where development tasks, plans, phases and decisions should live

### Takeaway
Move EmployMe and HandyBackup development to GitHub Issues in each repo (issue types, issue fields, milestones as phases, sub-issues, native statuses, auto-archive), with an optional user-level GitHub Project for a cross-repo board/iteration view; keep decisions and specs as files in the repo with pointers in `CLAUDE.md`; keep Linear for non-dev life areas and the daily/weekly frame. This matches the existing decision «working information lives on GitHub first, then Linear» and is the only layout every Claude surface on Pro reaches natively.

### Cited Findings
- Decision already logged (EM-144): «working information lives on GitHub first, then Linear»; Linear Free: 250 non-archived issues, 2 teams; EmployMe project holds 81 issues, 40 open, 29 of them an old phase plan. — context file (Nikita's Linear, condensed in research inputs; no public URL)
- Facts for the comparison are cited in sections 1–5: GitHub planning features ([About Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects), [issue statuses](https://docs.github.com/en/issues/tracking-your-work-with-issues/learning-about-issues/about-issue-statuses), [issue fields](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/managing-issue-fields)); cloud GraphQL block ([cloud environments](https://code.claude.com/docs/en/cloud-environments)); Linear limits and agents ([pricing](https://linear.app/pricing), [Linear Code](https://linear.app/docs/linear-cloud-coding-agent)); claude.ai GitHub integration ([GitHub integration](https://claude.com/docs/connectors/github)).
- Other markdown-in-repo option: Backlog.md — MIT, each task a Markdown file in the repo, terminal Kanban and web UI, MCP server for Claude Code (`claude mcp add backlog …`). — [Backlog.md README](https://github.com/MrLesk/Backlog.md)

### Inferences
**Comparison (solo dev, Claude Pro, Linux, budget-sensitive)**

| Criterion | GitHub Issues (+ optional Project) | Linear Free | Markdown in repo (TODO/Backlog.md) |
|---|---|---|---|
| Cost / caps | Free; 50,000 items/project; Actions $12/mo compute on private repos | 250 issues, 2 teams; agents cost credits | Free |
| Link to code | Native: PR closes issue, statuses move from PR state, branch from issue | Integration: magic words, per-team automation | Manual, in commits |
| Self-cleaning | Closed → Done → auto-archive filter | Auto-close needs bounded projects | Manual |
| Claude CLI | `gh` full incl. Projects (`project` scope) | Linear MCP | Native files |
| Claude cloud sessions / scheduled tasks | Issues/PRs via built-in tools + REST; Projects v2 blocked | Linear connector works | Native files |
| GitHub Actions `@claude` | Native | Not applicable | Native files |
| claude.ai chat / phone | Needs GitHub MCP custom connector | Linear connector (already used) | Files via GitHub integration (manual Sync) |
| Linux | Web + `gh` | Web only (no desktop app; no "open in Claude Code") | Any |
| Cross-area life view | No (dev only) | Yes (already the frame) | No |

**Recommended split**
1. GitHub = development source of truth for both repos: one issue per closable piece of work; issue types (task/bug/feature), issue fields (Priority, Target date), milestone per phase with a due date, sub-issues for breakdown; native issue statuses on; PRs with `Closes #N`; auto-archive closed items after 2–4 weeks if a Project is used.
2. Optional single user-level Project "Dev" spanning EmployMe + HandyBackup: board by Status (sync with issue status on), weekly iteration field (manual "Move items to…" for rollover), one status update per week. Treat it as a view; never keep information only in Project fields, because cloud sessions cannot read them.
3. Repo files = plans and decisions: `docs/specs/*.md` (the plan Claude builds from), `docs/adr/NNNN-*.md` (decisions), `CLAUDE.md` ≤200 lines with pointers, `.claude/rules/` with `paths:`.
4. Linear = life areas only (Self, Job Search, later others) plus the weekly frame; the week issue/cycle holds one pointer line to the current GitHub milestone, not copies of dev issues. Archive or close the 29 old phase-plan issues and the 9 GitHub-audit items in Linear after moving still-relevant ones to GitHub (needs a script/Claude via Linear MCP + `gh`; no native Linear → GitHub tool found).
5. Claude wiring on Pro: CLI `gh` (add `project` scope) + `/ship`; cloud sessions with the Claude GitHub App installed on both repos (Auto-fix); optionally a cloud scheduled task with a GitHub Issue trigger on label `claude`; optionally GitHub MCP custom connector (read-only) on claude.ai for the Daily skill. Skip: Claude Team (Code Review), Linear Code, Linear Review, Linear GitHub two-way sync, Claude Code GitHub Actions until Actions minutes are known to be spare.
6. Markdown-only trackers (Backlog.md, TODO.md) are viable for one repo but give no cross-repo view, no PR auto-status and no phone access beyond file reads; GitHub Issues gives the same "lives next to the code" property with native automation, so they are not recommended as the main layer.

**Risks**
- GitHub issue statuses, issue fields and third-party agents are public preview; behaviour may change.
- If Nikita later wants one place for everything (dev + life), GitHub is not that place; the cross-area view stays in Linear (or whatever EM-106 chooses), fed by one pointer per week.

### Gaps
- Real-world reliability of the GitHub MCP custom connector in claude.ai (auth expiry, tool count/context cost) not tested.
- Whether GitHub Projects' issue-status sync covers projects that span two repos of the same personal account was not tested (docs say the project must be owned by the same account as the repo, which holds here).
