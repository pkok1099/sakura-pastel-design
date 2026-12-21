---
name: sakura-pastel-design
description: Design interfaces in a soft sakura-pastel assistant style — near-white pink background, white large-radius cards, magenta-pink primary action, pink-to-periwinkle hero gradient, pastel icon circles, status pill, and an optional chibi mascot slot, for web/HTML prototypes and Android (XML or Jetpack Compose). Use when the user asks for this pink pastel theme, March-7th-assistant-like UI, sakura/kawaii pastel, or wants a UI redrawn in this style.
metadata:
  author: "pkok1099"
  version: "1.2.0"
  source: "March7thAssistant Android screenshot (moesnow/March7thAssistant README_Android.png), sampled 2026-12-21; style recreated from observation, no character artwork copied"
---

# Sakura Pastel Design

## What this style is

A soft companion-assistant look: the app feels like a friendly helper, not a
tool panel. Identity comes from five things together:

1. **Near-white pink ground** — the page is barely pink, never saturated.
   Cards are white and separate by a hairline pink border, not heavy shadow.
2. **One magenta-pink primary** — a single saturated pink carries the main
   action and selected state. Everything else stays pastel or neutral.
3. **Pink-to-periwinkle hero gradient** — the top status card washes from
   pale pink on the left to pale blue-violet on the right.
4. **Pastel icon circles** — feature icons sit in soft tinted circles
   (mint for permission/ok, pink for task, blush for status), glyph in a
   deeper shade of the same hue.
5. **Large radii everywhere** — cards 20-24dp, buttons full pill, chips pill.
   Nothing sharp-cornered except text.

An optional chibi mascot occupies the right side of the hero card and a
small avatar sits beside the title. The mascot is a slot, not a requirement:
use the product's own character or none. Never copy another product's
character artwork.

If the result looks like generic Material You pink, it failed: the ground is
too saturated, radii too small, or the primary pink appears in more than
one place per screen. If it looks like a candy game UI, it also failed:
this style is calm, mostly white, with pink as seasoning.

## Philosophy first

Animation and decoration follow the product's purpose and what the user
wants to see and feel. This style is a feeling choice: gentle, reassuring,
companion-like. It suits assistants, automation helpers, consumer utilities,
wellness, and fan/community tools. It is wrong for dense professional tools,
finance, security consoles, and e-commerce checkout (minimize decoration
there). State the tradeoff when the fit is doubtful.

Motion is soft and springy: cards settle, the mascot idles subtly, progress
segments fill left to right. Prefer critically damped springs, no bounce on
large surfaces, slight overshoot only on small pills/icons. Motion must be
visibly real on device, not only described. App animations do not follow
the system animation scale.

## Tokens

### Color (sampled from the reference, then normalized)

| Token | Value | Use |
|---|---|---|
| `sakura-bg` | `#FDF4FA` | page background |
| `sakura-surface` | `#FFFFFF` | cards |
| `sakura-border` | `#F3DCE8` | card hairline border |
| `sakura-ink` | `#2B1B24` | primary text (warm near-black, never pure black) |
| `sakura-muted` | `#8A6B7A` | secondary text |
| `sakura-primary` | `#E25391` | main CTA, selected nav label, links |
| `sakura-primary-pressed` | `#C93E7C` | pressed CTA |
| `sakura-on-primary` | `#FFFFFF` | text on CTA |
| `sakura-hero-start` | `#FBE3F0` | hero gradient left |
| `sakura-hero-end` | `#E3E7FB` | hero gradient right (periwinkle) |
| `sakura-info` | `#FBEAF2` | info/notice card fill |
| `sakura-selected` | `#FCE4F0` | selected nav pill, filter chip |
| `sakura-mint` | `#DFF3E4` / glyph `#2E9E5B` | permission / ok icon circle |
| `sakura-blush` | `#FCE0EE` / glyph `#D14D8B` | task icon circle |
| `sakura-lilac` | `#E7E4FA` / glyph `#6C63C7` | status icon circle |
| `sakura-ok` | `#2E9E5B` | ready/done dot and text |
| `sakura-stop` | `#3A2A33` | stop/destructive-solid button (warm dark, not red) |

