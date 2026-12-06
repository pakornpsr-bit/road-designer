# StreetSection Designer — Shared Context (read this before editing)

> This file is a living log, kept in the repo so **any** collaborator — human or AI agent (Claude, OpenBot, or anyone else) — can get up to speed without relying on a chat history that only one party can see. Update it in the same commit whenever you ship a version change: append a dated entry under §4, and fix §2/§3 if the architecture shifted.

## 0. What this project is

A single-file HTML/JS/SVG tool for designing Thai road & sidewalk cross-sections: draws the cross-section with clash/overlap checking, a plan view by chainage (กม./สถานี), BOQ pricing, and construction-drawing sheets. No backend, no build step — `index.html` is the whole app, served from this repo via GitHub Pages.

Primary user: Pakorn — road construction/infrastructure work, interprets BOQ documents and construction drawings, prices against Ministry of Commerce rate lists. Must run smoothly on an iPad.

## 1. ⚠️ Important operational note for whoever reads this

**`index.html` on `main` is currently a minified + obfuscated build** (hex-named variables, string-array decoding — looks like the output of `javascript-obfuscator`), not the readable source. As of this writing there is **no separate readable source file committed to this repo** — only the obfuscated artifact that's actually served.

This makes it hard for a second party (another AI agent, another human) to safely read or patch the code without a deobfuscation pass first, and it makes diffs between commits nearly unreadable.

**Recommendation going forward**: commit the clean/readable source as its own file (e.g. `src/index.source.html`) in the same commit as the obfuscated `index.html` that gets served, so:
- anyone can read and diff the real logic,
- the obfuscated `index.html` is clearly a *build artifact* derived from `src/index.source.html`, not the thing to hand-edit.

Until that's in place, treat `index.html` on `main` as a release target only — develop against whatever readable copy you have (your own working file, or a copy from the other collaborator), and only commit the obfuscated build when a version is ready to ship.

## 2. Architecture (as last verified, V6.40.2 / commit `5b9beb2`)

- **State**: global `state` object.
  - `state.sections[]` — list of "typical cross-sections," each with its own chainage range (start/end กม.).
  - `state.segments` — **live alias** to the active section's segments array (not independent data).
  - Each segment = one cross-section element (sidewalk / traffic lane / median / etc.) with width, surface type, structural material layers, and boolean flags for which utilities it carries (tree, electric pole, pipe, pedestrian, bike, bus shelter, retaining wall, pedestrian overpass, …).
- **Cross-section rendering** (`renderSection()`): `SCALE = 60` px/m, `BASE_Y = 640`. Coordinate helpers `xl`/`xr` (segment pixel bounds), `ySurf(m)`, `cp(pos) = calcPos(s, pos)`. Output built as three concatenated SVG string accumulators (surfaces / lines / symbols).
- **Plan view**: separate primitive system — `planItems()`/`planPrims()`/`planItemsMulti()`/`planPrimsMulti()`. Items carry a shape key (`k`) plus STA-range and transverse-range fields; `planPrims()` must stay in sync with whatever shape `planItems()` emits (see §5 lesson).
- **Clash detection**:
  - `UG_CLASS` maps underground/foundation item kinds to classes: `U1` (main pipe/manhole), `U2` (conduits/handholes), `F` (foundations: pole/tree/sign), `WALL` (retaining wall), `OP` (pedestrian overpass pier).
  - `ugItems(s)` / `ugClashes(s)` do pairwise overlap checks per class-exemption rules.
  - `analyzeSeg(s)` returns a flags object (`treeClash`, `poleClash`, `personClash`, `bikeClash`, `overpassClash`, …) consumed by `collectChecks()` to build the on-screen warning list.
- **BOQ**: quantity/price system per material + special lump-sum items (e.g. `OVERPASS_STAIR`/`OVERPASS_BEAM` counted per unit, not by length), grouped into categories.
- **Construction sheets**: paginated sheet generator by paper size/scale — `S-xx` (cross-section), `P-xx` (plan), `L-xx` (longitudinal profile).
- **i18n**: bidirectional dictionaries `I18N_TH_EN`/`I18N_EN_TH` (~491 entries as of V6.40.2) + `I18N_SHORT_OK` whitelist for short tokens + `i18nTranslate()` (exact match first, then longest-substring-first fallback) + a `MutationObserver` that auto-translates re-rendered content while in English mode.

## 3. New tabs observed in current `main` (V6.41–V6.44) — **not yet verified against readable source**

