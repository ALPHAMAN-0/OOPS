# 3. Context and Scope

## Business context

The repository is a set of learning material for Java and OOP. It has no customers, no sales and no runtime users. The people who use it are learners who read the lessons and run them, and the maintainer who adds or corrects them.

| Partner | Input to the system | Output from the system |
|---------|---------------------|------------------------|
| Learner | Reads `README.md`, opens lesson files, runs them | Console output from each program |
| Maintainer | Adds lessons, edits modules and docs | Commits to the repository (outside this docs set) |
| Reviewer or instructor | (inferred) Reads the code and the comments | Feedback on correctness |

## Technical context

The programs run on a Java runtime on the learner's machine. They print to the standard output. Nothing is read from disk or from the network, except that Maven downloads its default plugins when a module is built (inferred, since the POMs declare no plugins).

```mermaid
flowchart LR
    learner["Learner"] -->|"reads README and runs lessons"| oops["OOPS repository"]
    maintainer["Maintainer"] -->|"adds lessons and docs"| oops
    oops -->|"compiled and run by"| jdk["JDK javac and java"]
    oops -->|"built by Maven for two modules"| maven["Maven"]
    ide["IDE such as IntelliJ IDEA"] -->|"opens project files"| oops
    maven -->|"downloads default plugins (inferred)"| central["Maven Central"]
    oops -->|"prints to console"| learner
```

## Technical interfaces

| Interface | Direction | Used by | Notes |
|-----------|-----------|---------|-------|
| Console (`System.out`) | Out | All 34 Java programs | The only output channel in the code |
| `javac` and `java` | In | Lesson folders | Commands in `README.md` |
| `mvn` | In | Two Maven modules | Standard lifecycle, no custom goals |
| IDE project files | In | Two IDE folders named .idea | Pin the project language level in misc.xml |
| System clock | In | `LocalDate.now()` in the Inheritance `Main` class | The printed date changes each day |

## Out of scope

- Hosting, web interfaces, databases and user accounts.
- Automated tests and continuous integration. None are present.

See also [§5 building blocks](05-building-block-view.md) and [§7 deployment](07-deployment-view.md).
