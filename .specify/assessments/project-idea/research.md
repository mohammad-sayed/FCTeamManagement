# Idea Research: FC Team Management (whole concept)

- **Slug**: project-idea
- **Created**: 2026-12-02
- **Evidence confidence (overall)**: low

Overall confidence is low. All evidence on demand comes from one player's account of one team. Evidence on prior art is medium: it comes from vendor pages and help centres, read as search-result summaries.

**Method note:** Web evidence was first gathered through a search engine. On 2026-12-02 the developer asked for the competitor apps to be checked, and the BFV-Team-App and Spond pages were then fetched (policy: confirmed-by-user). Each claim below says whether it comes from a fetched page or only from a search summary.

**Developer answers, 2026-12-02:**
- The team plays in Bavaria and already uses the BFV-Team-App.
- A pilot team is available. The developer plans to approach them only once the idea and the MVP are built.
- The squad's phone split is unknown. The developer's priority is Android first, for learning, then iOS to match the team's needs.
- The question about the coach's willingness was left unanswered.

**Update from a pilot-team player, relayed by the developer on 2026-12-02** (this corrects the "uses the BFV-Team-App" answer above):
- The pilot team uses **SpielerPlus**, and only to create events (matches and training), collect thumbs-up/down attendance, and record illness or holiday absences.
- **Who plays in the match is decided and communicated in WhatsApp.**
- **The formation becomes known only on matchday, before kickoff.**
- The developer reports this matches what they experienced themselves earlier.
- **Product boundary, developer decision 2026-12-02:** the aim is **one app for team updates, beside the BFV app, replacing SpielerPlus**, not adding to it. By implication the product would eventually need to cover what the team uses SpielerPlus for today: events, thumbs-up/down attendance, and illness and holiday absences. That is in addition to squad, role and formation decisions.
- **Validation stance, developer decision 2026-12-02:** asking the team first versus building first is seen as a chicken-and-egg problem. The developer will build the app regardless, as it serves the learning and portfolio goals, and will show it to the team afterwards. Team demand is therefore **not a go/no-go gate** for building. It remains open whether the pilot achieves real use (goal 3).
- **BFV app, clarified by the developer on 2026-12-02:** the BFV app remains the official interface between all teams in the league. It holds the current table, the players who took part in each match, and league and cup scorers. It cannot be avoided, and the developer does **not** want to replace it.

## Users & Demand

- The problems come from one player at one local amateur team. The squad is posted in WhatsApp one or two days before a match, and shirt numbers come about an hour before kickoff. Players ask about their role and about what changed. The kit-washing rota gets asked about again and again. — [source: `PROJECT_BRIEF.md`, "Problems raised"] (confidence: medium that this describes the team; low that it generalises; cited)
- These are **stated** problems. No observed behaviour has been recorded: no message counts, repeated-question counts or timings from a real match week. — [source: `PROJECT_BRIEF.md`; no other data in the repo] (confidence: high that this gap exists; cited)
- **A second player confirms the core problem.** A current pilot-team player reports that squad selection happens in WhatsApp and that the formation is known only on matchday. This independently matches the developer's own experience and the brief. Evidence on demand now comes from two people on the same team, which is still second-hand and stated, not observed. — [source: pilot-team player, relayed by the developer 2026-12-02; `PROJECT_BRIEF.md`] (confidence: medium for this team; cited)
- **The team already uses a team app, but only for scheduling and attendance.** SpielerPlus holds events, thumbs-up/down replies, and illness and holiday absences. The decisions players actually need (who plays, in what role, in what formation) never enter any app. — [source: pilot-team player, 2026-12-02] (confidence: medium; cited)
- The pilot team will only be contacted after the MVP exists. Until then, no observed demand or coach feedback will be collected. — [source: developer answer 2026-12-02] (confidence: high; cited)
- The coach's demand is unknown. The brief itself says "Whether the coach would keep doing this each week remains an open question", and that the coach "bears much of the adoption cost". — [source: `PROJECT_BRIEF.md`] (confidence: high that the question is open; cited)
- The developer's own demand is strong and explicit. Learning depth and a public portfolio rank above real use by one team. This lowers the demand bar the product must meet. — [source: `PROJECT_BRIEF.md` "Goals, ranked"; `JOURNEY.md` 2026-11-30 "Idea evaluation"] (confidence: high; cited)
- A University of Münster survey of 1,024 parents and 340 coaches in youth soccer found most parents satisfied with how parents and coaches communicate today. It covers youth soccer and parent–coach communication, not adult squads, and the full text was not read. — [source: cris-portal.uni-muenster.de, publication 192133452] (confidence: low relevance; cited)
- Practitioner sources describe WhatsApp as dominant in grassroots football and valued for being seamless. Vendors argue it falls short for coaching coordination, but their statistics cite no original source. — [source: fourfourtwo.com; teamstats.net] (confidence: low; cited, vendor bias)