These were inferred from function/tab names in the obfuscated `origin/main` build (commit `dac120a`, 2026-12-05) — confirm against readable source before relying on details:

- **Tab "③ ทางเข้าออก/ทางแยก" (`data-tab="access"`)** — driveway (ทางเข้าออก) and 3-way/4-way intersection (ทางแยก) support. Function prefix `ac*`:
  - `acJunction`/`acJRaw`/`AC_LEGS` — junction geometry by leg count/type.
  - `acNewDw` — create a new driveway entry (station, side, type, use, width, radius, flare, thickness, slope, ramp, lip, sand bed, rebar flag…) stored in `state.current.driveways[]` (array name inferred).
  - `acDwObstacles` — clash/obstacle check for a driveway against existing segment utilities.
  - `acCopyOpen/Close/Render/Apply/Info/Mat/Parts/Pick/Run/All` — a "copy this cross-section to other STA" tool (matches the commit message "คัดลอกหน้าตัดไป STA").
  - `acParseSta` — parses `"กม.0+150"` / `"STA 0+150"` style station input into a numeric offset from `state.project.staStart`.
- **Tab "④(เดิม⑤?) เชื่อมผังจริง" (`data-tab="layout"`)** — real-plan DXF link. Function prefix `lk*`:
  - `lkParseDXF`/`lkBuildDXF`/`lkExportDXF` — import an alignment/plan DXF and export back out.
  - `lkStations`/`lkBuildSegments` — derive station list and segment data from the imported DXF geometry.
- **Tab visibility change**: unlike the V6.37–V6.40 public-variant rule (hide plan ②/profile ⑤, show only S-01 sheets), the current `main` build shows ①②④⑤ and the two new tabs; only **③ BOQ stays `display:none`**. The old 4-point private→public transformation (hide plan/profile tabs, external shelter image, S-01-only sheet filter) **no longer matches what's actually on `main`** — confirm the new intended public/private policy with whoever is driving this change before assuming old rules still apply.

## 4. Version log

> Append new entries here, newest at the bottom, every time a version ships to `main` — regardless of who/what shipped it.

### V1–V6.13
Foundational cross-section/plan/BOQ/DXF export; pavement-layer-ends-at-gutter convention; user-supplied DXF line art as symbols.

### V6.24–V6.39
Multi-section-by-chainage architecture; longitudinal profile tab; per-cross-section pipe/manhole runs with slope calc; detailed-to-scale manhole drawing; drag-to-reorder segments (table + on-screen); special paving strip; collaborative web companion (separate real-time artifact); curb-back trim fix; bus shelter image embed + scale fix; Thai/English i18n toggle. Public GitHub Pages deploys began at V6.37 (commit `fd2b969`), continued V6.38 (`8e6a7e9`), V6.39 (`87aa96a`).

### V6.40 / V6.40.1 / V6.40.2 — commit `5b9beb2` (2026-11-15)
Added pedestrian overpass (สะพานลอยคนเดินข้าม) element: stairs ascend lengthwise along STA (not across the road), schematic pier/wall cross-section view, simple ascent-direction symbol in the longitudinal profile, correct plan-view footprint orientation, auto connecting beam between two overpass segments in the same cross-section. V6.40.2 added: clash detection (overpass pier vs. underground utilities/pedestrian/bike/bus shelter, via new `UG_CLASS` value `'OP'`), a guard rail on the connecting beam (vertical balusters, 1.1 m tall, ≤0.15 m spacing), and recolored the whole overpass from wood-brown to concrete gray (`#8d99a6` fill / `#334155` stroke, matching the existing retaining-wall palette). Several latent i18n gaps were found and fixed as a side effect of the new clash class reaching previously-unreachable word combinations.

Known limitations carried forward from this round: overpass construction-drawing/DXF sheets not yet done (cross-section/plan/BOQ only); stair step count/dimensions are schematic (source DXF `TEXT` entities used an undecodable old SHX font — only `DIMENSION` entity numbers were readable); two unrelated pre-existing i18n bugs left unfixed (MH Type A6J manhole label, tree-vs-pipe clash message).

### V6.41 — not yet reviewed
(No readable record yet — see §3/§5.)

### V6.42 — commit `9e1b32e` (2026-12-04)
Per commit message: added tab "เชื่อมผังจริง" (real-plan link: import/export plan DXF) and enabled all tabs on the web build (previously several were hidden in the public variant). **Not yet verified against readable source** — see §3.

