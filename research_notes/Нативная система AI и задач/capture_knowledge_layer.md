# Capture and knowledge layer for Claude (notes, quick capture, archive of conclusions), state 15.12.2026

Scope: one place where conclusions land, readable and writable from claude.ai (web + Android) and Claude Code, on Arch Linux + Pixel, cheap, low-maintenance, privacy-minded (containers/Flatpak). Inputs from Nikita's context file (EM-106: Gemini answers get lost; VPS + Hermes Agent + Obsidian plan; Telegram Saved Messages; Twitter bookmarks; Keep summaries; Mem/Tana/Saner/Reflect rejected).

Network note: these hosts could not be fetched from this session (DNS blocked): hermes-agent.nousresearch.com, obsidian.md, docs.basicmemory.com, betanews.com. Facts about them come from GitHub READMEs, search-result snippets or mirrors and are marked "(snippet)" where only a search snippet was seen.

## 1. Telegram: MCP servers, capture flows, risks

### Takeaway
There is no official Telegram MCP server; the mature community one (chigwell/telegram-mcp, 2.2k stars) logs in as your real user account via MTProto, so its session string equals full account access. For capture, a bot that only accepts your user ID and writes markdown into the store is much safer than giving Claude your whole Telegram account.

### Cited Findings
- chigwell/telegram-mcp: 2.2k stars, 580 forks, 1,363 commits, Apache-2.0, single owner `chigwell`; no GitHub releases shown — [GitHub](https://github.com/chigwell/telegram-mcp)
- It is built on Telethon and connects as a user account (MTProto), not a bot; needs API ID/hash from my.telegram.org and a session string that "logs in as you" — [GitHub](https://github.com/chigwell/telegram-mcp)
- Capabilities: read chats, search, summarize unread, draft or send replies, manage groups/contacts/folders, delete chat history, multi-account — [GitHub](https://github.com/chigwell/telegram-mcp)
- Safety switches: `TELEGRAM_EXPOSED_TOOLS=read-only` (or `read-only+save_draft`), default is `all`; `TELEGRAM_ALLOWED_CHAT_IDS` restricts to chosen chats — [GitHub](https://github.com/chigwell/telegram-mcp)
- Transports: stdio by default; Streamable HTTP on 127.0.0.1:8765; remote use needs an HTTPS reverse proxy, `MCP_ALLOWED_HOSTS` and a bearer token; Docker Compose publishes on loopback — [GitHub](https://github.com/chigwell/telegram-mcp)
- README warnings: session string gives full account access ("Anyone holding it can use your account"); the `telegram-mcp` name on PyPI belongs to an unrelated project — [GitHub](https://github.com/chigwell/telegram-mcp)
- Other user-account servers exist; most address Saved Messages as peer `me`; some gate writes behind `TG_ALLOW_WRITE=true`; one warns the server "has full access to your account" (snippet) — [glama.ai listing](https://glama.ai/mcp/servers/naoxjcoqh6), [mcpservers.org kfastov](https://mcpservers.org/servers/kfastov/telegram-mcp-server), [PyPI telegram-mcp-jgalea](https://pypi.org/project/telegram-mcp-jgalea)
- Bot-based capture into markdown exists: Telejournal journals private messages to a bot into daily markdown notes in an Obsidian vault, a GitHub repo, OneDrive or Google Drive (snippet) — [PyPI telejournal](https://pypi.org/project/telejournal/0.0.2/)
- `denisfl/inbox`: self-hosted Docker note inbox; Telegram bot captures notes, voice, photos, files (snippet) — [GitHub](https://github.com/denisfl/inbox)
- Obsidian plugin "Vault Telegram Bridge": no server, polls Telegram every 30 s, no background run on mobile; warns that syncing `.obsidian/` via git also syncs stored secrets (snippet) — [Obsidian community](https://community.obsidian.md/plugins/vault-telegram-bridge)
- "Obsidian Telegram Agent" runs Claude Code on a VPS over the vault; warns the agent can overwrite, mangle and move files (snippet) — [project page](https://nymaxxx.github.io/obsidian-telegram-agent/)
- Hermes Agent's Telegram gateway is a bot made via BotFather, gated by `TELEGRAM_ALLOWED_USERS` (snippet) — [Hostinger guide](https://www.hostinger.com/in/tutorials/hermes-agent-security/)

### Inferences
- For "Saved Messages → store", two patterns: (a) user-account MCP in read-only mode with `TELEGRAM_ALLOWED_CHAT_IDS` limited to Saved Messages, run locally in Docker and called from Claude Code for a periodic sweep; (b) switch the habit to forwarding into a private capture bot that writes to the store. (b) never exposes the account and also works from claude.ai indirectly (via the store); (a) is the only way to pull the existing Saved Messages backlog.
- Exposing a user-account Telegram MCP as a claude.ai remote connector would put an account-takeover credential on a public HTTPS endpoint; not advisable for a solo user.

### Gaps
- No official Telegram or Anthropic-listed Telegram connector found in search results; could not confirm absence on claude.com/connectors.
- Maintenance status, licenses and last releases of Telejournal, denisfl/inbox and the Obsidian Telegram plugins were not verified.

## 2. Obsidian + MCP: Basic Memory, Obsidian servers, Sync/CLI/Connectors; reaching a vault from claude.ai, Claude Code and Android

### Takeaway
Obsidian's own November 2026 "Connectors" are skills/plugins for agents working on a local vault (Claude Code, desktop), not a cloud endpoint, so claude.ai web and the Android app still cannot reach a vault on a PC. Reaching it from claude.ai needs a self-hosted remote MCP server with HTTPS + OAuth; Vault Cortex is the closest ready-made fit (Docker, bundles Obsidian Headless + Sync, OAuth 2.1, tested from a phone).

### Cited Findings
- Obsidian announced "Obsidian Connectors" on 25.11.2026 for Claude, ChatGPT, Cursor and others; Claude users add Obsidian from Anthropic's plugin directory or install it in Claude Code with two commands; seven open-source MIT skills behind them; a reviewer notes the Connectors page never mentions MCP (snippets) — [Obsidian help: Connectors](https://obsidian.md/help/connectors), [Impress Watch](https://forest.watch.impress.co.jp/docs/news/2160294.html), [BetaNews](https://betanews.com/article/obsidian-ai-agent-connectors/)
- Forum users report no connectors to local vaults from Claude mobile apps; "Vault Cortex" runs Obsidian Sync in the same container so Claude can reach the vault from claude.ai on mobile (snippet) — [Obsidian forum](https://forum.obsidian.md/t/best-practices-for-using-a-vault-across-devices-and-keeping-it-accessible-to-claude/117819), [Obsidian forum: Vault Cortex](https://forum.obsidian.md/t/vault-cortex-an-open-source-mcp-server-that-gives-ai-tools-read-and-write-access-to-your-obsidian-vault-from-any-device-without-obsidian-running/117995)
- Vault Cortex: one Docker container with vault folder, keyword+vector index and MCP server; remote image bundles Obsidian Headless syncing via Obsidian Sync; Obsidian need not be running — [README](https://raw.githubusercontent.com/aliasunder/vault-cortex/HEAD/README.md)
- Vault Cortex deployment: local (free) or remote on Render, Railway or own VPS; remote needs Obsidian Sync (~$4/mo) and a public HTTPS URL; OAuth 2.1 (PKCE, refresh rotation, DCR); claude.ai connects only to the remote setup, then it works in the Claude mobile app — [README](https://raw.githubusercontent.com/aliasunder/vault-cortex/HEAD/README.md)
- Vault Cortex tools: read/create/patch/edit/move/delete notes, hybrid search, tasks (Tasks/Dataview), append-only dated memory entries, daily notes; read-only mode and per-tool disabling; path-traversal blocking, protected folders; deletes on Sync are permanent; MIT, but bundled `obsidian-headless` is proprietary; maturity claim: 15-day trip, 30+ phone sessions, 216 tool calls; no version/date stated — [README](https://raw.githubusercontent.com/aliasunder/vault-cortex/HEAD/README.md)
- Older pattern: `obsidian-mcp-remote` needs Docker, a domain for OAuth and Tailscale; an "enhanced" fork relies on the Local REST API plugin (Obsidian running) plus Tailscale Funnel (snippets) — [search result: mcpservers.org](https://mcpservers.org/id/servers/BoweyLou/obsidian-mcp-server-enhanced)
- Official Obsidian CLI shipped in desktop 1.12.4 (27.02.2026); it remote-controls a running Obsidian app, not headless; early access for Catalyst from 10.02.2026 (snippets) — [Obsidian changelog 1.12.4](https://obsidian.md/changelog/2026-02-27-desktop-v1.12.4/), [gihyo.jp](https://gihyo.jp/article/2026/02/obsidian-cli), [Obsidian help: CLI](https://obsidian.md/help/cli)
- Obsidian Headless: separate standalone client that runs Obsidian Sync without GUI, npm, Node.js 22+, open beta (snippets) — [Obsidian CLI page](https://obsidian.md/cli), [x-cmd blog](https://www.x-cmd.com/de/blog/260302)
- Obsidian Sync: Standard $4/mo billed annually (1 vault, 1 GB), Plus $8/mo (10 vaults, 10 GB); Standard $5 monthly-billed per 2024 post; 7-day refund; Sync works "including headless on a server" (snippets) — [obsidian.md/sync](https://obsidian.md/sync), [Standard plan post](https://obsidian.md/ko/blog/standard-plan/)
- Basic Memory: AGPL-3.0 local MCP server storing markdown that Obsidian can open; local is free but needs manual sync (Git, Syncthing); Cloud (remote MCP, web/mobile, sync) costs $19/mo, Pro $99, Business $249, 7-day trial; tools `bm_write`, `bm_search`, `bm_context` etc.; Python 3.12+, FastMCP 3.0, changelog v0.18–v0.20 — [README](https://raw.githubusercontent.com/basicmachines-co/basic-memory/main/README.md)
- Basic Memory docs say: use Cloud "when you want the web app, remote MCP ... and the same knowledge available from multiple tools or devices" (snippet) — [docs.basicmemory.com](https://docs.basicmemory.com/integrations)

### Inferences
- Claude Code on Arch reaches a local vault natively (it is just a folder; Obsidian's official skills add Obsidian-aware behavior). claude.ai web/Android need a remote MCP endpoint; there is no zero-infra path for a markdown vault.
- Android capture into the vault: the Obsidian Android app + Obsidian Sync is the official route; with Sync the same vault can also be mirrored to a VPS container (Vault Cortex) without git conflicts.
- Basic Memory Cloud at $19/mo is the managed variant but is 4–5x the cost of Sync + a small VPS and is another subscription; local Basic Memory gives Claude Code a structured memory but not claude.ai/Android reach.

### Gaps
- Could not open obsidian.md to confirm the exact Connector mechanism (skills vs MCP), the Headless beta terms or the current Sync price page.
- Obsidian Android quick-capture options (share sheet, widgets) not verified this session.
- Vault Cortex star count, maintainer count and release cadence not checked (young single-author project likely; unverified).

## 3. Hermes Agent and other self-hosted personal agents

### Takeaway
Hermes Agent (Nous Research, MIT) is very active and does what EM-106 wanted (Telegram gateway, persistent memory, cron, skills, MCP client), but its own security policy says nothing inside the agent is containment: only OS-level isolation is a boundary. OpenClaw's 2026 exposure incidents show the real-world risk of this class. It is a capture/automation front-end, not the archive, and it adds a separate model bill and ops work.

### Cited Findings
- GitHub page shows 272.4k stars, 62.5k forks, MIT; releases section not captured (figures as read 15.12.2026 via fetch; seem very high, verify) — [GitHub NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
- Features: TUI; one gateway for Telegram, Discord, Slack, WhatsApp, Signal, CLI; voice memo transcription; agent-curated memory, FTS5 session search, Honcho user modeling; self-created skills (agentskills.io standard); built-in cron delivering to any platform; "Connect any MCP server" (client); terminal backends local, Docker, SSH, Modal, Daytona, Vercel Sandbox — [GitHub](https://github.com/NousResearch/hermes-agent)
- Providers: Nous Portal (300+ models, tool gateway), OpenRouter, OpenAI, custom endpoints; runs on a "$5 VPS", no stated hardware minimums — [GitHub](https://github.com/NousResearch/hermes-agent)
- Released February 2026; memory files MEMORY.md, USER.md; external memory providers Honcho, Mem0 (snippets from docs/aggregators) — [Hermes docs](https://hermes-agent.nousresearch.com/docs/index), [apidog guide](https://apidog.com/blog/use-hermes-agent)
- SECURITY.md: "a single-tenant personal agent"; "The only security boundary against an adversarial LLM is the operating system"; "Nothing inside the agent process constitutes containment"; approval gate "catches cooperative-mode mistakes, not adversarial output" — [SECURITY.md](https://raw.githubusercontent.com/NousResearch/hermes-agent/main/SECURITY.md)
- SECURITY.md: "An allowlist is required for every enabled network-exposed adapter"; whole-process Docker wrapping is "the supported posture when the agent ingests content from surfaces the operator does not control"; run as non-root; credentials in a tight-permission operator file; prompt injection per se, community skills/plugins and "public exposure without external controls" are out of scope; no bug bounty — [SECURITY.md](https://raw.githubusercontent.com/NousResearch/hermes-agent/main/SECURITY.md)
- Cloud Security Alliance note (May 2026): independent audit found unrestricted shell execution, containerized approval bypass and persistent skill-injection vectors, no CVEs assigned (snippet, PDF not opened) — [CSA research note](https://labs.cloudsecurityalliance.org/wp-content/uploads/2026/05/CSA_research_note_hermes_agent_CVEs_20260504-csa-styled.pdf)
- Hostinger guide: gateway adapters are "your largest remote attack surface"; SSH keys only on a VPS (snippet) — [Hostinger](https://www.hostinger.com/in/tutorials/hermes-agent-security/)
- OpenClaw (same class): Censys counted 21,639 publicly reachable instances on 31.01.2026; SecurityScorecard later >40,000; CVE-2026-25253 token theft via malicious website (snippets) — [SiliconANGLE](https://siliconangle.com/2026/02/09/tens-thousands-openclaw-systems-exposed-due-misconfiguration-known-exploits/), [Infosecurity Magazine](https://www.infosecurity-magazine.com/news/researchers-40000-exposed-openclaw), [Kaspersky](https://www.kaspersky.com/blog/openclaw-vulnerabilities-exposed/55263/)
- Letta: open-source framework and self-hosted server under Apache 2.0; Mem0 self-hosted Apache 2.0; Zep Community Edition reportedly discontinued in 2026 (vendor-written comparisons, treat cautiously) — [Vectorize: Letta alternatives](https://vectorize.io/articles/letta-alternatives), [Vectorize: Zep alternatives](https://vectorize.io/articles/zep-alternatives)

### Inferences
- Hermes on the planned Hetzner VPS is feasible (~€5.49/mo VPS from EM-106 + model tokens), but secure use means Docker whole-process wrapping, non-root, Telegram allowlist, SSH keys, no third-party skills, and no public dashboard: real ongoing ops.
- Hermes does not by itself make notes reachable from claude.ai; it would write markdown into the same vault that a remote MCP (e.g., Vault Cortex) exposes. Its memory is a second AI memory, which conflicts with "one place where conclusions land".
- Letta/Mem0 are developer memory frameworks, not personal note stores; not a fit for a solo non-coding capture habit.

### Gaps
- Hermes docs site blocked; latest release version/date, exact Telegram voice support and RAM needs not verified.
- No primary source found for Hermes CVEs after May 2026.

## 4. Custom remote MCP servers as claude.ai connectors (Pro): requirements, Android, scheduled tasks

### Takeaway
Pro (even Free, one connector) can add any remote MCP server, but it must be on the public internet at port 443, reached from Anthropic's cloud; OAuth (DCR/CIMD), API key or no-auth are supported. Once added on web/desktop, it works in the Android app; scheduled tasks include connected connectors by default, though one open report says connectors may not initialize on unattended runs.

### Cited Findings
- Custom connectors are available on Free, Pro, Max, Ultra, Team, Enterprise; "Free users are limited to one custom connector" — [Claude Help: custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)
- Sign-in options: OAuth (Claude's client via CIMD, automatic registration DCR, or own client with redirect `https://claude.ai/api/mcp/auth_callback`), API key (Bearer, other prefix or custom header), or no sign-in; auth server must issue refresh tokens to keep you signed in; to edit a connector you remove and re-add it — [Claude Help](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)
- Claude connects "from Anthropic's cloud infrastructure, not your device ... across every Claude client, including claude.ai, Claude Desktop, Cowork, and the mobile apps"; server must be reachable from Anthropic's IP ranges, on port 443 only; VPN/private networks won't connect unless Anthropic IPs are allowlisted — [Claude Help](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)
- Local MCP servers from `claude_desktop_config.json` are not available in claude.ai or cloud Cowork — [Claude Help](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)
- Security: connectors to unverified services; "Malicious MCP servers may include hidden instructions"; Research mode can call connector tools without further approval, so disable write tools — [Claude Help](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)
- Claude for iOS and Android can use previously configured remote MCP servers; adding new ones must be done on web or desktop (snippet) — [Claude connectors FAQ](https://claude.com/docs/connectors/faq)
- Scheduled tasks (Pro and up): all connected MCP connectors included by default and usable for writes during a run; created at claude.ai/code/routines or `/schedule` (snippets) — [Claude Code docs: web scheduled tasks](https://code.claude.com/docs/en/web-scheduled-tasks), [Claude Code docs: routines](https://code.claude.com/docs/en/routines.md)
- A GitHub issue reports MCP connectors not initialized in scheduled task sessions fired automatically (status unknown) — [anthropics/claude-code#35899](https://github.com/anthropics/claude-code/issues/35899)

### Inferences
- A self-hosted vault endpoint (Vault Cortex or similar) on a VPS or Render with a domain and Let's Encrypt satisfies all requirements; Tailscale-only setups do not work for claude.ai.
- The Telegram user-account MCP should not be exposed this way (see section 1).
- Test the Daily/Weekly scheduled tasks against any new connector before depending on them.

### Gaps
- Transport (Streamable HTTP vs SSE) not stated on the help page; current status of issue #35899 unknown.

## 5. Hosted options with official Claude connectors; Claude memory/projects as archive

### Takeaway
Zero-infra stores already reachable from claude.ai web, Android and Claude Code: Google Drive/Docs (official connectors, can create and edit files, already connected for Nikita and also native to Gemini) and Notion (official hosted MCP at mcp.notion.com, create/edit/search). Claude's memory is a work-focused synthesized profile and should not be the archive; the GitHub project-knowledge sync is read-only into Claude and manual.

### Cited Findings
- Google Drive connector can search, read, create, share, move and trash files; Google limits changes to files the connector did not create; editing Docs/Sheets/Slides live needs the separate Google Docs/Sheets/Slides connectors; approval asked per action outside Auto mode (snippets) — [Claude Help: Google Workspace connectors](https://support.claude.com/en/articles/10166901-use-google-workspace-connectors)
- Notion connector: hosted remote server `https://mcp.notion.com/mcp`, OAuth; "create, edit, search and organize content" — [Claude marketplace: Notion](https://claude.com/marketplace/connectors/notion), [Notion developers: MCP](https://developers.notion.com/guides/mcp/get-started-with-mcp)
- One user report: Notion connector OAuth failed repeatedly after reconnecting from claude.ai mobile (unconfirmed) — [makenotion/notion-mcp-server#268](https://github.com/makenotion/notion-mcp-server/issues/268)
- Claude Marketplace lists more than 2,000 connectors and plugins — [Claude blog: Marketplace](https://claude.com/blog/claude-marketplace)
- GitHub integration for Projects syncs selected files/folders from one branch into project knowledge; "Sync now" pulls changes; no commits/PRs; reports of needing manual sync — [Claude Help: GitHub integration](https://support.claude.com/en/articles/10167454-use-the-github-integration.md), [anthropics/claude-ai-mcp#180](https://github.com/anthropics/claude-ai-mcp/issues/180)
- Claude memory "is designed to focus on work-related topics"; "Claude may not retain imported personal details unrelated to work"; imports "experimental"; stored as extracted entries; export by viewing in Settings or asking Claude to write memories verbatim — [Claude Help: import/export memory](https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude)

### Inferences
- Claude memory/project memory stays the "portrait" layer (as decided 29.10); it is lossy, work-focused and not a document store, so it cannot be the archive.
- Google Drive is the cheapest bridge for the actual EM-106 problem (Gemini answers lost), because both Gemini and Claude reach it natively; the cost is non-markdown files and Google holding personal notes.
- Notion would be another SaaS in the stack, not markdown-native and not local; similar in kind to the tools rejected earlier (Mem, Tana, Reflect).
- Linear documents are also already reachable everywhere via the Linear connector, but mixing an archive into the tracker repeats the clutter problem being cleaned up.
- Observation from this research session (not a web source): the Claude Code session here exposes the account's Google Drive and Google Docs connector tools (create/update file), which suggests claude.ai connectors also reach Claude Code sessions.

### Gaps
- Not verified whether Gemini can write into a specific Drive folder/Doc on command, or whether Keep is reachable by Claude (no Keep connector found).
- Not verified whether the Google Workspace connectors work in the Claude Android app (only general mobile connector support confirmed).

## 6. Twitter/X bookmarks and browser bookmarks into the store

### Takeaway
X has no official bookmark export (vendor claim); available paths are cookie-based Obsidian plugins and local browser extensions that produce markdown with frontmatter. They break when X changes internal IDs and may conflict with X terms; treat as an occasional manual export, not a live pipeline.

### Cited Findings
- Obsidian plugin "X Bookmarks Sync": structured markdown notes, selective import, incremental sync, no API key (uses browser session) (snippet) — [Obsidian community](https://community.obsidian.md/plugins/x-bookmarks-sync)
- Another X bookmarks plugin is "unofficial, cookie-based, personal use"; "X rotates the Bookmarks queryId every few weeks" (snippet) — [Obsidian community](https://community.obsidian.md/plugins/x-bookmarks-to-vault)
- Chrome extensions: XBookmark exports markdown with YAML frontmatter and JSON locally; x-bookmark-to-md scrolls the bookmarks page and zips tweets with an index (snippets) — [Chrome Web Store: XBookmark](https://chromewebstore.google.com/detail/fmhmeljlbkjibmimlgnijjffmjgbabch), [Chrome Web Store: x-bookmark-to-md](https://chromewebstore.google.com/detail/ihggoafcadmpjconbjlieehbapekkhae)
- Circleboom (paid) exports CSV for Obsidian Importer and states X offers no native bookmark export (vendor claim) — [Circleboom blog](https://circleboom.com/blog/how-to-export-twitter-bookmarks-to-obsidian/)
- Browser bookmarks: "floccus bookmarks to markdown" plugin converts Floccus-synced browser bookmarks into markdown (snippet) — [Obsidian community](https://community.obsidian.md/plugins/floccus-bookmarks-to-markdown)

### Inferences
- A one-time export (extension → markdown → inbox folder), then a Claude Code pass to triage, fits "low maintenance" better than a continuous sync.

### Gaps
- Whether these tools work with X's current site in December 2026 and their update dates not verified; Firefox-side equivalents not checked.

## 7. Newer 2026 approaches: Claude Duet, Gemini Notebook, others

### Takeaway
Claude Duet (proactive agent, research preview from 21.10.2026) reads your connected apps and memory but is not itself a store; NotebookLM became Gemini Notebook (16.07.2026), a source-research tool inside Gemini, also not an archive Claude can write. Neither removes the need for one store.

### Cited Findings
- Claude Duet research preview opened 21.10.2026 as a standalone proactive-agent app (iOS, Android, web) for US Pro and Max via waitlist; shares plan usage limits (secondary coverage) — [9to5Mac](https://9to5mac.com/2026/10/21/anthropic-takes-on-chatgpt-dots-and-meta-muse-with-claude-duet/), [Unite.AI](https://unite.ai/anthropic-opens-claude-duet-research-preview-to-us-pro-and-max-users)
- Duet sends a daily brief across connected apps, checks them every few hours, carries over memory, skills and connected apps; onboarding pushes Gmail, Slack, Calendar, Google Drive; asks before sending, paying or signing — [Zapier blog](https://zapier.com/blog/claude-duet/)
- Single report: Duet left research preview on 10.12.2026 and dropped the waitlist in 150+ countries (unverified) — [Let's Data Science](https://letsdatascience.com/news/anthropic-takes-claude-duet-out-of-research-preview-295b501b)
- NotebookLM is now Gemini Notebook (16.07.2026), standalone research tool also inside the Gemini app and Search, with a cloud computer per notebook — [Google blog](https://blog.google/innovation-and-ai/products/gemini-notebook/notebooklm-gemini-notebook/)
- Gemini got project-style notebooks grouping chats, files and instructions (April 2026, AI Ultra/Pro/Plus first) — [TechRepublic](https://www.techrepublic.com/article/news-google-gemini-notebooks-update/)

### Inferences
- Duet can later read the chosen store if it is a connector (Drive or a custom MCP), giving a "what did I conclude" brief for free; it does not need its own setup step now.
- Gemini notebooks can hold Gemini chats per topic, but they stay inside Google and are not a cross-assistant archive.

### Gaps
- No anthropic.com primary announcement of Duet retrieved; whether Duet can use custom connectors not confirmed.

## Objective: comparison and recommendation for one place where conclusions land

### Takeaway
Recommended: a plain markdown vault as the single archive (Obsidian on Arch via Flatpak and on Android), Obsidian Sync ($4/mo) as transport, and one remote MCP endpoint for claude.ai/Android (Vault Cortex in Docker on the planned VPS) added in a second step; Claude Code reads the vault folder directly from day one. Capture goes into an `Inbox/` folder of that vault (Telegram via an allowlisted bot, X/bookmarks via one-time exports). If even this is too much infra now, a single Google Drive folder is the zero-infra fallback, because both Gemini and Claude reach it natively.

### Cited Findings
- claude.ai/Android can only reach remote MCP servers on public HTTPS:443 — [Claude Help](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)
- Vault Cortex gives claude.ai and the Claude mobile app read/write/search over an Obsidian vault via Obsidian Sync in Docker, with OAuth 2.1 — [README](https://raw.githubusercontent.com/aliasunder/vault-cortex/HEAD/README.md)
- Obsidian Sync Standard $4/mo annual — [obsidian.md/sync](https://obsidian.md/sync)
- Basic Memory Cloud $19/mo — [README](https://raw.githubusercontent.com/basicmachines-co/basic-memory/main/README.md)
- Hermes: OS is the only security boundary — [SECURITY.md](https://raw.githubusercontent.com/NousResearch/hermes-agent/main/SECURITY.md)
- Claude memory is work-focused, lossy for personal details — [Claude Help](https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude)
- Google Drive connector can create files; Docs editing via separate connector — [Claude Help](https://support.claude.com/en/articles/10166901-use-google-workspace-connectors)

### Inferences
Comparison (all reach Claude Code; columns: claude.ai web, Android app, cost/month, maintenance, own data format, verdict):

| Option | claude.ai web | Android | Cost | Maintenance | Format / privacy | Verdict |
|---|---|---|---|---|---|---|
| Markdown vault + Obsidian Sync + Vault Cortex on VPS | yes (custom connector) | yes (Obsidian app + Claude app) | ~$4 Sync + ~€5.49 VPS (shared with EM-106 VPS) | medium: one container, domain, OAuth token, updates | markdown, own server, Obsidian on Linux/Android | Recommended end state |
| Same vault, no remote MCP yet | no | Obsidian app only | ~$4 or free (git) | low | markdown, local | Recommended step 1 |
| Google Drive folder (Docs) | yes, official | likely yes (mobile connectors) | free | none | Google Docs, Google holds data | Fallback / bridge for Gemini answers |
| Notion | yes, official | yes (one OAuth issue report) | free tier | none | proprietary blocks, SaaS | Not recommended (another SaaS, like rejected Mem/Tana/Reflect) |
| Basic Memory Cloud | yes | yes | $19 | none | markdown | Too costly for solo budget |
| Basic Memory local | no | no | free | low | markdown | Optional Claude Code memory only |
| Hermes Agent as the store | no (not an MCP server) | via Telegram | VPS + model tokens | high (security posture) | markdown + own memory | Capture front-end later, not the store |
| Claude memory / project memory | yes | yes | in Pro | none | synthesized entries | Portrait only, not archive |
| GitHub repo → project knowledge | read-only, manual sync | read-only | free | low | markdown | Read path only |
| Linear documents | yes | yes | free | none | Linear docs | Keeps archive inside tracker; avoid |
| Telegram user-account MCP | not advisable remotely | — | free | medium | Telegram | Local, read-only, one-off Saved Messages sweep only |

- Order of steps that avoids new restructuring: (1) create the vault with `Inbox/`, `Conclusions/` and nothing else; Claude Code uses it locally; Gemini answers go to it by hand or via the Drive bridge; (2) when the VPS exists, add Vault Cortex as one custom connector; (3) only then consider a Telegram capture bot or Hermes behind Docker, writing into `Inbox/`.
- Everything else (Duet, Gemini Notebook, X exports) reads from or feeds into this one store; none needs to become a second store.

### Gaps
- Vault Cortex is a young single project; no independent security review found. An alternative remote vault MCP was not compared in depth.
- Total effort/time estimates for the VPS setup were not researched.
