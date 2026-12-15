# Claude-native features for a Claude Pro solo user (state 15.12.2026)

Scope: Claude's own features only (claude.ai web, desktop, Android, Claude Code). Profile: Pro plan, Linux (Arch) desktop, Pixel/Android, Georgia. Not researched here: task trackers, GitHub, capture tools, Gemini, English learning.
Not checked (blocked or not reached): the claude.com/changelog pages before 7 Dec 2026 (only 7-14 Dec read), the Help Center articles on memory/artifacts/Chrome (read only through search summaries), Android-app-specific docs, the official connectors directory list, the Claude Code changelog. Items marked [UNVERIFIED] rest on search summaries or third-party pages.

## Projects: classic vs the new projects experience

### Takeaway
The new Projects (beta, announced 17.09.2026) is a Claude Code cloud-session product: a goal, a coordinator and parallel "threads", with shared project memory. It is not an upgrade of the classic folder-style project. Existing Pro projects keep working unchanged; the beta is only for accounts with NO existing web/desktop projects, so Nikita's four classic projects very likely exclude him from the beta [inference].

### Cited Findings
- Redesign dated 17.09.2026: a project becomes goal-driven work; a coordinator directs "threads", each a Claude Code cloud session on its own branch and copy of the repo; progress is watched in the main chat or per thread; steering from phone is possible — [Anthropic: Projects redesigned](https://claude.com/en/resources/articles/projects-redesigned)
- Memory: every thread reads and adds to a shared project memory (decisions, deadlines, contacts, style preferences); a new library stores uploaded files and artifacts — same source.
- Migration: "Existing projects on Pro and Max keep working as they do today" and "will be upgraded as the rollout expands to chat and Cowork"; no migration steps given — same source.
- Eligibility: beta for select Pro/Max users who use Claude Code cloud sessions and have no existing web or desktop projects; others join a waitlist — same source.
- Limits: several full Claude Code sessions in parallel reach usage limits faster; project-specific usage view; model and effort chosen separately for coordinator and workers. Threads run in the cloud only; local running "coming soon" — same source.
- Secondary: coordinator creates cloud scheduled tasks inside a project when asked for recurring work; a Scheduled tasks view lists them; each thread is a full Claude Code session — [Towards AI](https://pub.towardsai.net/claude-code-projects-hand-off-the-goal-not-the-session-ce6ec1bc6672), [Claude support: projects](https://support.claude.com/en/articles/9517075-claude-s-projects) (via search summary; Anthropic's own article does not mention scheduled tasks).
- 14.12.2026: "Move to project" lets a user move own chats into private projects, beta for Pro/Max/Ultra with the new version of Projects; cannot be undone — [Changelog](https://claude.com/changelog/move-chats-into-projects)
- The local copy of the support article "What are projects?" is dated modified 2026-12-09 — /tmp/claude-0/s/531353746249/scratchpad/src/support_claude_com_en_articles_9517075-what-are-projects (not re-read in detail; no output extracted).

### Inferences
- "MEMORY.md" as a literal file name was NOT confirmed in any source for the new projects (search found "project memory" with an index read at thread start). Claude Code's own auto memory does use MEMORY.md (see local docs code_claude_com_docs_en_memory_md).
- Switching to the new projects would, per the sources, make every project a Claude Code coding-style workflow billed against Pro limits; poor fit for Self/Employment (text-and-Linear workflows).

### Gaps
- Whether classic projects get force-migrated and when; whether the beta is available to an account that already has projects (waitlist wording suggests no).

## Cowork, unified Claude, and scheduled tasks

### Takeaway
On 16.09.2026 chat and Cowork merged into one "Claude" experience (Pro/Max first, irreversible per account); Claude Code stays separate. Cowork scheduled tasks run in the cloud by default on Pro and do not need the computer on. Official Linux desktop app (beta) includes Cowork.

### Cited Findings
- Chat and Cowork merged into one Claude, announced 16.09.2026; Pro/Max first on web/desktop/mobile; GA Enterprise 23.10, Team 12.11; cannot be reversed once moved; Claude Code not part of it — [Anthropic blog](https://claude.com/blog/cowork-is-now-claude), [Fortune](https://fortune.com/2026/09/16/anthropic-merges-its-claude-chat-and-agentic-cowork-products-into-a-single-ai-assistant-as-part-of-a-push-to-build-an-ai-superapp/) (rollout dates via search summary [UNVERIFIED in primary]).
- Cowork scheduled tasks: all paid plans incl. Pro; cloud by default (run with computer asleep/app closed); choosing a local folder turns on "Require this computer" (needs awake computer and open Desktop); tasks created on the computer auto-move to cloud on Pro/Max/Ultra; cadence hourly/daily/weekly/weekdays/manual; each run is its own session with connectors, skills, plugins; can be created from any conversation in the new experience; "Always ask" connector tools can stall a run; no stated run limits and no stated usage accounting — [Support: Schedule recurring tasks in Claude Cowork](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork.md)
- Cowork on desktop: all paid plans; on web and mobile: Pro, Max, Ultra, Team (beta on Team) — same source.
- Dispatch (Cowork task handoff to desktop) retired 11.12.2026 — [Changelog](https://claude.com/changelog/dispatch-is-now-retired)
- Claude Code cloud scheduled tasks (formerly "routines", launched 14.04.2026): run on Anthropic cloud with laptop closed; Pro/Max/Ultra/Team/Enterprise; created at claude.ai/code/routines, Desktop or CLI `/schedule`; API/GitHub triggers only via web; Desktop scheduled tasks and `/loop` run locally — [Claude Code docs: routines](https://code.claude.com/docs/en/routines.md), [web scheduled tasks](https://code.claude.com/docs/en/web-scheduled-tasks), [Anthropic intro](https://claude.com/resources/articles/introducing-routines-in-claude-code)
- Retention policy covers most Cowork scheduled task runs (Enterprise-oriented) 08.12.2026 — [Changelog](https://claude.com/changelog/retention-covers-scheduled-task-runs)

### Inferences
- Three scheduler surfaces now exist for Nikita: claude.ai/Cowork scheduled tasks (his Weekly/Daily, skill + Linear connector), Claude Code cloud routines (repo/GitHub oriented), Duet scheduled tasks (see next). The sources do not say whether the old claude.ai scheduled tasks are the same object as Cowork ones; with the unified experience this is probable [UNVERIFIED].

### Gaps
- No official comparison article of the three schedulers; usage cost per scheduled run not documented.

## Claude Duet

### Takeaway
Duet left research preview 10.12.2026; included in Pro, no extra cost, uses plan limits (background work counts only to the weekly limit). Connectors are "apps you've connected in Claude"; the Help article does not name Linear. No Linux app (iOS, Android, Mac, web claude.ai/duet). Georgia is not on the excluded list but is not named either.

### Cited Findings
- Out of research preview 10.12.2026, no waitlist, "150+ countries", Pro/Max/Ultra/Team; iOS, Android, Mac, web; not in EEA, UK, Switzerland; Team turns on 17.12.2026 — [Changelog](https://claude.com/changelog/claude-duet-out-of-research-preview)
- Preview launched 21.10.2026 for US Pro/Max waitlist — [9to5Mac](https://9to5mac.com/2026/10/21/anthropic-takes-on-chatgpt-dots-and-meta-muse-with-claude-duet/)
- Runs on its own cloud computer, works after the app is closed; asks before important actions (sending email, payments); morning brief each day; checks connected apps every few hours; reminders and recurring tasks; "Pause all scheduled tasks" setting; uses account memory, skills, connectors, can search past chats; own cloud browser for sites without a connector — [Help: Get started with Claude Duet](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet)
- Connectors named: Gmail, Google Calendar, Google Drive, Slack (limited), QuickBooks, HubSpot, Docusign, Calendly; partners Stripe, Link, Shop Pay; Linear not mentioned — same source.
- Pro runs on Claude Opus 5.5 with no model choice; Max/Ultra can switch to Fable 5.2; shares five-hour and weekly limits; morning brief/check-ins count to weekly only and pause at limit; other work continues only if usage credits are on — same source.
- Country rule: 153 countries listed, access depends on the billing country of the paid plan — same source (list not extracted).
- Georgia appears on Anthropic's general supported-countries list for claude.ai — [Anthropic supported countries](https://www.anthropic.com/supported-countries) (via search summary).

### Inferences
- Linear can probably be connected as a normal Claude connector, and Duet "works with apps you've connected", but this was not confirmed; test by connecting and asking.
- Duet's value for Nikita would be Gmail (employer replies, vacancy digests, interview invitations → Calendar), matching his "Ideas for the future" 1-3.

### Gaps
- Exact Duet country list (Georgia yes/no) and whether Linear is supported; Duet use cost in percent of Pro limits is not published.

## Memory and chat search

### Takeaway
Account memory is stored as topics saved in the background while chatting; projects have their own memory space and summary; chat search is separate and scoped (outside projects, or within one project). Support-page versions conflict on details.

### Cited Findings
- Memory saved as individual topics as you chat; each project has own memory and summary; "Use account memory" toggle per project; chat search limited to non-project chats and within each project; incognito excluded; citations link to source chats — [Support: chat search and memory](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context.md) (via search summary; versions of this page conflict, e.g. one version says memory does not apply in projects/Cowork).
- Duet shares account memory and chat search setting — [Help: Duet](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet)
- Claude Code: CLAUDE.md, rules with paths, auto memory (MEMORY.md index) — local copy [code_claude_com_docs_en_memory_md](/tmp/claude-0/s/531353746249/scratchpad/src/code_claude_com_docs_en_memory_md)

### Gaps
- "Background review" mechanics and memory loading order not verified in an Anthropic primary page.

## Skills, plugins, connectors

### Takeaway
Skills and plugins are available to Pro and are the right place for Nikita's rules; Productivity plugin exists officially but keeps its own task list.

### Cited Findings
- Official plugin directory claude.com/plugins; default marketplace is Anthropic's catalog; on Free/Pro/Max/Ultra a plugin's connectors are connected or prompted at install — [Plugins docs](https://claude.com/docs/plugins/overview.md)
- Productivity plugin: task management, workplace memory, visual dashboard — [Marketplace page](https://claude.com/marketplace/plugins/productivity); Linear listed as a connector only on a third-party directory — [claudepluginhub](https://claudepluginhub.com/plugins/leadership-stock-ltd-productivity-productivity) [UNVERIFIED]
- Plugins API GA for Enterprise admins 14.12.2026 — [Changelog](https://claude.com/changelog/plugins-api-is-generally-available) (not relevant to Pro).
- Claude Code skills docs and skill best practices are in local copies (code_claude_com_docs_en_skills_md, platform_claude_com_docs_en_agents-and-tools_agent-skills_best-practices_md).
- Marketplace size: "6,000+" (Oct) vs "15,000+" connectors and plugins (Dec) — [Claude Duet intro](https://claude.com/resources/articles/claude-duet), [waitlist lifted](https://claude.com/resources/articles/claude-duet-waitlist-lifted) (via search summary).

### Gaps
- Official connectors directory list and custom-connector limits on Pro not fetched.

## Artifacts, Explore, library

### Takeaway
Artifacts with persistent storage can act as a personal tracker/dashboard on Pro (text only, 20 MB), but they are a single-user mini-app, not a task system with reminders.

### Cited Findings
- Persistent storage: Pro/Max/Team/Enterprise, web and desktop; 20 MB per artifact, text only; personal vs shared data; unpublishing deletes data — [Support: artifacts](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them.md) (via search summary)
- Artifacts created before 16.09.2026 are "legacy" and need publishing for storage [UNVERIFIED, third-party].
- Explore (beta, 09.12.2026): page claude.ai/explore to find and copy shared artifacts from coworkers; web and desktop; Team on by default — [Changelog](https://claude.com/changelog/explore-is-now-in-beta). It is a sharing gallery, not a personal tool.
- Artifact invites accepted by existing account 10.12.2026 — [Changelog](https://claude.com/changelog/accept-artifact-invites-existing-account)
- Claude Design merged into the main Claude on 14.12.2026 — [Changelog](https://claude.com/changelog/claude-design-built-into-claude)
- This session's own artifact tools expose db_get/db_write for artifacts with a declared database (tool listing in this session).

### Gaps
- Artifact storage limits for Pro on reads/writes and whether artifacts can call connectors (Linear) on a schedule.

## Meetings, voice, Chrome, Linux desktop, Android

### Cited Findings
- Claude Meetings (beta, 12.11.2026): Team and Enterprise only, Google Meet only — [Changelog](https://claude.com/changelog/claude-meetings-beta). Not available on Pro.
- Claude Desktop for Linux, beta since 30.06.2026: Ubuntu 22.04+/Debian 12+, x86_64/arm64, apt repo, no self-update; Chat, Cowork, Claude Code; Cowork needs KVM/QEMU and kvm group; Computer Use not available; Fedora/RHEL (and Arch) not supported — use CLI — [Docs: desktop-linux](https://code.claude.com/docs/en/desktop-linux), [Changelog](https://claude.com/changelog/claude-desktop-linux-beta). Community repackage exists for other distros (not official) — [aaddrick/claude-desktop-debian](https://github.com/aaddrick/claude-desktop-debian)
- Dictation is missing in the Linux beta per a search summary [UNVERIFIED; the docs page lists only Computer Use, Quick Entry on Wayland, Fedora/RHEL as gaps].
- Android Home Screen widgets made by Claude (beta, 14.12.2026): Pro/Max/Ultra, Android 12+, widget can call a connector or websites; each question counts toward limits — [Changelog](https://claude.com/changelog/home-screen-widgets-from-claude)
- Claude in Chrome: Pro included but limited to Haiku 4.5 per a French help page; side panel is now a Cowork session; Linux and Android not addressed; not on other Chromium browsers or mobile — [Support: Claude in Chrome](https://support.claude.com/en/articles/12012173-get-started-with-claude-in-chrome.md) (via search summary) [UNVERIFIED]
- Voice mode on Android and Android connector support: not researched.

## Claude Code, late 2026, and other news

### Cited Findings
- Dec 2026: Claude Tag in Slack GA (08.12); async tools (09.12); lock effort level for admins (08.12); VS Code reads terminal (13.12); resuming work in Claude Code (week of 7-11.12) — [Changelog entries](https://claude.com/changelog)
- Cloud sessions, routines, projects threads: see sections above.
- Claude Code remote control, hooks and plugin details: only local docs available; not summarised here.
- Models mentioned in sources: Opus 5.5 (Duet on Pro), Fable 5.2 (Max/Ultra) — [Help: Duet](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet)

### Inferences (verdicts for the system)
- Keep: classic projects (Self/Employment/Workbench) + skills + scheduled tasks (cloud, no computer needed) + Linear connector + Claude Code for EmployMe.
- Try one: Duet for Gmail/Calendar ideas (free within limits, weekly limit cost, Opus 5.5 only on Pro).
- Skip for now: new Projects beta (coding-oriented, likely unavailable with existing projects, burns limits), Meetings (Team only), Explore (team gallery), Chrome (Haiku-limited on Pro), Dispatch (retired).
- Linux note: official desktop app does not cover Arch; use CLI for Claude Code; Cowork/Duet-desktop not available on Arch, but Cowork and Duet via web and Android work.

### Gaps
- Full changelog June–early Dec 2026 not read; Claude Code changelog not read; Android voice/connector specifics not verified.
