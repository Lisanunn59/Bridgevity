# Working on the Bridgevity website

This repository is the live website for Bridgevity, owned by Lisa Nunn. Anything pushed to `main` goes live on bridgevity.co.uk within minutes, so work carefully.

## Before you change anything

1. Read `DESIGN.md`. It is the source of truth for colours, type, spacing, motion, voice and components.
2. Read the part of `index.html` you are changing.
3. For anything visual (layout, colour, type, illustrations, motion), describe the change and agree it with the person first. Make it only once they say go.
4. Small wording changes are fine, but keep to the voice in `DESIGN.md`.
5. **Always show a preview and wait for a clear go before changing `main`.** Make a private preview of the whole page with the change, loading images from `https://bridgevity.co.uk/assets/` so it looks right. Only commit to `main` once the person has said go.

## How the site is built

- One file, `index.html`: plain HTML and CSS with a small script for fade-ups, the stat count-up and the two illustration animations. No frameworks, no build step, no dependencies. Keep it that way.
- Colours are CSS variables named exactly as in `DESIGN.md` (`--cream`, `--sand`, `--ink`, `--marigold`, `--sage-text`…). Use the variables; never type a new hex value.
- Type sizes come from the scale in `DESIGN.md` (H0 to Caption, plus Caveat Script and Numeral). Don't add new sizes.
- Images live in `assets/` as compressed WebP (SVG for the logo and favicon). Every image needs meaningful `alt` text, or `alt=""` if purely decorative.

## Rules that are easy to break

- **"Let's Talk" is the only primary button**, in three places: header, hero and the closing black card. Don't add buttons or links inside the two audience cards.
- **Caveat is for one-line voice moments only.** Never paragraphs or instructions.
- **Never set marigold, sage or clay as text on a light background.** Use Ink, or the `--sage-text` / `--clay-text` tones.
- **No pure white on the page.** Cards are `--cream-soft`.
- **Motion plays once and never loops**, and must stay off for people who prefer reduced motion.
- **Write the name as Bridgevity®.** In page text the ® is wrapped as `<span class="reg">®</span>`, so it shows smaller and raised like the logo. Don't use a full-size ®.
- **"Let's Talk" opens Lisa's booking page** (`https://cal.com/30-minute-chat/bridgevity%C2%AE`). Don't change the link unless Lisa gives a new one, and test it after any change.
- **Every statistic needs a named source.**
- **All text must meet WCAG AA contrast (4.5:1).**
- **This repository is public.** Never add private notes, client details, passwords or keys.

## Who to ask

- Wording and the business: Lisa Nunn.
- Design, illustrations or anything visual: Asis Patel (Drawn To Life), asispatel.com.
