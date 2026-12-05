---
status: accepted
date: 2024-12-01
decision-makers: project maintainers
---

# Teach each concept as a standalone Java file

## Context and Problem Statement

The lessons live in four folders: `BASIC/Basic`, `BASIC/DataType`, `BASIC/Methods` and `BASIC/OOP`. They hold 30 `.java` files. Each file has its own `main` method and shows one idea. How should the lessons be packaged so a beginner can run one idea at a time?

## Considered Options

* Each lesson is a standalone `.java` file, compiled with `javac` and run with `java`
* One Maven or Gradle module per lesson folder
* Interactive notebooks or JShell scripts

## Decision Outcome

Chosen option: "Each lesson is a standalone `.java` file", because a reader can run any single file with a JDK and nothing else, and the README already teaches the `javac` and `java` workflow. The lesson folders have no build file.

### Consequences

* Good, because a reader can run any single lesson file with a JDK and nothing else.
* Good, because each file is small enough to read in one sitting.
* Bad, because no build, test or lint step covers the lessons.
* Bad, because files in the same folder that declare the same class name cannot be compiled together (see [R-03](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

Each `.java` file under `BASIC/` has a `main` method (30 of 30 files, checked by search on 2026-12-06). No `pom.xml` or Gradle file exists in the `BASIC/` folders.

## Pros and Cons of the Options

### One Maven or Gradle module per lesson folder

* Good, because build commands are standard, and there is a place for dependencies and tests.
* Bad, because each folder needs extra files and a reader needs more setup before running anything.
* Neutral, because the lessons use only the standard library, so a build file adds little for a beginner (inferred).

### Interactive notebooks or JShell scripts

* Good, because code and output can be shown together.
* Bad, because it needs another tool, and the files would not match the `javac` workflow in `README.md`.
* Neutral, because the repository contains no notebook files (inferred reason for not choosing it).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `BASIC/` (first lesson files added in commit `3a68657`, 2024-12-01), `README.md`, `docs/04-adr/`. The original reasoning was not recorded; points marked (inferred) are reconstructed. See also [ADR-0003](0003-independent-maven-modules-without-parent-pom.md) for the Maven modules and [ADR-0005](0005-package-per-topic-folder.md) for packages.
