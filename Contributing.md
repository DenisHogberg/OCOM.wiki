# Contributing

**Type:** Convenience Representation (informative). **Retells:** [CONTRIBUTING.md](https://github.com/DenisHogberg/OCOM/blob/main/CONTRIBUTING.md), [CI-DESIGN.md](https://github.com/DenisHogberg/OCOM/blob/main/CI-DESIGN.md), and the change process in [docs/Governance/](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/README.md). **Checked against:** commit `872f3c2`, 9 September 2026.

The whole of `CONTRIBUTING.md` is two sentences: contributions are welcome, and major architectural changes should be discussed before a Pull Request is opened. Everything below is context from other repository files on what "discussed" means in practice.

## What kind of change you are making

`Release-Workflow.md`, step 1, distinguishes two sources of a document change:

- **Architectural.** Anything that would change what OCOM says: a term, a principle, a model, a conformance rule. This enters through the pipeline in [Standard Evolution Methodology.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/Standard%20Evolution%20Methodology.md): a Reference Case, recorded as an Observation, escalated only once a Repeated Pattern exists, then an ADR Candidate and a Chief Architect Decision. A Pull Request that edits the Core directly is not the route; a Reference Case never modifies the Core directly (Rule 5). During the Architecture Freeze (`CAND-007`) a proposal is first checked against the existing Backlog, then against Architecture Principles 1 and 5 of `Architecture-Principles.md` ("Specification Defines Contracts, Not Products"; "Reader Is Reference, Not Authority"), and only then, if it survives, treated as a Freeze-exception candidate. See [Governance](Governance).
- **Editorial or presentational.** Corrections, formatting, publication metadata, navigation. No governance decision is required, but the basis must be stated ("editorial, no architectural content").

## Filing a technical objection

The site's [How to Review](https://ocom.uno/specification/how-to-review) page carries the nine review questions and the filing route. The Reference Case template is in `Standard Evolution Methodology.md` (Reference Case Methodology): Purpose, Expressive Coverage, Boundary Conditions, Boundary Tags from the controlled vocabulary, External Assurance, Architectural Observations, Core Impact, Decision. A case that shows the existing Core is sufficient is a valid and complete outcome, not a failure. The repository asks for External Assurance where practicable so that evidence stays distinguishable from hypothesis; OBS-003 records what happens when a case arrives without it.

Commercial questions (market, pricing, business model) are out of scope by design; the specification makes no claims there, so there is nothing to review.

## What CI checks on every push and Pull Request

[.github/workflows/ci.yml](https://github.com/DenisHogberg/OCOM/blob/main/.github/workflows/ci.yml), with the reasoning in `CI-DESIGN.md`. Continuous integration only: no deploy, no publish, no release.

| Job | What it does |
|---|---|
| `required-documents` | Confirms `README.md`, `LICENSE`, `CONTRIBUTING.md`, `CHANGELOG.md`, `ROADMAP.md`, `CI-DESIGN.md`, `docs/README.md` and `docs/PROJECT_STATUS.md` exist |
| `markdown-lint` | markdownlint with [.markdownlint-cli2.jsonc](https://github.com/DenisHogberg/OCOM/blob/main/.markdownlint-cli2.jsonc); several default rules are disabled because they conflict with repository conventions (flat `#` sections, the `<!-- nav:start -->` block before every title, language-less fenced blocks) |
| `link-check` | lychee over every `*.md`; internal link integrity is the highest-value check because nearly every file depends on the `[← Back] · [↑ Up] · [Next →]` navigation block |
| `publication-metadata` | Manifest commits resolve to real commits; the Manifest's Specification version matches `docs/Specification/*`; `Entities/Overview.md` stays Draft; an advisory heuristic for dangling normative references |

Third-party actions are pinned to commit SHAs; Dependabot proposes updates as reviewable PRs.

## Conventions to keep

From [Documentation-Standards.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/Documentation-Standards.md): ATX headings only; `-` as the only list marker; tables always with a header row and a separator row; a Revision History table in every document; ASCII diagrams inside `text` code fences; prose references by document name rather than inline links inside normative body text. Status values are Draft, Informative, Reserved and Planned, with the meanings that document gives them. `CI-DESIGN.md` adds that nearly every document opens with the `<!-- nav:start -->` navigation block, which is what the link check protects. Registers such as Architecture Observations, ADR Candidates and the Publication Manifest are append-only: a superseded entry is marked, never rewritten to look as if it always said what it now says. Normative key words are defined once, in `Core/Manifest.md` (RFC 2119 as amended by RFC 8174), and are not to be restated elsewhere.

## Licensing of contributions

Specification text under `docs/` is CC BY 4.0 ([LICENSE-docs.md](https://github.com/DenisHogberg/OCOM/blob/main/LICENSE-docs.md)); code, if any, is Apache-2.0 ([LICENSE](https://github.com/DenisHogberg/OCOM/blob/main/LICENSE)).

## About this wiki

The wiki is a convenience layer and not the place to propose a change to the model. A correction to something the wiki says about the repository is welcome on the wiki; a correction to what the repository itself says goes to the repository, through the routes above. Each wiki page names the file it retells and the commit it was checked against, so a reader can tell when a page has fallen behind.
