# Three months — what landed

> *Calibration: every line below maps to a label in the project's calibration baseline (verified / spec / overclaim risk). Numbers from one M5 Max laptop. Amateur engineering project; no competitive claims; errors likely. Engine source is the source of truth; if anything below contradicts the code, the code wins.*

---

**One M5 Max laptop. Three months. Three things landed end-to-end.**

## 1 · Savanna Engine — ultra-scale spatial lattice on Apple Silicon

100 billion cells over 9 hours on one M5 Max, 15.8 GCUPS sustained at 100 B cells, 27.1 GCUPS peak at 16 M cells, 500 GB state file at the M5 thermal ceiling. **VERIFIED** as an existence proof for what consumer hardware can actually do under careful dispatch + Morton-Z-curve memory layout (2.11× over row-major at 10⁹ cells) + 7-coloring parallel-safe scheduling.

## 2 · DagDB engine — Boolean-circuit-as-database

A graph database where every node holds a 64-bit truth table (a LUT6 — the same primitive at the heart of an FPGA), wired into a ranked acyclic graph evaluated in parallel on the GPU each tick.

**BACK_EDGE primitive** (synchronous-circuit register pattern) verified by AC-3 constraint-propagation round-trip against a Python reference: per-tick equality across 21 register nodes, converges in 2 synchronous ticks. Snapshot v4 with WAL replay, multi-version reads, atomic save discipline; bitwise LUT composition at runtime; honey-on-DagDB lossless round-trip probe. **VERIFIED.**

## 3 · Bio digital twin substrate

Graph-CA-on-topology framework that takes the Savanna throughput and the DagDB substrate and targets tissue-scale biological models. Hepatocyte 10⁷ Pass 2 spatial-adjacency schema designed and cross-checked. Integration path with allosteric-pathway protein work in active development.

**MIXED** — the substrate is verified at the throughput tier; specific tissue twins (liver, brain cortical column) are spec, not built.

## 4 · Calibration discipline as the fourth beat

Underneath the three engineering landings: a **discipline of labelling claims**. Every artefact in this presentation maps to one of three labels: **verified** (compiled, tested, measured), **spec** (designed, not built), or **overclaim risk** (something a casual reader might infer that isn't actually true). The calibration anchor names specific overclaim risks for this project — for example, *"DagDB is a thinking engine"* is overclaim (it's a fast specialised substrate, not a general reasoner); *"the Tokyo CA produces a slime-mold network"* is overclaim (it produces a Voronoi tessellation; the substrate has no fluid dynamics).

The honest split is the deliverable. The numbers are real; the limits are named.

---

## What this Tier 1 is for

Anyone who has not seen the work before should walk away from these four beats with: (a) what was built, (b) at what scale, (c) what's real vs spec, and (d) the labelling discipline that carries through the rest of the work.

## What audience pushback is wanted on

Honest pushback on claim calibration. HPC specialists see more of this work than we do; if any label above is too generous in either direction, we want the redirect. Pointers to prior art are also welcome — the "novel combination, prior-art ingredients" framing only works if we have the ingredients named accurately.

---

**Audio narration:** [hear this chapter on the deck](https://norayr-m.github.io/norayr-m/the-work/) (Tier 1 chapter 1.1).

**Source repos:** [Savanna](https://github.com/norayr-m/savanna-engine) · [DagDB](https://github.com/norayr-m/dagdb-engine) · [drt-generator](https://github.com/norayr-m/drt-generator) · [drt-scanner](https://github.com/norayr-m/drt-scanner) · [drt-cell-simulator](https://github.com/norayr-m/drt-cell-simulator) · [isomorphic-walk](https://github.com/norayr-m/isomorphic-walk).
