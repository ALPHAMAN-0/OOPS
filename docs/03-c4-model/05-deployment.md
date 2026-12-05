# C4 Deployment: where the programs run

The repository is not deployed to a server. Hosting is not applicable. This diagram shows how it runs locally, on the learner's or maintainer's machine.

```mermaid
flowchart TB
    subgraph machine ["Developer machine [Deployment node: desktop computer]"]
        subgraph jdkNode ["Java runtime [Deployment node: JDK 8+ for lessons, JDK 22 or 25 for modules]"]
            lessonsI["<b>Lesson Programs</b><br/>[Container: Java SE]"]
            infI["<b>Inheritance Module</b><br/>[Container: Maven, Java 22]"]
            caoI["<b>Class And Objects Module</b><br/>[Container: Maven, Java 25]"]
        end
        ideI["<b>IntelliJ IDEA</b><br/>[External System]<br/>Optional editor"]
    end

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class lessonsI,infI,caoI c4container
    class ideI c4external
    style machine fill:none,stroke:#444444
    style jdkNode fill:none,stroke:#444444
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Developer machine | Deployment node | Desktop computer (inferred) | Where a learner or maintainer compiles and runs the code |
| Java runtime | Deployment node | JDK 8 or later for lessons (README); JDK 22 and 25 for the modules (`pom.xml`) | Runs the programs |
| Lesson Programs, Inheritance Module, Class And Objects Module | Container instances | See [Level 2](02-container.md) | The runnable parts |
| IntelliJ IDEA | External system | IDE project files in `.idea/` | Optional editor for the two modules |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Java runtime | Lesson Programs | Runs each file after `javac` | `javac`, `java` |
| Java runtime | Inheritance Module, Class And Objects Module | Built with `mvn` into `target/` (ignored by Git) | `mvn compile`, `mvn package` |
| IntelliJ IDEA | Inheritance Module, Class And Objects Module | Opens the module folders | `.idea/` |

Production hosting is not applicable: the repository has no server, no container image, no hosting file and no CI workflow.

**Evidence:** `README.md` (How to Use), `Java OOPS and Some Probelms/Inharitance/pom.xml`, `Java OOPS and Some Probelms/Class_And_Objects/pom.xml`, `Java OOPS and Some Probelms/Inharitance/.gitignore`, `Java OOPS and Some Probelms/Class_And_Objects/.gitignore`, `Java OOPS and Some Probelms/Inharitance/.idea/misc.xml`