### V6.43 — not yet reviewed
(No readable record yet — see §3/§5.)

### V6.44 — commit `dac120a` (2026-12-05)
Per commit message: "คัดลอกหน้าตัดไป STA" (copy a cross-section to another station), ทางเข้าออก (driveway), ทางแยก 3/4 แยก (3-way/4-way intersections). New tab "ทางเข้าออก/ทางแยก". **Not yet verified against readable source** — see §3.

Reviewed the obfuscated `main.js`'s function names to confirm the tab layout: current main tabs are `section` (①), `plan` (②), `boq` (③, still `display:none` by default), `draw` (④), `layout` (⑦ เชื่อมผังจริง — DXF import/export, `lk*` functions), `profile` (⑤), `access` (⑧ ทางเข้าออก/ทางแยก — driveways + 3/4-way junctions + copy-cross-section-to-STA, `ac*` functions). Sidebar has 3 sub-tabs (`.stab[data-st]`): `1` โครงการ (project/global settings), `2` โครงสร้างหน้าตัด (segment list, default active), `3` รายละเอียด (selected segment's properties).

### V6.44.1 — commit `0b558f2` (2026-12-05), by Claude
Added a **simple/full mode UX gate** per the user's request (he wants a "general public" entry point that only shows cross-section work, and a code-gated "full" entry point that reveals everything — modeled on a portal page he showed, like DRMK Computing's icon grid). Explicitly confirmed with the user: this is **only to stop casual/accidental wandering into advanced tabs, not real access control** — so it's implemented as a small, deliberately separate, unobfuscated script block appended after the main obfuscated bundle (search `Simple/Full mode gate` in `index.html`), not merged into the obfuscated code:

- Default ("simple") state: hides all main tabs except `section`, and hides sidebar sub-tab `1` (โครงการ), leaving `2`/`3` visible.
- A 🔒 button in the header (`#ss-mode-btn`) prompts for a code (`SS_UNLOCK_CODE` constant, currently `'2567'` — change it directly in that script block, it's plain text on purpose); correct code flips a `localStorage` flag (`ss_fullmode`) and un-hides every tab, including the always-`display:none` BOQ tab and sub-tab `1`. Clicking again while unlocked re-locks after a confirm.
- State persists across reloads via `localStorage` (per-browser, not synced between devices/users).
- Verified with Playwright: default visibility, wrong-code rejection, correct-code unlock (all 7 tabs + all 3 sub-tabs visible), persistence across reload, and re-lock — all pass, no console errors.
- **Not real security** — anyone with devtools can read `SS_UNLOCK_CODE` or flip the localStorage key directly. Fine for its stated purpose; do not extend this mechanism to gate anything that actually needs to stay private (pricing data, premium features, etc.) without a real auth backend.
- This was built directly against this `main` branch (not the Claude-side `StreetSection V6.40.2.html` baseline), specifically because it only touches tab-button visibility and doesn't depend on understanding the rest of the obfuscated V6.41–V6.44 logic. The two files (Claude's last known-good V6.40.2 build, and this repo's `main`) are still functionally diverged beyond this patch — see §1.

### V6.45 — commit `5932320` (2026-12-06), by Claude
Added, per the user's explicit request, two features inside the `layout` tab (⑦ เชื่อมผังจริง), as a **new, separate plain script block** (search `COGO CL Correction + Canal Bridge Symbol` in `index.html`) — again, does not read or modify `lkDXF`/`lkUI`/any `lk*` function. New DOM host: `#cogo-body`, a sibling `<div>` appended after `#lk-body` inside `#view-layout`.

1. **COGO CL-correction tool.** The user has survey-derived CL polylines whose straight/curve segments don't connect per proper highway-engineering geometry, and wants a coordinate-table-driven way to recompute a correct tangent-curve-tangent alignment that becomes the authoritative CL. Implemented as a PI-based COGO engine (`cogoCompute` in the new block): user enters an ordered list of PI points (E, N) plus a curve radius at each interior PI; the engine derives bearings between PIs, then standard circular-curve formulas (T = R·tan(Δ/2), L = R·Δ, Mo, E, C) to place PC/PT and densify the alignment (straight runs + true arcs, ~2 m sampling) into a point list with chainage measured along true arc length (not raw point-to-point distance — this was the user's core complaint about the surveyed line). Results are displayed as a report table in the same column layout as the reference "ตารางแสดงค่าพิกัด" (Form ผ.1977) the user supplied, for cross-checking against an official table. **Works standalone — no DXF import required**, confirmed by the user as a requirement, since some of his projects (e.g. `SoiKhehaRomKlao33_RoadSurvey_WGS84.streetsection`) are built entirely from manually-entered cross-sections with no DXF/role data at all. Direct editing of the ผ.1977-style table's own cells (as an alternate input mode) was explicitly scoped out of this pass — PI+radius is the only computation input; the table is currently read-only, display/verification only.

