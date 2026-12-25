---
version: alpha
name: Parse, Don't Pray
description: >-
  Editorial presentation design modelled on Rest of World: white canvas,
  electric blue accents, bold geometric headlines, serif body text, monospace
  eyebrows, and full-bleed blue and navy chapter dividers.
colors:
  primary: "#242ef7"
  secondary: "#0b2566"
  accent: "#ffbef0"
  bg-canvas: "#ffffff"
  text: "#000000"
  muted: "#555555"
  rule: "#cacaca"
  tint-info: "#e4f3f7"
  tint-good: "#e3fff7"
  tint-caution: "#ffe9cf"
  tint-risk: "#ffe0e0"
  tint-goal: "#ffe3f4"
  code-highlight: "#fff9c0"
  code-string: "#a3127a"
  code-number: "#00665a"
typography:
  cover:
    fontFamily: Outfit, Avenir Next, Segoe UI, sans-serif
    fontSize: 76px
    fontWeight: 700
    lineHeight: 1
  divider:
    fontFamily: Outfit, Avenir Next, Segoe UI, sans-serif
    fontSize: 68px
    fontWeight: 700
    lineHeight: 1.05
  heading:
    fontFamily: Outfit, Avenir Next, Segoe UI, sans-serif
    fontSize: 42px
    fontWeight: 700
    lineHeight: 1.1
  takeaway:
    fontFamily: Outfit, Avenir Next, Segoe UI, sans-serif
    fontSize: 23px
    fontWeight: 700
    lineHeight: 1.2
  body:
    fontFamily: Gelasio, Georgia, Times New Roman, serif
    fontSize: 25px
    fontWeight: 400
    lineHeight: 1.3
  eyebrow:
    fontFamily: JetBrains Mono, SFMono-Regular, Menlo, Consolas, monospace
    fontSize: 16px
    fontWeight: 500
    letterSpacing: 0.08em
  code:
    fontFamily: JetBrains Mono, SFMono-Regular, Menlo, Consolas, monospace
    fontSize: 16.2px
    fontWeight: 400
    lineHeight: 1.34
  sources:
    fontFamily: Outfit, Avenir Next, Segoe UI, sans-serif
    fontSize: 16px
    fontWeight: 400
rounded:
  sm: 6px
spacing:
  gutter: 64px
  column-gap: 24px
components:
  page:
    backgroundColor: "{colors.bg-canvas}"
    textColor: "{colors.text}"
  divider-part:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.accent}"
  divider-chapter:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.accent}"
  takeaway:
    backgroundColor: "{colors.bg-canvas}"
    textColor: "{colors.primary}"
  card-info:
    backgroundColor: "{colors.tint-info}"
    rounded: "{rounded.sm}"
  card-good:
    backgroundColor: "{colors.tint-good}"
    rounded: "{rounded.sm}"
  card-caution:
    backgroundColor: "{colors.tint-caution}"
    rounded: "{rounded.sm}"
  card-risk:
    backgroundColor: "{colors.tint-risk}"
    rounded: "{rounded.sm}"
  card-goal:
    backgroundColor: "{colors.tint-goal}"
    rounded: "{rounded.sm}"
---

# DESIGN.md

The visual design specification of the Parse, Don't Pray presentation deck.

## Overview

The deck borrows the editorial language of [Rest of World](https://restofworld.org/): a white page under a thick blue bar, bold geometric headlines, serif reading text, small monospace labels, thin grey rules, and saturated full-bleed panels. It borrows the style only, never the publication's name, wordmark, or images.

The format is Quarto RevealJS (`theme: simple`) on a 1280 × 720 canvas. `style.css` implements the tokens in the front matter as custom properties.

## Colours

| Token | Value | Use |
| --- | --- | --- |
| `primary` | `#242ef7` | Masthead bar, eyebrows, takeaways, active tab, link underlines, code keywords, and part dividers |
| `secondary` | `#0b2566` | Chapter dividers and inline code |
| `accent` | `#ffbef0` | Titles, links, and progress on blue and navy only |
| `text` | `#000000` | Headings and body |
| `muted` | `#555555` | Sources, inactive tabs, code comments, and diagram links |
| `rule` | `#cacaca` | Hairlines around cards and code, and above sources |
| `tint-*` | see front matter | Card backgrounds, chosen by meaning |
| `code-*` | see front matter | Strings, numbers, and highlighted lines in code |

- **Tints carry meaning:** `risk` for unvalidated input, `caution` for trade-offs, `good` for the recommended approach, `info` for context, and `goal` for the core thesis. The card title always states the meaning in words too.
- **Library colours:** Pydantic pink and Zod blue appear only inside their logos.

## Typography

- **Outfit** (bold) sets headlines, card titles, takeaways, and diagram labels.
- **Gelasio** sets body text and subtitles. It has the same metrics as Georgia.
- **JetBrains Mono** sets code, eyebrows, column labels, and tabs, with ligatures off so that operators read literally.

The fonts are self-hosted in `media/fonts/` under the SIL Open Font License, so line breaks and slide fit are the same on every platform.

A listing that spans the slide uses 20px code. No visible text is smaller than 15px on the canvas.

## Layout & Components

- **Content slide:** 64px gutters, a 6px blue bar at the top, an eyebrow naming the chapter (`data-eyebrow`), and a left-aligned headline.
- **Cover:** the headline and byline on the left, with the picture on the right, like a lead story.
- **Dividers:** a pink title beside one oversized glyph from code or type (`data-glyph`). Blue opens a part and navy opens a chapter within *Benefits of Data Validation Libraries*. The glyph uses the other blue.
- **Cards** (`.card .card-*`): a pale tint, a neutral hairline border, and a 6px radius.
- **Takeaways** (`.takeaway`): bold blue text without a box, like a pull quote.
- **Summary list** (`.summary-list`): entries separated by hairlines.
- **Tabs:** monospace labels; the active one is blue, bold, and underlined.
- **Sources** (`.sources`): fixed to the foot of the slide under a hairline.

## Accessibility

- Text contrast is at least 4.5:1, and controls and diagram links at least 3:1, on every background they appear on.
- Colour never carries meaning alone.
- Eyebrows and glyphs are generated content with empty alternative text, so screen readers skip them.
- Keyboard focus shows a 3px outline, blue on white and pink on dividers.
- Forced-colours mode keeps the active tab and the masthead bar visible.

## Do's and Don'ts

- **Do** retain `theme: simple` in the `index.qmd` front matter.
- **Do** keep each slide inside the canvas, clear of the sources line, with no code that scrolls sideways.
- **Do** shorten or reflow a long code line before shrinking its type.
- **Don't** give cards or callouts coloured borders, shadows, or accent bars.
- **Don't** use pink text on white; it is unreadable there.
- **Don't** put body content on blue or navy; those backgrounds belong to dividers.
