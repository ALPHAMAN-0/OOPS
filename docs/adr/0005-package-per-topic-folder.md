# ADR-0005: Use one package per lesson folder

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

The lesson files under `BASIC/` declare a package that matches their folder: `Basic`, `DataType`, `Methods` or `OOP`. The Maven modules use `org.example` instead. Several files in the same package declare the same top-level class names. For example, `Animal`, `Dog` and `Cat` appear in more than one file of `BASIC/OOP`.

## Decision

Each lesson folder under `BASIC/` uses one package named after the folder. The Maven modules use the package `org.example`.

## Alternatives Considered

### Alternative 1: No package line in lesson files

- **Pros**: The file can be run from its own folder with `java` and the class name alone.
- **Cons**: The package no longer shows the topic.
- **Why not**: (inferred) The folder names already group the lessons, but the package names make the topic visible in the source.

### Alternative 2: One package for all lessons

- **Pros**: One name to remember.
- **Cons**: Topic grouping disappears from the source. Same-named classes clash more often.
- **Why not**: (inferred) Grouping by topic was the intent of the folder layout.

## Consequences

### Positive

- Package names show the topic of each file.

### Negative

- Running a file from its folder with `java X` may fail, because the class belongs to the package (inferred, not run).
- Same-named classes in one package cannot be compiled together. See [risk R-03](../architecture/11-risks-and-technical-debt.md).

### Risks

- The run instructions in `README.md` and the package lines can disagree. See [risk R-04](../architecture/11-risks-and-technical-debt.md).
