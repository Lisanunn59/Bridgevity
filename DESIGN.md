# Bridgevity • Design System

Version: 11 Dec 2026 · Covers colours, lines, shadows, type, links, radius, spacing, motion, assets and component styles.

---

Unlocking business longevity, together.

Bridgevity matches purpose-led businesses, and the people in them, with qualified human coaches at an accessible cost. This system records how the Bridgevity website looks and behaves: a warm, hand-drawn brand where Asis Patel's illustrations carry the personality and a small, disciplined interface lets them breathe. Built by Drawn To Life with Asis Patel for Lisa Nunn, founder of Bridgevity.

## Principles

- **Warm, not clinical.** The site runs entirely on warm tones: cream, sand, marigold, sage, clay and a softened black. Pure white is kept off the page.
- **Hand-drawn where it carries meaning, crisp where people act.** Illustrations, step blobs, card dots and tags are drawn. Buttons stay clean pills, so they always read as "press me".
- **One main action.** "Let's Talk" is the only primary call to action. Everything else supports it, and the page always finishes on it.
- **Calm motion.** Things fade up once as they scroll in, then stay still. Nothing loops.
- **Readable for everyone.** All text meets WCAG AA contrast on every background it sits on.

## Voice

Plain, warm and direct, like a good coach talking. Short sentences, real benefits, no jargon.

- Headlines say the promise: "Human coaches at an accessible cost", "A coach just for you".
- Steps are verbs: "We talk", "We match", "We coach".
- Reassurance is specific: "No charge, no pressure." "Simple booking, clear terms, no surprises."
- Handwritten lines (Caveat) set the mood above a heading ("Why it matters", "One team, many strengths") or sign off a section ("Together we build strong people foundations before the fires start.").

## Colour

**The rule: the original lives in the artwork; tones born from it do the interface jobs. Original for drawing, soft for backgrounds, text for words.**

The brand palette is seven colours: `white` #FFFFFF, `black` #000000, `cream` #F8EEDC, `sand` #F3E1BC, `sage` #7E965B, `clay` #D2814A, `marigold` #E4A013.