Dark mode: keep the same hue family, do not invert to grey. Ground
`#241419`, surface `#2E1B23`, border `#472A38`, ink `#FBEFF5`, muted
`#C4A3B4`, primary `#F07BAC`, hero gradient `#3D2233` → `#262A4A`,
selected `#472A3C`. Verify contrast on device; pastel on dark fails fast.

Contrast rules: body text is `sakura-ink` on white/bg (passes easily).
`sakura-muted` is for secondary text only, never below 12sp. White text on
`sakura-primary` is for large/bold CTA labels only. Pastel fills never carry
white text; glyphs and labels on pastel use the deep shade.

### Shape and spacing

- Page padding 16dp; card gap 12dp; card inner padding 16dp.
- Card radius 20dp (hero 24dp); button radius full pill, height 52-56dp.
- Hairline border 1dp `sakura-border` on white cards; shadow only a soft
  2dp pink-tinted elevation, or none. Flat with border is the default.
- Icon circle 40dp, glyph 20dp.
- Bottom nav: white/translucent bar, selected item gets a
  `sakura-selected` pill behind the icon and a pink label; unselected are
  muted ink. No indicator bar, no badge unless real.

### Type

Rounded, friendly sans (Nunito or system rounded where available); title
20sp bold, hero headline 22-24sp bold, card title 15-16sp semibold, body
13-14sp, caption 11-12sp muted. Informative feature names, no redundant
subtext: a row says what it is; supporting text only carries state
("Ready", "Tap to change"), never a restatement of the title.

## Components

### Header
Small round avatar (mascot head or app mark) + app name bold, left aligned.
No app bar surface, no shadow; it sits on the pink ground.

### Hero status card
Gradient card, radius 24dp. Inside, left column: status pill (white 70%
alpha, colored dot + label: ready green, running pink, done green),
headline, one or two lines of muted explanation. Right: mascot slot
(about 35% width, bottom-aligned, may overflow the card bottom slightly).
Running state adds segmented progress under the text: 4-6 segments,
filled segments `sakura-primary`, remaining white 50%, tiny labels under
each segment. The hero answers "what is happening now" in one glance.

### Feature cards
Two-column grid of white cards for the top choices (permission method,
current task), full-width card below for status. Each: pastel icon circle
top-left, chevron top-right (affordance signifier, never remove it),
caption label muted, value bold, state line colored (green ready, muted
hint). Whole card is the touch target, minimum 44dp.

### Info cards
`sakura-info` fill, radius 16dp, small info glyph + 12-13sp text. For
notices the user must read once. Maximum two stacked; more means the copy
is wrong.

### Result list
White card, title semibold, rows of green check + item + muted result,
right-aligned pink text link ("View log") at the bottom. No dividers
between rows; spacing separates.

### Primary action
Full-width pill, `sakura-primary`, white bold label with a small leading
glyph (play triangle). Stop state swaps to `sakura-stop` with a square
glyph. One primary action per screen; secondary actions are text links or
quiet outlined pills.

### Sheets and choices
Sheet-first: menus, details, forms, confirmations, and choices open as a
stackable bottom sheet over the page, white, top radius 24dp, grab handle,
only as tall as its content needs. Close only via tap outside or handle
drag; closing slower than opening; spring motion, firm and critically
damped. Main pages stay pages.

### Lists (apps, items)
White cards or one white card with spaced rows: icon left (app icons keep
their own artwork, no pastel circle behind real app icons), name bold,
package/state line muted with small status chips, control right (switch in
primary pink when on). Filter chips: pill, selected `sakura-selected` with
pink label and count badge, unselected white with border. Search field:
white pill, hairline border, pink focus border.

Performance is part of the style: a pastel list that janks is broken.
Cache icons and labels, compute row data off the main thread, never decode
icons per recomposition.

## Motion

- Screen enter: hero card rises 8dp and fades, feature cards stagger
  30ms apart, critically damped spring.
- Status change: pill dot pulses once; hero gradient cross-fades between
  states; mascot swaps pose with a small squash.
- Progress: segments fill with a spring, label under the active segment
  turns ink, others muted.
- Press: cards scale to 0.98, CTA darkens to pressed token. No ripple
  flood; a soft pink ripple at low alpha is acceptable on Android.
- Respect reduced motion by removing stagger and mascot idle, keeping
  state changes instant.

## Do / do not

Do: keep the ground near-white, one saturated pink per screen, white cards
with hairline borders, pastel icon circles, chevrons on rows that open
something, state text in color, mascot as a slot.

