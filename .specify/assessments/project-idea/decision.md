# Decision: FC Team Management, staged build to a full release

- **Slug**: project-idea
- **Decided**: 2026-12-02
- **Verdict**: go
- **Artifacts reviewed**: intake.md, research.md, problem.md, concept.md

## Scorecard

| Criterion | Rating | Justification |
|-----------|--------|---------------|
| Problem validity | adequate | The problem is real for this team: the squad is decided in WhatsApp, the formation is known only on matchday, and players ask again. Two players independently report it, matching the brief. The cost to the team is small, and the team has lived with it. |
| Evidence strength | adequate | `research.md` started at "low" overall. Since then a current pilot-team player confirmed the problem, the team's tool use was documented (BFV app, SpielerPlus, WhatsApp), and the competitor gap was checked on fetched BFV-Team-App and Spond pages. The problem's existence and the gap are now supported. Still weak: coach willingness, SpielerPlus's gap (search summaries only), and every pilot baseline. The developer ruled team demand out as a build gate. |
| Value vs. inaction | adequate | Doing nothing costs the team little. Doing nothing costs the developer the anchor problem for the top-ranked goals (learning, portfolio), and the pilot that gives the portfolio observed outcomes. The value rests mainly on goals 1 and 2. |
| Feasibility / appetite | adequate | Option D is credible, and the first stage (match decisions, Android with mock data) fits a medium budget. Overall it is large and longer than the brief's timeline. The release scope now includes the players' website, which has no estimate. The scope is fixed and staged, which keeps it bounded. |
| Strategic fit | strong | It matches the ranked goals exactly: Android depth first, then backend, then other clients, with a real pilot at the end. The constitution is not written yet, so the fit is judged against `PROJECT_BRIEF.md`. |
| Risk posture | adequate | Key risks are identified and partly mitigated. The coach checkpoint after selection and formation tests the biggest assumption early. Friend feedback runs each stage. A fixed release scope stops "ready" from drifting. Not mitigated: a long build before any team use, a possible loss of momentum, and coach adoption, which is only proven at release. |

## Verdict & Rationale

**Go.** The problem is real for the pilot team, and the evidence now supports both its existence and the gap in existing tools: no checked product shows players what changed, their role and set pieces, or a coach's intent. Option D is a credible, staged path that puts the most valuable engineering first and fits the developer's ranked goals, which is where most of the value lies. The remaining unknowns are coach willingness, SpielerPlus's exact features, and pilot baselines. None of them blocks building, because the developer chose to build first and the plan tests them at the coach checkpoint, through friend feedback, and at release. This is a "go" for a learning-first project with one pilot team. It is not a claim that the team will adopt the app.

Conditions attached to the go:

1. Write the release scope and the new order of work into `PROJECT_BRIEF.md` before the first spec.
2. Hold the coach checkpoint once selection and formation work, and record the answers before specifying the later stages.
3. Record the friend's feedback after each stage, using a few fixed questions.
4. Revisit the timeline after the first Android workflow, using elapsed days and hands-on hours.

## If needs-clarification

Not applicable.

## If go — Handoff to `/speckit-specify`

- **Problem**: Players of one amateur team learn match decisions late and in scattered places (selection in WhatsApp, formation on matchday), so they arrive less prepared and the coach answers the same questions repeatedly.
- **Chosen approach**: Option D, a staged build to a full release.
  - **Stage 1, match decisions:** a bare match (opponent, date, kickoff, venue) with selection and bench, formation and position, shirt number, captain, set-piece takers, a personal note, provisional or confirmed status, and "what changed for me", including after an old notification or offline use. Only the coach or a permitted user can publish.
  - **Stage 2, team organisation:** full events (matches, training, series), attendance and absences.
  - **Release:** Android, Kotlin backend, coach website and players' website, announced to the pilot team only when all are ready. iOS comes after release.
  - **Build order:** Android with mock data first, then backend, then websites.
  - **First spec:** the first `/speckit-specify` should cover a narrow first slice of stage 1, for example selection and formation for one match on Android with mock data. Its exact content is decided in specify.
- **In scope / out of scope**:
  - In: the stage 1 and stage 2 content above, and the four release clients.
  - Out: anything the BFV app does officially; chat; equipment, the kit rota, training review and drills; free-form tactics drawing; promised playing time; adoption by other teams; real player data in the repository; the optional AI experiment; iOS before release.
- **Success metrics**:
  - Pilot: repeated questions per match week, when players can see selection, formation and role compared with kickoff, players able to state their role, coach repeat use, duplicate WhatsApp posts, and squad reach.
  - Developer: elapsed days and hands-on hours against the estimates, and at least one case study backed by measurements.
  - Most baselines are unmeasured.
- **Carried-forward open questions**:
  - Why the coach decides in WhatsApp and shares the formation on matchday (coach checkpoint).
  - What players get that SpielerPlus line-ups don't (a hands-on check would settle it).
  - Provisional versus confirmed, and what stays personal.
  - Squad phone split, and 12 testers for a Google Play closed test.
  - Target values for the metrics.
  - GDPR handling of real pilot data.
  - Whether to import fixtures or squads from the BFV app later.
  - Recommended before specify: `/speckit-constitution`, which is still the unfilled template.
