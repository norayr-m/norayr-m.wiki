# §9 Theoretical Math — open directions

> *Calibration: this page reports **open directions**, not finished results. The substrate engineering above leans on regularity properties of the underlying space; CVPDE-class results (Almgren-monotonicity-style) are foundation lemmas that have to hold for the substrate to behave the way the engineering claims. Whether sharper bounds or generalizations are provable is open.*

---

## Foundation lemmas the substrate uses

The simulation engines run on assumptions about the underlying lattice and its regularity properties. Three classes of foundation result that load-bear the work:

### 1 · Almgren-monotonicity-style results

CVPDE-class regularity for free-boundary problems. The substrate-level argument that distance-2 chromatic separation on the hex lattice generalizes cleanly to non-uniform grids depends on monotonicity-class controls.

### 2 · Distance-2 chromatic number bounds

Molloy-Salavatipour 2005 establishes the distance-2 chromatic number for the squared planar graph. The hexagonal-lattice instance gives 7. **Open: sharper bounds under non-uniform-distance constraints.**

### 3 · Substrate-level regularity

Whether the engine's parallel-safety guarantees extend to:
- Non-uniform grids (cells of varying size)
- Generalizations beyond hexagonal lattices (e.g., 3D lattices, dynamic graphs)
- Topology-changing graphs (graph rewriting at runtime)

These are the open directions. Engineering claims on the substrate currently hold for the static-uniform-hex-lattice case.

## Open directions of interest (NOT finished work)

The substrate brings within reach mathematical questions that previously required significant compute resources:

### Free boundary problems on graphs

Tangential touch between free and fixed boundaries. KTH thesis lineage (2003). Almost monotonicity formulas for elliptic and parabolic operators with variable coefficients (Petrosyan + Matevosyan, CPAM 2011). Two-phase semilinear free boundary problem with degenerate phase (Petrosyan + Matevosyan, Calc. Var. PDE 2011).

The substrate's GPU-parallel evaluation of cell-resolution graph rules is a candidate platform for numerical exploration of these classes at scales previously impractical on consumer hardware.

### Distributed reconstruction and Arakelian approximation

Formalizing how incomplete observers collectively reconstruct representations exceeding the original. Rooted in Arakelian approximation theory (tangential approximation, Arakelian sets). Applications to bio-digital twins, multi-agent systems, and information theory.

### Graph Turing computation

Turing machines on graph topologies. Multi-agent computation where each node executes local transitions and distributed reconstruction emerges from the interaction. DRT as a computational substrate.

## What's not claimed

These are **directions of interest**, not finished theorems. The substrate is a tool that brings these questions within practical reach. Whether the substrate actually answers them, and what the answers are, is **open work** — not a deliverable of the current substrate.

The honest framing: **substrate verified at the engineering tier, theoretical questions named, open work named as open.**

## Reference works

- [Google Scholar — Norayr Matevosyan](https://scholar.google.com/citations?user=qV1NHwkAAAAJ)
- [Math Genealogy — Norayr Matevosyan](https://www.mathgenealogy.org/id.php?id=83126)

---

**Audio narration:** [hear this chapter on the deck](https://norayr-m.github.io/norayr-m/the-work/) (§9 Theoretical math).
