# C4 Level 1: System Context, OOPS Lesson Repository

This diagram shows the lesson repository as one system, the two people who use it and the tools that compile, build and edit it. It is for everyone.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]<br/>Reads the lessons and runs the programs"])
    maintainer(["<b>Maintainer</b><br/>[Person]<br/>Adds and corrects lessons and modules"])
    oops["<b>OOPS Lesson Repository</b><br/>[Software System]<br/>Java lessons on basics and object-oriented programming"]
    jdk["<b>Java Development Kit</b><br/>[External System]<br/>Compiles and runs Java code with javac and java"]
    mvn["<b>Apache Maven</b><br/>[External System]<br/>Builds the two Maven modules"]
    central["<b>Maven Central</b><br/>[External System]<br/>Supplies default build plugins (inferred)"]
    ide["<b>IntelliJ IDEA</b><br/>[External System]<br/>Opens the IDE project files in .idea folders"]
    console["<b>Console</b><br/>[External System]<br/>Shows the text the programs print"]

    learner -->|"Compiles and runs lessons using<br/>[javac and java]"| oops
    maintainer -->|"Adds and corrects lessons using<br/>[Git]"| oops
    oops -->|"Is compiled and run by<br/>[javac and java]"| jdk
    oops -->|"Is built by<br/>[mvn compile or mvn package]"| mvn
    mvn -->|"Downloads default plugins<br/>[HTTPS] (inferred)"| central
    ide -->|"Opens project files from<br/>[.idea folders]"| oops
    oops -->|"Prints lines to<br/>[System.out]"| console

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner,maintainer c4person
    class oops c4system
    class jdk,mvn,central,ide,console c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Learner | Person (role) | None | Reads `README.md`, runs the lesson files and the Maven modules |
| Maintainer | Person (role) | Git | Adds lessons, edits modules and keeps the docs in step with the code |
| OOPS Lesson Repository | Software system | Java 8+ lessons, Maven modules | Teaches Java basics and OOP through small runnable programs |
| Java Development Kit | External system | `javac`, `java` | Compiles and runs every `.java` file |
| Apache Maven | External system | `mvn` | Builds the two modules in `Java OOPS and Some Probelms/` |
| Maven Central | External system | HTTPS (inferred) | Supplies default Maven plugins when a module is built (inferred) |
| IntelliJ IDEA | External system | `.idea` project files | Opens the modules; each module keeps its IDE settings in `.idea/` |
| Console | External system | Standard output | Shows the text that each program prints |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | OOPS Lesson Repository | Compiles and runs lessons | `javac` and `java` |
| Maintainer | OOPS Lesson Repository | Adds and corrects lessons | Git |
| OOPS Lesson Repository | Java Development Kit | Is compiled and run by the JDK | `javac` and `java` |
| OOPS Lesson Repository | Apache Maven | Is built by Maven for the two modules | `mvn compile`, `mvn package` |
| Apache Maven | Maven Central | Downloads default plugins (inferred) | HTTPS (inferred) |
| IntelliJ IDEA | OOPS Lesson Repository | Opens the project files | `.idea/` folders |
| OOPS Lesson Repository | Console | Prints output | `System.out` |

**Evidence:** `README.md` (How to Use, Prerequisites), `CLAUDE.md`, `Java OOPS and Some Probelms/Inharitance/pom.xml`, `Java OOPS and Some Probelms/Class_And_Objects/pom.xml`, `Java OOPS and Some Probelms/Inharitance/.idea/misc.xml`, `BASIC/Basic/HelloWorld.java`
