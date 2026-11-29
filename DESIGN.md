---
name: YummyBox
description: "A warm-paper recipe desk: one burnt-sienna ink, Spectral display type, and misted glass over a botanical backdrop."
colors:
  burnt-sienna: "#7c2d12"
  burnt-sienna-hover: "#9a3b1c"
  burnt-sienna-soft: "#fdebe0"
  apricot-sienna: "#d97757"
  apricot-sienna-hover: "#e08a6a"
  apricot-sienna-soft: "#3a1f15"
  warm-paper: "#faf7f2"
  cocoa-paper: "#1c1714"
  surface: "#ffffff"
  surface-dark: "#2a201b"
  surface-raised: "#f3efe6"
  surface-raised-dark: "#362a23"
  ink: "#1c1917"
  ink-dark: "#f5efe6"
  ink-secondary: "#57534e"
  ink-secondary-dark: "#b8ab9a"
  ink-muted: "#756d62"
  ink-muted-dark: "#9a8f80"
  line: "#e7e2d8"
  line-dark: "#3a2e26"
  line-strong: "#d6cfc1"
  line-strong-dark: "#4d3f34"
  success: "#15803d"
  success-dark: "#4ade80"
  error: "#b91c1c"
  error-dark: "#f87171"
  glass-cream: "rgba(255, 250, 244, 0.82)"
  glass-cocoa: "rgba(42, 32, 27, 0.55)"
typography:
  display:
    fontFamily: "Spectral, Georgia, 'Times New Roman', serif"
    fontSize: "2.25rem"
    fontWeight: 600
    lineHeight: 1.15
  headline:
    fontFamily: "Spectral, Georgia, 'Times New Roman', serif"
    fontSize: "1.75rem"
    fontWeight: 600
    lineHeight: 1.15
  title:
    fontFamily: "Spectral, Georgia, 'Times New Roman', serif"
    fontSize: "1.375rem"
    fontWeight: 600
    lineHeight: 1.2
  subtitle:
    fontFamily: "Spectral, Georgia, 'Times New Roman', serif"
    fontSize: "1.125rem"
    fontWeight: 600
    lineHeight: 1.5
  body:
    fontFamily: "system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: "system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: "0.875rem"
    fontWeight: 500
    lineHeight: 1.5
  caption:
    fontFamily: "system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: "0.75rem"
    fontWeight: 400
    lineHeight: 1.5
rounded:
  sm: "6px"
  md: "10px"
  lg: "16px"
  full: "9999px"
spacing:
  "0-5": "2px"
  "1": "4px"
  "2": "8px"
  "3": "12px"
  "4": "16px"
  "5": "20px"
  "6": "24px"
  "8": "32px"
  "10": "40px"
  "12": "48px"
  "16": "64px"
components:
  button-primary:
    backgroundColor: "{colors.burnt-sienna}"
    textColor: "{colors.warm-paper}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: "12px 20px"
  button-primary-hover:
    backgroundColor: "{colors.burnt-sienna-hover}"
    textColor: "{colors.warm-paper}"
    rounded: "{rounded.md}"
    padding: "12px 20px"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: "12px 20px"
  input:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: "12px"
  chip-ingredient:
    backgroundColor: "{colors.burnt-sienna-soft}"
    textColor: "{colors.burnt-sienna}"
    typography: "{typography.caption}"
    rounded: "{rounded.full}"
    padding: "2px 8px"
  nav-link-active:
    backgroundColor: "{colors.burnt-sienna-soft}"
    textColor: "{colors.burnt-sienna}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    padding: "4px 12px"
  week-cell-active:
    backgroundColor: "{colors.burnt-sienna-soft}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: "8px 4px"
  dialog-panel:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    padding: "24px"
  app-bar:
    backgroundColor: "{colors.glass-cream}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    height: "64px"
    padding: "8px 12px"
---

# Design System: YummyBox

## Overview

**Creative North Star: "The Editorial Kitchen"**

This is the existing style: a recipe book laid open on a kitchen counter, not a dashboard that happens to contain food. Warm paper carries the content, a single burnt-sienna ink marks what can be acted on, and Spectral sets the names of dishes and pages as if printed. The rest of the machinery — fields, labels, table-like summaries — stays in the system sans so it reads fast and never pretends to be a cookbook page.

