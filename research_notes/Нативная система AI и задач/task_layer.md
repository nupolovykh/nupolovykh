# Task/work layer for a solo, Claude-driven system: Linear vs every realistic alternative (state 15.12.2026)

Scope: which tool should hold the shared task state that every Claude project (claude.ai Pro projects, scheduled tasks, Claude Code on Arch Linux, Claude app on Android) can read and write. Person: solo junior dev, budget-sensitive, Linux desktop + Pixel. Current setup and its problems: `/tmp/claude-0/s/531353746249/scratchpad/research/inputs/context.md`.

Method note: claude.com connector pages and linear.app, github.com, anthropic.com, support.claude.com were reachable. **notion.com, developers.notion.com and dirjournal.com were blocked by the session proxy**, so Notion facts come from the claude.com listing plus search-result summaries of Notion's docs. Items marked "(search summary)" were not fetched page-by-page. Items marked "(observed in this session)" come from the tool lists that the Linear and claude-artifacts connectors exposed to this Claude Code session on 15.12.2026.

---

## Q1. Which task/project tools have an official claude.ai connector (remote MCP) and/or an official MCP server usable from Claude Code?

### Takeaway
Almost every mainstream tracker now has a **vendor-built remote MCP server** that works in both claude.ai (Customize → Connectors) and Claude Code (`claude mcp add --transport http …`). The directory is large (~1,305 connectors on 15.12.2026). The ones verified in the claude.com directory are Linear, Notion, Asana, Atlassian (Jira/Confluence), monday.com, ClickUp, Todoist, Trello, Airtable, and a new personal-planner connector, Taskaid. TickTick, Plane, GitHub and Basecamp have official servers, but their place in the directory was not confirmed. Google Tasks, Microsoft To Do/Planner and Things have **no official connector**. Height no longer exists.

