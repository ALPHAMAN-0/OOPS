# ADR-0004: Use only the JDK standard library

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

Neither Maven POM declares a dependency. The Java sources import only standard packages: `java.time.LocalDate` in the Inheritance `Main` class, and `java.util.ArrayList`, `java.util.Arrays` and `java.util.List` in `BASIC/DataType/NonPrimitiveType.java`. The lessons show basic language features, such as getters and setters written by hand in `BASIC/OOP/EncapsulationExample.java`.

## Decision

The examples use only the Java standard library. No third-party library is declared in any pom.xml.

## Alternatives Considered

### Alternative 1: Add a test framework such as JUnit

- **Pros**: Tests could check the example output.
- **Cons**: A dependency to download and keep current. Test code is new material for beginners.
- **Why not**: (inferred) The repository is for learning the language, and no tests were written.

### Alternative 2: Add a code generator such as Lombok

- **Pros**: Less boilerplate in classes.
- **Cons**: Hides the getters, setters and constructors that the lessons teach.
- **Why not**: (inferred) The encapsulation and constructor lessons show the code that such a tool would generate.

## Consequences

### Positive

- Nothing to download. The examples build with a JDK alone.
- No version drift between dependencies.

### Negative

- No test framework is available for the examples.
- Some boilerplate is repeated across the lessons.

### Risks

- Without tests, changes to a lesson can break its output unnoticed. See [risk R-01](../architecture/11-risks-and-technical-debt.md).
