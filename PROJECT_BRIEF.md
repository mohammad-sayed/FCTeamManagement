# FC Team Management

This brief captures the idea for a football team management system based on one player's experience at a local amateur team. It is the starting point for a future Spec Kit discussion. The first MVP, its acceptance criteria, and the technology choices beyond Android and a Kotlin backend are still open. [GitHub Spec Kit](https://github.com/github/spec-kit)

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

## What the evaluation suggests

- **Timing depends on the cause.** If the coach chose the squad on Tuesday and posted it on Friday, software could close the gap. If selection depended on Friday availability, players may benefit more from knowing when to expect a decision.
- **A coach can communicate intent without promising minutes.** For example, “Be ready after halftime if we need width on the right” tells a substitute what to prepare for while leaving room for the match to change.
- **The coach bears much of the adoption cost.** If some players cannot access the Android app, a coach may have to update both the app and WhatsApp. An Android-only trial can reveal whether players understand their instructions. Assessing whether the coach saves work depends on who can actually receive those instructions.
- **Existing products already cover substantial ground.** The Bavarian association's app handles squad selection, formations, and official match reporting. Easy2coach offers shareable tactics and animated drills. Helping each player connect a training exercise to their own match responsibility is a plausible reason to use this product. Evidence so far comes from one team. [BFV-Team-App](https://www.bfv.de/der-bfv/digitalangebote/bfv-team-app/die-bfv-team-app) · [easy2coach tactics](https://www.easy2coach.net/en/tactics/)

## Engineering and career goals

- **Android depth.** Build on experience with Kotlin, Compose, modularization, and application architecture. Strengthen unit, instrumentation, screenshot, and end-to-end testing, along with device profiling and benchmarking. Trace meaningful issues from a report to a verified fix.
- **AI-assisted delivery.** Work as a solo developer steering agents that perform much of the implementation. Use AI for preparation, coding, test design, performance analysis, review, and Google Play submission work. The developer owns design decisions, interprets profiling and test results, and approves releases.
- **Applied AI engineering.** Gain practical experience with agents, subagents, MCP, and Android tooling. A possible retrieval-augmented generation (RAG) experiment is answering player questions from coach-authored tactical notes. Its value would depend on whether answers reflect those notes and acknowledge missing guidance. This is an optional experiment.
- **System architecture.** Extend ownership from Android to the behavior of the whole system. A representative problem is what happens when the coach changes the captain while one player is offline and another opens an old notification.
- **Portfolio.** Use GitHub, LinkedIn, and the CV to show concrete work. A reproduced stale-lineup bug, a regression test, or a measured performance improvement would provide material for a case study. Report team outcomes once observed.

## Intended order of work

1. Agree on the concept and first MVP together using Spec Kit.
2. Design the Android experience. Web and iOS design follow when those platforms enter scope.
3. Design the platform-independent behavior, taking the future backend into account.
4. Implement Android using mock data.
5. Design the backend.
6. Implement the backend in Kotlin and connect Android.
7. Design the managers' website.
8. Implement the managers' website.
9. Implement the iOS application when requested.
10. Design the players' website. Its implementation would need a separate estimate.

## Working timeline with AI-led implementation

The planning assumption is about **10 hours per week of developer attention** for steering, review, testing, and decisions. December 2026 was the illustrative kickoff. All ranges below are **cumulative elapsed time from the actual kickoff**, including earlier milestones. They assume one narrow workflow across the clients. Adding several of the problem areas above would change the estimate.

| Milestone | Elapsed time | Evidence at that point |
|---|---|---|
| MVP agreed, Android designed, shared behavior defined | 2–4 weeks | The coach and developer can explain the workflow, who can publish a decision, and what each player sees when it changes. |
| Android prototype with mock data | 6–8 weeks | The developer can demonstrate the workflow on a device, exercise a late change, and record an initial performance baseline. |
| Android connected to the Kotlin backend | 3–4 months | A permitted user publishes a change, a second device retrieves the current decision, and the build is ready for Google Play testing. |
| Managers' website ready and one-team pilot completed | 5–7 months | A coach can publish independently. Across roughly four match weeks, the team observes repeat use, repeated questions, and duplicate WhatsApp updates. Timing depends on actual fixtures and team participation. |
| iOS implemented and players' website designed | 8–11 months | Android and iOS players can follow the same published decision. The player-web design reflects learning from the pilot. |

For comparison, the earlier estimate with the developer writing most of the code was about 12 weeks to the Android prototype, 6 months to a connected backend, 9 months to the pilot, and 12–14 months for the full sequence. The AI-assisted estimate is the current working assumption. After the first Android workflow, record elapsed days and hands-on hours spent specifying, reviewing, testing, and correcting it. Use that evidence to revise the remaining dates.

## Opening the Spec Kit discussion

**Candidate workflow used for estimating:** a coach publishes a squad and match responsibilities, changes an assignment, and a player can tell what changed and what is expected of them. The MVP decision remains open.

- Walk through one recent match week. Which decisions were made late, which were communicated late, and what did players have to ask twice?
- Which single problem would players care about and the coach willingly keep up to date? What would count as an improvement for each?
- What can be shared as provisional, what counts as confirmed, and what should the coach discuss personally?
- Which phones does the team use? If duplicate posting is central to the pilot and some players cannot access Android, is an earlier player web view worth changing the sequence?
