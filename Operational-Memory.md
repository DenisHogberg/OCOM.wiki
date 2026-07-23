# Operational Memory

**Wiki Status:** Foundational (v0.1) · **Type:** Informative
**Grounded in:** Memory specification (Memory, Memory Record, Layered Memory, Evidence Overlay, Confidence, Write-back Governance, Retention), Reference Architecture (Operational Memory Architecture)

← Back to [[Home]] · See also [[Architecture]] · [[Object Model]]

---

## Why Organizations Lose Operational Knowledge

Operational knowledge — the reasoning behind a decision, the evidence that justified an exception, the context that explained an anomaly — is rarely captured anywhere durable. It lives in people's heads, in chat threads, in the notes of whoever handled a case, or nowhere at all. When that person leaves, the ticket closes, or the system is replaced, the knowledge goes with it. What typically survives is the *transactional* record — the current state, the final value — while the *why* behind it evaporates.

This is precisely the gap OCOM's Memory specification is designed to close: "Memory is the operational capability to retain information beyond a single execution context," treated as a governed business capability in its own right rather than an incidental implementation detail.

## Documentation vs. Operational Memory

It's worth being precise about the difference, since the two are easy to conflate:

- **Documentation** is authored, static, and describes the *model* — what an object type is, how it should behave, what its lifecycle looks like. It changes when someone deliberately edits it.
- **Operational Memory** is accumulated, per-object, and describes what has actually *happened* and been *learned* about a specific object instance over time — observations, evidence, recommendations, investigations, AI assessments, and historical context. It grows continuously as the object lives, without anyone needing to "author" it in the traditional sense.

Architecturally, Operational Memory **enriches** objects — it associates knowledge with them — but it never becomes part of their authoritative business state, and it never overrides the decisions of the owning Domain. The specification is explicit on this boundary: memory "supplements Business Objects without replacing authoritative business information."

## Events as Organizational Memory Units

Business Events — the immutable record of what happened to an object — are one of the foundational sources Operational Memory is built from. Where an Event records the bare fact ("this transition occurred, at this time, for this reason code"), a Memory Record can attach the surrounding context: why it mattered, what evidence supported it, what confidence to place in that assessment. Every Memory Record must define, at minimum, an identifier, a subject (the object or context it concerns), a memory type (fact, observation, decision, preference, rule, relationship, summary, inference, prediction, or exception), a value, a memory layer, a status, and a creation date — a deliberately structured shape, so that "operational memory" never degenerates into an unstructured notes field.

## Decisions and Context Preservation

Because "Decision" is itself a first-class Memory Record type, OCOM treats the *reasoning behind a choice* as something worth retaining with the same rigor as the choice's outcome. Every memory entry — a decision included — is required to preserve:

- **provenance and authorship** — who or what created it, and when;
- **evidence** — a reference to the Evidence Records that justify it, so the memory is explainable rather than asserted;
- **confidence** — an estimate of how reliable the retained knowledge is, particularly important where AI contributed the observation;
- **governance** — write, update, and approval permissions, plus a retention policy;
- **an immutable audit trail** — creator, creation time, modifier, modification reason; audit information is never removed, only added to.

This is what separates operational memory from a free-text comment field: every entry is attributable, evidence-backed where applicable, and governed, which is what makes it trustworthy enough to make future decisions from.

## Historical Reconstruction

Operational Memory evolves on its own timeline, independent of the lifecycle of the object it's attached to — it can be created, enriched, superseded, archived, and retained on its own schedule, and historical memory remains available according to organizational retention governance rather than disappearing when the object moves to a new lifecycle state. Combined with the object's own Business Event history, this means the *full operational story* of an object — not just its current state, but how it got there and why — can, in principle, be reconstructed after the fact: what happened (Events), and what it meant at the time (Memory).

Artificial Intelligence participates in this layer directly: it may generate observations, summarize operational history, recommend actions, and estimate confidence over accumulated memory — but AI-generated memory is held to the same governance as any other, must preserve provenance and confidence, and does not become authoritative business information unless accepted through a governed business process.

## See Also

- [[Architecture]] — the Operational Memory Layer in context alongside Object, Lifecycle, Event, and Influence layers
- [[Object Model]] — the objects that Operational Memory is associated with
- [[Lifecycle Management]] — how lifecycle transitions generate the Events that Operational Memory contextualizes