Do not: saturate the background pink, gradient every card, put white text
on pastel, use pure black text, shrink radii to Material defaults, add
decorative subtext under every label, copy the reference app's character,
or mix this with felt/acrylic/Xiaoxiaohui materials in one app. One
material identity per app.

## Implementation notes

Web/HTML: CSS variables from the tokens, `border-radius: 20px`, hero
`linear-gradient(100deg, #FBE3F0, #E3E7FB)`, CTA pill. Sparkle accents
(four-point star, pink and periwinkle, low alpha) only in marketing/
showcase framing, not inside the app UI.

Android Compose: map tokens onto a custom color scheme (surface white,
background sakura-bg, primary sakura-primary, outlineVariant sakura-border),
shapes large = 20dp, extraLarge = 24dp. Raw Foundation or Material3 both
work; if Material3, override ListItem/Switch colors so no default purple
leaks. XML: same tokens as colors.xml + shape drawables; the style does
not require Compose.

Verify on device: contrast of muted text on bg, hero gradient banding,
mascot overflow clipping, nav pill alignment, and list scroll smoothness
with real data volume.

## Precise measurements

Use these numbers, not approximations. Deviate only with a stated reason.

| Element | Size |
|---|---|
| Page side padding | 16dp |
| Card gap (vertical) | 12dp |
| Card inner padding | 16dp |
| Hero card radius / padding | 24dp / 18dp |
| Hero mascot slot | 112dp wide, bottom aligned, overflow max 6dp |
| Status pill | height 24dp, padding 10dp horizontal, dot 7dp, text 11sp semibold |
| Feature card min height | 104dp |
| Icon circle / glyph | 40dp / 20dp |
| Chevron | 18dp, muted, top-right of card |
| Info card radius / padding | 16dp / 14dp |
| CTA height / radius | 54dp / full pill |
| CTA label | 16sp bold, glyph 18dp, gap 8dp |
| Bottom nav height | 64dp + safe area |
| Nav selected pill | 56x32dp behind icon, radius full |
| Nav icon / label | 22dp / 11sp |
| Filter chip height | 34dp, padding 12dp horizontal |
| Search field height | 48dp, radius full |
| List row min height | 64dp, icon 40dp, switch 52x32dp |
| Sheet top radius / handle | 24dp / 36x4dp, 8dp from top |
| Touch target minimum | 44dp everywhere |

Type scale: title 20sp bold, hero headline 23sp bold, section 16sp
semibold, card value 16sp bold, body 14sp, caption 12sp, micro 11sp.
Line height 1.35 body, 1.2 headline. Letter spacing 0; never tracked-out
uppercase eyebrows in this style.

## States

Every interactive element defines all of: default, pressed (scale .98,
primary to pressed token), disabled (40% alpha, no shadow), focused
(2dp primary outline offset 2dp), selected (selected fill + pink label +
non-color cue). Status colors are semantic only: green ready/done, pink
running/active, warm dark stop, red only for real errors. A state shown
by color alone is a defect; pair it with dot, label, icon, or position.

Empty, loading, and error states keep the same card shapes: skeleton cards
in `sakura-info` with shimmer off (calm style), empty state with mascot
slot or pastel circle + one line + one action, error in info card with
error-red glyph but ink text.

## How to use this skill

1. Read this file fully before designing. Do not design from the name.
2. State the fit: what the user should feel, and whether sakura pastel
   serves the product purpose. If doubtful, say so before building.
3. Map existing screens to components above; list what has no mapping
   instead of inventing new component families.
4. Apply tokens exactly; no new pink shades without adding them here.
5. Build one screen first (home/hero), verify against the checklist,
   then roll to the rest. Identity errors compound if built all at once.
6. Deliver with the test report below, labeled DIUJI (tested) versus
   HANYA-DIBACA (only read). Never claim device feel from a screenshot.

## Code starting points

Web CSS variables:

```css
:root{
  --sakura-bg:#FDF4FA; --sakura-surface:#FFFFFF; --sakura-border:#F3DCE8;
  --sakura-ink:#2B1B24; --sakura-muted:#8A6B7A; --sakura-primary:#E25391;
  --sakura-primary-pressed:#C93E7C; --sakura-info:#FBEAF2;
  --sakura-selected:#FCE4F0;
  --sakura-hero:linear-gradient(100deg,#FBE3F0,#E3E7FB);
  --radius-card:20px; --radius-hero:24px;
}
```

