---
status: accepted
date: 2024-12-01
decision-makers: project maintainers
---

# Use one package per lesson folder

## Context and Problem Statement

The lesson files under `BASIC/` declare a package. Several files in the same package declare the same top-level class names, for example `Animal`, `Dog` and `Cat` in `BASIC/OOP`. Which package name should each lesson use, so that the topic is visible in the source?

## Considered Options

* One package per lesson folder, named after the folder (`Basic`, `DataType`, `Methods`, `OOP`)
* No package line in lesson files
* One package for all lessons

## Decision Outcome

Chosen option: "One package per lesson folder, named after the folder", because the package names show the topic of each file. The Maven modules use `org.example` instead, as their own project convention.

### Consequences

* Good, because package names show the topic of each file.
* Bad, because running a file from its folder with `java X` may fail, since the class belongs to the package (inferred, not run; see [R-04](../02-arc42/11-risks-and-technical-debt.md)).
* Bad, because same-named classes in one package cannot be compiled together (see [R-03](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

Every `.java` file under `BASIC/` starts with a `package` line that matches its folder name (checked on 2026-12-06). Both Maven modules use the package `org.example`.

## Pros and Cons of the Options

### No package line in lesson files

* Good, because the file can be run from its own folder with `java` and the class name alone.
* Bad, because the package no longer shows the topic.
* Neutral, because folder names already group the lessons, but the package names make the topic visible in the source (inferred reason for not choosing it).

### One package for all lessons

* Good, because there is one name to remember.
* Bad, because topic grouping disappears from the source, and same-named classes clash more often.
* Neutral, because grouping by topic was the intent of the folder layout (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `BASIC/Basic/`, `BASIC/DataType/`, `BASIC/Methods/`, `BASIC/OOP/` (package lines present from the first lesson commit `3a68657`, 2024-12-01), `Java OOPS and Some Probelms/Inharitance/src/main/java/org/example/Main.java`. The original reasoning was not recorded; points marked (inferred) are reconstructed.
