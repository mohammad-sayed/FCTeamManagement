---
name: journey-entry
description: Use after a project milestone (Spec Kit step, merged slice, measurement, pilot result, or new tool) to append a dated entry to JOURNEY.md.
---

# Journey Entry

Append one entry to `JOURNEY.md` describing a milestone that just finished. The file shows interviewers how the project was planned and built over time, so entries must be accurate and public-safe.

## Steps

1. Read `JOURNEY.md`, including the entry template in the HTML comment at the end and the latest entry, so you do not repeat what is already logged.
2. Gather what happened since the latest entry:
   - `git log --oneline` since that entry's date, and the diff summary if needed.
   - New or changed files under `specs/` and `.specify/` (for example a constitution, spec, plan, or tasks file).
   - Test reports, benchmarks, or measurements mentioned in commits or specs.
   - Anything the user says about the step in the conversation.
3. Draft the entry from the template:
   - Date (today's date, `YYYY-MM-DD`) and a short title naming the milestone.
   - Phase: one of Ideation, Setup, Spec, Design, Android, Backend, Web, iOS, Pilot.
   - Bullets for what was done and the decisions made, with the reason for each decision.
   - Tools: only tools actually used in this step.
   - Evidence: relative links to specs, PRs, test reports, or measurements, when they exist.
   - Time: elapsed days and hands-on hours, only if the user gives them. Never estimate them.
   - Outcome: what exists now that did not before.
4. If a tool was used for the first time, add a row to the "Tools at a glance" table with its purpose and first-use date.
5. Insert the entry after the last entry and before the template comment. Do not edit earlier entries unless the user asks.
6. Show the user the entry and ask them to confirm or correct it.

## Rules

- Record what happened, not what was planned. Mark anything still pending as planned.
- Do not invent numbers, dates, or results. If something is unknown, leave it out or ask.
- Keep it public-safe: no real team, player, or place names, no private chat links, no email addresses or secrets.
- Do not decide or describe MVP scope beyond what the user has decided.
- Keep each entry short: about five bullets at most.
