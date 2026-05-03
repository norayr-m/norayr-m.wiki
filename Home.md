# Welcome

This wiki is the **canonical public record of the work** — text-based, search-friendly, maintained as new artefacts land. Every entry passes Pub's eight-category positioning + secrets + disclaimer screen before it appears here. Calibration discipline applies throughout: every numeric claim labelled verified, spec, or overclaim-risk.

Companion: the **[interactive deck](https://norayr-m.github.io/norayr-m/the-work/)** has the same content with chaptered audio narration, visualizations, and audio-slide sync (palette switcher in the masthead — Dark / Cream / Petrol / Warm).

---

## What this is, in one paragraph

DagDB is a graph database where every node holds a 64-bit truth table — a programmable Boolean function with up to six inputs (a LUT6, the same primitive that lives at the heart of an FPGA). Nodes are wired into a ranked acyclic graph; the engine evaluates the whole graph in parallel on the GPU each tick. Snapshots, write-ahead log, and multi-version reads make it durable like a real database. Bounded fan-in (6) and the rank invariant (`rank(src) > rank(dst)`) keep the graph and its evaluation tractable. One machine — currently a Mac. Game-of-Life-class workloads have shipped at one million nodes; the path past one hundred billion is spec'd via tile streaming; the engineering goal is one trillion nodes.

---

> This is an amateur engineering project. We are not HPC professionals and make no competitive claims. Numbers speak; ego doesn't. Errors are likely.

---

## The tree

- **Tier 1 — Where we are**
  - [Three-months narrative](Three-Months-Narrative)
  - [The hive itself](The-Hive-Itself)
  - [Bio digital twin — the goal](Bio-Digital-Twin-Goal)
- **Substrate measurements**
  - [Hepatocyte Pass 2 spec](Hepatocyte-Pass-2-Spec)
  - [UMA performance](UMA-Performance)
  - [Tokyo CA — Voronoi reading](Tokyo-CA-Voronoi)
- **Directions**
  - [Savanna Engine](Savanna-Engine) — §4
  - [DagDB Engine](DagDB-Engine) — §5
  - [Proteins / Isomorphic Walk](Proteins-Isomorphic-Walk) — §6
  - [Applied math — citations and lineage](Applied-Math) — §7
  - [Architecture details](Architecture-Details) — §8
  - [Theoretical math — open directions](Theoretical-Math) — §9
- [Inventory walk](Inventory)
- [Q&A](Q-and-A)
- **[Presentations](Presentations)** — progress record, snapshots over time

---

## How to engage

- **Watch the deck** — interactive, chaptered, 20 audio chapters, 13 inline visualizations, single self-contained HTML.
- **Read the wiki** — same content shape, no audio, easier to skim and link.
- **Visit the [main profile](https://github.com/norayr-m)** — broader project list, including this work plus other live demonstrations.

---

## License

The deck and its source artefacts are GPLv3, inheriting from the [parent profile repo](https://github.com/norayr-m/norayr-m).