2. **Canal bridge plan symbol.** A list of bridges (`state.canalBridges`), each with start chainage, length, lane count, lane width, and sidewalk width per side. Rendered as a rectangle (deck) + dashed lane dividers + shaded sidewalk strips in the new plan preview SVG, positioned and oriented using the COGO CL's local heading at that chainage (`cogoPointAtSta`).

3. **Persistence without touching the obfuscated save/load path.** The project save function is a plain, non-hex identifier `download(filename, content)` and the project-open handler calls a plain identifier `applyProjectData(data)` — both are top-level `function` declarations (confirmed reachable as `window.download` / `window.applyProjectData`), so the new block **wraps** them from outside rather than editing their obfuscated bodies: the wrapped `download` merges `state.cogoCL`/`state.canalBridges` into the JSON string just before it's written to the file (detected by checking the content contains `"sections"` and `"version"`, i.e. it's a project-save payload, not some other download); the wrapped `applyProjectData` calls the original first, then restores those two keys from the loaded data (or resets them to empty) and re-renders the panel. This keeps everything in the **single** `.streetsection.json` file — no companion file to lose track of, directly applying the "single file over multi-file" lesson from the OpenBot sync-drift incident (§5).
   - Verified with Playwright: panel renders in the layout tab, default PI set computes without error, report table + SVG + bridge polygon all render, round-trip save (verified by capturing the `Blob` passed to `URL.createObjectURL`) includes `cogoCL`/`canalBridges`, round-trip load restores them and re-renders, loading the user's real `SoiKhehaRomKlao33` project (9 sections, no prior `cogoCL` key) works cleanly and the panel still computes/renders — all with zero console/page errors. Mode-gate (V6.44.1) regression-tested, still passes.
   - **Not yet done / known gaps**: no inverse solver from edited ผ.1977-table cells back to PI positions (table is report-only); no automatic consumption of the computed CL by `lkGenerate`'s cross-section-regeneration pipeline (that still only works via DXF import + curbL/curbR role layers) — the COGO CL currently drives the plan preview and bridge placement only, not auto-regeneration of `state.sections`. If a future request wants the COGO CL to actually drive section regeneration without a real DXF, that needs either a synthetic `lkDXF` injection (the earlier-considered approach — safe because `lkGenerate`'s `cl` role path only reads the single longest entity's `.v` array of the assigned layer, confirmed by reading `lkGenerate`'s full body) or a parallel, non-`lk*` regeneration path.

### V6.45.1 — commit `8a91265` (2026-12-06), by Claude
Added a "นำเข้าแนว CL จากไฟล์ DXF สำรวจ" file input to the V6.45 COGO panel, since the user's answer to "does COGO need to work without DXF" was "yes, recommended" but he separately has real survey DXFs (e.g. `SoiKhehaRomKlao33_RoadSurvey_WGS84.dxf`, layer `REF_CENTERLINE`, one 320-vertex LWPOLYLINE, 794.39 m) he wants auto-analyzed rather than hand-typing dozens of PI points. `cogoParseDxfEntities`/`cogoFindClPoints` are a **separate, minimal** DXF group-code reader (duplicated on purpose — does not call or touch `lkParseDXF`/`lkDXF`/`lkUI`), matching layer names against `/centerline|center_line|centre.?line|^cl$|_cl$/i` and picking the longest polyline entity. `cogoAutoDetectPIs` classifies the dense point list into straight/curve runs by local heading-change rate (deg/m over a point window), drops short curve-run noise blips, intersects consecutive straight runs' own endpoints (two-point line, no least-squares — simpler and tested as more stable than a trimmed/PCA variant) to get each interior PI, and circle-fits (Kåsa method) each curve run's points for its radius. Verified against the real DXF: reconstructed total length within ~1% of the actual 794.39 m. **This is explicitly a rough starting suggestion** (the UI says so, and the alert after import repeats it) — radius estimates in particular can be off by a meaningful margin (seen ~40% in testing) since they depend on exactly where the curve-run boundary falls; always expect the user to review/adjust before computing.

