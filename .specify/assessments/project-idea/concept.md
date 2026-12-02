# Concept: One place for match-week decisions and what they mean for each player

- **Slug**: project-idea
- **Created**: 2026-12-02
- **Recommended option**: D — Staged build to a full release, match decisions first (revised 2026-12-02 after the developer's correction)

> **Developer correction, 2026-12-02:**
> - The app is announced to the pilot team only once everything is ready. There is no early pilot with SpielerPlus running alongside.
> - The implementation order (Android first, then backend, then other clients) exists so the developer can build Android depth before expanding to other areas. It is a learning sequence, not a release sequence.
> - During development, a friend on the pilot team gives feedback as each part takes shape. Partial work is reviewed informally; nothing has to be complete for that.
>
> Options A–C below are kept as written for the record. Option D and the revised recommendation reflect the correction.

## Options

### Option A: Use what exists (do nothing, or buy instead of build)

- **Sketch**:
  - The coach starts using the features the team already has. SpielerPlus line-ups and published squad groups go out with a push message, possibly on Premium. Short per-player notes go in WhatsApp ("be ready after halftime if we need width on the right"; "you take corners from the left").
  - The trial runs for a few match weeks, and the developer counts repeated questions before and after.
  - No new software is written.
- **Appetite**: small (days of setup, then a few match weeks of observation).
- **Trade-offs**:
  - **Wins:**
    - It is the cheapest test of the product hypothesis: does a decision communicated once, with intent, make players better prepared?
    - It answers the open question of whether the coach will publish earlier at all.
    - It adds no extra app for the team.
  - **Sacrifices:**
    - It does nothing for goal 1, the developer's learning and portfolio, which ranks highest.
    - It needs the coach's cooperation now, which conflicts with the developer's choice to approach the team only once an MVP exists.
    - "What changed for me" and set-piece roles stay unsupported by any tool.
- **Rabbit holes**: few. The main risk is that the trial never starts, because the coach isn't asked or isn't interested.

### Option B: Match-decision app first, SpielerPlus alongside

- **Sketch**:
  - Players open one Android app and see the current decision for the next match: whether they're selected or on the bench, the formation and their position, shirt number, captain, set-piece takers, and a short personal note from the coach, such as intent for a substitute.
  - Each decision is visibly marked provisional or confirmed.
  - After a late change, a player sees **what changed since they last looked and what it means for them**, including when they open an old notification or come back from being offline.
  - Only the coach, or someone the coach permits, can publish or change a decision.
  - SpielerPlus keeps handling events, attendance and absences during the pilot. The BFV app is untouched.
  - The work follows the brief's order: Android with mock data, then the Kotlin backend, then publishing for the coach on the managers' website.
- **Appetite**: large overall (months). The first slice is medium: about 6–8 weeks to an Android prototype with mock data, per the brief's budget.
- **Trade-offs**:
  - **Wins:**
    - It targets exactly the gap none of the checked products covers (what changed, roles, set pieces, intent).
    - It serves goal 1 directly: late changes, stale views, offline use and old notifications are rich ground for testing and profiling.
    - It matches the brief's candidate workflow and estimates.
    - It keeps the first slice narrow.
  - **Sacrifices:**
    - During the pilot the team uses SpielerPlus, the BFV app, WhatsApp and the new app: one more app, not one fewer.
    - Goal 4, one app replacing SpielerPlus, is postponed.
    - Players on iOS are left out until the iOS client exists.
    - The coach's willingness stays untested until the pilot, 5–7 months in.
- **Rabbit holes**:
  - **Formation editing:** a free-form pitch editor with drag and drop can absorb weeks. A fixed set of formations limits it.
  - **Where the coach publishes before the managers' website exists:** in the brief that website comes late. The coach needs some way to publish for the pilot.
  - **Notifications and staleness:** push delivery, opening old notifications, and offline sync and conflicts are valuable for learning but have no natural end.
  - **Provisional versus confirmed rules:** what is shared when, and what stays personal, can grow into a workflow engine.
  - **Accounts, invites and personal data (GDPR)** for a real pilot.
  - **Feature parity pressure** from players who expect SpielerPlus features to be in the new app as well.

### Option C: Full SpielerPlus replacement from the start

- **Sketch**:
  - One app for all team updates beside the BFV app from the first release: match and training events, thumbs-up/down attendance, illness and holiday absences, plus everything in Option B.
  - The team could drop SpielerPlus as soon as the pilot starts.
- **Appetite**: large, clearly beyond the brief's 5–7 month pilot budget at about 10 hours a week. The evidence can't support a firmer size.
- **Trade-offs**:
  - **Wins:**
    - It reaches goal 4 at once.
    - The team has two apps plus WhatsApp instead of four tools.
    - It gives a stronger pitch for switching.
  - **Sacrifices:**
    - Much of the early work rebuilds commodity features that SpielerPlus, Spond and the BFV app already do well.
    - The distinctive part, decisions and what changed, arrives later.
    - It is several times the scope at the same weekly hours, which threatens goal 4 in the brief's other sense: keeping the project fun.
    - The team still has to give up a working tool for an unproven one.
- **Rabbit holes**: repeating events and series, reminders and response deadlines, absence periods, calendar edge cases, and matching SpielerPlus feature by feature.

### Option D: Staged build to a full release, match decisions first (added after the correction)

- **Sketch**:
  - The released product is the full team-update app beside the BFV app, replacing SpielerPlus, as in Option C. It is built in stages, and nobody on the team is asked to use it until all stages are done.
  - **First, match decisions:** what is described in Option B. Selection and bench, formation and position, shirt number, captain, set-piece takers, a personal note, provisional or confirmed, and "what changed for me". This is built first on Android with mock data, then connected to the Kotlin backend.
  - **How the two stages relate (clarified 2026-12-02):** match decisions always belong to a match, and a match is a kind of event, so they are not independent. The first stage therefore includes only the bare match the decisions attach to: opponent, date, kickoff and venue. It has no training, series, attendance or calendar features. Selection also depends on availability. In the first stage the coach selects without availability in the app. Once attendance exists, selection should draw on it.
  - **Then the team-organisation basics** the team uses SpielerPlus for today: the bare match grows into full events (matches and training, series), thumbs-up/down attendance, illness and holiday absences.
  - **Release scope, fixed by the developer on 2026-12-02:** the Android app, the Kotlin backend, the coach's (managers') website, and the players' website. **iOS comes last, after the release.**
  - **Throughout:** a friend on the pilot team reviews each stage as it takes shape, through screenshots, a demo or a test build. Their feedback steers the next stage.
  - **Coach checkpoint, developer decision 2026-12-02:** once selection and formation work, the developer shows them to the coach and asks what else the coach actually needs. This is a conversation, not the team announcement. It brings the coach's view forward from release to early in the build. The answer reshapes the later stages.
  - **At release:** the developer announces the app to the pilot team, and the pilot measures what `problem.md` defines.