Density is calm. Surfaces are wide and evenly spaced, cards hold one idea each, and the page hero states where you are before any control appears. The photograph sits behind the interface as a fixed ambient layer; glass panels keep text legible above it without hiding that the app lives over a real kitchen photograph. Food photography is content, always cropped to 16:9 and never used as decoration.

Motion is short and subordinate: 200–250ms enters and exits, a 0.97 press scale, and a 1.02 focus scale on buttons. Reduced motion, reduced transparency, coarse pointers, low-power devices, and `prefers-contrast: more` each get a defined degradation tier rather than an all-or-nothing switch.

**Key Characteristics:**
- Warm paper and one burnt-sienna accent; no secondary brand hue.
- Spectral display type over a neutral system sans.
- Fixed botanical backdrop with misted-glass chrome; opaque surfaces for content.
- Radius lock: 16 containers, 10 controls, 6 compact rows, full pills.
- Flat at rest; depth arrives as hover lift, dialog elevation, or glass blur.
- Symmetric light and dark themes built on warm brown, not gray.

## Colors

The palette is a warm paper stack with one ink: cream, cocoa, sand, stone, and a single roasted sienna that carries every action.

### Primary
- **Burnt Sienna** (`#7c2d12`): the only brand accent. Filled primary buttons, link hover, focus rings, active navigation pill, selected week fill and border, chip text, the 2px tinted top border on form cards, and the drop-zone pulse. Its hover deepens to `#9a3b1c`.
- **Apricot Sienna** (`#d97757`): the same ink in dark mode. Text and emphasis inside dark surfaces; `#e08a6a` on hover. Filled dark buttons use dark cocoa text on it.
- **Sienna Wash** (`#fdebe0` light, `#3a1f15` dark): soft fill under sienna text — ingredient chips, active nav links, selected calendar weeks, `--color-primary-soft` focus halos.

### Neutral
- **Warm Paper** (`#faf7f2`): light page background behind the ambient image and the tint source for glass. In dark mode the base becomes **Cocoa Paper** (`#1c1714`).
- **Surface** (`#ffffff` / `#2a201b`): cards, dialogs, inputs, picker panels, cooking view. Content always sits on an opaque surface.
- **Raised Surface** (`#f3efe6` / `#362a23`): import cards, empty states, image tiles, dropdown hover.
- **Pressed Charcoal** (`#1c1917`) / **Warm Chalk** (`#f5efe6`): body text and headings.
- **Stone Grey** (`#57534e`) / **Mushroom Linen** (`#b8ab9a`): secondary copy, hero subtitles, instructional text.
- **Driftwood** (`#756d62`) / **Smoked Oat** (`#9a8f80`): muted meta, placeholders, calendar weekday labels.
- **Sand Line** (`#e7e2d8`) / **Peat Line** (`#3a2e26`): default 1px borders. Stronger edges use `#d6cfc1` / `#4d3f34`.
- **Misted Paper** (`rgba(255, 250, 244, 0.82)`) and **Misted Cocoa** (`rgba(42, 32, 27, 0.55)`): the glass fills. Strong glass raises the cream to 0.92 and the cocoa to 0.82.

### Semantic
- **Garden Green** (`#15803d`) / **Sprout Green** (`#4ade80`): success text, ready dots, completed Bring! sends, with wash backgrounds `#f1f6ee` / `#0f2418`.
- **Chili Red** (`#b91c1c`) / **Coral Alert** (`#f87171`): error text, validation, destructive hover, with wash backgrounds `#fbf0ee` / `#2a1517`. Light-mode error text inside import cards lifts to `#fca5a5` in dark.

### Named Rules

**The One Ink Rule.** Burnt sienna is the only accent. Keep it under roughly 10% of a viewport: actions, selection, and one active nav pill. Success and error exist only to report state; never use them as decoration or category colors.

**The Glass Has a Job Rule.** Glass belongs to fixed chrome and canvas-level panels over the ambient photograph: app bar, page heroes, planner calendar and plan panels, footer, confirm dialog. Data and content sit on opaque Warm Paper, surface, or raised-surface cards. Never place body text directly on the photograph.

