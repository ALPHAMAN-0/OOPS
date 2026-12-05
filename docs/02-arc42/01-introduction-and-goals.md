# 1. Introduction and goals

This section says what the repository is for, which quality goals matter most, and who uses it.

## Requirements overview

The repository teaches Java and object-oriented programming. Its key features are:

- Thirty standalone lesson files in four topic folders, each with a `main` method (FR-01 to FR-04, NFR-06).
- A reading order for the folders: Basic, DataType, Methods, OOP (FR-06).
- Topic tables in the root `README.md` that list each lesson file (FR-07).
- An inheritance demo with an overridden method in a Maven module (FR-08).
- A classes-and-objects demo with a copy constructor in a second Maven module (FR-09).
- A validated setter in the encapsulation lesson (FR-11).

The full list, with status and evidence, is in the [RTM](../05-rtm/README.md).

## Purpose

OOPS is a collection of Java programs. It teaches Java language basics and core object-oriented programming (OOP). The root `README.md` describes it as a structured set of programs, organised from basics to advanced topics. In practice the advanced part is limited to the OOP lessons and two small Maven projects.

## Quality goals

| Priority | Quality goal (ISO 25010) | Motivation | Requirement |
|----------|--------------------------|------------|-------------|
| 1 | Usability (learnability) | Each file shows one idea and explains it in comments (inferred from the lesson style) | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 2 | Portability (runs with a JDK alone) | Learners need only a JDK; no build file is needed for lessons (`README.md`) | NFR-01, NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 3 | Maintainability (modules change independently) | Each Maven module has its own `pom.xml` and no parent (ADR-0003) | NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 4 | Testability (examples can be checked automatically) | Not met. No test exists (inferred as a goal from the lack of tests; not stated in the repository) | None (see [§10](10-quality-requirements.md), QS-07) |

Goal 4 is listed because the repository does not yet meet it. It is inferred, not stated in the repository.

## Stakeholders

| Role | Expectation |
|------|-------------|
| Learner | Runs each example, reads the comments and follows the reading order |
| Maintainer | Adds examples and keeps `README.md` in step with the files |
| Contributor | Adds a lesson or module by following `ARCHITECTURE.md` and `CLAUDE.md` at the repository root |
| Reviewer or instructor | (inferred) Checks that the examples are correct and clear |

Related: [docs home](../README.md), [§2 constraints](02-architecture-constraints.md), [§12 glossary](12-glossary.md).

**Evidence:** `README.md`, `ARCHITECTURE.md`, `CLAUDE.md`, `BASIC/Basic/Operator.java`, `BASIC/OOP/PolymorphismExample.java`, `Java OOPS and Some Probelms/Inharitance/pom.xml`, `Java OOPS and Some Probelms/Class_And_Objects/pom.xml`
