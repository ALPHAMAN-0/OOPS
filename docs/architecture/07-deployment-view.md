# 7. Deployment View

The repository is not deployed. Nothing runs on a server. Each program runs on the learner's machine from the console.

## Environment

| Item | Requirement | Source |
|------|-------------|--------|
| JDK for lessons | JDK 8 or later (README statement) | `README.md` |
| JDK for Inheritance module | Compiler level 22 | `Java OOPS and Some Probelms/Inharitance/pom.xml` |
| JDK for Class_And_Objects module | Compiler level 25 | `Java OOPS and Some Probelms/Class_And_Objects/pom.xml` |
| Maven | Standard lifecycle, no custom plugins | Both pom.xml files |
| IDE | IntelliJ IDEA project files are present. Both modules set the project language level to JDK 25 | misc.xml in the .idea folder of each module |

## Build and run

```mermaid
flowchart TD
    clone["Clone the repository"] --> choose{"Which part"}
    choose -->|"Lesson file"| javac["Compile with javac in the lesson folder"]
    javac --> java["Run with java"]
    choose -->|"Maven module"| mvn["Build with Maven in the module folder"]
    mvn --> target["Output in target folder"]
```

- Lessons: the commands in `README.md` (How to Use). Compile the file and run the class of the same name.
- Maven modules: the standard `mvn compile` or `mvn package`, run in the module folder. The repository declares no custom goals (see `CLAUDE.md`).

## Environment variables

Not applicable: no environment variable is read by any of the 34 Java files. No `.env` file or configuration file exists.

## Containers, hosting and pipelines

Not applicable: no `Dockerfile`, compose file, hosting configuration or CI workflow is in the repository.

## Build output and version control

- The module `.gitignore` files ignore the Maven target folder and the IDE files. Build output from Maven stays out of version control.
- The root `.gitignore` covers only .DS_Store, Thumbs.db and node_modules. The lesson folders have no `.gitignore`. Class files written by `javac` into the lesson folders are not excluded (see [risk R-05](11-risks-and-technical-debt.md)).
