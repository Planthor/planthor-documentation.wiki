# Documentation governance

> **Status:** Active  
> **Owner:** Planthor maintainers  
> **Last verified:** 2026-09-01  
> **Canonical source:** GitHub Wiki (`master`)

This Wiki is the canonical English source for Planthor's human-authored product,
requirements, and architecture documentation. The public Docusaurus site is a
generated publishing mirror and must not be edited as a competing source.

## Source ownership

| Information | Authoritative source | Supporting copy |
| --- | --- | --- |
| Vision, roadmap, features, user stories, acceptance criteria | This Wiki | Generated Docusaurus pages |
| C4 architecture, ERD, integrations, and ADRs | This Wiki | Generated Docusaurus pages |
| API routes and schemas | Build-generated OpenAPI from `planthor-backend` | [API overview](API-Overview) |
| UI visual specifications | Figma and `planthor-ios-application/DESIGN.md` | Behavioral requirements in this Wiki |
| Build, test, configuration, and repository structure | The affected repository's `README.md` and `AGENTS.md` | Links from this Wiki |
| Current quality measurements | SonarCloud | Status badges and reports |
| Vietnamese documentation | Docusaurus translation of this Wiki | Translation-status marker |

When sources disagree, resolve the conflict in the authoritative source first.
Repository READMEs summarize their component and link here; they do not duplicate
product roadmaps, use cases, or system architecture.

## Page lifecycle

- **Draft:** Proposed content that is not yet an accepted Planthor contract.
- **Active:** Accepted guidance or requirements. Implementation status is tracked
  separately and must not be inferred from this label.
- **Superseded:** Replaced by a linked page or ADR and retained for traceability.
- **Archived:** Historical context that is not valid for current implementation.

Every maintained page starts with `Status`, `Owner`, `Last verified`, and
`Canonical source`. Architecture pages also name the repositories they were
verified against when that detail matters.

## Requirement format

Each new capability is written as a user story:

> As an athlete, I want **a capability** so that **a measurable outcome**.

Acceptance criteria use observable Given/When/Then behavior. Business rules use
the domain vocabulary from the backend (`Member`, `PersonalPlan`, `ActivityLog`,
`ExternalConnection`, and related value objects). Requirements do not prescribe
classes, widgets, database documents, or other implementation details unless an
accepted ADR makes that constraint part of the system design.

## Architecture decisions

Create one page per decision using `ADR-NNN-Short-Title.md`. Each ADR contains:

1. Status and decision date.
2. Context and decision drivers.
3. Decision.
4. Positive and negative consequences.
5. Links to superseded or related decisions.

Accepted ADRs are immutable except for corrections and status changes. A changed
decision receives a new ADR that supersedes the old one.

## Editing workflow

1. Update a local clone of `planthor-documentation.wiki`.
2. Cross-check product behavior with current code, OpenAPI, Figma, and accepted ADRs.
3. Run the documentation validation and Docusaurus build from the sibling
   `planthor-documentation` repository.
4. Push the Wiki commit only after validation succeeds.
5. Update Vietnamese translations separately. English publication is not blocked,
   but an out-of-date translation must show its stale marker.

Small browser edits are acceptable for spelling or broken links. Structural or
behavioral changes use the local workflow so they can be validated before push.
