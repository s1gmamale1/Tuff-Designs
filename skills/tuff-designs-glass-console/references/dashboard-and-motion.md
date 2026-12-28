# The dashboard layer — layout, data displays, interaction, motion

Where `tokens-and-components.md` describes the base language read from the live
Sigma Dashboard, this file describes the **dashboard layer** the owner approved
on 28 Dec 2026: the liquid-glass chrome treatment, the way a screen full of
figures is laid out, how each figure is drawn, and how all of it moves.

**What it is drawn from.** A Home-screen redesign sample: two 1440 × 900
canvas frames (dark and light), one 390 × 844 phone frame, a style sheet, and
an animated HTML companion that rebuilds the dark/light frames as real DOM.
The companion is where every number below was measured in Chrome.

**What it is not.** It is not applied to the app yet, and it is **Mocked** —
every person, figure, date and series on it is synthetic placeholder data.
Take the geometry, the roles, the recipes and the rules. Never take a number,
a name or a series shape from it into a product.

**Font.** The canvas frames were set in Inter only because the mockup tool had
no system stack. The style's font is still
`system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif`.
Do not adopt Inter.

Throughout, **Built** marks what the animated companion actually implements and
what was measured there; **Spec-only** marks what the notes describe but
nothing implements.

---

## 1. The grid

| | Desktop sample | Phone sample |
|---|---|---|
| Frame | 1440 × 900 | 390 × 844 |
| Outer gutter | 80 | 16 |
| Content column | 1280 | 358 |
| Top pad | 20 | 12 |
| Vertical rhythm between bands | 18 | 12 |
| Column gap inside a row | 16 | 12 |

Desktop bands, measured in the companion (top → bottom edge in px):
topbar 20–76 · greeting 94–156 · KPI row 174–314 · main row 332–580 ·
work list 598–834 · bottom band 834–900.

The content column is `position: relative; z-index: 2`, the bubble field
`z-index: 1`, the aurora `z-index: 0` and `position: fixed`.

The sample's 1280 column is a fixed sample layout, not a breakpoint: at
1280 × 800 it fills the viewport, the gutter bubbles clip away and the 900px
page scrolls. A product uses the style's own `--app-max-w: 1320` and the ≤920
reflow. **Built**, and both widths were checked.

**Row shapes worth reusing** (desktop): four KPI cards at `repeat(4, 308px)`
with gap 16 and height 140; a main row of `840px 424px` at height 248; a
full-width work list at `min-height: 236` with 46px rows.

---

## 2. The liquid-glass chrome treatment

Glass is still chrome-only. These are the numbers the approved sample uses,
pushed past the base recipe so the aurora *and* the bubbles read through it.

| Surface | Recipe |
|---|---|
| Topbar pill | height 56, radius 999, padding `0 10 0 14`, gap 16; `background: --glass-fill`; `backdrop-filter: blur(26px) saturate(170%)`; `box-shadow: inset 0 1px 0 --glass-highlight, 0 12px 32px --glass-shadow` |
| Chart tooltip | radius 12 (`--r-control`), padding `8px 10px`, `min-width: 148`; `blur(22px) saturate(170%)`; same inset highlight, `0 12px 28px --glass-shadow` |
| Phone tab bar | 358 × 64, radius 999, 16 from the bottom edge, same blur and shadow as the topbar |
| Opaque card | `--surface`, radius 18, `--card-border` (1px `#FFFFFF0F` dark / `#00000010` light), `--card-shadow` (`0 10px 30px rgba(0,0,0,.42)` dark / `0 8px 24px rgba(0,0,0,.08)` light), `overflow: hidden` |
| Card top hairline | `::after`, 1px tall, `linear-gradient(90deg, transparent, --glass-highlight, transparent)` |
| Card hover sheen | a `radial-gradient(420px circle at var(--mx) var(--my), --sheen, transparent 60%)` layer at opacity 0, raised to 1 on hover; `--sheen` is `rgba(255,255,255,.14)` dark / `.55` light |

The hairline and the sheen are **decoration on an opaque card**, not
translucency: no backdrop filter, no alpha on the card fill. A data card that
you can see the aurora through has broken rule 2.

The aurora in the sample is four 920px blooms at 40–62% of their brand hue,
blurred `44px` dark / `38px` light at opacity `.95` / `.70`, each drifting on
its own 58–80 s alternating loop. That is a louder tuning of the base
wallpaper for a canvas sample; the base `34/40px` aurora stays correct for an
app. Either way it stays behind the opaque cards. **Built.**

---

## 3. Data displays

### 3.1 KPI card — 308 × 140

Four parts, every time:

