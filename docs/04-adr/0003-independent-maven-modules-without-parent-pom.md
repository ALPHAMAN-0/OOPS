---
status: accepted
date: 2026-04-23
decision-makers: project maintainers
---

# Use independent Maven modules without a parent POM

## Context and Problem Statement

Two mini-projects sit under `Java OOPS and Some Probelms/`: `Inharitance` and `Class_And_Objects`. Each has its own `pom.xml`. Both use `groupId` `org.example` and the package `org.example`, and both have a `Main` class. Their compiler levels differ: 22 in the first module and 25 in the second. How should the two projects be organised in Maven?

## Considered Options

* Each mini-project is a separate Maven module with its own `pom.xml`, and there is no parent POM
* One parent POM that lists both modules
* Both projects in one Maven module

## Decision Outcome

Chosen option: "Each mini-project is a separate Maven module with its own `pom.xml`, and there is no parent POM", because each module can move to a newer JDK without touching the other, and each is easy to open and build on its own.

### Consequences

* Good, because each module can move to a newer JDK without touching the other.
* Good, because each module is easy to open and build on its own.
* Bad, because shared settings are copied into each `pom.xml`.
* Bad, because the two modules pin different Java levels, so a reader may need two JDK versions.

### Confirmation

`Java OOPS and Some Probelms/Inharitance/pom.xml` and `Java OOPS and Some Probelms/Class_And_Objects/pom.xml` each declare their own compiler level, and no file names a parent. Both modules are listed in [arc42 §5](../02-arc42/05-building-block-view.md). Building them is not verified (see [FR-10](../05-rtm/README.md#functional-requirements)).

## Pros and Cons of the Options

### One parent POM that lists both modules

* Good, because one place holds the Java version and shared properties, and one command builds both.
* Bad, because there is one more file to maintain, and both modules are forced onto the same compiler level.
* Neutral, because the repository does not say why it was not chosen. The modules appear to have been added one at a time, and their compiler levels differ on purpose or by accident (inferred).

### Both projects in one Maven module

* Good, because there is a single `pom.xml`.
* Bad, because both projects use `org.example.Main`, so the two classes would clash.
* Neutral, because the clash follows directly from the shared package name (inferred reason).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Java OOPS and Some Probelms/Class_And_Objects/pom.xml` (first added in commit `d1d6fc5`, 2026-04-23), `Java OOPS and Some Probelms/Inharitance/pom.xml` (first added in commit `bcd8f22`, 2026-05-31). The date above is the earlier of the two. The original reasoning was not recorded; points marked (inferred) are reconstructed. Both modules share the group ID and package, so they cannot be combined later without renaming (see [R-07](../02-arc42/11-risks-and-technical-debt.md)).