### V6.45.2 — commit `e2a0519` (2026-12-06), by Claude
Closed the gap V6.45 left open: the user had already imported a real survey DXF into this same project (via the existing importer, auto-assigning `cl`/`curbL`/`curbR`/`rowL`/`rowR`/`median`/`lane` roles) and was looking at the real-coordinate plan preview this tab already draws — asked for the COGO-computed CL to actually feed that picture, not just the separate `#cogo-body` preview. Added `__cogoApplyToLayout()`: builds a synthetic `lkDXF['COGO_CL'] = [{ type:'LWPOLYLINE', v: [[e,n,0], ...] }]` entity (matching the real parser's vertex shape, confirmed by reading `lkParseDXF`'s accumulation logic — `.v` is an array of `[x,y,bulge]`, not `{e,n}` like the independent V6.45.1 importer uses internally) from the COGO result's densified point list, and sets `lkUI.roles.cl = 'COGO_CL'` — **the property is `lkUI.roles`, not `lkUI.map`**; confirmed by `eval()`-decoding the obfuscated string literal at runtime (`s2_0x564359(0x119)` → `"roles"`) rather than guessing, since an earlier pre-compaction summary in this session had called it "map" without ever actually decoding it — don't trust that label if it resurfaces. Every other role key is left untouched, so a project with a real DXF already loaded keeps curbL/curbR/etc.; only `cl` points at the new synthetic layer. Calls the existing `lkRender()` afterward so the role dropdown reflects it immediately.

**Deliberately does NOT auto-click the existing "สร้าง/แทนที่รูปตัด" (`lkRun`) button** — that function is destructive (its own `confirm()` says it replaces every cross-section in the project, including longitudinal-profile data) so triggering it silently from a side feature would be the wrong call; the panel tells the user in plain text to go click it themselves once they're ready, after reminding them to save first. This mirrors the general rule in this codebase: anything gated by its own user-facing confirm() stays a manual, deliberate step.

Verified end to end with the user's real `SoiKhehaRomKlao33_RoadSurvey_WGS84.dxf`: loading it via the existing importer auto-assigns 7 roles; computing + applying a COGO CL changes only `roles.cl` to `"COGO_CL"`, the other 6 roles are unchanged. Zero console/page errors; full regression suite (V6.45/V6.45.1 features + mode-gate) still passes.

### V6.45.3 — commit `80ef876` (2026-12-06), by Claude
User feedback on the V6.45 COGO panel: typing raw E/N coordinates to nudge a PI point is hard when you have no independent way to know/track the coordinate system — asked to drag the point on screen instead. Added draggable PI handles to the plan preview SVG:
- Each PI/START/END renders as a circle with `onpointerdown="window.__cogoStartDrag(event,i)"`. `cogoPointerMove`/`cogoPointerUp` are registered once on `document` in `cogoInit()`. Screen→world conversion inverts the same fit-to-content transform used to draw the SVG (`X(e)=(e-ox)*scale`, `Y(n)=H-(n-oy)*scale`).
- **The fit-to-content transform is frozen for the duration of an active drag** (`cogoRenderPlan` reuses the last-stored `cogoDragXform` while `cogoDragIdx !== null`, only recomputing a fresh auto-fit bbox when not dragging) — without this, every mouse-move changes the bounding box (since the point being dragged is part of it), which rescales the view under the cursor and makes the point fight the mouse instead of tracking it 1:1. This is a general lesson for any future auto-fit/drag combination in this codebase, not just this feature.
- Plan preview now draws PI handles (+ a dashed PI-to-PI guide line) even before the first "คำนวณ", so positioning can start immediately.
- **Debugging note for next time**: the first Playwright pass testing this reported the drag as a no-op, but the actual bug was in the test, not the app — the plan preview sits far down the page, and `page.mouse.move/down/up` operate on viewport-relative coordinates without auto-scrolling (unlike `locator.click()`); a bounding box below the default 720px-tall viewport silently produces clicks that land nowhere (`document.elementFromPoint` at that position returns `null`). Fixed by using a taller viewport / `scrollIntoViewIfNeeded()` before computing the bounding box. Also: `cogoDragIdx` and other variables declared inside this module's IIFE are correctly invisible to `page.evaluate()` from outside (they're closure-local, not global) — that's expected and not a bug; a `state.cogoCL`/`state.canalBridges` read (the genuinely global pieces) or a temporary exposed debug hook is the way to inspect internal state from a test, not a bare identifier.

