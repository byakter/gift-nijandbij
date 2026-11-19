# NIJ & BIJ — Design Language

Read this file before making any visual or UI change. All colors, fonts, radii and spacing must come from the tokens below. Never hard-code a value that is not defined here; if something is missing, ask before adding it.

The look is based on the original NIJ & BIJ site: warm cream, soft sage, pastel cocktail colors, clean Roboto typography, soft rounded shapes and real photography.

## Brand feeling
Premium, warm, relaxed, with a playful wink. Calm pastel colors, generous white space, real photography as the hero. Nothing loud, neon, or glossy.

## Color tokens
Define these once as CSS variables and use only the variables.

Base:
- `--color-bg`: #FFFCF1 — warm cream. Default page background.
- `--color-text`: #000000 — general page text and headings outside cards.
- `--color-frame`: #FFECC1 — warm yellow, for a thin page border and subtle dividers.
- `--color-accent`: #589F7E — brand green. Announcement bar and small highlights. Use sparingly.

Cocktail palette (the heart of the brand, taken from the original cocktail cards):
- `--color-margarita`: #CFD9C1 — light sage. The primary section color (also the footer).
- `--color-mojito`: #9CA789 — muted olive.
- `--color-bloody-mary`: #E4C4B6 — dusty pink.
- `--color-aperol`: #EACFB2 — soft peach.

Small accents (tiny details only, such as a badge or a price tag — never large backgrounds):
- `--color-tomato`: #B85C50
- `--color-orange`: #F8A870

Form errors:
- `--color-error`: #B42318 — clear red for form error messages, invalid field borders and the hover state of a "remove" control (the Kits order rows) only. Errors only appear on cream form cards, where it reads at 6.4:1. Never use another red for errors.

Card text greens (used for all text inside cards, instead of black):
- `--color-card-heading`: #1E3F2B — card titles.
- `--color-card-text`: #5A7A65 — card body text and small labels, on cream backgrounds only.
- `--color-card-link`: #2D5C3F — links and arrows inside cards.

Color rules:
- Alternate section backgrounds between cream and a cocktail color to create rhythm.
- One cocktail color per section or card. Do not mix two cocktail colors in the same element.
- Text inside cards never uses black; it uses the card text greens above.
- On any cocktail-color background (`--color-margarita`, `--color-mojito`, `--color-bloody-mary`, `--color-aperol`), whether a hero, a section or a card, all text uses `--color-card-heading` for contrast: headings, small tags (such as "Set No."), labels, descriptions, pills and links. `--color-card-text` is used only on cream backgrounds.
- Icons that sit with text (such as FAQ chevrons and contact icons) draw in the text color (`currentColor`), so on a cocktail-color background they use `--color-card-heading`. On cream they may use `--color-accent` as a small highlight.
- Form cards and order summaries are always cream, even inside colored sections.
- In code, give the element one class: `surface-margarita`, `surface-mojito`, `surface-bloody-mary` or `surface-aperol` (site.css, "Cocktail surfaces"). It sets the background and applies this text rule to everything inside; buttons keep their own colors.

## Photography
- Real photos are the main visual element. Natural light, vivid but not over-saturated colors, fresh ingredients and flowers.
- Do not darken photos with overlays unless text sits on top and would otherwise be unreadable.
- Where possible, place a photo on the cocktail color that matches its dominant tone (green drinks on sage or olive, red drinks on dusty pink, orange drinks on peach).

## Typography
- English: Roboto. Hebrew: Heebo (the Hebrew companion of Roboto; its Latin letters are Roboto's design). Both are self-hosted variable fonts covering weights 400–800, set through `--font`.
- Weights, the same in both languages (this is the rule; use these for new elements too):
  - 400: body text, subtitles, form fields.
  - 500: navigation links, footer links, small secondary labels.
  - 600: buttons, form labels, overlines and badges, FAQ questions, inline links.
  - 700: section titles and most card and box titles.
  - 800: page headings (heroes, article and legal titles), the logo wordmark, product names on the Kits page and large prices.
- Small labels above headings ("overlines", e.g. "YES!"): uppercase, small size, wide letter spacing.
- Main headings are large and in sentence case, not uppercase.

## Components
- Shapes are soft and rounded: pill buttons and rounded cards. No square corners.
- Buttons are pills: `--radius-pill` (100px). Badges, tags and the bottle size selector use the same pill shape.
- Primary button: pill, `--color-card-link` green background, cream text.
- Secondary button: pill, transparent background, 1px border, text in the same color as the border.
- Card corners:
  - `--radius` (16px): service, product, shop, pricing and testimonial cards.
  - `--radius-lg` (20px): form cards (`.contact-card`), the article call-out box (`.article-cta`) and the age-check box.
  - `--radius-md` (14px): small feature cards (`.why-card` on the gift page, `.included-card` on the bar page).
  - `--radius-sm` (12px): Kits order rows, small icon tiles and success boxes.
  - `--radius-xs` (10px): form fields, delivery choices, small buttons, tables and the guide's tip boxes.
- Card shadows are soft and tinted with the dark green, from the shadow variables:
  - `--shadow-sm` (0 2px 12px, dark green at 7%): at rest on service, product, shop and testimonial cards.
  - `--shadow-lg` (0 10px 48px, dark green at 14%): on hover, together with a small upward lift. Pricing cards have no shadow at rest and use `--shadow-lg` on hover.
  - `--shadow` (0 4px 28px, dark green at 9%): at rest on form cards, and on hover for the small feature cards, which have no shadow at rest.
- Card background is cream or a cocktail color.
- Spacing: generous. Sections need plenty of vertical breathing room.

## Hero
- Every hero is one flat background color, with no glows or overlays. Each page has its own hero color (see "Page hero colors").
- The dark hero belongs to the homepage only:
  - A flat `--color-card-link` (dark green) background.
  - Text is cream (`--color-bg`): the first heading line, the subtitle and the small tag above the heading. The tag uses subtle cream tints for its border and background.
  - The second heading line is the accent line, in `--color-aperol`.
  - Buttons are inverted: the primary button is cream with `--color-card-heading` text; secondary buttons have a 1px cream border and cream text.
- All other heroes use a cocktail color or cream and follow the color rules for text: on a cocktail-color hero all text uses `--color-card-heading`; on a cream hero general text uses `--color-text`.

## Page hero colors
Each page has its own hero background, so the pages don't all look the same:
- Homepage: `--color-card-link` (dark green), the dark hero described above.
- Gift Bank: `--color-margarita`.
- Bar Services: `--color-aperol`.
- Workshops: `--color-bloody-mary`.
- Kits: `--color-mojito`.
- Home bar guide, privacy and 404: `--color-bg` (cream).

Rule: the first section after the hero must never use the same color as the hero.

## Bilingual
- The site supports English (LTR) and Hebrew (RTL). Every layout must work correctly in both directions.
- Use logical CSS properties (start/end) rather than left/right. Arrows must flip in RTL.

## Voice and copy tone
Playful, warm and confident, like a friend who happens to be a great bartender. Short sentences, a little humor, no corporate language.
Examples from the brand: "and sooooo much more.", "We'll only send fun stuff, we promise.", "100% premium alcohol, 0% plastic."
