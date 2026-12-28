# The bubble — the approved WebGL glass sphere

The owner approved this bubble on 28 Dec 2026, after four rejected attempts.
`assets/bubbles.js` is that exact build: its vertex and fragment shader sources
are byte-identical to the approved ones, and every constant below comes
straight out of them. **Treat the shader as frozen art.** Change placement,
count, size and theme. Do not re-tune the shader "a bit" — the rejected
attempts in §7 are what happens when someone does.

---

## 1. What it looks like

A smooth, clear glass sphere. You can see the page through it. Around the edge
runs a thin iridescent band that slides through amber → coral → rose → violet →
azure, lit by four soft highlights that drift around the rim at different
speeds. A curved white crescent sits upper-left, like a window reflected in
soap film. Opposite it, hugging the lower-right rim, a faint coloured bounce.
Just inside the bottom edge a soft coloured inner glow, so the sphere reads as
lit from below instead of as a flat disc. Outside the silhouette, a soft
coloured bloom in the rim's own hue.

The whole thing breathes: the silhouette wobbles ±4.6 % of its radius over
4–9 s, the bubble drifts a few pixels, and the rim lights slide. Nothing spins,
nothing pulses, nothing changes faster than you can watch.

It is **not** the `.sigma-orb` CSS gradient. That one stays the 30 px topbar
brand mark; this is the ambient background field, and the two never swap jobs.

---

## 2. The numbers that matter

| Thing | Value | Why it matters |
|---|---|---|
| `BUBBLE_HALO` | **1.62** | Quad half-size in radii. The sphere is `1 / 1.62 = 0.6173` of the quad, so the outward bloom reaches zero well inside the quad edge. Every still-image size rule depends on this. |
| Bloom profile | `(0.56·e^(−o/0.070) + 0.82·e^(−o/0.170) + 0.46·e^(−o/0.340)) / 1.84`, windowed by `1 − smoothstep(0.08, 0.50, o)` | Monotonic from the rim outwards, so there is no ring; exactly zero at 0.50 radii. |
| Bloom colour | `rimHue × (0.34 + 0.66·lit) × 0.52` | The edge's own iridescence spilling out, not a second coloured object. It brightens with the rim lights. |
| Light-theme bloom | `clamp(hcM, 0, 1) × 0.40`, peaks ≈ 0.24 | A plain scale, never a clamp — a ceiling flattens the inner half into a disc with a hard ring. |
| Wobble | `Σ = 0.046` over harmonics 1–4, time coefficients 0.72–1.42 rad/s (≈4.4–8.7 s) | Calm breathing on an analytic outline, so the silhouette stays smooth. |
| Rim-light slide | `[0.31, −0.41, 0.50, −0.28]` rad/s | Mixed directions, ~0.6× the Living Glass recipe. Slower than it feels like it should be. |
| Rim-light periods / offsets / hues / gains | `per [4.4, 6.0, 5.0, 7.2]`, `pof [0, 2.1, 4.0, 1.2]`, `lhue [0.444, 0, 0.333, 0.556]`, `gain [1.10, 0.95, 0.86, 0.74]` | Four lights that stay apart instead of averaging to grey. |
| Palette drift | `drift = (t mod 32) / 32`, shared by every bubble on the page | One hue ring for the whole field, so bubbles stay a family. |
| Hue sweep | `a01 + 0.20·f + t·0.016 + drift + 0.085·warp`, one noise octave at ~1.3-radii cells | Hues flow around the edge instead of patching. |
| Crescent | `gau(Δa, 0.52) · gau(u − 0.70, 0.055)` at `u ≈ 0.70` | Wide in angle, thin in radius. A lobe wide in both is the grey smudge of §7. |
| Bounce | `gau(Δa − 0.62, 0.46) · gau(u − 0.845, 0.050)`, tinted `palette(hueT + 0.42)` | Follows the rim, coloured, never white. |
| Lower inner glow | two gaussians about +π/2, no noise term at all | Why it cannot blotch. |
| Float | `dy = −5.0·cos(ω t) − 3.0·sin(0.61 ω t + 1.3)`, `dx = 3.2·sin(0.77 ω t + 0.7) + 2.0·cos(0.43 ω t + 2.4)`, `ω = 2π / float` | ~8 px vertical, ~5 px horizontal. Wandering, not bobbing. |
| Opacity | partly-off-canvas `0.88` light / `0.94` dark; `full: true` → `1.0` | Gutter bubbles sit back; small ones are fully present. |
| DPR cap | **1.75** | A 3× phone does not render 9× the fragments. |
| Clock clamp | `dt = min(Δt, 0.033)` | A stalled frame or a returning tab must not teleport the field. |
| Reduced-motion still | `t = 6.4 s` | A moment where the rim lights are apart and the bubble reads well. |