## Prior Art

- **Internal:** an earlier idea evaluation on 2026-11-30 concluded "build it as a learning-first portfolio project with one pilot team". It also settled on pure native clients and a Ktor backend. This assessment re-examines that conclusion with sources. — [source: `JOURNEY.md`] (cited)
- **Internal:** there are no specs, a constitution that is still the unfilled template, and only READMEs in the app folders. No earlier attempt at building the product exists. — [source: repository file listing, `.specify/memory/constitution.md`] (cited)
- **BFV-Team-App (Bavarian FA):**
  - The coach sets the matchday squad digitally, swiping each player into "not in squad", "bench" or "starting", and picks the formation.
  - A "Numbers" tab assigns captain and goalkeeper.
  - The line-up transfers to the official electronic match report.
  - Players are imported from the association system and invited by messenger or email.
  - Players reply yes or no to training and matches.
  - Roles: player, coach, co-coach, parent, treasurer.
  - It overlaps directly with the squad and captain parts of the candidate workflow, for teams in Bavaria. — [source: bfv.de BFV-Team-App pages; 2021 coach handout PDF on coco-online.de] (confidence: medium; cited, some sources from 2019–2021)
  - **Fetched first-hand (2026-12-02):**
    - Free, on Android and iOS (iPhone only), version 2.10.x. It is rated 2.7 out of 5 from 201 App Store ratings.
    - The coach decides whether players see only the squad or also the starting eleven before the match, and sets a desired formation.
    - Push messages go to all team members. Training changes are pushed immediately, and match cancellations sync from SpielPLUS.
    - Other features: training invitations with reply deadlines and absences, a team kitty with a fines catalogue, player stats, parent–child accounts, and custom roles.
    - **Not stated on the fetched pages:** push notification for a squad or line-up change, any change history or "what changed" view, set-piece takers, whether players see the formation, per-player instructions or substitute intent, any drill or training content, equipment or kit rota, and a web client.
    - Captain and goalkeeper assignment rests only on the 2021 handout seen as a search summary. The handout PDF could not be read. — [source: bfv.de/der-bfv/digitalangebote/bfv-team-app/die-bfv-team-app; apps.apple.com/DE/app/id1403863269] (confidence: medium–high for what is stated; "not stated" is not proof of absence)
- **SpielerPlus / PlayerPlus (the app the pilot team uses):**
  - A German team-organisation app with events, attendance and absences.
  - It has a formation feature: its Premium page lists "integrate [guest players] into the formation". Premium also adds role permissions, notifications, ad removal, and teams over 30 members.
  - App Store prices seen: about €1.49/month for individual Premium and about €53.99/year for coach Premium for one team. These may be outdated.
  - Whether players can see a formation on the free tier, and whether changes are highlighted, was not found.
  - **Checked further on 2026-12-02.** The developer asked for www.spielerplus.de/en-gb/lp/premium to be read. The site returned HTTP 403 to automated fetching, so the following comes from search summaries of SpielerPlus's own pages:
    - Its support article "How can I create a lineup" says a coach opens an event they created, adds one or more line-ups under "Lineups", saves them, and can edit them later.
    - "Groups in events" lets coaches drag players into groups such as starting eleven and bench. A group stays visible only to coaches until it is published to the team, and publishing offers a "Send push message" option.
    - Creating line-ups and push or email notifications appear in the Premium feature list. The home page advertises line-ups with multiple templates without saying they are Premium-only, so whether players on the free plan get them is unclear.
    - **Not found:** a "what changed" view or change history after a line-up is edited, captain or set-piece roles, per-player instructions, or substitute intent.
  - **So the pilot team's own app already supports publishing a squad, starting eleven and bench with a push message, at least on Premium. The team does not use it.**
  - **The team does not use SpielerPlus for selection or formation, even though the app appears to offer it.** Why is unknown: cost, effort, habit, or the coach not knowing about it. — [source: spielerplus.de/en/premium/onboarding; apps.apple.com/de/app/playerplus/id914253760; support.spielerplus.de; search summaries only, not fetched] (confidence: low–medium)
