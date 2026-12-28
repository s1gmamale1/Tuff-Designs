---
name: tuff-designs-glass-console
description: Use when designing, mocking up, building or re-skinning a working product screen in the Glass Console style — calm Apple-grade app UI where glass is reserved for chrome (a floating pill topbar, sheets, the login panel) and every piece of data sits on opaque 18px cards over a slow blurred aurora wallpaper, with segmented capsule nav, semantic status pills, 17px system type and one small iridescent bubble orb as the brand mark. Fits dashboards, admin panels, internal tools, ops consoles and project platforms. Also when the owner says "match the dashboard", "same style as the Sigma Dashboard" or "the bubble design matches this one" about an app screen with real data. Part of the tuff-designs family.
---

# Glass Console

**The look in one line:** a calm, legible work tool on a softly lit aurora
wallpaper — glass for the chrome, opaque cards for the data, and the brand
reduced to a 30px breathing bubble, one gradient title and one hero button.

| | |
|---|---|
| **Mood** | Quiet, precise, Apple-faithful. The app gets out of the way of the data |
| **Surface** | Light `#f2f2f7` / dark velvet `#08070d`, four blurred blooms drifting over 64 s |
| **Type** | System stack, 17px body, 34/700 large title, 28/600 tabular metrics |
| **Signature** | Floating glass pill topbar · segmented capsule nav · 24px status pills with a dot · the 30px Sigma orb · ambient glass bubbles in the gutters · every figure drawn, not typed |
| **Use it for** | Dashboards, admin and back-office screens, internal tools, ops/accountability consoles, any logged-in product UI |
| **Not for** | Marketing pages (→ Sky & Velvet or Sketchbook), full-screen WebGL showpieces (→ Living Glass), dense enterprise grids with sidebars and 14px type |

## Core rules

1. **Match the tokens; do not invent a theme.** Card radius 18, control 12, tile 20, pill 999; app max width 1320; 8pt spacing `4/8/12/16/24/32/48`; body 17 / subhead 15 / footnote 13 / caption 12 caps +0.05em; large title 34 bold; title 22 semibold; metric 28 semibold; system font stack. A "denser" 14px / 8px-radius / sidebar enterprise look is **not** this style. Drop-in values: `assets/tokens.css`.
2. **Chrome is glass and content is opaque.** Glass (`--glass-fill` at 92% plus `blur(20px) saturate(180%)`, an inset top highlight and `--shadow-float`) is used only on the floating topbar, sheets and the login panel. Cards, tables and task data sit on opaque `--surface` with `--shadow-1` and an inset 1px `--glass-highlight`.

   The **liquid-glass treatment** pushes that chrome further without moving the line: blur `26px saturate(170%)` (a chart tooltip 22px), a 1px inset specular top edge, and a 32px float shadow, so the aurora *and* the bubbles read through the pill. An opaque card may carry a 1px top hairline that fades out at both ends (`transparent → --glass-highlight → transparent`) and, on hover, a pointer-tracked 420px radial sheen at `--sheen` — both decoration on an opaque surface, not translucency. Data never sits on glass: a tooltip is chrome, a card is not. `references/dashboard-and-motion.md` §2.
3. **The bubble is a small signature, not a hero.** The `.sigma-orb` is a dark glass sphere. On top of it sit a screen-lit conic gradient (amber, coral, rose, violet, azure) with four blobs, a fixed specular highlight and a rim. It breathes on a 5.4 s period and spins on 15 s. It appears in exactly these places:
   - the topbar brand, 30px;
   - the login mark, 72px;
   - the assistant orb.

   Never put it over data, never make it a giant animated background, and never add neon rims.

   The **ambient bubble field** is a different thing and the only approved way to show a large bubble: `assets/bubbles.js`, a drop-in WebGL glass sphere with an iridescent rim, a curved reflection and a soft outward glow. It is allowed — and is the approved treatment — in the **gutters beside the content column and in empty bands** (the bottom strip, the space behind a floating mobile tab bar, beside a login panel or an empty state). **Nothing a reader sees sits over text, data, cards or tables** — a gutter bubble may run a little under the column's edge, where the opaque card covers it, but none is ever visible over a card's body or in the middle of the column, and that is measured, not eyeballed (`references/dashboard-and-motion.md` §7). Six at 1440×900 (two large in the gutters, four small hanging off the bottom edge), three on a phone. Do not scale the CSS orb up to fake it and do not re-tune the shader — `references/bubbles.md`.

   This bubble belongs to Glass Console. Living Glass is still a separate, cinematic style with its own hero orb, its own atmosphere and its own motion language; nothing here authorises borrowing the rest of it, and a console that fills a viewport with bubbles has changed styles.
