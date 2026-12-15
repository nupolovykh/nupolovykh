# The Gemini and Google layer next to Claude (state as of 15.12.2026)

Method note for the report writer: every page fetch from Google hosts was refused in this session. The refused hosts were developers.google.com, gemini.google and support.google.com, all failing with "host not in the session's allowed network domains". So the Google-owned URLs below were checked only through search-engine snippets of those pages, not by reading the full pages. Third-party claims are marked as such. Items checked only through secondary sources are marked "(secondary)". The Claude-side facts come from the saved Claude Help Center page "Use Google Workspace connectors" (local copy: /tmp/claude-0/s/531353746249/scratchpad/src/gws.html, "Updated today").

## 1. Gemini app as of December 2026: connected apps, memory, Gems, scheduled actions, agent, Live, plans, Georgia

### Takeaway
On his personal account and his Pixel, the free Gemini app can now act as a real capture front end:
- By voice it creates Google Keep notes and lists, and Google Tasks tasks and reminders.
- It remembers past chats, renamed "memories" (free since Feb 2026).
- It runs scheduled prompts.

The most powerful new layers are not free in Georgia:
- "Tasks in Gemini", the 24/7 agent formerly called Spark, is free only in 6 countries. Elsewhere it needs Google AI Pro or Ultra.
- Daily Brief is reported to need a paid plan and to be US-only.
- Notebooks inside the Gemini app started on paid plans.

Gemini's memory is a personal context for answers, not an archive.

