# §5 DagDB Engine

> *Calibration: VERIFIED at the substrate tier. BACK_EDGE primitive verified by AC-3 round-trip; 120+ Swift tests green; Snapshot v4 + WAL + MVCC measured. ~2 ms per tick at 1 M nodes on M5 Max. Honest framing guard: DagDB is **not** a "thinking engine" — that's an explicit overclaim flagged in the calibration anchor. It's a fast specialised substrate for one narrow class of structured-dependency reasoning.*

---

## What

A graph database where every node holds a **64-bit truth table** — a programmable Boolean function with up to six inputs (a LUT6, the same primitive that lives at the heart of an FPGA). Nodes wire into a ranked acyclic graph; the engine evaluates the whole graph in parallel on the GPU each tick. Persistent like a real database — snapshots, write-ahead log, multi-version reads. One machine.

## The four verified pieces

### 1 · 6-bounded ranked DAG with LUT6

Bounded fan-in keeps per-node compute trivial. The rank invariant (`rank(src) > rank(dst)`) makes topological order well-defined. LUT6 means each gate is one indirect read of a 64-bit integer.

### 2 · BACK_EDGE primitive — synchronous-circuit register pattern

Combinational logic for the within-tick pass, plus typed back-edges that latch state across tick boundaries. Same shape as Verilog `reg` / non-blocking assignments.

**Verified** end-to-end by AC-3 Australia 3-coloring round-trip against an independent Python reference: per-tick equality across 21 register nodes, converges in 2 synchronous ticks. **120+ Swift tests green.**

Without BACK_EDGE the substrate hosts only feed-forward Boolean DAGs. With it, AC-style constraint propagation, Hopfield-shape recurrent networks, and any register-clocked dynamical system become natively expressible.

### 3 · Snapshot v4 + WAL + MVCC

Power-loss-durable writes via `F_FULLFSYNC` + `replaceItemAt` + dir fsync (Apple-SSD discipline). WAL replay rolls forward through a crash. Reader sessions take snapshots without blocking writers — concurrent queries see a consistent view of the graph.

### 4 · Bitwise LUT composition (COMPOSE)

`COMPOSE AND src1 src2 INTO dst`, plus `OR / XOR / NOT`. Collapses subgraphs into single LUTs without re-evaluating the original tree at runtime. Useful for graph simplification passes and for synthesizing complex gates from primitives.

## Throughput

**~2 ms per tick at one million nodes on M5 Max.** 13 kernel dispatches per tick, dispatch-overhead-bound at this size (not compute-bound).

Sub-linear scaling at smaller sizes (perf scout: 6.84 ms/tick at 80 K nodes; 25.14 ms/tick at 320 K nodes) reflects the dispatch-overhead regime — kernel dispatch dominates compute when the working set is small.

## Recent deltas (since one_pager.md last refresh)

| Date | Item | Status |
|---|---|---|
| 2026-04-29 | BACK_EDGE primitive merged + AC-3 round-trip verified | SPEC → VERIFIED |
| 2026-04-29 | Per-prince git-worktree development model | SPEC → SHIPPED |
| 2026-04-29 | TileHalo port (Step 1 of tile-streaming) | SPEC → SHIPPED |
| 2026-04-29 | GlobalNodeID u64 type (Step 2) | SPEC → SHIPPED |
| 2026-04-30 | TiledGraphRouter scaffold (Step 4) | SPEC → SHIPPED |
| 2026-04-30 | Honey-on-DagDB round-trip probe (6 entries lossless) | SPEC → VERIFIED |
| 2026-05-01 | Env-split Phase 1 (data layout migration) | SPEC → SHIPPED |
| 2026-05-02 | Env-split Phase 2 (DAGDB_ENV semantic in daemon) | SPEC → SHIPPED |

## What's spec, not built

- **Tile-streaming for 10¹¹ nodes** on one M5 Max: 632-line spec, Steps 5-7 (live tile load, NVMe streaming, cross-tile BFS continuation) pending.
- **DBeaver SQL view layer** over a structured-knowledge index encoded on DagDB, via the `pg_dagdb` PostgreSQL extension. Five views plus Postgres mirror tables populated by the same triple-write.
- **Hepatocyte 10⁷ Pass 2 schema** — spatial-adjacency layer with HepaticZonationPolicy ranks.

## What's overclaim risk

- *"DagDB is a thinking engine"* — wrong shape. Speedboat for one narrow class of structured-dependency reasoning. Missing variables, quantifiers, first-order logic, probabilistic truth, search/planning, truth maintenance, recursive within-tick evaluation. It's a fast specialised substrate, not a general AI engine.
- *"DagDB inherits Savanna's physics engine"* — partial. Lineage is real for dispatch + Morton + 7-coloring + halo file format. The fluid / scent / density kernels were intentionally dropped when DagDB became Boolean-LUT-only. Both lineages are honest; conflating them is the overclaim.

## Source repos and detailed material

- **Repo:** [github.com/norayr-m/dagdb-engine](https://github.com/norayr-m/dagdb-engine)
- **White paper:** [DagDB whitepaper](https://norayr-m.github.io/dagdb-engine/whitepaper.html)
- **Engine site:** [DagDB engine documentation](https://norayr-m.github.io/dagdb-engine/site/index.html)
- **SQL architecture:** [DagDB SQL architecture](https://norayr-m.github.io/dagdb-engine/site/sql-architecture.html)
- **Podcast (30 min):** [DagDB engine podcast](https://norayr-m.github.io/dagdb-engine/site/podcast.html)
- **Grid demo:** [DagDB grid demo](https://norayr-m.github.io/dagdb-engine/site/grid-demo.html)

---

**Audio narration:** [hear this chapter on the deck](https://norayr-m.github.io/norayr-m/the-work/) (§5 DagDB).