4. **The aurora is a wallpaper.** Four radial blooms (azure, violet, coral, amber at 30–45%) are blurred 34px (40px in dark) and drift over 64 s. They are `position: fixed` behind `.app-shell`. Content scrolls over them, and the opaque cards keep text legible.
5. **Gradients 0–1× per surface; the brand palette is also the chart palette.** Use `--grad-sigma` text only for the login title or the wordmark beside the orb, and the `--grad-sigma` filled button only for the single hero action (login Sign in). Progress bars use `--grad-cool`. Everything else in the UI uses `--accent` blue or the semantic colours — but a **chart series** may take a brand accent, and should: azure for the primary rate series and its progress-ring start, amber for the secondary count series and its mini-bars, violet for a third series and the ring end, coral and rose for further categories. One hue per series, the same hue everywhere that series appears (line, legend dot, axis ticks, tooltip swatch). The raw hues clear the 3:1 non-text bar on the dark card (≥5.2:1) but **not on a white one** (2.1–2.9:1, and worse over a `--track`), so the light theme draws the line, arc or bar in the darker per-series value and every theme draws 11px ticks in `--axis-pct` / `--axis-count` — the table in `references/tokens-and-components.md` §4.
6. **Data is drawn, not typed.** A figure on its own is not a data display. Every metric carries its shape: a KPI card pairs the 28–32px tabular value with a delta chip and a sparkline, mini-bars or a progress ring in a 26px band at the bottom of the card; a rate over time is a line chart with an area fill; a composition is a donut with a legend that repeats each count and share, plus a share bar per row; a queue is a list of rows with status pills, not a count.
   - **Label the axes and the units.** Two series on one chart get **two** axes, each tinted to its series, each named in the legend with its unit ("Present rate (left, %)", "Follow-ups opened (right, count)"). A count drawn against a percentage axis is a defect.
   - **Direction is not sentiment.** Pick the arrow from the sign of the change and the colour from whether that change is welcome: a fall in attendance follow-ups is green with ↘. Never wire "down = red".
   - **Status is never colour alone.** Every pill carries its text label and its dot; every series carries its name in the legend.
   - Every chart gets a text equivalent: `role="img"` with an `aria-label` that states the series and their axes, and an `aria-live="polite"` region that announces the figures when a period or filter changes.
   - Recipes and exact geometry: `references/dashboard-and-motion.md`.
7. **Pills and segments are capsules.** The view nav is a `.segmented` capsule (fill-2 track, 4px padding, white indicator with `--shadow-1`, spring-snappy slide). Status is a `.pill`: 24px tall, 10px horizontal padding, 13px semibold, a 6px dot, and the semantic colour on a 14–22% tint. Unknown or no-record states use an outlined pill (dashed for no record) and must never look like an absence.
8. **Mobile is the same language, re-flowed.** At ≤920px the brand and the Today button hide and the nav becomes icons only. Grids go to one column and content padding becomes 16px. Sheets slide up from the bottom below 700px.

   **The approved phone treatment** is an option inside that rule, not a second pattern: keep the brand orb and wordmark in a 56px glass pill (16px margins, 358px column at 390), move the view nav *out* of the topbar into a floating liquid-glass tab bar 16px off the bottom edge with at most five labelled icon tabs, and give the period switcher a full-width capsule of its own. KPI cards go two-up, the chart keeps both labelled axes, and the "needs me" list keeps one row per item. Every tappable thing is ≥44px in its short axis (tab items 52) — including each period segment, whose pill is *drawn* 36 high inside the 44px capsule, so the button has to claim the capsule's 4px padding as hit area. Two large bubbles sit behind the top pill and the tab bar so the glass has something to refract — the cards above them stay opaque. `references/dashboard-and-motion.md` §5.
9. **Accessibility holds.** A few source tokens fail WCAG as small text (see `references/tokens-and-components.md` §4). Keep each token's role and geometry, and swap in only the documented darker text hex. Write that exception down; do not use it as an excuse to re-theme.

## What's in this skill

```
tuff-designs-glass-console/
├── SKILL.md                          ← you are here: the style, rules, mistakes
├── assets/
│   ├── tokens.css                    ← drop-in custom properties (light + dark) and the orb/aurora/glass recipes
│   └── bubbles.js                    ← drop-in WebGL ambient bubble field (the approved shader, frozen)
└── references/
    ├── tokens-and-components.md      ← every token, every component recipe, mobile, a11y exceptions, canvas mapping
    ├── dashboard-and-motion.md       ← the approved redesign: dashboard layout, chart and KPI recipes, interaction and motion
    ├── bubbles.md                    ← the approved bubble: key numbers, placement, mounting, baked stills, verification
    └── verification.md               ← side-by-side proof that a screen matches, evidence a reviewer expects
```

| File | Read when |
|---|---|
| `assets/tokens.css` | Starting a build: paste it, then compose components from `references/tokens-and-components.md` |
| `assets/bubbles.js` | Adding the ambient bubble field: `TuffBubbles.mountBubbles(host)`. Never edit its shader |
| `references/bubbles.md` | Before placing, sizing, theming or baking a bubble, and before trusting a mockup's bubble image |
| `references/tokens-and-components.md` | Before drawing anything. Exact values, component recipes, mobile rules, dark theme, accessibility exceptions, and how to map them into Pen or another canvas |
| `references/dashboard-and-motion.md` | Before laying out a dashboard, drawing a chart or animating anything. Grid numbers, KPI/chart/donut recipes, the interaction and motion tables, the phone treatment |
| `references/verification.md` | Before you claim a design "matches". The side-by-side procedure, the computed-style checks and the evidence a reviewer expects |