1. **Caption**, 12/600 uppercase +0.6px, `--label-secondary`.
2. **Delta chip** on the same line, right-aligned: 12/600, padding `3px 8px`,
   radius 999, success or danger tint. See §3.5.
3. **Value**, 32/600 tabular, tracking −0.6px, with a 13px unit or
   denominator beside it in `--label-secondary` ("214 of 231"), and an
   optional 13px note line in `--label-tertiary` beneath.
4. **A picture**, in a 26px band pinned to the bottom of the card
   (`left/right: 18, bottom: 12`). Never behind the text above it.

The four approved picture types:

| Type | When | Recipe |
|---|---|---|
| Area sparkline | a rate or count over the period | 1.8px line in the series hue, path inset 5px inside its viewBox so the end cap is not clipped, area fill of the same hue fading to transparent, a ringed dot on the last point |
| Mini-bars | a count with a visible shape | bars in the series hue scaled min→max across the band (not 0→max, or the trend flattens), the last bar solid and the rest at reduced alpha |
| Progress ring | a score against a ceiling | 76px, stroke 8, `--grad-cool` azure→violet, track `--track`, sweep 0 → value, value in the centre |
| Share bar | one row of a composition | 4px tall, radius 2, track `--track`, fill in the row's hue |

End labels on a tiny chart anchor inward (`text-anchor: start` / `end`), or
the first and last are clipped by the viewBox.

### 3.2 Trend chart — two series, two axes

The sample draws 840 × 248 with a plot box of `l 46, r 752, t 8, b 140`
inside a 798 × 176 viewBox. The right inset is not optional: it is the 34px
carved out for the **second axis**.

- Four gridlines, `--separator`, fading in before the series.
- **Left axis** — the rate series: solid 2px azure line with a gradient area
  fill, ticks in `%`.
- **Right axis** — the count series: 2px dashed amber, whole-count ticks on
  the *same* four gridlines, chosen from a `1/2/3/4/5/6/8/10/12/15/20/25/30/40/50`
  step ladder so the labels stay round as the period changes.
- Tick text is 11px — small text — so it uses `--axis-pct` / `--axis-count`
  (dark `#67A7FF` / `#FF9A0F`, light `#0062CC` / `#9A4500`), never the raw
  brand hue, which measures ≈2:1 on white. The **lines themselves** are
  non-text graphics at 3:1: the raw hues clear that on the dark card and fail
  on a white one, so a light-theme series uses the darker value too
  (`tokens-and-components.md` §4). The sample has not had that correction
  applied — it draws its light-theme series and donut arcs in the raw hue.
- The legend names the axis and the unit for each series:
  "Present rate (left, %)", "Follow-ups opened (right, count)".
- A sub-line under the title states the change in units, not just a sign.
- Changing the plot width means re-laying **everything** keyed to it:
  gridlines, both series, the hover guide, the x-axis padding and the
  tooltip x.
- The SVG is `role="img"` with an `aria-label` naming both series and their
  axes. **Built**, and the right axis, the tints and the ladder were verified
  in both themes and all three periods.

### 3.3 Donut — a composition

142px donut, four arcs with 6° gaps, a centre figure plus a 11px label. The
legend is the data: one row per slice with a colour dot, the name, the count
and the share, and a 4px share bar beneath each row. Hues come from the brand
accents, one per category — in the light theme from their darker values, since
an arc sits on `--track` `#E5E5EA` where the raw hues measure 1.7–2.3:1
(`tokens-and-components.md` §4). Because every slice is also named, counted
and shared in the legend, the colour is never the only way to read it.

### 3.4 Work list — a queue

46px rows, hairline-separated (`border-top: 1px --separator`, none on the
first), each holding a 34px gradient avatar with initials, a 15/600 name with
a 13px context clause, a 13px meta line, a status pill, a primary action, a
secondary action and an overflow button. A list is reported as "3 open" on a
neutral pill — and the pill, the "View all" link and the greeting's count must
all be **the same number**, with that many rows actually present.

### 3.5 The three data rules

1. **Labelled axes and stated units.** Two series → two axes, each tinted to
   its series and named with its unit in the legend. A count against a
   percentage axis is a defect.
2. **Direction is not sentiment.** `arrow(delta)` comes from the sign;
   `tone(delta, riseIsGood)` picks the colour from whether the change is
   welcome. A fall in follow-ups is **green with ↘**; a rise would be red
   with ↗. Reports submitted are the other way round. Put the rule in the
   style sheet next to a red fall, so no one reads "down = red" back into it.
3. **Status is never colour alone.** Every pill carries its text label and its
   dot; every series carries its name in the legend; every chart carries its
   `aria-label`.

