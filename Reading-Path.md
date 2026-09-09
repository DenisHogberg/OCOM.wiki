# Reading Path

**Type:** Convenience Representation (informative). **Retells:** [docs/Specification/](https://github.com/DenisHogberg/OCOM/tree/main/docs/Specification) (OCOM Specification v0.2). **Checked against:** commit `872f3c2`, 9 September 2026.

The reading path is a compiled publication (tier 2 of the [Publication Model](Publication-Model)): an editorial layer over the granular canonical documents, not a new specification. The [Committee Review Package](https://github.com/DenisHogberg/OCOM/blob/main/docs/Specification/Committee%20Review%20Package.md) describes it as an editorial layer whose every normative statement is drawn from documents already accepted with the v0.1 release. It was approved with editorial changes by the Architecture Committee on 22 July 2026 and is Baseline since then. The granular documents remain the source of truth.

## Before the reading path

If you are new, the repository recommends [docs/Adoption/](https://github.com/DenisHogberg/OCOM/blob/main/docs/Adoption/README.md) first (15 to 30 minutes): [Getting Started](https://github.com/DenisHogberg/OCOM/blob/main/docs/Adoption/Getting%20Started.md), [First Pilot](https://github.com/DenisHogberg/OCOM/blob/main/docs/Adoption/First%20Pilot.md), [FAQ](https://github.com/DenisHogberg/OCOM/blob/main/docs/Adoption/FAQ.md), [Common Mistakes](https://github.com/DenisHogberg/OCOM/blob/main/docs/Adoption/Common%20Mistakes.md), and the domain-neutral [Worked Example: Library Lending](https://github.com/DenisHogberg/OCOM/blob/main/docs/Adoption/Worked%20Example%20-%20Library%20Lending.md). All of it is Informative and introduces no concept of its own.

## The nine chapters

| # | Chapter | Status | What it covers (one line) | Canonical file | On ocom.uno |
|---|---|---|---|---|---|
| 00 | Executive Overview | Informative | Why describe an organization independently of its software; introduces no terms and no requirements | [00 Executive Overview.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Specification/00%20Executive%20Overview.md) | [/specification/executive](https://ocom.uno/specification/executive) |
| 01 | Introduction | Draft | Abstract, purpose, motivation, guiding statement, scope, design goals, audience | [01 Introduction.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Specification/01%20Introduction.md) | [/specification/normative](https://ocom.uno/specification/normative) |
| 02 | Design Principles | Draft | The eleven normative principles, compiled verbatim from `Core/Principles.md` | [02 Design Principles.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Specification/02%20Design%20Principles.md) | [/specification/normative](https://ocom.uno/specification/normative) |
| 03 | Core Concepts | Draft | Orientation: Object, Entity, Domain, Relationship and Reference, Lifecycle, State, Event, Workflow, Capability, Policy, Contract | [03 Core Concepts.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Specification/03%20Core%20Concepts.md) | [/specification/normative](https://ocom.uno/specification/normative) |
| 04 | Meta Model | Draft | The foundational abstractions: Object and its core characteristics, Identity, Metadata, Classification, Relationship, Reference, Capability, Policy, Contract, Constraint, Ownership, Registry | [04 Meta Model.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Specification/04%20Meta%20Model.md) | [/specification/normative](https://ocom.uno/specification/normative) |
| 05 | Object Model | Draft | The normative structure of a Model: Entity, Domain, Relationship, Event, State, Workflow | [05 Object Model.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Specification/05%20Object%20Model.md) | [/specification/normative](https://ocom.uno/specification/normative) |
| 06 | Lifecycle Model | Draft | How Entities change over time: Lifecycle, States, Transitions, Lifecycle ownership, Events | [06 Lifecycle Model.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Specification/06%20Lifecycle%20Model.md) | [/specification/normative](https://ocom.uno/specification/normative) |
| 07 | Governance | Draft | How the specification itself evolves (not how Objects are governed) | [07 Governance.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Specification/07%20Governance.md) | [/specification/normative](https://ocom.uno/specification/normative) |
| 08 | Conformance | Draft | Criteria for claiming conformance; applies to implementations, not to individual models | [08 Conformance.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Specification/08%20Conformance.md) | [/specification/normative](https://ocom.uno/specification/normative) |
| | Committee Review Package | Approved with Editorial Changes | Self-contained review record: what changed since v0.1, the decision, the editorial changes made | [Committee Review Package.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Specification/Committee%20Review%20Package.md) | |

Chapter 3 contains no shall-statement and keeps Status Draft by Architecture Committee decision; `docs/PROJECT_STATUS.md` explains that Status reflects chapter maturity as part of the normative specification, not shall-density. The two "Governance" chapters use the word in two unrelated senses, and Chapters 4 and 7 each carry a note saying so.

The site also publishes the whole path as one record ([/specification](https://ocom.uno/specification), [specification.md](https://ocom.uno/specification.md)) and an [Informative Annexes](https://ocom.uno/specification/annex) page (comparisons, FAQ, examples). The annexes are site-held informative records, not part of `docs/Specification/`.

## After the reading path: the granular tiers

The reading path compiles from these directories. Each document's own `Status` field is authoritative; the last column is the general guide given in `docs/README.md` and `docs/PROJECT_STATUS.md`.

| Directory | Contents | Status guide |
|---|---|---|
| [docs/Core/](https://github.com/DenisHogberg/OCOM/blob/main/docs/Core/README.md) | Constitution, Governance charter, Manifest, Modeling Rules, Naming, Principles, Terminology, Versioning | Draft (normative) |
| [docs/Meta/](https://github.com/DenisHogberg/OCOM/blob/main/docs/Meta/README.md) | The 13 Core Vocabulary terms; see [Core Vocabulary](Core-Vocabulary) | Draft (normative) |
| [docs/Models/](https://github.com/DenisHogberg/OCOM/blob/main/docs/Models/README.md) | Domain, Entity, Event, Lifecycle, Model, Relationship, State, Workflow | Draft (normative) |
| [docs/Language/](https://github.com/DenisHogberg/OCOM/blob/main/docs/Language/README.md) | Notation, syntax, schema, vocabulary, conformance rules | Draft (normative) |
| [docs/Memory/](https://github.com/DenisHogberg/OCOM/blob/main/docs/Memory/README.md) | Layered memory, evidence overlay, confidence, retention, write-back governance; two subsections deferred (FW-001) | Draft, with Reserved sections |
| [docs/AI/](https://github.com/DenisHogberg/OCOM/blob/main/docs/AI/README.md) | Agents, context, evaluation, knowledge, prompts, tools | Draft (normative) |
| [docs/Domains/](https://github.com/DenisHogberg/OCOM/blob/main/docs/Domains/README.md), [docs/Entities/](https://github.com/DenisHogberg/OCOM/blob/main/docs/Entities/README.md), [docs/Lifecycles/](https://github.com/DenisHogberg/OCOM/blob/main/docs/Lifecycles/README.md) | 13 domain profiles plus `Common/`; the entity catalog; cross-cutting lifecycle patterns | Draft by their own Status; `Domains/` and `Entities/` are outside the Constitution §9 Core per `PROJECT_STATUS.md` |
| [docs/Reference Architecture/](https://github.com/DenisHogberg/OCOM/blob/main/docs/Reference%20Architecture/README.md) | Enterprise, domain, object, business-event, memory and AI architecture views | Informative |
| [docs/Examples/](https://github.com/DenisHogberg/OCOM/blob/main/docs/Examples/README.md) | The iGaming worked example and the Implementation Reference Case | Informative |
| [docs/Governance/](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/README.md) | How the specification is maintained; see [Governance](Governance) | Mostly Informative registers, with normative process documents |
| [docs/Workflows/](https://github.com/DenisHogberg/OCOM/blob/main/docs/Workflows/README.md) | Folder exists, no content yet | Planned |

How the tiers relate to each other, independent of folder structure, is the subject of [docs/Governance/Knowledge-Map.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/Knowledge-Map.md).