Blending is premultiplied source-over (`ONE, ONE_MINUS_SRC_ALPHA`) on a
`premultipliedAlpha: true, antialias: false, preserveDrawingBuffer: true`
context. The silhouette is anti-aliased analytically against `uRadPx`, so
MSAA buys nothing.

---

## 3. Where bubbles go

1. **Gutters and empty bands only.** Large bubbles live in the left and right
   gutters beside the 1320 px app width, partly off-canvas (40–52 % of their
   diameter outside the viewport). Small ones hang off the bottom edge, their
   tops in the strip below the last card.
2. **Nothing a reader sees sits over data.** Glass Console keeps data on
   opaque cards and the field behind them, so the test is what is *visible*,
   not what the canvas draws. Measured on the default layout with the
   documented bands present (`dashboard-and-motion.md` §7): **0 visible px
   over a card body** and **0 in the middle 60 % of the content column**, at
   1440×900 and 1280×900, in both themes. What is visible inside the column
   is the gutter pair peeking through the gaps *between* cards — 148 px in
   from the left column edge and 61 px from the right at 1440×900 (203 / 110
   at 1280) — plus ~400 px on the cards' 18 px rounded corners. That peek is
   the effect; a bubble that needs a card's *body* to hide it is in the wrong
   place.
3. **A handful per screen.** Six at 1440×900 — two large, four small. Three on
   a phone. More than that and the console reads as a showpiece, which is the
   Living Glass style, not this one.
4. **Size with the viewport, anchor to the edges.** `defaultLayout(w, h)`
   returns the approved six exactly at 1440×900 and scales from there:
   diameters by `clamp(min(w/1440, h/900), 0.55, 1.30)`, the gutter pair
   pinned to the left and right edges, the small ones' **tops** pinned 38–78 px
   (scaled) above the bottom edge so they hang off the fold instead of
   climbing a diameter into the content. Below 760 px it drops to one gutter
   bubble and two small ones. It assumes a full-page host with a free bottom
   strip — the approved page ends its content at y 834 of 900. Give the host
   the page box, not the viewport, and on any layout with content hard against
   the bottom edge pass `opts.bubbles` instead.
5. **One per hero, at most.** A login panel or an empty state may have one
   larger bubble beside it. It still does not sit under the copy.
6. **The aurora stays.** Bubbles are an extra layer over the blurred aurora
   wallpaper, not a replacement for it.

## 4. Dark and light

Both themes come out of the same shader; `uLight` picks the composite.

- **Dark** — the film's own brightness is its alpha, so a dim interior lets the
  page through and a burning arc covers it. Colour lives in the fresnel
  falloff, not the centre, so there are no blotches in the middle. Tone-mapped
  with `1 − e^(−col)` and dithered 1/255 against banding.
- **Light** — straight palette hues composited each with their own alpha,
  nothing mixed toward grey, built up tint → bounce → edge → crescent → bloom.
  The crescent stays bright white but its soft shoulder is dropped almost
  entirely (0.07), or the interior washes out to a flat pale disc. The bloom is
  softer (×0.40).

`theme: "auto"` (the default) resolves exactly the way `assets/tokens.css`
does: an explicit `html[data-theme]` wins, and with no attribute the OS
`prefers-color-scheme` decides — light unless the OS says dark. Pass
`theme: "dark" | "light"` to pin it.

A change of either is picked up on the next frame while the field animates,
and a still field (reduced motion, or a clock pinned by `setTime`) is redrawn
by one document-level `MutationObserver` on `data-theme` plus one
`prefers-color-scheme` listener, so flipping the theme never leaves the old
composite on screen.

---

## 5. Mounting it

