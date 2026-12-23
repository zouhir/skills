---
title: Open Questions
order: 5
---

# Open Questions & Issues

_Synced from [`WICG/html-in-canvas` issues](https://github.com/WICG/html-in-canvas/issues) on 2026-12-22._

## Resolved since the April 2026 snapshot

These are closed or superseded by the Aug–Sep 2026 API changes:
- **#94 Hit testing and layer ordering:** solved by the canvas hit-test stack in `updateElementGeometry` (`preserveHitTestOrder`). Draw order sets hit order automatically in 2D.
- **#33 texHTMLElement should be texSubImage2D-like:** now `texElementSubImage2D`, with no allocation.
- **#71 Interactive WebGL demo:** the WebGL demo is now an interactive flipping card that uses `updateElementGeometry`.
- **#48 `display: contents` root fails to draw:** superseded. Drawn elements need `drawable` and generated boxes, so put `drawable` on an element that has a box.
- **#96, #95 (`changedElements` shape / workers), #88 (`ElementImage` lifetime), #82 (fingerprinting), #47 (blend modes), #31 (animated media), #107 (CSS layout of renderables), #112 (site bug):** closed upstream. The current IDL keeps `changedElements` as a `FrozenArray<Element>`.

## Breaking-change announcements (closed 2026-11-05)

- **[#179](https://github.com/WICG/html-in-canvas/issues/179) `layoutsubtree` → `content=drawable`**
- **[#174](https://github.com/WICG/html-in-canvas/issues/174) `drawElementImageToTexture`, `texElementSubImage2D`, the `drawable` attribute, geometry updates.** This is the full migration guide.
- **[#184](https://github.com/WICG/html-in-canvas/pull/184) (merged 2026-10-09):** added `getElementImageDefaultSize()`, removed `ElementImage.width/height`, and renamed `clip` → `canvasClip`. There was no separate announcement issue.

Both announcements were closed after Chrome 157 enabled the feature by default. The migration period is over, and Chrome 157 has no old names.

## Recently closed (Nov–Dec 2026)

- **[#191](https://github.com/WICG/html-in-canvas/issues/191) (closed 2026-12-03):** Confirmed that `canvas.getElementImageDefaultSize(el)` is the replacement for removed `ElementImage.width/height`, and empirically showed that passing un-ceiled fractional sizes to `texImage2D` (WebIDL truncates them) causes `GL_INVALID_VALUE` on `texElementSubImage2D` — always use `Math.ceil`.
- **[#190](https://github.com/WICG/html-in-canvas/issues/190) (closed 2026-11-20):** Community polyfill (`@giuseppe-scotto-lavina/html-in-canvas-polyfill`) implementing the current API for Firefox 155+ and Safari 27+ via an invisible live DOM layer + SVG snapshots (≥1 frame lag).
- **[#189](https://github.com/WICG/html-in-canvas/issues/189) (closed 2026-11-20):** Renderer OOM in Chrome 157/158 when a `drawable` contained an animated `<canvas>` (both WebGL `texElementSubImage2D` and 2D `drawElementImage`). Fixed by [crbug 587969368](https://crbug.com/587969368).

## Still open

### [#193: `drawElementImageToTexture` always rasterizes in sRGB (wide-gamut clipping)](https://github.com/WICG/html-in-canvas/issues/193)
WebGPU `drawElementImageToTexture` currently clips wide-gamut CSS colors (e.g. `color(display-p3 1 0 0)`) to sRGB even when the canvas is configured with `colorSpace: "display-p3"` or the destination texture is `rgba16float`.

### [#192: Three.js scenes & searchable 3D graph of HTML cards (field feedback)](https://github.com/WICG/html-in-canvas/issues/192)
Integration feedback replacing `fillText` screens and building a 3D graph of HTML cards with `texElementSubImage2D` / `drawElementImageToTexture` + `updateElementGeometry`. Notable gotcha from the thread: on high-DPR mobile devices, `getElementImageDefaultSize()` can return very large dimensions (e.g. 8058×5629), which can exceed GPU buffer limits (`rgba16float`) and trigger device loss if not clamped.

### [#188: Support drawing image backdrops](https://github.com/WICG/html-in-canvas/issues/188)
Request for a `DrawElementImageOptions` flag that samples the canvas backdrop, for glass-like effects. Maintainer noted (2026-11-05) that CSS `backdrop-filter` on a `drawable` element already uses the canvas content as the backdrop in Chromium (WPT `css-backdrop-filter.tentative.html`), though arbitrary JS/custom-pass backdrop sampling isn't an option on `drawElementImage`.

### [#187: Framework integration via `drawElementImageToTexture`](https://github.com/WICG/html-in-canvas/issues/187)
Field feedback from [Underglass](https://github.com/RaananW/underglass), a React/Vue framework presenting app UI through WebGPU textures. Update (Nov–Dec 2026): Chromium fixed crbug 576333010 in M160 (`2044075`, nested `OffscreenCanvas` commits now automatically fire `paint` without `requestPaint()`); crbug 576333009 (nested `<canvas>` capture quirks) remains open.

### [#186: `canvasClip` hit testing under non-axis-aligned transforms](https://github.com/WICG/html-in-canvas/issues/186)
In Chrome 157, a `canvasClip` under a rotated or skewed `canvasTransform` hit-tests against the clip's axis-aligned bounding box, not the transformed rectangle ([crbug 573454036](https://issues.chromium.org/issues/573454036)). **Implication:** clicks just outside a rotated clip can still land on the element.

### [#185: DOM-based portfolio UI with WebGL effects (origin trial feedback)](https://github.com/WICG/html-in-canvas/issues/185)
Field feedback from using HTML-in-Canvas for a DOM-based portfolio with WebGL effects.

### [#171: Allow on-demand paint records for offline rendering](https://github.com/WICG/html-in-canvas/issues/171)
For offline video export you want to change DOM state and get its snapshot *immediately* (a hypothetical `await drawable.recordPaint()`). Today you `requestPaint()` and await the next `paint`, which adds ~8–17 ms per frame at 60 Hz. **Implication:** frame-by-frame export is bound to the display's frame rate for now.

### [#170: Mark ancestors of drawn elements as on-screen](https://github.com/WICG/html-in-canvas/issues/170)
Non-drawable wrappers (e.g. `<figure>` around a drawn `<img>` + `<figcaption>`) are currently reported as off-screen to a11y. Proposal: treat ancestors of visible drawn elements as on-screen.

### [#165: Relax the restriction on video controls and captions](https://github.com/WICG/html-in-canvas/issues/165)
Captions and native video controls are excluded from drawing. Proposal: allow them without user customizations, since authors will otherwise switch to JS players that ignore caption preferences.

### [#151: Responsive canvas sizing](https://github.com/WICG/html-in-canvas/issues/151)
A canvas doesn't size to its drawable content. Today you need a ResizeObserver on the child to resize the canvas.

### [#148: Precise hit testing](https://github.com/WICG/html-in-canvas/issues/148)
Follow-up on the hit-test stack. A per-element projection matrix and reverse-draw-order testing cover common cases. Non-affine or occluded 3D cases may need more.

### [#146: Positioning elements by other corners (e.g. RTL)](https://github.com/WICG/html-in-canvas/issues/146)
`drawElementImage` positions by the top-left. Right- or bottom-anchoring needs manual math with the element's size. Requested for RTL-friendly APIs.

### [#131: Opt-in cross-origin frame pixel access](https://github.com/WICG/html-in-canvas/issues/131)
Something like `<iframe crossorigin>` that would let an embeddee opt in to being drawn. Not available today, so cross-origin frames render blank.

### [#126: Make `<canvas>` optional](https://github.com/WICG/html-in-canvas/issues/126)
Proposal to apply shaders to page HTML via CSS without wrapping it in a `<canvas>`.

### [#85: Add `removedElements` to the `paint` event](https://github.com/WICG/html-in-canvas/issues/85)
For granular redraw. Today you track removals yourself.

### [#81: Use case: DOM capture / screenshot library (snapdom)](https://github.com/WICG/html-in-canvas/issues/81)
html2canvas-style libraries evaluating `drawElementImage` as a backend.

### [#79: `backdrop-filter` using canvas content as the backdrop root](https://github.com/WICG/html-in-canvas/issues/79)
Issue remains open for spec/edge-case tracking, though Chromium now has a tentative WPT (`css-backdrop-filter.tentative.html`) where CSS `backdrop-filter` on a `drawable` samples the canvas content as its backdrop (see #188).

### [#77: Surface when cross-origin content has been omitted](https://github.com/WICG/html-in-canvas/issues/77)
No exception or warning today. Omitted cross-origin content just doesn't paint. A DevTools Issues entry has been proposed.