**The Warm Dark Rule.** Dark mode is dark brown (`#1c1714`), not gray or blue-black; surfaces step up to `#2a201b` and `#362a23`, and the accent lightens to apricot. Shadows in dark become black-based (`0 4px 14px rgb(0 0 0 / 0.22)`).

## Typography

**Display Font:** Spectral (self-hosted 400/500/600 plus italics, Georgia fallback)
**Body Font:** system-ui stack (`-apple-system`, `BlinkMacSystemFont`, `Segoe UI`, sans-serif)

**Character:** Spectral gives page titles and dish names printed-recipe authority; the system sans keeps controls, fields, and data unremarkable and fast. The pairing is editorial but not nostalgic: no small caps, no letterspaced uppercase, no third face.

### Hierarchy
- **Display** (600, 36px/1.15): the cooking view's dish name only.
- **Headline** (600, 28px/1.15): page hero titles (`Meals`, `Meal Planner`, `Settings`), plan detail headers.
- **Title** (600, 22px/1.2): dialog titles, settings card titles, section headings.
- **Subtitle** (600, 18px/1.5): meal card names. Plan cards drop to 16px/1.3 to fit the denser grid.
- **Body** (400, 16px/1.5): form text, instructions, dialog copy; paragraphs use Stone Grey/Mushroom Linen. Hero subtitles cap at 65ch; empty-state prompts at 32ch.
- **Label** (500, 14px/1.5): field labels, nav links, buttons, plan-lead text.
- **Caption** (400–500, 12px/1.5): chips, calendar weekdays, card meta, footer, helper text.

### Named Rules

**The Two-Voice Rule.** Spectral names content; the system sans runs the machinery. Never set a button, input, chip, nav link, or caption in the serif. Never set a recipe title in the sans.

## Layout

The shell is one centered column: body padding 16px (24px at ≥768px), `main` at `min(100% - 2rem, 1280px)`, 32px vertical gap between hero and content, 48px bottom padding. The app bar is sticky at 64px, 16px margin below, and 16px radius, so the ambient photograph stays visible around it.

- **Meal collection**: one column below 768px, then `repeat(auto-fill, minmax(280px, 1fr))` with 20px gaps (16px on mobile). Cards are equal-height rows; the title clamps to three lines and the chip/date footer pins to the bottom.
- **Planner**: single column below 768px; at ≥768px a 300px sticky calendar beside a fluid detail panel with a 24px gap. The calendar uses seven equal day columns inside each week row.
- **Plan detail**: plan meals use `minmax(180px, 1fr)` at 12px gaps (two columns on mobile); the ingredient summary uses `minmax(180px, 1fr)` at 8px gaps. The add-meal tile is a dashed grid item.
- **Route widths**: settings caps at 34rem, spontaneous cooking at 880px, the cooking view at 48rem. Dialogs: add 960px (90vw, full width below 768px), edit 640px, meal picker 480px, confirm 420px.
- **Breakpoints**: 399px (tight month nav), 639px (image tiles stack), 767px/768px (navigation labels, planner columns, touch targets). Below 768px every button gets a 44px minimum height.
- **Spacing rhythm**: a 4px scale, with 8/12/16/24/32 as the everyday steps and 48/64 for empty states and page bottoms.

**The Paper First Rule.** Leave the ambient photograph visible only around the shell: a 16px body inset and the gaps between glass panels. Content never competes with the image for legibility.

## Elevation & Depth

Layered glass over ambient light. The base is a fixed botanical photograph that never scrolls; cream glass floats above it with blur and saturation, and opaque content surfaces float above that. Shadows are warm, low-opacity brown and stay subordinate to the glass. The form and create cards add a 2px sienna-tinted top edge (`rgb(124 45 18 / 0.15)`, apricot-tinted in dark) as a quiet accent rather than a shadow.

### Shadow Vocabulary
- **Resting card** (`0 1px 2px rgb(60 40 25 / 0.04)`): meal cards, form cards, image tiles at rest.
- **Hover card** (`0 4px 12px rgb(60 40 25 / 0.08)`): cards on hover, lifted `translateY(-2px)`.
- **Floating panel** (`0 8px 24px rgb(60 40 25 / 0.10)`): dialogs, dropdowns, picker panels.
- **Primary glow** (`0 4px 14px rgb(124 45 18 / 0.14)`): the spontaneous generate CTA; black-based in dark.