- **Spond (free, general team app):**
  - Availability requests can carry a reply cut-off, aimed at the "answers the night before" problem.
  - The Matchday Planner shows live availability and fitness notes.
  - A football line-up lives inside each match event: the coach picks a formation, assigns players by position and adds substitutes. Visibility can be limited to invitees or to admins only, and a second line-up can be added, for example for the second half.
  - Messaging and payments are also included.
  - It overlaps directly with squad publication and line-up changes. The search found no evidence that Spond shows players what changed, or gives per-player instructions beyond a position. — [source: help.spond.com articles 203931, 200708, 25743; spond.com blog] (confidence: medium; cited, vendor-reported)
  - **Fetched first-hand (2026-12-02):**
    - Line-ups use pre-made or custom formations and pre-assigned substitutes, with several line-ups allowed per match. Visibility is "All invitees" or "Hosts and administrators".
    - The 2024 launch blog claims coaches can "make last-minute changes … and instantly notify the team". The help article describes no notification mechanism.
    - "Revisit previous line-ups" exists, but that is not a change log.
    - **Not stated:** shirt numbers, captain, set-piece takers, per-player instructions or role notes, a change history or highlight, and training content.
    - The pages date from Aug 2024 to Feb 2025. — [source: help.spond.com/app/en/articles/203931; spond.com/news-and-blog/introducing-the-new-spond-line-up-feature; spond.com/news-and-blog/spond-matchday-planner] (confidence: medium; cited, vendor pages)
- **easy2coach:**
  - Tactics boards and animated drills can be exported as JPEG, PNG or PDF, or embedded in its Team Manager and training app.
  - The line-up can be shared with the team.
  - The coaching staff can edit together.
  - No evidence was found of per-player explanations linking a drill to that player's match role. — [source: easy2coach.net/en/tactics] (confidence: medium; cited, vendor page)
- **Others in the same space:** TeamSnap (line-ups), SportEasy (line-up builder), TeamStats and TeamLinkt (line-ups and team messaging), plus many standalone tactics-board apps. — [source: teamsnap.com; sporteasy.zendesk.com; teamstats.net; teamlinkt.com; apps.apple.com listings] (confidence: medium that they exist; their depth was not checked)
- **Possible gap in existing products (partly checked):** the brief's distinctive angle is an explicit "what changed" view after a late change, intent for substitutes ("be ready after halftime if we need width on the right"), set-piece responsibilities, and linking a training exercise to each player's own match responsibility. None of these appears on the fetched BFV-Team-App and Spond pages, or in the search summaries for easy2coach. Notifying players about a change is claimed by Spond and implied by BFV push messages, so notification alone is **not** a gap. Showing *what* changed and *what it means for me* is the unmet part. Vendor pages may simply leave out a feature. A hands-on check of the BFV-Team-App as a player would settle it. — [source: fetched pages above; remainder ASSUMPTION] (confidence: medium)

## Market & Context

- **What teams use today:** WhatsApp, possibly alongside an association app. It costs nothing, everyone already has it, and it works on both iOS and Android. — [source: `PROJECT_BRIEF.md`; fourfourtwo.com] (confidence: medium)
- **Cost of doing nothing, for the team:** repeated questions and late shirt numbers persist. The size of that cost is unmeasured. — [ASSUMPTION] (confidence: low)
- **Cost of doing nothing, for the developer:** losing the learning and portfolio vehicle. A different domain could serve goals 1 and 2, but football is the stated motivation (goal 4). — [source: `PROJECT_BRIEF.md`] (confidence: high; cited)
- Free, mature general team apps such as Spond lower the chance that any team would switch to a new single-team product. The brief already rules out adoption beyond one team as a goal. — [source: spond.com; `PROJECT_BRIEF.md`] (confidence: medium)

## Data & Constraints

