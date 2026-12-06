# Feature slices

The order in which features are built, agreed in December 2026. Each slice gives its user something they can see working, and goes through its own Spec Kit specification. This file only says what each slice is for; the rules, acceptance criteria and screens are settled in its spec. The order can change after the coach checkpoint.

## Order

Importance is a judgement based on the [problem definition](.specify/assessments/project-idea/problem.md). The order also follows what each slice depends on and the learning sequence in the [project brief](PROJECT_BRIEF.md).

| # | Slice | Problem it solves | Importance |
|---|---|---|---|
| 1 | Next match and whether I'm selected | Selection is announced only in WhatsApp | Medium; the other match slices build on it |
| 2 | Formation and my position | Players learn the formation only on matchday | High |
| – | **Coach checkpoint** | | |
| 3 | What changed for me | Players piece late changes together from chat | High; the main gap found in existing apps |
| 4 | My responsibilities: captain, set pieces, personal note, match shirt number | Players don't know their duties, and substitutes don't know when to be ready | Medium to high |
| – | **Kotlin backend, connected to Android** | | |
| 5 | Sign-in and my profile | The app needs to know who each player is | Required for real use |
| 6 | Match and training events | Needed to replace SpielerPlus | Lower; SpielerPlus already does this |
| 7 | Attendance and absences | Needed to replace SpielerPlus | Lower; SpielerPlus already does this |
| 8 | Coach website: publish decisions and manage the player list | The coach repeats the same answers | High; placed late because of the learning sequence |
| 9 | Players' website | Players without Android have no access | Medium |
| – | **Release to the pilot team, then iOS** | | |

Slices 1–4 are built on Android with fictional mock data.

## Outlines for slices 1–4

These are starting points for the user flows and wireframes. **When a slice is picked up, the developer and the agent review its outline together before it is specified**, so nothing important is missed.

### 1. Next match and whether I'm selected

One screen showing only the next match, not a calendar or a list of matches.

- **Included:**
  - opponent, date, kickoff and venue
  - the player's own status: starting eleven, bench, not selected, or squad not announced yet
  - the squad list, so players don't need WhatsApp to see who else is playing
- **Not included:** other matches and training (slice 6)

### 2. Formation and my position

- **Included:** the pitch with all eleven players, the player's own position highlighted, and the bench
- **Not included:** editing the formation, tactics drawings

### 3. What changed for me

- **Included:**
  - what is different since the player last looked, with changes that affect them first
  - the last known version when offline
  - an old notification opens the current decision
- **Not included:** a full change history

### 4. My responsibilities

- **Included:** captain, set-piece takers, the coach's note to the player, match shirt number
- **Not included:** replying to the coach, chat

## Decisions that affect several slices

- **No coach features in the Android app.** The coach publishes from the website in slice 8. Until then, mock data includes preset changes, such as a new formation or a starter moving to the bench. A debug-only menu can trigger them for demos and tests.
- **Basic players come first; the profile comes later.** Slice 1 uses mock players with a name, usual position and optional usual shirt number, and treats one of them as signed in. The debug menu can switch between a starter, a substitute and a player who isn't selected.
- **The profile holds what stays the same; the match holds what can change.** Selection, position played, captain and set pieces belong to a match.
- **A match can override the usual shirt number.** The pilot team's numbers are fixed, but other teams assign them for each match. Slice 2 shows the usual number; slice 4 adds the override.
- **Players are added to the backend by the developer** until slice 8 lets the coach manage the list.
