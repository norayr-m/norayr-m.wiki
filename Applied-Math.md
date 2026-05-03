# §7 Applied Math — citations and lineage

> *Calibration: foundation results from published literature, used as substrate primitives. Each citation is named with its source; the engineering claim is "we use this result" not "we proved it."*

---

## Two foundation results that load-bear the substrate

### Morton Z-curve memory layout

A space-filling curve discovered by **G. M. Morton (1966)**, "A computer Oriented Geodetic Data Base; and a New Technique in File Sequencing." Cells laid out so that spatially-close cells are bytewise-close in memory.

**Verified speed-up:** **2.11× over row-major at 1 billion cells** on M5 Max (Savanna engine measurement). Pure L2-cache-locality win on UMA hardware.

The Z-pattern interleaves bits from x and y coordinates, producing a recursive subdivision pattern. At any zoom level, neighbouring cells in 2D space stay proximate in 1D memory. Cache miss rate drops; throughput rises. Classical, well-established.

### Distance-2 chromatic number on hexagonal grid = 7

**Molloy & Salavatipour (2005)**, "A bound on the chromatic number of the square of a planar graph," *J. Combin. Theory B* 94(2), 189-213.

The square of a graph G connects two vertices if they are at distance ≤ 2 in G. On the hexagonal lattice, the chromatic number of this squared graph is **exactly 7** — i.e., 7 colours suffice to colour all cells such that no two cells of the same colour are within 2 hops of each other.

**Engine source uses the formula:** `(col + row + 4·(col & 1)) mod 7`

Why 7 colours matter for the substrate: same-coloured cells share no neighbour at distance ≤ 2. So when the engine fires all cells of one colour-class in parallel on the GPU, no two firing cells touch each other's neighbours. **Lock-free parallelism with no atomics, no race conditions.** Each tick = 7 phases sequential, within each phase all same-colour cells fire in full GPU parallelism.

This is the load-bearing primitive that lets the substrate hit GCUPS-class throughput on commodity hardware.

## How they combine

Morton ordering puts spatially-close cells in cache. 7-coloring lets all cells of one colour fire simultaneously without conflicts. Together: the GPU evaluates billions of cells per second on a laptop because the memory system isn't fighting and the parallel-safety is structural.

## Where each is verified in the engine

- **Morton:** `Savanna_Engine/morton.swift`, charts at [savanna-engine morton charts](https://norayr-m.github.io/savanna-engine/morton_charts.html)
- **7-coloring:** `Savanna_Engine/HexGrid.swift` lines 5/81/237 (formula + `verify7Coloring` validator)

## What's not claimed

- We did not invent either result. Morton 1966; Molloy-Salavatipour 2005. Both classical.
- We use them as substrate primitives. The engineering contribution is the *combination* applied to consumer GPU hardware with unified memory.

---

**Audio narration:** [hear this chapter on the deck](https://norayr-m.github.io/norayr-m/the-work/) (§7 Applied math).

**Source repos:** [Savanna Morton charts](https://norayr-m.github.io/savanna-engine/morton_charts.html) · [7-coloring explained](https://norayr-m.github.io/savanna-engine/7color_explained.html)
