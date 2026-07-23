# Lifecycle Management

**Wiki Status:** Foundational (v0.1) · **Type:** Informative, with one clearly marked hypothesis section
**Grounded in:** Models specification (Lifecycle, State), Lifecycles specification (Lifecycles, Operational Lifecycle), Meta specification (Ownership)

← Back to [[Home]] · See also [[Object Model]] · [[Architecture]]

---

## The Normative Lifecycle Model

Per the Models specification, a **Lifecycle** is "the complete set of States and permitted State Transitions that define the operational existence of an Entity." Every object has exactly one lifecycle. A lifecycle must:

- define exactly one initial State;
- define one or more operational States;
- define explicit, permitted State Transitions — anything not explicitly permitted is invalid;
- optionally define one or more terminal States, at which no further transition is permitted unless one is explicitly defined.

At any point in time, an object occupies **exactly one** valid state defined by its lifecycle — never zero, never more than one, and never a state outside the lifecycle's own definition.

The specification currently publishes five reusable, named lifecycles that entities reference rather than redefine: **Financial**, **Commercial**, **Content**, **Operational**, and **Organizational**. The Operational Lifecycle, for example, defines a concrete state machine (Created → Assigned → In Progress ⇄ On Hold → Completed/Cancelled → Archived) for work items such as tasks, tickets, and incidents, complete with an explicit table of valid transitions and an explicit list of prohibited ones.

## The Object Maturity Lifecycle *(current documentation model)*

> **Status note:** the seven-stage model below is the lifecycle this Wiki documents at the request of the OCOM documentation initiative. It does not currently appear as one of the five named Standard Lifecycles in the specification (Financial, Commercial, Content, Operational, Organizational) — those describe the operational life of object *instances* within a running enterprise. This model instead describes how an object *type*, capability, or operational concept matures within OCOM itself, from first recognition to retirement. It is preserved here for research and documentation purposes and should be read as a draft candidate for future formal inclusion in the Lifecycles specification, not as an already-normative sixth standard lifecycle.

1. **Emerging** — the object or concept has been identified as operationally significant but is not yet formally described. It exists in observation or discussion, not yet in the model.
2. **Recognized** — the object has been named and acknowledged as a distinct operational concept, but its attributes, relationships, and governance are not yet defined.
3. **Structured** — the object has a defined shape: identity, attributes, relationships, and an owning Domain are specified, even if not yet validated in practice.
4. **Validated** — the object's definition has been checked against real operational use — reviewed, tested, or piloted — and found consistent.
5. **Operational** — the object is in active, governed use as part of normal enterprise operation.
6. **Optimized** — the object's definition, relationships, or governance have been refined based on accumulated operational experience and Operational Memory.
7. **Retired** — the object is no longer in active use; its identity and history are preserved for audit and traceability, consistent with the specification's requirement that identity, once assigned, is never reused.

> **Important caveat, stated explicitly per the documentation brief:** early lifecycle states may be consolidated in future versions of this model after further validation (for example, *Emerging* and *Recognized* may prove difficult to distinguish operationally). The current seven-state model remains preserved as-is for research and documentation purposes until that validation occurs.

## Lifecycle Ownership

Lifecycle governance follows object ownership, not the other way around. Per the Ownership specification, every object has one or more assigned Owners who are accountable for its lifecycle, integrity, and operational consistency — ownership is explicit and traceable, and shall never be left implicit (Core Principle 3). Recognized Ownership Types include Business Owner, Operational Owner, Technical Owner, Data Owner, Process Owner, Product Owner, AI Owner, and Custodian; organizations may define additional types as needed. Ownership may be shared, but shared ownership must define explicit responsibility boundaries so accountability is never diluted, and it may be delegated, provided the delegation preserves accountability, defines what was delegated, identifies the delegate, and specifies a validity period.

## Transition Rules

A state transition is a first-class, governed thing in OCOM — not an incidental side effect of business logic. Each transition may define:

- triggering conditions;
- validation requirements;
- business constraints;
- permitted actors (who may execute the transition);
- the resulting state.

Undefined transitions are invalid by construction. The Operational Lifecycle's own transition table illustrates the pattern concretely: `Created → Assigned` is valid, but `Created → Completed` is explicitly listed as an invalid transition, and `Archived → Any State` is prohibited outright because Archived is terminal.

## Governance

Lifecycle governance is a Domain responsibility. A Domain governs the lifecycle transitions of the objects it owns, enforces the policies attached to those transitions, and is the accountable party when a transition's validation or approval requirements are not met. Governance activities across the object's life — ownership assignment, delegation, transfer, and eventual retirement — must remain traceable, and the resulting audit history must be preserved immutably; it is never removed, only added to.

## RACI Concept *(Hypothesis)*

> **The term "RACI" does not appear anywhere in the OCOM specification.** It is a widely used enterprise governance pattern (Responsible, Accountable, Consulted, Informed) offered here only as an illustrative way to read the specification's existing Ownership model — not as a new normative requirement. Nothing below should be taken as part of OCOM v0.1.

The specification's Ownership Types map loosely onto RACI roles for a given lifecycle transition:

| RACI role | Closest OCOM concept |
|---|---|
| Responsible | The Owner (or delegate) who executes or is directly accountable for the transition |
| Accountable | The Business Owner or Domain accountable for the object overall |
| Consulted | Capability providers or Policy owners whose input a transition's validation rules require |
| Informed | Other Domains or Relationships that reference the object and are notified via its Business Events |

This mapping is offered as a starting point for organizations that already think in RACI terms and want a bridge into OCOM's Ownership model — it is not a substitute for the normative Ownership and Governance specifications, which should always be treated as authoritative.

## See Also

- [[Object Model]] — the object whose lifecycle this page describes
- [[Architecture]] — how the Lifecycle Management Layer relates to Object, Memory, Event, and Influence layers
- [[Operational Memory]] — how lifecycle history and decisions are preserved as knowledge
