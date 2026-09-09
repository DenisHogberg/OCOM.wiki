# Roadmap

**Type:** Convenience Representation (informative). **Retells:** [ROADMAP.md](https://github.com/DenisHogberg/OCOM/blob/main/ROADMAP.md). **Checked against:** commit `872f3c2`, 9 September 2026.

`ROADMAP.md` is a record of what actually happened, not a plan. Its own closing note says it replaced an earlier forward-looking v0.1/v0.2/v1.0 plan, because `Standard Evolution Methodology.md` prefers evidence over prediction. The site publishes the same file as the [Evolution Record](https://ocom.uno/evolution). This page condenses it; read the file for the full wording.

## Completed

| Date | Item | In short |
|---|---|---|
| 21 July 2026 | v0.1: Core Specification | Released: Meta-model, structural models, language and conformance rules, Core charter and principles, 13 domain profiles, entity catalog, Reference Architecture views, the iGaming worked example, the Memory and AI extension layers |
| 22 July 2026 | Governance Framework | Baseline: 10 documents, later grown through the same process; changes only via its own approved process |
| 22 July 2026 | Specification v0.2 (Reading Path) | Baseline, Architecture Committee Approved with Editorial Changes: nine chapters compiling the normative documents into one sequential entry point; no new architecture |
| 22 July 2026 | Adoption Framework (M021) | Getting Started, First Pilot, FAQ, Common Mistakes, restating the specification for a first-time reader |
| 3 August 2026 | Publication Node: ocom.uno | Rebuildable projections of the repository (Vocabulary, reading path, Adoption pages) plus site-held informative records and one Consumer Tool; none defines a term or is a second source of truth |
| 12 August 2026 | Implementation Reference Case (EXAMPLES-CASE-PERFMKT-01) | An anonymized end-to-end adoption narrative: identity first, events and evidence second, the commercial and governance layers, then projections. Distilled from real rollouts under NDA; the organization, names and details are changed |
| September 2026 | Public essay "Your organization is not your software" | Published at [ocom.uno/why](https://ocom.uno/why): motivation, origin, boundaries of applicability, and an invitation to break the model |

Not in the completed list, but recorded elsewhere in the repository and relevant to reading it: the Constitution v1.0 (`CAND-006`, 26 July 2026) and the Architecture Freeze (`CAND-007`, 27 July 2026); see [Governance](Governance).

## Current state

- The Standard Evolution Methodology is active. Its first Reference Case, OBS-003 (Object Attribute Lifecycle Categories), is logged and Open, pending independent corroboration before any Core impact is considered.
- Governance and Specification v0.2 are frozen baselines; they change only through their own processes (editorial fixes, or an ADR for architectural change).
- The repository is documentation only by design and ships no runtime. In-house implementations run privately in production under NDA; none is independent of the author, who was the architect or consultant on each. Tooling around the specification, where it exists, is governed separately and places no obligation on an implementer.
- No public case studies exist yet. Converting private practice into public evidence is the explicit goal of the current phase.
- The specification is in its public review phase: [ocom.uno/why](https://ocom.uno/why) invites critique, and independent implementations are sought.

## Future directions

`ROADMAP.md` frames these as directions for exploration, evidenced by observed need, not commitments or planned releases:

- Whether OBS-003 is a real, repeated boundary; this depends on independent Reference Cases still to be submitted.
- What a Reference Implementation and a Reference Agent would require, if and when the specification is judged stable enough; not yet scoped.
- Whether further Domain-level practice surfaces additional Reference Cases worth recording.
- Two items from earlier planning that were never realized and remain open questions: an "Object Passport" concept (no such document exists; `Meta/Identity.md` and `Meta/Metadata.md` cover related ground) and a dedicated Security specification (nothing exists under this name).
- An idea, not a governance artifact: documenting evidence thresholds and promotion criteria for Specification evolution, if independent reviews reveal recurring patterns the methodology does not cover.
- Whether agent-facing access beyond the static Knowledge API is warranted; depends on observed demand.
- Public, independently authored case studies, which the repository calls the bar for claiming adoption maturity; sought, not scheduled.

## What this page does not do

It does not add dates, phases or deliverables that `ROADMAP.md` does not contain. The July 2026 draft of this wiki page described a four-phase plan (Concept Foundation, Runtime Model, Validation, Standardization); that plan is not in the repository and is not restated here.
