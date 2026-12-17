---
name: document-standard
description: Cleans up one of Nikita's Notion documents (Documents database, AI setup included): archives the old version, writes a new version against his document standard, compares old and new so no fact is lost, and shows the change before any write. Use before any edit, cleanup, move or review of a Notion document, and when asked whether a document is in order.
---

# Document standard

A document is read by Nikita and by Claude. It says what is true now, in one place, in as few words as hold every fact.

## Checks

Run every check on the whole document. Each check names its source.

| # | Check | Passes when | Source |
|---|---|---|---|
| C1 | One type | The document holds one type of information: rules, facts, decisions, plans or a log. The type follows from the document's role (who reads it and what points to it), not from its surface. Other material goes to its home: rules → AI setup or a skill; plans and tasks → Linear; change history → the Archive copy; ideas → Notion Inbox | AI setup «Format»; Personal system, axis 3 |
| C2 | Current state | The body says what is true now. No «moved from», «carried over», «added on», «replaces the decision of». A date stays only where the date is the fact: a log entry, a decision, a deadline, a week's progress, when an event happened | AI setup «Format»; [skill best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices), «Avoid time-sensitive information» |
| C3 | Structure | Sections with headings. A table only for tabular data: rows of one kind, each cell a short value. No table rows that hold paragraphs. Rules are one bullet each, grouped under headings | AI setup «Format»; [memory](https://code.claude.com/docs/en/memory), «Write effective instructions» |
| C4 | Order and size | First line: what the document is for. Then the map or the current state. Over 100 lines: a table of contents at the top | AI setup «Size»; skill best practices, «table of contents» |
| C5 | Live references | No EM- or JB- identifiers (now PS- and DEV-), no links to Linear documents, no retired skills, no Claude memory as a home. Each Linear identifier is checked live | [memory](https://code.claude.com/docs/en/memory), «Audit your instruction files» |
| C6 | One place | A rule or fact that has its home elsewhere is replaced by a link to that home, and only if that home holds the same content now | AI setup «One rule, one place»; memory: contradictions are followed «arbitrarily» |
| C7 | No conflict | Nothing contradicts AI setup or Personal system; the most recent decision wins | Account preferences, «Decide yourself» |
| C8 | Same terms | One term per concept, the names AI setup uses: areas Work, Self, Workbench, Life; teams Personal and Development; document titles as in Notion | Skill best practices, «Use consistent terminology» |
| C9 | Concise | Every sentence adds a fact the reader lacks; nothing restated; one fact described once | [Context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents), «smallest set of high-signal tokens» |
| C10 | Rules | Each rule is one plain, neutral, checkable statement. Single incidents are merged into the general rule, not listed one by one | AI setup «Format»; context engineering, «laundry list of edge cases» |
| C11 | Complete | No empty sections, no «to be filled», no placeholders, no pointer to something «not recorded». A gap is filled from a named source or listed for Nikita | Nikita, 17.12 |
| C12 | Properties | Area and Topic are set and match the content | Personal system, axis 2 |

## Writing the new version

- Keep every fact and its meaning. An observation stays an observation; it never becomes an instruction. Invent nothing.
- A fact that a tool can check now (Linear keys, projects, teams, connected connectors and plugins) is checked live and corrected; the correction is listed with its source.
- A text that is pasted somewhere else as is (account preferences, project instructions, CV texts) is copied word for word and never rewritten in this pass. When it is a separate type, it moves to its own sub-page of the document.
- Content is replaced by a link only when the linked page holds the same content now. «See the live settings» is not a home when the settings hold an older text.
- A removed rule that is not clearly superseded goes to «Nikita decides», not to «delete».

## Procedure

1. Fetch the document live. Read the sources that define its role: the pages, skills and instructions that point to it. Read a linked page only when a check needs it, one level deep.
2. Run C1–C12. For each failure note the line and the fix.
3. Write the new version by the rules above.
4. Compare old and new. Every fact and rule of the old version is in exactly one place: kept in the new version, moved (with its new home), deleted (with the reason) or «Nikita decides». Every fact the new version adds has a source.
5. Show Nikita, in this order: the checks table (check | result | line | fix); the comparison tables (moved, deleted, changed in meaning, added, Nikita decides); the new text or a link to the draft.
6. Write only after Nikita's yes that names this document. Then:
   - duplicate the page into the Notion page «Archive» as «<title> (before cleanup)»;
   - write the new version into the same page, so its address and every mention of it stay valid; create sub-pages under it;
   - write each moved fact into its new home in the same step.
7. Fetch the page again, run C1–C12 and the comparison once more, and report what changed in one line.

Texts are written in English.
