# 4. Solution Strategy

The repository solves the learning problem with small, separate programs. Each program covers one idea, so a learner can read and run it alone.

| Choice | Reason in the repo | Detail | Decision record |
|--------|--------------------|--------|-----------------|
| Plain Java SE, no frameworks | The README teaches core Java. No libraries are declared | Standard library only | [ADR-0004](../adr/0004-jdk-standard-library-only.md) |
| One standalone file per concept | Each lesson is self-contained | 30 files, each with a `main` method | [ADR-0002](../adr/0002-standalone-java-examples-per-concept.md) |
| One package per lesson folder | Grouping by topic | `Basic`, `DataType`, `Methods`, `OOP` | [ADR-0005](../adr/0005-package-per-topic-folder.md) |
| Two independent Maven modules | Two mini-projects, each with its own settings | Compiler levels 22 and 25, no parent POM | [ADR-0003](../adr/0003-independent-maven-modules-without-parent-pom.md) |
| Fixed reading order | A structured learning path | Basic, DataType, Methods, OOP | (not recorded as an ADR, stated in `README.md`) |
| Decisions recorded as ADRs | Reasons should be visible | Files in `docs/adr/` | [ADR-0001](../adr/0001-record-architecture-decisions.md) |

## Structure

The structure follows the topics. Each topic has its own folder, and the folders are listed in [§5](05-building-block-view.md). The two Maven modules sit apart from the lessons, in `Java OOPS and Some Probelms/`.

## Quality approach

The repository relies on comments and small programs for learnability. It has no automated checks. Verification is left to the reader and to the maintainer's review. See [§10](10-quality-requirements.md).

## Existing documents

The root `README.md`, `ARCHITECTURE.md` and `CLAUDE.md` describe the same structure in more detail. The docs set in `docs/` links to them and does not copy them.
