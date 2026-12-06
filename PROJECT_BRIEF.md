# FC Team Management

This brief captures the idea for a football team management system based on one player's experience at a local amateur team. It was the starting point for the Spec Kit assessment, which ended with a "go" in December 2026 ([decision](.specify/assessments/project-idea/decision.md)). The first slice's exact content and acceptance criteria, and the technology choices beyond Android and a Kotlin backend, are still open and are settled in each spec. [GitHub Spec Kit](https://github.com/github/spec-kit)

## Why build it?

A squad list tells a player whether to turn up. The player may still have to ask what role to prepare for, why the team practiced a particular movement, or what changed since the coach sent the list. The product hypothesis is that a coach can communicate a decision once and a player can arrive better prepared because of it. Whether the coach would keep doing this each week remains an open question.

## Goals, ranked

When goals conflict, the higher one wins. The MVP features will be chosen against this list during the Spec Kit discussion.

1. **Learning depth.** Android performance (profiling, benchmarking, baseline profiles, LeakCanary) and testability (unit tests with MockK and Turbine, screenshot, instrumentation, and end-to-end tests). Then a Kotlin backend that closes the loop with the app, then the other clients. A feature earns its place partly by exercising these skills, for example a formation screen worth profiling or offline sync worth testing.
2. **Public portfolio.** The code lives on GitHub and is referenced in the CV and on LinkedIn. That calls for a clear README, architecture notes, CI that runs the tests, and case studies backed by measurements, such as before-and-after numbers or a reproduced bug with its regression test.
3. **Real use by one team.** A pilot with one local team gives real observations to report. Adoption by other teams is not a goal.
4. **Enjoyment.** Football is the motivation. Keep scope small enough that the project stays fun at about 10 hours per week.

What follows from this ranking:

- An Android-only pilot with part of the squad is acceptable. Reaching every player is not required for the learning goals.
- Coach adoption risk does not block the work. A short manual trial, where the coach writes per-player instructions in WhatsApp for a few match weeks, is optional but cheap evidence.
- Because the repository is public, use fictional mock data. Keep real player names, phone numbers, and photos out of the code, screenshots, and commit history, keep secrets out of the repository, and choose a licence.
- Proposed backend order: Ktor first, because it is coroutine-based and fits a Kotlin-focused learning path. Clients stay pure native, with no shared Kotlin Multiplatform module, and agree with the backend on a shared API contract. Spring Boot can follow later as a deliberate comparison rather than in parallel.

## Problems raised

| Area | Player and manager perspectives |
|---|---|
| Squad and kit | The squad is shared in WhatsApp one or two days before a match. Players receive shirt numbers about an hour before kickoff. Managers decide whom to select and communicate changes. |
| Participation and responsibilities | A substitute wants some indication of when or under what circumstances to be ready. Managers assign the captain, penalty takers, corner takers, and free-kick takers. Match circumstances can change those decisions. |
| Formations and roles | Managers choose a formation and weigh its strengths and weaknesses. A player wants to understand their own movement within it, including when to press, cover, make a run, or leave the ball for a teammate. |
| Training and match review | Managers prepare attacking and defensive tactics, explain them in training, and revisit mistakes from past matches. Players want to understand what an exercise is practicing and why it matters on match day. |
| Equipment | Managers need to know what equipment a drill requires and whether it is in storage. The team counts balls, cones, and other items taken to the pitch so it can notice what is missing before leaving. |
| Laundry | Players take turns washing the kit. The team repeatedly asks who is responsible next. |

## How the pilot team works today

Reported by the developer and confirmed by a current player of the pilot team in December 2026.

| Tool | What the team uses it for | Role for this product |
|---|---|---|
| BFV app | The official interface between all teams in the league: current table, players who took part in each match, league and cup scorers. | Stays. It cannot be avoided, and the product does not replace or duplicate it. |
| SpielerPlus | Creating match and training events, thumbs-up/down attendance, and reporting illness or holiday absences. Its line-up and group-publishing features are not used. | To be replaced. The aim is one app for team updates beside the BFV app. |
| WhatsApp | Deciding and announcing who plays in the match. | The gap the product targets. |
| Matchday, in person | Players learn the formation only on matchday, before the match. | The gap the product targets. |

What follows from this:

- The decisions players need before a match (who plays, in which role and formation, and what changed) are not recorded in any app today, although SpielerPlus appears to offer line-ups and published squad groups with a push message, possibly only on Premium.
- Replacing SpielerPlus means the product eventually needs events, attendance and absences as well. Whether the first MVP includes them or runs alongside SpielerPlus during the pilot is decided in the assessment.
- The app is built first and shown to the team afterwards. Team demand is not a gate for building, because learning and the portfolio rank higher. Whether the coach and players adopt it is what the pilot will show.

## What the evaluation suggests

- **Timing depends on the cause.** If the coach chose the squad on Tuesday and posted it on Friday, software could close the gap. If selection depended on Friday availability, players may benefit more from knowing when to expect a decision.
- **A coach can communicate intent without promising minutes.** For example, “Be ready after halftime if we need width on the right” tells a substitute what to prepare for while leaving room for the match to change.
- **The coach bears much of the adoption cost.** If some players cannot access the Android app, a coach may have to update both the app and WhatsApp. An Android-only trial can reveal whether players understand their instructions. Assessing whether the coach saves work depends on who can actually receive those instructions.
- **Existing products already cover substantial ground.** The Bavarian association's app handles squad selection, formations, and official match reporting. SpielerPlus and Spond offer line-ups that can be published to players. Easy2coach offers shareable tactics and animated drills. None of the pages checked in December 2026 shows players what changed after a late edit, set-piece responsibilities, or per-player instructions such as when a substitute should be ready. That gap, and helping each player connect a training exercise to their own match responsibility, is a plausible reason to use this product. Evidence so far comes from one team. [BFV-Team-App](https://www.bfv.de/der-bfv/digitalangebote/bfv-team-app/die-bfv-team-app) · [SpielerPlus](https://www.spielerplus.de/) · [Spond line-ups](https://help.spond.com/app/en/articles/203931-line-up-feature-for-football-matches) · [easy2coach tactics](https://www.easy2coach.net/en/tactics/)

## Engineering and career goals

- **Android depth.** Build on experience with Kotlin, Compose, modularization, and application architecture. Strengthen unit, instrumentation, screenshot, and end-to-end testing, along with device profiling and benchmarking. Trace meaningful issues from a report to a verified fix.
- **AI-assisted delivery.** Work as a solo developer steering agents that perform much of the implementation. Use AI for preparation, coding, test design, performance analysis, review, and Google Play submission work. The developer owns design decisions, interprets profiling and test results, and approves releases.
- **Applied AI engineering.** Gain practical experience with agents, subagents, MCP, and Android tooling. A possible retrieval-augmented generation (RAG) experiment is answering player questions from coach-authored tactical notes. Its value would depend on whether answers reflect those notes and acknowledge missing guidance. This is an optional experiment.
- **System architecture.** Extend ownership from Android to the behavior of the whole system. A representative problem is what happens when the coach changes the captain while one player is offline and another opens an old notification.
- **Portfolio.** Use GitHub, LinkedIn, and the CV to show concrete work. A reproduced stale-lineup bug, a regression test, or a measured performance improvement would provide material for a case study. Report team outcomes once observed.

## Intended order of work

Decided in the December 2026 assessment ([concept](.specify/assessments/project-idea/concept.md), Option D). The build order is a learning sequence: it builds Android depth before moving into other areas. It is not a release sequence.

**Product stages**

- **Stage 1, match decisions:** a bare match (opponent, date, kickoff, venue) with selection and bench, formation and position, shirt number, captain, set-piece takers, a personal note from the coach, provisional or confirmed status, and what changed for each player.
- **Stage 2, team organisation:** full events (matches, training, series), attendance and absences, so the team can drop SpielerPlus.

**Release scope:** the Android app, the Kotlin backend, the managers' (coach) website and the players' website. The app is announced to the pilot team only when all four are ready. iOS comes after the release.

**Order of work**

The features are split into nine slices, listed in [SLICES.md](SLICES.md).

1. Assess the idea and agree on the concept using Spec Kit. *(Done, December 2026.)*
2. Write the project constitution, then specify the first slice of stage 1.
3. Design the Android experience and the platform-independent behavior, taking the future backend into account.
4. Implement slices 1 and 2 (selection and formation) on Android using mock data.
5. **Coach checkpoint:** show selection and formation to the coach, ask what else they need and why decisions are shared when they are today, and adjust the later stages.
6. Implement slices 3 and 4 (what changed, responsibilities) on Android, which completes stage 1.
7. Design and implement the Kotlin backend, connect Android, and add sign-in and player profiles (slice 5).
8. Add stage 2: events, attendance and absences (slices 6 and 7).
9. Design and implement the managers' website (slice 8).
10. Design and implement the players' website (slice 9).
11. Announce the app to the pilot team and run the pilot.
12. Implement the iOS application.

Throughout, a friend on the pilot team reviews each stage as it takes shape and answers a few fixed questions, which are recorded.

## Working timeline with AI-led implementation

The planning assumption is about **10 hours per week of developer attention** for steering, review, testing, and decisions. December 2026 was the illustrative kickoff. All ranges below are **cumulative elapsed time from the actual kickoff**, including earlier milestones. They assume one narrow workflow across the clients. Adding several of the problem areas above would change the estimate.

| Milestone | Elapsed time | Evidence at that point |
|---|---|---|
| Concept agreed, Android designed, shared behavior defined | 2–4 weeks | The developer can explain the workflow, who can publish a decision, and what each player sees when it changes. |
| Stage 1 Android prototype with mock data, coach checkpoint held | 6–8 weeks | The developer can demonstrate the workflow on a device, exercise a late change, and record an initial performance baseline. The coach's feedback is recorded. |
| Android connected to the Kotlin backend | 3–4 months | A permitted user publishes a change, a second device retrieves the current decision, and the build is ready for Google Play testing. |
| Stage 2, managers' website and players' website | not yet estimated | The coach publishes from the website; players follow decisions on Android or the web; events, attendance and absences replace SpielerPlus. |
| Release announced and one-team pilot completed | not yet estimated | Across roughly four match weeks, the team observes repeat use, repeated questions, and duplicate WhatsApp updates. Timing depends on actual fixtures and team participation. |
| iOS implemented | not yet estimated | Android, iOS and web players can follow the same published decision. |

The first three rows keep the original estimates. The release now includes stage 2 and the players' website, which the earlier 5–7 month pilot estimate did not cover, so the later rows are deliberately left unestimated until the first Android workflow gives real numbers.

For comparison, the earlier estimate with the developer writing most of the code was about 12 weeks to the Android prototype, 6 months to a connected backend, 9 months to the pilot, and 12–14 months for the full sequence. The AI-assisted estimate is the current working assumption. After the first Android workflow, record elapsed days and hands-on hours spent specifying, reviewing, testing, and correcting it. Use that evidence to revise the remaining dates.

## Opening the Spec Kit discussion

**Candidate workflow used for estimating:** a coach publishes a squad and match responsibilities, changes an assignment, and a player can tell what changed and what is expected of them. The assessment adopted this as stage 1; the first slice's exact content is decided in its spec.

- Walk through one recent match week. Which decisions were made late, which were communicated late, and what did players have to ask twice?
- Which single problem would players care about and the coach willingly keep up to date? What would count as an improvement for each?
- What can be shared as provisional, what counts as confirmed, and what should the coach discuss personally?
- Which phones does the team use? If duplicate posting is central to the pilot and some players cannot access Android, is an earlier player web view worth changing the sequence?
