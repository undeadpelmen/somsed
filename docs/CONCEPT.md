# Somsed — Concept & Development Plan

| | |
|---|---|
| **Project** | Somsed (Desmos reversed) |
| **Language** | Rust |
| **Status** | Concept v2, pre-implementation |
| **Date** | 2026-11-27 |
| **Target** | Offline-first graphing calculator, Linux-first, swappable presentation layer |

---

## 1. Vision

Somsed is a graphing calculator in the spirit of Desmos, built as a local application
rather than a web service. Motivation: no internet dependency, first-class Linux
support, and a UI/feature set comparable to Desmos.

The defining architectural constraint: **the math engine must not know how it is
displayed.** The same engine drives a native desktop window and a browser build.

**What "offline-first" means concretely:**

- **Native:** zero network calls. Documents live on the local filesystem.
- **Web:** installable PWA. Service worker precaches WASM and assets; documents live in
  IndexedDB (OPFS later). After the first visit the app works with networking disabled.
  No server component exists at any point.

---

## 2. Scope

### 2.1 MVP (hard boundary)

- Explicit functions `y = f(x)`, multiple expression lines, colors, visibility toggles
- Pan / zoom, grid with level-of-detail
- Variables, function definitions, sliders
- Tables and scatter plots
- Numeric roots, intersections, extrema; hover trace
- Numeric derivatives and integrals
- Classical regression (`~`): linear, polynomial, exponential, logistic
- JSON save/load with versioned schema; SVG export
- Two shells: native (egui) and web (WASM + Canvas2D), web proof-of-concept early

### 2.2 Deferred (planned, post-MVP)

Parametric and polar curves; implicit equations and inequalities; geometry tools and
draggable points; PNG export; full web UI parity; packaging.

### 2.3 Non-goals

- **Full CAS.** Desmos is primarily numeric; Somsed matches that. Symbolic work is an
  isolated optional track and never blocks the numeric path.
- Complex numbers, 3D plotting.
- AI features in the core product (optional post-1.0 track only).

The MVP boundary is a gate, not a suggestion.

---

## 3. Architecture

### 3.1 Crate graph

`A → B` means "A depends on B". The graph is acyclic.

```
somsed-core                (pure math; no UI / render / persistence deps)
somsed-render          → core
somsed-io                  (storage trait + fs/web impls; no math/render deps)
somsed-session         → core, render, io
somsed-backend-egui    → render        (native drawing)
somsed-backend-canvas  → render        (web drawing, web-sys)
somsed-backend-svg     → render        (vector export)
somsed-backend-raster  → render        (headless PNG, tiny-skia; golden tests)
somsed-ui-native       → session, backend-egui
somsed-ui-web          → session, backend-canvas
```

`render` deliberately does **not** depend on `session`. Scene construction is a pure
function of `(model, viewport, styles)`, which keeps it deterministic and testable
without standing up a session.

### 3.2 Responsibilities and state ownership

