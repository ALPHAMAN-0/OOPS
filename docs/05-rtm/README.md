# Requirements Traceability Matrix

**As of** 2026-12-06, traced against commit `dafba7d`. The sources are the root `README.md` and the code and Maven configuration. No requirements document exists in the repository. Requirements that the code shows but no document states are marked `Inferred from code`. Nothing was built or run; this matrix is a static reading.

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Teach Java language basics: variables, operators, strings, type casting, math and printing | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0002](../04-adr/0002-standalone-java-examples-per-concept.md) | `BASIC/Basic/Variables.java`, `BASIC/Basic/Operator.java`, `BASIC/Basic/Strings.java`, `BASIC/Basic/TypeCasting.java`, `BASIC/Basic/Math.java` | None (no automated test) | Implemented |
| FR-02 | Show primitive and non-primitive data types | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0002](../04-adr/0002-standalone-java-examples-per-concept.md) | `BASIC/DataType/Numbers.java`, `BASIC/DataType/Booleans.java`, `BASIC/DataType/Characters.java`, `BASIC/DataType/NonPrimitiveType.java` | None (no automated test) | Implemented |
| FR-03 | Show method syntax, parameters, return values, overloading, scope and recursion | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0002](../04-adr/0002-standalone-java-examples-per-concept.md) | `BASIC/Methods/Method.java`, `BASIC/Methods/ParametersMethrod.java`, `BASIC/Methods/ReturnValue.java`, `BASIC/Methods/OverloadingMethod.java`, `BASIC/Methods/Scope.java`, `BASIC/Methods/Recursion.java` | None (no automated test) | Implemented |
| FR-04 | Show class blueprints, inheritance, encapsulation, polymorphism and abstraction | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0002](../04-adr/0002-standalone-java-examples-per-concept.md) | `BASIC/OOP/BluePrint.java`, `BASIC/OOP/InheritanceExample.java`, `BASIC/OOP/EncapsulationExample.java`, `BASIC/OOP/PolymorphismExample.java`, `BASIC/OOP/AbstractionExample.java` | None (no automated test) | Implemented |
| FR-05 | Each lesson file runs on its own with `javac` and `java` | `README.md` | [§6](../02-arc42/06-runtime-view.md), [§7](../02-arc42/07-deployment-view.md), [ADR-0005](../04-adr/0005-package-per-topic-folder.md) | `BASIC/OOP/InheritanceExample.java`, `BASIC/OOP/PolymorphismExample.java` | None (no automated test) | Unverified |
| FR-06 | Provide a reading order: Basic, DataType, Methods, OOP | `README.md` | [§4](../02-arc42/04-solution-strategy.md) | `README.md` | None (no automated test) | Implemented |
| FR-07 | Provide the README topic tables that list each lesson file | `README.md` | [§5](../02-arc42/05-building-block-view.md) | `README.md`, `BASIC/Basic/HelloWorld.java`, `BASIC/DataType/DataType.java`, `BASIC/Methods/Method.java`, `BASIC/OOP/BluePrint.java` | None (no automated test) | Implemented |
| FR-08 | Demonstrate inheritance in a Maven module, with an overridden `speak` method | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-independent-maven-modules-without-parent-pom.md) | `Java OOPS and Some Probelms/Inharitance/src/main/java/org/example/Main.java`, `Java OOPS and Some Probelms/Inharitance/src/main/java/org/example/Dog.java`, `Java OOPS and Some Probelms/Inharitance/src/main/java/org/example/Animal.java` | None (no automated test) | Implemented |
| FR-09 | Demonstrate classes, objects and a copy constructor in a Maven module | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-independent-maven-modules-without-parent-pom.md) | `Java OOPS and Some Probelms/Class_And_Objects/src/main/java/org/example/Main.java` | None (no automated test) | Implemented |
| FR-10 | Build each Maven module with the standard Maven lifecycle | `CLAUDE.md` | [§7](../02-arc42/07-deployment-view.md), [ADR-0003](../04-adr/0003-independent-maven-modules-without-parent-pom.md) | `Java OOPS and Some Probelms/Inharitance/pom.xml`, `Java OOPS and Some Probelms/Class_And_Objects/pom.xml` | None (no automated test) | Unverified |
| FR-11 | Reject a non-positive age in the encapsulation example, and keep the stored value | Inferred from code | [§6](../02-arc42/06-runtime-view.md#scenario-3-encapsulation-rejects-a-bad-value), [§8](../02-arc42/08-crosscutting-concepts.md) | `BASIC/OOP/EncapsulationExample.java` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Lessons run on JDK 8 or later | `README.md` | [§2](../02-arc42/02-architecture-constraints.md), [§10](../02-arc42/10-quality-requirements.md), [R-02](../02-arc42/11-risks-and-technical-debt.md) | `README.md`, `Java OOPS and Some Probelms/Inharitance/pom.xml`, `Java OOPS and Some Probelms/Class_And_Objects/pom.xml` | None (no automated test) | Partial |
| NFR-02 | No third-party dependencies | Inferred from code | [ADR-0004](../04-adr/0004-jdk-standard-library-only.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `Java OOPS and Some Probelms/Inharitance/pom.xml`, `Java OOPS and Some Probelms/Class_And_Objects/pom.xml` | None (no automated test) | Implemented |
| NFR-03 | Examples explain one idea each, with comments that a beginner can follow | Inferred from code | [§10](../02-arc42/10-quality-requirements.md), [ADR-0002](../04-adr/0002-standalone-java-examples-per-concept.md) | `BASIC/Basic/Operator.java`, `BASIC/OOP/PolymorphismExample.java`, `BASIC/OOP/EncapsulationExample.java` | None (no automated test) | Implemented |
| NFR-04 | Each Maven module builds on its own, with no parent POM | Inferred from code | [ADR-0003](../04-adr/0003-independent-maven-modules-without-parent-pom.md), [§4](../02-arc42/04-solution-strategy.md) | `Java OOPS and Some Probelms/Inharitance/pom.xml`, `Java OOPS and Some Probelms/Class_And_Objects/pom.xml` | None (no automated test) | Unverified |
| NFR-05 | No secrets or credentials are committed | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [§11](../02-arc42/11-risks-and-technical-debt.md) | `.gitignore` | None (no automated test; no secret scanner configured) | Implemented |
| NFR-06 | Each lesson file has a `main` method, so each one runs on its own | Inferred from code | [ADR-0002](../04-adr/0002-standalone-java-examples-per-concept.md), [§5](../02-arc42/05-building-block-view.md) | `BASIC/Basic/HelloWorld.java`, `BASIC/DataType/Numbers.java`, `BASIC/Methods/Recursion.java`, `BASIC/OOP/PolymorphismExample.java` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Functional requirements (FR) | 11 |
| Non-functional requirements (NFR) | 6 |
| Total requirements | 17 |
| With automated tests | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 13 / 1 / 0 / 3 / 0 |

## Gaps

- **No automated test:** all 17 requirements. The repository has no test folder and no test dependency.
- **Cannot be confirmed by reading:** FR-05 (lesson files declare `package` lines, so running a class from its folder may fail; not run), FR-10 and NFR-04 (the Maven modules were not built).
- **Partial:** NFR-01. `README.md` says JDK 8 or later, but the Maven modules compile for JDK 22 and 25 (see [R-02](../02-arc42/11-risks-and-technical-debt.md)).
- **Documented features missing from the code:** none found.
- **Features in the code that the README does not document:** the two Maven modules are not listed in `README.md`, so FR-08 and FR-09 come from the code. FR-11 also comes from the code only.
- **NFR-05 check:** a keyword search of the tracked files (credential, token, password, key and similar words, and common shell or network calls) found no match on 2026-12-06. There is no secret scanner, so this is not a guarantee.
