# 2. Architecture Constraints

## Technical constraints

| Constraint | Detail | Source |
|------------|--------|--------|
| Language | Java only | `README.md`, all Java source files |
| JDK version for lessons | JDK 8 or later, as stated in the README | `README.md` (Prerequisites) |
| JDK version for Maven modules | Compiler source and target are 22 in the Inheritance module and 25 in the Class_And_Objects module | `Java OOPS and Some Probelms/Inharitance/pom.xml`, `Java OOPS and Some Probelms/Class_And_Objects/pom.xml` |
| Build tool | Maven for the two mini-projects only. Lesson folders have no build file | Both pom.xml files, folder listing |
| Dependencies | None declared. Only standard library packages are imported | Both pom.xml files and all imports |
| Runtime services | None. No database, network call, server or file input | All source files |
| Encoding | UTF-8 for the Maven modules | `project.build.sourceEncoding` in both pom.xml files |

## Organisational constraints

| Constraint | Detail | Source |
|------------|--------|--------|
| Single owner | The clone URL names one GitHub account, so the repository has one visible owner | `README.md` (How to Use) |
| Language of text | Comments and docs are in English | All files read |
| Repository docs | The root `README.md`, `ARCHITECTURE.md` and `CLAUDE.md` are the existing project documents. The root also holds component notes whose names start with BASIC or end with _Module | Root folder listing |

## Convention constraints

- Each lesson folder declares one package named after the folder (see [ADR-0005](../adr/0005-package-per-topic-folder.md)).
- Each file has one public top-level class, and its name matches the file name. This holds for every file read. Some files also declare extra non-public classes, for example `BASIC/OOP/BluePrint.java`.
- Maven modules keep the standard src/main/java layout and the package `org.example`.
- Each lesson file has a `main` method, so each one can be run on its own.
- New lessons go into an existing topic folder. Their names are PascalCase, as in `ARCHITECTURE.md`.

## Related decisions

- [ADR-0002](../adr/0002-standalone-java-examples-per-concept.md): standalone lesson files and no build file.
- [ADR-0003](../adr/0003-independent-maven-modules-without-parent-pom.md): independent Maven modules.
- [ADR-0004](../adr/0004-jdk-standard-library-only.md): standard library only.
