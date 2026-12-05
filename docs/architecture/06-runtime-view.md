# 6. Runtime View

The programs have no long-running process. Each one starts, prints lines to the console and ends. Three scenarios cover the main behaviour.

## Scenario 1: a learner compiles and runs one lesson

Source: `BASIC/OOP/PolymorphismExample.java`.

```mermaid
sequenceDiagram
    actor learner as Learner
    participant javac as javac compiler
    participant jvm as Java runtime
    learner->>javac: compile PolymorphismExample.java
    javac-->>learner: class file written next to the source
    learner->>jvm: run PolymorphismExample
    jvm->>jvm: call main
    jvm-->>learner: print display and sound lines
```

Output order from the code: the `int` overload, the `String` overload, then `Dog barks` and `Cat meows`.

The file declares `package OOP`. The class therefore has the name `OOP.PolymorphismExample`. Running it from its own folder may fail with a class-not-found error. This is inferred from the source and has not been run. See [risk R-04](11-risks-and-technical-debt.md).

## Scenario 2: the Inheritance Maven module runs

Source: `Java OOPS and Some Probelms/Inharitance/src/main/java/org/example/Main.java`.

```mermaid
sequenceDiagram
    participant main as Main
    participant dog as Dog
    participant animal as Animal
    main->>dog: new Dog Buddy
    dog->>animal: super name
    animal-->>dog: name stored
    main->>dog: speak
    dog-->>main: Buddy barks.
    main->>dog: eat
    dog->>animal: inherited eat
    animal-->>main: prints Buddy is eating.
    main->>main: LocalDate now
    main-->>main: prints today's date
```

`speak` is overridden in `Dog`, so the subclass method runs. `eat` is inherited from `Animal`.

## Scenario 3: encapsulation rejects a bad value

Source: `BASIC/OOP/EncapsulationExample.java`.

```mermaid
sequenceDiagram
    participant main as main method
    participant person as Person
    main->>person: setName Alice
    main->>person: setAge 25
    person-->>person: age stored
    main->>person: getName and getAge
    main->>person: setAge -5
    person-->>main: prints Age must be positive.
    Note over person: the stored age stays at 25
```

The setter checks the value and prints a message. It does not throw an exception.

## Not covered

- Threads, network calls and file input. None are used.
- The `Math.random()` calls in `BASIC/Basic/Math.java`. Their output differs on each run.
