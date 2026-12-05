# C4 Level 2: Container, OOPS Lesson Repository

This diagram zooms into the repository. It shows its three runnable parts: the lesson programs and the two Maven modules. Each part runs on the learner's machine. It is for technical people.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]<br/>Runs the lessons"])
    maintainer(["<b>Maintainer</b><br/>[Person]<br/>Edits lessons and modules"])
    subgraph boundary ["OOPS Lesson Repository [Software System]"]
        lessons["<b>Lesson Programs</b><br/>[Container: Java SE, JDK 8 or later]<br/>30 standalone programs, one main method each"]
        inh["<b>Inheritance Module</b><br/>[Container: Maven project, Java 22]<br/>Animal and Dog inheritance demo"]
        cao["<b>Class And Objects Module</b><br/>[Container: Maven project, Java 25]<br/>Pen and Student classes demo"]
    end
    jdk["<b>Java Development Kit</b><br/>[External System]<br/>javac and java"]
    mvn["<b>Apache Maven</b><br/>[External System]<br/>Builds the modules"]
    console["<b>Console</b><br/>[External System]<br/>Standard output"]

    learner -->|"Compiles and runs lessons using<br/>[javac and java]"| lessons
    learner -->|"Builds and runs demos using<br/>[mvn]"| inh
    learner -->|"Builds and runs demos using<br/>[mvn]"| cao
    maintainer -->|"Adds and edits files in<br/>[Git]"| lessons
    lessons -->|"Is compiled and run by<br/>[javac and java]"| jdk
    inh -->|"Is built by<br/>[mvn]"| mvn
    cao -->|"Is built by<br/>[mvn]"| mvn
    lessons -->|"Prints lines to<br/>[System.out]"| console
    inh -->|"Prints lines to<br/>[System.out]"| console
    cao -->|"Prints lines to<br/>[System.out]"| console

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner,maintainer c4person
    class lessons,inh,cao c4container
    class jdk,mvn,console c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Lesson Programs | Container | Java SE, JDK 8 or later (README) | Thirty standalone `.java` files in `BASIC/`, each with a `main` method, grouped in four topic folders |
| Inheritance Module | Container | Maven, Java 22 (`maven.compiler.source`) | Small `Animal` and `Dog` demo with an overridden `speak` method and a date print |
| Class And Objects Module | Container | Maven, Java 25 (`maven.compiler.source`) | Small `Pen` and `Student` demo with a copy constructor |
| Java Development Kit | External system | `javac`, `java` | Compiles and runs the lesson programs and the modules |
| Apache Maven | External system | `mvn compile`, `mvn package` | Builds the two modules |
| Console | External system | `System.out` | Receives all output of the programs |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | Lesson Programs | Compiles and runs one lesson | `javac`, `java` |
| Learner | Inheritance Module | Builds and runs the demo | `mvn` |
| Learner | Class And Objects Module | Builds and runs the demo | `mvn` |
| Maintainer | Lesson Programs | Adds and edits lessons | Git |
| Lesson Programs | Java Development Kit | Is compiled and run by the JDK | `javac`, `java` |
| Inheritance Module | Apache Maven | Is built by Maven | `mvn` |
| Class And Objects Module | Apache Maven | Is built by Maven | `mvn` |
| Lesson Programs, Inheritance Module, Class And Objects Module | Console | Print text | `System.out` |

The two modules do not call each other and share no code. The Lesson Programs do not call the modules (see [arc42 §5](../02-arc42/05-building-block-view.md)).

**Evidence:** `BASIC/` (30 `.java` files), `Java OOPS and Some Probelms/Inharitance/pom.xml`, `Java OOPS and Some Probelms/Class_And_Objects/pom.xml`, `README.md`, `CLAUDE.md`
