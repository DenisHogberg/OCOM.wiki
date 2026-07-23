# OCOM — Object-Centric Operational Model

**Wiki Status:** Foundational (v0.1) · **Type:** Informative — Documentation Layer
**Source Specification:** OCOM Specification v0.1 (Core, Meta, Models, Language, Lifecycles, Memory, Domains, Reference Architecture)
**Last Updated:** 2026-07-23

> This Wiki is the documentation layer for OCOM. It does not replace the normative specification — it explains, contextualizes, and navigates it for architects, developers, researchers, and contributors. Where content goes beyond what the specification currently defines, it is explicitly labeled **Hypothesis**.

---

## Navigation

| Page | Purpose |
|---|---|
| [[Home]] | Overview, problem statement, core principles (this page) |
| [[Architecture]] | Conceptual architecture — Object Model, Lifecycle, Operational Memory, Event, and Influence layers |
| [[Object Model]] | The operational object, its passport, identity, and relationships |
| [[Lifecycle Management]] | The object lifecycle model, ownership, transitions, governance |
| [[Operational Memory]] | Why organizations lose knowledge, and how OCOM preserves it |
| [[Roadmap]] | Phased evolution of the specification, from concept to standard |

---

## What Is OCOM

**OCOM (Object-Centric Operational Model)** is a technology-independent operational modeling framework for describing how organizations function. Instead of describing an enterprise through the software that runs it, the departments that staff it, or the processes that move work through it, OCOM describes the enterprise through **operational objects** — the identifiable, governable things an organization creates, owns, transforms, and retires over time.

An operational object is any managed element with business meaning: a customer, a partner, a campaign, a payment, a contract, a piece of content, a team capability. In the specification's own words, Object is "the fundamental architectural construct used to represent any managed element within an organization" — every higher-level concept in OCOM (Entity, Domain, Workflow, Event, Lifecycle, Agent) is a specialization of this one abstraction.

OCOM is deliberately **implementation-independent**: it does not prescribe databases, APIs, programming languages, or vendors. Technology implements the model; it never defines it. This makes OCOM equally addressable by humans, software systems, and AI.

## The Problem OCOM Addresses

Operational knowledge in most organizations is scattered across documents, applications, teams, and platforms. As the organization evolves, that knowledge fragments, duplicates, drifts out of sync, and becomes difficult to maintain or trust. Existing modeling approaches tend to describe only a slice of the picture — a process diagram, an org chart, a database schema, a service architecture — rather than the operational system as a whole, and rarely survive the technology or reorganization that made them necessary.

OCOM exists to give organizations a single, stable operational language that:

- describes the organization independently of the systems used to run it;
- stays legible as software, structures, and teams change underneath it;
- is interpretable consistently by both people and AI.

## Limitations of Traditional Process-Centric Models

Traditional organizational modeling is largely **process-centric**: it describes the organization as a sequence of activities (a workflow, a swimlane diagram, a business process model). This view has recurring limitations:

- **Processes describe motion, not state.** A process shows what happens between two points but says little about what an object *is* at any given moment, or how it got there.
- **Processes are technology-coupled.** Process models are frequently drawn around the systems that execute them, so they age out the moment those systems change.
- **Processes fragment ownership.** A single process typically crosses many departments, making it hard to assign one accountable owner for the thing the process is actually acting on.
- **Processes discard history.** Once a process instance completes, the operational reasoning behind it — the decisions, the context, the exceptions — is rarely preserved in a reusable form.
- **Processes don't compose well with AI.** A process diagram tells a machine what sequence to follow, not what the underlying objects, their states, and their relationships mean — which is what AI reasoning actually needs.

OCOM does not discard process — Workflow remains a first-class concept in the specification — but it refuses to treat process as the *primary* unit of organizational meaning. The object being acted upon is primary; the process is one of the things that acts upon it.

## Core Hypothesis

> **Organizations can be modeled more effectively through operational objects, their states, relationships, events, and lifecycle evolution — rather than through the processes that act on them.**

This is the foundational hypothesis of OCOM. It is treated as a hypothesis deliberately: OCOM v0.1 is an evolving specification, not a finished standard, and this Wiki exists in part to accumulate the evidence, examples, and edge cases that will validate, refine, or challenge it.

## Core Principles

These principles restate, in narrative form, the ten normative principles defined in the specification (Core-02 Principles). Refer to that document for the authoritative wording.

- **Objects as primary operational units** — every operational concept is represented through an identifiable Object; Objects are the primary building blocks of the model, not software, departments, or processes (Principle 1, Principle 2).
- **Lifecycle-driven management** — every Object has exactly one Lifecycle, and operational activity exists to move an Object through that lifecycle in a controlled way (Principle 4). See [[Lifecycle Management]].
- **State transitions** — significant operational change is represented as an explicit, governed transition from one defined State to another; undefined transitions are invalid.
- **Object passports** — *(Hypothesis, not yet part of the normative specification)* the idea that an Object's identity, metadata, classification, ownership, and lifecycle position can be read together as a single, persistent "passport" for that Object. See [[Object Model]] for how this maps onto the normative Identity, Metadata, Classification, and Ownership specifications.
- **Operational memory** — Objects can be enriched with contextual knowledge (observations, evidence, decisions, recommendations) that supplements, but never overrides, their authoritative state. See [[Operational Memory]].
- **Event sourcing** — every meaningful occurrence produces an immutable Business Event; events are facts, not behavior, and corrections are made by recording new events, never by editing old ones. See [[Architecture]] for how this differs from full event-sourced state reconstruction, which remains a hypothesis.
- **Influence / capability model** — *(Hypothesis, not yet part of the normative specification)* Objects, teams, and systems expose governed Capabilities describing what they can provide or perform; the Wiki extends this into an exploratory "Influence Model" for reasoning about impact. See [[Architecture]].
- **Entity-based governance** — accountability is explicit and attached to the object, never implicit: every Object has a defined Owner, and every Domain governs the Objects it owns (Principle 3, Principle 5).

## Intended Audience

This specification and its Wiki are written for Enterprise Architects, Operations Leaders, Solution Architects, System Designers, Business Analysts, Product Organizations, Software Engineers, AI Engineers, and Researchers.

## Where to Go Next

- New to OCOM? Start with [[Architecture]] for the conceptual model, then [[Object Model]] for the building block itself.
- Evaluating governance? Go to [[Lifecycle Management]].
- Interested in AI and knowledge retention? Go to [[Operational Memory]].
- Want to know what's next? Go to [[Roadmap]].
