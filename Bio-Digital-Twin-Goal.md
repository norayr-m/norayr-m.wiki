# Bio digital twin — the engineering goal

> *Calibration: substrate-level throughput is **VERIFIED** at the indicated scales. Specific tissue twins (liver lobule, full liver, brain cortical column) are **SPEC** — designed, schemas drafted, not built. The framing here is "what we are building toward," with the verified-vs-spec split made explicit on every claim. Engine source remains source of truth.*

---

## What

A real-time digital twin of biological organs at single-cell or near-single-cell resolution, running on one consumer M5 Max laptop. The substrate is the graph-CA-on-topology framework underneath DagDB and Savanna: nodes are cells (or cell aggregates), edges are spatial-adjacency or signal-flow, ranks encode the directional gradient (blood-flow, signal-cascade, periportal-to-pericentral).

The deliverable, when complete, is the ability to:

- Load a digital tissue with its biological connectivity intact.
- Run cell-resolution simulations of damage cascade, drug-interaction, signal propagation, regeneration dynamics.
- Query the running simulation via SQL (Postgres view layer over the graph, **SPEC**) and via the structured-knowledge MCP surface.
- Persist state durably (snapshot v4 + WAL replay, **VERIFIED** at the substrate level).

## Why

Three classes of biological question that today's tools handle poorly at tissue scale:

1. **Damage-cascade modelling.** Acetaminophen and similar zone-3-selective hepatotoxins propagate damage downstream from initially exposed cells along the periportal-to-pericentral gradient. Predicting which cells die first, which recover, where regeneration originates, requires a graph representation of the tissue at cell resolution — not a continuum.
2. **Drug-distribution modelling at lobule scale.** Cell-resolution modelling of how a compound's concentration profile across the lobule produces region-specific response over time.
3. **Allosteric pathway integration.** Coupling tissue-scale graph simulation with allosteric protein-pathway prediction (the isomorphic-walk lane), so that a cell's surface signalling state can be linked to single-protein conformational dynamics within the same model.

These are real biological questions with real clinical relevance. Whether the substrate proposed here actually answers them depends on validation work that is **not** part of this work's claims; the substrate is one ingredient.

## How — substrate vs deployment

### Substrate (verified)

- **Throughput at scale.** The Savanna lineage (predecessor engine, same hardware, same dispatch + Morton + 7-coloring machinery that DagDB inherits) ran 100 billion cells in 9 hours on one M5 Max, hitting the M5 thermal ceiling and producing a 500 GB state file. This is the **existence proof** for what this hardware can actually carry.
- **DagDB engine.** Boolean-circuit-as-database with BACK_EDGE primitive (verified via AC-3 round-trip) gives the synchronous-circuit register pattern needed for any feedback-loop biology. Snapshot v4 + WAL + multi-version reads make it durable like a real database.
- **Apple Silicon UMA.** Unified memory architecture removes the GPU/CPU copy that dominates traditional discrete-GPU bio simulation — load a tissue once, evaluate on GPU, query from CPU, no copy.

### Tissue-specific deployments (spec)

| Tissue | Cell count | Status |
|---|---|---|
| Liver lobule (single functional unit) | 10⁶ hepatocytes | **SPEC** — schema designed (HepaticZonationPolicy, 16 zonation ranks); not built |
| Full liver | 10⁸ hepatocytes (~10⁷ for the Pass 2 schema) | **SPEC** — Pass 2 schema agreed with the protein-pathway lane; not built |
| Brain cortical column | 10⁵ neurons | **SPEC** — concept stage |

The substrate-level throughput is verified at the relevant order of magnitude (the Savanna 10¹¹-cell result comfortably contains a 10⁷ hepatocyte simulation in raw cell-count terms). What is *not* yet verified is that the substrate, configured with the specific HepaticZonationPolicy and the specific damage-cascade LUT logic, will reproduce biology faithfully. That is validation work, not substrate work, and it has not been done.

The honest framing: **substrate verified, biology validation pending**.

## What's not claimed

- Not "we have a working liver digital twin." We have a substrate capable of carrying a 10⁷-node tissue graph at high throughput, and a designed schema for one. Those are different things.
- Not "this replaces wet-lab biology." Validation against measured biological outcomes is the gating step before any clinical or biomedical inference, and that step is not in scope here.
- Not "this is the only path." Continuum PDE solvers, agent-based models in NetLogo or Repast, bespoke biology-specific frameworks all exist and have their own strengths. The graph-CA-on-topology approach is one path with specific advantages (cell-resolution at scale, queryability, durability) — it is not the only path.

---

**Audio narration:** [hear this chapter on the deck](https://norayr-m.github.io/norayr-m/the-work/) (Tier 1 chapter 1.3).

**Source repos:** substrate engines — [DagDB](https://github.com/norayr-m/dagdb-engine), [Savanna](https://github.com/norayr-m/savanna-engine); bio digital twin prototype — [drt-cell-simulator](https://github.com/norayr-m/drt-cell-simulator); allosteric protein lane — [isomorphic-walk](https://github.com/norayr-m/isomorphic-walk).