A fourth, about content rather than form: **labels follow the selected
period**. A card showing a 30-day figure must not be titled "this week".

---

## 4. Interaction

| Element | Behaviour | State |
|---|---|---|
| Period switcher (7d / 30d / 90d) | A segmented capsule that re-drives every KPI, series and share on the page; each figure counts from the previous period's value | **Built** |
| Card hover | lift `translateY(-3px)`, shadow to `0 18px 44px rgba(0,0,0,.34)`, and the pointer-tracked sheen fades in over 220ms | **Built** |
| Chart hover | a dashed guide at the nearest point, a halo and ringed dot, and the glass tooltip centred on that point's x (`translateX(-50%)`, its `left` eased 60ms) and 76px above it | **Built** |
| Tooltip near an edge | its x is **clamped** to 86px from either end of the plot, so a tooltip at the first or last point slides along the guide instead of overflowing. It is never flipped to the other side of the guide, and at 148px min-width it can cover the point it describes — flipping, or an offset that clears the dot, is a reasonable improvement | **Spec-only** (the flip; the clamp is Built) |
| Donut legend hover | the hovered arc's `stroke-width` goes 20 → 26 (it thickens in place, 3px each way — it does not lift out of the ring), the others drop to 40% opacity, both over 160ms | **Built** |
| List row hover | background to `--fill-2` in 120ms and the action group slides 4px toward the content in 160ms | **Built** |
| Primary button | press `scale(.97)` in 120ms; on success the fill cross-fades to the success tint over 240ms while the label is **swapped** to "✓ Done" (no morph), reverting after 1.4 s | **Built** |
| Theme toggle | a knob capsule; the whole canvas cross-fades its token colours over 400ms and the aurora re-saturates rather than cutting | **Built** |
| Notification dot | one 1.2 s pulse on arrival, then static | **Built** |
| ⌘K command palette | a glass palette scaling 0.96 → 1 with the backdrop blur ramping 0 → 20px | **Spec-only** — the sample renders the search pill and the ⌘K chip, nothing opens |
| Row collapse on complete | the finished row's height collapses to 0 over 320ms while the rest settle up | **Spec-only** |

Focus is a 2px `--accent` outline at offset 2 on every interactive element in
the sample — nav, segments, toggle, buttons, icon buttons, links and the
search pill. The chart's figures are also announced through an
`aria-live="polite"` region when the period changes, because a redrawn SVG
says nothing to a screen reader.

---

## 5. The phone treatment (390 × 844)

Margin 16, column 358, rhythm 12, top pad 12. Bands:

```
 12  topbar — 358 × 56 glass pill: 28px orb + wordmark, 44px search, 44px avatar
 80  greeting — 26/700 + a 13px context line
146  period switcher — full-width capsule, 44 tall
202  KPI row — 2 × 173 × 140 cards
354  trend chart — 358 × 200, both axes still labelled
566  work list — 358 × 156, the open-count pill, "View all n", one row per item
764  floating tab bar — 358 × 64, five 69 × 52 tabs, 16 from the bottom edge
```

- The view nav leaves the topbar and becomes the tab bar. At most five tabs,
  each with an icon **and** a label. This is the ≤920 icon-only rule's other
  allowed shape, not a different nav pattern — and it is why the desktop
  "9 icon tabs collapse at 390" problem does not arise.
- Touch targets: search 44, avatar 44, the row's actions and status pill 44,
  each tab 52 in its short axis. The period segment is the one place where the
  **drawn** pill (36 tall) is smaller than its target: the capsule is 44 with
  4px of padding, so the `<button>` must claim that padding — `height: 44`
  with the selected pill drawn as a 36px inner background (or `padding: 4px 0`
  on a 36px pill), not a 36px button centred in the capsule. Built as 36px
  frames in the canvas mockup, which has no hit areas; **the 44px target is a
  requirement on the implementation**, and it is what to check in the DOM.
- Two large bubbles sit behind the top pill and behind the tab bar so the
  liquid glass has something to refract; the rest peek from the bottom band.
  Every card above them is opaque.
- Checked at 390 × 844. The desktop 1440/1280 checks do not transfer.

---

## 6. Motion

Tokens: `--dur-snappy 280ms`, `--dur-smooth 400ms`,
`--ease-out cubic-bezier(.2,.6,.2,1)`, `--ease-emph cubic-bezier(.05,.7,.1,1)`.
Indicator slides use a slightly overshooting `cubic-bezier(.2,1.3,.4,1)`.

