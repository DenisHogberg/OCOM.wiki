# Architecture

**Wiki Status:** Foundational (v0.1) · **Type:** Informative
**Grounded in:** OCOM Reference Architecture (Enterprise, Domain, Business Object, Business Event, Operational Memory, AI) and the Meta specification (Object, Identity, Capability)

← Back to [[Home]] · See also [[Object Model]] · [[Lifecycle Management]] · [[Operational Memory]]

---

## Purpose

This page documents the conceptual architecture of OCOM: the layers that together let an enterprise be represented, governed, and reasoned about as a network of operational objects rather than a stack of applications and processes. It is a **documentation view**, not a system design — it introduces no databases, APIs, or deployment topology, consistent with the specification's own Reference Architecture, which is explicitly informative rather than normative.

A terminology note before proceeding: the specification uses **Object** as the universal abstraction (Meta specification), **Entity** as the normative term for a business object within the Core/Models documents, and **Business Object** as the enterprise-facing term used throughout the Reference Architecture. All three refer to the same underlying construct viewed from a different layer of the specification. This Wiki uses "object" as the general term and "Entity" / "Business Object" where quoting or closely paraphrasing a specific source document.

## Layered View

```
                    Enterprise
                         │
      ┌──────────────────┼──────────────────┐
      ▼                  ▼                  ▼
   Objects             Domains          Governance
      │                  │                  │
      ▼                  ▼                  ▼
   Events         Operational Memory        AI
```

Five architectural layers are described below. The first four — Object Model, Lifecycle Management, Operational Memory, and Event — are grounded directly in the specification. The fifth, the Influence Model, is an exploratory extension and is marked as a hypothesis throughout.

---

## 1. Object Model Layer

The Object Model Layer is where the enterprise's operational objects live. It is described in full in [[Object Model]]; summarized here as an architectural layer:

- **Operational objects** are the primary architectural units of the enterprise. Applications, services, databases, and workflows exist to support objects — they do not define the enterprise architecture.
- **Object identity** is unique and persistent; it survives changes to metadata, ownership, lifecycle state, and relationships, and is never reused once assigned.
- **Object passport** *(Hypothesis)* — the composite, at-a-glance view of an object's identity, metadata, classification, and ownership. Not a normative artifact today; see [[Object Model]].
- **Object attributes** (metadata) describe an object's characteristics without altering its identity or business meaning.
- **Relationships between objects** are explicit, typed, and carry defined cardinality and, where meaningful, direction. Relationships connect objects; they do not transfer ownership.

Every object belongs to exactly **one** owning Domain, and ownership cannot be shared at the object level — this is what makes Domain the natural governance boundary in the layer above.

## 2. Lifecycle Management Layer

Every object maintains its own lifecycle: the complete, explicitly defined set of states and permitted transitions that describe its operational existence. Full detail, including the seven-stage model this Wiki documents, is in [[Lifecycle Management]]. As an architectural layer:

- **Lifecycle states** are discrete, named, observable conditions; an object occupies exactly one at any given time.
- **State transitions** must be explicitly defined — undefined transitions are invalid by construction, not by convention.
- **Ownership** of the lifecycle sits with the object's owning Domain; the Domain governs transitions, not any individual system.
- **Governance rules** (policies, approvals, validation) attach to transitions, not just to states, so that *how* an object changes is as governed as *what* it currently is.

## 3. Operational Memory Layer

Operational Memory is an enterprise-wide architectural capability, not a feature of any one object. It preserves contextual knowledge — observations, evidence, recommendations, investigations, AI assessments, historical context — associated with objects, without ever becoming part of their authoritative state. Full detail in [[Operational Memory]]. As an architectural layer:

- **Historical context** accumulates independently of an object's current lifecycle state, and persists across lifecycle transitions rather than resetting at each one.
- **Decisions** made about or because of an object can be recorded as memory, preserving the *why* behind a state that the state itself cannot carry.
- **Events** (below) are one of the primary sources Operational Memory draws on and references.
- **Knowledge accumulation** is additive and governed: every memory entry is attributable, evidence-backed where applicable, and subject to retention policy — it supplements business truth, it does not replace it.

## 4. Event Sourcing Layer

The specification's normative term for this layer is **Business Event Architecture**; "Event Sourcing" is this Wiki's descriptive framing of the same pattern, chosen because it is the term architects will recognize.

- **Event-driven state changes** — every significant lifecycle transition, capability execution, or business decision produces a Business Event. Not every technical operation qualifies; events record business facts, not implementation noise.
- **Immutable history** — a Business Event, once recorded, is never modified. Corrections are represented by new events, never by editing the old one. This gives the enterprise a reliable, append-only operational record.
- **Object reconstruction** *(Hypothesis)* — full event-sourced reconstruction of an object's current state purely by replaying its event history is **not** how the current specification works. The Event model is explicit that "Events do not replace state": state is maintained on the object itself, and events are a complementary, immutable record of what happened to it. Treat event-based state reconstruction as a plausible future direction for the architecture, not a documented capability of OCOM v0.1.

## 5. Influence Model *(Hypothesis)*

> Everything in this section is exploratory. It extends the normative **Capability** concept (Meta specification) but introduces terms — Influence Provider, Potential Delta, Impact Measurement — that do not currently appear in the OCOM specification. It is included here because the Wiki's brief calls for it, and because capturing it as a clearly labeled hypothesis is more useful than omitting it — but it should not be read as settled architecture.

The specification already defines **Capability**: a governed, implementation-independent description of an ability an object possesses or provides, which may be offered by organizations, teams, employees, AI agents, tools, or platforms, and consumed by other objects, workflows, or systems. The Influence Model is a proposed extension of that concept toward *impact reasoning*:

- **Influence providers** — the Capability providers already defined by the specification (a team, an AI agent, a tool, a partner), reframed as sources of potential operational influence over other objects.
- **Capabilities** — unchanged from the normative definition; what an object can provide or perform.
- **Potential Delta** *(proposed concept, undefined in the specification)* — the hypothesis that the *effect* of exercising a capability against a given object could be modeled as an estimated delta between the object's current state/attributes and its state/attributes if the capability were applied — before it is actually applied.
- **Impact measurement** *(proposed concept, undefined in the specification)* — the hypothesis that, once a capability has been exercised and produced Business Events, the realized effect could be compared back against its predicted Potential Delta to evaluate capability effectiveness over time, echoing the Capability specification's existing (but generic) notion of evaluating capabilities by "effectiveness" and "business value."

Until validated, this layer should be treated as a research direction for a future version of the specification, not as an implementation target.

---

## How the Layers Relate

- No layer replaces another. Objects hold authoritative state; Domains own objects; Events record what happened; Operational Memory explains why it mattered; AI (an advisory capability that spans all layers, per the Reference Architecture's AI Architecture view) analyzes across all of the above without ever becoming the authoritative source of business state, policy interpretation, or ownership decisions.
- Governance applies across every layer, not just at the object or Domain level.

## See Also

- [[Object Model]] — the object, its passport, and its relationships in detail
- [[Lifecycle Management]] — the seven-stage lifecycle model, ownership, and governance
- [[Operational Memory]] — why operational memory exists and how it differs from documentation
- [[Roadmap]] — where the Event Sourcing and Influence layers sit in OCOM's evolution
