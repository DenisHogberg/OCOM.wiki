# Governance

**Type:** Convenience Representation (informative). **Retells:** [docs/Governance/](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/README.md) and [docs/Core/Constitution.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Core/Constitution.md). **Checked against:** commit `872f3c2`, 9 September 2026.

Governance here means how the OCOM Specification itself is maintained, reviewed and evolved. It is not the per-Object sense of the word used at the Meta tier; Chapters 4 and 7 of the reading path each carry a note on that. The section is Baseline since 22 July 2026 (10 documents at the baseline, 25 files as of 5 September 2026, grown through its own process) and does not change by direct edit.

## Roles

From [Governance-Manifest.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/Governance-Manifest.md), Roles: the **Chief Architect** decides, the **CDKO** (Chief Documentation & Knowledge Officer) records, the **Architecture Committee** reviews the Specification reading path. They denote responsibilities, not separate people. The same document states that at the current stage all three roles are held by the specification's author, and that independent validation is counted as zero on the Evidence Register until the roles are held by others.

## Constitution v1.0

[docs/Core/Constitution.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Core/Constitution.md) (Document ID `Core-00`) was adopted via `CAND-006` (decided 26 July 2026) and integrated into `docs/Core/` on 27 July 2026 as a verbatim transcription of the Decision text. It carries fourteen Canonical Principles, listed here by title only; the text of each lives in the file:

1. Object-Centric Reality
2. Domain-Owned Identity
3. Evidence Before Belief
4. Immutable Memory
5. Memory Precedes Knowledge
6. Reconstructability
7. Separation of Dimensions
8. Static Before Dynamic
9. Domain-Neutral Core
10. Extensibility Over Enumeration
11. Structural Isolation
12. Grounded Reasoning
13. Adaptation Flows Toward the Model
14. Professional Responsibility

The Constitution also states five Architectural Principles, an Implementation Principle and a Meta-Principle (when an implementation, an architectural decision and the Constitution conflict, the Constitution prevails). Per the `CAND-006` Decision, the Canonical Principles change only through the same route that adopted them: Reference Case or direct proposal, then ADR Candidate, then Chief Architect Decision, never an editorial edit. The Architectural Principles are explicitly not frozen the same way and may evolve through ordinary ADR Candidates.

The Constitution's Canonical Principles are distinct from the eleven design principles of [docs/Core/Principles.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Core/Principles.md) (compiled into reading-path Chapter 2) and from the eight Architecture Principles of [Architecture-Principles.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/Architecture-Principles.md). Three lists, three documents.

## The Architecture Freeze (CAND-007)

Adopted 27 July 2026, recorded in [ADR-Candidates.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/ADR-Candidates.md). In one paragraph: architectural discovery is considered complete in a narrow, checkable sense (repeated adversarial searches stopped finding new fundamental questions), so the project moved from discovery to stabilization. Until v1.0 ships, permitted work is execution of the six Epics in [Master-Architecture-Backlog.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/Master-Architecture-Backlog.md), decisions on already-open candidates and observations within their recorded scope, transcription of already-recorded decisions, and editorial work. Forbidden: new Domains beyond the existing ones, new Entity types, new AI subsections, new Workflows content, new Examples industry collections, new Canonical Principles, new Conformance Profiles ahead of `CAND-002`, and any redesign of Object, Memory, Evidence or the Knowledge/World Model derivation outside the exception route. The Backlog is the sole source of architectural work during the Freeze.

A Freeze exception is possible only for a genuinely new fundamental question that fits no existing Epic, ADR Candidate or Observation, and even then it authorizes escalation through the normal pipeline, explicitly labelled as an exception. `CAND-008` and `CAND-009` were filed that way. The Freeze lifts after v1.0 ships and one of three listed conditions is met; none is met today.

## How the Core changes: Standard Evolution Methodology

[Standard Evolution Methodology.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/Standard%20Evolution%20Methodology.md) (Status Draft, normative for the process) defines the decision lifecycle:

```text
Reference Case → Observation → Repeated Pattern → ADR Candidate → Architecture Review → Specification Change (optional)
```

