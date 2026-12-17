---
name: document-standard
description: Checks and rewrites one of Nikita's Notion documents (Documents database, AI setup included) against his document standard, and shows the change before any write. Use before any edit, cleanup, move or review of a Notion document, and when asked whether a document is in order.
---

# Document standard

A document is read by Nikita and by Claude. It says what is true now, in one place, in as few words as hold every fact.

## Checks

Run every check on the whole document. Each check names its source.

| # | Check | Passes when | Source |
|---|---|---|---|
| C1 | One type | The document holds one type of information: rules, facts, decisions, plans or a log. Other material goes to its home: rules → AI setup or a skill; plans and tasks → Linear; change history → Linear comments; ideas → Notion Inbox | AI setup «Format»; Personal system, axis 3 |
| C2 | Current state | The body says what is true now. No «moved from», «carried over», «added on», «replaces the decision of». A date stays only where the date is the fact: a log entry, a decision, a deadline, a week's progress | AI setup «Format»; [skill best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices), «Avoid time-sensitive information» |
| C3 | Structure | Sections with headings. A table only for tabular data: rows of one kind, each cell a short value. No table rows that hold paragraphs | AI setup «Format»; [memory](https://code.claude.com/docs/en/memory), «Write effective instructions» |
| C4 | Order and size | First line: what the document is for. Then the current state. Over 100 lines: a table of contents at the top | AI setup «Size»; skill best practices, «table of contents» |
| C5 | Live references | No EM- or JB- identifiers (now PS- and DEV-), no links to Linear documents, no retired skills (job-application, linear-editing, registry as active), no Claude memory as a home. Each Linear identifier is checked live | [memory](https://code.claude.com/docs/en/memory), «Audit your instruction files» |
| C6 | One place | A rule or fact that has its home elsewhere is replaced by a link to that home | AI setup «One rule, one place»; memory: contradictions are followed «arbitrarily» |
| C7 | No conflict | Nothing contradicts AI setup or Personal system; the most recent decision wins | Account preferences, «Decide yourself» |
| C8 | Same terms | One term per concept, the names AI setup uses: areas Work, Self, Workbench, Life; teams Personal and Development; document titles as in Notion | Skill best practices, «Use consistent terminology» |
| C9 | Concise | Every sentence adds a fact the reader lacks; nothing restated; no filler | [Context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents), «smallest set of high-signal tokens» |
| C10 | Rules | Each rule is one plain, neutral, checkable statement. Single incidents are merged into the general rule, not listed one by one | AI setup «Format»; context engineering, «laundry list of edge cases» |
| C11 | Complete | No empty sections, no «to be filled», no placeholders, no pointer to something «not recorded». A gap is either filled from a named source or named as a Linear issue | Nikita, 17.12 |
| C12 | Properties | Area and Topic are set and match the content | Personal system, axis 2 |

## Procedure

1. Fetch the document live. Read a linked page only when a check needs it, one level deep.
2. Run C1–C12. For each failure note the line and the fix.
3. Write the clean version. Keep every fact. Invent nothing. Every fact that leaves the document gets a row: fact → its new home, or «delete» with the reason.
4. Show Nikita, in this order: the checks table (check | result | line | fix), the leaving-facts table, the clean text.
5. Write to Notion only after Nikita's yes that names this document. A fact that moves is written in its new home in the same step.
6. After the write, fetch the document again and run C1–C12 once more. Report what changed in one line.

Texts are written in English.