### V6.45.4 — commit `49ac8f2` (2026-12-06), by Claude
User asked (after seeing the real-coordinate plan view's established "เส้นประเทา = ผังเดิม, เส้นสี = ตามรูปตัดปัจจุบัน" convention) to see how much the COGO-corrected CL deviates from the raw surveyed trace, and — critically — for the original survey line to be **kept, never lost**, even after the corrected line is confirmed and applied to the real cross-section pipeline.

Decided **not** to literally draw onto the existing obfuscated real-coordinate plan SVG (`lkRender()`'s "ผังตามพิกัดจริง (หมุนให้แนวถนนวางนอน)" view) — its rotation/fit transform lives inside the obfuscated bundle and touching it would break the established safe-editing discipline for zero real benefit. Instead replicated the *same visual convention* inside the already-independent `#cogo-body` plan preview (`cogoRenderPlan()`), which this module fully owns:
- `window.__cogoImportDxf` now also does `cg.rawSurveyPts = clPts.map(p => ({ e: p.e, n: p.n }))` — stored in `state.cogoCL.rawSurveyPts`, a namespace `lkGenerate()`'s destructive `state.layout` rebuild never touches, so it survives `lkRun()`, save, and reload indefinitely once a DXF has ever been imported into this COGO panel.
- `cogoRenderPlan()` draws `rawSurveyPts` (when present) as a dashed gray polyline (`stroke="#888" stroke-dasharray="8 5"`) **underneath** the solid corrected-CL polyline, and includes its points in the auto-fit bounding box so both lines are visible together. A small legend (`เส้นประเทา = แนวจากการสำรวจเดิม` / `เส้นสี = แนวที่ปรับแก้ (COGO)`) is appended below the SVG only when `rawSurveyPts` exists.
- Gracefully absent for any project that only ever used manual PI entry (no DXF import) — `rawSurveyPts` stays `undefined`, `(cg.rawSurveyPts || [])` keeps the rest of the function unchanged, confirmed via Playwright that no dashed line/legend renders and nothing errors in that case.

**Important nuance to communicate to the user**: this comparison lives in the COGO panel's own plan preview (`#cogo-body`), not literally overlaid on the specific real-coordinate SVG he screenshotted — that was a deliberate choice, not an oversight, per the reasoning above.

Tested with Playwright (`/tmp/work/test_rawoverlay.js`): (1) no-DXF project → no overlay, no crash; (2) after importing the real `SoiKhehaRomKlao33_RoadSurvey_WGS84.dxf` → overlay + legend appear, `state.cogoCL.rawSurveyPts.length === 320`; (3) after "คำนวณ" → both dashed and solid polylines coexist; (4) after `__cogoApplyToLayout()` → `rawSurveyPts` still present/unchanged (320 points). Full existing regression suite (COGO core + mode-gate) still passes, zero console/page errors.

## 5. Lessons / pitfalls (apply these before changing shared systems)

1. **i18n**: never add a short/generic dictionary entry without checking for substring collisions (e.g. a naive `"ชน":"Clash"` entry once collided with "ชนิด" = "type"). Prefer branching on `state.lang` directly at the specific render site for risky short words.
2. **planItems() / planPrims() must stay in sync**: when a new plan-view element is added, both the item-computation function and the drawing function need matching shape assumptions (`xA`/`xB`/`yA`/`yB` etc.) — a mismatch here caused a real orientation bug for the overpass feature (V6.40 → fixed in V6.40.1).
3. **Adding a new `UG_CLASS` value makes it clash-check against every non-exempt class automatically.** This is usually desired, but it can surface previously-unreachable i18n gaps (item names/connector words that were never exercised before) — check the sweep test after adding one.
4. **Performance budget**: must stay smooth on an iPad. Avoid heavy dependencies; no 3D/WebGL unless specifically requested and tested on-device (a perspective/isometric SVG demo was prototyped separately and intentionally *not* merged into the main program yet — see artifact `https://claude.ai/artifact/V31QHu6ZDX6ekHyMyCf9w4`).
5. **Test every change** with a Playwright script against both the clean and the obfuscated build before shipping, the way this project has done since V6.x.
6. **Public GitHub Pages deploys**: originally gated behind an explicit ask from the user each time (never push without being told to). That gate's current status is unclear now that `main` is being updated directly by another collaborator (OpenBot) — confirm the current deployment policy before assuming either "always ask" or "ship freely" is still the rule.
