# Idea Intake: FC Team Management (whole concept)

- **Slug**: project-idea
- **Created**: 2026-12-02
- **Source**: repo path `PROJECT_BRIEF.md` (codebase pointer); the repository has no application code yet
- **Type**: new-capability

## Idea (as captured)

Request as given:

> "Have a look into the PROJECT_BRIEF.md file and evaluate the whole idea and concept"

The idea itself, from `PROJECT_BRIEF.md`:

> "This brief captures the idea for a football team management system based on one player's experience at a local amateur team."

> "The product hypothesis is that a coach can communicate a decision once and a player can arrive better prepared because of it. Whether the coach would keep doing this each week remains an open question."

> "**Candidate workflow used for estimating:** a coach publishes a squad and match responsibilities, changes an assignment, and a player can tell what changed and what is expected of them. The MVP decision remains open."

Summary of the brief's contents (recorded, not judged):

- **Ranked goals**: (1) learning depth in Android performance and testing, then a Kotlin backend and other clients; (2) a public portfolio on GitHub; (3) real use by one local team; (4) enjoyment at about 10 hours per week.
- **Problem areas raised**: squad and kit timing; participation and set-piece/captain responsibilities; formations and individual roles; training and match review; equipment tracking; laundry rota.
- **Stated constraints**: public repository with fictional mock data only; Android-only pilot with part of the squad is acceptable; clients pure native (no Kotlin Multiplatform); Ktor backend first, Spring Boot possibly later as a comparison.
- **Intended order**: agree MVP via Spec Kit → Android design → shared behavior → Android with mock data → backend design and implementation → managers' website → iOS on request → players' website design.
- **Working timeline**: AI-led implementation at ~10 h/week; 2–4 weeks to an agreed MVP and design, 6–8 weeks to an Android prototype, 3–4 months to a connected backend, 5–7 months to a one-team pilot, 8–11 months to iOS and player-web design.
- **Prior art named**: BFV-Team-App (squad selection, formations, match reporting) and easy2coach (shareable tactics, animated drills). Neither link was fetched during intake.
- **Optional experiment**: a RAG assistant answering player questions from coach-authored tactical notes.

## Restated

Build a small, multi-client football team management product, Android first with a Kotlin backend, in which a coach of one amateur team publishes match decisions (squad, roles, responsibilities) and players can see what changed and what is expected of them. The project serves primarily as a learning and portfolio vehicle, with a real one-team pilot as a secondary goal.

## Origin & Context

- **Raised by**: The repository owner (solo developer), drawing on their own experience as a player at a local amateur team.
- **Trigger**: Recurring communication friction in the team: squads shared in WhatsApp one or two days before matches, shirt numbers about an hour before kickoff, players asking about their role or about late changes, and repeated "who washes the kit next?" questions. The brief names December 2026 as the illustrative kickoff.
- **Request at intake**: The user asked for an evaluation of the whole idea and concept. Intake records the idea only; the evaluation belongs to the research, define, shape, and decide stages.

## First-Glance Unknowns

- [NEEDS CLARIFICATION: Which single problem area should the first MVP cover? The squad-and-assignment workflow is only the estimation example.]
- [NEEDS CLARIFICATION: In a recent match week, which decisions were made late versus communicated late, and what did players have to ask twice?]
- [NEEDS CLARIFICATION: Would the coach be willing to publish and maintain decisions in the app every week, and does the coach know about or support the project?]
- [NEEDS CLARIFICATION: Which phones does the squad use, and what share of players could join an Android-only pilot?]
- [NEEDS CLARIFICATION: If some players stay on WhatsApp, who absorbs the duplicate posting, and does that change the client order (e.g. an earlier player web view)?]
- [NEEDS CLARIFICATION: What should be shared as provisional, what counts as confirmed, and what should the coach say in person?]
- [NEEDS CLARIFICATION: What does the product offer that BFV-Team-App or easy2coach do not already cover for this team?]
- [NEEDS CLARIFICATION: What observable improvement would count as success for players and for the coach, and how would it be measured during a pilot?]
- [NEEDS CLARIFICATION: Which licence will the public repository use?]
