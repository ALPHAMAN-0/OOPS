# ADR-0002: Teach each concept as a standalone Java file

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

The lessons live in four folders: `BASIC/Basic`, `BASIC/DataType`, `BASIC/Methods` and `BASIC/OOP`. They hold 30 `.java` files. Each file has its own `main` method and shows one idea. The root `README.md` tells readers to compile a file with `javac` and run it with `java`. None of the four folders has a build file.

## Decision

We keep each lesson as a standalone `.java` file. A reader compiles it with `javac` and runs it with `java`. The lesson folders have no build file.

## Alternatives Considered

### Alternative 1: One Maven or Gradle module per lesson folder

- **Pros**: Standard build commands, a place for dependencies and tests.
- **Cons**: Extra files for each folder. More setup before a reader can run anything.
- **Why not**: (inferred) The lessons use only the standard library, so a build file adds little for a beginner. Maven is used only for the two mini-projects (see [ADR-0003](0003-independent-maven-modules-without-parent-pom.md)).

### Alternative 2: Interactive notebooks or JShell scripts

- **Pros**: Code and output can be shown together.
- **Cons**: Needs another tool. Files do not match the `javac` workflow in the README.
- **Why not**: (inferred) The repository contains no notebook files and the README names only `javac`, `java` and IDEs.

## Consequences

### Positive

- A reader can run any single lesson file with a JDK and nothing else.
- Each file is small enough to read in one sitting.

### Negative

- No build, test or lint step covers the lessons.
- Files in the same folder that declare the same class name cannot be compiled together. See [risk R-03](../architecture/11-risks-and-technical-debt.md).

### Risks

- Lesson files declare a `package` line, which can stop `java X` from finding the class when it is run from the file's own folder. This is inferred from the source and has not been run. See [risk R-04](../architecture/11-risks-and-technical-debt.md).