- **Appetite**: large. It is longer than the brief's 5–7 months to a pilot, because the pilot now starts only after the C-level scope is built. The evidence doesn't support a firmer figure. The brief's estimates should be revisited after the first Android workflow, as already planned.
- **Trade-offs**:
  - **Wins:**
    - The team sees one complete app, not one more tool beside SpielerPlus. That makes switching easier to ask for.
    - The learning sequence is protected: Android depth first, then backend, then other clients.
    - Building the distinctive part first keeps the early months on the most interesting engineering.
    - The friend's feedback gives an early user voice without involving the team or the coach.
  - **Sacrifices:**
    - Team-wide feedback arrives only at release. The coach's view comes earlier, at the checkpoint after selection and formation, which limits the risk of building what the coach won't use.
    - The release now includes the players' website. The brief planned only its design, with implementation needing a separate estimate. This adds scope before the announcement, and the brief's timeline doesn't yet account for it.
    - One friend is one player's view, not the coach's.
    - A long build with no release can lose momentum. This is a risk to the brief's "enjoyment" goal.
- **Rabbit holes**:
  - Everything listed under Options B and C.
  - **"Ready" has no fixed edge.** Without a written release scope, the announcement can keep slipping.
  - **The friend's feedback can widen scope** one request at a time, unless it is weighed against the release scope.

