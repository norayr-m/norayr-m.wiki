# UMA performance — DagDB on Apple unified memory

> *Calibration: numbers in this page come from the verified tier — measured on M5 Max (128 GB unified memory), 10-run validated, <1 % standard deviation. Existence proof for the scale path inherited from the Savanna predecessor (100 B cells over 9 hours, same hardware).*

---

## What unified memory buys

DagDB runs on Apple Metal GPU compute with the entire graph state **resident in unified memory** — a single physical RAM addressed by both CPU and GPU with **zero copy across the boundary**. Three direct consequences:

1. **State reads from kernels and CPU code are the same memory access.** No `cudaMemcpy`, no DMA-in / DMA-out, no double-buffering. The 23 MB of per-cell state at 1 M nodes lives in one place.
2. **Dispatch overhead is the bottleneck, not bandwidth.** At 1 M nodes the per-tick wall is ~2 ms with 13 kernel dispatches. Reducing dispatch count (fusing kernels) is more impactful than optimizing memory access patterns.
3. **CPU-side latch can read/write GPU buffers directly.** The `BACK_EDGE` two-phase snapshot/commit runs on the CPU at sub-ms per pass for 1 M back-edges. Deferred GPU-side latch kernel is on the shelf.

Comparison:

| Architecture | Boundary | Per-query copies |
|---|---|---|
| NVIDIA (PG-Strom) | CPU RAM ↔ PCIe ↔ GPU VRAM | 2 copies |
| Apple Silicon (DagDB) | CPU + GPU = same physical RAM, mmap = pointer | 0 copies |

Caveat: M5 Max specifically. Smaller M-series chips have less unified memory and thermal headroom; the scaling table below is for M5 Max only.

## Numbers (verified at 1 M nodes on M5 Max)

| Quantity | Value | Notes |
|---|---:|---|
| Grid | 1 048 576 nodes (1024 × 1024 hex) | |
| State per node | ~23 B/node | 5 channels + 4 scent fields |
| Per-tick compute | **~2 ms** | 13 kernel dispatches |
| Throughput | **~500 k ticks/s** GPU only | excludes display, recorder |
| Dispatch overhead | 5 % GPU utilization | rest waiting on vsync / CPU |
| Memory bandwidth | 29 GB/s | observed during tick |
| 10-run σ | < 1 % | reproducible |

## Scaling path (existence proof inherited from Savanna)

DagDB shares dispatch + Morton + 7-coloring + halo file format with the predecessor Savanna engine. Savanna ran:

| Grid | Wall time | Throughput | State |
|---|---|---|---|
| 1 M cells | sub-second | 1 600 tps | 23 MB |
| 16 M cells | ~13 sec | 77 tps | 367 MB |
| 100 B cells | 9 hours | ~3 tps* | 500 GB |

*100 B run hit M5 thermal ceiling; 9-hour wall reflects sustained throttled state, not headroom.

This is **existence-proof for the substrate's scale path**. DagDB ran the same machinery; the per-cell state happens to be Boolean LUT6 + ranked DAG metadata instead of Savanna's fluid + scent + entity tables.

## What's spec, not built

- **Tile streaming** for 10¹¹ nodes on one M5 Max: page tiles to/from NVMe, two tiles resident at once, 24-bit-tile + 40-bit-local global IDs. 632-line spec. Steps 1-2 + 4 shipped (TileHalo, GlobalNodeID, TiledGraphRouter scaffold). Steps 5-7 (live tile load, NVMe streaming, cross-tile BFS) pending.
- **Engineering goal: 10¹² nodes** on one M5 Max via tile streaming.
- **Deferred GPU latch kernel** for `BACK_EDGE`.

## What's overclaim risk

The numbers above are real, on real hardware, with real load. Three things to flag:

1. **Apple-specific.** UMA is not a generic GPU property — Nvidia and AMD discrete GPUs have device memory and PCIe transfer costs. The 5 % GPU utilization figure depends on UMA, not on smart engineering.
2. **One machine, one model.** Numbers come from one M5 Max laptop. Not a controlled benchmark, not peer-reviewed.
3. **Throughput vs. workload.** Per-tick compute is workload-dependent. 2 ms is for 1 M Boolean LUT6 with light state.

---

**Audio narration:** [hear this chapter on the deck](https://norayr-m.github.io/norayr-m/the-work/) (Substrate chapter S.2).

**Source repos:** [DagDB engine](https://github.com/norayr-m/dagdb-engine) · [Savanna engine](https://github.com/norayr-m/savanna-engine)
