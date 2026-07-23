# Object Model

**Wiki Status:** Foundational (v0.1) · **Type:** Informative
**Grounded in:** Meta specification (Object, Identity, Metadata, Classification, Ownership), Core specification (Terminology, Principles), Models specification (Entity, Relationship)

← Back to [[Home]] · See also [[Architecture]] · [[Lifecycle Management]]

---

## Definition of an Operational Object

The specification defines **Object** as "an identifiable and governable element that exists within the operational model" — something that can be described, managed, related, evaluated, or governed throughout its lifecycle, independent of implementation technology or business domain. It is the universal abstraction beneath every other concept in OCOM: Entity, Domain, Workflow, Event, Lifecycle, Agent, Tool, Policy, and Registry are all, architecturally, specializations of Object.

At the enterprise-modeling layer, the normative term for a business-meaningful object is **Entity** (Core Terminology: "a uniquely identifiable operational object with defined attributes, ownership, lifecycle, and state"), and the Reference Architecture calls the same construct a **Business Object**. This Wiki uses "operational object" as the general, audience-facing term for all three.

Every Entity/Object shall, per specification:

- possess a unique identity;
- have operational meaning;
- belong to exactly one primary Domain;
- have defined ownership;
- contain attributes;
- define one or more states and a lifecycle;
- participate in relationships;
- be governed by the rules of the specification.

An object is never created without identity, without ownership, or without a lifecycle — these three are treated as invariant, not optional.

## Object Passport *(Hypothesis)*

> The term "Object Passport" does not appear in the OCOM specification. It is introduced here as a documentation concept — a way of describing, in one place, what the specification already requires an object to carry individually. Treat it as a proposed packaging of existing normative concepts, not a new normative artifact.

Read together, an object's **Identity**, **Metadata**, **Classification**, and **Ownership** function like a passport: a persistent, portable record of who/what the object is, who is accountable for it, how it is categorized, and — via its current Lifecycle state — where it currently stands. Concretely, the passport view is composed entirely of specification concepts:

| Passport facet | Normative source | What it answers |
|---|---|---|
| Identity | Meta — Identity | "Which object, unambiguously, is this?" |
| Metadata | Meta — Metadata | "What are its descriptive, administrative, and governance attributes?" |
| Classification | Meta — Classification | "How is it categorized for discovery and governance?" |
| Ownership | Meta — Ownership | "Who is accountable for it right now?" |
| Lifecycle state | Models — State, Lifecycle | "Where is it in its operational life?" |

Nothing about the passport view changes the underlying specification: it is a lens, not a new requirement.

## Object Identity

Identity is "the persistent and unique representation of an Object" — it distinguishes one object from every other regardless of changes to its metadata, state, relationships, or implementation, and it must remain stable for the object's entire existence. Once assigned, an identity is never reused, even if the object it identified is later replaced. Identity is what lets ownership history, governance decisions, evaluations, and relationships stay attached to the *same* object over time, across systems and across years.

## Object Relationships

Objects rarely exist in isolation; they collaborate through explicit **Relationships**. Per the Relationship model, every relationship must define:

- a source and target object;
- a type (e.g., Association, Dependency, Ownership, Composition, Reference, Membership);
- a cardinality (One-to-One, One-to-Many, Many-to-One, Many-to-Many);
- direction, where the relationship's meaning depends on it.

Relationships are structural, not behavioral — they describe *that* two objects are connected and *how*, not what happens as a result. Critically, a relationship never establishes or transfers ownership: an object can reference or depend on an object owned by another Domain without that Domain losing accountability for it.

## Connection to Lifecycle

Every object defines exactly one Lifecycle, and at any moment occupies exactly one valid State within it. The object model and the lifecycle model are inseparable in the specification: an object without a defined lifecycle is, by the Entity model's own constraints, not a conforming object at all. See [[Lifecycle Management]] for the full lifecycle model, including transitions, ownership of transitions, and governance.

---

## Illustrative Examples

The examples below are **generic, industry-neutral illustrations** of the kinds of things OCOM models as operational objects — chosen to make the abstraction concrete, not to define new entities. They are deliberately described only at the level of "what kind of object is this and what governs it," with no attributes, schemas, or implementation details, consistent with OCOM's technology-independent scope. Where the specification's own entity library already defines a closely related example, it is noted.

- **Customer** — an object representing an individual or organization that receives value from the enterprise; owned by a customer-facing Domain (e.g., CRM), with a lifecycle spanning acquisition through retention. The specification's existing entity library documents this pattern concretely as **Player** in its iGaming examples.
- **Partner** — an object representing an external party in a collaborative or contractual relationship with the enterprise. Already defined verbatim in the specification's Entity library (`Entities/Partner`).
- **Campaign** — an object representing a bounded, time-scoped marketing or operational initiative, with its own lifecycle independent of the objects it targets. Already defined verbatim in the specification's Entity library (`Entities/Campaign`).
- **Product** — an object representing something the enterprise offers, owned by a Product Domain, with a lifecycle from definition through retirement. The specification defines a Product Domain (`Domains/Product`); a standalone Product entity is not yet published in the current entity library.
- **Payment Flow** — an object representing the movement of value between parties. The specification's entity library covers this territory through related, more granular entities — **Payment**, **Transaction**, **Wallet** — rather than a single combined "Payment Flow" object.
- **Market** — an object representing a defined operating geography or segment governing applicable rules and eligibility. The specification's entity library covers this through **GEO** (`Entities/GEO`).
- **Team Capability** — an object representing what a team is able to provide or perform, combining the **Team** entity (`Entities/Team`) with the normative **Capability** concept (Meta — Capability), where the team is the Capability provider.

## See Also

- [[Architecture]] — how the Object Model Layer fits alongside Lifecycle, Memory, Event, and Influence layers
- [[Lifecycle Management]] — states, transitions, ownership, and governance of the object lifecycle
- [[Operational Memory]] — how objects are enriched with knowledge without altering their authoritative state
