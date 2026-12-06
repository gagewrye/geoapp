# 077: No main-thread freeze after a raster opens

**Status:** Draft — awaiting Gage's approval. **ADRs:** none. ADR 0043 only if fix E (a worker) is needed. Written against main 7e5f25f. **Builds on** specs 019, 020, 023, 025, 028 and 030, and ADRs 0022–0024. Replaces the unapproved draft of 2026-11-01 (then numbered 047), minus its dependence on spec 040, which never merged.

**Request** (Gage, 2026-12-06): fix the main-thread freeze after a raster opens.

**Goal:** From the `change` event until idle, an open of rgbFixture runs no app task over 50 ms. It opens no slower than today, and every output pixel stays the same.

## Evidence (Gage's probe, main 7e5f25f, 4 CPUs, Chromium headless + SwiftShader, rgbFixture uploaded by path)
| | "Raster opened." after `change` | Longest task | Long-task total |
|---|---|---|---|
| 1 browser, 3 runs | 412 / 358 / 338 ms | 195 / 158 / 168 ms | 294–410 ms |
| 2 browsers, 4 runs | 487 / 410 / 442 / 1548 ms | 182 / 196 / 218 / 372 ms | 388–521 ms |

A month ago the open took about 4.7 s, with a 1.3–4 s stall. That stall is gone. Every open still has these tasks, attributed from LoAF on the minified bundle:
- **S1, 150–370 ms:** a continuation of `browserBudget.yieldTask` (`MessagePort.onmessage`).
- **S2, 65–141 ms:** blobSource's `.arrayBuffer().then` callback, which slices a run back into its members (ADR 0022).
- **S3, 86–134 ms:** a `setTimeout` job running `previewCells` and then `cellBuckets` (`ui/labelDisplay.ts` `prepare`/`buildGrid`).
- **Also:** later tasks of 57–77 ms, and render frames of 0.8–1 s that block for only 0–71 ms (SwiftShader GPU time, not script).