## Recommendation

**Option D: a staged build to a full release, with match decisions first and team-organisation basics second. Announce it to the pilot team only when the agreed release scope is complete.**

Why:

- **Goal 1, learning and portfolio:** the order puts the hardest and most interesting engineering first, on a narrow surface that can be specified, tested and measured. That surface covers late changes, the "what changed for me" view, stale and offline states, and old notifications. Each stage still ends in demonstrable, tested work that can be published in the repository.
- **Goal 2, players know before matchday:** the first stage targets the gap the research found nowhere else.
- **Goal 3, coach communicates once:** this becomes possible at release and is measured in the pilot by coach repeat use and duplicate posting.
- **Goal 4, one app instead of SpielerPlus:** this is met at release, as the developer intends.

Three safeguards make D work:

1. **The release scope is now fixed:** Android app, Kotlin backend, coach website, players' website; iOS after release. Record it in the brief, since the brief's order and timeline differ (players' website implemented before release, iOS after it). Hold to it, so "ready" is a finish line.
2. **The coach checkpoint after selection and formation.** Ask the coach what they actually need beside this, and why the squad and formation are shared when they are today. This is where the biggest assumption, that the coach will publish before matchday, first meets reality. Record the answers and let them reshape the later stages before those are specified.
3. **Use the friend deliberately.** After each stage, show it and ask two or three fixed questions. For example: "Could you tell what changed?" and "Would this have saved you a question last week?" Record the answers. They stand in for pilot evidence until release.

## Out of Scope (for the recommended option)

- Anything the BFV app does officially: league table, match participants, scorers, official reports.
- Events, training scheduling, attendance and absences are **out of the first stage only**. Under Option D they are a later stage and are part of the release.
- Team chat or messaging. WhatsApp keeps general conversation.
- Equipment tracking, the kit-washing rota, training or match review, and drill content. These are separate assessments.
- Free-form tactics drawing or animated movements.
- Promising playing time.
- iOS before the release. It comes last, after the pilot announcement. The players' website **is** part of the release.
- The optional RAG or AI experiment.
- Adoption by other teams.
- Real player data in the public repository.

## Assumptions to Validate

- **The coach will publish decisions earlier** than matchday once a tool exists. This is the biggest unknown. Today the formation is shared on matchday, possibly by choice or because availability is known late. It is first tested at the coach checkpoint after selection and formation.
- **The coach is willing to give feedback** at the checkpoint without that counting as the team announcement.
- **The players' website gives iOS players access at release.** The developer moved iOS last, so the website is how iPhone users are reached at first. That assumes a website is good enough for players for the time being.
- **Players value "what changed for me" and their role, set pieces and intent** enough to open a separate app while SpielerPlus and WhatsApp remain.
- **SpielerPlus really lacks** a change view, set-piece roles and per-player notes. This rests on vendor pages and search summaries, not hands-on use.
- ~~The coach has some way to publish in the pilot before the managers' website is built.~~ This was resolved on 2026-12-02: the coach website is part of the release.
- **About 12 testers can be found for a Google Play closed test**, or an organisation account is used. iPhone users join through the players' website.
- **The first slice fits** about 6–8 weeks to an Android prototype at about 10 hours a week, with AI-led implementation. To be checked against elapsed days and hands-on hours.
- ~~Running alongside SpielerPlus during the pilot is acceptable to the team.~~ This was superseded on 2026-12-02: the app is announced only when it can replace SpielerPlus.
- **One friend's feedback is a fair stand-in** for player needs during development. It says nothing about the coach.
- **The release scope can be fixed in advance** and held, so that "ready" is reached within the developer's patience and the brief's enjoyment goal.
- **The team will switch from SpielerPlus at release** if the new app covers events, attendance and absences as well as match decisions.
