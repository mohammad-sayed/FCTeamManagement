# Brand

**Status:** Draft. Name, colour and type are decided; the logo is interim; voice is open. Every choice here is checked against the agreed [brand strategy](STRATEGY.md).

The brand is defined once, independent of platform. Android maps it to a Material 3 theme, iOS to its asset catalog and system styles, and the web to CSS variables.

## Name

Decided 9 Dec 2026: **Kicksight**.

- *Kick* plus *insight*: the moment a player understands their job before kickoff. It traces back to the story in the strategy: a decision made in your head before kickoff is one you can act on faster. It carries **Clear** most strongly.
- Works in English and German, and is unique in both app stores.
- Checked 9 Dec 2026: no live trade mark named Kicksight in TMview (similar marks are ended or expired, none in the EU or Germany). kicksight.app and kicksight.de were unregistered; kicksight.com is taken. The Facebook handle is taken by an unrelated studio; Instagram and TikTok are still to check.
- Known risk: it sounds a little like Amazon QuickSight, a data tool in another field.
- Other finalists: Tunnel and Prekick.

Logo note: try a motif of three for the three values (Clear, Together, Growth).

## Colour

Decided 9 Dec 2026. Full token list: [COLORS.md](COLORS.md).

- Primary #CDDC39, paired with black for the logo. Pitch #2E4A3B, also an option for the logo.
- White background in light mode, black in dark mode, with plenty of white space.
- Status colours are semantic tokens built from the primary (starting = solid, bench = outline, not selected = warm grey). Colour is never the only signal; each status also has a label and an icon.
- One fixed palette on every platform: Android dynamic colour is off.
- The pilot club's real crest and colours stay out of this repository; the brand has to sit neutrally beside any club's colours.

## Typography

Decided 9 Dec 2026. Options compared: [Typography-exploration](Typography-exploration/).

- Display font: **Big Shoulders Display** (bold, all caps), for the wordmark, headings, opponent names, status banners and shirt numbers. Inspired by stadium and city signage: sporty and bold. Free under the SIL Open Font License, so it ships on Android, iOS and the web.
- Body text uses each platform's system font: Roboto on Android, SF Pro on iOS, the system font stack on the web.
- Display type is for short text only; anything longer than a line is body text.

## App icon and logo

**Interim logo** (chosen 9 Dec 2026, until the final one is drawn): [Logo/kicksight-logo-interim.png](Logo/kicksight-logo-interim.png). It is a heavy black italic K on the primary colour, with a footballer and the ball cut out of the letter. Wordmark: KICKSIGHT in Big Shoulders Display.

Before it becomes final:

- Redraw it as a clean vector (SVG). The interim file is a raster image with uneven edges.
- Make a simpler version for small sizes. The player gets lost below 32 px, so use the K alone (maybe with the ball) for the favicon and notification icon.
- Make it clearly our own. A footballer cut into a letter or number is a common idea in sports logos.
- Run the 5-second recall test with a few teammates.
- Check it inside the Android adaptive icon safe zone (66 of 108 dp), as a single colour for Android themed icons and iOS dark and tinted icons, as a 16 px web favicon, and as the wordmark in a wide web header.

The process follows the `logo-branding` skill. Brief: [Logo/BRIEF.md](Logo/BRIEF.md). Rounds of sketches and the test results: [Logo/Sketches](Logo/Sketches/).

## Voice

- English and German, following the device language.
- German addresses players with *du*, as amateur football does.