| Crate | Owns | Must NOT contain |
|---|---|---|
| `core` | AST; `f64` evaluator; environment; **variable dependency graph** (toposort, cycle detection); evaluation cache + invalidation; numeric methods (root finding, derivative, quadrature, regression solvers); math-space primitives (defined points, circles as data) | viewport, pixels, colors, selection, undo |
| `render` | `Viewport` type (math window + pixel size + DPR); math↔screen transform; **adaptive sampling** (drives core's evaluator); discontinuity handling; tessellation; grid LOD; culling; picking queries. Output: **Scene IR** | backend API calls, anti-aliasing, text rasterization, session state |
| `session` | `GraphDocument` (lines: text, color, visibility, order, slider bounds/step); compiled model handle; **viewport value**; selection; undo/redo (commands over the document); orchestration edit → recompile → scene rebuild; document serde + schema migrations | math evaluation, drawing |
| `io` | `Storage` trait; filesystem impl (native); IndexedDB/OPFS impl (web). Stores opaque bytes | document semantics, render, export |
| backends | Translate Scene IR → egui shapes / Canvas2D calls / SVG / raster. AA, clipping, font rasterization | math, sampling decisions |
| `ui-*` | Input events → session commands; expression-list widgets; transient hover state | duplicated document state |

Key separations:

- **Slider split.** The value of `a` is a variable assignment (document line → core
  environment). Slider min/max/step are line metadata (document). A slider drag is one
  coalesced undo transaction.
- **Viewport** is session state; render receives it as an argument; core never sees it.
- **Export** is a render-backend concern (SVG/PNG), not persistence. `io` stores bytes.
- **Picking/hover.** Render exposes `pick(&Scene, screen_pos) -> PickResult` using its
  sampled geometry. UI forwards events; session stores selection.
- **Undo/redo** covers the document only. Viewport changes are not undoable.

### 3.3 Data flow

```
edit / slider → session command → core incremental recompile (dep-graph aware)
                                → scene dirty
pan / zoom    → session viewport update → scene dirty      (core untouched)
frame         → render::build_scene(&Model, Viewport, &[Style]) -> Scene
              → backend draws Scene
```

The evaluation cache in core is keyed by `(expr_id, x)` and is viewport-independent, so
it survives pan/zoom; render resamples adaptively for each new viewport.

### 3.4 Numeric model

- `f64` throughout the hot path; `f32` only at GPU boundaries. No BigInt.
  Arbitrary precision (`num-rational`, `rug`) only if the symbolic track requires it.
- Real-valued only. `NaN` / `±Inf` / domain errors produce sampling gaps, not crashes.
- Radians by default; degrees is a document-level setting affecting trig interpretation.
- One tolerance policy (combined absolute + relative epsilon) defined once in core.
- **All reported coordinates are numeric approximations.** The UI may snap *displayed*
  values to "nice" numbers (integers, simple fractions, multiples of π) when within
  tolerance. This is a display affordance, never a claim of exactness.

### 3.5 Language semantics

Pinned by a written spec plus tests before the grammar grows.

| Input | Meaning |
|---|---|
| `a = 5` | Constant definition. RHS must be constant (only previously defined constants); otherwise a per-line diagnostic. |
| `f(x) = x^2` | Function definition; `f(3)` evaluates. |
| `y = x^2` | Explicit relation, rendered as a curve. MVP supports only this shape. |
| `y_1 ~ m x_1 + b` | Regression against table columns (Phase 5). |

Rules:

- `=` is definition or relation, never mutable assignment.
- Duplicate definitions → error on both lines.
- Cycles (`a = b`, `b = a`) detected via SCC in the dependency graph → error on all
  involved lines.
- Identifiers: a single letter plus an optional single subscript (`x_1`). Reserved
  names: `sin`, `cos`, `tan`, `ln`, `log`, `sqrt`, `pi`, `e`, `theta`, …
  Multi-letter sequences split into implicit products unless a reserved name matches.
- Implicit multiplication: `2x`, `3sin(x)`, `(x+1)(x-1)`, `x y`. Precedence is pinned
  explicitly — same precedence as `*`, left-associative, so `1/2x = (1/2)·x` — and
  locked by tests rather than left to parser accidents.
- `f'(x)` and `d/dx(...)`: numeric central difference in MVP. `∫`: adaptive quadrature.
  Symbolic versions belong to Track A.
- Diagnostics are per-line and typed: parse error / domain error / cycle error /
  duplicate definition.

### 3.6 Scene IR

A backend-agnostic display list in logical screen pixels.

```rust
enum Primitive {
    Polyline { points: Vec<[f32; 2]>, stroke: Stroke },
    Fill     { path: Vec<[f32; 2]>, color: Color },
    Circle   { center: [f32; 2], radius: f32, style: ShapeStyle },
    Text     { pos: [f32; 2], string: String, font: FontId },
    // clip rects, dashed strokes, etc.
}

struct Scene {
    primitives: Vec<Primitive>,
    // metadata for picking
}
```

Deterministic for identical inputs, which enables golden-image testing. SVG is a
*consumer* of this IR, not its native format. Anti-aliasing, text shaping and clipping
are backend concerns.

### 3.7 Sampling and discontinuities

- Recursive adaptive subdivision until screen-space flatness < ~0.25 px, with a depth
  cap and a per-curve per-frame evaluation budget.
- Break heuristics: NaN domains; sign flip with large |Δy| plus a midpoint probe;
  derivative blowup; bisection refinement toward suspected poles.
- **Known limitation:** `tan(x)` versus a genuinely steep line is ambiguous in general.
  Heuristics are configurable and documented, not claimed exact.
- Line strips for arbitrary functions; Bezier tessellation only for known primitives
  (circles, segments).

---

## 4. Repository layout

```
somsed/
├── Cargo.toml                  # workspace
├── crates/
│   ├── somsed-core/
│   ├── somsed-render/
│   ├── somsed-session/
│   ├── somsed-io/
│   ├── somsed-backend-egui/
│   ├── somsed-backend-canvas/
│   ├── somsed-backend-svg/
│   ├── somsed-backend-raster/
│   ├── somsed-ui-native/
│   └── somsed-ui-web/
├── docs/
│   ├── CONCEPT.md              # this file
│   ├── LANGUAGE.md             # grammar + semantics spec
│   └── SCENE_IR.md             # display list spec
├── tests/
│   └── fixtures/               # golden images, document schema fixtures
└── .github/workflows/ci.yml
```

---

## 5. Roadmap

Each phase states the user-facing feature it adds and an exit criterion.
MVP = Phases 0–4. v1.0 = Phases 0–8. Tracks A and B are post-1.0.

### Phase 0 — Workspace and quality gates

**Work.** Cargo workspace with the crate DAG above. CI running `fmt`,
`clippy -D warnings`, tests, and a **wasm32 build check from day one**. `proptest`
harness; `criterion` benches with budgets (target: 60 fps pan/zoom, 20 curves, 4K
viewport, mid-range hardware); `cargo-fuzz` target for the parser; headless raster
harness for golden tests; JSON `schema_version: 0`.

**Exit:** empty workspace green in CI on native and wasm.

### Phase 1 — Core numeric engine

**Feature:** headless evaluation of the MVP language.

Lexer plus a hand-written Pratt parser producing an AST; semantics per §3.5; `f64`
evaluator; environment with dependency graph and cycle detection; typed diagnostics;
constant folding; evaluation cache with dependency-driven invalidation.

**Exit:** property-based round-trip tests (print → parse → AST equality); numeric
tolerance tests against reference values; 24 h fuzzing clean.

### Phase 2 — Render and first pixels

**Feature:** a static plot of `y = f(x)` in a native window, and the same scene as SVG.

Viewport and transform; grid/axes LOD (1–2–5 steps); adaptive sampling and break
heuristics (§3.7); Scene IR; `backend-svg`; `backend-raster` for golden tests; a minimal
`backend-egui` window.

**Exit:** golden-image suite green; SVG and window output visually identical; the
discontinuity corpus (`1/x`, `tan`, `floor`, `sqrt`, `ln`) behaves as documented.

### Phase 3 — Session, interactive MVP, early web proof-of-concept

**Feature (native):** expression list (add / edit / remove, colors, visibility), pan and
zoom, undo/redo, per-line errors, JSON save/load through `io-fs`.

**Feature (web PoC, same phase):** core + render + session compiled to WASM,
`backend-canvas` (web-sys Canvas2D), one HTML page with a canvas and a text input.
Purpose: validate the swappable-UI claim before the abstraction ossifies.

**Exit:** the same document JSON renders identically in both shells; undo/redo property
tests pass; schema migration fixture test in place.

### Phase 4 — Variables, sliders, tables

**Feature:** `a = 5`, `y = a x` with live sliders (bounds/step in the document, value in
core); incremental dependency-driven updates; cycle errors surfaced per line; tables
with `x_1`, `y_1` columns rendered as scatter points; column references in expressions.

**Exit:** dragging a slider recomputes only affected expressions, verified by
cache-invalidation tests; the 60 fps budget holds.

### Phase 5 — Numeric analysis and classical regression

**Feature:** roots, extrema and intersections via bracketed Brent/bisection over
samples; hover trace with tolerance and display snapping; `f'`, `d/dx`, tangent line at
a point; numeric integral with shaded area; regression `~` — linear and polynomial least
squares, exponential and logistic via Levenberg–Marquardt (`argmin` or hand-rolled).

This is statistics and optimization, not AI.

**Exit:** analysis results match reference values within declared tolerances; regression
residuals verified on synthetic datasets.

### Phase 6 — Beyond explicit functions

**Feature:** parametric `(x(t), y(t))` and polar `r(θ)` via parameter-domain sampling
(moderate effort); then implicit `f(x, y) = 0` and inequalities via marching squares with
adaptive refinement (a major subproject with its own performance budget); draggable
points, segments, circles, polygons (math-space data in core, hit-testing via render
picking); transformations.

**Exit:** the implicit renderer handles the standard corpus (`x^2 + y^2 = 25`,
`sin(x) = cos(y)`) within frame budget at 1080p.

### Phase 7 — Web productization and real offline

**Feature:** full web UI (Leptos or Yew for the DOM sidebar only; canvas drawing stays in
`backend-canvas`); PWA with a service worker precaching WASM and assets; IndexedDB
storage adapter (OPFS later); touch and pinch gestures; document sharing via URL-hash
encoding. No server is required at any point.

**Exit:** the web app loads and fully functions with networking disabled after the first
visit; PWA audit checks pass.

### Phase 8 — Export, polish, packaging

**Feature:** PNG export via `backend-raster` (tiny-skia); SVG polish with a fonts-to-paths
option; keyboard accessibility; i18n; Linux packaging (AppImage / Flatpak / .deb via
cargo-dist); a performance pass against the Phase 0 budgets.

**Exit:** v1.0 — installable offline Linux packages and an installable offline PWA.

### Track A (optional, research) — Symbolic math

An isolated crate: simplification, exact solving for restricted classes, symbolic
derivatives. Never blocks or complicates the numeric path. No commitments in the roadmap.

### Track B (optional, post-1.0) — AI and symbolic regression

Honest framing: a neural network fits *parameters*; it does not produce formulas. Formula
discovery is **symbolic regression** — genetic programming (no NN required, small
dependency footprint) or a pretrained model (heavy; size and licensing gates). Local
inference via `candle` or `ort` if pursued. Strictly optional; the classical regression in
Phase 5 covers the practical need.

---

## 6. Testing strategy

| Layer | Method |
|---|---|
| Parser | proptest round-trip; cargo-fuzz; ambiguity corpus pinned by tests |
| Core | tolerance tests vs. reference values; dependency graph, cycle and invalidation unit tests |
| Render | determinism and golden-image tests (headless tiny-skia, perceptual-diff threshold); discontinuity corpus |
| Session | undo/redo property tests over command sequences; serde migration fixtures |
| Performance | criterion plus soft frame-budget assertions in CI |
| Web | wasm32 build in CI from Phase 0; wasm-bindgen-test smoke tests from Phase 3 |

---

## 7. Tech stack

| Concern | Choice | Note |
|---|---|---|
| Parsing | Hand-written lexer + Pratt parser | Best error messages and full control over implicit multiplication; `pest` is an acceptable fallback |
| Numerics | `f64`; Brent/bisection hand-rolled or `roots`; `argmin` for Levenberg–Marquardt | No BigInt in the hot path |
| Native UI | `eframe` / `egui` | eframe wraps **winit** (windowing) and **wgpu/glow** (rendering). MVP native backend maps Scene → `egui::Shape`; a custom wgpu backend only if profiling demands it |
| Web UI shell | Leptos or Yew | DOM only. Canvas drawing goes through `web-sys` / `wasm-bindgen` |
| Web drawing | Canvas2D first; wgpu (WebGL/WebGPU) later if needed | |
| Headless / PNG | `tiny-skia` | Also powers golden-image tests |
| Persistence | `serde_json` + `schema_version` | SQLite only if a searchable graph library appears later |
| Shell alternative | Tauri is **not** part of the native stack | If ever used, it is an alternative shell around the **web** UI and must be labeled as such |

---

## 8. Risks

1. **Discontinuity heuristics are imperfect by nature.** Documented, configurable,
   corpus-tested — not presented as exact.
2. **Implicit-equation rendering performance.** Isolated in Phase 6 with its own budget;
   cannot destabilize the explicit path.
3. **Implicit-multiplication ambiguity.** Spec pinned by tests in Phase 1, before the
   grammar grows.
4. **WASM binary size.** Monitored in CI from Phase 0.
5. **Scope creep.** The MVP boundary in §2 is enforced at phase exits.

---

## 9. Milestones

| Milestone | Phases | Result |
|---|---|---|
| Engine | 0–1 | Headless numeric evaluation with a tested language spec |
| First pixels | 2 | Static plot in a window and as SVG, golden-tested |
| **MVP** | 0–4 | Interactive native calculator + web PoC, sliders, tables, JSON |
| Analysis | 5 | Roots, intersections, calculus, regression |
| Full geometry | 6 | Parametric, polar, implicit, inequalities, geometry tools |
| **v1.0** | 0–8 | Offline Linux packages + offline PWA, export, packaging |
| Research | A, B | Symbolic math; symbolic regression (optional) |