### Plain HTML

```html
<div class="bubbles" id="bubbles"></div>
<script src="assets/bubbles.js"></script>
<script>
  var field = TuffBubbles.mountBubbles(document.getElementById("bubbles"));
</script>
```

```css
/* the field is a decorative layer behind the shell */
.bubbles { position: absolute; inset: 0; z-index: 1; pointer-events: none; overflow: hidden; }
.app-shell { position: relative; z-index: 2; }
```

`mountBubbles(host, opts)` returns `{ canvas, supported, setTheme, setTime,
resume, render, destroy }`.

| Option | Default | Meaning |
|---|---|---|
| `bubbles` | `defaultLayout` | An array of `{d, x, y, full, float, delay, ph}` in CSS px (top-left of the sphere's bounding box), or a `(w, h) => array` recomputed on resize |
| `theme` | `"auto"` | `"auto"` follows `html[data-theme]`, then `prefers-color-scheme` (§4); `"dark"` / `"light"` pin it |
| `width` / `height` | host box | Fixed canvas size instead of measuring the host |
| `haloAlpha` | `0` | `1` bakes the outward bloom into alpha — stills only (§6) |
| `dprCap` | `1.75` | Device-pixel-ratio ceiling |

- `setTheme(t)` — swap theme, redraws immediately.
- `setTime(s)` — pin **this field's** clock at `s` seconds and redraw.
  Deterministic: the same `s` gives the same pixels. Use it for screenshots and
  video frames. The module's clock is shared by every mount, so the pin is
  per-field — a second field left animating keeps that clock moving and must
  not drag a pinned one along with it.
- `resume()` — release a pinned clock and rejoin the shared one (unless
  reduced motion still asks for a still frame).
- `destroy()` — removes the canvas, the resize observer, the reduced-motion
  and theme listeners and the animation frame, deletes the program, both
  shaders and the vertex buffer, and asks for the context back through
  `WEBGL_lose_context` where that extension exists. Call it on unmount;
  leaking a second field doubles the GPU cost of every frame.

Behaviour you get for free: the canvas is `aria-hidden` with `pointer-events:
none` at `z-index: 0`; `prefers-reduced-motion: reduce` renders exactly one
still frame at t = 6.4 s and starts no loop; a hidden tab burns no frames and a
returning one resumes without a time jump; and **if WebGL is unavailable —
or the shader will not compile or link — nothing is rendered at all**: the
canvas is taken back out of the DOM, the GL objects are deleted, and you get
`{ supported: false }` carrying every method as a no-op, so no caller has to
branch on it. No canvas, no CSS fallback disc. A flat gradient circle is worse
than no bubble; that is the whole lesson of §7.

### React

```jsx
import { useEffect, useRef } from "react";
import "./bubbles.js";            // attaches window.TuffBubbles

export function BubbleField({ theme = "auto" }) {
  const host = useRef(null);
  useEffect(() => {
    const field = window.TuffBubbles.mountBubbles(host.current, { theme });
    return () => field.destroy();
  }, [theme]);
  return <div ref={host} className="bubbles" aria-hidden="true" />;
}
```

Mount it once, high in the tree, beside the aurora — not per route, or a
navigation leaves two fields alive. Under React 18 StrictMode the effect runs
twice in development; the cleanup above is what makes that harmless.

---

## 6. Baked stills for mockup canvases

Vellum, Figma, a slide or any other mockup tool wants a PNG, not a live canvas.

```js
var size = 768;                              // the square image
var d = size * TuffBubbles.STILL_RATIO;      // 0.6173 — the sphere inside it
var still = TuffBubbles.mountBubbles(host, {
  width: size, height: size, theme: "dark", haloAlpha: 1,
  bubbles: [{ d: d, x: (size - d) / 2, y: (size - d) / 2,
              full: true, float: 0, delay: 0, ph: 0 }]
});
still.setTime(3.4);                          // 3.4 / 11.9 / 24.6 all read well
```

Screenshot the page with a transparent background (`omitBackground: true` in
Playwright). `haloAlpha: 1` forces each layer's alpha above its own peak
channel, so a straight-alpha PNG keeps the outward bloom instead of clipping it
when it is un-premultiplied.

Placing it:

- **A rectangle, not an ellipse.** The image is square and the bloom lives in
  its corners. An ellipse frame crops the glow into a hard edge.
- **Size = D / 0.6173 ≈ 1.62 × D** for a sphere of diameter `D`, centred where
  you want the sphere. Getting this wrong is why a still "looks smaller than
  the live one".
- **No drop shadow, no outer glow, no blur.** The bloom is already in the
  image; a second one is the muddy halo the owner rejected.
- Export one still per theme. A dark still on a light board reads as a smudge.

---

## 7. What the owner rejected, and why

| Attempt | What it was | Why it died |
|---|---|---|
| Scaled CSS orbs | The 30 px `.sigma-orb` gradient blown up to 300 px | Flat. A conic gradient has no fresnel, so a big one is a sticker, not a sphere. Its 2 px blur and glow do not scale with `--k` either. |
| Living Glass recipe | The showpiece bubble dropped into the console | Artificial — too much contrast and motion for a screen with data on it. Living Glass is a different style; borrowing its hero does not make an app screen premium. |
| The "muddy" pass | A wider, dimmer halo around the sphere | Read as a darkening, not as light: one exponential behind a window whose ramp bites early, dead by a quarter radius, with a visible shoulder-ring. |
| The grey blob | A second glint at `u = 0.52`, narrow in angle, white | Well inside the sphere, colourless — a smudge. Replaced by the coloured bounce at `u ≈ 0.845`. |
| Pewter rim | The white core riding the glow as well as the thin outline | Four differently-hued arcs average toward grey when they overlap. Fixed by the chroma lift (`sat()` at 1.34 / 1.38) and by keeping the white core on the thin outline only. |

Three rules fall out of that list: **colour lives in the falloff, not the
centre**; **a reflection is wide in angle and thin in radius**; and **no noise
anywhere near a soft lobe** — the only noise in the shader is one
low-frequency hue warp and the 1/255 dither.

---

## 8. Verifying it

1. **Shader identity.** Extract the `BUBBLE_VS` / `BUBBLE_FS` string literals
   from `assets/bubbles.js` and sha256 them against the approved source. They
   must be byte-identical. Check `BUBBLE_HALO = 1.62`, the rim-light speeds,
   the dpr cap, the clock clamp and `STILL_RATIO = 1 / 1.62`.
2. **Pixel parity.** Render the approved page and your mount at the same clock
   (`setTime(9.7)`) at dpr 1, pull both framebuffers with
   `canvas.toDataURL()`, and diff. Expect **zero** differing pixels, not "close
   enough". Do it in dark and light.
3. **Motion.** Two captures a second apart must differ; under
   `prefers-reduced-motion: reduce` they must be identical and the canvas must
   still be lit (a still frame, not a blank one).
4. **Lifecycle.** After `destroy()`, the canvas is out of the DOM and the
   `requestAnimationFrame` count stops growing. Instrument `rAF` from an init
   script to see it.
5. **Decorative.** `aria-hidden="true"`, computed `pointer-events: none`, and
   `elementFromPoint` over the field returns content, never the canvas.
6. **Clean console.** Zero page errors and zero console errors in both themes.
7. **Placement, with content present.** An empty canvas cannot show you what a
   card hides. Mount the default layout under the documented bands as opaque
   cards, shoot the page at a pinned clock, call `destroy()`, shoot it again,
   and diff: see `dashboard-and-motion.md` §7 for the method, the 3/255
   threshold and the numbers to expect at 1440×900 and 1280×900.
8. **Two mounts, one pinned.** Mount two fields, `setTime()` one of them and
   leave the other running: the pinned field's pixels must be unchanged a
   second later, and identical to the same capture taken with only one field
   mounted. A shared clock makes this the easy thing to get wrong.
9. **Theme on a still frame.** Under `prefers-reduced-motion: reduce`, flip
   `html[data-theme]` and confirm the canvas actually changed; remove the
   attribute and confirm the field follows `prefers-color-scheme` in a
   light-OS and a dark-OS context, and that `theme: "dark"` still overrides
   both.

Chrome needs software WebGL in a headless box:
`--use-angle=swiftshader --enable-unsafe-swiftshader --enable-webgl
--ignore-gpu-blocklist`.
