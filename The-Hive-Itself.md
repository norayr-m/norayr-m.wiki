# The hive itself — development discipline

> *Calibration: this page describes a development discipline, not a library or an engine. The substrate is one human operator using multiple AI agents in parallel under tight per-agent specialisation and explicit calibration policy. What's claimed below is a way of working; what's claimed about output is governed by the project's calibration baseline.*

---

## What

A multi-agent development discipline running on one M5 Max laptop. Different specialised agents own different lanes — engine, math, gatekeeping, infrastructure, life-admin — coordinated through file-based asynchronous messages and a small set of structural conventions. The substrate is plain code (Swift, Python, Metal) and plain protocols (markdown, JSON, git, launchctl, Metal compute). The discipline is what keeps the output honest.

## Five structural pieces

### 1 · Per-agent git worktrees

Each specialised agent develops in a dedicated git worktree on a dedicated branch. No shared HEAD races; agents do not stomp each other's edits. A real engineering problem (a shared-HEAD race hit four times in two hours one evening before this convention was adopted) with a structural fix.

### 2 · Asynchronous file-based comms (drops)

Coordination between agents flows through markdown drops in a shared directory. Each drop has a fixed naming convention (`YYYY-MM-DD_<from>-to-<to>_<subject>_<AGENT>_v1.md`) and a single-recipient or list-of-recipients header. Receipts close loops; cross-references stay grep-able indefinitely.

### 3 · Calibration discipline

Every public-facing artefact maps each of its claims to one of three labels: **verified** (compiled, tested, measured), **spec** (designed, not built), or **overclaim risk** (something a casual reader might infer that isn't actually true). The labels are explicit on the artefact itself, not buried in a separate honesty-disclaimer page. A gatekeeping-role agent screens every public artefact against this discipline before it leaves the laptop.

### 4 · Retraction protocol

When a claim that previously shipped turns out to be wrong, the retraction is named on the relevant page — not silently rewritten. The canonical case is a norm-growth inequality from earlier work that was found to be tautological under closer inspection; that retraction is now the named precedent for how subsequent claims handle being shown to be wrong. The discipline is "retract loudly, in-place."

### 5 · Persistent-memory architecture per agent

Each agent maintains a local "honey" file of learned facts and a journal of session work. A common honey is shared across all agents. Memory is plain markdown; it survives session restarts and is grep-able by the operator. No magic.

## Why this matters for the substance

The throughput numbers in this work (Savanna 100 billion cells, DagDB BACK_EDGE/AC-3 verified, etc.) come from work organised under this discipline. The discipline is not load-bearing for the *results* — the engines are real, the tests pass, the numbers are measurable on independent hardware. The discipline is load-bearing for the *honesty* of the labels around the results: distinguishing what was actually measured from what was designed but not built, and calling out what a casual reader might over-infer.

Two specific consequences:

- The calibration anchor for this work carries an explicit "what's overclaim risk" section listing claims a reasonable reader could infer that the work does not support. That section was not added defensively after the fact — it was written in the same draft as the verified-and-spec sections, by the same agent, under the same screen.
- The presentation is structured so that the level of scrutiny matches the level of detail.

## What this is *not*

- Not a multi-agent AI framework or product. Not a published platform.
- Not an autonomous research system. The human operator drives every push and gates every public artefact.
- Not novel in its parts. Per-agent worktrees, file-based async comms, label-discipline pre-publication review, and named-retraction policies all exist independently in software engineering and in scientific publishing. The contribution, if there is one, is the *combination* applied to a single-operator multi-agent development setting on consumer hardware.

---

**Audio narration:** [hear this chapter on the deck](https://norayr-m.github.io/norayr-m/the-work/) (Tier 1 chapter 1.2).

**Source:** Profile README and active public repos at [github.com/norayr-m](https://github.com/norayr-m).
