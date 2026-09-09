# Publication Model

**Type:** Convenience Representation (informative). **Retells:** [docs/Governance/Publication-Model.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/Publication-Model.md) and [docs/Governance/Publication-Manifest.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/Publication-Manifest.md). **Checked against:** commit `872f3c2`, 9 September 2026.

The Publication Model exists because a re-verification of ocom.uno against the repository found that version identifiers, publication layers and file statuses did not form one unambiguous chain from canonical source to public artifact. The document states that chain once. It is a `Governance/` process document (Status Draft) and adds no principle, no Meta Object and no requirement to the model itself.

## Four version tracks

| Track | Owner | Current value | Changes via |
|---|---|---|---|
| Constitution | `docs/Core/Constitution.md` | v1.0 | Amendment through the ADR route only (see [Governance](Governance)) |
| Core Vocabulary | the 13 `docs/Meta/` term documents | v0.1 | Ordinary ADR Candidate, per term |
| Specification (compiled reading path) | `docs/Specification/*` | v0.2 | Editorial recompilation of the canonical documents |
| Release (public, citable) | GitHub tag, resolved by `Publication-Manifest.md` | `v1.0.0`, Historical | Independent semver track that names one bundle of the other three plus a commit |

The point the document makes: these are four axes, not one. A Release identifier that echoes one component's number invites exactly the mislabeling that happened with `v1.0.0`.

## Five publication tiers

| Tier | Name | What belongs there | Normative weight |
|---|---|---|---|
| 1 | Canonical Source | The granular Markdown under `Core/`, `Meta/`, `Models/`, `Memory/`, `Language/`, `Domains/`, `Entities/`, `Lifecycles/`, `AI/`, `Reference Architecture/`, `Governance/` | The normative text. Nothing downstream adds a requirement |
| 2 | Compiled Publication | `docs/Specification/*`, the reading path | Restates tier 1; must cite which sources it compiles and at what version |
| 3 | Projection | Machine-generated representations of a single canonical document: the Core Vocabulary term cards on ocom.uno, and individually authorized Adoption pages (`CAND-012`, currently Worked Example and First Pilot) | Renders tier 1; carries `source_file`, `source_url`, `history_url`; never edited directly |
| 4 | Convenience Representation | The site homepage, `/changelog`, `/comparisons/*`, and the site-held informative records (`/why`, `/evidence-register`, `/specification/how-to-review`, `/api`, `/observatory`) | Informative, illustrative, no independent normative weight |
| 5 | Consumer Tool | [Shape Check](https://ocom.uno/shape-check), authorized by `CAND-013` | Consumes projections, creates no requirement, not a source of truth |

**Where this wiki sits.** `Publication-Model.md` enumerates site pages under tier 4 and does not mention this wiki. The wiki places itself in the same tier by the same rule: it is informative, it defines nothing, it carries no normative weight, and each page names the canonical file it retells. If a wiki page ever appears to say something the repository does not, the repository wins.

## The Publication Manifest

[Publication-Manifest.md](https://github.com/DenisHogberg/OCOM/blob/main/docs/Governance/Publication-Manifest.md) is the append-only record of what each public Release actually contains. Its one entry so far, for [GitHub Release `v1.0.0`](https://github.com/DenisHogberg/OCOM/releases/tag/v1.0.0):

| Field | Value |
|---|---|
| Commit | `f7a33e238e7c1b11482853fcbba648d350c20fa3` (22 July 2026; published 23 July 2026) |
| Constitution Version | None; the Constitution did not exist at this commit |
| Core Vocabulary Version | 0.1, the 12-term set at that commit (`Organization.md` was added three days later under the same label) |
| Specification Version | 0.2 |
| Status | Historical: the name does not match the scope. Left unmodified in git history, not deleted, not retagged |

The Manifest's own corrected description, for citation purposes:

> "OCOM `v1.0.0`, as actually published, contains the OCOM Core Vocabulary v0.1 and the OCOM Specification v0.2 reading path. It does not contain OCOM Constitution v1.0, which was adopted 26 July 2026, after this release's 22 July 2026 commit. It should not be cited as containing the Constitution or the Architecture Freeze."

The next Release is a placeholder with every field `TBD`; cutting it is deferred until the Release Readiness criteria in the Backlog are met. The release was retitled on 6 September 2026 from "Object-Centric Operational Model" to "Object-Centric Operating Model", the model's actual name; the tag, commit and timestamps are unchanged.

## Which version is authoritative

The document answers six questions; the short form:

1. The authoritative version is whichever Manifest entry is current, not superseded.
2. The documents in it are whatever the entry's `commit` pins; there is no separate document list.
3. The commit is the entry's `Commit` field.
4. The public artifact is the entry's `Published Artifacts` field.
5. The machine-readable representations are the entry's `Machine-readable Projections` field.
6. Whether the site and GitHub publish the same version can be stated as a contract but not enforced from inside the repository.

## Known gaps, as the repository records them

- The Publication Engine that builds ocom.uno is entirely external; the repository holds no code, config or workflow for it and cannot verify which commit the site was built from. Tracked as future work in `Documentation-Debt.md`.
- The JSON-LD and JSON projections of the 13 terms have no versioned source file in the repository; only the Markdown is reviewable.
- `v1.0.0`'s scope does not match its name (documented above).
- Resolved on 4 September 2026: the site had shown Specification v0.1 while the repository stated v0.2; the site was republished with the nine-chapter v0.2 path.

CI in the repository ([.github/workflows/ci.yml](https://github.com/DenisHogberg/OCOM/blob/main/.github/workflows/ci.yml), job `publication-metadata`) checks the repository's own internal consistency: Manifest commits resolve to real commits, the Manifest's Specification version matches the `docs/Specification/*` headers. It does not and cannot check the live site.

## On the site

[/changelog](https://ocom.uno/changelog) carries the four track values (Core Vocabulary v0.1, Specification v0.2, Constitution v1.0, GitHub Release v1.0.0 Historical) and the release notes of the publication platform. [/changes](https://ocom.uno/changes) is the per-term change history. [/observatory](https://ocom.uno/observatory) publishes graph and publication health checks, including which Publication-Model tier every published page states it belongs to.
