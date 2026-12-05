# ADR-0001: Record architecture decisions

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the repository has no dated decision record.

## Context

The repository is a set of Java teaching programs. Its root `README.md` and `ARCHITECTURE.md` describe what is in the folders, but they do not record why the layout and tooling were chosen. Later changes, such as new lesson folders or new Maven modules, need a place where the reasons are written down and can be reviewed.

## Decision

We record architecture decisions as numbered Markdown files in `docs/adr/`, in the Nygard format described at adr.github.io. Each record has a status, and an accepted record is not rewritten. A changed decision gets a new record that supersedes the old one.

## Alternatives Considered

### Alternative 1: Keep decisions only in ARCHITECTURE.md

- **Pros**: The file already exists at the repository root, so no new folder is needed.
- **Cons**: One file mixes stack notes, folder layout and reasons. It has no status or date per decision.
- **Why not**: (inferred) A single file cannot show that a decision was replaced later.

### Alternative 2: Do not write decisions down

- **Pros**: No upkeep.
- **Cons**: The reasons for the layout stay with the author.
- **Why not**: (inferred) The repository is meant to be read by learners and by future contributors, so the reasons should be visible.

## Consequences

### Positive

- Each decision has one file, a status and a stable number.
- Reviewers can see which decisions shape the code.

### Negative

- Each new decision adds a file that must be kept up to date.

### Risks

- Records may be skipped for small changes, so the record set can fall behind the code. The rules in [docs/README.md](../README.md) ask for a new record for each new architectural decision.
