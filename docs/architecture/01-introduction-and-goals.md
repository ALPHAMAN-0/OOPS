# 1. Introduction and Goals

## Purpose

OOPS is a collection of Java programs. It teaches Java language basics and core object-oriented programming (OOP). The root `README.md` describes it as a structured set of programs, organised from basics to advanced topics. In practice the advanced part is limited to the OOP lessons and two small Maven projects.

## What the repository contains

- 30 standalone lesson files in four folders:
  - `BASIC/Basic`: 13 files on variables, operators, strings, type casting and math.
  - `BASIC/DataType`: 6 files on primitive and non-primitive types.
  - `BASIC/Methods`: 6 files on method syntax, parameters, return values, overloading, scope and recursion.
  - `BASIC/OOP`: 5 files on classes, inheritance, encapsulation, polymorphism and abstraction.
- Two Maven mini-projects:
  - `Java OOPS and Some Probelms/Inharitance`: an `Animal` and `Dog` example.
  - `Java OOPS and Some Probelms/Class_And_Objects`: a `Pen` and `Student` example.
- A suggested reading order: Basic, then DataType, then Methods, then OOP (`README.md`).

## Top quality goals

| # | Goal | Evidence in the repo |
|---|------|----------------------|
| 1 | Learnability: each file shows one idea and explains it in comments | Comments in files such as `BASIC/Basic/Operator.java` and `BASIC/OOP/PolymorphismExample.java` |
| 2 | Runnability: a reader can run a lesson with only a JDK | Compile and run steps in `README.md`, no build file in the lesson folders |
| 3 | Simplicity: no third-party code | No dependencies in either `pom.xml` |
| 4 | Verifiability: examples can be checked automatically | Not in place. There are no automated tests (see [§10](10-quality-requirements.md)) |

Goal 4 is listed because the repository does not yet meet it. It is inferred as a goal from the lack of tests, not stated in the repository.

## Stakeholders

| Role | Expectation |
|------|-------------|
| Learner | Runs each example, reads the comments and follows the reading order |
| Repository maintainer | Adds examples and keeps `README.md` in step with the files |
| Contributor | Adds a lesson or module by following `ARCHITECTURE.md` and `CLAUDE.md` at the repository root |
| Reviewer or instructor | (inferred) Checks that the examples are correct and clear |

Related documents: [docs/README.md](../README.md), [§2 constraints](02-architecture-constraints.md), [§12 glossary](12-glossary.md).
