# FC Team Management

Read [the project brief](PROJECT_BRIEF.md) before proposing changes. It records the team's reported problems, the product hypothesis, the intended delivery sequence, and the assumptions behind the estimates.

## Current work

Start with the Spec Kit discussion. Walk through a recent match week with the user, identify one decision the coach would keep up to date, and agree on what improvement the coach and players could observe. Squad publication and assignment changes are the example used for estimation. Confirm the first MVP and its acceptance criteria with the user before implementation.

## Delivery guidance

- Design the Android experience and shared behavior first. For the chosen workflow, describe who can publish a decision and what players see after a late change, including when opening an old notification or returning from offline use.
- Implement Android with mock data before designing and connecting the Kotlin backend. Follow the brief's sequence for the managers' website, iOS app, and players' web design.
- Keep additional technology choices and the optional AI experiment open until the workflow calls for them. The developer owns design decisions and release approval.
- Record actual test results, device measurements, and pilot observations when reporting outcomes. After the first Android workflow, use elapsed days and hands-on hours to revisit the estimates.

## Project journey

After each milestone (an assessment or Spec Kit step finished, a slice merged, a measurement or pilot result recorded, or a new tool adopted), append an entry to [JOURNEY.md](JOURNEY.md) using the template at the end of that file, and add any newly used tool to its tools table. The `journey-entry` skill does this. Keep entries factual and public-safe: no real names, places, or private links.

Keep PROJECT_INSTRUCTIONS.md identical to this file when updating project instructions.
