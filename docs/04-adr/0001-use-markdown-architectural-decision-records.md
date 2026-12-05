---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this repository were not written down, so the reasons behind the current layout of lessons, Maven modules and tooling are hard to recover. How should decisions be recorded so they stay next to the code and are easy to review?

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, is reviewed in the same commit (or pull request) as the code change, and has a well-known structure that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the layout is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change to the architecture includes a new ADR in the same commit (or pull request), and the [ADR index](README.md) lists every record. Reviewers check this with the [review checklist](../01-docs-as-code/README.md#review-checklist-for-every-pull-request).

## More Information

This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`. Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: commit `dafba7d`, which added the first records under `docs/adr/`. Decisions 0002 to 0005 were backfilled from the same code. MADR: https://adr.github.io/madr/