### Cited Findings
- The claude.com connectors directory showed "1,305" connectors on 15.12.2026, with an "Anthropic verified" badge and categories including Productivity and Developer tools. Verified task/PM entries visible on the first page: Linear, Notion, Asana, Atlassian, monday.com, Taskaid. — [claude.com/connectors](https://claude.com/connectors)
- **Linear**: official hosted remote MCP at `https://mcp.linear.app/mcp`, plus a read-only endpoint `/mcp/readonly`. On Free/Pro you add it from Claude settings → Connectors. Claude Code: `claude mcp add --transport http linear-server https://mcp.linear.app/mcp`. — [linear.app/docs/mcp](https://linear.app/docs/mcp.md)
- **Notion**: made by Notion, verified, `https://mcp.notion.com/mcp`, added November 2025, "Show all 69 tools". — [claude.com/connectors/notion](https://claude.com/connectors/notion)
- **Asana**: made by Asana, verified, `https://mcp.asana.com/v2/mcp`, 15 tools, added November 2025. — [claude.com/connectors/asana](https://claude.com/connectors/asana)
- **Atlassian**: verified. "Searches and edits Jira, Confluence, Bitbucket, and Loom, respecting existing Atlassian permissions." — [claude.com/connectors](https://claude.com/connectors)
- **monday.com**: verified. Covers boards, tasks, portfolios and dependencies. — [claude.com/connectors](https://claude.com/connectors)
- **ClickUp**: "Made by ClickUp", verified, `https://mcp.clickup.com/mcp`, 35 tools, added January 2026. — [claude.com/connectors/clickup](https://claude.com/connectors/clickup)
- **Todoist**: built by Doist, verified, `ai.todoist.net/mcp`, 27 tools, source code at Doist/todoist-ai. — [claude.com/connectors/todoist](https://claude.com/connectors/todoist). Claude Code install: `/plugin install todoist@doist` or `claude mcp add --transport http todoist https://ai.todoist.net/mcp`. — [github.com/Doist/todoist-ai](https://github.com/Doist/todoist-ai)
- **Trello**: "Made by Trello" (its links point to Atlassian domains), verified, `https://mcp.trello.com/v1`, 15 tools, added July 2026. — [claude.com/connectors/trello](https://claude.com/connectors/trello)
- **Airtable**: verified, `https://mcp.airtable.com/mcp`, added February 2026. — [claude.com/connectors/airtable](https://claude.com/connectors/airtable)
- **Taskaid** (new): by Satria (satria.ai), verified, `https://taskaid.ai/mcp`, added October 2026. Described as "Personal workspace for task management and day-planning between you and your agents… shared by every assistant you connect." — [claude.com/connectors/taskaid](https://claude.com/connectors/taskaid)
- **TickTick**: official hosted MCP at `https://mcp.ticktick.com` (Streamable HTTP, OAuth or bearer token). TickTick's help says to find the TickTick connector under Customize in Claude. For Claude Code: `claude mcp add --transport http ticktick https://mcp.ticktick.com`. — [help.ticktick.com TickTick MCP](https://help.ticktick.com/articles/7438129581631995904) (search summary). Conflict: `claude.com/connectors/ticktick` returned HTTP 404 on 15.12.2026, so the directory listing was not confirmed — [claude.com/connectors/ticktick](https://claude.com/connectors/ticktick).
- **GitHub**: official GitHub MCP server, remote at `https://api.githubcopilot.com/mcp/`. It works with "Claude Desktop and Claude Code CLI". It notes that "Each MCP host application needs to configure a GitHub App or OAuth App to support remote access via OAuth" and that hosts with remote MCP support work with PAT authentication. — [github.com/github/github-mcp-server](https://github.com/github/github-mcp-server). The page does not mention claude.ai web, and a claude.com directory page for GitHub was not found.
- **Plane** (open source): official server by makeplane. Hosted at `mcp.plane.so/http/mcp` (OAuth) or `/http/api-key/mcp` (personal access token). Also available as a local uvx stdio server. — [github.com/makeplane/plane-mcp-server](https://github.com/makeplane/plane-mcp-server) (search summary)
- **Basecamp**: a hosted `mcp.basecamp.com` (OAuth, marked GA) and an MCP mode inside the official Basecamp CLI are reported only by a third-party directory, not by a 37signals page. — [developersdigest.tech](https://www.developersdigest.tech/mcp-servers/basecamp) (unverified against primary source)
- **Google Tasks**: the search found no official Google or Anthropic connector. All options are third-party: Composio, AnythingMCP, Workato, Merge, and community servers. — [composio.dev](https://composio.dev/toolkits/googletasks/framework/claude-cowork), [anythingmcp.com](https://anythingmcp.com/guides/connect-google-tasks-to-claude) (search summary)
- **Microsoft**: Claude's Microsoft 365 connector covers SharePoint, OneDrive, Outlook and Teams. No source mentions To Do or Planner. Pro users can connect a personal Microsoft account. — [support.claude.com M365 security guide](https://support.claude.com/en/articles/12684923-microsoft-365-connector-security-guide), [Connect to Microsoft 365](https://support.claude.com/en/articles/15183774-connect-to-microsoft-365) (search summary)
- **Height**: shutdown announced in March 2025; the service stopped on 24.09.2025. — [alternativeto.net](https://alternativeto.net/news/2025/3/height-project-management-tool-to-shut-down-by-september-2025) (search summary)
- **Custom connectors** (any remote MCP server) are available on Free (limit 1), Pro, Max, Ultra, Team and Enterprise. Claude connects from Anthropic's cloud, so the server "must be publicly reachable on port 443". — [support.claude.com: custom connectors using remote MCP](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) (search summary)

### Inferences
- The "native Claude connector" requirement filters out almost nothing among mainstream trackers. It does filter out Google Tasks, Microsoft To Do/Planner, Things and Height. The deciding factors are therefore the data model (statuses, documents, cycles), free-tier limits and Linux/Android clients, not connector availability.
- A Gemini-native layer (Google Tasks/Keep) would be invisible to Claude without a third-party bridge. That contradicts "one shared state every Claude project reads natively".

### Gaps
- **Huly**: no official MCP server was checked (tool budget). Things was not checked; it is known to be Apple-only, so it is excluded on platform grounds but unverified here.
- Whether GitHub's remote MCP can be added as a claude.ai web custom connector with OAuth (not just in Claude Code) was not confirmed.
- Whether TickTick is actually listed in the claude.ai directory (its help page says yes, the URL returned 404).
- Basecamp's hosted MCP has no primary source.

---

## Q2. Per-tool capabilities: what the connector can read/write, free-tier limits, Linux/Android clients, documents, custom statuses, recurring tasks, cycles, templates, auto-archive

### Takeaway
Only three candidates combine **per-pipeline custom statuses + documents next to tasks + recurring work + automatic cleanup + a full-featured official MCP** at $0:
1. **Linear**: 250 non-archived issues, 2 teams; no Linux desktop app.
2. **GitHub Issues + Projects**: unlimited and free; fits code work best; weak as a personal/life planner and on mobile.
3. **Notion**: databases with any statuses and pages; no native "cycle" or auto-archive; the Free plan has metered data-source queries via MCP.

Todoist, TickTick and Taskaid are personal to-do tools: good capture, recurrence and mobile apps, but no per-pipeline workflow statuses and no real documents. ClickUp, Asana and monday are team PM suites with tight free tiers (Asana 2 users, monday 2 seats/3 boards) and add weight without solving the problem.

### Cited Findings

**Linear**
- Free: unlimited members, 2 teams, 250 issues, 10 MB uploads. Issues, projects, cycles, initiatives, documents, triage, API, MCP access, Linear Agent and agent platform are included. Automations are usage-based. Basic plan: $10/user/month, 5 teams, unlimited issues. — [linear.app/pricing](https://linear.app/pricing)
- At the limit: "If you have over 250 issues, you will no longer be able to create new issues." Nothing is deleted. — [linear.app/docs/billing-and-plans](https://linear.app/docs/billing-and-plans.md)
- Initiatives are on all plans; saved initiative views are Enterprise only; team initiatives are Business+. — [linear.app/docs/initiatives](https://linear.app/docs/initiatives)
- Desktop apps exist only for macOS and Windows; Linux users are pointed to the browser. Only unofficial AUR packages exist (`linear-desktop-bin`, `linear-desktop-git`). A native Android app exists. — [linear.app/docs/get-the-app](https://linear.app/docs/get-the-app.md), [AUR linear-desktop-bin](https://aur.archlinux.org/packages/linear-desktop-bin) (search summary)
- Tools the Linear connector exposed to this session (observed in this session, 15.12.2026):
  - Write: issues, comments, documents, projects, milestones, labels, project/initiative status updates, attachments.
  - Read: cycles, templates, custom views, issue statuses, teams, notifications.
  - Agent skills: `list_agent_skills` / `get_agent_skill`.
  - Not seen: any tool to create cycles, edit workflow statuses, list or save initiatives, or configure recurring issues.

**GitHub Issues + Projects**
- Official MCP `projects` toolsets:
  - `projects_list`: list projects, items, fields, views and status updates.
  - `projects_get`: item, field, view and status update.
  - `projects_write`: add/update/delete items (batch of up to 50), create projects, create iteration fields, manage views, create project status updates.
  - The issues toolset handles issue types and sub-issues (`sub_issue_write` add/remove/reprioritize).
  
  — [github.com/github/github-mcp-server](https://github.com/github/github-mcp-server)
- Projects: up to 50 fields (single-select statuses, dates, numbers, iteration). The iteration field plans "week-by-week, including support for breaks". Built-in workflows set Status when items are added or changed, close issues, **auto-archive items that meet criteria** and auto-add items from a repo. Project templates and status updates ("On track"/"At risk") exist. — [GitHub Docs: About Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects), [Using the built-in automations](https://docs.github.com/en/issues/planning-and-tracking-with-projects/automating-your-project/using-the-built-in-automations), [About iteration fields](https://docs.github.com/en/issues/planning-and-tracking-with-projects/understanding-fields/about-iteration-fields) (local copies in scratchpad `src/gh_*.html`)

**Notion**
- The connector includes: search, fetch, create/update/duplicate pages, create database, update data source, query data sources (single and multiple), create/update views, comments, meeting-notes query and skills tools (`notion-get-enabled-skills`, `notion-convert-page-to-skill`…). 69 tools in total. — [claude.com/connectors/notion](https://claude.com/connectors/notion)
- Notion MCP works on every plan, including Free. Querying data sources is tiered:
  - Notion's tool reference (search summary): Business/Enterprise with Notion AI can query any number of data sources; other plans get metered single-data-source access.
  - Conflict: third-party guides say querying needs Enterprise + Notion AI.
  
  — [developers.notion.com tools reference](https://developers.notion.com/guides/mcp/tools-search-reference), [Notion MCP FAQs](https://developers.notion.com/guides/mcp/tools-faqs), [stackone.com deep-dive](https://www.stackone.com/blog/notion-mcp-deep-dive/) (search summary; Notion domains blocked)
- A shared Free workspace with more than one member is capped at 1,000 blocks, and pages created by agents count. File/attachment access is not available via MCP. — [unabyss.com](https://unabyss.com/blog/notion-mcp-what-it-does-and-whether-its-worth-it), [affine.pro](https://affine.pro/blog/notion-mcp-guide) (search summary, secondary)

**Todoist**
- Connector tools:
  - Tasks: add-tasks, find-tasks, find-tasks-by-date, find-completed-tasks, complete-tasks.
  - Projects and sections: add/find/update projects, project-move, add/find sections.
  - Comments; find-activity; get-overview; delete-object.
  
  Labels and recurrence are not visible in the listed tools. — [claude.com/connectors/todoist](https://claude.com/connectors/todoist)
- Free (Beginner): 5 active personal projects, 3 filter views, 7-day activity history, 5 MB uploads. Pro: 300 projects, 150 filters, $5/month billed yearly. Whether reminders are Pro-only is unverified. — [Todoist plans FAQ](https://www.todoist.com/pt-BR/help/todoist/billing/todoist-plans-pricing-and-billing-faq-Vq2z0HWL6), [routine.co](https://routine.co/blog/posts/todoist-pricing) (search summary)

**TickTick**
- The official MCP "mainly supports basic task, list, habit, focus records and countdown operations". It supports Streamable HTTP only, not SSE. — [help.ticktick.com](https://help.ticktick.com/articles/7438129581631995904) (search summary)

**Taskaid**
- Tools: search_tasks, view_task, save_task (schedule, reminders, move lists, star, done), save_comment, view/save_list, view/save_plan (a day's plan). "No tool deletes anything." The listing mentions no projects, recurring tasks, pricing or platforms. — [claude.com/connectors/taskaid](https://claude.com/connectors/taskaid)

**ClickUp**
- Visible tools: tasks (create/get/update, bulk, comments, attachments, tags), time tracking, lists/folders/hierarchy, search. Docs and Chat are mentioned in the description. — [claude.com/connectors/clickup](https://claude.com/connectors/clickup)
- Free Forever: unlimited members, 60 MB storage (some sources say 100 MB), 100 automation actions/month. — [probackup.io comparison](https://www.probackup.io/blog/clickup-vs-asana-vs-monday-com) (search summary, secondary)

**Asana**
- Tools: create_project_preview, create_task_preview, search_tasks_preview, get/update tasks, projects, portfolios, get_status_overview. There are no tools for sections or custom fields. — [claude.com/connectors/asana](https://claude.com/connectors/asana)
- Free Personal plan: 2 users since 12.11.2025 (older accounts up to 10); no automations, Timeline or Gantt. — [cleverprojectmanagement.com](https://cleverprojectmanagement.com/free-software/free-project-management-plans-how-many-users/) (search summary, secondary)

**monday.com**
- Free: up to 2 seats and 3 boards; no automations. — [cleverprojectmanagement.com](https://cleverprojectmanagement.com/free-software/free-project-management-plans-how-many-users/) (search summary, secondary)

**Trello**
- Tools: read/write board, card, checklist, list, Inbox and Planner; search; read workspace/member. — [claude.com/connectors/trello](https://claude.com/connectors/trello)

**Airtable**
- Tools: list/search bases, list tables, list/create/update records, create/update tables and fields, get schema. — [claude.com/connectors/airtable](https://claude.com/connectors/airtable)

**Plane**
- Open source, with an official MCP server (hosted or self-hosted). Plane documents automations (auto-archive/auto-close) on docs.plane.so. — [github.com/makeplane/plane-mcp-server](https://github.com/makeplane/plane-mcp-server), [docs.plane.so automations](https://docs.plane.so/automations/overview) (search result; page not read)

### Comparison table (✔ = verified in a source above; "?" = not verified in this run; "(k)" = commonly known product fact, not re-verified)

| Tool | Official MCP / claude.ai directory | Free tier for 1 person | Custom statuses per pipeline | Docs next to tasks | Recurring | Cycles/sprints | Auto-archive / auto-close | Linux desktop | Android |
|---|---|---|---|---|---|---|---|---|---|
| Linear | ✔ / ✔ | 250 non-archived issues, 2 teams ✔ | per team ✔ | ✔ documents on projects/initiatives/teams | ✔ recurring issues (context.md) | ✔ cycles | ✔ both | ✘ web only ✔ | ✔ |
| GitHub Issues+Projects | ✔ remote MCP / directory ? | unlimited (k) | ✔ single-select Status per project | repo markdown (k); no doc pages in Projects | ✘ native (k; Actions workaround) | ✔ iteration field | ✔ auto-archive items, close issues | web (k) | GitHub Mobile (k), Projects support ? |
| Notion | ✔ / ✔ (69 tools) | Free usable solo (k); MCP query metered ✔ | ✔ any DB status property (k) | ✔ pages are docs | ✔ DB recurring templates (k) | ✘ native (k) | ✘ (k) | ✘ official (k) | ✔ (k) |
| Todoist | ✔ / ✔ | 5 projects, 3 filters ✔ | ✘ sections/boards only (k) | ✘ | ✔ (k) | ✘ | n/a | ✔ official app (k) | ✔ (k) |
| TickTick | ✔ / ? (404) | free tier (k) | kanban columns (k) | ✘ | ✔ (k) | ✘ | n/a | ✔ (k) | ✔ (k) |
| Taskaid | ✔ / ✔ (Oct 2026) | ? | ✘ | notes on tasks ✔ | ? | ✘ | ✘ | ? | ? |
| ClickUp | ✔ / ✔ | unlimited tasks, 60–100 MB, 100 automations ✔(secondary) | ✔ per list (k) | ✔ Docs (k) | ✔ (k) | ✔ Sprints ClickApp (k) | ✔ (k) | ✔ (k) | ✔ (k) |
| Asana | ✔ / ✔ | 2 users ✔(secondary) | sections/custom fields (k), not in MCP ✔ | ✘ | ✔ (k) | ✘ | ✘ | ✘ (k) | ✔ (k) |
| monday.com | ✔ / ✔ | 2 seats, 3 boards ✔(secondary) | ✔ status columns (k) | ✔ WorkDocs (k) | ✔ (k) | ✔ (k) | ? | ✘ (k) | ✔ (k) |
| Trello | ✔ / ✔ | free (k) | lists = statuses (k) | ✘ | ✔ (k, Power-Up/Butler) | ✘ | ✔ Butler (k) | ✘ (k) | ✔ (k) |
| Jira (Atlassian) | ✔ / ✔ | Jira Free ≤10 users (k) | ✔ (k) | Confluence ✔ | ✔ (k, automation) | ✔ sprints (k) | ✔ (k) | ✘ (k) | ✔ (k) |
| Airtable | ✔ / ✔ | free tier (k) | ✔ single-select (k) | long text only (k) | ✘ | ✘ | ✘ | ✘ (k) | ✔ (k) |
| Plane | ✔ / ? | cloud free tier ? / self-host free (k) | ✔ (k) | ✔ Pages (k) | ? | ✔ cycles (k) | ✔ (docs.plane.so) | ? | ✔ (k)? |
| Google Tasks | ✘ (3rd-party only) ✔ | free | ✘ | ✘ | ✔ (k) | ✘ | ✘ | web (k) | ✔ (k) |
| MS To Do/Planner | ✘ (M365 connector lacks them) ✔ | — | — | — | — | — | — | — | — |
| Height | shut down 24.09.2025 ✔ | — | — | — | — | — | — | — | — |

### Inferences
- **Per-pipeline custom statuses** are the hard requirement of the job-search pipeline (candidate → letter ready → sent → replied → offer). That rules out Todoist, TickTick, Taskaid and Google Tasks as the only layer. They could serve as a capture/day-plan layer on top, but that re-creates "many sources of truth".
- **GitHub Projects** gives per-project Status fields (one project per pipeline, no "team" leakage), an iteration field for weeks, auto-archive, no issue cap, and the deepest MCP in Claude Code. Its weak sides are no recurring issues, no document pages, and life-area items living in a repo. It is the natural home for EmployMe/HandyBackup (already decided in EM-144 per context.md), not obviously for life planning.
- **Notion** is the only option that is natively both "documents" and "databases with arbitrary statuses". It lacks cycles and auto-cleanup, and the metered data-source queries on Free could throttle Claude's daily/weekly passes (conflicting evidence).
- Suites with 2-user/3-board free tiers (Asana, monday) and the heavy ClickUp/Jira add surface without solving the clutter mechanism, which is a modeling problem, not a tool problem (see Q5).

### Gaps
- Linux/Android client availability and recurring/cycle features marked "(k)" were not re-verified in this run.
- Notion Free plan behavior for a **single-member** workspace (block limit, MCP query metering numbers) could not be read from notion.com because it was blocked.
- Whether the Todoist and TickTick MCP tools accept recurring due strings ("every Monday") was not confirmed from tool schemas.
- Plane Cloud free-tier limits, and Plane's Linux/Android apps.
- Taskaid pricing, platforms, company maturity and data export.

---

## Q3. Claude-native alternatives: artifacts with a database, the new projects experience, Cowork, Claude memory, markdown files in git. Can any replace a tracker for one person?

### Takeaway
None of them is a complete replacement today. **Artifacts with storage** are the closest Claude-native "database + UI". Their data is not included in Claude's data export, legacy limits apply, and they are reachable from other chats/Claude Code only through the artifacts connector (seen in this cloud session; not confirmed for local Claude Code). **Markdown/JSON in git** is Anthropic's own recommended pattern for agent state and is excellent inside Claude Code. It is invisible to claude.ai web/mobile projects and scheduled tasks unless exposed through GitHub or a public MCP. The **new projects experience** and **Cowork** are workplaces, not state stores. Cowork on Linux is a beta for Ubuntu/Debian only (not Arch).

### Cited Findings
- **Artifact storage**:
  - Artifacts "can store data between sessions" on Pro, Max, Ultra, Team and Enterprise, on web and Desktop.
  - Personal storage is per user; shared storage is the same for everyone who opens the artifact.
  - Current artifacts: up to 100 MB / 25,000 records. Legacy artifacts (before 16.09.2026): 20 MB, text only, store data only after publishing.
  - **Data exports don't include saved artifact data.**
  
  — [support.claude.com: What are artifacts](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them), [Export your Claude data](https://support.claude.com/en/articles/9450526-export-your-claude-data) (search summary)
- In this Claude Code cloud session, the claude-artifacts connector exposes `db_get`, `db_list`, `db_query`, `db_write`, `db_usage`. Its instructions say: "If an artifact's page declares a database, use db_get, db_list, db_query, db_write". So Claude can read and write an artifact's database from outside the artifact. — (observed in this session)
- **New projects (beta)**:
  - "A project is one conversation… Claude breaks the work into parallel threads that run in the cloud."
  - Rolling out in beta on Pro/Max/Ultra "in chat, Cowork, and Claude Code"; existing projects are being moved for some Pro users.
  - "running several threads at once uses it faster"; new-version projects can't be shared.
  
  — [support.claude.com: What are projects?](https://support.claude.com/en/articles/9517075-what-are-projects) (local copy)
- **Claude Desktop/Cowork on Linux**: beta on Ubuntu 22.04+ and Debian 12+ (x64/arm64). Computer Use and dictation are not available on Linux. The app launched on 30.06.2026. — [support.claude.com: Install Claude Desktop](https://support.claude.com/en/articles/10065433-install-claude-desktop), [claude.com changelog](https://claude.com/changelog/claude-desktop-linux-beta), [pasqualepillitteri.it](https://pasqualepillitteri.it/en/news/6967/claude-desktop-linux-beta-ubuntu-debian-en) (search summary)
- **Anthropic's own pattern for long-running agent state**:
  - A JSON feature list (agents may only change the status), a `claude-progress.txt` log, and git commits.
  - "we landed on using JSON for this, as the model is less likely to inappropriately change or overwrite JSON files compared to Markdown files." (26.11.2025)
  
  — [anthropic.com: Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- "Structured note-taking… Like Claude Code creating a to-do list, or your custom agent maintaining a NOTES.md file, this simple pattern allows the agent to track progress across complex tasks." — [anthropic.com: Effective context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- Claude Code best practices: "Some of what Claude can't see lives in another system entirely, like your issue tracker… If that system has a CLI, that's usually the easiest way in" (e.g. `gh`). — [code.claude.com best practices](https://code.claude.com/docs/en/best-practices) (local copy)
- **Claude Code Tasks**: they persist on disk under `~/.claude/tasks/<id>` when `CLAUDE_CODE_TASK_LIST_ID` is set; otherwise they are session-scoped. Several sessions can share one list. A GitHub issue reports persistence not behaving as documented. — [claudefa.st guide](https://claudefa.st/blog/guide/development/task-management), [anthropics/claude-code#41667](https://github.com/anthropics/claude-code/issues/41667) (search summary, secondary)
- **Backlog.md**: open-source, "Markdown‑native Task Manager & Kanban visualizer for any Git repository". It provides an MCP server (`claude mcp add backlog --scope user -- backlog mcp start`), a terminal board and a web UI. About 3.7k stars. — [github.com/MrLesk/Backlog.md](https://github.com/MrLesk/Backlog.md) (search summary)
- claude.ai custom connectors must be "publicly reachable on port 443", so a local stdio MCP (Backlog.md, Claude Code Tasks) cannot be reached from claude.ai web/mobile projects. — [support.claude.com custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) (search summary)

### Inferences
- For "one shared state that every Claude project can read and write natively", the store must be a **remote service**: claude.ai projects, the phone app and claude.ai scheduled tasks all run in Anthropic's cloud. Git-markdown and Claude Code Tasks fail this test for the life areas. They are a strong fit *inside* the EmployMe repo, where Claude Code works.
- Artifact-DB as the master store would put the key state into a beta-ish surface with no export (lock-in). Claude Code access is unconfirmed outside this cloud session. It is a reasonable *view* layer (a dashboard over data), not the master store.
- The new-projects beta and Cowork change *where* Claude works, not *where state lives*. Cowork's Linux build targets Ubuntu/Debian, not Arch, so it is not a dependable daily surface for Nikita.
- Claude memory (account and project memory) is designed for preferences and context, not for enumerable, status-bearing work items. No source suggests using it as a tracker. This is an inference, and no counter-evidence was found.

### Gaps
- Whether artifact `db_*` tools are available in **local** Claude Code (Arch) and in claude.ai chats of other projects, and their rate limits.
- Official Claude memory documentation was not fetched in this run.
- The status of the Claude Code Tasks persistence bug (#41667).

---

## Q4. Evidence on the best "single source of truth" for a solo person working with AI agents

### Takeaway
There is no authoritative consensus. Primary sources (Anthropic, Linear, GitHub) each recommend **their own surface plus the "small, structured, status-bearing items" discipline**. Practitioners mostly converge on a **hybrid**: a tracker (Linear/GitHub) holds *what* and *status*; CLAUDE.md, skills and repo files hold *how*; markdown progress files are used only for single-session work. Vendor write-ups that argue "markdown has no status" or "Linear MCP is clumsy" are commercially biased.

### Cited Findings
- Anthropic: agent state as a JSON feature list with status fields plus a progress log plus git ([effective harnesses](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)). When a CLI exists for an external tracker, use it ([best practices](https://code.claude.com/docs/en/best-practices)).
- Linear positions itself as the system agents work in:
  - Linear Agent works with teams, initiatives, projects, cycles, issues and documents.
  - Third-party agents can be installed and receive "agent guidance".
  - Linear injects an MCP pointer into every docs page ("For agents: connect to the Linear MCP server…").
  
  — [linear.app/docs/linear-agent](https://linear.app/docs/linear-agent), [linear.app/docs/agents-in-linear](https://linear.app/docs/agents-in-linear)
- The Linear Method: "If it's not a task, it doesn't belong in the issue tracker"; avoid large backlogs (per context.md's summary of [linear.app/method](https://linear.app/method/introduction), local copy).
- Practitioner: one write-up splits "What to do" (Linear) and "how to do it" (Claude Code). — [note.com/_kihonushi](https://note.com/_kihonushi/n/nebd34d2fd82d?hl=en) (search summary)
- Practitioner: moved from markdown specs to Linear because "markdown files don't have status". — [dev.to/svenlito](https://dev.to/svenlito/building-a-task-management-system-with-claude-code-mkc) (search summary)
- A vendor (Taskfolk, which sells a tracker) concedes that for one agent doing a bounded task in one session, a markdown file or Task Master "is the right weight". — [taskfolk.ai](https://taskfolk.ai/blog/claude-code-task-management) (search summary, biased)
- A vendor (Humfrid, a competitor) reports Linear MCP friction: 32-char UUIDs and a 65 KB response cap. — [humfrid.com](https://humfrid.com/blog/claude-code-linear-vs-momental/) (search summary, biased, unverified)
- Rule of thumb: MCP is for live systems; static conventions belong in CLAUDE.md or skills. — [gautamkhorana.com](https://gautamkhorana.com/blog/claude-code-skills-vs-commands-vs-subagents-vs-hooks-vs-mcp/) (search summary)

### Inferences
- For Nikita, "single source of truth" is best read as **one store per kind of state**, each with exactly one home:
  - Work items with status: one tracker.
  - Rules: skills and instructions.
  - Code-adjacent plans: the repo.
  - Notes: the notes tool from EM-106.
- The failure mode in context.md (reference/log items and endless projects inside the tracker) is the same anti-pattern all the sources warn against. Changing the tool does not fix it by itself.

### Gaps
- No rigorous study or Anthropic guidance specifically addressed "personal life-management tracker for a solo user with Claude". All solo-practitioner evidence is anecdotal blog posts.

---

## Q5. Linear-specific: does the Free limit (250 issues, 2 teams) matter if closed issues auto-archive? Are Linear Agent and agent guidance useful for a Claude-based setup?

### Takeaway
With auto-archive, **the 250 cap counts only non-archived issues**, so for one person it is roomy (72 open now). There is one subtlety: issues in **unfinished projects** never auto-*close*, and issues in an active cycle archive only after the cycle ends plus the full archive period. Bounded projects and cycles therefore make the cap safe; endless projects make it bite. **2 teams** is the real constraint, because statuses and cycles are per team. **Linear Agent / agent guidance** do not reach Claude through MCP. Guidance goes to Linear's own agent and to *installed* agent apps. Claude via MCP acts as the user. Claude can, however, read Linear Agent *skills* via the MCP tools.

### Cited Findings
- **Free plan cap**:
  - Free = 250 issues, 2 teams. — [linear.app/pricing](https://linear.app/pricing)
  - Linear's startups page describes Free as "250 issues (plus unlimited archived issues)". — [linear.app/startups](https://linear.app/startups) (search summary)
  - Linear's team-limit doc says issues count toward the (60,000) team limit "until they are archived, even after they are completed". — [linear.app/docs/team-issue-limit](https://linear.app/docs/team-issue-limit) (search summary)
  - Conflict: one third-party guide says completed/canceled issues don't count; the other sources contradict it. — [besttool.io](https://besttool.io/longtail/is-linear-free/)
- **Auto-archive**:
  - "Closed issues are auto-archived after they have remained completed, canceled, or auto-closed and inactive for the full auto-archive period."
  - "Issues in active cycles are eligible for auto-archive only after the cycle has been completed for the full auto-archive period."
  - "Eligible closed issues can be auto-archived even if their project is still active."
  - Blockers: an unclosed parent, unclosed sub-issues, recent activity.
  - The period is set in Team settings → Issues → Rules and takes effect within about 24 h.
  
  — [linear.app/docs/delete-archive-issues](https://linear.app/docs/delete-archive-issues)
- **Auto-close**: "Issues will not auto-close while they belong to an active cycle or unfinished project." — [linear.app/docs/delete-archive-issues](https://linear.app/docs/delete-archive-issues)
- **Default archive period**: a 2021 changelog says six months, adjustable. A third-party demo claims 28 days/7 days. No official list of options was found. — [linear.app changelog 2021-04-15](https://linear.app/changelog/2021-04-15-auto-archive-cycles-and-projects-and-deleting-issues), [storylane.io](https://www.storylane.io/tutorials/how-to-archive-issues-in-linear) (search summary)
- **Linear Agent** (Free): chat (Ctrl+J), @Linear in comments, Slack/Teams, personal and team skills, Automations on a schedule or on Linear/Slack/GitHub events (usage-based), MCP connectors to outside tools. Guidance exists at workspace, team and personal scope. — [linear.app/docs/linear-agent](https://linear.app/docs/linear-agent)
- **Agent guidance** for installed agents: "All guidance is passed to the agent, but how it is interpreted or applied depends on the specific agent integration." Agents are installed by admins from the Integrations Directory and appear as app users. — [linear.app/docs/agents-in-linear](https://linear.app/docs/agents-in-linear)
- The Linear connector exposes `list_agent_skills` / `get_agent_skill`, `search_documentation`, `list_templates` / `get_template`, `save_status_update`, `save_document`. Its server instructions tell Claude to put agent detail in a collapsible "Agent notes" section in descriptions. — (observed in this session)

### Inferences
- **The 250 cap**: with closed issues archived after a short period, and work items kept small and closable, a solo user stays far below 250. The cap only bites if reference/log issues and endless projects keep issues open or active. That is exactly today's clutter (29 stale phase-plan issues, 6 reference issues, 7 overdue applications).
- **2 teams** is the binding limit: one team for Job Search (its special statuses) plus one for everything else. Moving EmployMe to GitHub Projects frees Linear from dev work and fits within 2 teams. A third workflow with its own statuses would need Basic ($10/month) or another tool.
- **Linear Agent** duplicates what Claude already does (skills, scheduled automations) inside a second AI with separate guidance and skills. For a Claude-first setup it adds a parallel rule source. The safest choice is to leave it unused or switch it off; switching it off is a workspace setting. Agent guidance is not a channel to Claude via MCP. Claude's rules should stay in Claude skills/instructions (the existing "linear" skill).
- **MCP gaps that affect the proposed rebuild** (observed tool list): no initiative tools, no cycle creation, no status/workflow editing, no recurring-issue setup. Initiatives-as-areas, cycles and recurring issues would have to be set up by hand in the Linear UI. Claude could then read cycles but not initiatives (as of this connector version).

### Gaps
- No official Linear page that states verbatim that the Free 250 limit excludes archived issues was fetched (the startups page claim comes via a search summary).
- The minimum and available auto-archive periods are unconfirmed.
- Whether `save_issue` in the Linear MCP can set a cycle or a recurrence (parameter schemas not inspected).
- Whether Linear MCP returns Linear "agent guidance" to Claude in any form (no evidence found either way).
