# 7. Deployment view

This section describes where and how the programs run. The repository is not deployed: nothing runs on a server. Each program runs on the learner's machine from the console.

Diagram: [C4 deployment](../03-c4-model/05-deployment.md).

## Environments

| Environment | How it is reached |
|-------------|-------------------|
| Local (learner's or maintainer's machine) | Compile and run with `javac` and `java`, or build the modules with Maven |
| Preview or production | Not applicable: no hosting configuration exists |

## Environment requirements

| Item | Requirement | Source |
|------|-------------|--------|
| JDK for lessons | JDK 8 or later (README statement) | `README.md` |
| JDK for Inheritance module | Compiler level 22 | `Java OOPS and Some Probelms/Inharitance/pom.xml` |
| JDK for Class And Objects module | Compiler level 25 | `Java OOPS and Some Probelms/Class_And_Objects/pom.xml` |
| Maven | Standard lifecycle, no custom plugins | Both `pom.xml` files |
| IDE | IntelliJ IDEA project files are present. Both modules set the project language level to JDK 25 | `Java OOPS and Some Probelms/Inharitance/.idea/misc.xml`, `Java OOPS and Some Probelms/Class_And_Objects/.idea/misc.xml` |

## Build and run

- Lessons: compile the file with `javac` in its folder and run the class of the same name with `java`. The steps are in `README.md` (How to Use). Because of the package lines, see [R-04](11-risks-and-technical-debt.md).
- Maven modules: run `mvn compile` or `mvn package` in the module folder. The output goes to `target/`. The repository declares no custom goals (see `CLAUDE.md`).

```mermaid
flowchart TD
    clone["Clone the repository"] --> choose{"Which part"}
    choose -->|"Lesson file"| javac["Compile with javac in the lesson folder"]
    javac --> java["Run with java"]
    choose -->|"Maven module"| mvn["Build with Maven in the module folder"]
    mvn --> target["Output in target folder"]
```

## Environment variables

Not applicable: no environment variable is read by any of the 34 Java files. No `.env` file or configuration file exists.

## Containers, hosting and pipelines

Not applicable: no `Dockerfile`, compose file, hosting configuration or CI workflow is in the repository.

## Build output and version control

- The module `.gitignore` files ignore the Maven `target/` folder and the IDE files. Build output from Maven stays out of version control.
- The root `.gitignore` covers only `.DS_Store`, `Thumbs.db` and `node_modules`. The lesson folders have no `.gitignore`. Class files written by `javac` into the lesson folders are not excluded (see [R-05](11-risks-and-technical-debt.md)).

**Evidence:** `README.md`, `CLAUDE.md`, `Java OOPS and Some Probelms/Inharitance/pom.xml`, `Java OOPS and Some Probelms/Class_And_Objects/pom.xml`, `Java OOPS and Some Probelms/Inharitance/.gitignore`, `Java OOPS and Some Probelms/Class_And_Objects/.gitignore`, `.gitignore`, `Java OOPS and Some Probelms/Inharitance/.idea/misc.xml`
