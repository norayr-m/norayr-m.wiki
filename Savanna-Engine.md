# §4 Savanna Engine — existence proof for the scale path

> *Calibration: this page reports a VERIFIED build. The flagship benchmark — **14.4 GCUPS at 1 billion hex cells, 522 ms/tick on M5 Max, 10-run published with 95 % confidence interval** — is the standalone-citable headline. Other measurement contexts (sustained at 100 B, peak burst at 16 M) are listed below with their own qualifications. Honest framing guard: Savanna's FLUID kernels (scent, density, predator-prey, peristaltic streaming) are intentionally NOT in DagDB. Conflating the two is overclaim risk.*

---

## What

A predator-prey-grass spatial-lattice simulator on Apple Metal GPU, running discrete biology on a hex grid as a *test workload for the underlying spatial-compute machinery*. The biology is the load — the engine is what's being measured.

Three engineering primitives load-bearing the throughput:

- **Hex 7-coloring** for lock-free parallelism. Distance-2 chromatic number of the squared hex lattice is 7 (Molloy & Salavatipour 2005). The engine uses the formula `(col + row + 4·(col & 1)) mod 7`. Same-coloured cells share no neighbour, so each colour group dispatches in full GPU parallelism with no atomics.
- **Morton Z-curve memory layout** — 2.11× speed-up at 1 billion cells over row-major, pure L2-cache-locality win on UMA hardware.
- **Lock-free chromatic dispatch** — 13 kernel dispatches per tick, state lives in unified memory, zero CPU↔GPU copy.

Same machinery DagDB inherits (HexGrid, Carlos Delta encoder, halo file format). Different per-cell state: Savanna stores fluid + scent + entity tables; DagDB stores Boolean LUT6 + ranked DAG metadata.

## Why on the deck

**Existence proof for the trillion-cell scale path.** The verified 100 B / 9 h Savanna run on one M5 Max laptop is the highest scale the substrate machinery has actually shipped. DagDB's tile-streaming spec for 10¹¹ nodes targets the same hardware envelope. Without Savanna's existence proof, DagDB's trillion-cell goal is just a target. With it, the engineering question reduces to "can we tile the LUT6 / BACK_EDGE state across NVMe at the same machinery's throughput envelope?" — a tractable engineering question rather than a feasibility one.

## Numbers (verified, M5 Max, 10-run validated)

### Headline benchmark

> **14.4 GCUPS at 1 billion hex cells, 522 ms/tick on M5 Max, 10-run published, 95 % confidence interval.**

This is the citable single-attribution number for the engine. Frontier-class HPC numbers from a few years ago were typically reported on dedicated supercomputer hardware at smaller cell counts; we hit this on consumer hardware at one billion cells.

### Full scaling table

| Grid | Throughput | Wall | State | Real-time? |
|---|---:|---|---:|:---:|
| 1 M cells | 1 634 tps | sub-second | 23 MB | ✓ |
| 16 M cells | 77 tps | ~13 s | 367 MB | ✓ |
| 64 M cells | 19 tps | ~52 s | 1.5 GB | ✓ |
| **1 B cells** | **1.2 tps** (522 ms/tick, **14.4 GCUPS**) | **~14 min** | 23 GB | ✓ |
| 100 B cells | ~3 tps* | 9 hours | 500 GB | (thermal-throttled) |

*100 B run hit M5 thermal ceiling; 9-hour wall reflects sustained throttled state, not headroom. **15.8 GCUPS sustained** measured during this run — a different counting context (long thermal-throttled vs the 1 B 10-run published benchmark).

A separate **27.1 GCUPS peak burst at 16 M cells** has been measured (working set fits in L2 cache), but this is a different counting context again. For single-attribution honest citation, the 14.4 GCUPS / 1 B / 522 ms / 10-run number is the cleanest.

## Mechanism stack

How the work happens, layer by layer:

1. **UVM zero-copy.** Apple unified memory means CPU and GPU address the same physical RAM — no `cudaMemcpy`, no DMA, no PCIe round-trip. State lives in one place.
2. **Morton Z-curve ordering.** Cells laid out so that spatially-close cells are bytewise-close. 2.11× speed-up over row-major at 10⁹ cells.
3. **7-coloring distance-2 scheduling.** Hex grid coloured with 7 classes; cells of the same class never share a neighbour. Each tick fires the 7 classes sequentially — within a class, all cells fire in full GPU parallelism with no atomics.
4. **6-bounded LUT6 truth tables.** (DagDB's contribution; Savanna's per-cell state is fluid+entity, not LUT6.)
5. **Metal GPU dispatch.** 13 kernel dispatches per tick; dispatch overhead is the bottleneck at small cell counts.

## What's spec, not built

- **Trillion-cell engineering goal** — extending past 100 B requires tile streaming (NVMe paging). DagDB's spec for this exists at the same hardware envelope; not yet built.
- **Multi-machine federation** — single-laptop story only.

## What's overclaim risk

- *"DagDB inherits Savanna's physics engine"* — partial. Lineage is real for dispatch + Morton + 7-coloring + halo file format. The fluid / scent / density kernels were intentionally dropped. Conflating the two is the overclaim.
- *"Savanna runs predator-prey biology faithfully"* — wrong shape. The biology is a test workload for the engine, not a validated biological model. The numbers report engine throughput, not biological realism.

## Source repos and detailed material

- **Repo:** [github.com/norayr-m/savanna-engine](https://github.com/norayr-m/savanna-engine)
- **White paper:** [savanna-engine whitepaper](https://norayr-m.github.io/savanna-engine/whitepaper.html)
- **YouTube — 100 B test:** [youtu.be/6QiU7kUD3Os](https://youtu.be/6QiU7kUD3Os)
- **About:** [savanna-engine about](https://norayr-m.github.io/savanna-engine/about.html)
- **Morton charts:** [savanna-engine morton charts](https://norayr-m.github.io/savanna-engine/morton_charts.html)

---

**Audio narration:** [hear this chapter on the deck](https://norayr-m.github.io/norayr-m/the-work/) (§4 Savanna).
