# 🧵 String Art Pro — Real Size Export

Turns a photo into a circular pin-and-thread pattern, sized for real-world printing, with a step-by-step build sheet included.

## What it does

1. Upload a photo.
2. An algorithm picks a path of straight thread lines between pins around a circle, chosen so the pattern approximates the photo's dark/light areas.
3. Export a print-ready PDF sized to your exact hoop diameter (not squeezed onto a fixed A4 page), plus a text file — both listing the full pin-by-pin sequence so you can physically string it.

A design note on orientation: the app fits the **photo to the canvas** (crops/scales your image into the circle), rather than fitting the canvas to the photo's aspect ratio — the more common approach elsewhere. That's an intentional choice for this project, not an oversight, so a portrait or landscape photo will be center-cropped to a square before it's mapped onto the circular pin layout.

## Controls

Current app: **`string-art-pro-v6.html`** (open it in a browser; no install needed).

| Control | What it does |
|---|---|
| Pins | Number of pins around the circle (80–500). With v6's global solver, raising pins genuinely sharpens curves and detail while keeping pin usage balanced around the ring |
| Max lines | Upper limit on chord segments; use thinner thread for more woven lines and smoother tonal gradients |
| Thread thickness (mm) | Real physical thread diameter, modelled in linear light (Beer-Lambert + sRGB gamma 2.2) in both the solver and preview |
| Thread / board | Black thread on white board, or white thread on black board |
| Calculation grid | Solver grid resolution: Fast 220 px, Balanced 260 px, High 320 px |
| Edge detail boost | Sobel edge-importance weight that protects fine features (eyes, eyebrows, thin lines) from being suppressed by light backgrounds |
| Zoom / Frame Photo | Switch to **Frame / Crop Photo** to drag and zoom your subject tightly inside the pin ring before rendering |
| Brightness / Contrast / Sharpness | Pre-processing applied to the photo before solving |
| Remove near-white bg | Turns near-white (or near-black in light mode) areas into clean background |
| Pin numbers / Pin load ring | Toggle numbered labels around the circle and an optional color-coded ring showing how evenly each pin is used |
| Photo peek | Blend the framed source photo over the string art preview to compare accuracy |
| Circle diameter (cm) / PDF DPI | Physical size of the pin circle for true-size PDF and SVG export |
| Preview size | On-screen resolution only — changing it redraws without recomputing |

Built-in **Quick test shapes** (*Portrait*, *Ring*, *Square*, *Star*) let you test symmetry, detail, and settings without uploading a photo.

## Exporting

- **📄 Export PDF (Real Size)** — artwork rendered at true physical size (page sized to your diameter, not cropped to A4), followed by numbered pin-by-pin build sheet pages.
- **📐 Export SVG** — vector output in true millimeters (`mm`) with physical stroke width, ideal for crisp printing or pin-template cutting.
- **🧾 Path (.txt)** — continuous pin sequence as a plain text file for stringing from a phone or tablet.
- **🖨️ Print** — opens the current on-screen preview in a print dialog.

## How the pattern is generated (v6)

Instead of greedily chaining one line at a time from pin 1 (which caused sector clumping, asymmetry, early dead-ends, and missing facial details in v1–v5), v6 uses a **3-stage global optical solver**:

1. **Global Continuous Optimization (Coordinate Descent):** Optimizes all candidate pin-to-pin chords simultaneously in physical Beer-Lambert optical-depth space, with exact diagonal length coverage ($\sqrt{1 + g^2}$), Sobel edge-importance weighting, and gentle regularization that distributes thread evenly across neighboring pins.
2. **Global Perceptual Binary Refinement:** Refines the active chord set (`0` or `1`) directly against perceptual sRGB brightness (`gamma 2.2`), allowing both additions and removals so early chords never lock in mistakes.
3. **Single Continuous Thread Routing (Eulerian Trail):** Pairs any odd-degree pins along the outer perimeter nails (zero interior crossings) and runs Hierholzer's algorithm to produce one unbroken pin-to-pin sequence that traverses every optimized chord exactly once.

The on-screen preview and PDF export render with the exact same linear-light Beer-Lambert optical model, so preview, print, and real physical thread match.

## Credits

The pattern algorithm evolved through a few iterations, each borrowing ideas from existing open-source string art projects:

- **[grvlbit/stringart](https://github.com/grvlbit/stringart/blob/main/stringart/stringart.py)** — the move from a fixed per-line sample count to exact pixel-accurate line tracing (originally via Bresenham's algorithm), plus the idea of caching each pin-pair's traced path since a full search revisits most pairs many times over a run.
- **[kaspar98/StringArt](https://github.com/kaspar98/StringArt)** — the core scoring model currently in use: a simulated rendering scored against the target photo by squared-error improvement, anti-aliased line tracing (Xiaolin Wu's algorithm), and the natural early-stopping rule (halt once no candidate line improves the picture).

No code was copied directly from either project — both were read for their approach and reimplemented independently in JavaScript for this app's architecture (canvas-based, resolution-independent pattern computation, physical-size PDF export).

## Version history

| Version | What changed |
|---|---|
| v1 | Initial working app: upload, draw preview, PDF export, adjustable pins/lines/diameter/DPI. |
| v2 | Fixed PDF export (page now matches real diameter instead of being cropped to A4, no more DOM-screenshot/blank-page bug), fixed pin numbers rendering inside the circle, added the exported pin-sequence text/PDF pages, first pass at a residual-based (subtract-until-satisfied) greedy algorithm. |
| v3 | Replaced fixed-sample line scoring with exact Bresenham pixel tracing plus per-pin-pair caching, decoupled pattern computation from preview/export resolution, made generation async/chunked with a progress readout so large settings don't freeze the tab. |
| v4 | Replaced the residual model with proper simulated-render + squared-error scoring, switched line tracing to anti-aliased Wu's algorithm, added natural early-stopping. |
| v5 | Fixed the preview showing a photo negative (dark-thread pattern drawn as light thread on black) and the over-exposed look (preview lines were far heavier than the calculation assumed): thread is now modelled by its real thickness, the same way in calculation, preview and PDF. Added black-on-white / white-on-black choice, no chord reuse, centre crop instead of squashing the photo, round canvas (was stretched into an ellipse), working *Remove background*, computation in a Web Worker with live drawing and Stop, auto re-render, preview-size changes without recomputing, step-numbered path export, and the PDF circle printed at exactly the chosen diameter. |
| v6 *(current)* | Replaced forward-only greedy chaining with a **global optical solver** (continuous non-negative coordinate descent over all chords + perceptual sRGB binary add/drop refinement + Hierholzer's Eulerian trail for a single unbroken thread). Fixed linear-light vs. sRGB gamma mismatch, diagonal coverage anisotropy ($\sqrt{1 + g^2}$), white-background feature erasure via Sobel edge-importance weighting, and uneven/asymmetric pin clumping when scaling up pins. Added interactive drag-to-pan/zoom circular framing, photo peek overlay, pin-load distribution ring, built-in test shapes, and true-size SVG export. |
