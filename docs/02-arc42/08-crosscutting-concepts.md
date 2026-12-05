# 8. Crosscutting concepts

This section lists the concepts that apply across the code. Most of them are absent by design, and the table says so.

| Concept | How the repository handles it | Where to look |
|---------|------------------------------|---------------|
| Authentication and authorisation | Not applicable: there are no users, accounts or protected resources | (none) |
| Validation | The age setter in `BASIC/OOP/EncapsulationExample.java` accepts only a value above zero. Otherwise it prints a message and keeps the old value (FR-11) | `BASIC/OOP/EncapsulationExample.java` |
| Error handling | No exception handling is written. No `try` block appears in the 34 Java files | All Java files |
| Logging | Not applicable: output goes to `System.out` with `println` | All Java files |
| Persistence | Not applicable: no file, database or cache is used | (none) |
| Configuration | No configuration files. Only the Maven properties for Java level and encoding | Both `pom.xml` files |
| Encoding | UTF-8 is set for the Maven modules | `project.build.sourceEncoding` in both `pom.xml` files |
| Naming and packages | Lesson packages match their folder names. Maven modules use `org.example`. Classes use PascalCase | [ADR-0005](../04-adr/0005-package-per-topic-folder.md) |
| Object design | Fields are private in the encapsulation example and package-visible in most others. Getters and setters are written by hand | `BASIC/OOP/EncapsulationExample.java`, `BASIC/OOP/BluePrint.java` |
| Internationalisation | Not applicable: all text is English | (none) |
| Concurrency | Not applicable: no threads are used | (none) |
| Testing | No automated test exists. No test folder is present | (none) |
| Secrets | A keyword search of the tracked files found no credential, token or key on 2026-12-06. No secret scanner is configured | (none) |

Related: [ADR-0004](../04-adr/0004-jdk-standard-library-only.md) explains why the code uses only the standard library, so none of these concerns is handled by a framework.

**Evidence:** `BASIC/OOP/EncapsulationExample.java`, `BASIC/OOP/BluePrint.java`, `Java OOPS and Some Probelms/Inharitance/pom.xml`, `Java OOPS and Some Probelms/Class_And_Objects/pom.xml`, `Java OOPS and Some Probelms/Class_And_Objects/src/main/java/org/example/Main.java`