### Glass
- Standard: `rgba(255, 250, 244, 0.82)` with `backdrop-filter: blur(16px) saturate(160%)`, a 1px translucent light border, and an inset highlight gradient.
- Strong: raise the fill to 0.92 for app-bar menus, confirmation panels, and the footer.
- Degradations: blur drops to 6px under reduced motion, coarse pointers, or `.low-power`; `prefers-reduced-transparency` and `@supports not (backdrop-filter)` fall back to the opaque strong fill. Dark glass uses cocoa at 0.55/0.82 with white borders at 0.10/0.06.
- Scrims: dialogs use `rgba(28, 25, 23, 0.65)` in light and `rgba(0, 0, 0, 0.75)` in dark.

### Named Rules

**The Flat-By-Default Rule.** Opaque surfaces are flat at rest. Shadow and lift appear only as a response to state — hover, open menu, dialog. Depth otherwise comes from the glass layer and the photograph beneath it.

## Shapes

Gently curved everywhere; there are no square corners. The radius lock is 16px for containers, page heroes, cards, dialogs, and empty states; 10px for controls, inputs, menu panels, summary cards, and inner cards; 6px for compact menu rows and small inner surfaces; full pills for navigation links, chips, icon buttons, and state badges. Day chips are 24–28px circles.

Borders are 1px hairlines in Sand Line/Peat Line; dashed 2px marks interactive empty zones (image tiles, empty states, add-meal tile). Media is clipped by its 16:9 frame, never letterboxed. The only heavier rule is the 2px tinted top edge on form and create cards.

**The Radius Lock Rule.** A new container gets 16px, a new control 10px, a pill 9999px. Do not introduce intermediate radii for one component.

## Components

### Buttons
- **Shape:** 10px radius, 12px × 20px padding, medium label type, 1.3 line-height.
- **Primary:** burnt sienna fill with warm-paper text; hover `#9a3b1c`; disabled 50% opacity and `not-allowed`. Dark mode swaps to apricot with cocoa text.
- **Ghost:** transparent with a strong hairline; hover fills raised surface. `danger-ghost` turns error-red text and error wash on hover.
- **Compact:** 4px × 12px, 12px type, full pill — used beside chips and field labels.
- **Icon:** 36px square minimum, 10px padding. Small actions on media are 32px and borderless inside a glass capsule.
- **States:** press `scale(0.97)`; focus `scale(1.02)` plus a 2px sienna outline at 2px offset (3px inside glass); hover transitions 150–200ms.

### Chips
- **Style:** full pill, 12px / 500 type, 2px × 8px padding. Ingredient count uses sienna text on Sienna Wash. State chips use neutral (raised surface + line), success (green text/dot on success wash), or alert (red on error wash) with an optional 0.4rem dot.
- **State:** chips are informational, never interactive; the only clickable chip-like control is the compact button.

### Cards / Containers
- **Meal card:** opaque surface, 16px radius, 1px hairline, resting shadow, clipped 16:9 media, 16px body padding, Spectral 18px name clamped to three lines, two-line ingredient preview, footer with chip left and "last planned" right. Hover lifts 2px to the hover shadow; edit/delete actions live in a glass capsule over the media and reveal on hover/focus or stay visible on touch. The cover is a stretched link, never a nested button inside a link.
- **Plan meal card:** same surface and radius at a smaller 180px minimum; 16:9 media, 16px/1.3 title clamped to three lines, chip pinned to the card bottom, remove button as a 28px glass circle at the media's top-right.
- **Summary card:** 10px radius, 8px × 12px padding, surface fill; ingredient name and quantity wrap, with a 32px circular Bring! button.
- **Cooking view:** 48rem panel, surface fill, clipped 16:9 hero (148px band when no photo), 24px padding, two columns from 768px, ingredients with right-aligned quantities and a servings stepper.
- **Image picker:** a two-column tile grid (stacked below 640px) of 2px dashed 16px-radius tiles at 96px minimum height; hover turns the border solid sienna with a wash, and the drag-active tile adds a 1px inset sienna ring. A URL row pairs the 10px input with a ghost Load button. Tile labels use 14px secondary text; the drop-zone overlay is strong glass with a dashed sienna frame.
- **Empty state:** raised or transparent dashed 2px frame, 96px line icon at 85% opacity, centered copy, optional ghost action.