### Cited Findings
**Connected apps (Google Workspace app = Keep, Tasks, plus Gmail/Drive/Docs)**
- Gemini's Google Workspace connection covers Keep and Tasks. Once connected, Gemini can add and show tasks, and create and show notes and lists. You can target one app with "@Google Tasks" or "@Google Keep". — [Gemini Help: Connect the Google Workspace app](https://support.google.com/gemini/answer/15229592?hl=en); [Gemini Help: Manage your tasks & workflows](https://support.google.com/gemini/answer/17094507?hl=en)
- Keep commands: "Save this to Keep" or "@Google Keep save this" creates a note. "Create a list in Keep" creates a list. Gemini can also add items to existing Keep lists. — [Gemini Help: Capture your ideas & notes](https://support.google.com/gemini/answer/15230597?hl=en)
- Keep limits: notes and lists work only when Keep Activity is on. Gemini cannot share notes or lists. A note created while Gemini Live runs in the background cannot be undone by Gemini. — [Gemini Help: Capture your ideas & notes](https://support.google.com/gemini/answer/15230597?hl=en)
- Tasks and reminders capture on Android is documented on a separate help page. — [Gemini Help: Capture your tasks & reminders (Android)](https://support.google.com/gemini/answer/15230285?hl=en&co=GENIE.Platform%3DAndroid)
- Sources conflict on how much Gemini can edit:
  - A ClickUp guide says you have to edit or reorganize several tasks at once by hand in Google Tasks. — [ClickUp guide (secondary)](https://clickup.com/blog/how-to-use-gemini-tasks/)
  - Another guide says Gemini's agent can change and delete Google Tasks, including bulk actions without confirmation. — [heysidekick guide (secondary)](https://heysidekick.app/guides/gemini-tasks-vs-google-tasks/)
- Reliability: users report Gemini's Google Tasks voice actions breaking. The workaround is clearing the Google app's storage and cache, and the problem comes back. — [Gemini Community thread](https://support.google.com/gemini/thread/412345455/gemini-google-tasks-broken?hl=en)
- Hands-on reviews describe connecting Keep and Tasks to Gemini as a working capture-and-retrieval loop. One example is asking Gemini to find notes instead of searching Keep by hand. — [Android Police: Keep and Tasks](https://www.androidpolice.com/connected-gemini-google-keep-tasks-fixed-chaotic-workflow/); [Android Police: Keep search](https://www.androidpolice.com/connected-google-keep-to-gemini-never-search-notes-again/)
- Privacy: if Gemini History is on, Gemini history, including data from connected apps, is used to improve Google services. A subset of connected-apps data is reviewed by human reviewers. — [Gemini Help: About personalization with Connected Apps](https://support.google.com/gemini/answer/16836988?hl=en)
- Work and school accounts need Keep Activity on and an admin who allows connected apps. The admin setting is on by default. — [Gemini Help: connected apps with work/school accounts](https://support.google.com/gemini/answer/14959807); [Workspace Admin Help](https://knowledge.workspace.google.com/admin/generative-ai/gemini-app/turn-google-apps-in-gemini-on-or-off)

**Personal Intelligence (Gmail, Photos, YouTube, Search as context)**
- Launched in January 2026 as a US beta. It links Gmail, Photos, YouTube and Search so answers use personal context. It is optional, set under Settings → Personal Intelligence → Connected Apps. Google says Gemini does not train directly on Gmail or Photos content. — [blog.google: Personal Intelligence](https://blog.google/innovation-and-ai/products/gemini-app/personal-intelligence/); [Fortune, 14.01.2026](https://fortune.com/2026/01/14/google-gemini-ai-personal-assistant-gmail-photos-youtube-history-personal-intelligence)
- Sources conflict on the current reach:
  - One guide quotes Google as rolling it out "globally, except EEA, Switzerland, UK, Nigeria". The guide says it is not tied to a paid plan; the gates are country, age, personal account and activity settings. — [plainaidaily (secondary)](https://plainaidaily.com/guides/gemini-personal-intelligence-explained)
  - Another source describes it as US-first, with expansion to US free users on 17.03.2026. — [search summary of aggregators, see the plainaidaily page above and Google's overview](https://gemini.google/md/overview/personal-intelligence/?hl=en-GB)
- Keep is not confirmed as a Personal Intelligence source. Only blogs list it as "future". — [blog.google: Personal Intelligence](https://blog.google/innovation-and-ai/products/gemini-app/personal-intelligence/)

**Memory / past chats / import**
- "Past chats" personalization was extended to free users outside Europe in February 2026. It is switched under Settings → Personal context → "Your past chats with Gemini". — [9to5Google, 26.02.2026](https://9to5google.com/2026/02/26/gemini-past-chats-free/); [Android Headlines, 03.2026](https://www.androidheadlines.com/2026/03/google-gemini-past-chats-feature-free-users-rollout.html); [blog.google: past chats + temporary chats](https://blog.google/products/gemini/temporary-chats-privacy-controls/)
- Google's release notes (March 2026) say "past chats" is being renamed "memories". The same notes say users can import personal context, preferences and full chat history from other AI apps. — [Gemini release notes](https://gemini.google/release-notes/)
- Two import routes from ChatGPT and Claude exist, reported 31.03.2026:
  - "Import memory to Gemini" gives you a prompt to paste into the other assistant. You paste its answer back into Gemini.
  - A full chat ZIP upload makes the imported chats searchable in the side panel.
  - Only prompts and answers come across, not files, attachments or images.
  — [PCWorld](https://www.pcworld.com/article/3100804/google-gemini-can-now-import-your-chatgpt-or-claude-chat-history.html); [gHacks](https://www.ghacks.net/2026/03/31/google-adds-chatgpt-and-claude-import-tools-to-gemini-for-memory-and-chat-history/); [Android Headlines how-to](https://www.androidheadlines.com/2026/03/google-gemini-import-chat-history-memory-how-to.html)
- Import limits and regions:
  - A 5 GB ZIP cap and 5 uploads a day are unconfirmed third-party claims. — [explainx (secondary)](https://explainx.ai/blog/import-chatgpt-claude-chat-history-memory-into-gemini-zip-5gb-privacy-training-guide-2026)
  - Import is reported unavailable in the UK, Switzerland and the EEA. — [Android Headlines how-to](https://www.androidheadlines.com/2026/03/google-gemini-import-chat-history-memory-how-to.html)

**Scheduled actions vs "Tasks in Gemini" (agent) vs Google Tasks (to-do app). These are three different things.**
- Scheduled actions launched in June 2025 for Google AI Pro and Ultra only. — [GSMArena](https://www.gsmarena.com/googles_gemini_now_supports_scheduled_actions-news-68154.php)
- The January 2026 release notes say you can now schedule one-time and recurring actions in the Gemini app. — [Gemini release notes](https://gemini.google/release-notes/)
- Schedules are managed on a "Scheduled" page. A schedule marked complete cannot be edited or resumed, only deleted. — [Gemini Help: Schedules](https://support.google.com/gemini/answer/16316416?hl=en&co=GENIE.Platform%3DDesktop); [Gemini Help: schedules for tasks](https://support.google.com/gemini/answer/17094710)
- Gemini Spark was announced in May 2026 as a 24/7 cloud agent, running on Gemini 3.5 Flash, for long-running and recurring jobs such as a monthly subscription audit of card statements. Daily Brief is a morning digest built from Gmail and Calendar (some sources add Gemini chats). — [Android Authority](https://www.androidauthority.com/google-gemini-neural-expressive-gemini-spark-daily-brief-omni-updates-3668384/); [andrew.ooo (secondary)](https://andrew.ooo/answers/what-is-gemini-daily-brief-overnight-agent-may-2026/)
- Spark was renamed "Tasks" / "Tasks in Gemini". — [Quartz, citing CNBC](https://qz.com/google-gemini-agent-consumer-meta-muse-openai-121426); [layer3labs (secondary)](https://www.layer3labs.io/guides/what-happened-to-gemini-spark)
- On 17.11.2026 Tasks in Gemini became free in Australia, Canada, India, Japan, South Korea and the US:
  - Free use needs age 18+, a personal account and History on.
  - Elsewhere it requires Google AI Pro or Ultra, and it is not offered in the EEA, Switzerland, the UK or Nigeria.
  - At most 15 tasks can run at once.
  - Business calls, Google Pay checkout and Password Manager access start in the US.
  — [theagentlog, 17.11.2026 (secondary)](https://theagentlog.com/updates/2026-11-17-gemini-tasks-free-rollout/); [plainaidaily (secondary)](https://plainaidaily.com/guides/gemini-spark-explained); [enjoy.dev (secondary)](https://enjoy.dev/blog/gemini-tasks-free/)
- Daily Brief is reported to need Google AI Plus or higher and to be US-only. — [plainaidaily (secondary)](https://plainaidaily.com/guides/gemini-personal-intelligence-explained); [Android Authority](https://www.androidauthority.com/google-gemini-neural-expressive-gemini-spark-daily-brief-omni-updates-3668384/)

**Plans**
- Free tier, per one secondary source: Flash-Lite, image generation and editing, Deep Research, Gemini Live, Canvas, Gems, Gemini Notebook, 15 GB storage. — [technologysage (secondary)](https://www.technologysage.com/is-gemini-free/)
- Google AI Pro, per secondary sources: about 4× the free usage limits, a 1M-token context, Gemini in Gmail and Docs, 5 TB storage. Reported prices are $19.99/month (US) and €21.99 (Italy). — [technologysage (secondary)](https://www.technologysage.com/is-gemini-free/); [pasqualepillitteri (secondary)](https://pasqualepillitteri.it/en/news/36687/google-ai-pro-vs-ultra-vs-free-gemini-worth-it); [lilachbullock (secondary)](https://www.lilachbullock.com/google-ai-pro/)

**Availability in Georgia**
- Georgia is on Google's list of countries for the Gemini web app, which covers 230+ countries and territories. — [Gemini Help: Where you can use the Gemini web app](https://support.google.com/gemini/answer/13575153?hl=en)
- The mobile-app page says 150+ countries; its list could not be read down to "G". — [Gemini Help: mobile app availability](https://support.google.com/gemini/answer/14579026?hl=en-ZA)
- Georgia is also listed for the Gemini API and AI Studio. — [ai.google.dev available regions](https://ai.google.dev/gemini-api/docs/available-regions.md.txt)

### Inferences
- For Nikita in Georgia on the free tier, the realistic Gemini feature set is:
  - Voice capture into Keep and Tasks from the Pixel, via the power button or "Hey Google", plus Gemini Live.
  - Past-chats memory.
  - Gems.
  - Deep Research.
  - Personal Intelligence, probably, since Georgia is outside the excluded EEA/CH/UK/NG regions. Not confirmed for Georgia.
- These are paid or not offered for him:
  - Tasks in Gemini (the agent) needs AI Pro in Georgia.
  - Daily Brief is US-only.
  - Gemini notebooks started on paid plans.
  So the "Gemini as a proactive agent" story has the same cost as a second AI subscription. With a tight budget, this duplicates Claude Pro's scheduled tasks and Claude Duet.
- Naming trap to put in the rules: "Tasks in Gemini" (agent jobs) ≠ Google Tasks (the to-do app). A "schedule" in Gemini is not a reminder either.
- Gemini's "memories" is a profile Google keeps for better answers. It is not a store he can review, so conclusions must still be written out to a store. This matches the earlier 29.10 rule "don't build the archive out of AI memory".
- With two Google accounts, Personal Intelligence, memory, Keep and Tasks all bind to one account. Splitting everyday use across two accounts recreates "answers get lost".

### Gaps
- Could not read Google's help pages directly, so these are unchecked:
  - The exact list of Gemini Tasks actions on a personal account: edit, delete, due time, recurring, which list.
  - Whether scheduled actions are now free.
  - Whether Personal Intelligence is enabled in Georgia.
- Calendar read and write from the Gemini app is not covered by any source in this session. It is assumed from the Workspace app connection.
- One third-party review says Gemini-created reminders always land in "My Tasks" and cannot go to another list. I could not pin this to a URL, so it is unverified.
- No official price for Google AI Plus or Pro in Georgia (GEL or USD) was found.

## 2. Google Tasks and Google Keep: capabilities, APIs, MCP servers, whether Claude can reach them

### Takeaway
Since H2 2025, Google Tasks has been the single reminder engine for Keep, Gemini and Calendar.

Google Tasks reaches Claude through an official route: Google's own remote Google Tasks MCP server, reported GA on 24.11.2026. It is added to Claude as a custom connector, with his own Google Cloud OAuth client.

Google Keep has no consumer API and no official MCP server. Only unofficial, reverse-engineered servers exist. Keep is therefore a store that only Gemini and his eyes can reach.

### Cited Findings
**Tasks and Keep features**
- Keep reminders migrated to Google Tasks in the second half of 2025. New reminders are saved as tasks.
  - Location-based reminders can no longer be created or received.
  - The limit is 100,000 tasks.
  - Long reminder titles are shortened.
  - Non-repeating reminders older than a year go to an "Old Google Keep Reminders" list.
  - Reminders can be viewed and completed from Gemini, Keep and Tasks.
  — [Google Tasks Help: Keep reminders in Tasks](https://support.google.com/tasks/answer/16540694?hl=en)
- Google Tasks supports repeating tasks, shared with Google Calendar. To delete one occurrence of a series you must use Calendar; in Tasks the menu offers "Delete all". A series that was stopped cannot be set to repeat again. — [Google Tasks Help: repeating tasks](https://support.google.com/tasks/answer/12132599)
- Tasks API limit: the `due` field "only records date information; the time portion of the timestamp is discarded… It isn't possible to read or write the time that a task is due via the API." Developers have filed issues about this. — [Tasks API reference](https://developers.google.com/tasks/v1/reference/tasks); [Issue Tracker 170143566](https://issuetracker.google.com/issues/170143566); [Issue Tracker 129591245](https://issuetracker.google.com/issues/129591245)

**Official MCP route for Google Tasks**
- Google's Workspace MCP documentation lists a remote Google Tasks MCP server at `https://tasksmcp.googleapis.com/mcp/v1`, using OAuth. — [Google for Developers: Configure the Google Tasks MCP server](https://developers.google.com/workspace/tasks/guides/configure-mcp-server); [Google for Developers: Workspace MCP servers](https://developers.google.com/workspace/guides/configure-mcp-servers)
- It has 9 tools: list, get, create, update, complete, uncomplete, delete, undelete tasks. — [kitetasks (secondary)](https://kitetasks.com/guides/google-tasks-mcp-server)
- The Workspace MCP servers went GA on 24.11.2026. GA covers Gmail, Drive, Docs, Sheets, Slides, Calendar, Chat and Tasks; People stays in Developer Preview. — [dev.to: Workspace MCP GA](https://dev.to/paullovelace/google-workspace-mcp-servers-are-generally-available-and-rest-api-access-for-ai-agents-ends-feb-1-1n43); [Google Cloud Medium: GA, what changed for Claude Code](https://medium.com/google-cloud/google-workspace-mcp-is-generally-available-what-changed-for-claude-code-c0dd0488aa41); [dev.to GDE: deploying with Claude Code](https://dev.to/gde/workspace-mcp-at-general-availability-deploying-and-configuring-it-with-claude-code-12cl)
- Setup and quota: you need an OAuth client in the Google Cloud console with "Use this client for an AI-powered agent" set. Free usage is reported at 5,000 requests/day per project per product. — [dev.to (secondary)](https://dev.to/paullovelace/google-workspace-mcp-servers-are-generally-available-and-rest-api-access-for-ai-agents-ends-feb-1-1n43); [flaviocopes (secondary)](https://flaviocopes.com/google-workspace-mcp/)
- Policy change, reported (secondary): from 01.02.2027, AI agents must use Google's MCP servers or CLI, not the REST APIs. This would affect community Google Tasks MCP servers built on the REST API. — [dev.to (secondary)](https://dev.to/paullovelace/google-workspace-mcp-servers-are-generally-available-and-rest-api-access-for-ai-agents-ends-feb-1-1n43); [flaviocopes (secondary)](https://flaviocopes.com/google-workspace-mcp/)
- Claude can add these servers as custom connectors: the remote MCP URL plus the OAuth client ID and secret under Advanced settings. Claude Pro is enough. There is a "Personal mode" where the OAuth client works only for your own account. — [PortEden (vendor, secondary)](https://porteden.com/blog/google-workspace-mcp-servers/)
- Sources conflict on whether consumer (@gmail.com) accounts can use these servers:
  - Fluxmail says Google's Gmail MCP server works with personal Gmail if you set it up in your own Cloud project. — [Fluxmail (vendor)](https://fluxmail.ai/blog/best-gmail-mcp-servers)
  - Another vendor says it is built for Workspace accounts. — [Keeping (vendor)](https://www.keeping.com/content/google-workspace-mcp/)
- Community Google Tasks MCP servers also exist. — [npm mcp-google-tasks](https://npm.io/package/mcp-google-tasks); [glama: google-tasks-mcp](https://glama.ai/mcp/servers/kotharisaahil/google-tasks-mcp); [bobmatnyc/gworkspace-mcp: Gmail, Calendar, Drive, Docs, Tasks](https://github.com/bobmatnyc/gworkspace-mcp)

**Keep: no official API or MCP route**
- There is no consumer Keep API. The only official Keep API is enterprise-only, behind Workspace admin controls. Keep is absent from Google's remote MCP servers. Claude has no official Keep connector. — [Carly blog (vendor, secondary)](https://www.usecarly.com/blog/claude-google-keep-integration/)
- The unofficial routes:
  - One Keep MCP server uses the Android app's private API through a master token (gkeepapi). — [glama: keep-mcp](https://glama.ai/mcp/servers/mcp-dir/keep-mcp)
  - Another "Keep" server uses Google Tasks as a stand-in for Keep. — [GitHub: grigor-stoyanov/keep-tasks-mcp](https://github.com/grigor-stoyanov/keep-tasks-mcp)

**Claude's built-in Google connectors (official)**
- Gmail, Google Calendar and Google Drive are available on all plans. Docs, Sheets and Slides are separate connectors.
  - Calendar: create, update, delete and recurring events; availability.
  - Gmail: search and read, drafts, send, labels.
  - Drive: search and read, upload, folders. Claude can share, move or trash only files it created.
  - Docs, Sheets and Slides can be edited live beside the chat.
  - Docs added to projects sync from Drive.
  - There is no Tasks or Keep connector in this list.
  — Claude Help Center, "Use Google Workspace connectors" (saved copy: /tmp/claude-0/s/531353746249/scratchpad/src/gws.html)

### Inferences
- **Reach map** (who can read and write what, officially):

| Store | Gemini (Pixel/web) | Claude (claude.ai / Claude Code) |
|---|---|---|
| Google Calendar | native (Workspace app; not re-verified) | built-in connector, full write |
| Gmail | native + Personal Intelligence | built-in connector, read/draft/send |
| Drive / Docs | native read; "Export to Docs" | built-in connectors; read; live edit; Drive changes only its own files |
| Google Tasks | native add/show/complete (voice) | not built-in; official Google Tasks MCP server as a custom connector (own Cloud project + OAuth client) |
| Google Keep | native create/list/add/show | none official; only an unofficial master-token server (security risk) |
| Gemini chats/memory | native | none; Takeout export only |
| Linear / GitHub | none | built-in connectors |

- Consequences:
  - Google Calendar and Google Tasks are the only personal stores that both assistants can reach officially. They are the only Google-side candidates for a store shared by both assistants.
  - Keep is a Gemini-only island, so it cannot be the place where conclusions land if Claude's weekly pass must read them.
- Because the API drops due times, anything Claude reads or writes through Tasks is date-only. Timed reminders should be set by Gemini or by hand, or should be Calendar events.
- Setting up the official Google Tasks MCP server costs a one-time Google Cloud project and OAuth client. That is a small DevOps step that fits his profile, but it is real work. Leave it until the weekly pass actually needs Tasks.

### Gaps
- The official Google Tasks MCP setup page could not be read, because the host was blocked. Unconfirmed:
  - The exact tool list.
  - Whether a free consumer @gmail.com account can use it without Workspace. Sources conflict.
  - Whether claude.ai custom connectors accept its OAuth flow.
  - The 01.02.2027 REST-API policy; only secondary sources report it.
- The Google Tasks feature set (subtasks, starred, lists, no labels or priority) was not re-verified this session.
- No source was found on whether a Keep API for consumers is planned.

## 3. NotebookLM: current features and role for source research

### Takeaway
NotebookLM remains Google's grounded-on-your-sources research tool. In 2026 it merged closer to the Gemini app: a NotebookLM notebook can be a source in Gemini, and Gemini "notebooks" sync with NotebookLM in both directions. The in-app notebooks started on paid plans and on web only.

It fits the role EM-106 already gave it: working through a set of documents. It is not a notes store or a task store.

### Cited Findings
- In January 2026, Workspace users could add a NotebookLM notebook as a source in a Gemini chat via "+". NotebookLM must be turned on. — [Workspace Updates blog, 01.2026](https://workspaceupdates.googleblog.com/2026/01/take-notebooks-further-notebooklm-gemini.html)
- In April 2026 the Gemini app rolled out "notebooks" in the side panel to organize chats and files:
  - They roll out first to Google AI Plus, Pro and Ultra on the web; the mobile app did not have them at launch.
  - Sources sync both ways with NotebookLM.
  — [9to5Google, 08.04.2026](https://9to5google.com/2026/04/08/gemini-app-notebooks/)
- Gemini notebooks accept files, Drive, websites, copied text and public YouTube videos with captions. — [techsifted (secondary)](https://techsifted.com/guides/how-to-use-notebooklm-in-gemini/); [XDA](https://www.xda-developers.com/pair-notebooklm-with-gemini-upgrade-research/)
- Model and outputs:
  - As of June 2026, NotebookLM runs on Gemini 3.5 models.
  - A Data Table output was added in December 2025.
  — [Wikipedia: NotebookLM](https://en.wikipedia.org/wiki/NotebookLM)
- A December 2026 blog reports up to 300 sources per notebook on higher plans and a 1M-token context. This is unverified. — [blog.mean.ceo (secondary)](https://blog.mean.ceo/notebooklm-news-december-2026/)

### Inferences
- Role split for research:
  - NotebookLM is for long-lived source sets: thesis materials (HandyBackup), .NET docs, vacancy-market reading.
  - Claude Projects or Claude Code deep research is for work outputs.
  - The two do not compete for the "where conclusions land" role. NotebookLM answers questions about sources; it does not hold his decisions.
- The bidirectional notebook sync is a paid feature. It is not a reason to buy AI Pro while budget is tight.

### Gaps
- NotebookLM's own blog and help pages for December 2026 were not reached. No official, dated December 2026 feature list was found.
- Free-tier limits for 2026 (notebook count, sources per notebook) are unconfirmed.

## 4. Getting Gemini chats out into a knowledge base (Takeout, activity export)

### Takeaway
There is no clean "export conversations" button for the whole history:
- Google Takeout → My Activity → Gemini Apps gives an activity log, not threads grouped by chat.
- Per answer, "Share & export → Export to Docs" works.
- Workspace accounts need an admin (Vault).

So a past-chat migration is a one-time, messy parsing job. The cheap habit is to export the conclusion at the end of each chat.

### Cited Findings
- Takeout route: Deselect all → My Activity → "All activity data included" → only "Gemini Apps".
  - The plain "Gemini" item exports Gems (configurations), not chats.
  - One community answer disagrees and says the "Gemini" box works.
  — [ownmem (secondary)](https://ownmem.ai/blog/export-gemini-chats); [memex (secondary)](https://memex.li/kb/export-gemini-chat-history/); [Gemini Community thread](https://support.google.com/gemini/thread/418243882/how-to-export-entire-gemini-conversation?hl=en)
- What the export contains:
  - It is an activity record, not grouped into conversations.
  - Only activity saved while the setting was on is included.
  - Workspace chats cannot be reached by personal Takeout; an admin needs Google Vault.
  — [carry.md (secondary)](https://carry.md/blog/export-gemini-chats/); [whychose (secondary)](https://whychose.com/seo/gemini-conversation-export)
- Per response, "Share & export → Export to Docs" creates a Google Doc. — [ownmem (secondary)](https://ownmem.ai/blog/export-gemini-chats)
- The reverse direction exists: ChatGPT or Claude history can be imported into Gemini as ZIP plus memory (see section 1). — [PCWorld](https://www.pcworld.com/article/3100804/google-gemini-can-now-import-your-chatgpt-or-claude-chat-history.html)

### Inferences
- "Move Gemini chats into one knowledge base" from EM-106 is possible, but it is a side project: Takeout, then a parser, then markdown. It should not block the rebuild.
- Going forward, "Export to Docs" or a Keep note at the end of a settled chat is the only zero-cost route.
  - Export to Docs lands in Drive, which Claude can read.
  - Keep does not reach Claude.
- Importing Claude history into Gemini is technically possible, but it would make Gemini a second copy of his work context. That works against "one source of truth". Don't do it.

### Gaps
- Google's own Takeout help page for Gemini Apps (format: HTML or JSON, fields) was not reachable.
- No source says whether "Export to Docs" can append to one running Doc or target a Drive folder, rather than creating a new Doc each time.

## 5. Running two assistants without two sources of truth: role split and connection (recommendation)

### Takeaway
Give Gemini and Google the capture layer, timed reminders, the calendar as the clock, and everyday personal Q&A on the phone. Keep work tracking, decisions and the weekly or daily reviews in Claude, together with Linear or GitHub.

They connect through only two places that both can reach officially: Google Calendar, and Google Docs/Drive. Google Tasks joins later through the official Google Tasks MCP server if needed.

Every item type gets exactly one home:
- Work items go to Linear or GitHub, never to Google Tasks.
- Life errands go to Google Tasks, never to Linear.
- Settled conclusions go to one inbox that the weekly pass reads.

### Cited Findings
- Both assistants can write Calendar officially:
  - Claude's Calendar connector creates, updates and deletes events, including recurring ones. — Claude Help Center "Use Google Workspace connectors" (saved copy: /tmp/claude-0/s/531353746249/scratchpad/src/gws.html)
  - Gemini reaches Workspace apps through the Google Workspace connected app. — [Gemini Help: Connect the Google Workspace app](https://support.google.com/gemini/answer/15229592?hl=en)
- Claude reads Docs and Drive, and Docs added to projects stay synced with Drive. — Claude Help Center "Use Google Workspace connectors" (saved copy: /tmp/claude-0/s/531353746249/scratchpad/src/gws.html)
- Gemini can export an answer to a Google Doc. — [ownmem (secondary)](https://ownmem.ai/blog/export-gemini-chats)
- Keep reminders, Gemini reminders and Calendar tasks all live in Google Tasks now, so there is one reminder store on the Google side. — [Google Tasks Help: Keep reminders in Tasks](https://support.google.com/tasks/answer/16540694?hl=en)
- Claude has no Keep connector, and no official Keep API exists for consumers. — [Carly (vendor, secondary)](https://www.usecarly.com/blog/claude-google-keep-integration/)
- Google Tasks is reachable by agents through Google's official Google Tasks MCP server. — [Google for Developers: Configure the Google Tasks MCP server](https://developers.google.com/workspace/tasks/guides/configure-mcp-server)
- "Tasks in Gemini" (the agent) is paid in Georgia (Google AI Pro), and Daily Brief is reported US-only. — [theagentlog (secondary)](https://theagentlog.com/updates/2026-11-17-gemini-tasks-free-rollout/); [plainaidaily (secondary)](https://plainaidaily.com/guides/gemini-personal-intelligence-explained)

### Inferences
**Layer split.** These are recommendations derived from the findings above, not sourced advice.

| Layer | Owner | Why |
|---|---|---|
| Quick capture on the phone, by voice | Gemini on the Pixel | Native, free, one press; writes to Keep and Tasks |
| Reminders with a time (life) | Google Tasks, set via Gemini or Calendar | The single Google reminder engine since 2025; the API drops time, so Claude should not own timed reminders |
| Calendar (time-bound events, interviews) | Google Calendar | Both assistants write it officially; the "Ideas" item "interview invites → Calendar" fits the Claude Gmail and Calendar connectors |
| Everyday and personal Q&A (shopping, health, home, travel, Google-data questions) | Gemini (one Google account), with memories and Personal Intelligence | Free; personal context from Gmail, Photos and YouTube; voice through Live |
| Work: job search, development, the week plan, decisions | Claude, with Linear or GitHub | Already the system of record; Gemini has no Linear or GitHub access |
| Settled conclusions from Gemini chats | One "Inbox" store that Claude can read | Avoids a Gemini-only island |
| Source research on document sets | NotebookLM (free) | As EM-106 already decided |
| Long-term archive and knowledge | Not Gemini memory, and not Claude memory | Memory is a profile, not an archive (rule from 29.10); left to the notes tool chosen in EM-106 |

**Change to the capture flow.** Replace "Gemini → 3-line summary → Keep" with:
- If it is actionable: "add to my tasks …" goes to Google Tasks "My Tasks".
- If it is a conclusion: "Export to Docs" or a short note appended to one Google Doc "Inbox", in a known Drive folder.

Claude's weekly skill reads that Doc through the Drive or Docs connector. It then moves items to Linear (work) or Google Tasks (life), or to the archive. Keep stays only for shopping lists and checklists that never need Claude, or is dropped.

**Rules against duplicates:**
1. One Google account for Gemini, Tasks, Calendar and Keep. The second account is for logins only.
2. Each item type lives in exactly one store; copying between stores counts as moving, never mirroring.
3. Gemini never holds work tasks, and Claude never holds life reminders.
4. Gemini memory and Claude memory are profiles only. Neither is a store of record.
5. Don't import Claude history into Gemini.

**Phasing that matches "the setup is closed for good" and the energy constraint:**
- Phase 0, now: the free capture flow above, with no new subscriptions.
- Phase 1, only when the weekly pass needs to see life tasks: add the official Google Tasks MCP server to Claude as a custom connector (own Cloud project + OAuth client). It doubles as a small DevOps exercise.
- Skip for now: Google AI Pro (it duplicates Claude Pro, and its agent costs money in Georgia), Gemini notebooks, chat import, and unofficial Keep servers. The Keep servers use a master token and would be a security risk.

**Where Gemini and Google could replace Linear:** only for life errands. Google Tasks has no projects, statuses, cycles or documents, and it drops due times through its API. It cannot replace Linear or GitHub for the Job Search pipeline or EmployMe. This follows from the API and Help findings in section 2.

### Gaps
- No official Google or Anthropic guidance was found on running two assistants side by side: hand-offs, one inbox, avoiding duplicate stores. The rules above are inference.
- These were not verified:
  - Whether Gemini can append to an existing Google Doc by voice, rather than only creating a new Doc through export.
  - Whether Claude Duet (proactive agent) reads Google Calendar or Gmail in a way that overlaps Daily Brief. Claude Duet is out of scope here; see the context file.
- Georgia-specific availability of Personal Intelligence and of free scheduled actions is unconfirmed, because Google's help pages were blocked. Check in the app: Settings → Personal Intelligence and Settings → Scheduled.