| Family | Original | Interface tones |
|---|---|---|
| Black | `black`: logo, line drawings | `ink` (black + ~12% cream): headings, text, buttons, black card · `ink-soft` (ink + ~34% cream): quiet text |
| Cream | `cream`: page, light text on Ink | `cream-soft` (cream + 50% white): cards |
| Sand | `sand`: "Why it matters" band, note | none |
| Marigold | `marigold`: closing button, hovers, blobs, dots, black-card links | none |
| Sage | `sage`: illustrations | `sage-soft` (+80% white): tag background · `sage-text` (sage's own hue, deeper and richer): stat numbers, tag text |
| Clay | `clay`: illustrations | `clay-soft` (+80% white): tag background · `clay-text` (clay's own hue, deeper and richer): handwritten lines, tag text |
| White | `white`: not on the website | none |

### Sage and clay: illustrations only

The original `sage` #7E965B and `clay` #D2814A are **for illustrations only**. Never use them for text, icons or interface shapes that carry meaning: as text they only reach 2.6–2.9:1 on cream, below the readability minimum.

| Job | Sage | Clay |
|---|---|---|
| Illustrations | `sage` #7E965B | `clay` #D2814A |
| Backgrounds (tags) | `sage-soft` #E5EADE | `clay-soft` #F6E6DB |
| Any words | `sage-text` #516D18 (4.6:1+) | `clay-text` #9D4D00 (4.6:1+) |

Marigold follows a similar rule: never text on a light background (1.96:1).

### Page rhythm

`cream` (hero, audience cards, How it works) → `sand` ("Why it matters") → `cream` (coaching areas, coaches card, closing black card, footer). `cream-soft` is used only for cards.

### Lines and shadows

- Every line is **1px** (`line-width`).
- Lines on light grounds: `line-light` (Ink soft at 25%). Lines on Ink: `line-dark` (Cream at 15%).
- One shadow everywhere: `shadow-card` (Ink at 6%, two layers), on every card and the sticky header once you scroll.

## Type

**Nunito Sans** for everything (400, 700, 800) and **Caveat** for handwritten accents (400, 600). Both are free Google Fonts under the SIL Open Font License, so there is no fee and they can be used on the web. The website loads both from Google Fonts. Every size on the page comes from one scale, and Caveat borrows its sizes from it.

### Nunito Sans classes

| Class | Size (desktop / phone) | Weights | Line height | Used for |
|---|---|---|---|---|
| **H0** | 56 / 38px | 800 | 1.05 | Hero headline |
| **H1** | 40 / 30px | 800 | 1.15 | Section headings · stat numbers |
| **H2** | 28 / 24px | 800 | 1.15 | Audience card headings · "Want to know more?" |
| **H3** | 20 / 18px | 800 · 400 | 1.3 · 1.6 | Step titles (bold) · the two page intros (regular) |
| **Body** | 17px | 400 · 700 | 1.6 | Paragraphs, boxed text · nav, coaching-area titles, Lisa's details (bold) |
| **Small** | 15px | 400 · 700 | 1.5 (buttons 1.25) | Stat text · button labels (bold) |
| **Caption** | 13px | 400 · 700 | 1.5 | Sources, footer, credit · tags (bold) |

### Caveat styles

| Style | Size | Weight | Line height | Colour | Used for |
|---|---|---|---|---|---|
| **Script** | 28 / 24px (H2 size) | 400 | 1.2 | `clay-text` | Handwritten lines: "Unlocking business longevity, together.", "Why it matters", "One team, many strengths", and the "Why it matters" sign-off |
| **Numeral** | 40px (H1 size) | 600 | 1 | `ink` | Step numbers on the marigold blobs |

### Type rules

- **H3 regular is only for the two page intros** (hero, "Why it matters"). Text inside any box or card is Body or smaller.
- Three weights only: 400, 700, 800. No 600 in Nunito Sans.
- **Caveat Script is for short voice moments only**: one line or one sentence at most (taglines, mood lines above headings, section sign-offs). Never paragraphs, never information someone needs to act on.
- Clay text on Sand is 4.67:1, the lowest of its grounds. Don't lighten `clay-text`, and re-check contrast before putting Script on any darker background.
- **Writing the name:** always **Bridgevity®** in page text. The ® is set smaller and raised, like the logo: 70% of the text size, raised 0.45em, regular weight (`.reg`). Where text can't be styled (browser tab title, share text) a full-size ® is fine.
- Headings use `text-wrap: balance`. Stat numbers use tabular digits.

### Alignment

- **Section headings are centred**, with their handwritten line ("How it works", "Why it matters", "What our coaches can help with").
- **Reading text is left-aligned**: cards, stat text, coaching areas, note band, black card.
- **Exception: short text (four lines or fewer) under a centred heading may be centred.** Used for the "How it works" steps, the "Why it matters" intro and its Script sign-off.
- The hero headline and card headings stay left, as part of their layouts. On phones the footer stacks and centres.

## Calls to action

| Button | Where | Look | Hover |
|---|---|---|---|
| Primary | Sticky header, hero | `ink` pill, `cream` text | turns `marigold`, `ink` text |
| Closing | The black card | `marigold` pill, `ink` text | turns `cream` |
| Secondary | Coaches card ("Get in touch") | outline pill, 1.5px `ink` border, `ink` text | fills `ink`, `cream` text |

Rules: "Let's Talk" appears in three places only (header, hero, closing card). No buttons or links inside the audience cards. No arrows. No lift or shadow on hover, just the colour swap. Buttons are never hand-drawn.

## Links

**Marigold marks the link; readable text stays readable.**

| Where | Resting | On hover |
|---|---|---|
| Light backgrounds (header nav "How it works") | `ink` text, no underline | 1.5px `marigold` underline appears (6px offset); text stays `ink` |
| The black card (email, LinkedIn) | `marigold` text with a 1.5px `marigold` underline | turns `cream` |
| Footer credit ("Asis Patel") | `ink-soft`, 1px underline | turns `ink` |

Never set link text in `marigold` on a light background (1.96:1 on cream).

**Underline weight follows text size:** 1.5px under Body-size links (matching the 1.5px outline button border), 1px under Caption-size links. Divider lines stay 1px.

## Assets

All final, drawn by Asis: the SVG logo, Lisa's photo, three illustrations (hero light bulb and team in layers, growth), 3 number blobs, 8 card dots (one per coaching area) and 2 tag shapes. Marks are drawn in their final tones with the watercolour texture kept, and they are always solid with no outline. The favicon is the dot from the logo. The share image (cover) is the logo on cream surrounded by the three illustrations (1200 × 630), from `Cover/Bridgevity®.png` in the assets folder.

## Motion

- Cards, steps, stats, the other illustrations and the closing card fade up once (18px rise, 0.7s) as they scroll in.
- Stat numbers count up from 0 (about 1.4s, easing out, tabular digits; screen readers get the final value).
- **Hero light bulb** (three layers: spark, bulb, arms) plays once on load, about 1.4s: the bulb grows in from 85% as the arms fade up from below, then the sparks glow outwards from 85%. Gentle ease-out, no bounce. It waits until all three layers have loaded.
- **Team illustration** (two layers: people, bulb) plays once when just over half of it is on screen: the people fade up from below, then about 0.5s later the bulb grows in from 85%. Same ease-out, no bounce.
- Only these two illustrations are choreographed. Everything else simply fades up, which keeps the motion special.
- All motion is off for people who prefer reduced motion.

## Accessibility

- Text 4.5:1 or better on its ground; large text 3:1 or better.
- Keyboard focus: a 2.5px `ink` outline with 3px offset (`marigold` on the black card).
- A "Skip to content" link appears on keyboard focus, `cream` on `ink`.

## Token reference

### Colour
| Token | Value | Usage |
|---|---|---|
| `cream` | `#f8eedc` | Brand original. Page background, sticky header, all light text on Ink (buttons, black card), pull-to-refresh area. |
| `cream-soft` | `#fcf7ee` | Cream + 50% white. Card backgrounds (offer, stat, coaching-area and coaches cards); 1px ring around Lisa's photo. |
| `sand` | `#f3e1bc` | Brand original. 'Why it matters' band and the note under the audience cards. |
| `ink` | `#1e1c19` | Black + ~12% cream. Headings, all paragraph text, primary buttons, the closing black card. 14:1+ on cream. |
| `ink-soft` | `#68635b` | Ink + ~34% cream. Quiet text only: stat sources, footer company details, footer credit. 4.6:1 on sand, 5.2:1 on cream. |
| `black` | `#000000` | Brand original. Logo and line drawings only; never interface text (use ink). |
| `white` | `#ffffff` | Brand original. Not used on the website, which runs on warm tones; kept for print and other uses. |
| `marigold` | `#e4a013` | Brand original. Closing 'Let's Talk' button, hover state of Ink buttons, step blobs, card dots, links on the black card. Never text on light grounds (1.96:1). |
| `sage` | `#7e965b` | Brand original. ILLUSTRATIONS ONLY. Never text, icons or meaningful UI shapes (2.85:1 on cream). For words use sage-text; for backgrounds sage-soft. |
| `sage-soft` | `#e5eade` | Sage + 80% white. Background of the 'For purpose-led businesses' tag. |
| `sage-text` | `#516d18` | Sage's own hue (127°), deeper and richer (updated 11 Dec 2026). Stat numbers and purpose-led tag text. 4.6:1+ on every ground (5.1:1 on cream, 4.6:1 on sand). |
| `clay` | `#d2814a` | Brand original. ILLUSTRATIONS ONLY. Never text, icons or meaningful UI shapes (2.62:1 on cream). For words use clay-text; for backgrounds clay-soft. |
| `clay-soft` | `#f6e6db` | Clay + 80% white. Background of the 'For individuals' tag. |
| `clay-text` | `#9d4d00` | Clay's own hue (53°), deeper and richer (updated 11 Dec 2026). Caveat handwritten lines and individuals tag text. 4.6:1+ on every ground (5.2:1 on cream, 4.7:1 on sand). |
| `line-light` | `rgba(104, 99, 91, 0.25)` | Ink soft at 25%. 1px lines on light grounds (footer divider). |
| `line-dark` | `rgba(248, 238, 220, 0.15)` | Cream at 15%. 1px lines on Ink (black card divider). |
| `header-glass` | `rgba(248, 238, 220, 0.92)` | Cream at 92%. Sticky header background, so content softly shows through as you scroll. |

### Type
| Style | Family | Size | Line height | Weight | Usage |
|---|---|---|---|---|---|
| `H0` | Nunito Sans | 56px | 1.05 | 800 | Display. Hero headline only. 38px on phones. |
| `H1` | Nunito Sans | 40px | 1.15 | 800 | Section headings and stat numbers (stats in sage-text, tabular digits). 30px on phones. Section headings are centred. |
| `H2` | Nunito Sans | 28px | 1.15 | 800 | Audience card headings and 'Want to know more?'. 24px on phones. |
| `H3` | Nunito Sans | 20px | 1.3 | 800 | Step titles. 18px on phones. |
| `H3-regular` | Nunito Sans | 20px | 1.6 | 400 | The two page intros only: hero intro and 'Why it matters' intro. 18px on phones. |
| `Body` | Nunito Sans | 17px | 1.6 | 400 | All paragraphs, step descriptions, boxed text (note band, coaches card, black card line), '(founder)'. |
| `Body-bold` | Nunito Sans | 17px | 1.6 | 700 | Nav link, coaching-area titles, Lisa's name, email and LinkedIn. |
| `Small` | Nunito Sans | 15px | 1.5 | 400 | Stat card text. |
| `Small-bold` | Nunito Sans | 15px | 1.25 | 700 | All button labels. |
| `Caption` | Nunito Sans | 13px | 1.5 | 400 | Stat sources, footer company details, footer credit. In ink-soft. |
| `Caption-bold` | Nunito Sans | 13px | 1.5 | 700 | Audience tags, in sage-text or clay-text. |
| `Script` | Caveat | 28px | 1.2 | 400 | Short voice moments only (one line max): lines above headings, section sign-offs, the footer, in clay-text. 24px on phones (H2 size). |
| `Numeral` | Caveat | 40px | 1 | 600 | How it works numbers on the marigold blobs, in ink (H1 size). |

### Radius
| Token | Value | Usage |
|---|---|---|
| `radius-tile` | `18px` | Stat cards and coaching-area cards. |
| `radius-note` | `20px` | Note band and coaches card. |
| `radius-card` | `22px` | Audience cards. |
| `radius-closing` | `24px` | The closing black card. |
| `radius-pill` | `999px` | Buttons. Tags use a hand-drawn shape instead. |

### Spacing
| Token | Value | Usage |
|---|---|---|
| `space-tag-gap` | `14px` | Gap between items inside a card. |
| `space-card-gap` | `24px` | Gap between the two audience cards. |
| `space-stat-pad` | `24px` | Padding inside stat and coaching-area cards. |
| `space-card-pad` | `36px` | Padding inside audience cards on desktop. |
| `space-section-sm` | `56px` | Vertical padding of a section on phones. |
| `space-section` | `96px` | Vertical padding of a section on desktop. |

### Shadow
| Token | Value | Usage |
|---|---|---|
| `shadow-card` | `0 1px 2px rgba(30, 28, 25, 0.06), 0 8px 24px rgba(30, 28, 25, 0.06)` | The one shadow: Ink at 6% in two layers. Every card and the sticky header once scrolled. |

### Line
| Token | Value | Usage |
|---|---|---|
| `line-width` | `1px` | Every line is 1px: footer divider, black card divider, ring around Lisa's photo. |

## Components

### Button

Crisp pill buttons: Ink for the main "Let's Talk", marigold on the black card, and an outline pill for the secondary coaches action.

- **Primary** (`ink`, `cream` text): sticky header and hero. Hover: `marigold` with `ink` text.
- **Closing** (`marigold`, `ink` text): only on the black card. Hover: `cream`.
- **Secondary** (outline, 1.5px `ink`): only for "Get in touch" on the coaches card. Hover: fills `ink`, `cream` text.
- 46px tall (header 42px), 24px side padding, `radius-pill`, Small bold: Nunito Sans 700 at 15px.
- Hover is a colour swap only: no lift, no shadow, no arrow.
- "Let's Talk" appears only in the header, the hero and the closing card. Never hand-drawn.

### Link

Text links in three styles: marigold marks the link, and readable text stays readable.

- **Header (light grounds):** "How it works". Body bold (17px) in `ink`, no underline at rest; on hover a 1.5px `marigold` underline appears, 6px below. Text stays `ink`.
- **Black card:** email and "LinkedIn". Body bold (17px) in `marigold` with a 1.5px `marigold` underline, 4px below; on hover it turns `cream`.
- **Footer credit:** "Asis Patel". Caption (13px) in `ink-soft` with a 1px underline, 3px below; on hover it turns `ink`.
- Underline weight follows text size: 1.5px at Body size, 1px at Caption size. Never `marigold` link text on a light background. Hover is a colour change only.
- Links go somewhere else; actions use a Button. "Let's Talk" is always a Button.

### Tag

Hand-drawn labels that tell visitors which audience a card is for.

- **Purpose-led businesses:** `sage-soft` background, `sage-text` label (4.8:1).
- **Individuals:** `clay-soft` background, `clay-text` label (4.9:1).
- Caption bold (Nunito Sans 700, 13px). 6px × 15px padding. The background is Asis's hand-drawn tag shape (`assets/tag-business.webp`, `assets/tag-individuals.webp`).
- **Alignment:** the label text lines up with the card heading below it. The shape hangs 15px into the card's left margin (`margin-left: -15px`) rather than pushing the text in.
- Labels, not buttons: never clickable.

### Card

The surface for every grouped piece of content: audience cards, stat cards, coaching areas and the coaches card.

- Background `cream-soft`, never white. Shadow `shadow-card` (Ink at 6%, the only shadow in the system). No borders.
- Radius by size: `radius-card` 22px (audience cards), `radius-tile` 18px (stats, coaching areas), `radius-note` 20px (coaches card).
- Works on `cream` and `sand` grounds. Text inside is `ink`; quiet text `ink-soft`.
- The closing card is the one exception: `ink` background, `radius-closing` 24px, no shadow.

### StatCard

A single statistic on a cream-soft card, used in the sand "Why it matters" band.

- Card: `cream-soft`, `radius-tile`, `shadow-card`, 24px padding.
- Number: H1 (Nunito Sans 800, 40px; 30px on phones), `sage-text`, tabular digits; counts up from 0 as it scrolls in.
- Text: Small (15px) `ink`. Source: Caption (13px) `ink-soft`, always included.

### Divider

A 1px hairline that separates content without boxing it in.

- **On light grounds** (cream, cream-soft): `line-light`, Ink soft at 25%. Used above the footer credit.
- **On Ink** (the black card): `line-dark`, Cream at 15%. Used between Lisa's details and the closing message: vertical on desktop, horizontal on phones.
- Always `line-width` (1px). Sand and solid Ink soft were tried for light grounds: Sand was too faint, solid Ink soft too strong.
