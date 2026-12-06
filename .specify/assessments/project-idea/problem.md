# Problem Definition: Match-week decisions don't reach players in a usable form

- **Slug**: project-idea
- **Created**: 2026-12-02
- **Updated**: 2026-12-06
- **Inputs used**: intake.md, research.md, `PROJECT_BRIEF.md` (updated 2026-12-02)

> **Correction, 2026-12-06:** late shirt numbers come from the developer's own team. The pilot team's shirt numbers are fixed, so late numbers are not a pilot-team problem. Selection in WhatsApp one or two days before the match, and the formation on matchday, apply to both teams.

## Problem Statement

Players of one adult amateur team in Bavaria don't have one reliable place to learn the coach's match decisions or what those decisions mean for them. Today they learn whether they're selected from WhatsApp one or two days before the match, and the formation and their role only on matchday. When something changes late, they have to piece it together from chat or ask again. As a result they arrive less prepared than they could be, and the coach answers the same questions repeatedly.

This matters now for two reasons. A pilot team is available. The developer also needs a real problem to anchor a learning and portfolio project in Android, a Kotlin backend and testing.

## Affected Users & Stakeholders

- **Users**
  - **Player (selected or on the bench):** finds out late who plays, in what role and formation, and what changed. A substitute gets no sense of when or why to be ready. — [research: pilot-team player and developer, 2026-12-02; `PROJECT_BRIEF.md`]
  - **Coach:** makes the decisions and communicates them across WhatsApp, in person and SpielerPlus. They absorb the repeated questions, and they would carry most of the cost of any new way of working. — [research: `PROJECT_BRIEF.md`] Their own view of the problem is unknown: [NEEDS CLARIFICATION: Does the coach see communicating decisions as a problem at all?]
- **Stakeholders**
  - **Developer (project owner):** owns design and release decisions. Their main interests are learning depth and a public portfolio. Real use by the team ranks third. They will build regardless of team demand. — [research: developer decisions 2026-12-02]
  - **Pilot team as a group:** decides in practice whether to switch from SpielerPlus and WhatsApp. They are to be approached only once an MVP exists. — [research: developer answer 2026-12-02]
  - **Bavarian FA (BFV app):** runs the official layer: table, match participants and scorers. It isn't affected and isn't a decision-maker, but it fixes a boundary. — [research]

## Goals

Ranked as in the brief. When they conflict, the higher one wins.

1. **Developer learning and portfolio:** the problem is a credible, testable scenario, such as late changes, stale or offline views, and old notifications. It should produce measurable engineering evidence: tests in CI, performance baselines, and a reproduced and fixed bug.
2. **Players know before matchday** whether they're selected, their role, and what changed since they last looked, without having to ask.
3. **The coach communicates each decision once,** without having to repeat it or post the same thing in more than one channel.
4. **One team-update place beside the BFV app,** which over time removes the need for SpielerPlus for this team.

## Non-Goals

- Replacing, copying or feeding the BFV app's official functions: league table, match participants, scorers, official match reports.
- Adoption by teams other than the pilot team.
- Promising playing time. The product communicates intent, not guaranteed minutes.
- Settling *why* the coach currently decides late or verbally before building, since the developer has chosen to build first.
- Real player names, contact details or photos in the public repository.
- For this problem definition: equipment tracking, the kit-washing rota, and training or match review. These are separate problems in the brief and can each be assessed later on their own.

## Success Metrics

All baselines come from the pilot team and are currently unmeasured unless stated otherwise.

**Player and coach outcomes, observed during the pilot of about four match weeks:**

- **Repeated questions:** questions per match week about selection, role or changes in WhatsApp or in person. (baseline: unknown; to be counted in one match week before the pilot) [NEEDS CLARIFICATION: target reduction]
- **When players know:** when players can see selection, formation and role, compared with kickoff. (baseline: selection 1–2 days before; formation on matchday. Source: developer and pilot-team player)
- **Players can state their role:** the share of pilot players who can say their role and any set-piece duty before matchday. Qualitative, gathered by asking. (baseline: unknown)
- **Coach repeat use:** match weeks in which the coach publishes decisions through the new place without being prompted, out of the pilot weeks. (baseline: 0) [NEEDS CLARIFICATION: what counts as success, e.g. 3 of 4]
- **Duplicate posting:** match weeks in which the coach also had to post the same decision in WhatsApp. (baseline: every week, since WhatsApp is the only channel)
- **Reach:** the share of the squad who can actually receive updates in the pilot. (baseline: unknown; phone split unknown)

**Developer outcomes:**

- Elapsed days and hands-on hours to reach each milestone in the brief, compared with the estimates. (baseline: the estimates in `PROJECT_BRIEF.md`)
- At least one case study backed by measurements, for example a reproduced stale-decision bug with its regression test, or a before-and-after performance number. (baseline: 0)

## Cost of Inaction

**For the team:** nothing breaks. Selection stays in WhatsApp, the formation stays a matchday conversation, and SpielerPlus keeps handling events and attendance. Players keep arriving with partial knowledge of their role, and the coach keeps answering the same questions each week. This cost is real but small, and it has never been measured. The team has lived with it, and has even left SpielerPlus's own line-up feature unused.

**For the developer:** the project loses its anchor problem and its pilot. The learning goals could be pursued with another domain, but football is the stated motivation, and a real pilot is the source of the portfolio's observed outcomes.

## Open Questions

1. [NEEDS CLARIFICATION: Why does the coach decide in WhatsApp and share the formation only on matchday? Is it habit, convenience, availability known only late, a deliberate choice, or not knowing SpielerPlus can do it? The pilot will show this, but the answer decides whether earlier publication is possible at all.]
2. [NEEDS CLARIFICATION: Does the coach see this as a problem, and would they keep decisions up to date each week?]
3. [NEEDS CLARIFICATION: Replacing SpielerPlus implies events, attendance and absences. Must the first MVP cover these, or can it address match decisions alone while SpielerPlus runs alongside during the pilot? To be settled in shape.]
4. [NEEDS CLARIFICATION: What exactly would players get that SpielerPlus line-ups (possibly Premium) and the BFV app don't give them? Current candidates are "what changed for me", roles and set pieces, and substitute intent. To be confirmed in shape.]
5. [NEEDS CLARIFICATION: What can be shared as provisional, what counts as confirmed, and what should the coach say in person?]
6. [NEEDS CLARIFICATION: Squad phone split, and whether 12 testers can be found for a 14-day Google Play closed test.]
7. [NEEDS CLARIFICATION: Target values for the success metrics: reduction in repeated questions, and coach repeat-use threshold.]
8. [NEEDS CLARIFICATION: How real players' personal data will be handled in the pilot backend (GDPR basis, retention, deletion).]
9. [NEEDS CLARIFICATION: Whether the product should later import fixtures or the squad list from the BFV app, or stay fully separate. This is a backend concern, not for the first MVP.]