| Element | Motion | State |
|---|---|---|
| Aurora | 58 / 64 / 72 / 80 s `--ease-out` infinite alternate drift, `translate3d(±2–3%, ∓2–3%, 0) scale(1–1.05)`, one loop per bloom | **Built** |
| Topbar orb | breathe `scale(1.045)` 5.4 s; inner conic spins 15 s linear | **Built** |
| Ambient bubbles | own their motion inside `assets/bubbles.js` — wobble, drift and sliding rim lights. Do not animate the host element | **Built** (the shipped module; the sample's own CSS bubbles are superseded by it) |
| View enter | content rises 8px and fades over 400ms `--ease-emph`; every entrance element, KPI cards included, starts 40ms after the one before | **Built** |
| Segmented indicator | `left` and `width` slide in 280ms on the overshoot curve. The **view nav's** label interpolates 500 → 600 over 180ms alongside its colour; the period switcher transitions colour only and swaps the weight at once — give it the same 180ms `font-weight` transition | **Built** (the slide, and the nav's weight); **Spec-only** (the period switcher's weight) |
| KPI value | counts up from the previous period's value, tabular figures so the box never jitters | **Built** |
| Sparkline / mini-bars | path `stroke-dashoffset` draw 500ms `--ease-out`, area fill opacity behind it; bars grow from the baseline, 25ms stagger | **Built** |
| Progress ring | sweep 0 → value over 700ms `--ease-emph`, synced with the count-up | **Built** |
| Trend series | the rate line draws left-to-right over 650ms (`stroke-dashoffset` → 0); the dashed count line and the area fill cross-fade in over the same 650ms, because a dash pattern cannot also carry a draw-on. Gridlines fade in over 300ms, so they finish first | **Built** |
| Hover guide / halo / tooltip | the guide and dot appear at once (no transition); the tooltip fades and scales `.96 → 1` over 180ms `--ease-out` with its `left` lagging 60ms linear; the halo pulses `scale(1 → 1.25 → 1)` over 1.6 s while held | **Built** |
| Donut arcs | sweep clockwise over 700ms with a 60ms per-arc stagger; share bars grow 450ms alongside | **Built** |
| Theme cross-fade | 400ms `--ease-out` on colour and shadow | **Built** |

**Reduced motion.** Under `prefers-reduced-motion: reduce` the sample sets
every animation to `.001ms`, caps transitions at 120ms, freezes the aurora
blooms at their rest transform, forces entrance elements to their final
opacity and transform, drops the card hover lift, and jumps every count-up to
its final value. Measured 250ms after load: `document.getAnimations()`
reported **0 running**, nothing was still below opacity 1, and the figures
already read their final values. The bubble field renders exactly one still
frame at t = 6.4 s and starts no loop. A reduced-motion screen is complete and
readable, never blank. **Built.**

### Two motion traps the sample hit

1. A rAF timestamp is the **frame's start** time and can predate the
   `performance.now()` captured when a tween was scheduled, so progress goes
   negative, an ease amplifies it, and a negative `height` reaches an SVG
   `<rect>`. Clamp tween progress to `[0, 1]` at **both** ends.
2. A bubble anchored past the content column (a gutter bubble at x 1332 +
   d 224 = 1556) widens the page to its own right edge. Put the field inside a
   clip holding a centred fixed-width layer, so the bubbles keep their
   positions and simply peek less as the viewport narrows. Check
   `scrollWidth == clientWidth` at every width you claim.

---

## 7. Checking this layer

In addition to `verification.md`:

- `scrollWidth == clientWidth` and zero console/page errors at 1440 × 900 and
  1280 × 800, in both themes, **after** a period switch and a chart hover —
  not only at load.
- `document.getAnimations()` reports 0 running under
  `--force-prefers-reduced-motion`, and the figures read their final values.
- Every chart has a `role="img"` + `aria-label` naming its series and axes,
  and a live region that announces a period change.
- Each series' hue is the same in its line, legend dot, axis ticks and
  tooltip swatch; axis tick text uses the `--axis-*` tokens, not the brand hue.
- The open count agrees across the greeting, the pill, the "View all" link and
  the number of rows.
- No bubble is **visible** over a card. Screenshot the page twice at the same
  pinned clock — once with the field and once after `destroy()` — and diff
  them: the differing pixels are exactly the bubble a reader can see. Expect
  them in the gutters, in the gaps between bands and in the bottom strip, and
  nowhere else. Allow a 3/255 threshold, or a card's drop shadow composited
  over the canvas instead of over the page counts as a bubble. Measured on the
  default layout: 0 px over a card body and 0 px in the middle 60% of the
  column, at 1440×900 and 1280×900, in both themes.
