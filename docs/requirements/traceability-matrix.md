# Requirements Traceability Matrix

**As of**: 2026-12-05

## Sources and status legend

No requirements document exists in the repository. The requirements below come from two places:

- `README.md`: the stated purpose, the topic folders, the prerequisites and the reading order. Marked `README.md` in the Source column.
- The code and the Maven configuration: behaviour that the code shows but no document states. Marked `Inferred from code` in the Source column.

Status values:

| Status | Meaning |
|--------|---------|
| `Implemented` | The code or files exist, and a static reading confirms the behaviour |
| `Partial` | Some of the requirement is met. The Notes in the gap list say what is missing |
| `Not implemented` | Described in a document but missing in the code |
| `Unverified` | Cannot be confirmed by reading the code. Nothing was built or run |

Verification means an automated test. None exists in this repository.

## Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Teach Java language basics: variables, operators, strings, type casting, math and printing | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0002](../adr/0002-standalone-java-examples-per-concept.md) | `BASIC/Basic/Variables.java`, `BASIC/Basic/Operator.java`, `BASIC/Basic/Strings.java`, `BASIC/Basic/TypeCasting.java` | None (no automated test) | Implemented |
| FR-02 | Show primitive and non-primitive data types | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0002](../adr/0002-standalone-java-examples-per-concept.md) | `BASIC/DataType/Numbers.java`, `BASIC/DataType/Booleans.java`, `BASIC/DataType/Characters.java`, `BASIC/DataType/NonPrimitiveType.java` | None (no automated test) | Implemented |
| FR-03 | Show method syntax, parameters, return values, overloading, scope and recursion | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0002](../adr/0002-standalone-java-examples-per-concept.md) | `BASIC/Methods/Method.java`, `BASIC/Methods/ParametersMethrod.java`, `BASIC/Methods/ReturnValue.java`, `BASIC/Methods/OverloadingMethod.java`, `BASIC/Methods/Scope.java`, `BASIC/Methods/Recursion.java` | None (no automated test) | Implemented |
| FR-04 | Show class blueprints, inheritance, encapsulation, polymorphism and abstraction | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0002](../adr/0002-standalone-java-examples-per-concept.md) | `BASIC/OOP/BluePrint.java`, `BASIC/OOP/InheritanceExample.java`, `BASIC/OOP/EncapsulationExample.java`, `BASIC/OOP/PolymorphismExample.java`, `BASIC/OOP/AbstractionExample.java` | None (no automated test) | Implemented |
| FR-05 | Each lesson file runs on its own with `javac` and `java` | `README.md` | [§6](../architecture/06-runtime-view.md), [§7](../architecture/07-deployment-view.md), [ADR-0005](../adr/0005-package-per-topic-folder.md) | `BASIC/OOP/InheritanceExample.java`, `BASIC/OOP/PolymorphismExample.java` | None (no automated test) | Unverified |
| FR-06 | Provide a reading order: Basic, DataType, Methods, OOP | `README.md` | [§4](../architecture/04-solution-strategy.md) | `README.md` | None (no automated test) | Implemented |
| FR-07 | Provide the README topic tables that list each lesson file | `README.md` | [§5](../architecture/05-building-block-view.md) | `README.md`, `BASIC/Basic/HelloWorld.java`, `BASIC/DataType/DataType.java`, `BASIC/Methods/Method.java`, `BASIC/OOP/BluePrint.java` | None (no automated test) | Implemented |
| FR-08 | Demonstrate inheritance in a Maven module, with an overridden `speak` method | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-independent-maven-modules-without-parent-pom.md) | `Java OOPS and Some Probelms/Inharitance/src/main/java/org/example/Main.java`, `Java OOPS and Some Probelms/Inharitance/src/main/java/org/example/Dog.java`, `Java OOPS and Some Probelms/Inharitance/src/main/java/org/example/Animal.java` | None (no automated test) | Implemented |
| FR-09 | Demonstrate classes, objects and a copy constructor in a Maven module | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-independent-maven-modules-without-parent-pom.md) | `Java OOPS and Some Probelms/Class_And_Objects/src/main/java/org/example/Main.java` | None (no automated test) | Implemented |
| FR-10 | Build each Maven module with the standard Maven lifecycle | `CLAUDE.md` | [§7](../architecture/07-deployment-view.md), [ADR-0003](../adr/0003-independent-maven-modules-without-parent-pom.md) | `Java OOPS and Some Probelms/Inharitance/pom.xml`, `Java OOPS and Some Probelms/Class_And_Objects/pom.xml` | None (no automated test) | Unverified |

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | Lessons run on JDK 8 or later | `README.md` | [§2](../architecture/02-architecture-constraints.md), [§10](../architecture/10-quality-requirements.md), [R-02](../architecture/11-risks-and-technical-debt.md) | `README.md`, `Java OOPS and Some Probelms/Inharitance/pom.xml`, `Java OOPS and Some Probelms/Class_And_Objects/pom.xml` | None (no automated test) | Partial |
| NFR-02 | No third-party dependencies | Inferred from code | [ADR-0004](../adr/0004-jdk-standard-library-only.md), [§8](../architecture/08-crosscutting-concepts.md) | `Java OOPS and Some Probelms/Inharitance/pom.xml`, `Java OOPS and Some Probelms/Class_And_Objects/pom.xml` | None (no automated test) | Implemented |
| NFR-03 | Examples explain one idea each, with comments that a beginner can follow | Inferred from code | [§10](../architecture/10-quality-requirements.md), [ADR-0002](../adr/0002-standalone-java-examples-per-concept.md) | `BASIC/Basic/Operator.java`, `BASIC/OOP/PolymorphismExample.java`, `BASIC/OOP/EncapsulationExample.java` | None (no automated test) | Implemented |
| NFR-04 | Each Maven module builds on its own, with no parent POM | Inferred from code | [ADR-0003](../adr/0003-independent-maven-modules-without-parent-pom.md), [§4](../architecture/04-solution-strategy.md) | `Java OOPS and Some Probelms/Inharitance/pom.xml`, `Java OOPS and Some Probelms/Class_And_Objects/pom.xml` | None (no automated test) | Unverified |
| NFR-05 | No secrets or credentials are committed | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [§11](../architecture/11-risks-and-technical-debt.md) | `.gitignore` | None (no automated test; no secret scanner configured) | Unverified |

