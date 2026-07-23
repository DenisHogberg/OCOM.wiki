# Roadmap

**Wiki Status:** Foundational (v0.1) · **Type:** Informative
**Grounded in:** Core specification (Manifest, Governance, Versioning), current repository state (OCOM Specification v0.1 documents, OCOM-Reader reference implementation)

← Back to [[Home]] · See also [[Architecture]]

---

## Purpose

OCOM is explicitly framed by its own Manifest as an evolving specification, not a finished product: it "is intended to evolve through successive versions while preserving conceptual consistency," and future revisions may introduce new concepts without changing the fundamental principles already established. This roadmap sequences that evolution into four phases. It describes intent and direction, not committed dates — timelines are deliberately omitted at this stage of the specification's life.

## Phase 1 — Concept Foundation

**Focus:** establish the vocabulary and principles everything else builds on.

- Object primitives — the Object abstraction and its core specializations (Entity, Domain, Workflow, Event, Lifecycle).
- Terminology — a single, authoritative vocabulary (Core Terminology) that later documents are required to use consistently.
- Core principles — the ten normative principles (Core Principles) that every OCOM model must conform to.

**Current position:** substantially in place. The Core, Meta, Models, Language, Lifecycles, Memory, Domains, and Entities specification documents already exist in draft (v0.1) form, and this Wiki is itself a Phase 1 deliverable — the documentation layer that makes the foundation legible to new architects, developers, and researchers.

## Phase 2 — Runtime Model

**Focus:** prove the foundation can actually run, not just describe.

- Operational memory — a working implementation of the Memory specification's layered model, evidence overlay, and confidence assessment.
- Event sourcing layer — a working implementation of the Business Event Architecture: immutable event generation, ownership, and traceability.
- Lifecycle engine — a working implementation of state transitions, validation, and governance for real object instances.

**Current position:** early, active prototyping. The **OCOM-Reader** reference adapter in this repository is already exercising pieces of this phase — a source-agnostic `OCOMObject` core, an `Evidence` model kept structurally separate from metadata, and a pluggable Adapter/Normalizer pipeline (deterministic and LLM-based normalizers, identity resolution, a classification engine) — but it is explicitly scoped as a first proof-of-concept Adapter, not the runtime model in full.

## Phase 3 — Validation

**Focus:** test the model against reality before it hardens into a standard.

- Pilot implementation — apply OCOM to a real operational domain end-to-end.
- Real-world testing — exercise the model against actual organizational complexity, not synthetic examples.
- Metrics — establish how "correctness" and "value" are measured for an OCOM implementation, so validation is more than anecdotal.

**Current position:** not yet started. This phase depends on Phase 2's runtime model reaching enough maturity to pilot against a real domain.

## Phase 4 — Standardization

**Focus:** turn a validated model into a stable, adoptable standard.

- Reference architecture — a complete, validated architectural reference (this Wiki's [[Architecture]] page, and the specification's own Reference Architecture documents, are early contributions toward this).
- Developer documentation — implementation guides for building conformant Adapters, Normalizers, and Domains.
- External research documentation — publishing OCOM's model and findings for outside review, critique, and adoption.

**Current position:** foundational pieces exist (the Reference Architecture documents are already published as *informative*, and this Wiki begins the developer/researcher-facing documentation layer), but standardization itself cannot precede Phase 3 validation.

## Governance of Change

Per the specification's own Governance document, changes at any phase must preserve conceptual consistency, avoid unnecessary complexity, and maintain backward compatibility whenever practical; proposed changes should state their motivation, rationale, expected impact, and compatibility assessment, and normative changes require review before becoming part of the specification. The roadmap above is expected to evolve under that same discipline — phases may be reordered, merged, or reprioritized as Phase 2 and Phase 3 surface real findings, but changes to the foundational principles from Phase 1 are held to a higher bar of review.

## See Also

- [[Home]] — the core hypothesis this roadmap exists to validate
- [[Architecture]] — the architecture Phase 2 and Phase 4 are working to prove out and standardize
