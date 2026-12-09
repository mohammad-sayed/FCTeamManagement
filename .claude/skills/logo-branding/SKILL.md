---
name: logo-branding
description: Design or review a logo as part of a brand, from brief to tested, exported files: the mark, the wordmark and lockups, the app icon and the favicon. Use when asked to create, critique, refine or export any of them.
---

# Logo branding

A repeatable way to take a product from brief to a tested, exported logo system: mark, wordmark, lockups, app icon and favicon. Work in phases and stop for the owner's choice at each gate. Never skip the tests in step 6.

Sources (Satori Graphics, YouTube):
- [A] *The ONLY Logo Design Guide You'll EVER Need (2025 Edition)*, youtube.com/watch?v=2RO44hoGdlE
- [B] *LEARN 13 Golden Rules Of Logo Design!*, youtube.com/watch?v=T54ytwmlObg

Points are tagged with their source. Untagged points are standard practice added on top.

## Core principles (check every decision against these)
- **Logo ≠ brand.** The logo is one part of the identity and must work in harmony with it: colours, type, UI, voice. [B9]
- **Audience over client.** Design for the target market, not for the owner's taste. Every type, colour and layout choice should appeal to them. [A][B12]
- **Research over trends.** Colour and type are driven by the brand's message and audience, not by what's popular. [A]
- **Different.** It must stand out among competitors' logos. The difference doesn't need to be drastic. [B4]
- **Not too literal.** A logo doesn't have to show what the company does (no light bulb for an electrician). Its job is to be a memorable trigger of recognition. [B5]
- **Appropriate** to the brand's message and market in every way, and offensive to no group. [B2]

## 1. Brief (before drawing anything)
Run a short questionnaire with the owner, or read the answers from the spec and design system: [B3][A]
- What does the brand stand for? What emotions should it evoke? What makes it different from competitors? Who is it for, and what does it offer them?
- Who exactly is the audience, what do they value, and where do they meet the brand?
- Three to five personality words, plus three words it must never feel like.
- Existing tokens: colours, typeface, radius and icon style.
- Where it will appear: app icon (.ico, .icns, iOS/Android), favicon, a 22 px sidebar, website header, invoices and print, a one-colour stamp, dark mode, motion (splash or loading). [A][B1]
- Name constraints: pronunciation, misspellings, trademark status (DPMA, EUIPO, WIPO, classes 9 and 42 for software).
Write the brief down and confirm it before step 2.

## 2. Golden rules (every concept must pass all four) [A]
1. **Simplicity.** Minimalism removes excess, not identity. If it could belong to five different brands, you've gone too far. *Test:* remove the name. Is it still recognisable and memorable? (Skip this test for pure wordmarks.)
2. **Versatility.** It works in motion, on dark and light UI, in colour and one colour, and as a tile and in a lockup. [also B1]
3. **Memorability.** The brain remembers shape and colour first, details later. It must work as a simple shape before any detail is added. If it's forgettable at that stage, no detail will save it. [also B6]
4. **Scalability.** Plan a system, not one file: a full logo (mark + wordmark), a simplified icon for tiny sizes, and colour variants for dark and light. If it doesn't work at 16 px, it's too detailed.

## 3. Process (fix it and stick to it) [B7]
Brief → research and mood board → first concepts → chosen concept → refinement → final files.
- **Black and white first.** Build the shape without colour bias. Add colour only once the form works. [B8]
- **Vector only.** SVG with plain paths on a fixed grid (48 units is a good default). Never a raster master. [B13]

## 4. Concepts (2 or 3 distinct directions)
- Make the directions differ in idea, not only style: for example, one tied to the trade, one letter-based or abstract, one tied to the product promise. Flag any direction that is too literal (see the core principles).
- **Shape psychology** [A]: circles are friendly and approachable; squares are reliable and structured; triangles are dynamic and innovative; slanted lines suggest motion, forward thinking and sport. Find the emotion and personality first, then pick the shape that matches.
- **Colour** [A]: derive it from the brand message and audience (for example, deep rich tones for exclusivity, vibrant ones for innovation). Use at most one accent plus neutrals, give the accent a fixed meaning, and check WCAG contrast for any text.
- **Typography** [A][B11]:
  - Does the typeface match the brand voice (formal, friendly, bold, refined)?
  - Is it legible from a website header down to a tiny icon, and does it hold up when weight and spacing change?
  - The mark and the wordmark must express the same personality (no soft, playful mark with a rigid serif).
  - Outline the text in the final files, after checking the font licence.
- For each concept, show the mark on light and dark, the app icon at 16, 24, 32, 48 and 64 px at real size, the lockup, the mark in its real UI spot, and the one-colour version. List honest strengths and weaknesses, then give one recommendation with its reason.

## 5. Gate and second opinion
Let the owner pick, mix or reject, and ask what they dislike: that is data for the next round. Get a second opinion from someone outside the work, or leave the design for a day and look again with fresh eyes. [B10]

## 6. Test the chosen direction (before refining)
- **Blur test.** Apply a blur. If the shape stays recognisable, it's strong; if it falls apart, it depends on detail. [A]
- **5-second recall test.** Show it for 5 seconds, then ask the person to describe or draw it from memory. [A]
- **Scalability test.** Shrink it to favicon size. If it turns into a mess, redesign it or make a simplified favicon version. [A]
- **Greyscale and inverted test.** Does it rely on colour, or on strong shape and form? [A]
- **Remove-the-name test** (see Simplicity). [A]
- **Context and lookalike test.** Place it in the app sidebar, the OS taskbar or dock, a browser tab, an invoice and a phone home screen. Image-search it and compare with competitors and common UI icons.
Record the results and fix what fails before refining.

## 7. Refine, export and document
- Do optical corrections, set the clear space and minimum sizes (screen px and print mm), draw the small-size version on a 16 px grid, and make the macOS grid icon (824 px tile on a 1024 canvas).
- Export SVG (mark light, dark and mono, small mark, lockups, app icon, favicon), PNG 16–1024 px, .ico, .icns and favicon.ico, all from one build script that is the single source of truth.
- Check the motion use: a simple reveal or loading animation of the mark. [A][B1]
- Write a usage page: meaning of the mark, colours with hex values, clear space, minimum sizes, which file goes where, and a "do not" list.
- A web search is not a trademark search. Run a formal search of the name and the figurative mark before filing.