- **Platform split:** Statcounter puts Android at roughly 61–72% of German mobile OS share in mid-2026, so iOS is roughly 27–39%. The monthly figures were inconsistent. The team is in Bavaria, but its own phone split is unknown. If the national split holds, an Android-only pilot would reach about two-thirds of the squad. The developer accepts this: Android comes first for learning, and iOS follows to match the team's needs. — [source: gs.statcounter.com mobile OS share, Germany; developer answer 2026-12-02] (confidence: low for the split; high for the stated priority)
- **Google Play testing rule:** personal developer accounts created after 13 Nov 2023 must run a closed test with at least 12 testers opted in for 14 continuous days before applying for production access. Organisation accounts are exempt. A one-team Android pilot inside a closed test may be enough without ever reaching production. — [source: support.google.com/googleplay/android-developer/answer/14151465] (confidence: high; cited, official)
- **Developer time:** about 10 hours a week. The timeline runs 2–4 weeks to an agreed MVP, 6–8 weeks to an Android prototype, and 5–7 months to the pilot. — [source: `PROJECT_BRIEF.md`] (confidence: medium; these are estimates, not measurements)
- **Privacy:** the repository is public, under Apache-2.0, and uses fictional data only. A real pilot would hold real players' names and contact details on a backend, which brings in GDPR duties (lawful basis, data minimisation, deletion). The brief does not cover this yet. — [source: `JOURNEY.md` 2026-11-30 "Repository and README", `LICENSE`; GDPR point is an ASSUMPTION based on general knowledge] (confidence: medium)
- **The official layer is fixed.** The BFV app is the mandatory official interface: league table, match participants, and league and cup scorers. It stays in use, and replacing or duplicating it is out of scope by the developer's decision. The new app sits beside the BFV app and is meant to replace SpielerPlus. If the switch happens, the team has two apps plus WhatsApp. If SpielerPlus stays during a pilot, players have four tools. Replacing SpielerPlus means matching what the team relies on it for (events, attendance, absences) before the team would drop it. — [source: developer decision 2026-12-02] (confidence: high; cited)
- **Licence:** Apache-2.0. This resolves the licence question left open in the intake. — [source: `JOURNEY.md`, `LICENSE`] (confidence: high; cited)

## Evidence Against the Idea

- **Existing free products already cover most of the candidate workflow.** Spond, free, publishes line-ups by position with visibility control, availability with a cut-off, and messaging. BFV-Team-App covers the squad, starting eleven and formation for Bavarian teams, pushes messages to the team, and feeds the official match report. **The pilot team already uses SpielerPlus, which appears to offer a formation feature, yet selection stays in WhatsApp and the formation stays verbal on matchday.** The barrier may be the coach's habit or timing rather than missing software. If so, a new app meets the same barrier, and it also adds a second app beside SpielerPlus. — [source: help.spond.com; bfv.de; spielerplus.de; pilot-team player 2026-12-02]
- **The coach carries most of the cost, and nothing shows they want it.** Every published decision is extra work for the coach. Players outside the Android pilot still need WhatsApp, so the coach may end up posting twice. — [source: `PROJECT_BRIEF.md`]
- **Demand rests on one person and one team**, and those are stated problems, not observed ones. — [source: `PROJECT_BRIEF.md`]
- **Platform reach is partial.** If the team is in Germany, about a third of players may be on iOS, and the iOS client is 8–11 months away in the plan. — [source: gs.statcounter.com; `PROJECT_BRIEF.md`] (low confidence)
- **The pilot timeline is long compared with the problem.** The real-team pilot lands 5–7 months in. A manual WhatsApp trial could test the product hypothesis within a few match weeks at almost no cost. — [source: `PROJECT_BRIEF.md`]
- **Counterweight, recorded for balance:** most of these points weaken goal 3 (real use) more than goals 1 and 2 (learning and portfolio), which rank higher. A stale-line-up and offline-sync problem remains a credible engineering showcase whether or not the team adopts the app. — [source: `PROJECT_BRIEF.md` "Goals, ranked"]

## Gaps & Open Questions

