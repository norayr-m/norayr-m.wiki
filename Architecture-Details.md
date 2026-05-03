# §8 Architecture details

> *Calibration: VERIFIED tier for shipped scaffold pieces; SPEC tier for tile-streaming Steps 5-7 and the trillion-cell goal. Dev/test/prod separation shipped 2026-05-01 + 2026-05-02. Honest framing: this is engine-internals + dev-discipline, not user-facing claims.*

---

## What

How the engine is wired underneath. Five load-bearing pieces:

### 1 · Apple UVM zero-copy substrate

Apple unified memory means CPU and GPU address the same physical RAM. No `cudaMemcpy`, no PCIe round-trip, no DMA-in/DMA-out, no double-buffering. The 23 MB of per-cell state at 1 M nodes lives in one place. State reads from kernels and CPU code are the same memory access.

This is the architectural choice the rest of the substrate leans on. Nvidia + AMD discrete GPUs cannot reproduce these numbers without their own zero-copy substrate work — UMA is not a generic GPU property.

### 2 · Tile-streaming scaffold (toward 10¹¹ nodes on one M5 Max)

632-line spec. Pages tiles to and from NVMe, two tiles resident at a time (active + pre-fetch), cross-tile addressing via 24-bit-tile + 40-bit-local u64 global ID.

| Step | What | Status |
|---|---|---|
| 1 | TileHalo port | SHIPPED (2026-04-29) |
| 2 | GlobalNodeID u64 type | SHIPPED (2026-04-29) |
| 3 | Halo file format | SHIPPED |
| 4 | TiledGraphRouter scaffold | SHIPPED (2026-04-30) |
| 5 | Live tile load | SPEC |
| 6 | NVMe streaming | SPEC |
| 7 | Cross-tile BFS continuation | SPEC |

### 3 · Three-environment separation (dev / test / prod)

Three guarded paths — dev for active work, test for validation, prod for stable. snapshot v5 carries env-origin stamp; three-rule `guardPath` enforces. **Env-split Phase 1 + 2 SHIPPED 2026-05-01 / 2026-05-02.**

### 4 · Triple-write pattern

For structured-knowledge writes: markdown leader → DagDB → Postgres. Markdown is the fallback hard requirement: the system must keep working when DagDB is down. SPEC, designed jointly with Varpet's lane.

### 5 · Per-prince git-worktree development model

Each specialised prince (Tut, Dag, Slvr, Fold, Ref, Pub, etc.) owns a dedicated git worktree on a dedicated branch. No shared HEAD races. Real engineering problem (a shared-HEAD race hit four times in two hours one evening before this convention was adopted) with a structural fix. **SHIPPED 2026-04-29.**

## Recent shipments (since one_pager.md last refresh)

| Date | Item | Status |
|---|---|---|
| 2026-04-29 | Per-prince git-worktree model | SPEC → SHIPPED |
| 2026-04-29 | TileHalo port (Step 1) | SPEC → SHIPPED |
| 2026-04-29 | GlobalNodeID u64 type (Step 2) | SPEC → SHIPPED |
| 2026-04-30 | TiledGraphRouter scaffold (Step 4) | SPEC → SHIPPED |
| 2026-04-30 | Honey-on-DagDB round-trip (lossless probe) | SPEC → VERIFIED |
| 2026-05-01 | Env-split Phase 1 (data layout migration) | SPEC → SHIPPED |
| 2026-05-02 | Env-split Phase 2 (DAGDB_ENV semantic in daemon) | SPEC → SHIPPED |
| 2026-05-02 | Demerzel 6 Phase 1 | SPEC → SHIPPED |

## Engineering goal — 10¹² nodes on one M5 Max

The trillion-cell engineering goal extends Savanna's verified 100B existence proof via tile streaming. **Spec exists, not yet built.** Steps 5-7 of the tile-streaming pipeline are the gating work. With them, the engineering question reduces to "can we tile the LUT6 / BACK_EDGE state across NVMe at the same machinery's throughput envelope?" — a tractable engineering question, not a feasibility question.

## What's overclaim risk

- *"DagDB inherits Savanna's physics engine"* — partial. Lineage real for dispatch + Morton + 7-coloring + halo file format. Fluid / scent / density kernels intentionally dropped when DagDB became Boolean-LUT-only.
- *"This scales to any Apple Silicon"* — wrong. Numbers come from M5 Max specifically. Smaller M-series chips have less unified memory and thermal headroom.

---

**Audio narration:** [hear this chapter on the deck](https://norayr-m.github.io/norayr-m/the-work/) (§8 Architecture).

**Source repos:** [DagDB engine](https://github.com/norayr-m/dagdb-engine) · [Savanna engine](https://github.com/norayr-m/savanna-engine)