Compose: define a `SakuraColors` object with the token values, map to
`lightColorScheme(background, surface, primary, outlineVariant, onSurface,
onSurfaceVariant)`, shapes `large=20.dp, extraLarge=24.dp`. Switch checked
track = primary, thumb white. Dynamic color off; the palette is fixed.

XML: colors.xml with the same names, shape drawables for card (20dp,
1dp border), CTA selector (primary/pressed pill), hero gradient drawable
(angle 10, start/end tokens). Same numbers, no Compose required.

## How to test

### Static checks (every delivery)
- [ ] Ground is sakura-bg, cards white with hairline border, one saturated
      pink per screen.
- [ ] Radii, paddings, heights match the measurement table.
- [ ] Chevrons on every row/card that opens something.
- [ ] No redundant subtext; supporting text carries state only.
- [ ] Contrast: ink on bg/surface, muted only secondary >=12sp, white on
      primary only bold CTA, no white text on pastel.
- [ ] Touch targets >=44dp; layout holds at font scale 1.3 and 2.0
      (labels wrap or shrink, never clip the value).

### Interaction checks (probe or device)
- [ ] Primary action toggles state with visible progress and timer/values
      updating; stop state uses warm dark, not red.
- [ ] Sheets: open as sheet, tap inside does not dismiss, tap outside and
      handle drag dismiss, closing slower than opening, rises above
      keyboard, stackable where nested.
- [ ] Nav: selected pill + pink label, page content transitions while
      dock stays put, auto-hide on scroll if the product uses it.
- [ ] Lists with real volume (hundreds of rows): scroll without jank,
      icons/labels cached, search/filter does not block frames.
- [ ] Reduced motion: no stagger/idle, state changes still clear.

### Device verdict (required before "berhasil")
Screenshot evidence from the user's device overrides code-level claims.
Check: gradient banding on the hero, muted text legibility outdoors,
mascot overflow clipping, nav pill alignment, switch feel, sheet drag
velocity inheritance. A test passing while the device differs is itself
a defect to fix.

### Scoring rubric (report the score with delivery)
Score 0-2 each: ground/card separation, single-primary discipline, hero
composition, icon-circle system, type hierarchy, radii/spacing precision,
state clarity without color alone, sheet behavior, list performance,
dark-mode family resemblance. 18-20 ship, 14-17 fix listed gaps,
below 14 redo the screen. Name every point lost; no silent deductions.

## Variants

- **Sakura light (default)**: tokens above.
- **Sakura dark**: dark tokens above; primary brightens, ground stays
  warm dark pink-brown, never neutral grey.
- **Sakura minimal**: no mascot, no hero gradient (info fill instead),
  for utilities that want the calm without the companion. Everything
  else unchanged.
- Accent swaps (periwinkle primary, mint primary) are new variants:
  change primary + selected + hero end together, keep ground/border/ink,
  and record the variant here before shipping it.

## Anti-patterns

- Saturated pink background or gradient on every card.
- Material default purple leaking through switches, ripples, or focus.
- White text on pastel fills; pure black text; grey dark mode.
- Mascot copied from another product; sparkles inside app UI.
- Dense tables, hairline dividers everywhere, sharp corners.
- Bouncy motion on sheets/navigation; animation following system scale.
- Redundant subtext, tracked uppercase eyebrows, badge decoration.
- Pastel list that janks: uncached icons/labels, main-thread filtering.

## Color palette rules

- Ratio per screen: ~70% ground+white, ~20% pastel tints, ~8% ink/muted
  text, ~2% saturated primary. If primary exceeds a CTA + selected state
  + one link, something is wrong.
- Exactly one saturated color per screen: sakura-primary. Pastel tints
  (mint/blush/lilac/info/selected) are fills only, always with deep-shade
  glyph or ink text, never white text, never as CTA.
- Semantic colors never decorate: green = ready/done/ok only, pink =
  active/running/primary, warm dark = stop, red = real error only.
- Hero gradient is the only gradient in the app. Direction 100deg,
  pink left to periwinkle right, both stops pastel. No gradient text,
  no gradient buttons, no gradient nav.
