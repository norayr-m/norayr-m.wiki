# Tokyo CA — wave-collision Voronoi (VERIFIED)

> *Calibration: this page reports a VERIFIED build. The 200×200 Tokyo Greenberg-Hastings cellular automaton runs end-to-end on the DagDB substrate; convergence + dashboard + per-tick recording all measurable on current main. Honest framing guard: this is **NOT** a slime-mold network — that's an explicit overclaim flagged in the calibration anchor. The result is a Voronoi tessellation between food sources, produced by wave-front collision.*

---

## What

A 200×200 hex-grid cellular automaton, **encoded as a ranked DagDB DAG** with the Greenberg-Hastings 3-state excitable rule:

- **Resting → Excited** when any neighbour is excited
- **Excited → Refractory** after one tick
- **Refractory → Resting** after one tick

Food cells (36 Tokyo-region city positions) re-trigger excitation periodically, producing radial wave fronts. Wave-front *collisions* between adjacent food cells trace out the Voronoi tessellation boundary — the locus of cells equidistant (in hop count) from two food sources.

Per cell on the substrate:
- 11 logical nodes per cell × 40 000 cells ≈ **440 000 DagDB nodes** total
- 3 phase-bit register nodes per cell, latched by `BACK_EDGE`
- 8 combinational LUT6 nodes per cell for neighbour excitation, in-range detection, next-state logic
- All evaluations rank-stratified for parallel-safe dispatch

Convergence to the steady-state Voronoi pattern at **~tick 160**.

## Why this is on the deck

Three substrate properties this demo proves visibly:

1. **`BACK_EDGE` works at scale.** 440 K nodes with 3 register nodes per cell, all latching cleanly tick after tick. The synchronous-circuit register pattern is the load-bearing primitive that makes recurrent dynamics on a 6-bounded DAG possible.
2. **Morton + 7-coloring keeps it parallel-safe.** Every cell updates in lock-step with no race; the 7-coloring guarantees distance-2 independence on the hex lattice (Molloy & Salavatipour 2005).
3. **The substrate runs a recurrent computation as a database operation.** Snapshot, replay, MVCC query against any tick — all with the existing engine API. Not a special-purpose simulator bolted on the side.

## Why this is NOT slime mold (load-bearing framing)

Three things to say up front:

1. **Not a Tero / Physarum slime-mold network.** Slime mold uses continuous fluid dynamics — cytoplasmic streaming, real-valued pressure fields, conductance reinforcement via flux. DagDB is Boolean LUT6 by design, no fluid dynamics. What you see is wave-front collision producing Voronoi, not biological transport-network optimisation.
2. **Not Tero 2010.** Tero's algorithm uses Kirchhoff pressure solves on a graph with adaptive conductance. It's a separate algorithm with a Metal-side sister demo (mold_walk), running on a different substrate.
3. **Not new computer science.** Greenberg-Hastings excitable CA is from 1978. The engineering contribution is having it run as a ranked LUT6 DAG with `BACK_EDGE` register latching, on a GPU substrate with WAL + multi-version reads — same ingredients as a real-time database, applied to a CA workload.

## Numbers (verified on current main, 2026-05-01)

| Quantity | Value | Source |
|---|---:|---|
| Grid | 200 × 200 hex cells | terrain spec |
| Land cells | 28 038 | inert mask filtered |
| Inert cells | 11 962 | water + Pacific + mountains |
| DagDB nodes | ~440 000 | 11 nodes/cell × 40 000 cells |
| `BACK_EDGE`s | ~120 000 | 3 register nodes × 40 000 cells |
| Per-tick wall | **~24 ms** on M5 Max | with full per-tick dashboard recording; pure compute is faster |
| Convergence | **160 ticks** ✓ | `swift test TokyoCATests/testTokyoSolve200x200` re-run 2026-05-01 |
| Total wall | 4.6 s for 190 ticks | live demo runs in real time |
| 7-color groups | 7 | hex lattice distance-2 chromatic number (Molloy & Salavatipour 2005) |

## Visual asset

**Primary:** [`assets/tokyo_ca_voronoi_t160.png`](https://norayr-m.github.io/norayr-m/the-work/assets/tokyo_ca_voronoi_t160.png) (200 × 200 → 600 × 600 upscaled, NEAREST). Yellow-orange checkerboard texture is the oscillating excitable medium; bright yellow ridges across the field are wave-front collision lines = Voronoi edges between food cells. Central diamond pattern = waves converging from the Tokyo cluster. Dark-blue regions are inert mask (Pacific, Tokyo Bay, mountains).

## References

- **Greenberg, J.M. and Hastings, S.P.** (1978). "Spatial patterns for discrete models of diffusion in excitable media." *SIAM J. Appl. Math.* 34(3), 515-523. — origin of the 3-state excitable CA rule.
- **Tolmachev, D. and Adamatzky, A.** (1996). "Chemical processor for computation of Voronoi diagram." *Adv. Mater. Optics Electron.* 6(4), 191-196. — direct precedent for what Tokyo demo shows.
- **Adamatzky, A.** (2010). *Game of Life Cellular Automata.* Springer. Chapter 17 on maze-solving / Voronoi-computing CA. Tokyo CA is in this lineage, NOT Tero 2010.
- **Murray, J.D.** (2003). *Mathematical Biology II.* Springer, 3rd ed. Chs. 1, 8-10. — accessible textbook treatment of excitable media.
- **Molloy, M. and Salavatipour, M.R.** (2005). "A bound on the chromatic number of the square of a planar graph." *J. Combin. Theory B* 94(2), 189-213. — distance-2 chromatic number 7 of the squared hex lattice.

## What's overclaim risk

> *"Tokyo CA runs slime mold on the substrate"* — wrong. Substrate has no fluid dynamics. Engine source explicitly says "No scent diffusion. No fluid dynamics." What the demo actually shows is a Greenberg-Hastings excitable cellular automaton producing a Voronoi tessellation between food sources, NOT a slime-mold network.

---

**Audio narration:** [hear this chapter on the deck](https://norayr-m.github.io/norayr-m/the-work/) (Substrate chapter S.3).

**Source:** [DagDB engine](https://github.com/norayr-m/dagdb-engine) · Tokyo CA test: `dagdb/Tests/DagDBTests/TokyoCATests.swift`
