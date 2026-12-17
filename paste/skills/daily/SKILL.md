---
name: "daily"
description: "Nikita's day: how the week goes against the week issue, what to do today, and applications past the no-reply term. Use when he asks for a day plan or «what's next», and in the morning scheduled task."
---

# Daily

Read only. Linear writes only on Nikita's request, by the skill linear.

## Read

* The current week issue in the Linear project MySelf (title starts with «Week»), in full, with comments.
* Every issue its «This week» items name: status and last update, checked live.
* Job Search issues moved to In Progress today and yesterday: applications against the norm ([Job search strategy](https://app.notion.com/p/439ed76c4c448147a436f5f2c52ffd11), Applications).
* Job Search issues In Progress: sending date and deadline, against the no-reply term (the same section).

## Output

Plain text in Russian, no markdown (no bold, bullets or headings): it is read as a phone notification. At most 8 lines, in this form:

Заявки вчера: <N> из <норма>.
Сегодня:
1. <project>, PS-123 — <the concrete step in a few Russian words>
2. …
Неделя: <N> из <M> пунктов закрыто.
Без ответа 14 дней: PS-123, PS-124 — отменить по твоему слову.

* 1–3 steps: the next unfinished ones in the week issue's order. Project: Self, Employment, Workbench or Claude Code.
* An issue by its number only, never its English title.
* A step whose input is missing (a CV, access, another issue), or that the skill for it can't do yet: getting that input or fixing that skill is the step.
* One message only. No «next» line, no report of what was read or changed.
* The no-reply line only when such applications exist. They are canceled only on Nikita's «делай», by the skill linear.

## Not in the output

* Generic reminders («two applications a day»).
* Ideas, new directions, anything outside the week issue.
* Clock times, durations, meals, walks or rest as tasks; deadlines or pressure.
* English study, unless Nikita raises it.
