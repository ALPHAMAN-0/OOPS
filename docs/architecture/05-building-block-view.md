# 5. Building Block View

## Level 1: whole repository

The repository has two groups of programs and a set of root documents.

```mermaid
flowchart TD
    lessons["BASIC lesson files"]
    modules["Java OOPS and Some Probelms Maven modules"]
    docs["Root README and ARCHITECTURE"]
    lessons --> basic["BASIC/Basic"]
    lessons --> datatype["BASIC/DataType"]
    lessons --> methods["BASIC/Methods"]
    lessons --> oop["BASIC/OOP"]
    modules --> inherit["Inharitance module"]
    modules --> classes["Class_And_Objects module"]
    docs -.->|"describes"| lessons
    docs -.->|"describes"| modules
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| BASIC lesson files | Standalone Java lessons, run one file at a time | `BASIC` |
| Maven mini-projects | Two independent Maven modules with small class examples | `Java OOPS and Some Probelms` |
| Root documents | Reading guide and project notes | `README.md`, `ARCHITECTURE.md`, `CLAUDE.md` |

## Level 2: lesson folders

| Block | Files | Responsibility | Source path |
|-------|-------|----------------|-------------|
| Basic | 13 files | Variables, operators, strings, type casting, math, printing | `BASIC/Basic` |
| DataType | 6 files | Numbers, booleans, characters, non-primitive types, a store cost example | `BASIC/DataType` |
| Methods | 6 files | Method syntax, parameters, return values, overloading, scope, recursion | `BASIC/Methods` |
| OOP | 5 files | Class blueprint, inheritance, encapsulation, polymorphism, abstraction | `BASIC/OOP` |

Each lesson file is an independent entry point. Its `main` method is the entry point.

## Level 2: Maven modules

```mermaid
flowchart LR
    inmain["Main in Inharitance"] --> dog["Dog"]
    dog --> animal["Animal"]
    cmain["Main in Class_And_Objects"] --> pen["Pen"]
    cmain --> student["Student"]
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Inheritance module | `Animal` superclass, `Dog` subclass with an overridden `speak` method, and a `Main` demo | `Java OOPS and Some Probelms/Inharitance/src/main/java/org/example` |
| Class_And_Objects module | `Pen` and `Student` classes, a copy constructor on `Student`, and a `Main` demo | `Java OOPS and Some Probelms/Class_And_Objects/src/main/java/org/example` |

The two modules do not reference each other. Their `Main` classes share the same name and package, so they are separate builds (see [ADR-0003](../adr/0003-independent-maven-modules-without-parent-pom.md)).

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