## Coverage summary

| Measure | Count |
|---------|-------|
| Functional requirements (FR) | 10 |
| Non-functional requirements (NFR) | 5 |
| Total requirements | 15 |
| With automated tests | 0 |
| Implemented | 10 |
| Partial | 1 (NFR-01) |
| Not implemented | 0 |
| Unverified | 4 (FR-05, FR-10, NFR-04, NFR-05) |

## Gaps

### Requirements without automated tests

All 15 requirements. The repository has no test folder and no test dependency.

### Requirements that cannot be confirmed

- FR-05: lesson files declare `package` lines. Running a class from its folder may fail. Not run.
- FR-10 and NFR-04: the Maven modules were not built.
- NFR-05: the root `.gitignore` covers no class files and no credential files. Only a manual read was done.

### Partial or conflicting requirements

- NFR-01: `README.md` says JDK 8 or later. The Maven modules compile for JDK 22 and 25 (see [R-02](../architecture/11-risks-and-technical-debt.md)).

### Documented features missing from the code

None found. The file counts in `README.md` match the files on disk: 13 in `BASIC/Basic`, 6 in `BASIC/DataType`, 6 in `BASIC/Methods` and 5 in `BASIC/OOP`.

### Features in the code that the README does not document

- The two Maven modules are not listed in `README.md`. FR-08 and FR-09 come from the code.
