# §6 Proteins — Isomorphic Walk

> *Calibration: VERIFIED at the substrate tier. BFS primitive measured. Allosteric pathway recovery **ESTABLISHED** under pre-registered protocol with Gemini 2.5 DeepThink as neutral arbiter. One algorithmic variant **REJECTED** under the same protocol — locked criteria respected, no retroactive cohort manipulation. The honest split is the deliverable.*

---

## What

A method for predicting **allosteric pathways** in proteins from a single static structure. The method treats residues as nodes in a graph and 3D contacts as edges, then runs fast graph algorithms — breadth-first search and sparse spectral methods — to identify the corridor of residues that mediates signal between two designated functional sites.

Implemented as a Swift CSR breadth-first-search primitive on Apple Silicon, exposed to Python via `ctypes` for analysis pipelines. Substrate, not folding prediction. AlphaFold gives you the structure; this operates on it.

## Why

Allostery is one of the central mechanisms of biological regulation — GPCRs that account for roughly a third of clinically relevant drug targets, ATP-driven motors, kinase signaling cascades, hemoglobin's cooperative binding. Identifying which residues actually carry the signal between two functional sites is hard because the residues that *physically* lie between them are usually a much larger set than the residues that *biologically* matter.

Standard tools fall into two categories. **Molecular dynamics** simulates atom-by-atom under realistic physics — gold standard, but a microsecond on a million-atom system takes days on a GPU cluster. **Elastic Network Models** (GNM, ANM) treat residue contacts as springs and solve a matrix eigenvalue problem — cheap but O(V²) memory and O(V³) time; the dense Kirchhoff matrix doesn't fit at viral-capsid scale. This work explores a third path: **discrete graph algorithms, O(V + E) sparse, that run on a laptop.**

## Verified — real today, measured, has tests

### Asymptotic scaling on HIV-1 capsid

On the 313,236-atom HIV-1 capsid (PDB 3J3Q):
- Swift BFS finishes a full traversal in **6 milliseconds** on M5 Max
- Sweeps **4.27 M contact edges**
- Sustained throughput **~250 million traversed edges per second** (4 ns per edge)

ProDy GNM cannot run on this system: dense Kirchhoff requires 313,236² × 8 B ≈ 784 GB of memory. **This is a memory-exclusion claim, not a wall-clock comparison** — the two tools answer different questions; the comparison only tells you which question is feasible at a given scale.

### Allosteric pathway recovery — ESTABLISHED under pre-registered protocol

On a cohort of 10 well-studied allosteric systems (IGPS, PTP1B, β₂-AR, Hsp70, PKA, GlmS, ATCase, tryptophan synthase, PFK, Abl), a BFS suboptimal-tube on an 8 Å Cα contact graph identifies published allosteric-pathway residues better than a Euclidean-cylinder baseline in **6 of 7** evaluated systems.

3 systems were pipeline failures (seed-residue parsing) and were dropped without substitution per the locked protocol — no retroactive cohort manipulation.

- **Median ΔF1 = +0.0707**
- **Pre-registered acceptance gate**: ΔF1 ≥ +0.05 AND ≥ 70% wins. Both cleared.

Ground-truth residue lists from primary literature (Rivalta 2012 / Wiesmann 2004 / Venkatakrishnan 2013 / Zhuravleva 2012 / Taylor 2012 / Lipscomb 2008 / Schirmer & Evans 1990 / Azam 2008).

## REJECTED honestly under the same protocol

**Spectral snap walk against a forced target — REJECTED.** A pre-registered hypothesis tested whether a discrete walk along the Fiedler eigenvector λ₂ of the contact-graph Laplacian could predict per-residue mobility (H₁a) and a whole-system structural-similarity score (H₁b). Both gates missed:

- H₁a observed median ρ = +0.146 vs the +0.35 ESTABLISH floor
- H₁b observed ρ = −0.358 vs the +0.65 ESTABLISH floor

Per the pre-committed null clause: **no retry with adjusted parameters, no parameter sweeps, no cohort splits to rescue.** The result is reported as the locked criteria say it is. The arbiter's post-verdict diagnostic called the algorithm a *rigid-body hinge detector* — the Fiedler vector cleanly identifies the axis between two graph-disjoint subdomains, but rigid-body rotation has near-zero internal Cα displacement, so the per-residue correlation vanishes exactly where the algorithm has nothing to say.

## Pilots — declared not counted, closed

- **Fiedler zero-crossing**: standalone 3/9 wins, intersection variant 4/9 wins. Not worth formal pre-registration.
- **λ₃ multi-mode spectral subspace**: median ΔF1 ≈ −0.17 across three formulations. v₃ adds noise faster than signal. Closed without consuming a formal pre-registration round.

## Engine class

Swift package: `BFSLib` (C-callable dylib) + `KowalskiCrush` (CLI) + `KowalskiCrushGPU` (Metal compute, with measured-13×-slower-than-CPU caveat documented in source for single-source BFS at biomolecule scale; would win for multi-source dispatch or graphs ≥ 10⁶ nodes). Python ctypes wrapper, zero-copy via Apple Silicon unified memory.

---

**Audio narration:** [hear this chapter on the deck](https://norayr-m.github.io/norayr-m/the-work/) (§6 Proteins).

**Source repos:** [Isomorphic Walk](https://github.com/norayr-m/isomorphic-walk)
