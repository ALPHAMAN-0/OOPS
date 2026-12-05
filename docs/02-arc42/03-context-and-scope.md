# 3. Context and scope

This section shows who uses the repository, which interfaces it has, and what lies inside and outside its scope.

## Business context

The repository is a set of learning material for Java and OOP. It has no customers, no sales and no runtime users.

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Learner | Runs the lesson files and the Maven modules, reads `README.md` | Console output from each program |
| Maintainer | Adds lessons, edits modules and docs | Commits to the repository |
| Reviewer or instructor | (inferred) Reads the code and the comments | Feedback on correctness (inferred) |

## Technical context

The programs run on a Java runtime on the learner's machine and print to the standard output. Nothing is read from disk or from the network by the programs. Maven may download its default plugins when a module is built (inferred, since the POMs declare no plugins).

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Console | Text | `System.out` (the only output channel in the code) |
| Compiler and runtime | `javac` and `java` commands | Lesson folders, commands in `README.md` |
| Build tool | `mvn` lifecycle | The two Maven modules |
| IDE project files | IntelliJ IDEA XML files | `.idea/` folders in the two modules |
| System clock | `java.time.LocalDate.now()` | The Inheritance `Main` class prints today's date |

**Diagram:** [C4 Level 1: System Context](../03-c4-model/01-system-context.md).

## Scope

Inside the system:

- The 30 lesson files in `BASIC/` and their folders.
- The two Maven modules under `Java OOPS and Some Probelms/`.
- The root `README.md`, `ARCHITECTURE.md` and `CLAUDE.md`.

Outside the system:

- Hosting, web interfaces, databases and user accounts. None exist.
- Automated tests and continuous integration. None are present.
- The JDK, Maven and the IDE. They are used, not part of the repository.

See also [§5 building blocks](05-building-block-view.md) and [§7 deployment](07-deployment-view.md).

**Evidence:** `README.md` (How to Use), `BASIC/`, `Java OOPS and Some Probelms/Inharitance/src/main/java/org/example/Main.java`, `Java OOPS and Some Probelms/Inharitance/pom.xml`, `Java OOPS and Some Probelms/Class_And_Objects/pom.xml`
