---
status: accepted
date: 2026-04-23
decision-makers: project maintainers
---

# Use only the JDK standard library

## Context and Problem Statement

The lessons teach core Java and OOP, and the two Maven modules are small. Should the examples depend on third-party libraries or frameworks?

## Considered Options

* Use only the JDK standard library
* Add a test framework such as JUnit
* Add a code generator such as Lombok

## Decision Outcome

Chosen option: "Use only the JDK standard library", because the examples build with a JDK alone, nothing needs to be downloaded, and the lessons show the code (getters, setters, constructors) that a generator would hide.

### Consequences

* Good, because nothing needs to be downloaded, and the examples build with a JDK alone.
* Good, because there is no version drift between dependencies.
* Bad, because no test framework is available for the examples.
* Bad, because some boilerplate is repeated across the lessons.

### Confirmation

Neither `pom.xml` declares a `<dependency>` (checked on 2026-12-06). The Java sources import only standard packages: `java.time.LocalDate` in the Inheritance `Main` class, and `java.util.ArrayList`, `java.util.Arrays` and `java.util.List` in `BASIC/DataType/NonPrimitiveType.java`.

## Pros and Cons of the Options

### Add a test framework such as JUnit

* Good, because tests could check the example output.
* Bad, because a dependency must be downloaded and kept current, and test code is new material for beginners.
* Neutral, because the repository is for learning the language, and no tests were written (inferred reason for not choosing it).

### Add a code generator such as Lombok

* Good, because there is less boilerplate in classes.
* Bad, because it hides the getters, setters and constructors that the lessons teach.
* Neutral, because the encapsulation and constructor lessons show the code that such a tool would generate (inferred reason).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Java OOPS and Some Probelms/Inharitance/pom.xml` and `Java OOPS and Some Probelms/Class_And_Objects/pom.xml` (no dependencies in either, first added in commit `d1d6fc5`, 2026-04-23), `BASIC/DataType/NonPrimitiveType.java`, `BASIC/OOP/EncapsulationExample.java`. The original reasoning was not recorded; points marked (inferred) are reconstructed. Without tests, changes to a lesson can break its output unnoticed (see [R-01](../02-arc42/11-risks-and-technical-debt.md)).
