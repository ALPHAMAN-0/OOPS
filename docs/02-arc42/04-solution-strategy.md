# 4. Solution strategy

This section explains how the repository meets its goals: small separate programs, the JDK alone, and two independent Maven projects.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Teach one idea at a time | One standalone `.java` file per concept, each with a `main` method (30 files) | [ADR-0002](../04-adr/0002-standalone-java-examples-per-concept.md) |
| Let a learner run anything with only a JDK | Standard library only; no dependencies in either `pom.xml` | [ADR-0004](../04-adr/0004-jdk-standard-library-only.md) |
| Group lessons by topic in the source | One package per lesson folder: `Basic`, `DataType`, `Methods`, `OOP` | [ADR-0005](../04-adr/0005-package-per-topic-folder.md) |
| Show Maven builds for two projects that differ in Java level | Two independent Maven modules, each with its own `pom.xml` and no parent POM (levels 22 and 25) | [ADR-0003](../04-adr/0003-independent-maven-modules-without-parent-pom.md) |
| Give a clear learning path | A fixed reading order: Basic, DataType, Methods, OOP, stated in `README.md` | Not recorded as an ADR; stated in `README.md` |
| Keep reasons for the design visible | Decisions are written as numbered MADR records in `docs/04-adr/` | [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |

## Structure

The structure follows the topics. Each topic has its own folder, listed in [§5](05-building-block-view.md). The two Maven modules sit apart from the lessons, in `Java OOPS and Some Probelms/`.

## Quality approach

The repository relies on comments and small programs for learnability. It has no automated checks. Verification is left to the reader and to the maintainer's review. See [§10](10-quality-requirements.md).

## Existing documents

The root `README.md`, `ARCHITECTURE.md` and `CLAUDE.md` describe the same structure in more detail. The docs set in `docs/` links to them and does not copy them.

**Evidence:** `README.md` (Prerequisites, Contents), `ARCHITECTURE.md`, `Java OOPS and Some Probelms/Inharitance/pom.xml`, `Java OOPS and Some Probelms/Class_And_Objects/pom.xml`, `.gitignore`