## Common mistakes

| Mistake | Fix |
|---|---|
| Left sidebar, flat white header, 14px body, 6–8px radii ("dense enterprise") | Floating glass pill topbar, segmented capsule nav, 17px body, 18px cards |
| A brand-new palette, neon edges, a full dark WebGL showpiece | Use these tokens. Living Glass is a different style and does not apply to app screens |
| A bubble visible over a table, a card or body text | Bubbles are allowed, in the gutters and empty bands only. A gutter bubble may run under the column's edge where an opaque card covers it; one that needs a card's *body* to hide it is in the wrong place (`references/bubbles.md` §3), and the two-screenshot diff in `dashboard-and-motion.md` §7 is how you tell. The topbar keeps its one 30px orb and the aurora stays a blurred wallpaper |
| A viewport filled with bubbles, or borrowing the Living Glass hero, atmosphere and sound to go with them | A handful per screen — six at 1440×900, three on a phone. The bubble is Glass Console's own; the rest of Living Glass is a different style |
| Scaling the CSS `.sigma-orb` up to make a big bubble, or a CSS fallback circle where WebGL is missing | Use `assets/bubbles.js`. A scaled conic gradient is flat, and no bubble beats a fake disc |
| A KPI card that is a label and a number, or a bare count where a trend exists | Pair the value with a delta chip and a sparkline, mini-bars or a ring (`references/dashboard-and-motion.md` §3) |
| Two series on one axis, or a count drawn against a percentage scale | Two labelled axes, each tinted to its series, each named with its unit in the legend |
| "Down" coloured red by reflex | Arrow from the sign, colour from whether the change is welcome. Fewer follow-ups is good news |
| Square status badges or outlined text tags | `.pill` capsules with a dot and a tinted fill; `.topic-chip` for categories |
| Glass on cards or tables | Glass is for chrome only; cards are opaque `--surface`. The hairline and the hover sheen are decoration on an opaque card, not translucency |
| Adopting Inter, or the mockups' names, figures and series, as if they were the style | The type stack is the system stack; Inter was only a canvas substitution. Every number on those frames is synthetic placeholder data |
| Saying "inspired by the dashboard" | Give a token-by-token source map with file references (see `references/verification.md`) |

## Reference build (source of truth)

This style has **two** sources, and they are not the same kind of thing.

**1. The base language — the live Sigma Dashboard.** Tokens, type, glass, cards, pills, segments, the aurora, the 30px CSS orb and the mobile reflow were read from the running app (`s1gmamale1/Sigma-Dashboard`, served at `127.0.0.1:8001`). For all of that, **the source wins**: before you design, read its current files, compare them with the numbers here, and update this skill if they differ.

**2. The bubble and dashboard layer — an owner-approved redesign mockup.** The ambient WebGL bubble field, the liquid-glass chrome treatment, the chart/KPI/donut recipes, the brand-accent series palette and the floating phone tab bar come from a Home redesign the owner approved on 28 Dec 2026. **It is not applied to the app yet.** The live app still ships the legacy CSS orb and has no bubble field, no charts of this kind and no tab bar — so "the source wins" does **not** apply here, and a scan of the live CSS must never be used to revert this layer to what the app happens to serve today. Fold the approved layer into the app; do not fold the app back over the approved layer.

For the bubble specifically, `assets/bubbles.js` **is** the source of truth: it is the approved build byte-for-byte. The mockup's own PNGs and its earlier CSS-orb bubbles are superseded by it, and so is anything the live app serves. Treat its shader as frozen (`references/bubbles.md`).

The mockup is **Mocked**: every name, figure, date and series on it is synthetic placeholder data, and its font was substituted to Inter because the canvas tool had no system stack. Take the layout, geometry, colour roles, motion and rules from it. Never take its numbers, its people or Inter.

Base-language source files:

| What | Path (in `sigma-dashboard/frontend/src/`) |
|---|---|
| Tokens (colour, type, space, radius, material, motion, Sigma palette) | `styles/tokens.css` |
| Reset, focus ring, `.title` / `.h2` / `.eyebrow` / `.muted` | `styles/base.css` |
| Topbar, segmented control, card, stat, pill, buttons, field, table, progress, sheet | `styles/components.css` |
| Bubble orb, glass sheen, card hairline, aurora wallpaper, hero button | `styles/decor.css` |
| Login showcase | `styles/views/login.css` |
| JSX structure | `components/{Shell,Card,SegmentedControl,StatusPill,StatCard,SectionHeader,EmptyState,ViperOrb}.tsx` |
| What production actually serves | `frontend/dist/assets/index-*.css` (compare its sha256 with `GET /assets/…` on :8001) |
