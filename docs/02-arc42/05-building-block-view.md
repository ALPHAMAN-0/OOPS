# 5. Building block view

This section lists the main parts of the repository, from the whole repository down to the lesson folders and the two Maven modules.

## Level 1: whole repository

The repository has two groups of programs and a set of root documents. The C4 diagram is in [C4 Level 2](../03-c4-model/02-container.md).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Lesson programs | Standalone Java lessons, run one file at a time | `BASIC/` |
| Maven mini-projects | Two independent Maven modules with small class examples | `Java OOPS and Some Probelms/` |
| Root documents | Reading guide, architecture notes and build notes | `README.md`, `ARCHITECTURE.md`, `CLAUDE.md` |
| Decision and requirement docs | Arc42, C4, ADRs and RTM | `docs/` |

## Level 2: lesson folders

Each lesson file is an independent entry point. Its `main` method is the entry point. The diagram of the folders is in [C4 Level 3](../03-c4-model/03-component.md#lesson-programs).

| Building block | Files | Responsibility | Source path |
|----------------|-------|----------------|-------------|
| Basic | 13 files | Variables, operators, strings, type casting, math, printing | `BASIC/Basic` |
| DataType | 6 files | Numbers, booleans, characters, non-primitive types, a store cost example | `BASIC/DataType` |
| Methods | 6 files | Method syntax, parameters, return values, overloading, scope, recursion | `BASIC/Methods` |
| OOP | 5 files | Class blueprint, inheritance, encapsulation, polymorphism, abstraction | `BASIC/OOP` |

## Level 2: Maven modules

The two modules do not reference each other. Their `Main` classes share the same name and package, so they are separate builds (see [ADR-0003](../04-adr/0003-independent-maven-modules-without-parent-pom.md)). The diagrams are in [C4 Level 3](../03-c4-model/03-component.md#inheritance-module).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Inheritance module | `Animal` superclass, `Dog` subclass with an overridden `speak` method, and a `Main` demo that prints today's date | `Java OOPS and Some Probelms/Inharitance/src/main/java/org/example` |
| Class And Objects module | `Pen` and `Student` classes, a copy constructor on `Student`, and a `Main` demo | `Java OOPS and Some Probelms/Class_And_Objects/src/main/java/org/example` |

## Key classes in the lesson folders

| File | Main classes or ideas |
|------|-----------------------|
| `BASIC/OOP/BluePrint.java` | `Pen`, `Student`, `Employee` with constructors and print methods |
| `BASIC/OOP/InheritanceExample.java` | `Animal` and `Dog` with inherited `eat` and `sleep` |
| `BASIC/OOP/EncapsulationExample.java` | `Person` with private fields, getters and a validated age setter |
| `BASIC/OOP/PolymorphismExample.java` | Overloaded `display` methods and overridden `sound` in `Dog` and `Cat` |
| `BASIC/OOP/AbstractionExample.java` | Abstract `Animal` with an abstract `sound` method |
| `BASIC/DataType/NonPrimitiveType.java` | Array, `List` and a `Student` class with `toString` |
| `BASIC/Methods/Recursion.java` | Recursive `sum` method |

See [§6 runtime view](06-runtime-view.md) for how three of these run.

**Evidence:** `BASIC/`, `Java OOPS and Some Probelms/Inharitance/src/main/java/org/example/`, `Java OOPS and Some Probelms/Class_And_Objects/src/main/java/org/example/Main.java`, `README.md`
