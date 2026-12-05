# C4 Level 3: Component, inside the containers

This page zooms into the two containers that have internal structure. The Lesson Programs group their files by topic folder. The Maven modules group their classes. It is for developers.

## Lesson Programs

No single component diagram for every lesson file: there are thirty of them, and each file is an independent entry point. The diagram shows the four topic folders and the main ideas in each.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]"])
    subgraph lessonsBoundary ["Lesson Programs [Container: Java SE]"]
        basic["<b>Basic Lessons</b><br/>[Component: 13 Java files]<br/>Variables, operators, strings, type casting, math"]
        datatype["<b>Data Type Lessons</b><br/>[Component: 6 Java files]<br/>Primitive and non-primitive types"]
        methods["<b>Method Lessons</b><br/>[Component: 6 Java files]<br/>Syntax, parameters, return values, overloading, scope, recursion"]
        oop["<b>OOP Lessons</b><br/>[Component: 5 Java files]<br/>Blueprint, inheritance, encapsulation, polymorphism, abstraction"]
    end
    jdk["<b>Java Development Kit</b><br/>[External System]"]

    learner -->|"Reads and runs one file at a time<br/>[javac and java]"| basic
    learner -->|"Reads and runs one file at a time<br/>[javac and java]"| datatype
    learner -->|"Reads and runs one file at a time<br/>[javac and java]"| methods
    learner -->|"Reads and runs one file at a time<br/>[javac and java]"| oop
    basic -->|"Is compiled by<br/>[javac]"| jdk
    datatype -->|"Is compiled by<br/>[javac]"| jdk
    methods -->|"Is compiled by<br/>[javac]"| jdk
    oop -->|"Is compiled by<br/>[javac]"| jdk

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner c4person
    class basic,datatype,methods,oop c4component
    class jdk c4external
    style lessonsBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Basic Lessons | Component | Java SE, package `Basic` | Language fundamentals and printing | `BASIC/Basic` |
| Data Type Lessons | Component | Java SE, package `DataType` | Primitive and non-primitive types | `BASIC/DataType` |
| Method Lessons | Component | Java SE, package `Methods` | Method syntax and recursion | `BASIC/Methods` |
| OOP Lessons | Component | Java SE, package `OOP` | Class and inheritance concepts | `BASIC/OOP` |

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | Each topic folder | Reads and runs one file at a time | `javac`, `java` |
| Each topic folder | Java Development Kit | Is compiled by the JDK | `javac` |

## Inheritance Module

```mermaid
flowchart LR
    main["<b>Demo Main</b><br/>[Component: Java class]<br/>Creates a Dog, calls speak and eat, prints today's date"]
    dog["<b>Dog</b><br/>[Component: Java class]<br/>Subclass that overrides speak"]
    animal["<b>Animal</b><br/>[Component: Java class]<br/>Superclass with name, eat and speak"]

    main -->|"Creates and calls<br/>[Java method calls]"| dog
    dog -->|"Extends and calls super<br/>[Java inheritance]"| animal

    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class main,dog,animal c4component
```

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Demo Main | Component | Java, `java.time.LocalDate` | Runs the demo and prints today's date | `Java OOPS and Some Probelms/Inharitance/src/main/java/org/example/Main.java` |
| Dog | Component | Java | Overrides `speak` to return the name followed by "barks." | `Java OOPS and Some Probelms/Inharitance/src/main/java/org/example/Dog.java` |
| Animal | Component | Java | Stores the name, prints `eat`, returns a default `speak` | `Java OOPS and Some Probelms/Inharitance/src/main/java/org/example/Animal.java` |

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Demo Main | Dog | Creates the object and calls `speak` and `eat` | Java method calls |
| Dog | Animal | Extends and passes the name to the superclass | Java inheritance |

## Class And Objects Module

```mermaid
flowchart LR
    main["<b>Demo Main</b><br/>[Component: Java class]<br/>Creates two pens and a student, copies the student"]
    pen["<b>Pen</b><br/>[Component: Java class]<br/>Colour and type, prints colour"]
    student["<b>Student</b><br/>[Component: Java class]<br/>Name, age and gender, copy constructor, prints fields"]

    main -->|"Creates and prints<br/>[Java method calls]"| pen
    main -->|"Creates and copies<br/>[Java constructors]"| student

    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class main,pen,student c4component
```

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Demo Main | Component | Java | Runs the demo | `Java OOPS and Some Probelms/Class_And_Objects/src/main/java/org/example/Main.java` |
| Pen | Component | Java | Holds colour and type, prints colour | `Java OOPS and Some Probelms/Class_And_Objects/src/main/java/org/example/Main.java` |
| Student | Component | Java | Holds name, age and gender; has a copy constructor | `Java OOPS and Some Probelms/Class_And_Objects/src/main/java/org/example/Main.java` |

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Demo Main | Pen | Creates pens and prints their colour | Java method calls |
| Demo Main | Student | Creates a student and copies it with the copy constructor | Java constructors |

**Evidence:** `BASIC/Basic/`, `BASIC/DataType/`, `BASIC/Methods/`, `BASIC/OOP/`, `Java OOPS and Some Probelms/Inharitance/src/main/java/org/example/`, `Java OOPS and Some Probelms/Class_And_Objects/src/main/java/org/example/Main.java`
