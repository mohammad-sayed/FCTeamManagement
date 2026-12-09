# Brand

**Status:** Draft. Colour is decided; name, type, icon and voice are not. Every choice here is checked against the agreed [brand strategy](STRATEGY.md).

The brand is defined once, independent of platform. Android maps it to a Material 3 theme, iOS to its asset catalog and system styles, and the web to CSS variables.

## Name

Shortlist:

- **Matchbrief** (recommended). In English a *brief* is the instructions before a match; in German a *Brief* is a letter, here from the coach. The two words are pronounced the same. It is a distinctive name, so search visibility comes from the store title and subtitle, e.g. "Aufstellung & Kader".
- **Aufgestellt** ("picked for the lineup"). Clear to German players, hard to say in English, covers selection only, and probably too descriptive to register as a trademark.
- Already taken by other apps or companies: Teamsheet, Squadline, Squadcast, Kader 1.

Before the name is final: trademark search (DPMA, EUIPO; classes 9 and 41), domains (.de, .app, .com), GitHub and social handles.

## Colour

Decided 9 Dec 2026. Full token list: [COLORS.md](COLORS.md).

- Primary #CDDC39, paired with black for the logo. Pitch #2E4A3B, also an option for the logo.
- White background in light mode, black in dark mode, with plenty of white space.
- Status colours are semantic tokens built from the primary (starting = solid, bench = outline, not selected = warm grey). Colour is never the only signal; each status also has a label and an icon.
- One fixed palette on every platform: Android dynamic colour is off.
- The pilot club's real crest and colours stay out of this repository; the brand has to sit neutrally beside any club's colours.

## Typography

- Body text uses each platform's system font: Roboto on Android, SF Pro on iOS, the system font stack on the web.
- One shared condensed display font for shirt numbers and headings, e.g. Barlow Condensed (SIL Open Font License).

## App icon

- Idea: a folded note whose flap draws the centre-circle arc, a coach's message and a pitch in one shape.
- It must work as a single colour for Android themed icons and iOS dark and tinted icons, and as a 16 px web favicon and a wordmark in a wide web header.

## Voice

- English and German, following the device language.
- German addresses players with *du*, as amateur football does.
