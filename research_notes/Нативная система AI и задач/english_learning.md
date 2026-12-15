# English learning with AI tools (state as of 15.12.2026)

Scope: English practice for a Russian-speaking junior developer (Arch Linux desktop, Pixel/Android, Claude Pro: claude.ai web + Android app + Claude Code on Linux, heavy voice use, budget-sensitive). Existing pieces: grammar-error table from his own texts (Linear EM-115), idea of a skill «was → now → rule» from sent letters, DuoCards app (cleanup overdue, no public API), idea of Anki + MCP.

Access notes for the report writer: ankiweb.net and ankimcp.ai did not resolve from this research session (network allowlist), so AnkiMCP add-on page (AnkiWeb code 124672614) and the ankimcp.ai site were NOT read directly; facts about them come from the project's GitHub README. DuoCards help/feedback pages and docs.ankiweb.net were seen only as search-result snippets, not opened. Everything on github.com, support.claude.com and code.claude.com was read directly on 15.12.2026.

## Anki + AI: which MCP servers / add-ons exist, maturity, Claude Code on Linux vs claude.ai, AnkiDroid sync

### Takeaway
Anki is the only flashcard system here with a mature, actively maintained MCP ecosystem: the leading option is AnkiMCP (ankimcp/anki-mcp-server, 610 stars, v0.28.0, MIT, 53 tools, read-only mode, plus an Anki add-on that runs the MCP server inside Anki). All Anki MCP servers need desktop Anki running; Claude Code on Linux connects locally with no extra cost, while claude.ai (web/Android) needs a public HTTPS endpoint (AnkiMCP's managed tunnel with login, or unauthenticated ngrok). The phone side is plain AnkiDroid syncing through free AnkiWeb; there is no MCP path that talks to AnkiDroid directly.

### Cited Findings
- **AnkiMCP (ankimcp/anki-mcp-server):** 610 stars, 42 forks; version 0.28.0 per README (no release date shown on the page); MIT license, copyright 2026 — [GitHub ankimcp/anki-mcp-server](https://github.com/ankimcp/anki-mcp-server/)
- AnkiMCP offers two routes: the AnkiMCP add-on (AnkiWeb code 124672614) runs the MCP server inside Anki with no Node.js or AnkiConnect needed; the repo itself is a separate Node.js process that talks to Anki through AnkiConnect. The README recommends the add-on for most setups and calls it "the simpler and better-supported path" for web clients (claude.ai, ChatGPT) — [GitHub ankimcp/anki-mcp-server](https://github.com/ankimcp/anki-mcp-server/)
- AnkiMCP tools (53 total, 42 essential + 11 GUI): create (`addNote`, `addNotes` batch up to 100, `createDeck`, `createModel`), edit (`updateNoteFields`, `changeDeck`, tag and template tools), delete (`deleteNotes` requires `confirmDeletion: true`, `clearUnusedTags`, `deleteMediaFile`), search (`findNotes` with Anki query syntax, `get_cards`, `notesInfo`), review (`get_due_cards`, `present_card`, `rate_card`, `suspend`/`unsuspend`, `setDueDate`, `forgetCards`, `sync`) — [GitHub ankimcp/anki-mcp-server](https://github.com/ankimcp/anki-mcp-server/)
- AnkiMCP read-only mode (`--read-only` / `READ_ONLY=true`) blocks content edits, deck/tag changes and manual rescheduling; rating, suspending and syncing still work — [GitHub ankimcp/anki-mcp-server](https://github.com/ankimcp/anki-mcp-server/)
- AnkiMCP clients: local STDIO (Claude Desktop, Claude Code, Cursor, Cline, Zed, opencode), one-click MCPB bundle for Claude Desktop; claude.ai and ChatGPT are named as cloud clients needing the Tunnel or ngrok option. README gives a Linux config path for Claude Desktop and mentions systemd for the tunnel, but no formal Linux support statement — [GitHub ankimcp/anki-mcp-server](https://github.com/ankimcp/anki-mcp-server/)
- AnkiMCP remote access: `ankimcp --tunnel` opens an outbound WebSocket to a managed tunnel (default `wss://tunnel.ankimcp.ai`) and gets a public URL; login via OAuth 2.0 Device Authorization Grant (`ankimcp --login`); pricing not stated in README. `ankimcp --ngrok` needs your own ngrok authtoken and is unauthenticated ("anyone with the URL can reach your Anki"). Plain HTTP mode (`--port`, default 127.0.0.1:3000) has "No authentication in current version". Tunnel mode serves only the 2025 MCP protocol revision; clients that speak only 2026-07-28 are turned away. Node.js 22.12.0+ needed for the Node route — [GitHub ankimcp/anki-mcp-server](https://github.com/ankimcp/anki-mcp-server/)
- AnkiMCP privacy note: AnkiWeb sync runs directly between Anki and AnkiWeb, outside the server — [GitHub ankimcp/anki-mcp-server](https://github.com/ankimcp/anki-mcp-server/)
- **nietus/anki-mcp:** 44 stars, 13 forks, 40 commits (dates not visible), MIT; 35 tools focused on study analytics: `get_study_overview`, `get_due_cards`, `answer_cards`, `find_leeches`, `get_card_history`, `get_retention_stats`, bulk tools (`add_bulk`, `add_cloze_cards`, `bulk_update_notes`, `find_and_replace`, `delete_notes`), optional TTS audio (needs Azure key), `quiz_me` prompt. Requires Node.js 18+, Anki running, AnkiConnect (code 2055492159). Claude Code install: `claude mcp add anki --scope user -- npx -y github:nietus/anki-mcp`. Only local install methods; no remote/HTTP mode documented; only Windows-specific notes — [GitHub nietus/anki-mcp](https://github.com/nietus/anki-mcp)
- **Other AnkiConnect bridges:** samefarrar/mcp-ankiconnect (due-card counting/fetching, "Help me remember this", installed with `uv`) — [GitHub samefarrar/mcp-ankiconnect](https://github.com/samefarrar/mcp-ankiconnect), [PyPI mcp-ankiconnect](https://pypi.org/project/mcp-ankiconnect/); anki-mcp-server on PyPI (add/import/search/edit notes, `uvx`, setup command that installs AnkiConnect, Claude Desktop/Cowork plugin route) — [PyPI anki-mcp-server](https://pypi.org/project/anki-mcp-server/); several smaller directory-only listings (Clanki etc.) with few setup details — [mcpservers.org Clanki](https://mcpservers.org/servers/jasperket/clanki)
- No official Anki (ankitects) MCP server found in searches — [search results summarised above; e.g. GitHub ankimcp](https://github.com/ankimcp/anki-mcp-server/) (absence claim, not a source statement)
- **claude.ai custom connectors:** available on Free (1 connector), Pro, Max, Ultra, Team, Enterprise; work across claude.ai, Claude Desktop, Cowork and the mobile apps; the connection always comes from Anthropic's cloud; the server must be reachable over the public internet on port 443; servers on private networks/VPN won't connect; local MCP servers from `claude_desktop_config.json` are not available in claude.ai; auth options OAuth, API key, or no sign-in — [Claude Help: custom connectors using remote MCP](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)
- Mobile: previously configured remote connectors can be used from iOS/Android, but new ones are added on web/desktop (per a search-result snippet of the same help article family; the fetched page itself only describes adding on the web) — [Claude Help: custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)
- **AnkiDroid:** no official AnkiConnect for Android; an unofficial reimplementation exists (KamWithK/AnkiconnectAndroid, built for Yomichan-style card mining) — [GitHub KamWithK/AnkiconnectAndroid](https://github.com/KamWithK/AnkiconnectAndroid). AnkiDroid's own developer API (LGPL, for other Android apps to add notes) is a different interface, not AnkiConnect — [AnkiDroid API wiki](https://github-wiki-see.page/m/ankidroid/Anki-Android/wiki/AnkiDroid-API), [ankidroid/apisample](https://github.com/ankidroid/apisample)
- AnkiDroid 2.25 changelog dated 28.09.2026 (FSRS speed-ups, sibling spacing, suspended cards excluded from rescheduling); patch 2.25.3 on 17.10.2026; 2.26 in progress — [AnkiDroid 2.25 changelog](https://forums.ankiweb.net/t/ankidroid-2-25-changelog/71237), [AnkiDroid 2.25.3 changelog](https://forums.ankiweb.net/t/ankidroid-2-25-3-changelog/71492.md) (search snippets; forums host not opened)
- Desktop Anki releases list 26.08 and 26.08.1 (FSRS via fsrs-rs 6.6.1) — [GitHub ankitects/anki releases](https://github.com/ankitects/anki/releases) (search snippet)
- AnkiWeb sync is free; inactive accounts (~6 months) may have data deleted; a sync or study within the window keeps the account active — [Anki manual: Syncing with AnkiWeb](https://docs.ankiweb.net/syncing.html) (search snippet; host not opened). AnkiMobile (iOS) is the paid client ($24.99 in the listing found) — [App Store AnkiMobile](https://apps.apple.com/fi/app/id373493387); AnkiDroid free (secondary source) — [lilachbullock.com](https://www.lilachbullock.com/is-anki-free/)

### Inferences
- For Nikita the only zero-cost, zero-exposure path is: Claude Code on Arch → local MCP (AnkiMCP add-on, or Node server + AnkiConnect) → desktop Anki → AnkiWeb sync → AnkiDroid on the Pixel. The phone stays a pure review device; Claude never needs to reach the phone.
- Using Anki from claude.ai or the Claude Android app requires desktop Anki to be running at home plus a public tunnel. AnkiMCP's managed tunnel is the only authenticated option documented; ngrok/plain HTTP are unauthenticated and should be avoided. The tunnel's MCP-revision limit (2025 only) is a compatibility risk that could not be checked against what claude.ai speaks in December 2026.
- AnkiMCP vs nietus: AnkiMCP is larger (610 vs 44 stars), has read-only mode, deletion confirmation, and an add-on path; nietus adds leech/retention analytics and a `quiz_me` prompt. For card creation + cleanup, AnkiMCP is the safer default; nietus is optional for study analytics.
- Linux: both are npx/uvx or in-Anki add-ons and should run on Arch, but neither README formally lists Linux — treat as "very likely, not documented".

### Gaps
- AnkiMCP add-on page on AnkiWeb (supported Anki versions, last update, rating) and ankimcp.ai (tunnel pricing, limits) could not be opened: hosts blocked in this session.
- Whether the AnkiMCP managed tunnel is free, and whether claude.ai in Dec 2026 still accepts the 2025 MCP revision: not found.
- Release dates for AnkiMCP 0.28.0 and nietus/anki-mcp last commit: not visible on the GitHub pages read.

## DuoCards: export/import options, export to Anki/CSV, is browser automation the only route, what Claude in Chrome can do on Linux

### Takeaway
DuoCards has an official export (browser only, app.duocards.com → cards overview under Memo's Garden → download icon), with user-reported gaps (categories/folders missing); a tiny community CLI, duoload, exports directly to Anki .apkg or JSON (tested June 2025, 2 stars). Export is therefore not the problem — editing/deleting cards inside DuoCards is, and that has no API, so the only automated cleanup inside DuoCards is browser automation. Claude in Chrome works on Pro and is driven from Claude Code on Linux (documented Linux native-messaging path), but cleaning in place is fragile; exporting once and cleaning in Anki is the low-maintenance route.

### Cited Findings
- Official DuoCards answer: export is in the overview of your cards, under Memo's Garden, via the download icon, and works only in a browser at app.duocards.com, not in the mobile app — [DuoCards feedback board: export of cards](https://duocards.userjot.com/board/p/export-of-cards) (search snippet; page not opened)
- User reports (one dated April 2026) that card categories are missing from the export and that it does not show which folder a card is in; an earlier May 2025 reply said there was no export, superseded by later company posts — [DuoCards board: improve the export feature](https://duocards.userjot.com/board/p/improve-the-export-feature), [DuoCards board: export all saved words](https://duocards.userjot.com/board/p/add-an-option-to-export-all-saved-words) (search snippets; exact thread for each claim not verified)
- **duoload** (amarao/duoload): CLI that exports DuoCards to Anki .apkg (fields Front, Back, Example, Tags; tags `duoload_new` / `duoload_learning` / `duoload_known`) or JSON (`word`, `translation`, `example`, `learning_status`); needs the deck ID taken from browser dev tools (Local Storage → `reduxState` → `deckID`); README says tested with DuoCards as of June 2025 on 2k+ words; export only, no edit/delete; 2 stars, no releases; intended only for user-created cards — [GitHub amarao/duoload](https://github.com/amarao/duoload), [docs.rs duoload](https://docs.rs/crate/duoload/latest)
- **Claude in Chrome (extension side panel):** paid plans only (Pro, Max, Ultra, Team, Enterprise); Google Chrome only — "not supported on other Chromium-based web browsers or mobile devices"; starts in "Automatically approve" mode with safety classifiers ("still risky"); supports saved shortcuts and scheduled browser tasks (daily/weekly/monthly/annually) — [Claude Help: Get started with Claude in Chrome](https://support.claude.com/en/articles/12012173-get-started-with-claude-in-chrome). OS support is not stated on that page.
- A search summary of Anthropic pages says the side panel now runs as a Cowork session on Max/Team with Pro getting it gradually — [Claude Help: Claude in Chrome](https://support.claude.com/en/articles/12012173-get-started-with-claude-in-chrome) (from search snippet, not confirmed on the fetched page)
- **Claude Code + Chrome:** `claude --chrome` (or `/chrome` → enable by default); requires extension ≥1.0.36, a direct Anthropic plan (Pro, Max, Ultra, Team, Enterprise) and `/login` (API key/long-lived token disables it); works with Chrome and Edge and also detects Brave, Arc, Vivaldi, Opera; not supported in WSL; documented Linux native-messaging host path `~/.config/google-chrome/NativeMessagingHosts/com.anthropic.claude_code_browser_extension.json`; uses your logged-in browser sessions; pauses on login/CAPTCHA; can extract data to local files (e.g. CSV) and automate repetitive form/data-entry tasks; enabling by default increases context usage; extension service worker can go idle in long sessions ("Reconnect extension") — [Claude Code docs: Use Claude Code with Chrome](https://code.claude.com/docs/en/chrome)
- Conflict: the help-center page says other Chromium browsers are not supported (side panel), while Claude Code docs say Claude Code detects the extension in Brave/Arc/Vivaldi/Opera — [Claude Help](https://support.claude.com/en/articles/12012173-get-started-with-claude-in-chrome) vs [Claude Code docs](https://code.claude.com/docs/en/chrome)

### Inferences
- Browser automation is the only way to delete/edit cards inside DuoCards, but not the only way out: official export (CSV) or duoload (.apkg) gets the data out; cleanup then happens in Anki via MCP (bulk tools, `deleteNotes` with confirmation, `findNotes` queries) — reliable, repeatable, cheap in tokens.
- If he wants to keep DuoCards (e.g. for its app UX), the cleanup route is Claude Code `--chrome` on Linux Google Chrome (not Chromium-only builds for the side panel). Expect it to be slow and token-hungry for thousands of cards (one click path per card) and to need supervision; the extension's scheduled tasks could spread the work over days, which matches the "spare tokens for background jobs" idea in EM-106.
- Keeping both DuoCards and Anki = two sources of truth for vocabulary — the exact clutter pattern he is trying to remove elsewhere.

### Gaps
- Exact CSV columns of the official DuoCards export and whether it includes learning status: not found (help page not opened).
- Whether duoload still works against DuoCards in Dec 2026: untested since June 2025 per README.
- Whether DuoCards has any bulk-delete or reset feature in its web app: not found.
- Claude in Chrome usage caps on Pro and whether the Pro side-panel rollout is complete: not found.

## Claude for language learning: voice mode (Android), grammar-feedback skills, official learning features; Gemini Live as alternative

### Takeaway
Claude has no dedicated language-learning feature; the native building blocks are voice mode (all plans incl. Android, English is fully supported, transcripts saved as text, counts toward plan limits, can use connectors), the claude.ai "Learning" style (Socratic, since Aug 2025), Claude Code output styles (Explanatory/Learning are code-oriented; custom styles are markdown files), and skills — Anthropic's own docs say per-task instructions like a grammar review belong in a skill, not a style. Gemini Live is a free, strong alternative for low-stakes speaking, which saves Claude Pro limits; Google Translate Practice does not cover Russian speakers learning English in the sources found.

### Cited Findings
- **Voice mode:** available on all plans (Free, Pro, Max, Ultra, Team, Enterprise) on Claude Mobile (iOS, Android), Claude Desktop and web; "built to work best from your phone"; non-English languages in beta; set via Settings > Capabilities > Voice > Spoken language (or Settings > General > Voice > Language); you can ask Claude to switch language mid-conversation; push-to-talk available (hands-free is default); voice counts toward regular plan limits; conversations saved as text in chat history, audio not kept by default; voice mode can use connected tools (Gmail, Calendar, Docs, Slack); practice is mentioned only for interviews and important conversations, not language learning; in Cowork and Claude Code only dictation is available, not voice mode — [Claude Help: Use voice mode](https://support.claude.com/en/articles/11101966-use-voice-mode)
- Engadget (July 2026): voice mode supports 14 languages; Claude cannot detect a language switch mid-sentence, so state the switch or change it in Settings — [Engadget: How to use Claude's voice mode](https://www.engadget.com/2231293/how-to-use-claude-voice-mode/). Android Authority (May 2026): Anthropic testing 18 more languages incl. Russian and Ukrainian — [Android Authority](https://androidauthority.com/claude-voice-mode-adding-more-languages-3671980)
- **claude.ai Learning style:** a "Learning" preset in the style dropdown uses a Socratic approach (asks questions, guides step by step); rolled out to all claude.ai users in Aug 2025 (older source, not re-verified for Dec 2026) — [Engadget, Aug 2025](https://www.engadget.com/ai/anthropic-brings-claudes-learning-mode-to-regular-users-and-devs-170018471/)
- **Claude Code output styles (current docs):** built-ins Default, Proactive, Concise, Explanatory (adds `Insight` blocks), Learning (Insights + leaves `TODO(human)` code for you); custom styles are markdown files in `~/.claude/output-styles` or `.claude/output-styles`, can ship in plugins; `/output-style <name>` also works from mobile/web via Remote Control (built-ins only). Docs' own guidance: "Instructions for one kind of task, such as a release checklist or a review procedure" → use a skill; every-response tone/role → output style; must-always-happen → hook — [Claude Code docs: Output styles](https://code.claude.com/docs/en/output-styles)
- No official Anthropic skill or guide for language learning / grammar feedback was found in searches (absence claim) — see [Claude Help: voice mode](https://support.claude.com/en/articles/11101966-use-voice-mode) which lists no language-learning use.
- **Gemini Live:** Google's Nov 2025 update says Gemini Live gives tailored practice (e.g. quizzes, greetings in a target language) — [Google blog: 5 ways to have more natural conversations with Gemini](https://blog.google/products/gemini/gemini-live-audio-updates/); a reviewer found it useful for low-stakes speaking (interruptible, can ask questions) but noted limits — [Android Authority: Gemini Live for a second language](https://www.androidauthority.com/using-gemini-live-for-second-language-3596449); pronunciation coaching is not confirmed by Google's own materials (claim appears only in secondary sources) — [WebProNews](https://www.webpronews.com/googles-gemini-live-ai-powered-revolution-in-language-learning)
- **Google Translate Practice:** experimental since Aug 2025, adaptive listening/speaking exercises; launch pairs for English learners were Spanish, French and Portuguese speakers; expanded to ~20 more countries in Dec 2025 — [Google blog: language learning in Translate](https://blog.google/products/translate/language-learning-live-translate/), [TechCrunch, Aug 2025](https://www.techcrunch.com/2025/08/26/google-translate-takes-on-duolingo-with-new-language-learning-tools/)

### Inferences
- Speaking practice: Claude voice mode on the Pixel in English, push-to-talk, inside a dedicated "English" claude.ai project whose instructions say "after each of my turns, give at most one correction in was → now → rule form" — this reuses his existing project+instructions pattern without new tools. Because transcripts are saved as text, the same error-extraction skill can later be run over a voice session (caveat: speech-to-text may silently "fix" some grammar, so written texts remain the better error source).
- Because voice counts toward Pro limits shared with job-search and Claude Code work, Gemini Live (already used daily, free) is the better place for long casual speaking; Claude is for short, structured feedback tied to his real letters.
- The grammar-from-letters idea fits a skill (per Anthropic's own feature guide), not an output style. It matches his rule "skills are changed only in Claude Code" and his existing account-skill set (application, retrospective) — it can be invoked from the application/retrospective flow on sent letters.
- Claude Code's Learning/Explanatory styles are for code, not English; a custom "English coach" output style is possible but would affect every response in a session — not recommended.

### Gaps
- Exact Dec 2026 voice-mode language list and whether Russian is live (for explanations in Russian): sources conflict (14 languages per Engadget; Russian in testing per Android Authority).
- Whether the claude.ai "Learning" style still exists under that name in Dec 2026: only Aug 2025 sources found.
- Whether Google Translate Practice supports Russian→English by Dec 2026: not found.
- No official Anthropic guidance on language learning found.

## Other AI-native options (spaced repetition with official Claude connectors or MCP servers)

### Takeaway
Outside Anki, the only credible MCP-enabled spaced-repetition tools found are Rember (official MCP server by the vendor) and Mochi (community MCP using Mochi's API key); none appears in Anthropic's connector directory per these sources, and neither has Anki's free sync + free Android app + ecosystem. RemNote had no MCP server in results.

### Cited Findings
- Rember: official server `npx -y @getrember/mcp --api-key=...`; "help me remember this" sends notes to Rember for spaced-repetition review — [mcpservers.org: rember-mcp](https://mcpservers.org/servers/rember/rember-mcp)
- Mochi: community server `@louis030195/mochi-mcp` (MIT), needs `MOCHI_API_KEY`; setup given for Claude Desktop and Claude Code — [LobeHub: mochi-mcp](https://lobehub.com/mcp/louis030195-mochi-mcp)
- No RemNote MCP server found in results — [same search; e.g. LobeHub](https://lobehub.com/mcp/louis030195-mochi-mcp) (absence claim)

### Inferences
- Both alternatives add a paid or API-key-gated vendor and a new app, against his budget and "one place" goals; Anki (free desktop, free AnkiDroid, free AnkiWeb) plus AnkiMCP covers the same "help me remember this" flow.

### Gaps
- Pricing of Rember and of Mochi's API tier, and Android app quality: not researched (out of budget).
- Whether any spaced-repetition app has an official listing in Anthropic's connector directory in Dec 2026: not found.

## Recommended low-maintenance setup that Claude can drive natively

### Takeaway
One vocabulary store (Anki), one error store (a single document fed by one skill), two practice surfaces (AnkiDroid for review, voice for speaking). Retire DuoCards by exporting once instead of cleaning it in place. Claude Code on Linux is the only writer to Anki (local MCP, no tunnel); the phone only reviews. Total extra cost: €0 on top of Claude Pro.

### Cited Findings
- Local MCP from Claude Code is the documented, unauthenticated-exposure-free route; remote use from claude.ai needs a public HTTPS endpoint on port 443 — [GitHub ankimcp/anki-mcp-server](https://github.com/ankimcp/anki-mcp-server/), [Claude Help: custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)
- DuoCards → Anki: official export or duoload .apkg with learning-status tags — [DuoCards board](https://duocards.userjot.com/board/p/export-of-cards), [GitHub amarao/duoload](https://github.com/amarao/duoload)
- AnkiMCP provides bulk add (100/batch), `findNotes`, confirmed `deleteNotes`, `sync` — [GitHub ankimcp/anki-mcp-server](https://github.com/ankimcp/anki-mcp-server/)
- Per-task review procedures belong in a skill — [Claude Code docs: Output styles](https://code.claude.com/docs/en/output-styles)
- Voice mode on Android, transcripts saved, counts toward limits — [Claude Help: voice mode](https://support.claude.com/en/articles/11101966-use-voice-mode)

### Inferences
Comparison of options (Linux + Android + Claude Pro, budget-sensitive):

| Option | Claude can drive it | Cost | Maintenance | Verdict |
|---|---|---|---|---|
| Anki desktop + AnkiMCP (local) + AnkiDroid via AnkiWeb | Yes, from Claude Code (local MCP) | Free | Low: Anki must be open when Claude edits; phone syncs | **Recommended core** |
| Same + AnkiMCP tunnel for claude.ai / Android app | Yes, from claude.ai | Tunnel pricing unknown | Medium: PC must be on, login, protocol-revision risk | Optional later |
| Keep DuoCards, clean via Claude in Chrome | Only through browser clicks | Pro limits/tokens | High, fragile, no API | Not recommended |
| DuoCards export (CSV/duoload) → Anki, then retire DuoCards | One-time | Free | One-time | **Recommended migration** |
| Rember / Mochi + MCP | Yes | API key / likely paid | New app, new account | Not needed |
| Claude voice mode (Android) | Native | In Pro, uses limits | None | Short structured feedback |
| Gemini Live | No (separate app) | Free | None | Long casual speaking |
| Google Translate Practice | No | Free (experimental) | None | Russian→English pair not confirmed |

Suggested steps (each small, one at a time, fitting his "every change costs energy" constraint):
1. Install Anki on Arch + AnkiMCP add-on (or AnkiConnect + `ankimcp` Node server); add it to Claude Code at user scope; start in read-only mode for the first session. Log in to AnkiWeb; install AnkiDroid on the Pixel and sync.
2. Export DuoCards once (official browser export; duoload if learning status matters), import into one deck "English::Vocabulary". In Claude Code, run a cleanup pass with AnkiMCP (dedupe, delete junk with confirmation, fix fields, tag by source). Stop using DuoCards; delete it only after a week of AnkiDroid reviews.
3. Grammar errors: convert EM-115 from an issue into one reference document (matches the 15.12 decision "reference issues become documents"); write one account skill (in Claude Code, with tests, per his rule) e.g. `english-errors`: input = a sent letter, output = new «was → now → rule» rows appended to that document, and for each new rule one Anki cloze card via MCP (when run from Claude Code). Call it from the application/retrospective flow so it runs on letters he already sends, not as a new habit.
4. Speaking: Claude voice mode in an "English" project with a one-line correction rule, used for interview rehearsal; Gemini Live for free-form talk.
5. Daily practice = AnkiDroid reviews only (no Linear issue, no recurring task) — it is a habit, not closable work, consistent with "an issue is closable work only".
- Risk to note: AnkiWeb may delete data of accounts inactive ~6 months; his 10–14-day gaps are far below that.

### Gaps
- No hands-on test of AnkiMCP on Arch or of duoload against the current DuoCards; both should be smoke-tested before committing.
- Token cost of an AnkiMCP bulk cleanup of a few thousand cards in Claude Code on Pro limits: not measured.
