# Hepatocyte Pass 2 — tissue-scale graph substrate (SPEC)

> *Calibration: this page reports a SPEC, not a built artefact. The underlying graph engine is verified at the 10⁹ node tier; the hepatocyte-specific deployment described below is queued, not yet built. The schema was cross-checked with the engine sibling on 2026-04-29.*

---

## What

A liver-tissue graph substrate at cell resolution. Each hepatocyte is a node; spatial-adjacency edges encode local neighbour structure within the lobule plate-and-sinusoid arrangement; rank ordering encodes the periportal-to-pericentral zonation gradient (HepaticZonationPolicy, 16 zonation ranks).

**Key dimensions:**
- 10⁷ nodes (Pass 2 schema target — full liver)
- 10⁶ per liver lobule (single functional unit)
- ~16 zonation ranks (portal triad to central vein)
- Three zone classes:
  - **Zone 1 (periportal)** — gluconeogenesis, oxygen-rich
  - **Zone 2 (midzonal)** — transition
  - **Zone 3 (pericentral)** — drug metabolism, oxygen-poor; CYP-450 hotspot

Blood flow direction = rank monotone (portal → central). Dimensional zonation drives biological function.

## Why

Three concrete biological-question targets that demand cell-resolution graph representation:

1. **Damage-cascade modelling.** Acetaminophen and similar zone-3-selective hepatotoxins propagate damage along the periportal-to-pericentral gradient. Predicting which cells die first, which recover, where regeneration originates, requires graph-resolution simulation.
2. **Drug-distribution modelling.** Cell-resolution profile of how a compound's concentration shapes region-specific response over time across the lobule.
3. **Allosteric-pathway integration.** Coupling tissue-scale graph simulation with allosteric protein-pathway prediction (the isomorphic-walk lane), so a cell's surface signalling state can be linked to single-protein conformational dynamics within the same model.

These are real biological questions with real clinical relevance. Whether the substrate proposed here actually answers them depends on validation work that is **not** part of the substrate's claims.

## Substrate guarantees (verified)

The substrate claim relies on engine-verified primitives:

- **Throughput at scale.** Savanna lineage (predecessor engine, same hardware) ran 100 billion cells in 9 hours on one M5 Max — 10⁷ hepatocyte simulation comfortably contains in raw cell count.
- **DagDB engine.** Boolean-circuit-as-database with BACK_EDGE primitive verified via AC-3 round-trip.
- **Apple Silicon UMA.** Zero-copy unified memory removes the GPU/CPU buffer boundary.

## Pass 2 schema status

| Component | State |
|---|---|
| HepaticZonationPolicy (16-rank ordering) | **DESIGNED** |
| Spatial-adjacency layer (plate-and-sinusoid pattern) | **DESIGNED** |
| Per-cell LUT6 metabolic rule | **DESIGNED** |
| Inter-zone edge stratification | **DESIGNED** |
| Damage-cascade kernel | **NOT BUILT** |
| Drug-concentration field | **NOT BUILT** |
| Validation against measured biology | **NOT IN SCOPE** |

The honest framing: **substrate verified, schema designed, biological validation pending**.

## What's not claimed

- Not "we have a working liver digital twin." We have a substrate capable of carrying a 10⁷-node tissue graph at high throughput, and a designed schema for one. Those are different things.
- Not "this replaces wet-lab biology." Validation against measured biological outcomes is the gating step before any clinical or biomedical inference.

---

**Audio narration:** [hear this chapter on the deck](https://norayr-m.github.io/norayr-m/the-work/) (Substrate chapter S.1).

**Source:** [DagDB engine](https://github.com/norayr-m/dagdb-engine) · [drt-cell-simulator](https://github.com/norayr-m/drt-cell-simulator)
