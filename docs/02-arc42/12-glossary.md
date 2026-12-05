# 12. Glossary

This section defines the terms used in the lessons and in these docs, sorted alphabetically.

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record: a numbered file that records one decision, its options and its reasons. See [§9](09-architecture-decisions.md) |
| Abstract class | A class declared `abstract`, with at least one abstract method. Shown in `BASIC/OOP/AbstractionExample.java` |
| Abstraction | Hiding details behind an abstract type. Shown in `BASIC/OOP/AbstractionExample.java` |
| arc42 | The 12-section template for describing a software architecture. This folder uses it |
| Blueprint | A class used as a template for objects. Shown in `BASIC/OOP/BluePrint.java` |
| C4 model | A set of architecture diagrams at four zoom levels. See the [C4 model](../03-c4-model/README.md) |
| Class | A type that groups fields and methods, such as `Pen` or `Student` |
| Constructor | A special method that runs when an object is created. Includes a copy constructor in `BASIC/OOP/BluePrint.java` |
| Copy constructor | A constructor that takes another object of the same class and copies its fields. Shown in `Java OOPS and Some Probelms/Class_And_Objects/src/main/java/org/example/Main.java` |
| Dynamic dispatch | Choosing the overriding method at run time from the object's real class. Shown in `BASIC/OOP/PolymorphismExample.java` |
| Encapsulation | Keeping fields private and using getters and setters. Shown in `BASIC/OOP/EncapsulationExample.java` |
| Inheritance | A subclass gets the fields and methods of its superclass. Shown in `BASIC/OOP/InheritanceExample.java` |
| JDK | Java Development Kit. The compiler, runtime and libraries needed to build and run the code |
| java | The Java launcher, which runs a compiled class with a `main` method |
| javac | The Java compiler, run on a Java source file |
| Main method | The `public static void main` method where a program starts |
| Maven | A build tool. Used here for the two mini-projects only |
| MADR | Markdown Architectural Decision Records, the format of the ADRs in this folder |
| Method overloading | Two methods with one name and different parameter lists. Shown in `BASIC/Methods/OverloadingMethod.java` |
| Method overriding | A subclass gives its own version of an inherited method. Shown in `Java OOPS and Some Probelms/Inharitance/src/main/java/org/example/Dog.java` |
| Non-primitive type | A reference type such as a string, an array or a class. Shown in `BASIC/DataType/NonPrimitiveType.java` |
| Object | An instance of a class, created with `new` |
| Package | A namespace for classes. Each lesson folder uses one. See [ADR-0005](../04-adr/0005-package-per-topic-folder.md) |
| POM | Project Object Model. The `pom.xml` file that describes a Maven module |
| Polymorphism | One call that behaves differently for different object types. Shown in `BASIC/OOP/PolymorphismExample.java` |
| Primitive type | A built-in value type such as `int`, `double`, `char` or `boolean`. Shown in `BASIC/DataType` |
| RTM | Requirements traceability matrix: requirement to design, code and test. See the [RTM](../05-rtm/README.md) |
| Recursion | A method that calls itself. Shown in `BASIC/Methods/Recursion.java` |
| Scope | The part of the code where a variable can be used. Shown in `BASIC/Methods/Scope.java` |
| Type casting | Converting a value from one type to another, implicitly or with a cast. Shown in `BASIC/Basic/TypeCasting.java` |

**Evidence:** `BASIC/`, `Java OOPS and Some Probelms/`, `docs/04-adr/`