### Inputs / Fields
- **Style:** 12px padding, 10px radius, 1px Sand Line, surface fill, body type; placeholders in Stone/Driftwood.
- **Focus:** 3px Sienna Wash halo with a sienna border for pointer focus; keyboard focus inside glass uses a 3px sienna outline at 2px offset. Never remove the outline.
- **Error:** error-wash panel with 1px Chili border and red text; field-level failures name the field and limit.
- **Disabled:** 50% opacity on controls; disabled buttons keep the `not-allowed` cursor.

### Navigation
- **App bar:** sticky glass at 64px height and 16px radius; soup mark at 24px on the left, nav pills to its right, then a settings link, theme cycle, and language switcher. The active pill is Sienna Wash with sienna semibold text and `aria-current="page"`; hover uses the glass scrim.
- **Pills:** 4px × 12px padding, full radius, 14px medium labels; below 768px the labels are visually hidden and only the 16px icons remain, while the buttons keep their accessible names.
- **Menus:** surface panels with 10px radius, 8px padding, 6px-radius rows, floating shadow.

### Planner Week Cell
Seven 28px day circles (24px on mobile) in a 10px-radius row button. Transparent at rest; hover fills surface with a hairline; the current week gets a surface fill and soft sienna border; a week with a plan gets a surface fill plus a 7px sienna badge dot at the top-right; the selected week takes the Sienna Wash fill and sienna border. Past weeks drop to 45% opacity. Today's circle is filled burnt sienna with warm-paper text.

### Dialogs
Full-screen scrim at 65%/75% with a centered panel: surface at 16px radius for add/edit forms, meal picker, and the confirm's strong glass. Titles use the Spectral title role; body copy is secondary Stone. Sections are separated by hairlines, not cards. The panel is focus-trapped, Escape closes, and the scrim itself is clickable to dismiss. Add-meal is a 960px two-pane workspace on desktop; its import block is recessive raised surface; the confirm panel is 420px with actions right-aligned (cancel ghost, confirm primary).

## Do's and Don'ts

### Do:
- **Do** keep burnt sienna for actions, selection, and one active nav item; target under 10% of any viewport.
- **Do** put text and data on opaque surfaces, and reserve glass for chrome and canvas panels over the photograph.
- **Do** use the two voices: Spectral for dish/page/section names, system sans for every control and caption.
- **Do** hold the radius lock: 16 containers, 10 controls, 6 compact rows, full pills.
- **Do** crop food imagery to 16:9 inside a reserved frame; use the 148px empty hero band when there is no photo.
- **Do** keep light and dark symmetric with Warm Paper/Cocoa Paper and apricot accent, including the warm-brown shadows.
- **Do** honor the degradation tiers: reduced motion (blur 6px, transitions near zero), reduced transparency (opaque glass), coarse pointers, low power, higher contrast.
- **Do** keep card footers and chips bottom-aligned across a row, and clamp long dish names to three lines with the full name in the `title` attribute.
- **Do** make every dialog keyboard-reachable: focus trap, Escape, visible focus ring, and a named close control.

### Don't:
- **Don't** add a second accent hue, category colors, or decorative use of success/error.
- **Don't** set buttons, inputs, nav links, or body copy in Spectral.
- **Don't** use pure black surfaces or cool grays in dark mode; stay on the cocoa ramp.
- **Don't** place body text directly on the ambient photograph or let media escape its 16:9 frame.
- **Don't** use square corners or 1px-border-only separation where glass is the intended layer.
- **Don't** animate longer than 250ms, lift more than 2px, or scale more than 1.02 outside the press state.
- **Don't** nest interactive elements inside the meal card's cover link; use a stretched link plus overlay buttons.
- **Don't** invent new spacing values outside the 4px scale or new radii between 6/10/16/full.