- Resolved 2026-12-02: the team is in Bavaria. It uses SpielerPlus for events, attendance and absences, and WhatsApp for squad selection. The formation is shared verbally on matchday.
- [NEEDS CLARIFICATION: Why does the coach decide and announce the squad in WhatsApp and the formation only on matchday? Is it habit, convenience, late availability, a deliberate choice, or not knowing SpielerPlus can do it? This decides whether software can help at all.]
- Resolved 2026-12-02: the product aims to be the team's one update app beside the BFV app, replacing SpielerPlus. It will be built first and shown to the team afterwards; team demand is not a gate for building.
- [NEEDS CLARIFICATION: Replacing SpielerPlus implies events, attendance and absences. Must those be in the first MVP, or can the first slice cover squad and role decisions alone, with SpielerPlus running alongside during the pilot? To be settled in define and shape.]
- [NEEDS CLARIFICATION: SpielerPlus line-ups and published groups with push messages already exist, possibly Premium-only. What would the developer's app do that a player cannot get there? Current candidates: "what changed for me", roles and set pieces, substitute intent.]
- Resolved 2026-12-02: the BFV app stays as the official interface (table, match participants, scorers) and will not be replaced.
- [NEEDS CLARIFICATION: Should the product link to or import from the BFV app (fixtures, squad list), or stay fully separate? This affects the backend design later, not the first MVP.]
- [NEEDS CLARIFICATION: In one recent match week, how many messages, repeated questions and late changes were there? This can be recorded from the developer's own player view without contacting the team.]
- [NEEDS CLARIFICATION: Has the coach seen the idea? Would they try a short manual WhatsApp trial of per-player instructions first? This was not answered on 2026-12-02, and the developer prefers to approach the team after the MVP.]
- [NEEDS CLARIFICATION: How many players use Android and how many iOS? Can 12 testers be found for a 14-day Google Play closed test, or is an organisation account needed?]
- [NEEDS CLARIFICATION: Check hands-on, as a player in the BFV-Team-App, what a player sees after a squad change: a notification, a highlight, or nothing. The fetched pages do not say.]
- [NEEDS CLARIFICATION: How will real players' personal data be handled in the pilot backend (GDPR basis, retention, deletion)?]

## Sources

**Fetched 2026-12-02** (policy: confirmed-by-user, at the developer's request to check the apps):

- https://bfv.de/der-bfv/digitalangebote/bfv-team-app/die-bfv-team-app (host: bfv.de): read
- https://apps.apple.com/DE/app/id1403863269 (host: apps.apple.com): read
- https://bfv.de/news/servicethemen/2024/12/bfv-team-app-dein-smartes-tool-fur-perfektes-team-management (host: bfv.de): HTTP 404
- https://78424.coco-online.de/uploads/91871746437773-hIRnETLT/20211015handout-bfv-team-app-fur-trainer.pdf (host: 78424.coco-online.de): downloaded, text not extractable
- https://help.spond.com/app/en/articles/203931-line-up-feature-for-football-matches (host: help.spond.com): read
- https://help.spond.com/en/articles/200708-spond-app-how-to-use-the-line-up-feature-for-football-matches (host: help.spond.com): read, same text as 203931
- https://www.spond.com/news-and-blog/spond-matchday-planner/ (host: www.spond.com): read, truncated
- https://www.spond.com/news-and-blog/introducing-the-new-spond-line-up-feature/ (host: www.spond.com): read, truncated
- https://help.spond.com/en/articles/28547-spond-features-overview (host: help.spond.com): page shell only, no content

**Seen as search-engine results only, not fetched** (hosts off the allowlist):

- https://www.spielerplus.de/en-gb/lp/premium (host: www.spielerplus.de; policy: confirmed-by-user; fetch failed with HTTP 403)
- https://www.spielerplus.de/lp/premium (host: www.spielerplus.de)
- https://support.spielerplus.de/hc/en-us/articles/10849233023249-How-can-I-create-a-lineup (host: support.spielerplus.de)
- https://support.spielerplus.de/hc/de/articles/26162807309201-Wie-erstelle-ich-Gruppen-in-Terminen (host: support.spielerplus.de)
- https://www.spielerplus.de/ (host: www.spielerplus.de)
- https://www.spielerplus.de/en/premium/onboarding/index (host: www.spielerplus.de)
- https://apps.apple.com/de/app/playerplus/id914253760 (host: apps.apple.com)
- https://support.spielerplus.de/hc/en-us/articles/43049869040145-How-can-I-book-TeamPlus-Single-Premium (host: support.spielerplus.de)
- Pilot-team player, conversation relayed by the developer on 2026-12-02 (not a web source)

- https://help.spond.com/en/articles/25743-overview-availability-requests (host: help.spond.com)
- https://www.spond.com/news-and-blog/tools-for-football-team-selection/ (host: www.spond.com)
- https://www.easy2coach.net/en/tactics/ (host: www.easy2coach.net)
- https://teamsnap.com/teams/features/lineups (host: teamsnap.com)
- https://sporteasy.zendesk.com/hc/en-gb/articles/205421772 (host: sporteasy.zendesk.com)
- https://cris-portal.uni-muenster.de/portal/en/publication/192133452 (host: cris-portal.uni-muenster.de)
- https://www.fourfourtwo.com/features/how-whatsapp-changed-football (host: www.fourfourtwo.com)
- https://www.teamstats.net/blog/evaluating-the-best-coaching-apps-for-clubs (host: www.teamstats.net)
- https://gs.statcounter.com/os-market-share/mobile-operating-system/germany (host: gs.statcounter.com)
- https://support.google.com/googleplay/android-developer/answer/14151465 (host: support.google.com)
- Repository: `PROJECT_BRIEF.md`, `JOURNEY.md`, `LICENSE`, `.specify/memory/constitution.md`