**What the source suggests (unconfirmed).** LoAF names only a task's entry point, so each S task includes the microtasks it resumes.
- **S1:** probably the task after `buildPreview`'s final yield (`io/pipeline.ts:67-69`). In one task it runs `ranges` over 1000²×3 samples, `warpPreview` over about 721×1024 preview pixels, and the open's tail (`ui/main.ts:174-186`: `showPreview`'s 3 MB copy and `putImageData`, `fitRaster`, `fullRes.open`, `startMasks`, `persist.offer`).
- **S2:** the 4 parallel preview reads (spec 025) can resolve in one callback. Each `rawWindow` copy then gets its own 8 ms budget, and `decimateInto` (`pipeline.ts:56`) runs after it with no budget. So budgets are per loop, not per task.
- **Gage's guess, a budget checked per band:** this matches spec 023's mask reads. A raw band read isn't split (spec 028), and `markNodata` for the whole band runs before the check (`io/maskCache.ts:173-177`). It may explain the 57–77 ms tasks.

## Open questions (recommended defaults)
1. **Bounds.** *Default:* the targets below, with 50 ms for 1 browser and 100 ms for 2.
2. **Tasks outside the app.** *Default:* each open may have at most 2 long tasks with at least 80% of their sampled time outside `src/`, in maplibre-gl, browser rendering or GPU work, or GC. Each is ≤ 100 ms with 1 browser and ≤ 200 ms with 2. Each is named in the Build notes, and Gage accepts it at review.
3. **No committed e2e.** *Default:* the long-task probe is used for verification only. Spec 073 R1 calls opening stable. Spec 071 removed `@probe`, so a committed probe would run in CI. Spec 072 measured CI CPUs 4–8× slower than local, so a wall-clock bound there would flake. The probe's source goes in the PR description, so the tester and Gage can re-run it.
4. **CI facts don't match the request.** This checkout has no spec 074. `playwright.config.ts` has `timeout: 60_000` and `workers: 2`, and `ci.yml` runs 4 shards. The request describes a 20 s timeout and 1 worker per shard. CLAUDE.md says a CI timeout enforces 15 s. *Default:* 077 adds no e2e, so it depends on none of these. The orchestrator confirms where spec 074 stands.
5. **Real chunks.** `perf/run.mjs` isn't on main, so spec 030 criterion 4 can't be re-run. *Default:* rgbFixture is the gate. Gage may also open one real chunk and report, which doesn't block.
6. **Grid build scheduling.** *Default:* chunk it under the shared task budget (testable with a fake scheduler) rather than `requestIdleCallback`. The synchronous build in `maskLayer()` stays as the fallback for an early stroke or import.

## Scope
1. **Measure first.** No fix is written until this is done. The implementer runs a temporary probe in `tests/e2e/`, deleted before review:
   - init-script observers for `longtask` and `long-animation-frame` (`buffered: true`);
   - a CDP `Profiler` CPU profile on a `vite build --sourcemap` build (vite 8.3.5's CLI flag);
   - rgbFixture written to a file and uploaded by path.

   **Build notes** are appended to this spec, before and after the fix. Each lists every task over 50 ms:
   - its start relative to `change` and its duration;
   - its entry point and top self-time functions, with unminified `file:line`;
   - which of S1–S3 it is (or a new one), confirming or refuting each hypothesis above;
   - which fix it got, and why.
2. **Fixes, smallest first, each applied only where the notes point:**
   - **A. Bound every step that runs after a yield.**
     - The warp, and the `ranges` pass if it is over budget, run in row slices under the budget, with an abort check between slices.
     - `decimateInto` counts against the budget.
     - Mask-band `markNodata` runs in row blocks.
     - If the open tail is still over 50 ms, it may split into tasks. Its order is kept: "Raster opened." and Paint's enable come in the task after `showPreview`.
   - **B. One budget per task.** Every budgeted loop (`rawWindow`, the loader's decimation, `DrawQueue`, mask reads, the preview, the grid build) shares one task clock. Once `TASK_BUDGET_MS` (8 ms) has passed since the task's first check, every loop yields at its next check.
   - **C. blobSource slice-back.** If, after B, the slicing itself is over budget, a run's members are handed out in budgeted slices across tasks. The bytes are unchanged, and each caller still gets its own buffer.
   - **D. Grid build.** S3's `previewCells` runs in row slices, and `cellBuckets` runs after them, chunked if the notes show it over 20 ms. The build moves from `ui/labelDisplay.ts` (283 lines) to `io/previewGrid.ts`. A stale raster's build stops.
   - **E. A Web Worker**, only if A–D miss the target. It needs ADR 0043 approved first.
3. **Kept:**
   - preview RGBA, cells and buckets byte-equal;
   - spec 030's lattice and its projection count (the lattice is built once per preview, not once per slice);
   - spec 019's order and Paint gating;
   - spec 023 F3's mask order;
   - spec 028's 8 ms budget.

**Out of scope:** render or GPU frame time under SwiftShader; LZW speed; the restore path's grid rebuild (spec 031); and the old draft's larger fixture and smoke tag.

## Interfaces
```ts
// core/lattice.ts (pure); latticeEach keeps its signature and output
export type Lattice;                                   // nodes at the self-checked step, or the exact fallback
export function lattice(width: number, height: number, exact: (u: number, v: number) => [number, number]): Lattice;
export function latticeRows(lat: Lattice, v0: number, v1: number, f: (o: number, c: number, r: number) => void): void;
// core/warp.ts: mercatorGrid also returns rows(v0, v1, f), which builds its Lattice on the first call. warpPreview is unchanged, and
export function previewWarp(src: Tile, gt: Affine, epsg: number, maxSide: number, stretch?: [number, number]):
  { rgba: Uint8ClampedArray; width: number; height: number; corners: [number, number][]; ranges: [number, number][]; rows(v0: number, v1: number): void };
// core/maskPreview.ts: previewCells is unchanged; previewCellsPlan(grid, maxSide) gives { cells, width, height, corners, rows(v0, v1) }
// io/yieldTask.ts
export type TaskBudget = { over(): boolean; yieldTask(): Promise<void> };
export function taskBudget(b: Budget): TaskBudget;     // over(): TASK_BUDGET_MS have passed since this task's first over()
export const sharedTask: TaskBudget;                   // taskBudget(browserBudget), used by every loop in Scope 2B
// io/pipeline.ts: PreviewOptions gains budget?: Budget (tests). io/previewGrid.ts:
export function buildPreviewGrid(grid: Grid, stale: () => boolean, budget?: Budget): Promise<PreviewGrid | null>;  // null if stale
```
If a fix isn't needed, its interface isn't added. The Build notes list what was added.

## Targets (verification probe, `npm run build && npm run preview`)
- **Idle:** "Raster opened." has shown, `__geoapp.masksDone()` is true, `__geoapp.overlaysIdle()` has resolved, and then 1,000 ms pass with no long task. If idle hasn't come 6 s after `change`, the run fails.
- **T1, 1 browser, 5 runs:** no app task over 50 ms from `change` to idle, apart from tasks allowed by question 2.
- **T2, 2 browsers (`--workers=2 --repeat-each=2`, 4 runs):** no app task over 100 ms.
- **T3, not slower:** `change` → "Raster opened." has a median ≤ 1.1 × the pre-fix median, re-measured on 7e5f25f in the same session (Gage's figures: 358 ms with 1 browser, about 464 ms with 2). `change` → idle has a median ≤ 1.2 × its pre-fix median.

## Acceptance criteria
1. The Build notes exist before and after the fix. Each S1–S3 hypothesis is confirmed or refuted with `file:line` evidence, and each task allowed by question 2 is named.
2. T1, T2 and T3 hold. The tester re-runs them with the probe.
3. **Unit, committed: `tests/unit/io/yieldTask.test.ts`.** A fake scheduler gives each task a fake clock. Three loops are started in one task, each doing 50 steps of 1 ms under `taskBudget`.
   - No task runs over `TASK_BUDGET_MS` + 1 ms.
   - All 150 steps run.
   - A later task starts with a fresh budget.
4. **Unit, committed: `tests/unit/core/lattice.test.ts`.** For EPSG:4326 at 60°, Gage's UTM 18N grid and spec 030's NaN grid, `latticeRows` over 5 random row partitions makes exactly the `(o, c, r)` calls `latticeEach` makes.
5. **Unit, committed: `buildPreview`** with a fake budget, where each warped row costs 1 ms.
   - No task after the reads runs over budget + 1 row.
   - The RGBA equals `warpPreview`'s.
   - An abort between slices rejects with `AbortError`, and no slice runs after it.
6. **Unit, committed: `buildPreviewGrid`** under the same fake budget.
   - No task runs over budget + 1 row.
   - The result equals `{ ...previewCells, buckets: cellBuckets }`.
   - Going stale mid-build returns null.
   - In `labelDisplay`, a mask needed mid-build builds at once, and the background build stops without replacing it.
7. If fix C is applied: a committed `blobSource` test has one run of 1,000 members handed out with no task over budget + 1 member, with bytes equal to `blob.slice`.
8. **These pass unchanged** (committed tests by `npm run check`, the rest re-run by the tester):
   - 019 criteria 1–3, 5 and 8;
   - 020 criteria 9, 10 and 12;
   - 022 criterion 4;
   - 023 criteria 3 and 6;
   - 025 criteria 2 and 4;
   - 028 criteria 3 and 7;
   - 030 criteria 2 and 3;
   - 024 criteria 2 and 7, if mask reads changed;
   - spec 031's lock and offer at "Raster opened.";
   - 071 criterion 5 and 072 criterion 1 (`overlaysIdle`);
   - a newer open during the warp or the grid build starts none of the old raster's work.
9. **Files:**
   - Only `src/`, `tests/unit/`, this spec and a `CHANGELOG.md` entry change, plus ADR 0043 if fix E is used.
   - No e2e file is committed.
   - `io/previewGrid.ts` and every touched file stay ≤ 200 lines, or say why.
   - `npm run check` passes, and `ci` is green.
