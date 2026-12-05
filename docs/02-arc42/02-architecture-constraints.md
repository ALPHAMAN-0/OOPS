# 2. Architecture constraints

This section lists the technical, organisational and convention limits that shape the code.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Language is Java only | `README.md`, all `.java` source files |
| JDK 8 or later for lessons | `README.md` (Prerequisites). See [R-02](11-risks-and-technical-debt.md) for the mismatch with the modules |
| Compiler level 22 in the Inheritance module | `maven.compiler.source` and `maven.compiler.target` in `Java OOPS and Some Probelms/Inharitance/pom.xml` |
| Compiler level 25 in the Class And Objects module | `maven.compiler.source` and `maven.compiler.target` in `Java OOPS and Some Probelms/Class_And_Objects/pom.xml` |
| IDE language level 25 in both modules | `languageLevel="JDK_25"` in `Java OOPS and Some Probelms/Inharitance/.idea/misc.xml` and `Java OOPS and Some Probelms/Class_And_Objects/.idea/misc.xml`. The Inheritance module's `pom.xml` targets 22, so the two settings differ |
| Build tool is Maven for the two modules only | Both `pom.xml` files. Lesson folders have no build file |
| No dependencies | Neither `pom.xml` declares a `<dependency>`. Only standard library packages are imported |
| No runtime services | No database, network call, server or file input in the source files |
| Encoding is UTF-8 for the modules | `project.build.sourceEncoding` in both `pom.xml` files |

## Organisational constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Single owner | The repository has one visible owner, as shown by its clone address in `README.md` |
| Language of text is English | Comments and docs are in English in all files read |
| Existing project documents | `README.md`, `ARCHITECTURE.md` and `CLAUDE.md` at the root. Root notes whose names start with `BASIC_` or end with `_Module` describe each topic |

No deadlines, licence or course rules are stated in the repository.

## Convention constraints

- Each lesson folder declares one package named after the folder (see [ADR-0005](../04-adr/0005-package-per-topic-folder.md)).
- Each file has one public top-level class, and its name matches the file name. Some files also declare extra non-public classes, for example `BASIC/OOP/BluePrint.java`.
- Maven modules keep the standard `src/main/java` layout and the package `org.example`.
- Each lesson file has a `main` method, so each one can be run on its own (30 of 30 files).
- New lessons go into an existing topic folder, with PascalCase file names (`ARCHITECTURE.md`).

## Related decisions

- [ADR-0002](../04-adr/0002-standalone-java-examples-per-concept.md): standalone lesson files and no build file.
- [ADR-0003](../04-adr/0003-independent-maven-modules-without-parent-pom.md): independent Maven modules.
- [ADR-0004](../04-adr/0004-jdk-standard-library-only.md): standard library only.
- [ADR-0005](../04-adr/0005-package-per-topic-folder.md): one package per lesson folder.

**Evidence:** `README.md`, `Java OOPS and Some Probelms/Inharitance/pom.xml`, `Java OOPS and Some Probelms/Class_And_Objects/pom.xml`, `Java OOPS and Some Probelms/Inharitance/.idea/misc.xml`, `BASIC/OOP/BluePrint.java`, `ARCHITECTURE.md`
