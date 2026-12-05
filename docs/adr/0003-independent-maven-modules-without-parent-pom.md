# ADR-0003: Use independent Maven modules without a parent POM

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

Two mini-projects sit under `Java OOPS and Some Probelms/`: `Java OOPS and Some Probelms/Inharitance` and `Java OOPS and Some Probelms/Class_And_Objects`. Each has its own pom.xml. Both use `groupId` `org.example` and the package `org.example`, and both have a `Main` class. Their compiler levels differ: 22 in the first module and 25 in the second. Neither POM has a parent, a plugin or a dependency.

## Decision

Each mini-project under `Java OOPS and Some Probelms/` is a separate Maven module with its own pom.xml. There is no parent POM and no shared aggregator.

## Alternatives Considered

### Alternative 1: One parent POM that lists both modules

- **Pros**: One place for the Java version and shared properties. One build command for both.
- **Cons**: One more file to maintain. Forces both modules onto the same compiler level.
- **Why not**: The repository does not say. (inferred) The modules appear to have been added one at a time, and their compiler levels differ on purpose or by accident.

### Alternative 2: Put both projects in one Maven module

- **Pros**: Single pom.xml.
- **Cons**: Both projects use `org.example.Main`, so the two classes would clash.
- **Why not**: (inferred) The clash is a direct result of the shared package name.

## Consequences

### Positive

- Each module can move to a newer JDK without touching the other.
- Each module is easy to open and build on its own.

### Negative

- Shared settings are copied into each pom.xml.
- The two modules pin different Java levels, so a reader may need two JDK versions.

### Risks

- Both modules share the group ID and the package name, so they cannot be combined later without renaming. See [risk R-07](../architecture/11-risks-and-technical-debt.md).