The rules that shape it, paraphrased: the Core is never extended on the basis of a single Reference Case; extensions should be supported by multiple independent cases showing the same limitation; observations are recorded before any decision; a Reference Case never modifies the Core directly; a case that shows the existing Core is sufficient is closed without escalation and counts as a valid, complete outcome. A Reference Case uses a fixed template (Purpose, Expressive Coverage, Boundary Conditions, Boundary Tags from a closed vocabulary of eleven tags, External Assurance, Core Impact, Decision).

The first Reference Case run through this process is OBS-003 (Object Attribute Lifecycle Categories), logged 22 July 2026 and still Open pending independent corroboration.

## The registers

| Register | What it holds | Count at this check |
|---|---|---|
| [Architecture-Observations.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/Architecture-Observations.md) | Inconsistencies, ambiguities and potential improvements recorded by the CDKO and resolved, if at all, by the Chief Architect | OBS-001 to OBS-003, then AO-001 to AO-058; last updated 6 September 2026 |
| [ADR-Candidates.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/ADR-Candidates.md) | Questions queued for a Chief Architect Decision | CAND-001 to CAND-013 |
| [Documentation-Debt.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/Documentation-Debt.md) | Debt, gaps, observation pointers, future work; entries are never deleted | |
| [Master-Architecture-Backlog.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/Master-Architecture-Backlog.md) | The six Epics (A to F) that are the sole work queue during the Freeze | |
| [Knowledge-Map.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/Knowledge-Map.md) | How sections and concepts relate, independent of folders | |
| [Architecture-Health.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/Architecture-Health.md), [Development-Readiness.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/Development-Readiness.md), [Release-Readiness.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/Release-Readiness.md) | Periodic maturity snapshots and readiness assessments | |
| [Release-Workflow.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/Release-Workflow.md) | The flow from a document change to a verified public release | |
| [Documentation-Standards.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/Documentation-Standards.md) | Formatting conventions and the Status taxonomy (Draft, Informative, Reserved, Planned) | |

Most Architecture Observations are "record only, not escalated": they came from external reviews, audits and red-team passes of the published site and await a Reference Case before anything moves. Three entries were escalated to ADR Candidates: OBS-001 (to `CAND-001`), AO-005 (to `CAND-008`) and AO-008 (to `CAND-009`).

## ADR Candidates at a glance

Status wording is condensed; the register carries the full Decision texts.

| ID | Subject | Status |
|---|---|---|
| CAND-001 | Duplicated content between two `AI/` context documents | Open |
| CAND-002 | Mechanics of set-scoped (profile-based) Conformance | Open |
| CAND-003 | Principle 11, Separation of Professional Responsibility | Promoted to ADR, integrated into Core (23 July 2026) |
| CAND-004 | Modeling cross-organization relationships | Open (rewritten after CAND-005) |
| CAND-005 | Organization vs Domain as the top-level boundary | Decided, Option C (23 July 2026) |
| CAND-006 | OCOM Constitution, foundational principles | Decided, adopted as v1.0 (26 July 2026) |
| CAND-007 | Architecture Freeze for OCOM v1.0 | Decided, adopted (27 July 2026) |
| CAND-008 | Value Model with Measurement as first Value Kind (Freeze exception) | Open |
| CAND-009 | Publication governance changeset (Freeze exception) | Decided, promoted, scope authorization only (20 August 2026) |
| CAND-010 | One universal informative Worked Example under `docs/Adoption/` | Decided, promoted (21 August 2026) |
| CAND-011 | `First Pilot.md` as an Adoption Projection | Decided, promoted (21 August 2026) |
| CAND-012 | Adoption pages as a second instance of the Projection tier | Decided, promoted (21 August 2026) |
| CAND-013 | "Consumer Tool" category and Shape Check at `/shape-check` | Decided, promoted (21 August 2026) |

## What the site shows

The site's [Evolution Record](https://ocom.uno/evolution) is a projection of `ROADMAP.md`. Its [Governance Candidates](https://ocom.uno/governance/candidates) page is a different thing from the ADR Candidates register: it lists concepts that Core Vocabulary terms refer to but which are not themselves terms, generated automatically from the knowledge graph as input to governance. The site labels it a signal, not a decision.