- Borders are hairline sakura-border; dividers inside cards are avoided,
  spacing separates. Shadow, if any, is pink-tinted and soft; grey
  elevation shadow is a defect.
- Dark mode keeps hue family: warm pink-brown ground, brighter primary,
  same pastel logic at lower lightness. Neutral grey dark mode is wrong.
- New color needs a token, a role, and an entry in this file before use.
  One-off hex in a screen is a defect.

## Layout rules (length, width, proportion)

- Content column: full width minus 16dp each side on phones; max content
  width 560dp centered on tablet/foldable, ground fills the rest.
- Hero card: full content width, height content-driven, min 132dp,
  max 40% of viewport height. Mascot slot 112dp, never wider than 38%
  of card width; text column min 55%.
- Feature grid: 2 columns equal width, gap 12dp; odd item spans full
  width. Card aspect roughly 1.15:1, min height 104dp.
- CTA: full content width, 54dp, fixed above bottom nav with 12dp gap,
  or in-flow at content end; never floating over list rows.
- Bottom nav: full width, 64dp + safe area; 3-5 items equal width;
  selected pill 56x32dp centered behind icon.
- List rows: full width card or grouped card; row min 64dp; icon 40dp;
  trailing control zone fixed 64dp so switches align in a column.
- Sheets: full width, top radius 24dp, height = content, max 92% screen;
  detents only when content scrolls (50% / 92%).
- Nothing touches screen edges except ground, nav bar, and sheets.

## Gap and spacing rules

Spacing scale (dp): 4, 8, 12, 16, 20, 24, 32. No other values.
- 4: dot-to-label, chip inner, icon badge.
- 8: icon-to-text in rows, segment gaps, chip gaps.
- 12: card-to-card, grid gap, CTA-to-nav.
- 16: page padding, card inner padding, section title to content.
- 20: hero inner padding (18 acceptable), header to hero.
- 24: section-to-section.
- 32: empty-state breathing room only.
Vertical rhythm: header 12 top, hero, 12, feature grid, 12, status card,
12, info cards, 16, CTA. Optical alignment beats mathematical: icon
circles align by circle edge, text by baseline.

## Transition and motion rules

- Springs, not durations, for UI motion: firm critically damped
  (damping ratio 1.0) for sheets/pages, stiffness ~300 opening,
  ~200 closing (closing slower). Small pills/icons may overshoot
  slightly (damping 0.8). No linear, no bounce on large surfaces.
- Page transitions: content cross-fades/slides 12dp; bottom nav dock
  stays put and does not participate. Nav auto-hide on scroll down,
  returns on scroll up, spring.
- Stagger: 30ms per card, max 6 items staggered, then instant.
- Theme switch (light/dark): ink-spread reveal from the toggle point —
  snapshot old theme, reveal new theme through an expanding organic
  mask (noise-distorted circle) over 600-900ms, ease-out. Android:
  capture bitmap, AGSL RuntimeShader mask API 33+, fallback circular
  reveal, fallback cross-fade. Web: View Transitions API with clip-path
  circle + SVG turbulence displacement, fallback cross-fade. The toggle
  icon morphs sun/moon during the spread. Reduced motion: cross-fade
  150ms. Never animate every color property individually; one mask.
- State morphs: connect CTA pink -> progress segments -> connected
  state; stop swaps to warm dark. Switch thumb slides with spring,
  track color cross-fades 150ms.
- App animations ignore system animation scale. Motion must be visible
  on device; described-only motion is not done.

## Other rules

- Iconography: rounded outline icons, 2dp stroke, filled only for
  selected nav and status glyphs. One icon family per app.
- Imagery: mascot/original illustration only in hero and empty states;
  photos, if any, radius 16dp inside white card padding.
- Numbers: tabular figures for timers, speeds, counters; units muted
  and smaller; locale-correct formatting for the UI language.
- Copy: informative names, state in supporting text, no redundant
  subtext, no marketing voice inside utility screens.
- Accessibility: 44dp targets, contrast rules above, state never by
  color alone, font scale 2.0 without clipping values, TalkBack labels
  on icon-only controls, focus order follows visual order.
- Performance: cache icons/labels, row data computed off main thread,
  gradient/hero layers cached, no per-frame blur. A pretty list that
  janks fails the style.
- One material identity per app: do not mix sakura pastel with felt,
  acrylic, or Xiaoxiaohui in the same product.
