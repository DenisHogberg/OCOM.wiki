# OCOM Wiki

**Type:** Convenience Representation (informative). **Canonical source:** [github.com/DenisHogberg/OCOM](https://github.com/DenisHogberg/OCOM), branch `main`. **Checked against:** commit `872f3c2`, 9 September 2026.

> This wiki is an entry layer over the canonical repository. It is a Convenience Representation in the sense of [docs/Governance/Publication-Model.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/Publication-Model.md) (tier 4): informative, illustrative, carrying no independent normative weight. It defines nothing, introduces no term and no requirement, and restates only what the repository already says. Every page names the canonical file it retells. Where the wiki and the repository disagree, the repository is right and the wiki is the defect.

## What OCOM is

The repository's own one-sentence identity, from the root [README.md](https://github.com/DenisHogberg/OCOM/blob/main/README.md):

> OCOM (Object-Centric Operating Model) is an open, technology-independent operating model for organizations that describes an organization as a system of governed, interconnected objects with identity, ownership, lifecycle, and evidence.

It is a specification, not a product: a vocabulary and a set of rules for describing how an organization operates, published in the RFC tradition under an open license. There is nothing to install, buy, or subscribe to. Dashboards, documents, graphs, indexes and agent context are treated as rebuildable projections of one governed source, never as a second source of truth (see [CITATION.cff](https://github.com/DenisHogberg/OCOM/blob/main/CITATION.cff), abstract).

## Status at a glance

Restated from [docs/PROJECT_STATUS.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/PROJECT_STATUS.md), [ROADMAP.md](https://github.com/DenisHogberg/OCOM/blob/main/ROADMAP.md) and [docs/Governance/Publication-Model.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/Publication-Model.md). Each row is a separate version track; the numbers are not meant to line up.

| Track | Value | Since | Canonical record |
|---|---|---|---|
| v0.1 Core Specification | Released | 21 July 2026 | `ROADMAP.md` |
| Core Vocabulary (13 terms in `docs/Meta/`) | v0.1 | July 2026 | [docs/Meta/](https://github.com/DenisHogberg/OCOM/tree/main/docs/Meta) |
| Constitution (14 Canonical Principles) | v1.0, adopted via `CAND-006` | 26 July 2026 (decided), 27 July 2026 (integrated) | [docs/Core/Constitution.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Core/Constitution.md) |
| Architecture Freeze | In effect, `CAND-007` | 27 July 2026 | [docs/Governance/ADR-Candidates.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/ADR-Candidates.md) |
| Specification reading path (9 chapters) | v0.2, Baseline | 22 July 2026 | [docs/Specification/](https://github.com/DenisHogberg/OCOM/tree/main/docs/Specification) |
| Governance | Baseline (10 documents at baseline, 25 files as of 5 September 2026) | 22 July 2026 | [docs/Governance/](https://github.com/DenisHogberg/OCOM/tree/main/docs/Governance) |
| Architecture Observations | AO-001 to AO-058 (58), plus OBS-001 to OBS-003 | last updated 6 September 2026 | [docs/Governance/Architecture-Observations.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/Architecture-Observations.md) |
| ADR Candidates | CAND-001 to CAND-013 (13) | | [docs/Governance/ADR-Candidates.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/ADR-Candidates.md) |
| GitHub Release `v1.0.0` | Historical: its name does not match its scope | 23 July 2026 | [docs/Governance/Publication-Manifest.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/Publication-Manifest.md) |
| Public site | [ocom.uno](https://ocom.uno) | 3 August 2026 | `ROADMAP.md` |

"Baseline" means reviewed and frozen pending the approved change process, not finished. The repository says so itself in `README.md`; terminology, structure and scope may still change through that process before v1.0.

## How to read OCOM

The repository offers three depths. This wiki only points at them.

1. **New to OCOM (15 to 30 minutes).** Start with [docs/Adoption/](https://github.com/DenisHogberg/OCOM/blob/main/docs/Adoption/README.md): Getting Started, First Pilot, FAQ, Common Mistakes. Informative; a guide, not a source of requirements.
2. **The specification in order.** The nine-chapter reading path in [docs/Specification/](https://github.com/DenisHogberg/OCOM/blob/main/docs/Specification/00%20Executive%20Overview.md), Executive Overview through Conformance. See [Reading Path](Reading-Path) on this wiki.
3. **The normative text itself.** The granular documents under `docs/Core/`, `docs/Meta/`, `docs/Models/`, `docs/Language/`, `docs/Memory/`, `docs/AI/` and the rest. The map of how they relate is [docs/Governance/Knowledge-Map.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/Knowledge-Map.md); the 13 Core Vocabulary terms are indexed on [Core Vocabulary](Core-Vocabulary).

Each document's own `Status` field is authoritative for whether it is normative (`Draft`) or not (`Informative`); `docs/README.md` gives the general guide.

## How to cite

From [CITATION.cff](https://github.com/DenisHogberg/OCOM/blob/main/CITATION.cff):

- **Title:** OCOM: the Object-Centric Operating Model specification
- **Author:** Denis Petrenko, ORCID [0009-0001-3381-5957](https://orcid.org/0009-0001-3381-5957)
- **Concept DOI:** [10.5281/zenodo.21510450](https://doi.org/10.5281/zenodo.21510450) (always resolves to the most recent published version)
- **Year:** 2026. **URL:** [https://ocom.uno](https://ocom.uno)
- **Licenses:** specification text under `docs/` is CC BY 4.0 ([LICENSE-docs.md](https://github.com/DenisHogberg/OCOM/blob/main/LICENSE-docs.md)); code is Apache-2.0 ([LICENSE](https://github.com/DenisHogberg/OCOM/blob/main/LICENSE)).

Do not cite the GitHub Release `v1.0.0` as containing the Constitution or the Architecture Freeze; `Publication-Manifest.md` records why. See [Publication Model](Publication-Model).

## How to object

Technical objections are welcome and enter the change process as Reference Cases. The process is defined in [docs/Governance/Standard Evolution Methodology.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/Standard%20Evolution%20Methodology.md): a Reference Case is recorded, becomes an Observation, is escalated only once a Repeated Pattern exists across independent cases, and only then may become an ADR Candidate for a Chief Architect Decision. A single case never changes the Core. The nine review questions and the filing route are on [ocom.uno/specification/how-to-review](https://ocom.uno/specification/how-to-review). See [Governance](Governance) and [Contributing](Contributing).

The one published Reference Case is [docs/Examples/Implementation-Case/](https://github.com/DenisHogberg/OCOM/blob/main/docs/Examples/Implementation-Case/README.md), distilled from real rollouts conducted under NDA; the organization, names and details are changed. It demonstrates the model and does not extend it.

## Evidence, stated honestly

The site's [Evidence Register](https://ocom.uno/evidence-register) (as of 6 September 2026) separates what can be verified from what the owner declares. Verifiable today: 13 Core Vocabulary terms, 9 specification chapters, 9 informative comparisons, 58 Architecture Observations, 1 Reference Case. Not yet existing: reference implementations, public case studies, independent validations. Declared but not publicly verifiable: production use under NDA. Governance-Manifest.md records that at the current stage all three governance roles are held by the specification's author.

## Pages

| Page | Retells |
|---|---|
| [Reading Path](Reading-Path) | `docs/Specification/` (v0.2, nine chapters plus the Committee Review Package) |
| [Core Vocabulary](Core-Vocabulary) | the 13 `docs/Meta/*.md` term documents |
| [Governance](Governance) | Constitution, Architecture Freeze, Standard Evolution Methodology, ADR Candidates, Architecture Observations |
| [Publication Model](Publication-Model) | `docs/Governance/Publication-Model.md` and `Publication-Manifest.md` |
| [Roadmap](Roadmap) | `ROADMAP.md` |
| [Contributing](Contributing) | `CONTRIBUTING.md`, `CI-DESIGN.md`, the change process |

Four pages from the July 2026 draft of this wiki (Architecture, Object Model, Lifecycle Management, Operational Memory) are retained as short superseded notes pointing to the canonical files.
