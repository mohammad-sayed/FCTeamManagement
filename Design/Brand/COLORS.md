# Colours

**Status:** Decided 9 Dec 2026. The error colour is still open. The logo and app icon use only colours from this sheet.

One palette for every platform. Android maps it to a Material 3 colour scheme (dynamic colour off), iOS to named colours in the asset catalog, and the web to CSS custom properties. Token names below are the shared names; each platform keeps them.

## Principles

- **White space first.** Most of the screen is background. Colour marks what matters: the player's status, their spot and real actions.
- **One brand colour.** `primary` #CDDC39 is the only accent. No extra greens next to it.
- **Never colour alone.** Every status also has an icon and a label, so it reads with colour blindness.
- **Primary is a fill, not ink.** On white it has only 1.5:1 contrast, so it is never used for text, icons or thin lines on a light background. Text on primary is always `ink-on-primary`.

## Brand

| Token | Value | Use |
|---|---|---|
| `primary` | #CDDC39 | Real primary actions, starting banner, own player ring and label, Matchday tag |
| `ink-on-primary` | #151515 | Text and icons on primary (12.1:1) |
| `logo` | #CDDC39 + #000000 | Main logo pair (13.9:1). Alternative: #CDDC39 on `pitch` #2E4A3B (6.4:1) |

## Surfaces and text

| Token | Light | Dark | Contrast |
|---|---|---|---|
| `background` | #FFFFFF | #000000 | |
| `surface` (cards, coach note) | #F6F5F2 | #1A1A1A | |
| `border` | #E6E4DF | #2A2A2A | |
| `ink` (main text) | #151515 | #F5F5F5 | 18.3:1 / 19.3:1 on background |
| `ink-muted` (secondary text) | #5E5E5E | #A8A8A8 | 6.5:1 / 8.8:1 on background |

## Buttons

| Token | Light | Dark | Use |
|---|---|---|---|
| `button-primary` | #CDDC39, text #151515 | same | An action that changes something |
| `button-neutral` | #151515, text #FFFFFF | #262626, text #F5F5F5, 1px #3A3A3A edge | Confirm only, e.g. "Got it". In dark mode a black button would vanish on black |
| `button-outline` | 1.5px `border`, text `ink` | same | Secondary actions, e.g. Directions |

## Player status

| Status | Light | Dark | Icon |
|---|---|---|---|
| `status-starting` | Solid `primary`, text #151515 | same | Check |
| `status-bench` | `background` with 2px `primary` outline, `ink` text | same | Clock |
| `status-not-selected` | #EFECE7, text #151515 (15.5:1) | #262422, text #F5F5F5 (14.2:1) | Arrow up, encouraging copy |

## Pitch (formation and tactics boards)

Fixed in light and dark mode, so a board looks the same everywhere.

| Token | Value | Use |
|---|---|---|
| `pitch` | #2E4A3B | Pitch background |
| `pitch-lines` | #F7F2EA at 70% opacity | Markings |
| `player-dot` | #F4F4C8 | Other players' spots (photo replaces it) |
| `player-dot-text` | #2E4A3B | Initials on a dot (8.6:1) |
| `player-self` | 4px `primary` ring, #151515 fill, #FFFFFF initials; label filled `primary` | The current user's spot, visible over a photo too |
| `player-label` | rgba(0,0,0,0.55), text #FFFFFF | Number and position under each spot |

## Open

- `error` colour (red family, must differ from status colours by lightness too).
- The logo mark itself (its colours come from this sheet).
- Exported token files per platform (Compose theme, asset catalog, CSS) once each client starts.
